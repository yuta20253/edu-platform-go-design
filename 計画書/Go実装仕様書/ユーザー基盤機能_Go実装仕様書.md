# ユーザー基盤機能 Go実装仕様書

---

# 1. 機能概要

## 機能概要

`user` Contextは、ユーザー情報の参照の公開と、招待経路でのアカウント作成（生徒・教員・管理者）、生徒番号の発行、招待メールの送信依頼を担う。エンドユーザーが直接操作する画面・APIを持たず、他のBounded Contextからの内部呼び出しのみを受ける（②「1. 機能概要」）。

## 本書の範囲

**本書は、他Contextが呼び出す公開操作の定義のみを対象とする。** 具体的には、関数のシグネチャ、入力・出力の型、返すエラー、トランザクションの引き継ぎ方式を確定させる。

他Contextの③（認証機能・教師生徒参照機能・生徒CSVインポート機能・教員招待通知機能・管理者管理者ユーザー機能・教師教員管理機能・管理者教員管理機能）が本Contextの操作を呼ぶ記述を持つため、呼び出し側が参照できる境界を先に定める。

本Contextの内部実装（infrastructure層のクエリ、GORMモデル、招待メールの文面、テストケース設計）は本書では扱わない。本ContextはHTTPエンドポイントを持たない内部専用Contextであるため、画面・APIに関わる節（9・10・13）も対象外とする。各節の対象外・対象の判断は該当節に記載する。

## 採用設計パターンとその理由（②からの要約）

②「4. 設計パターン」により **Transaction Script** を採用する。

- 本Contextの操作は、参照（検索条件の組み立てと取得）と、作成（入力検証・行の作成・付随する依頼の登録）という手続き的な処理で構成される
- 状態遷移を持つのは招待状態（`password_reset_required`）だが、その遷移の責務は`authentication`にあり（認証②「10. 状態遷移図」）、本Contextは作成時の初期値を設定するのみである
- 集約・Repository Interface・UseCase層を持ち込むだけの複雑さがない

---

# 2. ディレクトリ構成

Context名`user`に対応するディレクトリ名は`internal/user/`、package名は`user`となる（アーキテクチャ規約「4. Bounded Context構成」の「ディレクトリ構成」）。Transaction Script採用のため、同規約「3. 設計パターンごとの構造適用方針」のTransaction Scriptの構造に従う。

```
internal/user/
├── context.go                    # Context struct・NewContext・公開操作（application.Serviceのメソッドへ委譲するメソッド）・型エイリアス
├── errors.go                     # `application/errors.go`のエラーと`IsEmailAlreadyUsed`の再公開（「14. Error実装方針」）
├── application/
│   ├── errors.go                 # 本Contextが返すエラー（AppError実装型）と`IsEmailAlreadyUsed`の定義（「14. Error実装方針」）
│   ├── service.go                # Service struct（依存を保持）とコンストラクタ
│   ├── dependency.go             # 他Contextへの依存を宣言するインターフェース
│   ├── get_user_attributes.go    # 参照操作（Serviceのメソッド）
│   ├── find_user_by_email.go
│   ├── search_users.go
│   ├── count_users.go
│   ├── create_student_account.go # 作成操作
│   ├── create_teacher_account.go
│   ├── create_admin_account.go
│   ├── issue_student_number.go   # 生徒番号の発行
│   ├── request_invitation_email.go # 招待メールの送信依頼・送信手順
│   └── dto.go                    # 入出力の型（Role・UserAttributes・SearchCondition等）
└── infrastructure/
    ├── model.go                  # `users`・`user_roles`のGORMモデル（非公開。「8. Infrastructure層設計」）
    ├── testdb.go                 # `application/`のテストが使う、モデルのマイグレーション関数`MigrateForTest(db)`
    ├── user_query.go             # 参照のDBアクセス
    ├── user_command.go           # 作成のDBアクセス（`gormtx.RunInTx`で書き込む）
    ├── job.go                    # 招待メール送信依頼の`jobs`への登録（`JobPublisher`）のみ。ジョブのハンドラ本体は`application/request_invitation_email.go`
    ├── contextadapter/
    │   ├── token_issuer.go       # `TokenIssuer`の実装（`authentication`の公開操作へ委譲）。相手Contextの実装後に作成する
    │   └── school_code_reader.go # `SchoolCodeReader`の実装（`master-data`の公開操作へ委譲）。相手Contextの実装後に作成する
    └── mail/
        └── invitation_mailer.go  # `Mailer`の実装（件名・本文・リンクの組み立てと、`Sender`インターフェースへの委譲。他Contextではないため`contextadapter/`には置かない）
```

`presentation/`は作成しない。本ContextはHTTPエンドポイントを持たない（②「1. 機能概要」）。

## Context・NewContext（`context.go`）

Transaction Script採用のContextで、`application/`の関数が`*gorm.DB`・`JobPublisher`・他Contextへの依存を必要とする場合は、`application/`の`Service`構造体に依存を保持させ、公開操作をそのメソッドとして実装する（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」の「Transaction Script」）。ルートの`user`パッケージの`Context`は`Service`を保持し、他Contextが呼ぶ入口として、各メソッドへ委譲するメソッドを持つ（アーキテクチャ規約「14. 依存関係の組み立て（DI配線）」の「Context単位の組み立て関数」が返す`Context`に公開操作を持たせる形。共通マスタ参照機能③「3. `Context`が公開操作を直接持つ」と同じ）。「6. Application層設計」のシグネチャは、この`Context`のメソッドを示す。`Context`のメソッドは入力を`Service`の同名のメソッドへ渡すのみで、処理を持たない。

```go
// application/service.go
package application

// Service は公開操作の実装である。依存を保持する。
type Service struct {
    db               *gorm.DB
    jobPublisher     jobqueue.JobPublisher
    tokenIssuer      TokenIssuer
    schoolCodeReader SchoolCodeReader
    mailer           Mailer
}

func NewService(db *gorm.DB, jobPublisher jobqueue.JobPublisher,
    tokenIssuer TokenIssuer, schoolCodeReader SchoolCodeReader, mailer Mailer) *Service
```

```go
// context.go
package user

// 公開操作の入出力の型と定数は application/dto.go に置き、ルートで再公開する（規約3）。
// 他Contextはルートのpackageだけをimportする。型は型エイリアス、定数は const で再公開する。
type (
    UserAttributes            = application.UserAttributes
    Role                      = application.Role
    SearchCondition           = application.SearchCondition
    DeactivatedScope          = application.DeactivatedScope
    AggregateUnit             = application.AggregateUnit
    CountResult               = application.CountResult
    CreateStudentAccountInput = application.CreateStudentAccountInput
    CreateTeacherAccountInput = application.CreateTeacherAccountInput
    CreateAdminAccountInput   = application.CreateAdminAccountInput
    TokenIssuer               = application.TokenIssuer
    SchoolCodeReader          = application.SchoolCodeReader
    DeliveryMode              = application.DeliveryMode
    InvitationResult          = application.InvitationResult
)

const (
    RoleAdmin    = application.RoleAdmin
    RoleStudent  = application.RoleStudent
    RoleTeacher  = application.RoleTeacher
    RoleGuardian = application.RoleGuardian

    ActiveOnly         = application.ActiveOnly
    IncludeDeactivated = application.IncludeDeactivated

    AggregateNone         = application.AggregateNone
    AggregateByRole       = application.AggregateByRole
    AggregateByHighSchool = application.AggregateByHighSchool
    AggregateByGrade      = application.AggregateByGrade

    DeliveryEnqueue   = application.DeliveryEnqueue
    DeliveryImmediate = application.DeliveryImmediate

    InvitationSent    = application.InvitationSent
    InvitationFailed  = application.InvitationFailed
    InvitationSkipped = application.InvitationSkipped
)

// Context は他Contextへ公開する操作の入口である。HTTPのHandlerを持たない。
type Context struct {
    svc *application.Service
}

// NewContext は依存関係を組み立てる（規約14）。logger は規約14の NewContext(db, logger) の形に合わせて受け取るが、
// 本Contextはログを出さないため使わない（ログは呼び出し元が出す。「6. Application層設計」の「招待メールの送信依頼」）。
// JobPublisher は worker.NewPublisher(db) から組み立てる。Mailer は infrastructure/mail/ のものを frontendURL で組み立てる
// （メールの実送信は行わない。送信は Sender のスタブとする）。
// 他Contextへの依存（TokenIssuer・SchoolCodeReader）は、相手Contextの実装が未完のため引数で受け取る。
// 実装は infrastructure/contextadapter/ に置き、相手Contextの実装後に作成する。
func NewContext(db *gorm.DB, logger *slog.Logger, tokenIssuer TokenIssuer, schoolCodeReader SchoolCodeReader, frontendURL string) *Context

// InvitationEmailHandler は招待メール送信ジョブ（ジョブ種別 user_invitation_email）のハンドラを返す。
// main.go が jobqueue.HandlerMap へ登録する。
func (c *Context) InvitationEmailHandler() jobqueue.Handler
```

ハンドラの本体は`application/request_invitation_email.go`の`Service`のメソッド（`HandleInvitationEmailJob(ctx, payload []byte) error`）とし、`InvitationEmailHandler`はそれを返すのみである。`infrastructure/`は`application/`をimportしないため（`Service`が`infrastructure/`の関数を直接呼ぶ。規約3「Transaction Script」）、ハンドラを`infrastructure/`に置かない。`infrastructure/job.go`は`JobPublisher`への登録のみを持つ。

`Context`にはHandlerもルート登録（`RegisterRoutes`）も持たせない。`contextadapter/`の実装（`TokenIssuer`・`SchoolCodeReader`）が、相手Contextの公開操作をどう取得するかは、規約14に定めが無い（「17. ②からの補足事項」）。

## メール送信（`infrastructure/mail/`）

`Mailer`（`application/dependency.go`）の実装は、件名・本文・リンクを組み立て、実送信を`Sender`へ委ねる。`Sender`は`InvitationMailer`が利用するため、`mail`パッケージで定義する（コーディング規約「7. インターフェース」）。実送信は行わず、何も送らないスタブ`NopSender`を使う（`NewContext`が組み立てる）。

```go
package mail

// Sender はメールの実送信である。
type Sender interface {
    Send(ctx context.Context, to, subject, body string) error
}

// NopSender は何も送らないスタブである。宛先・件名・本文（トークン・リンクを含む）をログに出力しない。
type NopSender struct{}

func (NopSender) Send(ctx context.Context, to, subject, body string) error { return nil }

// InvitationMailer は application.Mailer の実装である。
type InvitationMailer struct {
    frontendURL string
    sender      Sender
}

func NewInvitationMailer(frontendURL string, sender Sender) *InvitationMailer

// SendInvitationEmail は件名「edu platform へのご招待」、リンク {frontendURL}/password/reset/{rawToken}?email={to} を含む本文を組み立て、Sender へ渡す。
func (m *InvitationMailer) SendInvitationEmail(ctx context.Context, to string, rawToken string) error
```

## 他Contextへの依存（`application/dependency.go`）

`application/`の`Service`が使うため、`application/dependency.go`に置く（アーキテクチャ規約「3.」の「Transaction Script」）。

```go
package application

// TokenIssuer は authentication が公開するパスワード設定用トークンの発行操作である。
// トークンの状態遷移（発行・期限・消費）は authentication が所有する（②「論点と決定」3）。
type TokenIssuer interface {
    IssueInvitationToken(ctx context.Context, userID uint) (rawToken string, err error)
}

// SchoolCodeReader は master-data が公開する高校の学校コードの取得操作である。
// 生徒番号の発行に使う（②「論点と決定」10）。
// master-data の公開操作は FindHighSchools（HighSchoolRef.SchoolCode は *string）であり、
// 実装（contextadapter）がこれを呼んで学校コードを取り出す。
// 高校が存在しない、または学校コードが未設定（nil）の場合は error を返す（Rails現行では
// high_schools.school_code は作成時に自動発行され、未設定にならない。通常は起きない状態であり、
// 空の生徒番号を作らないための防御である）。
type SchoolCodeReader interface {
    FindSchoolCode(ctx context.Context, highSchoolID uint) (string, error)
}

// Mailer は招待メールの送信基盤である。
type Mailer interface {
    SendInvitationEmail(ctx context.Context, to string, rawToken string) error
}
```

パスワードのハッシュ化は`internal/shared/password`を直接importする。Contextへの依存にはしない（②「論点と決定」3）。

---

# 3. Domain層設計

**対象外（Transaction Script採用のため、Domain層を設けない）。** 公開操作の入出力の型・処理ステップは「6. Application層設計」に記載する。

---

# 4. クラス図

**省略する。** 本Contextは状態を持つEntityを持たず、手続き的な関数群（「6. Application層設計」）と入出力の型のみで構成される。struct間の関係を図示する意味がない。

---

# 5. 状態遷移図

**省略する。** 本Contextが扱う唯一の状態（招待完了状態`password_reset_required`）は、遷移の責務を`authentication`が持つ（認証②「10. 状態遷移図」）。本Contextは作成時の初期値を設定するのみで、遷移そのものを持たない。

---

# 6. Application層設計

Transaction Script採用のため、「UseCase」の代わりに`application/`の`Service`のメソッド（1操作1メソッド）として記載する。以下のシグネチャは、他Contextが呼ぶ`Context`のメソッドの形で示す。

## 入出力の共通型

```go
// UserAttributes は本Contextが公開するユーザーの基本属性である。
// 公開する項目は②「12. UseCase設計」の参照操作の出力に対応する。
type UserAttributes struct {
    ID            uint
    Email         string
    Name          string
    NameKana      string
    Role          Role
    HighSchoolID  *uint
    GradeID       *uint
    SchoolClassID *uint
    StudentNumber *string
    // InvitationCompleted は password_reset_required が偽であることを表す。
    InvitationCompleted bool
    // Deactivated は deleted_at が設定されていることを表す。
    Deactivated bool
}

// Role はユーザーの役割である。値は user_roles.name のenum名（Rails現行のenum: admin=0 / student=1 / teacher=2 / guardian=3）と同じ文字列とする。
type Role string

const (
    RoleAdmin    Role = "admin"
    RoleStudent  Role = "student"
    RoleTeacher  Role = "teacher"
    RoleGuardian Role = "guardian"
)

// DeactivatedScope は無効化済みユーザーの扱いである。
// 既定値を持たせず、呼び出し側に必ず指定させる（②「論点と決定」8）。
type DeactivatedScope int

const (
    ActiveOnly DeactivatedScope = iota + 1 // 有効のみ
    IncludeDeactivated                      // 無効化済みを含む
)
```

`DeactivatedScope`にゼロ値を割り当てないのは、指定の欠落を実行時に検出できるようにするためである。ゼロ値を`ActiveOnly`にすると、指定を忘れた呼び出しが黙って通る。

`user_roles.name`はDBでは整数（Rails現行のenum。`0=admin`・`1=student`・`2=teacher`・`3=guardian`）で保持されている。参照結果へ変換するときは、この対応で`Role`にする。未知の値（0〜3以外）は`apperror.NewInternal(err)`で包んだ内部エラーとし、`Role`を空のまま返さない。役割による絞り込み（`Roles`）と役割別の集計は、`Role`をこの整数へ戻して行う。

## 参照操作

```go
// GetUserAttributes は指定したユーザーの基本属性を取得する。
// 見つからないIDは結果に含めない（エラーにしない）。無効化済みのユーザーも返す。
// userIDs が空の場合は ErrUserIDsRequired を返す（呼び出し側の誤用）。
func (c *Context) GetUserAttributes(ctx context.Context, userIDs []uint) ([]UserAttributes, error)

// FindUserByEmail はメールアドレスに一致するユーザーを1件取得する。
// 照合前に前後の空白を除去し小文字化する。該当しない場合は found が false になる。無効化済みのユーザーも対象とする。
// email が空（空白のみを含む）の場合は ErrLookupEmailRequired を返す（呼び出し側の誤用）。形式が不正な場合は found=false とする。
func (c *Context) FindUserByEmail(ctx context.Context, email string) (attrs UserAttributes, found bool, err error)

// SearchUsers は条件に一致するユーザーの一覧を ID 昇順で取得する。
// ページネーションは行わない。絞り込み条件（IDs・Roles・HighSchoolIDs・GradeIDs・SchoolClassID）の
// いずれも指定されていない場合は ErrSearchConditionRequired を返す。InvitationCompleted・ExcludeIDs だけの指定は
// 絞り込み条件に数えない（誤って全ユーザーを取得しないためのガード）。
func (c *Context) SearchUsers(ctx context.Context, cond SearchCondition) ([]UserAttributes, error)

// CountUsers は条件に一致するユーザーの人数を数える。
// 人数が0のグループは結果に含めない（Rails現行の group.count と同じ）。
func (c *Context) CountUsers(ctx context.Context, cond SearchCondition, unit AggregateUnit) ([]CountResult, error)

type SearchCondition struct {
    IDs                 []uint
    Roles               []Role
    HighSchoolIDs       []uint
    GradeIDs            []uint
    SchoolClassID       *uint
    InvitationCompleted *bool
    ExcludeIDs          []uint
    Deactivated         DeactivatedScope // 必須
}

type AggregateUnit int

const (
    AggregateNone AggregateUnit = iota + 1
    AggregateByRole
    AggregateByHighSchool
    AggregateByGrade
)

// CountResult は集計の1グループである。集計の単位に対応するフィールドだけが設定され、他は nil になる。
//   - AggregateNone: すべて nil（人数のみ）
//   - AggregateByRole: Role
//   - AggregateByHighSchool: HighSchoolID
//   - AggregateByGrade: GradeID
type CountResult struct {
    Role         *Role
    HighSchoolID *uint
    GradeID      *uint
    Count        int64
}
```

`FindUserByEmail`が「存在しない」をエラーではなく`found`で返すのは、呼び出し側（教師生徒参照のメール重複判定など）が「存在しないこと」を正常系として扱うためである。

## 作成操作

```go
// CreateStudentAccount は生徒アカウント本体を作成し、招待メールの送信を依頼する。
// 生徒番号は本Contextが発行する。常に招待待ちで作成し、作成時に招待メールの送信を依頼する。
func (c *Context) CreateStudentAccount(ctx context.Context, in CreateStudentAccountInput) (UserAttributes, error)

type CreateStudentAccountInput struct {
    Name          string
    NameKana      string
    Email         string
    HighSchoolID  uint
    GradeID       uint
    SchoolClassID *uint // 任意
}

// CreateTeacherAccount は教員アカウント本体を、指定された初期状態で作成する。
// PendingInvitation と SendInvitationEmail は呼び出し側が必ず指定する（②「12. UseCase設計」の経路別の指定値）。
func (c *Context) CreateTeacherAccount(ctx context.Context, in CreateTeacherAccountInput) (UserAttributes, error)

type CreateTeacherAccountInput struct {
    Name     string
    NameKana string
    Email    string
    HighSchoolID uint
    GradeID  *uint // 任意
    // PendingInvitation は招待待ち状態で作成するかである。
    PendingInvitation *bool // 必須（nil はエラー）
    // SendInvitationEmail は作成時に招待メールの送信を依頼するかである。
    SendInvitationEmail *bool // 必須（nil はエラー）
}

// CreateAdminAccount は管理者アカウント本体を、招待待ちで作成し招待メールの送信を依頼する。
// Name が空の場合はメールアドレスの @ より前の部分を氏名とする。
// 氏名カナ・所属校・学年・クラス・生徒番号は設定しない。
func (c *Context) CreateAdminAccount(ctx context.Context, in CreateAdminAccountInput) (UserAttributes, error)

type CreateAdminAccountInput struct {
    Name  string // 任意
    Email string
}
```

`PendingInvitation`・`SendInvitationEmail`をポインタにして`nil`をエラー扱いにするのは、`bool`のゼロ値（false）と「指定なし」を区別するためである。Rails現行では教師経路と管理者経路でこの2つの組み合わせが異なり、既定値を置くとどちらかの経路が黙って誤った状態で作成される。

## 生徒番号

```go
// IssueStudentNumber は生徒に一意の生徒番号を割り当てる。
// 発行する書式は「高校の学校コード-8桁の英数字大文字」である（Rails現行の generate_student_number と同じ）。
// 既存の全ユーザー（論理削除済みを含む）と重複しなくなるまで再発行する。
// 既存生徒の更新経路（生徒CSVインポート）も、発行規則を複製せずこの操作を呼ぶ（②「論点と決定」6）。
func (c *Context) IssueStudentNumber(ctx context.Context, highSchoolID uint) (string, error)
```

生徒番号の**書式の検証**（学校コードとコード本体をハイフンで連結した形式）は、本Contextの公開操作にしない。Rails現行の検証は`/\A[A-Z0-9]+-[A-Z0-9]+\z/`（桁数の制限なし）で、認証・アカウント連携がそれぞれ自身の入力検証として持っている。8桁は発行側の規則であり、検証側には持ち込まない。

## 招待メールの送信依頼

```go
// DeliveryMode は招待メールの実行方式である。既定値を持たせず、必ず指定させる。
type DeliveryMode int

const (
    // DeliveryEnqueue は jobs へ依頼を登録し、送信をワーカーに任せる方式である。
    // 呼び出し側のトランザクションに参加し、ロールバック時は依頼も取り消される。
    DeliveryEnqueue DeliveryMode = iota + 1
    // DeliveryImmediate はその場で送信し、結果を返す方式である。
    // 呼び出し側のトランザクションの外で呼ぶ。
    DeliveryImmediate
)

// InvitationResult は即時方式の送信結果である。送信失敗は結果（InvitationFailed）として返す。
type InvitationResult int

const (
    InvitationSent InvitationResult = iota + 1 // 送信成功
    InvitationFailed                            // 送信失敗（トークン発行またはメール送信基盤の失敗）
    InvitationSkipped                           // 送信対象外（対象が存在しない、または無効化済み）
)

// RequestInvitationEmail は指定したユーザーへ、パスワード設定用のリンクを含む招待メールを送る。
// DeliveryEnqueue の場合、戻り値の InvitationResult は意味を持たない（受付の完了のみ）。
// userID が0の場合は ErrUserIDRequired、mode が指定されていない場合は ErrDeliveryModeRequired を返す（呼び出し側の誤用）。
// DeliveryImmediate の戻り値の組み合わせ:
//   - InvitationSent / InvitationSkipped: error は nil
//   - InvitationFailed: error は失敗の原因（トークン発行またはメール送信のエラー）。障害ではなく業務結果であり、
//     呼び出し元は InvitationResult で結果を判定し、error は原因のログにのみ使う（本Contextはログを出さない）
//   - 0（結果なし）: error は処理を中断すべき障害（ユーザーの取得の失敗等。apperror.NewInternal）
func (c *Context) RequestInvitationEmail(ctx context.Context, userID uint, mode DeliveryMode) (InvitationResult, error)
```

### 招待メールの送信手順（両方式が共有する）

`DeliveryEnqueue`のジョブのハンドラと、`DeliveryImmediate`の呼び出しは、`application/request_invitation_email.go`の同じ関数（送信手順）を実行する（②「12. UseCase設計」の「招待メールの送信手順」）。

1. `userID`のユーザーを取得する。存在しない、または`deleted_at`が設定されている場合は、送信せず`InvitationSkipped`で終える。招待待ち（`password_reset_required`）かどうかは確認しない（管理者経路の教員は招待待ちでなくても送信する）
2. `TokenIssuer.IssueInvitationToken`でパスワード設定用トークンを発行する。失敗した場合は`InvitationFailed`とする
3. `Mailer.SendInvitationEmail`でメールを送る。失敗した場合は`InvitationFailed`とする。成功した場合は`InvitationSent`とする

即時方式はこの結果をそのまま呼び出し元へ返す。登録方式のジョブのハンドラは、`InvitationSent`・`InvitationSkipped`のとき`nil`を返し（完了。再試行しない）、`InvitationFailed`のときエラーを返す（規約13のリトライ。`attempts`が`max_attempts`に達すると`failed`になる）。

### 登録方式のジョブ（`infrastructure/job.go`）

規約13「非同期ジョブ実行パターン（JobQueue）」の`JobPublisher`・`jobqueue.Handler`を使う。

|項目|内容|
|-|-|
|ジョブ種別名|`user_invitation_email`|
|payload|`{"user_id": <uint>}`のみ。パスワード設定用トークンは含めない（実行時に発行する。②「6. Entity設計」の「招待メール送信依頼」）|
|登録|`JobPublisher.Publish(ctx, "user_invitation_email", payload, time.Now())`を、作成操作の`gormtx.RunInTx`の`fn`の中（`fn`が受け取る`ctx`）で呼ぶ。アカウントの保存と同じトランザクションで`jobs`へ登録される|
|ハンドラ|`jobqueue.Handler`（`func(ctx context.Context, payload []byte) error`）。本体は`application/`の`Service.HandleInvitationEmailJob`（payloadを復号し、上記の送信手順を実行する）。payloadが復号できない、または`user_id`が無い・0の場合は、再試行しても結果が変わらないため、`jobqueue.Permanent`で包んだエラーを返す（再試行せず`failed`になる。アーキテクチャ規約13）。同じジョブが再試行されても結果が変わらないよう冪等に実装する（トークンは再試行のたびに発行し直す）|
|ハンドラの登録|`main.go`が、`Context.InvitationEmailHandler()`の戻り値を`jobqueue.HandlerMap`に`"user_invitation_email"`として登録する（規約13）|
|登録関数|`infrastructure/job.go`の`enqueueInvitationEmail(ctx context.Context, publisher jobqueue.JobPublisher, userID uint) error`。内部で`publisher.Publish(ctx, "user_invitation_email", payload, time.Now())`を呼ぶ。`user_command.go`が、作成と同じ`gormtx.RunInTx`の`fn`の中から呼ぶ（「11. Transaction実装方針」）|
|`max_attempts`|`JobPublisher`が登録時に設定する最大試行回数（規約13。`worker.DefaultMaxAttempts`＝3）に従う。本Contextで個別に指定しない|

即時方式が送信失敗を`InvitationResult`（`InvitationFailed`）で返すのは、`teacher-notification`が失敗を業務結果として`TeacherNotification`へ記録する必要があるためである（②「12. UseCase設計」）。結果の判定は`InvitationResult`で行い、「記録すべき失敗」（`InvitationFailed`）と「処理を中断すべき障害」（結果なし）を区別する。`InvitationFailed`のときに一緒に返す`error`は、失敗の原因を呼び出し元がログに残すためのものである。本Context（`application/`）はログを出さない（アーキテクチャ規約「7. 横断的関心事の置き場所」のロギング）。失敗を最終的に処理するのは呼び出し元であり、その層で1回だけログする（コーディング規約「22. ロギング」の「同じエラーを複数層でログしない」）。

本操作は認可を行わない。「その教員へ送ってよいか」（他職員操作権限・同校・招待未完了）の判定は呼び出し元の責務である（②「16. Authorization設計」。「13. Authorization実装方針」参照）。

---

# 7. シーケンス図・処理フロー図

**省略する。** いずれの公開操作も分岐の少ない手続き的な処理であり、処理ステップは「6. Application層設計」の各関数のコメントで足りる。複数Contextをまたぐ分岐もない。

---

# 8. Infrastructure層設計

## `users`への書き込み範囲

`users`は複数のContextが列ごとに異なる責務で書き込む共有テーブルである（②「20. DB設計方針」、アーキテクチャ規約の方針）。**本Contextは、自分が所有する列だけを対象に更新する。** 構造体全体を渡す`Save`を使わない。

```go
// Good
// 作成は Create(&m) で行う（Gorm規約）。本Contextが作成時に設定する列だけを値として持つモデルを組み立てる。
// 他Contextが所有する列（address_id・activated_at・deleted_at など）は設定せず、NULLのまま作成される
m := userModel{
    Email:                 in.Email,
    Name:                  in.Name,
    NameKana:              in.NameKana,
    UserRoleID:            roleID,
    HighSchoolID:          in.HighSchoolID,
    GradeID:               in.GradeID,
    SchoolClassID:         in.SchoolClassID,
    StudentNumber:         studentNumber,
    EncryptedPassword:     hashed,
    JTI:                   jti,
    PasswordResetRequired: pendingInvitation,
}

return tx.Create(&m).Error
```

```go
// Bad
// 読み取り済みの構造体全体を保存している。読み取り時点の値で他Contextの列（address_id・activated_at など）を
// 上書きし、その間に他Contextが行った更新を消す。本Contextは作成後の更新を持たないが、
// 将来更新を追加する場合も Save は使わない
return tx.Save(&u).Error
```

`userModel`の定義は本書の対象外である（「対象外とする範囲」）。上のフィールド名は、作成時に設定する列の範囲を示すためのものである。モデル（非公開）は`infrastructure/model.go`に置き、`application/`のテストがテーブルを用意できるよう、`infrastructure/testdb.go`に`MigrateForTest(db *gorm.DB) error`（モデルを`AutoMigrate`する）を置く。本番コードからは呼ばない。

`infrastructure/`の関数は、`application/`をimportしない（`Service`が`infrastructure/`の関数を直接呼ぶため。規約3「Transaction Script」）。したがって、参照のDBアクセス（`user_query.go`）は`application.UserAttributes`ではなく、`infrastructure/`内の行の型を返し、`Service`が`UserAttributes`へ変換する（`user_roles.name`の整数から`Role`への変換もここで行う）。

`users`には楽観ロック用の列がなく、既存Rails DBを継続利用するためスキーマ変更も行わない（Gorm規約「7. マイグレーション」）。したがってGorm規約「12. 楽観ロック（Optimistic Locking）」の方式は使えず、他Contextの列を巻き込まない部分更新が唯一の防御手段である。

本Contextが作成時に設定する列と、作成後に他Contextが更新する列の対応は②「20. DB設計方針」の表に従う。

## 対象外とする範囲

以下は本書の対象外とする。本Contextの内部実装を具体化する際に追加する。

- infrastructure層のクエリの具体的な実装（`SearchUsers`の条件の組み立て、`CountUsers`のグループ集計）
- GORMモデルの定義とタグ（「15. GORM / DBクエリ設計」も対象外とする）
- 招待メールの文面・件名・リンクの構成（Rails現行の`AuthMailer#invite_user`を踏襲する。②「12. UseCase設計」）
- 生徒番号の衝突時の再試行回数と上限の扱い（上限を超えた場合は内部エラー。②「17. Error設計」）

---

# 9. Presentation層設計

**対象外。** 本ContextはHTTPエンドポイントを持たない内部専用Contextであり、`presentation/`ディレクトリを作成しない（②「1. 機能概要」、本書「2. ディレクトリ構成」）。

---

# 10. API仕様

**対象外。** 本ContextはHTTPエンドポイントを持たない（「9. Presentation層設計」参照）。

---

# 11. Transaction実装方針

本Contextの作成操作は、呼び出し側のトランザクションに参加する必要がある。アーキテクチャ規約「11. Transaction実装パターン（TransactionManager）」の「呼び出し側トランザクションの引き継ぎ」に従い、`context.Context`で引き継ぐ（②「論点と決定」9）。

Transaction Scriptでは、`infrastructure/`の関数内で`gormtx.RunInTx`を直接使う（アーキテクチャ規約「11. Transaction実装パターン（TransactionManager）」の「適用範囲」、Gorm規約「6. Transaction」）。`application/`の`Service`は`*gorm.DB`を保持し`infrastructure/`の関数へ渡すのみで、クエリは書かない。

```go
// Good（infrastructure/user_command.go。作成操作から呼ばれる関数）
func createStudent(ctx context.Context, db *gorm.DB, publisher jobqueue.JobPublisher, p createStudentParams) (uint, error) {
    var id uint

    err := gormtx.RunInTx(ctx, db, func(ctx context.Context, tx *gorm.DB) error {
        m := userModel{ /* 「8. Infrastructure層設計」のとおり、本Contextが設定する列のみ */ }
        if err := tx.Create(&m).Error; err != nil {
            return err
        }
        id = m.ID

        // jobs への招待メール送信依頼の登録を、行の作成と同じトランザクションで行う。
        // 登録は job.go の関数に任せる（ジョブ種別名・payload の組み立てを job.go の1箇所に置く）。
        // fn が受け取った ctx（トランザクションを積んだもの）を渡す
        return enqueueInvitationEmail(ctx, publisher, m.ID)
    })

    return id, err
}
```

```go
// Bad
// fn に tx だけを渡す形。fn の中から同じ ctx で他Contextの公開操作や JobPublisher を呼ぶと、
// トランザクションに参加できず別トランザクションで実行される（規約11の Bad 例）
err := transaction.RunInTx(ctx, c.db, func(tx *gorm.DB) error { /* ... */ })
```

`gormtx.RunInTx`は、`ctx`にトランザクションがあればそれに参加し、なければ新しく開始する（規約11章）。呼び出し元の採用パターン（教員管理はActive Record、教師生徒参照はTransaction Script、生徒CSVインポートはDomain Model）によらず、引き継ぎの方式は同一である。

`RequestInvitationEmail`の即時方式は、この引き継ぎの対象外である。呼び出し側のトランザクションの外で呼ぶ（コミット前に送信してはならない）。

---

# 12. Validation実装方針

Transaction Script採用のため、`application/`直下の各関数内のガード節で検証する。

検証の範囲はRails現行に合わせる。Railsでは`name` / `name_kana`の必須検証が`on: :update`のみで、作成時の必須確認は呼び出し側（`Teacher::CreateStudentForm`・`Admin::CreateTeacherService`等）が行っているため、本Contextは氏名・氏名カナの必須を検証しない（文字数のみ）。必須の確認は呼び出し元Contextが行う（②「15. Validation設計」）。

|対象|検証内容|返すエラー|
|-|-|-|
|`GetUserAttributes`|`userIDs`が空でないこと|`ErrUserIDsRequired`（Internal）|
|`FindUserByEmail`|`email`が空（空白のみを含む）でないこと。形式が不正な場合は検証エラーにせず`found=false`とする|`ErrLookupEmailRequired`（Internal）|
|`SearchUsers`|`SearchCondition.Deactivated`が指定されていること（ゼロ値はエラー）。`IDs`・`Roles`・`HighSchoolIDs`・`GradeIDs`・`SchoolClassID`のいずれかが指定されていること|`ErrDeactivatedScopeRequired`・`ErrSearchConditionRequired`（Internal）|
|`CountUsers`|`Deactivated`が指定されていること|`ErrDeactivatedScopeRequired`（Internal）|
|`CreateStudentAccount`・`CreateTeacherAccount`|`Name`・`NameKana`が100文字以内。`Email`は前後の空白を除去し小文字化した上で、必須・`[^@\s]+@[^@\s]+`の形式・255文字以内。`HighSchoolID`は必須（0でない）。生徒は`GradeID`も必須。メールアドレスが既存の全アカウント（論理削除済みを含む）で未使用であること。学級が学年に属すること・所属校等の実在は呼び出し元が検証済みとして扱う（②「15. Validation設計」）|該当する項目をすべて集めた1つのValidationエラー（項目と識別子は「14. Error実装方針」）|
|`CreateTeacherAccount`|`PendingInvitation`・`SendInvitationEmail`がいずれも`nil`でないこと|`ErrPendingInvitationRequired`・`ErrSendInvitationEmailRequired`（Internal）|
|`CreateAdminAccount`|`Email`は上と同じ検証。`Name`は100文字以内（補完後も同じ）。`Name`が空の場合はメールアドレスの`@`より前を氏名として補う（検証ではなく補完）|上と同じ（`name` / `email`のみ）|
|`RequestInvitationEmail`|`userID`が0でないこと、`mode`が指定されていること|`ErrUserIDRequired`・`ErrDeliveryModeRequired`（Internal）|

メールアドレスの重複は、事前確認（`FindUserByEmail`と同じ条件の検索）に加え、`users.email`の一意制約違反（保存時）も`email`の`taken`として返す。生徒番号の一意制約違反は再発行の契機とし、エラーにしない。

`DeactivatedScope`・`DeliveryMode`にゼロ値を割り当てず`iota + 1`から始めるのは、Goの`int`のゼロ値（0）と「指定なし」を区別できないためである（「6. Application層設計」参照）。

---

# 13. Authorization実装方針

**対象外。** 本Contextは認可を行わない。「その対象を参照・作成・送信してよいか」の判定は、画面・APIを持つ呼び出し元Contextの責務である（②「16. Authorization設計」）。例えば`RequestInvitationEmail`では、他職員操作権限・同校・招待未完了といった判定を呼び出し元が済ませたうえで本Contextを呼ぶ前提になっている。

---

# 14. Error実装方針

アーキテクチャ規約「12. Error変換パターン（AppError）」の「Transaction Script / Active Record採用時の変換」に従い、本Contextの関数が返すエラーを、そのまま`AppError`実装型（`internal/shared/apperror`）として扱う。呼び出し元は、受け取ったエラーの種別（Validation=422・Internal=500）を維持して上位へ返す。ただし、Validationエラーの`FieldError.Message`は利用者向けの文言ではなく識別子であり、規約12のとおり`fields`としてHTTPレスポンスに含まれるため、**そのまま返さない**。呼び出し元は、識別子を自機能のRails現行の文言へ変換した`AppError`に作り直してから返す（②「15. Validation設計」「19. API仕様」）。Internalエラーは、原因を含まない500としてそのまま返してよい。

## Validationエラー

入力の不備は、最初の1件で打ち切らず、該当する項目をすべて集めて`apperror.NewValidation([]apperror.FieldError{...})`の1つにまとめて返す（Rails現行の`errors.full_messages`が複数のメッセージを返すのと同じ。アーキテクチャ規約「12. Error変換パターン（AppError）」の「複数フィールドのバリデーションエラー」）。`FieldError.Message`には利用者向けの文言を持たせず、原因を表す識別子を入れる。利用者向けの文言への変換は呼び出し元が行う（②「15. Validation設計」）。

|`FieldError.Field`|`FieldError.Message`|発生条件|
|-|-|-|
|`name`|`too_long`|氏名が100文字を超える場合|
|`name_kana`|`too_long`|氏名カナが100文字を超える場合|
|`email`|`required`|`Email`が空（空白のみを含む）の場合。この場合、他の`email`の検証は行わない|
|`email`|`invalid`|形式が`[^@\s]+@[^@\s]+`に一致しない場合|
|`email`|`too_long`|255文字を超える場合|
|`email`|`taken`|既存のアカウント（論理削除済みを含む）で使用済みの場合。使用中のアカウントの所属・役割・状態は含めない|
|`high_school_id`|`required`|生徒・教員の所属校が指定されていない場合|
|`grade_id`|`required`|生徒の学年が指定されていない場合|

`Email`が空でなければ、`invalid`・`too_long`・`taken`は互いに打ち切らず、該当するものをすべて返す。メールアドレスの一意制約違反（保存時。事前確認の後に他のリクエストが同じアドレスで作成した場合）も、`email`の`taken`として返す。

呼び出し元が「メールアドレスが使用済みか」を判定する場合は、`IsEmailAlreadyUsed(err error) bool`（`application/errors.go`で定義し、ルートの`errors.go`で再公開する）を使う。この関数は、`err`が`apperror.FieldErrorer`を実装し、`Fields()`に`Field == "email"`かつ`Message == "taken"`が含まれるかを返す。

## Internalエラー

呼び出し側の誤用と基盤の障害は、`apperror.NewInternal(err)`で作ったセンチネルエラーを`application/errors.go`に定義し（`application/`の関数が返すため。ルートに置くと、ルートが`application/`をimportする循環になる）、ルートの`errors.go`で`var ErrX = application.ErrX`として再公開する。`application/`の関数が直接返す。HTTPステータスは500になる。個別のエラーを区別したい場合は`errors.Is`で判定する。

|エラー|発生条件|
|-|-|
|`ErrLookupEmailRequired`|`FindUserByEmail`でemailが空の場合（呼び出し側の誤用）|
|`ErrUserIDsRequired` / `ErrUserIDRequired`|`GetUserAttributes`の`userIDs`が空、または`RequestInvitationEmail`の`userID`が0の場合|
|`ErrSearchConditionRequired`|`SearchUsers`で絞り込み条件（`IDs`・`Roles`・`HighSchoolIDs`・`GradeIDs`・`SchoolClassID`）がいずれも指定されていない場合|
|`ErrDeactivatedScopeRequired`|`SearchCondition.Deactivated`が指定されていない場合|
|`ErrDeliveryModeRequired`|`RequestInvitationEmail`で`DeliveryMode`が指定されていない場合|
|`ErrPendingInvitationRequired` / `ErrSendInvitationEmailRequired`|`CreateTeacherAccount`で該当フィールドが`nil`の場合|
|（定義済みのセンチネルなし）|ロールマスタ（`user_roles`）に該当のロールが無い・未知の値、学校コードを取得できない（高校が存在しない・`school_code`が未設定を含む）、生徒番号の再発行が上限を超えた、`jobs`への登録に失敗した等の基盤の障害。`apperror.NewInternal(err)`で包む|

`RequestInvitationEmail`の即時方式の送信失敗は、`InvitationResult`（`InvitationFailed`）と、失敗の原因の`error`の組で返す（「6. Application層設計」の「招待メールの送信依頼」）。業務結果として記録する必要があるため、障害（結果なしで`error`を返す）とは`InvitationResult`で区別する。原因の`error`のログは呼び出し元が出す。

---

# 15. GORM / DBクエリ設計

**対象外。** クエリ・GORMモデルの具体的な実装は本書の範囲外とする（「8. Infrastructure層設計」の「対象外とする範囲」）。

---

# 16. テストケース設計

**対象外。** 本書の対象範囲外とする（「8. Infrastructure層設計」の「対象外とする範囲」）。

---

# 17. ②からの補足事項

|補足した内容|理由|区分|
|-|-|-|
|`DeactivatedScope`・`DeliveryMode`にゼロ値を割り当てず、`iota + 1`から始める|②は「無効化の扱い」「実行方式」を必須指定としているが、Goの`int`型のゼロ値は0であり、指定の欠落と有効な値を区別できない。1から始めることで、指定忘れを実行時に検出できる|補足（②の必須指定という方針をGoで表現するための判断）|
|`CreateTeacherAccountInput`の`PendingInvitation`・`SendInvitationEmail`をポインタにする|②は両方を必須指定としている。`bool`では「false」と「指定なし」が区別できず、既定値を置くと教師経路・管理者経路のいずれかが黙って誤った状態で作成される|補足（同上）|
|`FindUserByEmail`が「存在しない」を`found`で返す|②は出力を「ユーザーの基本属性、または『存在しない』」としている。呼び出し側は存在しないことを正常系として扱うため、エラーではなく真偽値で返す|補足（②の出力の定義をGoのシグネチャに落としたもの）|
|`SearchCondition`の所属校・学年の絞り込みを`HighSchoolIDs []uint`・`GradeIDs []uint`（複数指定）にする|②「11. Repository設計」は所属校・学年のいずれも複数指定で絞り込めるものとしている。学年は学校ごとに独立しており、同じ年次の学年が学校の数だけ存在するため、分析が「同じ年次に属するユーザー」を取得するには複数の学年IDを1回で渡せる必要がある（分析機能②「11. Repository設計」）。所属校は、管理者高校学年参照が1ページあたり最大100件の高校の人数を識別子の集合で1回に集計するためである（管理者高校学年参照②「12. UseCase設計」）。いずれも単一指定の用途はスライスに1件を入れれば満たせる|補足（②の絞り込み条件をGoのシグネチャに落としたもの）|
|`CountResult`を`Role` / `HighSchoolID` / `GradeID`（いずれもポインタ）と`Count`で表し、集計の単位に対応するフィールドだけを設定する|②は出力を「集計の単位が『なし』なら人数1件、それ以外ならグループごとの人数」とするのみで、グループの識別の持ち方を定めていない。`user_roles.id`は`find_or_create_by!`で作られる行のIDで環境により値が変わりうるため、役割別の集計は`Role`の値で返し、呼び出し側に対応づけを要求しない。単位ごとに別の型を設けず1つの型で表現する|補足（②で定めていない識別の表現をGoのシグネチャに落としたもの）|
|生徒番号の書式検証（`ValidateStudentNumberFormat`）を公開操作にしない|Rails現行の検証は`/\A[A-Z0-9]+-[A-Z0-9]+\z/`（桁数の制限なし。アカウント連携①・認証①と一致）で、認証・アカウント連携が自身の入力検証として持つ。公開すると、`user`→`authentication`（トークン発行）に加えて`authentication`→`user`の依存が生じ、規約5の循環依存禁止に反する。発行する書式（学校コード-8桁）は発行側の規則としてのみ本Contextが持つ|補足（②「論点と決定」7を実装範囲から外すもの。②の同論点も合わせて直す）|
|`application/`の公開操作を、関数ではなく`Service`構造体のメソッドとして実装する|②「12. UseCase設計」は「UseCase層（struct）を設けず、application層の関数として直接実装する」としている。一方、公開操作は`*gorm.DB`・`JobPublisher`・他Contextへの依存を必要とする。規約3「Transaction Script」は、このような場合に`application/`の`Service`構造体へ依存を保持させ、公開操作をそのメソッドとする構成を定めており、本書はそれに従う。`Service`はUseCase層ではなく依存の保持のみを担い、業務ルールは持たない|補足（②の「関数として直接実装」を、規約3の構成に合わせて読み替えたもの）|
|即時方式の`InvitationFailed`に、失敗の原因の`error`を添えて返し、ログは呼び出し元が出す|②は「送信失敗は、エラーではなく結果として返す」とする。結果で返すと失敗の原因が本Contextの中で失われ、ログを出せる層が無くなる。アーキテクチャ規約7は業務ロジック（`application/`）でのログを認めず、コーディング規約22は1つのエラーを最終的に処理する層で1回だけログするとする。そこで、結果の判定は`InvitationResult`で行う②の設計を保ったまま、原因を`error`として呼び出し元へ渡し、最終的に処理する呼び出し元（`teacher-notification`）がログする|補足（②の「結果として返す」を保ったまま、規約7・22に従うための戻り値の追加。呼び出し元の③の追随が必要）|
|`Service`に非公開のフィールド`studentNumberCode`（生徒番号のコード本体8桁の生成関数）を持たせる|生徒番号の重複時の再発行と上限超過をテストで再現するため、乱数による生成をテストから差し替えられるようにする。本番では`crypto/rand`による生成関数を`NewService`が設定する|補足（テストのための構成）|
|ジョブ種別名をルートの定数`InvitationEmailJobType`として公開する|`main.go`が`jobqueue.HandlerMap`へハンドラを登録するときに、種別名の文字列を直接書かないため。値は`infrastructure`の定数と同じ`user_invitation_email`|補足|
|`infrastructure/job.go`に`EnqueueInvitationEmail`（作成を伴わない登録）と`DecodeInvitationEmailPayload`（payloadの復号）を公開する|ジョブ種別名とpayloadの形を`job.go`の1箇所に置くため。`EnqueueInvitationEmail`は`RequestInvitationEmail`の登録方式が、`DecodeInvitationEmailPayload`はジョブのハンドラが使う（`infrastructure/`は`application/`をimportしないため、`application/`から呼べるよう公開する）。作成と同じトランザクションでの登録は非公開の`enqueueInvitationEmail`を`user_command.go`が使う|補足|
|ジョブのハンドラ本体を`application/`の`Service`のメソッドに置く|`Service`が`infrastructure/`の関数を直接呼ぶため、`infrastructure/`が`application/`をimportすると循環する。`infrastructure/job.go`は`JobPublisher`への登録のみとする|補足（規約3「Transaction Script」の依存方向に従うもの）|
|エラーの定義を`application/errors.go`に置き、ルートの`errors.go`で再公開する。`infrastructure/testdb.go`に`MigrateForTest`を置く|`application/`の関数がエラーを返すため、ルートに定義すると循環importになる。`application/`のテストは実DBを使うが、モデルが`infrastructure/`内の非公開のため、テスト用のマイグレーション関数が要る|補足（規約3「Transaction Script」の依存方向に従うもの）|
|Validationエラーを1つの`ValidationError`にまとめ、メール重複の判定用に`IsEmailAlreadyUsed`を`application/errors.go`に置き、ルートの`errors.go`で再公開する|Rails現行は`errors.full_messages`で複数のメッセージを返す。規約12の「複数フィールドのバリデーションエラー」に従い、複数の`FieldError`を持つ`ValidationError`で表す。複数の`FieldError`を持つと`errors.Is`では個別の判定ができないため、呼び出し元が頼る「メール重複」の判定だけを関数にする。`FieldError.Message`の識別子（`required`・`invalid`・`too_long`・`taken`）は本書が定めており、規約12に内容の定めは無い（問題が出た時点で見直す）|補足（規約未定の部分を含む。呼び出し元の③の追随が必要）|
|`SearchUsers`の絞り込み条件に`GradeIDs`・`SchoolClassID`を数える|Rails現行に全件取得を拒否する検証は無く、本Contextの安全装置である。②は「ID・役割・所属校のいずれか」としていたが、分析（学年IDの集合）・クラス編成（クラス指定）の呼び出しを成立させるため、学年・クラスも条件に数える|補足（②「15. Validation設計」「19. API仕様」も合わせて直す）|
|氏名・氏名カナの必須を本Contextで検証しない|Rails現行は`name` / `name_kana`の必須検証が`on: :update`のみで、作成時の確認は呼び出し側が行っている。本Contextは文字数のみ検証する|補足（②「15. Validation設計」も合わせて直す）|
|ジョブ種別名`user_invitation_email`、payload `{"user_id": ...}`、`Mailer`の実装を`infrastructure/mail/`に置く|②は依頼の内容を「対象のユーザーIDのみ」とするが、種別名と置き場所は定めていない。メール送信基盤は他Contextではないため`contextadapter/`には置かない（認証機能③の`infrastructure/mail/`と同じ扱い）|補足|
|仮の実装（`NopSender`・`cmd/server`の「未実装」エラーを返す`TokenIssuer`・`SchoolCodeReader`）と、本物に置き換える担当|相手が未実装・未定義の間の仮の実装である。置き換えの担当は次のとおり。(1) `TokenIssuer`: 招待トークンを発行する公開操作は、認証機能②③（`authentication`）が持つ（ユーザー基盤②「論点と決定」3）。認証②③には未記載で、追加が必要。本Context側の呼び出し口は`infrastructure/contextadapter/token_issuer.go`。(2) `SchoolCodeReader`: 共通マスタ参照機能③（`master-data`）の`FindHighSchools`（`HighSchoolRef.SchoolCode`）が相手で、③は作成済み。Goの実装は未着手。本Context側の呼び出し口は`infrastructure/contextadapter/school_code_reader.go`。(3) `NopSender`（メールの実送信）: 「メール送信基盤」の実体（送信方式・設定・置き場所）を定める設計書は、規約・基盤構築③・`基盤・インフラ決定事項.md`を含め、どこにも無い（認証機能②③・教員招待通知機能②③も同じ基盤を前提とする）。どこで決めるかは未定。(1)(2)がそろった時点で、本Contextの`contextadapter/`を作成し、`cmd/server/main.go`の仮の実装を差し替える|補足（ユーザー判断により、仮の実装を残したまま実装を完了とする）|
|`infrastructure/mail/`に`Sender`インターフェースと何も送らない`NopSender`を置く|ユーザー判断（実行計画書U-5）により実送信を行わない。`Sender`は`InvitationMailer`が利用するため`mail`パッケージで定義する（コーディング規約「7. インターフェース」）。実送信を入れるときは`Sender`の実装を差し替える。`NopSender`はトークン・リンクをログに出さない|補足（②「12. UseCase設計」の「招待メールを送る」から、実送信をスタブとする変更）|
|`Context`structと`NewContext(db, logger, tokenIssuer, schoolCodeReader, frontendURL)`を定義し、Handler・`RegisterRoutes`を持たせない。他Contextへの依存（`TokenIssuer`・`SchoolCodeReader`）は、相手Contextの実装が未完のため引数で受け取る。`Mailer`は`frontendURL`から組み立て、実送信は`Sender`のスタブとする。`JobPublisher`は`NewContext`内で組み立て、ジョブのハンドラは`Context.InvitationEmailHandler()`で`main.go`へ渡す|規約14の例はHandlerを持つContextのみである。HTTPを持たない内部専用Contextの形、および他Contextのジョブのハンドラを`main.go`の`HandlerMap`へ渡す手段は、規約13・14に定めが無い|補足（規約への追記は「規約」に反映済み。ジョブのハンドラを`main.go`へ渡す手段は規約未定）|
|`contextadapter/`の実装が、相手Contextの公開操作をどう取得するか|規約14は「Context間で依存関係を注入し合う配線」を禁止するが、`contextadapter/`が相手Contextの公開操作を取得する具体的な手段（`NewContext`の引数・パッケージ関数等）を定めていない。他機能の③にも例が無い|規約未定（規約に書くべき内容かどうか、要ユーザー確認）|
|パスワードのハッシュ化を`internal/shared/password`に置く|②「論点と決定」3の決定をそのまま写している。アーキテクチャ規約「4. Bounded Context構成」のルート構成に`password`は無い|規約未定（現状の方針のまま進める。要ユーザー確認の事項として品質報告書に記載する）|
