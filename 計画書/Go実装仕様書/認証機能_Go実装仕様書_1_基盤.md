# 認証機能 Go実装仕様書（1. 基盤）

---

# 1. 機能概要

## 機能概要

ユーザーのログイン・ログアウト・新規登録（student/teacher/admin）・パスワードリセット・ログイン中ユーザー自身の基礎情報取得（`GET /api/v1/me`）を提供し、認証状態（セッションの有効性を表す`jti`、パスワードリセットトークンの有効性、招待状態、仮アカウントの有効化状態）を管理する機能である。JWTをHTTP Only Cookieで、クライアントAPI互換性を維持したまま提供する。新規登録では、生徒が学校発行の生徒コード（`student_number`）を入力した場合、新規アカウント作成の代わりに、`user` Contextの`CreateStudentAccount`が事前に作成した仮アカウント（生徒CSVインポート・教師による生徒の単体登録で作成されたもの）を本人のものとして有効化する分岐を持つ。パスワードリセット対象の検索は、退会（論理削除）済みユーザーを除外して行う。

招待による生徒・教員・管理者アカウントの作成（仮パスワードの発行・招待待ちの初期状態・招待メールの送信依頼）は`user` Contextの責務であり、本機能は招待による作成の起点ではない。本機能が`users`の行を作るのは、本人による自己登録（サインアップ）のみである。一方、招待メールのリンクからのパスワード設定は、パスワードリセットと同じトークンの消費として本機能が受け付け、設定に成功した管理者・教員・生徒は招待待ちから招待完了（`password_reset_required`が偽）へ遷移する（②「3. Bounded Context」「10. 状態遷移図」）。

|項目|内容|
|-|-|
|対象Context|`authentication`（②「3. Bounded Context」）|
|採用パターン|Domain Model（②「4. 設計パターン」）|
|本Contextが所有するテーブル|`users`・`user_roles`|
|他Contextへの依存|`profile`（氏名・個人情報・住所の参照）、`master-data`（所属高校・学年の実在確認・属性取得）|

## 採用設計パターンの理由（②からの要約）

- Account（資格情報・`jti`・招待状態・仮アカウント有効化状態）、PasswordResetToken（発行・有効・期限切れ・消費済み）という状態遷移を持つ概念が中心にあること
- パスワード照合・ロール別登録要件・仮アカウント有効化要件・リセットトークン有効期限判定・退会済みユーザー除外という複数の業務ルールが複数UseCaseにまたがって再利用されること
- セキュリティ上重要なロジックを型・サービスとして明示し、レビュー可能性とテスト容易性を高める必要があること

上記の理由からTransaction Script・Active Record・Event Sourcingは採用せず、Domain Modelを採用している（詳細は②「4. 設計パターン」参照）。

## 本書群が対象とする実装範囲

本書は、②で確定した設計（Bounded Context・Aggregate・Entity・Value Object・Repository・UseCase・Transaction境界・Validation方針・Authorization方針・Error設計・Domain Event・API互換方針・DB方針・テスト戦略）を変更せず、Goでの具体的なコード構成（package構成・struct定義・interfaceメソッドシグネチャ・クエリ内容）に落とし込むことを目的とする。

規約「3. 設計パターンごとの構造適用方針」の「Domain Model」節に従い、`{context}/domain`・`application`・`infrastructure`・`presentation`のフルレイヤー構成を適用する。TransactionManager・AppErrorは`internal/shared/transaction`・`internal/shared/apperror`の共通実装をそのまま使い、本Context専用の実装は持たない（規約「11. Transaction実装パターン（TransactionManager）」「12. Error変換パターン（AppError）」）。

①Rails現行仕様書（`認証機能_Rails現行仕様書.md`）の記載を根拠にする場合は、参照している旨を明示する。Railsの実装コードそのものは実装仕様として転記しない。

---

# 2. ディレクトリ構成

## 対象Bounded Context名

- `authentication`（②「3. Bounded Context」）

## ディレクトリ・パッケージ名

アーキテクチャ規約「4. Bounded Context構成」の「Contextディレクトリの命名」に従い、Context名から`-`を取り除いて連結した全小文字の名前とする。`authentication`は`-`を含まないため、ディレクトリ名は`internal/authentication/`、package名は同じ`authentication`となる。Context名とディレクトリ名は規約から機械的に決まるため、②に明記がなくても推測にはならない。

## ②で採用した設計パターン

Domain Model（②「4. 設計パターン」）

## 文書の担当

本機能の実装は71ファイルで、1文書あたり30〜35ファイル（テスト込み）に収めるため4文書に分割する（③自動生成プロンプト「2. ディレクトリ構成」の「文書の分割」）。

|文書|担当するエンドポイント|実装|テスト込みの目安|
|-|-|-|-|
|`認証機能_Go実装仕様書_1_基盤.md`（本書）|なし（Domain・共通Infrastructure・共通Application・`dependency.go`・認証Middleware・`currentuser`・実装方針）|28|約44|
|`認証機能_Go実装仕様書_2_セッション.md`|`POST /api/v1/user/login`・`DELETE /api/v1/user/logout`・`GET /api/v1/me`（と、認証Middlewareが使うアクセストークンの検証）|15|約24|
|`認証機能_Go実装仕様書_3_登録.md`|`POST /api/v1/student/signup`・`/teacher/signup`・`/admin/signup`（通常登録・仮アカウント有効化）|10|約17|
|`認証機能_Go実装仕様書_4_パスワードリセット.md`|`POST /api/v1/password/reset/request`・`PATCH /api/v1/password/reset`・`POST /api/v1/password/verify`。あわせて、全エンドポイントの`routes.go`と`context.go`、`TeacherPermissionReader`の実装|18|約26|

実装順は、基盤編 → セッション編 → 登録編 → パスワードリセット編とする。`context.go`と`routes.go`は、全スライスのUseCase・Handlerを組み立てるため、全スライス編がそろう最後のパスワードリセット編が担当する。基盤編・セッション編は、それぞれ単体でコンパイルが通る。

Transaction・Validation・Authorization・Error・GORMの実装方針は機能全体で共通であるため本書に置く。スライス編では繰り返さず、本書を参照する。

## 作成するディレクトリ一覧

```
internal/authentication/
├── context.go                    # NewContext（依存関係の組み立て。パスワードリセット編が担当）
├── domain/
│   ├── entity/
│   ├── valueobject/
│   ├── repository/
│   ├── service/
│   ├── event/
│   └── errors/
├── application/
│   ├── dependency.go             # 他Contextへの依存を宣言するインターフェースと受け渡し用の型
│   ├── dto/
│   └── usecase/
├── infrastructure/
│   ├── gormrepo/
│   ├── contextadapter/
│   ├── security/
│   └── mail/
└── presentation/
    ├── handler/
    ├── request/
    ├── response/
    └── routes.go                 # パスワードリセット編が担当
```

`domain/specification/`・`infrastructure/cache/`・`infrastructure/queue/`は本機能では対象外（②に該当する業務ルール・キャッシュ要件・独自の非同期実行基盤の必要性の記載がない。非同期送信はアーキテクチャ規約「13. 非同期ジョブ実行パターン（JobQueue）」の「ベストエフォート処理（goroutine起動）」で扱い、`jobs`テーブル基盤は使用しないため`infrastructure/queue/`も不要）。

DTO（Command / Query / Result）は、アーキテクチャ規約「4. Bounded Context構成」のとおり`application/dto/`に置く（package `dto`）。UseCaseごとに`{usecase名}_dto.go`の1ファイルとする（他機能の③と同じ配置）。

`infrastructure/gormrepo/`には、本Contextが所有するテーブル（`users`・`user_roles`）へ自らクエリを発行するRepository実装とGORMモデルを置く。`infrastructure/contextadapter/`には、他Context（`profile`・`master-data`）の公開操作へ委譲するアダプタを置く（アーキテクチャ規約「4. Bounded Context構成」。`gormrepo/`に混在させない）。

`infrastructure/security/`には、パスワードハッシュ照合・JWT発行・リセットトークンのダイジェスト・乱数生成という技術アダプタを置く。アーキテクチャ規約「4. Bounded Context構成」のディレクトリ構成は「代表例」であり、`gormrepo`・`contextadapter`・`mail`・`cache`・`queue`以外の技術アダプタ用ディレクトリを禁じていない。置く内容は、②「23. Railsとの責務対応」の「Devise + warden-jwt → Infrastructure（トークン発行アダプタ）」に基づく。

## 他Contextへの依存（`dependency.go`）

他Contextの公開操作を呼ぶためのインターフェースは、`application/dependency.go`に置く（アーキテクチャ規約「4. Bounded Context構成」の「代表例」）。`application/dto/`が受け渡し用の型（`ProfileSummary`など）を使うため、ルート直下に置くと、ルートの`context.go`が`application/`配下をimportし、`application/dto/`がルートをimportする循環になる。ルートの`context.go`は、他Contextへ公開が必要な型を型エイリアスで再公開する。本Contextは、スライス（セッション・登録）がそれぞれ使う4つのインターフェースを持つが、`dependency.go`は1ファイルであるため本書（基盤編）が担当する。実装は`infrastructure/contextadapter/`に置き、各インターフェースを使うスライス編が担当する（下記）。

```go
type ProfileReader interface {
    // FindProfileSummary はprofileが管理する氏名・個人情報・住所・profile_completedを返す。
    FindProfileSummary(ctx context.Context, userID uint) (ProfileSummary, error)
}

type TeacherPermissionReader interface {
    // FindTeacherPermission は、教員の権限設定を返す。設定が存在しない場合は(nil, nil)を返す。
    FindTeacherPermission(ctx context.Context, teacherID uint) (*TeacherPermissionSummary, error)
}

type HighSchoolDirectory interface {
    ExistsHighSchool(ctx context.Context, id uint) (bool, error)
    FindHighSchoolByID(ctx context.Context, id uint) (HighSchoolSummary, bool, error)
}

type GradeDirectory interface {
    // ExistsGradeInHighSchool は、指定した学年が指定した高校に属するかを返す。
    ExistsGradeInHighSchool(ctx context.Context, highSchoolID, gradeID uint) (bool, error)
    FindGradeByID(ctx context.Context, id uint) (GradeSummary, bool, error)
}

type TeacherPermissionSummary struct {
    ID                  uint
    GradeScope          string // all_grades / own_grade
    ManageOtherTeachers bool
}

type ProfileSummary struct {
    Name             string
    NameKana         string
    PersonalInfoID   *uint // user_personal_infosのid。個人情報が未登録の場合はnil
    PhoneNumber      *string
    Birthday         *time.Time
    Gender           *string
    Address          *AddressView
    ProfileCompleted bool
}

type AddressView struct {
    ID             uint
    PostalCode     string
    City           string
    Town           *string
    PrefectureID   *uint   // 都道府県が未設定の住所ではnil
    PrefectureName *string // 同上
}

type HighSchoolSummary struct {
    ID         uint
    Name       string
    SchoolCode string // master-dataのSchoolCodeがnilの場合は空文字（空文字は学校コード不一致として扱う）
    CSVManaged bool
}

type GradeSummary struct {
    ID          uint
    Year        int
    DisplayName string
}
```

|インターフェース|委譲先|所有Context側の定義|実装を担当するスライス編|
|-|-|-|-|
|`ProfileReader`|`profile`の参照（プロフィール管理機能③「8. Infrastructure層設計」`AddressDirectory`と同じ考え方で、本Contextが参照専用インターフェースを定義する）|プロフィール管理機能③|セッション編|
|`TeacherPermissionReader`|`teacher-permission`の公開操作（教員の権限設定の取得）|教員権限管理機能③「他Contextへ公開する参照手段」（`FindTeacherPermission`相当の公開操作は未定義）|パスワードリセット編（`cmd/server/`の組み立て側に置く。下記）|
|`HighSchoolDirectory`|`master-data`の`FindHighSchools`相当|共通マスタ参照機能③_1「公開する操作」|登録編|
|`GradeDirectory`|`master-data`の`FindGradesByHighSchoolID`・`FindGrades`相当|共通マスタ参照機能③_1「公開する操作」|登録編|

**`TeacherPermissionReader`の実装を`cmd/server/`に置く理由**: `teacher-permission` Contextは`user` Contextに依存し（教員権限管理機能③の`UserDirectory`）、`user` Contextは本Contextの`IssuePasswordSetupToken`を呼ぶ（ユーザー基盤機能③）。本Contextが`teacher-permission`のpackageをimportすると、`authentication → teacher-permission → user → authentication`の循環になる。そのため、実装を`infrastructure/contextadapter/`ではなく組み立て側（`cmd/server/`、package `main`）に置き、`NewContext`の引数で受け取る（アーキテクチャ規約「5. Context間連携ルール」の、循環を避ける場合の例外）。

**②からの補足**: `HighSchoolDirectory`・`GradeDirectory`のメソッド名・シグネチャと受け渡し用の型は②に明記がないため、コーディング規約「7. インターフェース」（利用側で定義する）・アーキテクチャ規約「5. Context間連携ルール」に従って実装のために補った。他Contextの参照に`Directory`を用いる既存③文書の形に合わせている。

`ProfileReader.FindProfileSummary(ctx context.Context, userID uint) (ProfileSummary, error)`のメソッド名・シグネチャ、および`ProfileSummary`が保持する内容（氏名・氏名カナ・個人情報・住所・`profile_completed`）は、プロフィール管理機能②「11. Repository設計」「他Contextへ公開する参照手段」が公開操作として定めた内容と一致する。`ProfileReader`のみ、プロフィール管理機能側がRepository Interfaceではなく`model.go`/`store.go`（Active Record）で構成されるため、既存の`ProfileReader`という名称をそのまま残した。

`HighSchoolDirectory`の`ExistsHighSchool`・`FindHighSchoolByID`、`GradeDirectory`の`FindGradeByID`は、`master-data`が公開する`FindHighSchools(ctx, []uint)`・`FindGrades(ctx, []uint)`（単一要素の`[]uint{id}`として呼ぶ）を実装側（`infrastructure/contextadapter/`）が包み、存在確認は結果が1件以上あるかで判定する。`GradeDirectory.ExistsGradeInHighSchool`は、`master-data`の`FindGradesByHighSchoolID(ctx, highSchoolID)`の結果に指定の学年が含まれるかで判定する（Rails現行は、学年を選択した高校に属するものに限る。①「5. API / 処理詳細」`RegistrationsController#create`）。共通マスタ参照機能③_1の`FindGrades`等は「該当しない識別子はエラーにせず結果に含めない」方針であるため、この実装で足りる（共通マスタ参照機能③_1「6. Application層設計」）。

## 作成するファイル一覧（機能全体）

### 基盤編（本書）の担当

```
internal/authentication/application/dependency.go

internal/authentication/domain/entity/account.go
internal/authentication/domain/entity/account_transition.go
internal/authentication/domain/entity/password_reset_token.go
internal/authentication/domain/errors/errors.go
internal/authentication/domain/repository/account_repository.go
internal/authentication/domain/repository/user_role_repository.go
internal/authentication/domain/service/credential_verification_service.go
internal/authentication/domain/service/password_hasher.go
internal/authentication/domain/valueobject/email.go
internal/authentication/domain/valueobject/raw_password.go
internal/authentication/domain/valueobject/reset_token_validity_period.go
internal/authentication/domain/valueobject/student_number.go

internal/authentication/application/dto/user_detail_dto.go
internal/authentication/application/usecase/unauthorized_error.go
internal/authentication/application/usecase/user_detail_assembler.go

internal/authentication/infrastructure/gormrepo/user_model.go
internal/authentication/infrastructure/gormrepo/account_repository.go
internal/authentication/infrastructure/gormrepo/account_repository_command.go
internal/authentication/infrastructure/gormrepo/user_role_repository.go
internal/authentication/infrastructure/security/bcrypt_password_hasher.go

internal/authentication/presentation/response/message_response.go
internal/authentication/presentation/response/user_response.go

internal/shared/currentuser/currentuser.go
internal/shared/middleware/auth_middleware.go
internal/shared/testdb/testdb.go
internal/shared/testdb/tables.go
internal/shared/testdb/tables_users.go
```

`internal/shared/currentuser/`と`internal/shared/middleware/auth_middleware.go`は、全てのContextの認証が必要なルートが使う共通部品であり、認証機能の実装で作成する（Gin規約「3. ミドルウェア」の「AuthMiddleware」）。両方にテストが付く。`internal/shared/testdb/`は、テスト用DBへの接続・テーブルの作成・テストごとのトランザクションを集約する共通部品であり（コーディング規約「26. テスト」、アーキテクチャ規約「4. Bounded Context構成」）、`testdb.go`に`Open`・`Begin`・`Unique`、`tables.go`・`tables_users.go`に`Table`型・`CreateTables`とRailsの`db/schema.rb`と同じ定義のテーブル変数（`Prefectures`・`HighSchools`・`Grades`・`Addresses`・`SchoolClasses`・`UserRoles`・`Users`）を置く。`testdb`はテストからのみimportし、`testdb_test.go`でテストする。`internal/shared/config/config.go`（既存）には、JWTの署名鍵とリセットトークンのダイジェストに使う鍵を加える（「13. Authorization実装方針」・パスワードリセット編）。鍵が空のまま認証を使わないよう、`Config.ValidateAuthKeys() error`（どちらかが空・空白のみならエラー。環境変数名のみを含め、値は含めない）を設け、認証を配線する起動処理（`main.go`）が起動時に呼ぶ（②からの補足）。`Load`では必須にしない（認証を配線していない既存の起動を妨げないため）。

`user_response.go`は、ログイン・登録・`GET /api/v1/me`の3経路が同形式のレスポンスを返すため（②「19. API仕様」）、スライス編ではなく本書の担当とする。`context.go`・`routes.go`は、全スライスの型を参照するため、最後のスライス編（パスワードリセット編）の担当とする（「文書の担当」）。

### セッション編の担当

```
internal/authentication/application/dto/get_current_user_dto.go
internal/authentication/application/dto/login_dto.go
internal/authentication/application/dto/logout_dto.go
internal/authentication/application/dto/verify_access_token_dto.go
internal/authentication/application/usecase/get_current_user_usecase.go
internal/authentication/application/usecase/login_usecase.go
internal/authentication/application/usecase/logout_usecase.go
internal/authentication/infrastructure/contextadapter/profile_reader.go
internal/authentication/application/usecase/verify_access_token_usecase.go
internal/authentication/infrastructure/security/jwt_token_issuer.go
internal/authentication/infrastructure/security/jwt_token_verifier.go
internal/authentication/infrastructure/security/secure_token_generator.go
internal/authentication/presentation/handler/current_user_handler.go
internal/authentication/presentation/handler/session_handler.go
internal/authentication/presentation/request/session_request.go
```

### 登録編の担当

```
internal/authentication/domain/event/account_activated.go
internal/authentication/domain/service/provisional_account_activation_policy.go
internal/authentication/domain/service/registration_eligibility_policy.go
internal/authentication/domain/valueobject/signup_role_requirement.go
internal/authentication/application/dto/register_dto.go
internal/authentication/application/usecase/register_usecase.go
internal/authentication/infrastructure/contextadapter/high_school_directory.go
internal/authentication/infrastructure/contextadapter/grade_directory.go
internal/authentication/presentation/handler/registration_handler.go
internal/authentication/presentation/request/registration_request.go
```

### パスワードリセット編の担当

```
internal/authentication/context.go

internal/authentication/domain/event/password_reset_token_issued.go
internal/authentication/domain/service/password_reset_lifecycle_policy.go
internal/authentication/domain/service/reset_token_digester.go
internal/authentication/application/dto/change_password_dto.go
internal/authentication/application/dto/issue_password_setup_token_dto.go
internal/authentication/application/dto/request_password_reset_dto.go
internal/authentication/application/dto/verify_reset_token_dto.go
internal/authentication/application/usecase/change_password_usecase.go
internal/authentication/application/usecase/issue_password_setup_token_usecase.go
internal/authentication/application/usecase/request_password_reset_usecase.go
internal/authentication/application/usecase/verify_reset_token_usecase.go
internal/authentication/infrastructure/mail/auth_notifier.go
internal/authentication/infrastructure/security/devise_reset_token_digester.go
internal/authentication/presentation/handler/password_reset_handler.go
internal/authentication/presentation/request/password_reset_request.go
internal/authentication/presentation/routes.go
cmd/server/authentication_teacher_permission_reader.go
```

---

# 3. Domain層設計

本書は、複数のスライス編が使うDomainを扱う。スライス固有のDomain（`SignUpRoleRequirement`・`ProvisionalAccountActivationPolicy`等の各Domain Service・Domain Event）は、各スライス編で定義する。`PasswordResetToken` Entityと`ResetTokenValidityPeriod`は`Account`が保持・参照するため本書で定義する。

## Entity

### Account（`domain/entity/account.go`・`domain/entity/account_transition.go`）

- struct名: `Account`
- フィールド:

|フィールド|型|意味|
|-|-|-|
|`ID`|`uint`|アカウント（`users`テーブル行）の識別子|
|`Email`|`valueobject.Email`|ログインに用いるメールアドレス|
|`PasswordHash`|`string`|保存済みパスワードハッシュ（ハッシュアルゴリズム自体はInfrastructure層`PasswordHasher`が担う）|
|`UserRoleID`|`uint`|ロール（student/teacher/admin）を示す識別子|
|`JTI`|`string`|現在有効なセッション識別子|
|`HighSchoolID`|`*uint`|所属高校ID（student/teacherのみ設定、adminはnil）|
|`GradeID`|`*uint`|学年ID（student/teacherかつ生徒コード管理対象校でない場合のみ設定）|
|`StudentNumber`|`*valueobject.StudentNumber`|生徒コード（生徒コード管理対象校の生徒のみ設定、他はnil）|
|`PasswordResetRequired`|`bool`|`true`の間は「招待待ち」、`false`の間は「招待完了」を示す。`true`かつ`ActivatedAt`未設定の間は「仮登録」状態でもある（②「6. Entity設計」「10. 状態遷移図」）|
|`ActivatedAt`|`*time.Time`|仮アカウントが有効化された日時。生徒コードによる仮アカウントの有効化（`Activate`）でのみ設定し、通常登録（自己登録）では設定しない（未設定=nilのまま。Rails現行の自己登録が`activated_at`を設定しないことに合わせる。`user`②「20章」と同じ整理）|
|`DeletedAt`|`*time.Time`|論理削除日時（退会済みの場合に設定。②「11. Repository設計」の退会済み除外判定に用いる）|
|`ResetToken`|`*entity.PasswordResetToken`|発行中のパスワードリセットトークン（未発行時はnil）。トークン文字列そのものではなく、そのダイジェストを保持する（後述の`PasswordResetToken`）|

コーディング規約「5. ファイル設計」の150行目安に収めるため、責務で2ファイルに分ける。`account.go`には構造体・`NewAccount`・判定メソッド（`HasResetToken`・`IsProvisional`・`IsDeleted`・`IsInvitationPending`）を、`account_transition.go`には状態を変えるメソッド（`RotateJTI`・`UpdatePasswordHash`・`IssuePasswordResetToken`・`ConsumePasswordResetToken`・`CompleteInvitation`・`Activate`）を置く。同じpackage `entity`であり、公開メソッドは変わらない。

- 公開メソッド一覧（引数・戻り値のみ。ロジックは記述しない）:

|メソッド|引数|戻り値|責務|
|-|-|-|-|
|`NewAccount`|`(in NewAccountInput)`|`(*Account, error)`|不変条件を満たしたAccountを生成するファクトリ。引数が多いため、コーディング規約「関数の引数」に従い構造体`NewAccountInput`にまとめる。`NewAccountInput`は、`Account`の`ResetToken`を除く全フィールド（`ID`・`Email`・`PasswordHash`・`UserRoleID`・`JTI`・`HighSchoolID`・`GradeID`・`StudentNumber`・`PasswordResetRequired`・`ActivatedAt`・`DeletedAt`）を持つ|
|`RotateJTI`|`(newJTI string)`|`error`|ログアウト時に`jti`をローテーションし、以前のセッションを無効化する|
|`UpdatePasswordHash`|`(newHash string)`|`error`|パスワードリセット成功時にハッシュを更新する|
|`IssuePasswordResetToken`|`(tokenDigest string, issuedAt time.Time)`|`error`|リセットトークン（のダイジェスト）を発行し保持する|
|`ConsumePasswordResetToken`|`()`|`error`|リセットトークンを消費済み（nil化）にする|
|`HasResetToken`|`()`|`bool`|リセットトークンが発行済みかを判定する|
|`IsProvisional`|`()`|`bool`|`PasswordResetRequired`が真かつ`ActivatedAt`が未設定かどうかを判定する（②「10. 状態遷移図」の遷移条件をそのまま反映）|
|`IsDeleted`|`()`|`bool`|退会（論理削除）済みかどうかを判定する|
|`IsInvitationPending`|`()`|`bool`|`PasswordResetRequired`が真（招待待ち）かどうかを判定する（②「10. 状態遷移図」の招待状態）|
|`CompleteInvitation`|`(roleName string)`|`error`|パスワードの設定に成功したときに、招待待ちを解消して招待完了へ遷移させる。`roleName`が`teacher`または`student`の場合のみ`PasswordResetRequired`を偽にし、それ以外（`admin`を含む）は変更しない。既に招待完了（偽）の場合も変化しない。`roleName`が空の場合はエラーを返す（②「6. Entity設計」「10. 状態遷移図」）|
|`Activate`|`(now time.Time)`|`error`|仮登録状態から有効化済み状態へ遷移する（`IsProvisional()`が`false`の場合はエラーを返す）。氏名・氏名カナ等プロフィール項目の反映は本メソッドの責務としない（後述の②からの補足を参照）|

- 不変条件（ファクトリで保証する内容）:
  - `Email`は`valueobject.Email`型としてのみ保持され、生成時に形式検証済みであることが保証される
  - `PasswordHash`は空文字を許容しない
  - `UserRoleID`は0を許容しない（登録時にUserRoleRepositoryで存在確認済みの値のみを渡す）
  - `PasswordResetRequired`が`true`かつ`ActivatedAt`が非nilという組み合わせ（有効化済みなのに仮登録要求フラグが残っている状態）は不変条件違反として`NewAccount`がエラーを返す

> **②からの補足**: ②「5. Aggregate設計」はAccountのAggregate境界から「プロフィール情報（氏名・個人情報・住所等）」を明示的に除外している一方、②「6. Entity設計」はAccountの責務として「有効化時に入力内容（氏名・氏名カナ等）で自身を更新する」を挙げており、両者は文言上ややテンションがある。本書ではAggregate境界（5章）の方を優先し、`Account`構造体自体には`Name`/`NameKana`フィールドを持たせない。「自身を更新する」という6章の記述は、`Activate()`によるドメイン状態（`ActivatedAt`・`PasswordResetRequired`）の遷移と、氏名・氏名カナという非Aggregate項目のRepository経由での永続化（`AccountRepository.ActivateProvisionalAccount`の`ActivateAccountParams`、後述）が1つのUseCase処理内で一体的に行われることとして実装する。②の記載同士（5章のAggregate境界と6章の責務記述）を矛盾なく実装に落とし込むための判断である（推測ではなく、②の記載同士の整合を取るための判断）。

> **②からの補足**: ②「6. Entity設計」「10. 状態遷移図」は、パスワード設定の成功時に、管理者・教員・生徒の`password_reset_required`を偽にする招待待ち→招待完了の遷移を、Accountの責務として定めている。`Account`はロール名ではなく`UserRoleID`のみを保持するため、`CompleteInvitation`はロール名を引数に取り、UseCaseが`UserRoleRepository.FindByID`で取得した値を渡す構成とした。ロール名は`student` / `teacher` / `admin`の文字列（`SignUpRoleRequirement`と同じ値）とする。`Activate`（生徒コードによる有効化）も`PasswordResetRequired`を偽にするが、こちらは仮登録からの遷移としてロールを問わず`IsProvisional()`を前提とし、`CompleteInvitation`とは別の遷移である（②の記載を実装に落とし込むための判断。②が規定していない実装判断）。

### PasswordResetToken（`domain/entity/password_reset_token.go`）

- struct名: `PasswordResetToken`
- フィールド:

|フィールド|型|意味|
|-|-|-|
|`TokenDigest`|`string`|リセットトークンのダイジェスト。DBには生のトークンではなくダイジェストが保存される（Rails現行（Devise）と互換。②「6. Entity設計」の`PasswordResetToken`。ダイジェストの算出はパスワードリセット編の`ResetTokenDigester`が担う）|
|`IssuedAt`|`time.Time`|トークン発行日時|

- 公開メソッド一覧:

|メソッド|引数|戻り値|責務|
|-|-|-|-|
|`NewPasswordResetToken`|`(tokenDigest string, issuedAt time.Time)`|`(*PasswordResetToken, error)`|発行直後のトークンを生成するファクトリ|
|`IsValid`|`(now time.Time, period valueobject.ResetTokenValidityPeriod)`|`bool`|現在有効（期限内）かどうかを判定する|

- 不変条件: `TokenDigest`は空文字を許容しない。

## Value Object

### Email（`domain/valueobject/email.go`）

- struct名: `Email`
- フィールド: `value string`（非公開）
- 生成時に検証するルール: 前後の空白を取り除き、小文字に統一したうえで、メールアドレス形式（`@`をちょうど1つ含み、`@`の前後がともに空でなく、空白を含まない。Rails現行の Devise の`email_regexp`（`/\A[^@\s]+@[^@\s]+\z/`）と同じ）であること（②「7. Value Object設計」の`Email`。Rails現行のユーザー保存時の扱いに合わせる）
- 公開メソッド: `NewEmail(raw string) (Email, error)` / `(e Email) String() string`

### RawPassword（`domain/valueobject/raw_password.go`）

- struct名: `RawPassword`
- フィールド: `value string`（非公開）
- 生成時に検証するルール: 未入力でないこと。文字数は`NewRawPassword`では検証しない（ログインで使うため）
- 公開メソッド: `NewRawPassword(raw string) (RawPassword, error)` / `(p RawPassword) ValidateLength() error`（6文字以上128文字以内。登録・パスワードリセットのUseCaseだけが呼ぶ。文字数は`utf8.RuneCountInString`で数える）/ `(p RawPassword) Matches(confirmation RawPassword) bool` / `(p RawPassword) String() string`

### StudentNumber（`domain/valueobject/student_number.go`）

- struct名: `StudentNumber`
- フィールド: `schoolCode string`（非公開）, `body string`（非公開）
- 生成時に検証するルール: 「学校コード-コード本体」のハイフン区切り形式であり、学校コード・コード本体とも英大文字・数字のみであること（②「7. Value Object設計」）
- 公開メソッド:
  - `NewStudentNumber(raw string) (StudentNumber, error)`
  - `(s StudentNumber) SchoolCode() string`
  - `(s StudentNumber) String() string`
  - `(s StudentNumber) MatchesSchoolCode(schoolCode string) bool`

> **②からの補足**: ②「15. Validation設計」の「バリデーション仕様」表では、`student_number`のフォーマットチェック自体はPresentation層の責務とされている。本Value Objectは、Presentationのチェックをすり抜けた不正な形式がDomain層に到達しないための多重防御（defense in depth）として、Domain側でも独立して形式検証を行う構成とする。フォーマット不正時のエラーはEmail/RawPasswordと同様、Domain Errorのセンチネル変数としては定義せず、`NewStudentNumber`が返す通常のerrorとして扱う（②に個別のセンチネルエラー名の指定がないため、Email/RawPasswordの既存方針に合わせた実装判断。②が規定していない実装判断）。

### ResetTokenValidityPeriod（`domain/valueobject/reset_token_validity_period.go`）

- struct名: `ResetTokenValidityPeriod`
- フィールド: `duration time.Duration`（非公開）
- 生成時に検証するルール: 正の時間であること。本機能で使う値は、発行から**6時間**である（②「7. Value Object設計」。Rails現行仕様書「5. API / 処理詳細」`PasswordResetsController#create`）。値は`NewResetTokenValidityPeriod`の呼び出し側（`context.go`）が1箇所で指定する
- 公開メソッド: `NewResetTokenValidityPeriod(d time.Duration) (ResetTokenValidityPeriod, error)` / `(p ResetTokenValidityPeriod) IsExpired(issuedAt, now time.Time) bool`

②「7. Value Object設計」の方針どおり、`jti`は単なるUUID文字列として`Account.JTI string`にそのまま保持し、Value Object化しない。

## Repository Interface

本Contextが自らクエリを発行して読み書きするRepository Interfaceのみを`domain/repository/`に置く。他Context（`profile`・`master-data`）の参照手段は`dependency.go`に置く（「2. ディレクトリ構成」）。

### AccountRepository（`domain/repository/account_repository.go`）

|メソッド|引数|戻り値|責務|
|-|-|-|-|
|`FindByID`|`(ctx context.Context, id uint)`|`(*entity.Account, error)`|IDによる一意検索（`GetCurrentUserUseCase`・`VerifyAccessTokenUseCase`用）。退会（論理削除）済み・不存在の場合は`ErrAccountNotFound`を返す|
|`FindByEmail`|`(ctx context.Context, email valueobject.Email)`|`(*entity.Account, error)`|メールアドレスによる一意検索（ログイン時・パスワードリセットリクエスト時）。退会（論理削除）済みアカウントを除外する（②「11. Repository設計」。Rails現行どおり）。不存在・退会済みの場合は`ErrAccountNotFound`を返す|
|`FindByResetToken`|`(ctx context.Context, tokenDigest string)`|`(*entity.Account, error)`|リセットトークンの**ダイジェスト**による検索（トークン検証・パスワード更新時）。退会済みを除外する条件は持たない（Rails現行の検索と同じ）|
|`FindByStudentNumber`|`(ctx context.Context, studentNumber string)`|`(*entity.Account, error)`|生徒コードによる仮アカウント検索（新規登録時の仮アカウント特定。②「11. Repository設計」）。退会済みを除外する|
|`Create`|`(ctx context.Context, params CreateAccountParams)`|`(*entity.Account, error)`|アカウントの新規作成（通常登録＝本人による自己登録時。招待による作成は`user` Contextが行い、本メソッドは行わない）。`CreateAccountParams`にName/NameKanaを含む|
|`ActivateProvisionalAccount`|`(ctx context.Context, accountID uint, params ActivateAccountParams)`|`error`|仮アカウントを入力内容で更新し、`activated_at`を設定する（②「12. UseCase設計」の仮アカウント有効化フロー）|
|`UpdateJTI`|`(ctx context.Context, accountID uint, newJTI string)`|`error`|`jti`の更新（ログアウト時）|
|`SaveResetToken`|`(ctx context.Context, accountID uint, tokenDigest string, issuedAt time.Time)`|`error`|リセットトークン発行情報（ダイジェストと発行日時）の保存|
|`UpdatePasswordAndConsumeResetToken`|`(ctx context.Context, accountID uint, newPasswordHash string, passwordResetRequired bool)`|`error`|パスワードハッシュ更新とリセットトークン消費（クリア）に加え、招待状態（`passwordResetRequired`。`Account.CompleteInvitation`適用後の値）の反映を1操作で行う|

`CreateAccountParams`のフィールド: `Email valueobject.Email`, `PasswordHash string`, `UserRoleID uint`, `HighSchoolID *uint`, `GradeID *uint`, `Name string`, `NameKana string`

`ActivateAccountParams`のフィールド: `Email valueobject.Email`, `PasswordHash string`, `Name string`, `NameKana string`, `ActivatedAt time.Time`

### UserRoleRepository（`domain/repository/user_role_repository.go`）

|メソッド|引数|戻り値|責務|
|-|-|-|-|
|`FindByName`|`(ctx context.Context, name string)`|`(id uint, found bool, err error)`|ロール名による存在確認とID取得（登録時）。対象は`student`・`teacher`・`admin`のみで、`guardian`は`found == false`|
|`FindByID`|`(ctx context.Context, id uint)`|`(name string, found bool, err error)`|IDによるロール名取得。対象は`student`・`teacher`・`admin`のみで、`guardian`は`found == false`|

`user_roles.name`はDBでは整数で保持される（`admin`=0・`student`=1・`teacher`=2・`guardian`=3。Rails現行仕様書「6. データモデル」）。`UserRoleRepository`の実装が整数とロール名の対応を持ち、呼び出し側（UseCase・Domain）には名前の文字列だけを見せる。

## Domain Service

### CredentialVerificationService（`domain/service/credential_verification_service.go`）

- struct名: `CredentialVerificationService`
- 依存: `PasswordHasher`（同ファイルまたは`password_hasher.go`で定義するinterface）
- メソッドシグネチャ:
  - `NewCredentialVerificationService(hasher PasswordHasher) *CredentialVerificationService`
  - `(s *CredentialVerificationService) Verify(account *entity.Account, raw valueobject.RawPassword) error`
- 責務: 入力された`RawPassword`とAccountのパスワードハッシュを照合し、失敗時は`domain/errors.ErrInvalidCredentials`相当を返す

### PasswordHasher（`domain/service/password_hasher.go`）

- interface名: `PasswordHasher`
- メソッドシグネチャ:
  - `Hash(raw string) (string, error)`
  - `Verify(hash, raw string) (bool, error)`

> **②からの補足**: コーディング規約「7. インターフェース」の「利用側で定義する」方針に従い、利用側であるdomain/serviceパッケージにinterfaceを定義した（②に配置場所の明記はないが、コーディング規約が利用側定義を定めている）。

## Domain Error

`domain/errors/errors.go`に、`errors.New`によるセンチネルエラー変数として定義する（②「17. Error設計」のDomain Errorに対応）。

|変数名|発生条件|
|-|-|
|`ErrInvalidCredentials`|メールアドレスまたはパスワードが不一致（ユーザー不存在の場合も同一エラーとして扱う）|
|`ErrAccountNotFound`|`AccountRepository.FindByID`・`FindByEmail`が、一致するアカウントを見つけられない（退会済みを含む）。アクセストークンの検証では「無効」、ログインでは`ErrInvalidCredentials`として扱う|
|`ErrInvalidRole`|指定されたロール名が存在しない（`guardian`を含む。②「19. API仕様」の`guardian`の扱い）|
|`ErrEmailAlreadyTaken`|登録時、メールアドレスが既存ユーザーと重複している|
|`ErrRegistrationRequirementNotMet`|ロール別必須項目（高校・学年・生徒コード）の欠如、または指定IDが実在しない|
|`ErrPasswordConfirmationMismatch`|パスワードと確認用パスワードが一致しない|
|`ErrPasswordTooShort`|パスワードが6文字未満（メッセージ: 「パスワードは6文字以上で入力してください」）|
|`ErrPasswordTooLong`|パスワードが128文字超（メッセージ: 「パスワードは128文字以内で入力してください」）|
|`ErrResetTokenNotFound`|リセットトークンに一致するアカウントが存在しない|
|`ErrResetTokenExpired`|リセットトークンが有効期限切れ|
|`ErrResetTokenNotIssued`|リセットトークンが発行されていない状態での消費操作|
|`ErrProvisionalAccountNotFound`|生徒コードに一致する仮アカウントが存在しない|
|`ErrProvisionalAccountAlreadyActivated`|生徒コードに一致するアカウントが既に有効化済み|
|`ErrStudentNumberSchoolMismatch`|生徒コードに含まれる学校コード、または仮アカウントの所属高校が、選択高校と不一致|

---

# 4. クラス図

```mermaid
classDiagram
    class Account {
        -uint ID
        -valueobject.Email Email
        -string PasswordHash
        -uint UserRoleID
        -string JTI
        -*uint HighSchoolID
        -*uint GradeID
        -*valueobject.StudentNumber StudentNumber
        -bool PasswordResetRequired
        -*time.Time ActivatedAt
        -*time.Time DeletedAt
        -*entity.PasswordResetToken ResetToken
        +NewAccount(in NewAccountInput) (*Account, error)
        +RotateJTI(newJTI string) error
        +UpdatePasswordHash(newHash string) error
        +IssuePasswordResetToken(tokenDigest string, issuedAt time.Time) error
        +ConsumePasswordResetToken() error
        +HasResetToken() bool
        +IsProvisional() bool
        +IsDeleted() bool
        +IsInvitationPending() bool
        +CompleteInvitation(roleName string) error
        +Activate(now time.Time) error
    }
    class PasswordResetToken {
        -string TokenDigest
        -time.Time IssuedAt
        +NewPasswordResetToken(tokenDigest string, issuedAt time.Time) (*PasswordResetToken, error)
        +IsValid(now time.Time, period ResetTokenValidityPeriod) bool
    }
    class Email {
        <<ValueObject>>
        -string value
        +NewEmail(raw string) (Email, error)
        +String() string
    }
    class RawPassword {
        <<ValueObject>>
        -string value
        +NewRawPassword(raw string) (RawPassword, error)
        +Matches(confirmation RawPassword) bool
    }
    class ResetTokenValidityPeriod {
        <<ValueObject>>
        -time.Duration duration
        +IsExpired(issuedAt, now time.Time) bool
    }
    class SignUpRoleRequirement {
        <<ValueObject>>
        -string roleName
        +RequiresHighSchool() bool
        +RequiresGrade(highSchoolIsCSVManaged bool) bool
        +RequiresStudentNumber(highSchoolIsCSVManaged bool) bool
    }
    class StudentNumber {
        <<ValueObject>>
        -string schoolCode
        -string body
        +NewStudentNumber(raw string) (StudentNumber, error)
        +SchoolCode() string
        +MatchesSchoolCode(schoolCode string) bool
    }
    class AccountRepository {
        <<interface>>
        +FindByID(ctx, id) (*Account, error)
        +FindByEmail(ctx, email) (*Account, error)
        +FindByResetToken(ctx, tokenDigest) (*Account, error)
        +FindByStudentNumber(ctx, studentNumber) (*Account, error)
        +Create(ctx, params) (*Account, error)
        +ActivateProvisionalAccount(ctx, accountID, params) error
        +UpdateJTI(ctx, accountID, newJTI) error
        +SaveResetToken(ctx, accountID, tokenDigest, issuedAt) error
        +UpdatePasswordAndConsumeResetToken(ctx, accountID, newHash, passwordResetRequired) error
    }
    class UserRoleRepository {
        <<interface>>
        +FindByName(ctx, name) (uint, bool, error)
        +FindByID(ctx, id) (string, bool, error)
    }
    class HighSchoolDirectory {
        <<interface>>
        +ExistsHighSchool(ctx, id) (bool, error)
        +FindHighSchoolByID(ctx, id) (HighSchoolSummary, bool, error)
    }
    class GradeDirectory {
        <<interface>>
        +ExistsGradeInHighSchool(ctx, highSchoolID, gradeID) (bool, error)
        +FindGradeByID(ctx, id) (GradeSummary, bool, error)
    }
    class CredentialVerificationService {
        <<DomainService>>
        +Verify(account, rawPassword) error
    }
    class RegistrationEligibilityPolicy {
        <<DomainService>>
        +Validate(requirement, highSchoolID, gradeID, studentNumber, highSchoolExists, gradeExists, isCSVManaged) error
    }
    class ProvisionalAccountActivationPolicy {
        <<DomainService>>
        +Authorize(account, studentNumber, highSchoolSchoolCode) error
    }
    class PasswordResetLifecyclePolicy {
        <<DomainService>>
        +CanConsume(token, now, period) error
    }

    Account "1" *-- "0..1" PasswordResetToken : 保持
    Account --> Email : 保持
    Account --> StudentNumber : 保持(任意)
    PasswordResetToken --> ResetTokenValidityPeriod : 有効期間を参照
    CredentialVerificationService ..> Account : 照合
    RegistrationEligibilityPolicy ..> SignUpRoleRequirement : 判定に利用
    ProvisionalAccountActivationPolicy ..> StudentNumber : 学校コード照合
    ProvisionalAccountActivationPolicy ..> Account : 仮アカウント状態判定
    PasswordResetLifecyclePolicy ..> PasswordResetToken : 状態判定
    AccountRepository ..> Account : 入出力
```

②のクラス図（②9章）は業務概念の関係を示すのみだが、本図はGoのstruct/interfaceとして実際に定義するフィールド・メソッドシグネチャまで具体化した。`HighSchoolDirectory`・`GradeDirectory`・`ProfileReader`は本Contextが所有するEntityを扱わず、他Contextの公開操作を呼ぶためのインターフェースである。`dependency.go`に置く（「2. ディレクトリ構成」）。

---

# 5. 状態遷移図

## Account（招待状態）

```mermaid
stateDiagram-v2
    [*] --> InvitationPending : 招待による作成(本Context外。userの作成操作)
    [*] --> InvitationCompleted : NewAccount(通常登録=自己登録)
    InvitationPending --> InvitationCompleted : CompleteInvitation(roleName)(ChangePasswordUseCase。管理者・教員・生徒)
    InvitationPending --> InvitationCompleted : Activate()(RegisterUseCaseの仮アカウント有効化分岐)

    note right of InvitationPending
        管理者は、パスワードを設定しても
        招待待ちのまま遷移しない
    end note
```

遷移条件:

- `InvitationPending`は`Account.IsInvitationPending()`（`PasswordResetRequired == true`）が`true`であることに対応する。`user` Contextが招待による作成時に設定するものであり、招待による作成の起点は本Contextではない
- `InvitationCompleted`は`PasswordResetRequired == false`であることに対応する。通常登録（自己登録）で作成されたアカウントと、招待待ちにしない指定で`user` Contextが作成した教員は、この状態で始まる
- `InvitationPending`から`InvitationCompleted`への遷移は次の2つである
  - `Account.CompleteInvitation(roleName)`: `ChangePasswordUseCase`が、トークンの有効性判定の後、永続化の前に、アカウントのロール名（`UserRoleRepository.FindByID`で取得）を渡して呼ぶ。`roleName`が`teacher`または`student`の場合のみ`PasswordResetRequired`を偽にし、`admin`の場合は変更しない。結果は`AccountRepository.UpdatePasswordAndConsumeResetToken`の`passwordResetRequired`引数として、パスワードハッシュ更新・トークン消費と同一のトランザクションで永続化される。パスワードリセットと招待メールのリンクからのパスワード設定は同じ操作であるため、どちらの経路でもこの遷移が起きる
  - `Account.Activate(now)`: 下記「Account（仮登録・有効化状態）」の遷移
- `InvitationCompleted`から`InvitationPending`へ戻る遷移はない
- `Provisional`（下記）は、`InvitationPending`のうち`ActivatedAt == nil`のアカウントである。`CompleteInvitation`によって`InvitationCompleted`になったアカウントは、`ActivatedAt == nil`でも`PasswordResetRequired == false`のため`Provisional`ではなく、`ProvisionalAccountActivationPolicy.Authorize`が`ErrProvisionalAccountAlreadyActivated`を返す（②「6. Entity設計」）

## Account（仮登録・有効化状態）

```mermaid
stateDiagram-v2
    [*] --> Active : NewAccount(通常登録, ActivatedAtは未設定のまま)
    [*] --> Provisional : 生徒アカウントの招待による作成(本Context外。userのCreateStudentAccount)
    Provisional --> Active : Activate()(RegisterUseCaseの仮アカウント有効化分岐)
```

遷移条件:

- `Provisional`は`Account.IsProvisional()`（`PasswordResetRequired == true && ActivatedAt == nil`）が`true`であることに対応する
- `Active`は`Account.IsProvisional()`が`false`であることに対応する。通常登録（自己登録）で作成されたアカウントは`ActivatedAt == nil`のまま`Active`で始まり（`AccountRepository.Create`は`activated_at`を設定しない）、`Activate(now)`を経たアカウントは`ActivatedAt`が設定された`Active`になる。`Active`かどうかを`ActivatedAt`の有無で判定してはならない
- `Provisional`から`Active`への遷移は`Account.Activate(now)`が担い、`ProvisionalAccountActivationPolicy.Authorize`による事前判定（学校コード一致等）を通過した場合のみ呼び出される
- `Provisional`状態のアカウントの作成自体（`[*] --> Provisional`）は本Contextの操作範囲外であり、`user` Contextの`CreateStudentAccount`（生徒CSVインポート・教師による生徒の単体登録が呼ぶ）が担う

## PasswordResetToken

```mermaid
stateDiagram-v2
    [*] --> Issued : IssuePasswordResetToken()
    Issued --> Expired : ResetTokenValidityPeriod.IsExpired()がtrueと判定
    Issued --> Consumed : ConsumePasswordResetToken()
    Expired --> [*]
    Consumed --> [*]
```

遷移条件:

- `Issued`は`RequestPasswordResetUseCase`・`IssuePasswordSetupTokenUseCase`が`Account.IssuePasswordResetToken`経由で生成する。前者は`AccountRepository.FindByEmail`（退会済みを除外）で対象アカウントを発見できた場合にのみ行う
- `Expired`は`PasswordResetToken.IsValid` / `PasswordResetLifecyclePolicy.CanConsume`が発行から`ResetTokenValidityPeriod`を超えたと判定した時点で扱われる（永続化された専用ステータス値は持たない）
- `Consumed`は`Account.ConsumePasswordResetToken()`によりトークン・発行日時をクリアすることで表現される

`jti`は単純な値のローテーションであり、複数の状態を持つ概念ではないため状態遷移図としては可視化しない。

---

# 6. Application層設計

本書は、複数のスライス編が使う共通のApplication要素（`UserDetail` DTO・`UserDetailAssembler`・`UnauthorizedError`）を扱う。UseCaseとそのDTOはスライス編で定義する。

## UserDetail（`application/dto/user_detail_dto.go`）

ログイン・登録・`GET /api/v1/me`が返す「ユーザー情報一式」（①「ユーザー情報の項目」、②「19. API仕様」）を表すDTOである。3つのUseCaseの結果（`LoginResult`・`RegisterResult`・`GetCurrentUserResult`）が保持する。

|フィールド|型|内容|
|-|-|-|
|`AccountID`|`uint`|ユーザーid|
|`Email`|`string`|メールアドレス|
|`RoleID`・`RoleName`|`uint`・`string`|ロール（`admin` / `student` / `teacher`）|
|`AccountLinked`|`*bool`|生徒のみ`account.StudentNumber != nil`。生徒以外は`nil`|
|`HighSchool`|`*dependency.HighSchoolSummary`|所属高校。未設定は`nil`|
|`Grade`|`*dependency.GradeSummary`|学年。未設定は`nil`|
|`Profile`|`dependency.ProfileSummary`|氏名・氏名カナ・個人情報・住所・`profile_completed`|
|`TeacherPermission`|`*dependency.TeacherPermissionSummary`|教員のみ。権限設定が無い場合・教員以外は`nil`|

## UserDetailAssembler（`application/usecase/user_detail_assembler.go`）

- struct名: `UserDetailAssembler`
- コンストラクタが受け取る依存: `dependency.HighSchoolDirectory`, `dependency.GradeDirectory`, `dependency.ProfileReader`, `dependency.TeacherPermissionReader`
- 公開メソッド: `(a *UserDetailAssembler) Assemble(ctx context.Context, account *entity.Account, roleName string) (dto.UserDetail, error)`
- 処理ステップ:
  1. `account.HighSchoolID` / `account.GradeID`が設定されている場合のみ`HighSchoolDirectory.FindHighSchoolByID` / `GradeDirectory.FindGradeByID`を呼ぶ
  2. `ProfileReader.FindProfileSummary(ctx, account.ID)`で氏名・個人情報・住所・`profile_completed`を取得する
  3. `roleName == "teacher"`の場合のみ`TeacherPermissionReader.FindTeacherPermission(ctx, account.ID)`を呼ぶ
  4. `roleName == "student"`の場合のみ`AccountLinked`を`account.StudentNumber != nil`で設定する
  5. `dto.UserDetail`を返す
- トランザクション境界: なし（読み取りのみ）。`RegisterUseCase`は、アカウント作成のトランザクションをCommitした後に呼ぶ
- 利用するUseCase: `LoginUseCase`・`RegisterUseCase`・`GetCurrentUserUseCase`（ログイン・登録・`GET /api/v1/me`が同じ形式を返すため、合成を1か所に集約する）

## UnauthorizedError（`application/usecase/unauthorized_error.go`）

- 型: `UnauthorizedError`（`apperror.AppError`を実装する）。`StatusCode()`は401、`LogLevel()`は`slog.LevelInfo`、`Error()`は生成時に渡したメッセージ
- コンストラクタ: `NewUnauthorizedError(message string) *UnauthorizedError`
- 置き場所と理由: Rails現行が422以外（401）を返すエラーであるため、アーキテクチャ規約「12. Error変換パターン（AppError）」の「ステータスが`422`以外になるバリデーションエラー」に従い、`internal/shared/apperror/`には置かず、返す本Context内に定義する
- 利用箇所: `LoginUseCase`（`ErrInvalidCredentials`を変換。メッセージは「メールアドレスまたはパスワードが違います」）、`VerifyResetTokenUseCase`（`ErrResetTokenExpired`を変換。メッセージは「トークンの有効期限が切れています。」）

|UseCase|担当文書|
|-|-|
|LoginUseCase / LogoutUseCase / GetCurrentUserUseCase|`2_セッション`|
|RegisterUseCase|`3_登録`|
|RequestPasswordResetUseCase / ChangePasswordUseCase / VerifyResetTokenUseCase|`4_パスワードリセット`|

---

# 7. シーケンス図・処理フロー図

本書では扱わない。エンドポイントごとのシーケンス図・処理フロー図はスライス編に記載する。

本書が定めるDomain層・Infrastructure層・`dependency.go`が、スライス編のUseCaseからどう呼ばれるかは各スライス編を参照する。

---

# 8. Infrastructure層設計

本書は、複数のスライス編が使う共通Infrastructureを扱う。スライス固有のもの（`JWTTokenIssuer`・`SecureTokenGenerator`・`ProfileReader`実装・`HighSchoolDirectory`実装・`GradeDirectory`実装・`DeviseResetTokenDigester`・`AuthNotifier`）は、各スライス編で定義する（「2. ディレクトリ構成」）。

## Repository実装（`infrastructure/gormrepo/`）

### AccountRepository実装（`infrastructure/gormrepo/account_repository.go`・`infrastructure/gormrepo/account_repository_command.go`）

コーディング規約「5. ファイル設計」の150行目安に収めるため、責務で2ファイルに分ける。`account_repository.go`には構造体・コンストラクタ・検索系（`FindByID`・`FindByEmail`・`FindByResetToken`・`FindByStudentNumber`）・Entityへの変換を、`account_repository_command.go`には書き込み系（`Create`・`ActivateProvisionalAccount`・`UpdateJTI`・`SaveResetToken`・`UpdatePasswordAndConsumeResetToken`）を置く。同じpackage `gormrepo`であり、公開メソッドは変わらない。

- 実装struct名: 非公開struct（例: `accountRepository`）+ コンストラクタ`NewAccountRepository(db *gorm.DB) repository.AccountRepository`（アーキテクチャ規約「8. 命名規約（アーキテクチャレベル）」により`Impl`接尾辞を付けない）
- 対応するGORMモデル: `UserModel`（`infrastructure/gormrepo/user_model.go`）
- 各メソッドで発行するクエリ内容:

|メソッド|条件|備考|
|-|-|-|
|`FindByID`|`id = ? AND deleted_at IS NULL`で1件検索|`deleted_at`を明示的に条件へ加える（`UserModel.DeletedAt`が`*time.Time`のため。「15. GORM / DBクエリ設計」）|
|`FindByEmail`|`email = ? AND deleted_at IS NULL`で1件検索|退会済みを除外する（Rails現行の`User.active`）|
|`FindByResetToken`|`reset_password_token = ?`（引数はダイジェスト）で1件検索|`deleted_at`の条件は付けない（Rails現行の`with_reset_password_token`と同じ）|
|`FindByStudentNumber`|`student_number = ? AND deleted_at IS NULL`で1件検索|退会済みを除外する（Rails現行の`User.active.find_by(student_number:)`）|
|`Create`|`users`テーブルへ1件INSERT相当の作成|`CreateAccountParams`の全フィールドを反映する。`activated_at`は設定しない（未設定のまま作成する）。自己登録のみで使用する（招待による作成は`user` Contextが行う）|
|`ActivateProvisionalAccount`|`id = ?`条件で`email`・`encrypted_password`・`name`・`name_kana`・`activated_at`・`password_reset_required`（falseへ）を更新|
|`UpdateJTI`|`id = ?`条件で`jti`カラムのみ更新|
|`SaveResetToken`|`id = ?`条件で`reset_password_token`（ダイジェスト）, `reset_password_sent_at`を更新|
|`UpdatePasswordAndConsumeResetToken`|`id = ?`条件で`encrypted_password`を更新し、同時に`reset_password_token`, `reset_password_sent_at`をNULLへ更新し、引数`passwordResetRequired`の値を`password_reset_required`へ反映する|`ChangePasswordUseCase`が`Account.CompleteInvitation`適用後の値を渡す（教員・生徒は偽。管理者は現在の値のまま）。3つの更新は1回のUPDATEで行う|

- Entity ⇔ GORMモデルの変換方針: `UserModel`から`entity.Account` / `entity.PasswordResetToken`への変換関数（`toEntity`）、逆方向の変換関数（`toModel`）をrepository実装内の非公開関数として用意する。`Email`変換時は`valueobject.NewEmail`、`StudentNumber`変換時は`valueobject.NewStudentNumber`を通し、DBに不正な形式が入っていた場合はInfrastructure Errorとして扱う。

> **②からの補足**: ログインの検索を含め、メールアドレスによる検索は退会済みを除外する（②「11. Repository設計」。Rails現行の`Auth::LoginService`・`PasswordResetsController#create`がいずれも退会していないユーザーのみを検索する。Rails現行仕様書「5. API / 処理詳細」）。`FindByResetToken`のみ、Rails現行の検索が退会済みを除外しないため、除外条件を付けない。Gorm規約「0. 本プロジェクトでの採用方針」の論理削除の定め（削除操作を持たないContextは`gorm.DeletedAt`を使わない）により、`UserModel.DeletedAt`は`*time.Time`とし、除外が必要なクエリで`deleted_at IS NULL`を明示する（本Contextは`users`の削除操作を持たない）。

### UserRoleRepository実装（`infrastructure/gormrepo/user_role_repository.go`）

- 対応するGORMモデル: `UserRoleModel`（本Contextが所有する`user_roles`テーブル）に対し、`id = ?`（または`name = ?`）による存在確認・ロール名取得クエリのみを発行する。業務ルール判定は持たない。

## 認証技術アダプタ

|実装対象|呼び出し元|実装方針|
|-|-|-|
|`BcryptPasswordHasher`（`infrastructure/security/bcrypt_password_hasher.go`）|`domain/service.CredentialVerificationService`、`RegisterUseCase`、`ChangePasswordUseCase`|`domain/service.PasswordHasher`インターフェースを実装する。ハッシュ方式は、Rails現行のbcrypt・コスト12・pepperなし（既存の`internal/shared/password`と同じ）。既存ユーザーの再ログインに影響しないよう、既存のハッシュと互換にする（①「5. API / 処理詳細」`SessionsController#create`）。`Hash`は`internal/shared/password.Hash`へ委譲し、`Verify`のみ本実装で行う（②「3. Bounded Context」: ハッシュ化は`internal/shared/password`）。bcryptが扱うのは先頭72バイトまでで、Rails（bcrypt-ruby 3.1.22）は72バイトを超える平文をエラーにせず先頭72バイトで扱う（②からの補足。実測）ため、`Hash`・`Verify`とも平文をバイト列として先頭72バイトに切り詰める|

`JWTTokenIssuer`・`SecureTokenGenerator`はセッション編、`ResetTokenDigester`の実装（`DeviseResetTokenDigester`）はパスワードリセット編で扱う。

## 外部連携実装

`AuthNotifier`（メール通知）はパスワードリセット編で扱う。`cache/`・`queue/`は対象外（②「18. Domain Event」の非同期送信はベストエフォート方針であり、`jobs`テーブル基盤を使わない。「2. ディレクトリ構成」）。

## 依存関係の組み立て（`context.go`）

`context.go`は全スライスのUseCaseを組み立てるため、パスワードリセット編が担当する（「2. ディレクトリ構成」の「文書の担当」）。組み立ての内容・`NewContext`のシグネチャ・他Contextへ公開する操作（`VerifyAccessToken`・`IssuePasswordSetupToken`）は、パスワードリセット編の「8. Infrastructure層設計」に記載する。基盤編が定める依存の宣言（`application/dependency.go`）と、`currentuser.User`・`AuthMiddleware`の仕様（「13. Authorization実装方針」）は、その前提となる。

---

# 9. Presentation層設計

本書は、複数のスライス編が使う共通Presentation（Response DTO・Routing）を扱う。Handler・Request DTOはスライス編で定義する（「2. ディレクトリ構成」）。

## Response DTO（共通、`presentation/response/`）

|struct名|フィールドと型|
|-|-|
|`UserResponse`|`ID uint`(`id`), `Name string`(`name`), `NameKana string`(`name_kana`), `Email string`(`email`), `ProfileCompleted bool`(`profile_completed`), `AccountLinked *bool`(`account_linked`), `UserPersonalInfo *UserPersonalInfoResponse`(`user_personal_info`), `TeacherPermission *TeacherPermissionResponse`(`teacher_permission`), `UserRole UserRoleResponse`(`user_role`), `HighSchool *HighSchoolResponse`(`high_school`), `Address *AddressResponse`(`address`), `Grade *GradeResponse`(`grade`)。ログイン・登録・`GET /api/v1/me`のすべてで共通。`dto.UserDetail`から組み立てる（①「ユーザー情報の項目」、②「19. API仕様」）|
|`UserEnvelope`|`User UserResponse`(`user`)。ログイン・`GET /api/v1/me`の最上位の形（`{"user": {...}}`）。登録は`UserResponse`をそのまま返す（最上位のキーなし）。`user_response.go`に`UserResponse`と同居させる（①「5. API / 処理詳細」、②「19. API仕様」）|
|`UserPersonalInfoResponse`|`ID uint`(`id`), `PhoneNumber *string`(`phone_number`), `Birthday *string`(`birthday`。`2006-01-02`形式。Railsの`date`型の出力), `Gender *string`(`gender`)。未登録の場合、`UserResponse.UserPersonalInfo`は`null`|
|`TeacherPermissionResponse`|`ID uint`(`id`), `GradeScope string`(`grade_scope`), `ManageOtherTeachers bool`(`manage_other_teachers`)。権限設定が無い場合は`null`|
|`UserRoleResponse`|`ID uint`(`id`), `Name string`(`name`)|
|`HighSchoolResponse`|`ID uint`(`id`), `Name string`(`name`), `CSVManaged bool`(`csv_managed`)|
|`AddressResponse`|`ID uint`(`id`), `PostalCode string`(`postal_code`), `City string`(`city`), `Town *string`(`town`), `Prefecture *PrefectureResponse`(`prefecture`。都道府県が未設定の住所では`null`。`ID uint`(`id`), `Name string`(`name`))|
|`GradeResponse`|`ID uint`(`id`), `Year int`(`year`), `DisplayName string`(`display_name`)|
|`MessageResponse`|`Message string`|

> **②からの補足**: 旧版は`LoginResponse` / `RegisterResponse`を別structとして定義していたが、②「19. API仕様」が「ログイン・登録・`GET /api/v1/me`のResponseはすべて同形式のユーザー情報一式」と明記しているため、`UserResponse`という単一のstructに統合した（②の記載をより正確に反映するための実装判断）。

Handler・Request DTOは各スライス編を参照する。

|Handler|担当文書|担当するエンドポイント|
|-|-|-|
|`SessionHandler`・`CurrentUserHandler`|`2_セッション`|POST /api/v1/user/login・DELETE /api/v1/user/logout・GET /api/v1/me|
|`RegistrationHandler`|`3_登録`|POST /api/v1/student/signup・POST /api/v1/teacher/signup・POST /api/v1/admin/signup（ロールは`user.user_role_name`で決まり、パスには依存しない。①②）|
|`PasswordResetHandler`|`4_パスワードリセット`|POST /api/v1/password/reset/request・PATCH /api/v1/password/reset・POST /api/v1/password/verify|

## Routing（`presentation/routes.go`）

`routes.go`は全スライスのHandlerを参照するため、パスワードリセット編が担当する（「2. ディレクトリ構成」の「文書の担当」）。登録するルート一覧とCSRF検証の適用範囲は、パスワードリセット編の「9. Presentation層設計」に記載する。

---

# 10. API仕様

本書では扱わない。エンドポイントごとのAPI仕様（Request/Response・Status Code・Errorケース）はスライス編に記載する。

|Method|Path|正常系|担当文書|
|-|-|-|-|
|POST|/api/v1/user/login|200|`2_セッション`|
|DELETE|/api/v1/user/logout|200|`2_セッション`|
|GET|/api/v1/me|200|`2_セッション`|
|POST|/api/v1/student/signup・/api/v1/teacher/signup・/api/v1/admin/signup|201|`3_登録`|
|POST|/api/v1/password/reset/request|200|`4_パスワードリセット`|
|PATCH|/api/v1/password/reset|200|`4_パスワードリセット`|
|POST|/api/v1/password/verify|200|`4_パスワードリセット`|

---

# 11. Transaction実装方針

## Transaction開始箇所

②「14. Transaction設計」により、UseCaseの開始時（読み取り専用UseCaseを除く）にトランザクションを開始する。実装機構はアーキテクチャ規約「11. Transaction実装パターン（TransactionManager）」の標準パターンにそのまま従う（本機能個別の推測を要しない）。

- interface名: `transaction.Manager`（`internal/shared/transaction`。規約「11. Transaction実装パターン（TransactionManager）」のとおり、本Contextでは定義せず共通のものを使う）
- メソッドシグネチャ: `WithinTransaction(ctx context.Context, fn func(ctx context.Context) error) error`
- 実装: `internal/shared/transaction/gormtx`。本Contextでは実装しない
- Repository実装は`gormtx.DBFromContext(ctx, r.db)`でトランザクション用のコネクションを取り出す（規約「11. Transaction実装パターン（TransactionManager）」）

## Transaction終了箇所（Commit / Rollback条件）

|UseCase|終了箇所|
|-|-|
|LogoutUseCase|`AccountRepository.UpdateJTI`完了時点でCommit、エラー時Rollback|
|RegisterUseCase（通常登録パス）|`AccountRepository.Create`完了時点でCommit、途中の存在確認失敗・作成失敗時はRollback|
|RegisterUseCase（仮アカウント有効化パス）|`AccountRepository.ActivateProvisionalAccount`完了時点でCommit、`ProvisionalAccountActivationPolicy.Authorize`違反・対象未検出時はRollback（`AccountActivationNotifier`の呼び出しと`UserDetailAssembler.Assemble`の実行はCommit後に行い、トランザクションのスコープ外とする）|
|RequestPasswordResetUseCase|`AccountRepository.SaveResetToken`完了時点でCommit（対象ユーザーが存在する場合のみトランザクションを使用）|
|ChangePasswordUseCase|トークンの検索・有効性判定から`AccountRepository.UpdatePasswordAndConsumeResetToken`（パスワードハッシュ更新・トークン消費・招待状態の反映）までを1つの`WithinTransaction`内で行い、完了時点でCommit、トークン検証失敗時はRollback|
|IssuePasswordSetupTokenUseCase|`AccountRepository.SaveResetToken`完了時点でCommit（呼び出し側のトランザクションがあればそれに参加する。②「12. UseCase設計」）|
|LoginUseCase / VerifyResetTokenUseCase / GetCurrentUserUseCase|トランザクションを使用しない（読み取りのみ）|

## 複数Repositoryにまたがる場合の扱い

- RegisterUseCase（通常登録パス）は`UserRoleRepository` / `HighSchoolDirectory` / `GradeDirectory`（参照系、トランザクション不要）と`AccountRepository.Create`（書き込み）を扱うが、参照確認から作成までを1つの`transaction.Manager.WithinTransaction`スコープ内で実行し、途中の不整合（不正なロール・高校・学年の組み合わせでの作成）を防ぐ
- RegisterUseCase（仮アカウント有効化パス）は`HighSchoolDirectory.FindHighSchoolByID`（学校コード取得、トランザクション不要な参照）を先に実行した上で、`AccountRepository.FindByStudentNumber`から`ActivateProvisionalAccount`までを1つの`transaction.Manager.WithinTransaction`スコープ内で実行する
- ChangePasswordUseCaseは、入力の検証（`RawPassword`）とパスワードのハッシュ化（トランザクション外で実行できる処理）を先に行い、`AccountRepository.FindByResetToken`によるトークン検索、`PasswordResetLifecyclePolicy.CanConsume`による有効性判定、`UserRoleRepository.FindByID`によるロール名の取得、`account.CompleteInvitation`、`AccountRepository.UpdatePasswordAndConsumeResetToken`を、1つの`transaction.Manager.WithinTransaction`内で実行する（②「12. UseCase設計」: トークンの検証と消費の間に別のリクエストが割り込む二重使用を防ぐ）。`users`への書き込みは1操作であるため、パスワードだけが更新され招待待ちが残る中間状態は生じない

---

# 12. Validation実装方針

## Presentation

|フィールド|struct名|バリデーションタグ|エラーメッセージ方針|
|-|-|-|-|
|`Email`|`LoginRequest`|`binding:"required,email"`|「メールアドレスを入力してください」（未入力）／「メールアドレスが不正です」（形式不正。Railsは未入力にも両方返す）|
|`Password`|`LoginRequest`|`binding:"required"`|「パスワードを入力してください」|
|`Email`|`SignUpUserParams`|`binding:"required,email"`|「メールアドレスが不正です」|
|`Password`/`PasswordConfirmation`/`Name`/`NameKana`/`UserRoleName`|`SignUpUserParams`|`binding:"required"`|（Railsの新規登録フォームは、`Password`/`PasswordConfirmation`/`Name`/`NameKana`の未入力を検証しない。氏名カナは入力があるときのみ「氏名カナはカタカナで入力してください」。`UserRoleName`（`user.user_role_name`）未指定は「ロールを入力してください」。ロールはこの値で決まり、リクエストしたパスには依存しない）|
|`StudentNumber`|`SignUpUserParams`|`binding:"omitempty"`＋カスタム形式チェック|「生徒コードの形式が正しくありません」|
|`Email`|`PasswordResetRequestRequest`|`binding:"required,email"`|「メールアドレスが不正です」|
|`ResetPasswordToken`/`Password`/`PasswordConfirmation`|`ChangePasswordRequest`|`binding:"required"`|「リセットトークンを入力してください」「新しいパスワードを入力してください」「新しいパスワード（確認）を入力してください」|
|`ResetPasswordToken`|`VerifyResetTokenRequest`|`binding:"required"`|「リセットトークンを入力してください」|

## 業務ルール検証

- Entity／Value Object生成時に検証する内容: `valueobject.NewEmail`（形式）、`valueobject.NewRawPassword`（最小文字数等）、`valueobject.NewStudentNumber`（ハイフン区切り形式）、`entity.NewAccount`（不変条件）
- UseCase内で判定する業務ルール:
  - `RegisterUseCase`（通常登録）: `RegistrationEligibilityPolicy.Validate`によるロール別必須項目（高校・学年・生徒コード）の判定。学年は選択した高校に属すること（`GradeDirectory.ExistsGradeInHighSchool`）。メールアドレスの重複（`ErrEmailAlreadyTaken`）
  - `RegisterUseCase`（仮アカウント有効化）: `ProvisionalAccountActivationPolicy.Authorize`による有効化可否判定（退会していないこと・仮登録状態・生徒コードの学校コードと仮アカウントの所属高校が選択高校と一致）。有効化時は氏名を必須とする（Rails現行の更新時検証。②「15. Validation設計」）
  - `ChangePasswordUseCase` / `VerifyResetTokenUseCase`: `PasswordResetLifecyclePolicy.CanConsume`によるトークン有効性判定
  - 全登録・リセット系: `RawPassword.Matches`によるパスワード確認一致判定

---

# 13. Authorization実装方針

②「16. Authorization設計」をそのまま実装レベルに落とし込む。

## Middleware

- **共通部品として実装する**（Gin規約「3. ミドルウェア」の「AuthMiddleware」）。`internal/shared/middleware/auth_middleware.go`の`AuthMiddleware(verify VerifyFunc) gin.HandlerFunc`が、トークンの取り出しと`current_user`の設定のみを行う。署名・有効期限・アカウントの失効の検証は、本Contextの`VerifyAccessTokenUseCase`（セッション編）が行い、`Context.VerifyAccessToken`を`verify`として`main.go`が渡す
- トークンの取り出し: `Authorization`ヘッダーが空でなければ、`Bearer <token>`の形のときのみその値を使う（形が違えばトークン無しとして扱い、Cookieへ切り替えない）。ヘッダーが空のときはCookie`access_token`の値を使う（Rails現行の`JwtCookieToHeader`と同じ。①「7. 権限制御」）。トークンが無い場合は`verify`を呼ばず401
- `verify`が`ok == false`の場合は401（本文`{"errors": ["ログインしてください"]}`）。`error`の場合は`c.Error(err)`で登録して`c.Abort()`し、`ErrorHandler`が500にする
- 有効な場合、`internal/shared/currentuser/currentuser.go`の`currentuser.WithUser`で`current_user`を`c.Request.Context()`に設定する。`currentuser.User`は`AccountID uint`・`Role string`（`student`・`teacher`・`admin`）を持ち、`WithUser`・`FromContext`・`RoleFromContext`を提供する。`context.Context`のキーは非公開の型にする（コーディング規約「20. context.Context」）
- JWTの署名鍵は`internal/shared/config`の`JWTSecretKey`として環境変数`DEVISE_JWT_SECRET_KEY`から読み込む（セッション編の`JWTTokenIssuer`・`JWTTokenVerifier`が共有する）。リセットトークンのダイジェスト用の`SecretKeyBase`も、同じ`Config`に環境変数`SECRET_KEY_BASE`から読み込む（パスワードリセット編の`DeviseResetTokenDigester`が使う）
- ログイン・登録（student/teacher/admin）・パスワードリセット系（request/reset/verify）エンドポイントは認証チェック対象外とする（Ginのルートグループを分離し、Middlewareを適用しない）
- CSRF検証（Gin規約「5. CSRF対策」の「適用範囲」）: Cookieで認可される状態変更であるログアウト（`DELETE /api/v1/user/logout`）を検証対象にする。ログイン・登録・パスワードリセット系は、Cookieで認可されないため検証対象外とする。ルートへの適用は`routes.go`（パスワードリセット編）で行う
- ログアウト・`GET /api/v1/me`のエンドポイントのみ、`current_user`の存在を前提とするMiddlewareを適用する

## Handler

- Cookie（`access_token`）のHTTP Only Cookie設定・削除操作を担当する
- 資格情報の照合、トークンの有効性判定、仮アカウント有効化可否判定は持たせない（UseCaseへ委譲する）

## UseCase

- `LogoutUseCase`は`current_user`（AccountID）が存在することを前提としてセッション無効化を実行する
- `RegisterUseCase` / パスワードリセット系UseCaseは、認証済みユーザーの有無に依存しない業務ルールの検証のみを行う
- `GetCurrentUserUseCase`は`current_user`を前提とし、常に本人自身の情報のみを取得対象とする（他ユーザーの情報は取得できない）

## Domain

- `Account` / `PasswordResetToken`が、資格情報照合・セッション無効化・トークン消費・仮アカウント有効化可否という「本人確認そのもの」に関わる判定を担う（`CredentialVerificationService`, `PasswordResetLifecyclePolicy`, `ProvisionalAccountActivationPolicy`経由）

---

# 14. Error実装方針

## Domain Error → Application Errorへの変換方針

アーキテクチャ規約「12. Error変換パターン（AppError）」の標準パターンに従う。各UseCaseは、`domain/errors`のセンチネルエラーを`errors.Is`で判定し、`internal/shared/apperror`の`AppError`を実装した型へ変換して返す。Domain Error自体にStatusCode/LogLevelを持たせない。本Contextでは`application/apperror`を独自に持たず、共通の`apperror`パッケージをそのまま使う。401を返すエラーは、共通の`apperror`に型がないため、本Contextの`UnauthorizedError`（「6. Application層設計」）で表す。`RequestPasswordResetUseCase`のみ、内部的な「対象ユーザー不存在」を外部エラーとして伝播させず、常に固定の成功結果（`dto.RequestPasswordResetResult`）に変換する（②「17. Error設計」のApplication Errorの方針どおり）。

**必須のルートキーが存在しない場合は400を返す。** 対象のキーは`user`・`password_reset`で、本文は`{"errors": ["必須パラメータ「<キー>」がありません"]}`である（①「5. API / 処理詳細」の各Errorケース）。

## Application Error → HTTPレスポンスへの変換方針

Gin規約「8. エラーハンドリングミドルウェア」の集中エラーハンドリングミドルウェアに変換ロジックを集約する。Handlerは`c.Error(err)`でエラーを登録するのみとし、個々のHandlerでStatus Codeを判定しない。

|Error種別|発生層|HTTP Status|
|-|-|-|
|`ErrInvalidCredentials`（退会済みアカウント・`guardian`ロールのアカウントを含む）|Domain|401（`LoginUseCase`が`UnauthorizedError`へ変換）|
|`ErrInvalidRole`|Domain|422|
|`ErrRegistrationRequirementNotMet`|Domain|422|
|`ErrPasswordConfirmationMismatch`|Domain|422|
|`ErrPasswordTooShort`|Domain|422|
|`ErrPasswordTooLong`|Domain|422|
|`ErrResetTokenNotFound`（パスワード更新）|Domain|422|
|`ErrResetTokenExpired`（パスワード更新）|Domain|422|
|`ErrResetTokenNotIssued`（パスワード更新）|Domain|422|
|`ErrResetTokenNotFound`（トークン検証`verify`）|Domain|404（`VerifyResetTokenUseCase`が`NotFound`のAppErrorへ変換）|
|`ErrResetTokenExpired`（トークン検証`verify`）|Domain|401（`VerifyResetTokenUseCase`が`UnauthorizedError`へ変換）|
|`ErrEmailAlreadyTaken`|Domain|422|
|`ErrProvisionalAccountNotFound`|Domain|422|
|`ErrProvisionalAccountAlreadyActivated`|Domain|422|
|`ErrStudentNumberSchoolMismatch`|Domain|422|
|トークンが無い・無効（認証が必要な全エンドポイント）|Middleware|401|
|アクセストークン検証中のDB障害|Middleware（`verify`のエラー）|500|
|Request DTOバリデーションエラー|Presentation|422|
|DB接続失敗・クエリ失敗|Infrastructure|500|
|JWT署名・発行失敗|Infrastructure|500|
|メール送信基盤連携失敗（`AuthNotifier`）|Infrastructure|非同期処理のためHTTPレスポンスには影響させない（規約13章のベストエフォート方針。エラーはログ出力のみ）|

## Infrastructure Errorのハンドリング方針

Infrastructure層（Repository実装・security・mail）で発生したエラーは、`fmt.Errorf`でラップしてApplication層へ伝播させ、Presentation層側の集中エラーハンドリングミドルウェアで未分類のエラーとして500に変換する。業務エラー（Domain Error）と技術的障害（Infrastructure Error）を`errors.Is` / `errors.As`で明確に区別する（コーディング規約「18. エラーハンドリング」）。

---

# 15. GORM / DBクエリ設計

②「20. DB設計方針」により、既存Rails DBをそのまま継続利用し、スキーマ変更は行わない。

## 利用するGORMモデルとテーブルの対応

### UserModel（`infrastructure/gormrepo/user_model.go`）

- 対応テーブル: `users`（既存Railsスキーマ）

|フィールド|対応カラム|備考|
|-|-|-|
|`ID`|`id`|主キー（Gorm規約のデフォルト`ID`フィールドをそのまま利用）|
|`Email`|`email`|
|`EncryptedPassword`|`encrypted_password`|Rails Devise由来のカラム名をそのまま踏襲するため、フィールド名と規約上のsnake_case変換結果が一致する|
|`JTI`|`jti`|Gorm規約のデフォルトsnake_case変換では連続大文字の扱いが曖昧になり得るため、`gorm:"column:jti"`タグで明示的に指定する|
|`ResetPasswordToken`|`reset_password_token`|
|`ResetPasswordSentAt`|`reset_password_sent_at`|
|`UserRoleID`|`user_role_id`|
|`HighSchoolID`|`high_school_id`|
|`GradeID`|`grade_id`|
|`StudentNumber`|`student_number`|`*string`（未設定時NULL）|
|`PasswordResetRequired`|`password_reset_required`|`bool`|
|`ActivatedAt`|`activated_at`|`*time.Time`|
|`Name`|`name`|
|`NameKana`|`name_kana`|
|`DeletedAt`|`deleted_at`|`*time.Time`。本Contextは`users`の削除操作を持たず（退会は他の経路で行われる）、論理削除済みの行を参照するのみであるため、Gorm規約「0. 本プロジェクトでの採用方針」の定めにより`gorm.DeletedAt`は使わない。除外が必要なクエリで`deleted_at IS NULL`を明示する|
|`CreatedAt`|`created_at`|Gorm規約のタイムスタンプ自動トラッキングに従う|
|`UpdatedAt`|`updated_at`|同上|

- テーブル名: 構造体名`UserModel`はGorm規約のデフォルト複数形変換では`user_models`となり実テーブル名`users`と一致しないため、`Tabler`インターフェース（`func (UserModel) TableName() string { return "users" }`）を実装してテーブル名を明示的に指定する。

### UserRoleModel

- `UserRoleModel`は`user_roles`テーブル（存在確認・ロール名取得のみに利用するため`ID`, `Name`程度の最小フィールドで定義する）。`Name`は整数で保持される（`admin`=0・`student`=1・`teacher`=2・`guardian`=3。「3. Domain層設計」のUserRoleRepository）。`high_schools` / `grades`テーブルに対応するGORMモデルは、`master-data` Contextが正規の所有者であるため本Contextでは定義しない（「8. Infrastructure層設計」）。

## 主要クエリの条件・ソート・ページネーション方針

|Repository|メソッド|対象テーブル|条件|結合|
|-|-|-|-|-|
|AccountRepository|`FindByID`|users|`id = ? AND deleted_at IS NULL`|なし|
|AccountRepository|`FindByEmail`|users|`email = ? AND deleted_at IS NULL`|なし|
|AccountRepository|`FindByResetToken`|users|`reset_password_token = ?`（ダイジェスト。`deleted_at`の条件なし）|なし|
|AccountRepository|`FindByStudentNumber`|users|`student_number = ? AND deleted_at IS NULL`|なし|
|UserRoleRepository|`FindByName` / `FindByID`|user_roles|`name = ?` / `id = ?`|なし|

`HighSchoolDirectory` / `GradeDirectory`はSQLを直接発行せず、`master-data` Context側の公開操作呼び出しに委譲する（「8. Infrastructure層設計」）。

AccountRepository・UserRoleRepositoryはいずれも一意検索または存在確認のみであり、ページネーション・ソートは不要（本機能に一覧取得・集計クエリは存在しない）。

## 既存Schemaへの変更

②「20. DB設計方針」により変更なし。SQL文そのものは本書に記載しない。

---

# 16. テストケース設計（本書の担当分）

## Domain Test

|対象|テストケース|
|-|-|
|`CredentialVerificationService.Verify`|パスワード一致時に成功する／不一致時に`ErrInvalidCredentials`相当を返す|
|`PasswordResetToken.IsValid`|発行直後は有効／有効期間（6時間）経過後は無効と判定する|
|`ResetTokenValidityPeriod.IsExpired`|境界値（6時間ちょうど）での判定／正でない時間でエラーになること|
|`RegistrationEligibilityPolicy.Validate`|student/teacherで高校・学年未指定時にエラー、adminで高校・学年未指定でも成功する、生徒コード管理対象校のstudentで`grade_id`の代わりに`student_number`が必須になる|
|`SignUpRoleRequirement.RequiresHighSchool` / `RequiresGrade` / `RequiresStudentNumber`|ロール・`csv_managed`区分ごとの真偽値が②の要件どおりであること|
|`StudentNumber.NewStudentNumber` / `MatchesSchoolCode`|ハイフン区切り形式の正当性判定（英大文字・数字以外を含む場合はエラー）、学校コードの一致／不一致判定|
|`RawPassword.Matches`|一致／不一致の判定|
|`Email.NewEmail`|不正な形式でエラーになること／前後の空白が取り除かれ小文字に統一されること|
|`Account.IsProvisional`|`PasswordResetRequired`と`ActivatedAt`の組み合わせによる判定|
|`Account.Activate`|仮登録状態からの遷移成功／既に有効化済みの場合はエラーになること|
|`Account.IsInvitationPending`|`PasswordResetRequired`が真で`true`、偽で`false`を返すこと|
|`Account.CompleteInvitation`|`teacher` / `student`で`PasswordResetRequired`が偽になる／`admin`では真のまま変化しない／既に偽の場合は偽のまま変化しない／`roleName`が空の場合はエラーになる／`ActivatedAt`は変更されない|
|`ProvisionalAccountActivationPolicy.Authorize`|仮アカウント不存在・既に有効化済み・学校コード不一致のそれぞれでエラーが区別されること|

## Repository Test

|対象|テストケース|
|-|-|
|`AccountRepository.FindByEmail`|退会済みアカウントが検索対象から除外されること（`ErrAccountNotFound`）|
|`AccountRepository.FindByResetToken`|退会済みアカウントも検索対象に含まれること|
|`AccountRepository.FindByStudentNumber`|存在する/しない生徒コードでの検索結果／退会済みが除外されること|
|`AccountRepository.ActivateProvisionalAccount`|氏名・氏名カナ・パスワードハッシュ・`activated_at`・`password_reset_required`が正しく更新されること|
|`AccountRepository.UpdateJTI`|更新後に`jti`が反映されること|
|`AccountRepository.UpdatePasswordAndConsumeResetToken`|パスワードハッシュ更新とトークンクリアが同時に反映されること／`passwordResetRequired`に偽を渡した場合に`password_reset_required`が偽へ更新され、真を渡した場合は真のまま維持されること|
|`UserRoleRepository.FindByName` / `FindByID`|存在する/しないIDでの判定結果／整数とロール名の対応（`student`・`teacher`・`admin`）／`guardian`が`found == false`になること|

## 認証Middleware Test（`internal/shared/middleware`・`internal/shared/currentuser`）

|対象|テストケース|
|-|-|
|`AuthMiddleware`|`Authorization: Bearer <token>`のトークンが`verify`へ渡ること／ヘッダーが無くCookie`access_token`があればその値が渡ること／ヘッダーとCookieの両方があればヘッダーが優先されること／`Authorization`が`Bearer`以外の形のとき、Cookieがあってもトークン無しとして401になること|
||トークンが無いとき`verify`を呼ばず401と`{"errors": ["ログインしてください"]}`になること／`verify`が`ok == false`を返すと401になりハンドラが呼ばれないこと|
||`verify`が`error`を返すと`c.Error`に積まれて中断され、`ErrorHandler`により500になること|
||有効なとき、後続のハンドラが`currentuser.FromContext(c.Request.Context())`で`AccountID`・`Role`を読めること|
|`currentuser`|`WithUser`で入れた値が`FromContext`・`RoleFromContext`で読めること／値が無い`context`では`ok == false`になること|

## Application Test（共通部品）

|対象|テストケース|
|-|-|
|`UserDetailAssembler`|生徒で`StudentNumber`がある場合は`AccountLinked`が真、無い場合は偽になること／生徒以外は`AccountLinked`が`nil`になること／教員の場合のみ`TeacherPermissionReader`が呼ばれ、設定が無い場合は`TeacherPermission`が`nil`になること／高校・学年が未設定の場合は`HighSchoolDirectory`・`GradeDirectory`を呼ばず`nil`になること／各Directory・Readerのエラーが伝播すること|
|`UnauthorizedError`|`StatusCode()`が401を返すこと／`errors.As`で`apperror.AppError`として取り出せること|

## contextadapter Test

`HighSchoolDirectory`・`GradeDirectory`・`ProfileReader`の実装テストは、それぞれ登録編・セッション編が担当する（`TeacherPermissionReader`の実装は組み立て側のため、パスワードリセット編が担当する）。本書では、`master-data`・`profile`への委譲パラメータの正確性検証という観点のみを示し、詳細は各スライス編に委ねる。

スライス編が担当するUseCase Test・Handler Test・Integration Testは、各スライス編に記載する。

---

# 17. ②からの補足事項

②に明記がなく、実装のために追加で判断した内容を以下に列挙する。

|判断した内容|判断理由|推測かどうか|
|-|-|-|
|ディレクトリ名を`internal/authentication`とした|アーキテクチャ規約「4. Bounded Context構成」の「Contextディレクトリの命名」が、Context名から`-`を取り除いた連結形と定めている。`authentication`は`-`を含まないため機械的に`authentication`となる|推測ではない（規約から機械的に決まる）|
|Account Entityに`Name`/`NameKana`を持たせず、Repository作成・有効化入力（`CreateAccountParams` / `ActivateAccountParams`）のみで受け渡す構成とした|②「5. Aggregate設計」がプロフィール情報をAggregate外としている方針と、②「6. Entity設計」の「有効化時に入力内容で自身を更新する」という責務記述の両方を、矛盾なく実装に落とし込むための判断|②の記載同士の整合を取るための判断（推測ではない）|
|`SignUpRoleRequirement.RequiresGrade` / `RequiresStudentNumber`が`highSchoolIsCSVManaged bool`を引数に取る構成とした|②「7. Value Object設計」の「生徒コード管理対象校の場合、`grade_id`の代わりに`student_number`を必須とする」分岐を表現するために必要だが、②はメソッドシグネチャまでは規定していない|②が規定していない実装判断|
|`StudentNumber`の形式不正をDomain Errorのセンチネル変数ではなく通常のerrorとして扱った|②「15. Validation設計」がフォーマットチェックをPresentation層の責務としており、Domain側は多重防御として位置づけたため。既存の`Email`/`RawPassword`の扱いと一貫させた|②が規定していない実装判断|
|`ProvisionalAccountActivationPolicy.Authorize`が`account *entity.Account`の`nil`を許容する引数設計とした|「該当する仮アカウントが見つからない」ケースの判定をPolicy内に一元化するための実装判断。②「8. Domain Service」はシグネチャを規定していない|②が規定していない実装判断|
|`PasswordResetTokenIssued` / `AccountActivated`イベントの実際のディスパッチを、`jobs`テーブルではなくgoroutine直接起動（`mail.AuthNotifier`）で実装した|アーキテクチャ規約「13. 非同期ジョブ実行パターン（JobQueue）」の「処理の分類」表が、パスワードリセットメール送信・有効化完了メール送信を「ベストエフォートで良い処理」に分類しているため、規約が定める標準パターンにそのまま従った|規約に基づく判断（推測ではない）|
|`transaction.Manager` / `AppError`を本Context内に定義せず、`internal/shared/transaction`・`internal/shared/apperror`の共通実装をそのまま使う構成とした|規約「11. Transaction実装パターン（TransactionManager）」「12. Error変換パターン（AppError）」が共通実装を定めており、Contextごとに重複定義しないためである。旧版は規約制定前に個別の`application/apperror`・`infrastructure/repository/transaction_manager.go`を定義していたが、現行規約に合わせて共通実装へ統合した|推測ではない（規約に従った）|
|`ResetTokenValidityPeriod`の有効期間を6時間とした|②「7. Value Object設計」が6時間と定めている（Rails現行仕様書「5. API / 処理詳細」）|推測ではない（①②に基づく）|
|`UserModel.DeletedAt`を`*time.Time`とし、除外が必要なクエリで`deleted_at IS NULL`を明示した。`FindByEmail`（ログイン・リセットリクエスト）は退会済みを除外する|Gorm規約「0. 本プロジェクトでの採用方針」が、削除操作を持たないContextに`gorm.DeletedAt`を使わせないため。ログインで退会済みを除外することは②「11. Repository設計」が定めている|推測ではない（規約・②に基づく）|
|リセットトークンをダイジェストで保存・照会し、`AccountRepository`の`FindByResetToken`・`SaveResetToken`の引数をダイジェストとした|②「6. Entity設計」の`PasswordResetToken`が、Rails現行（Devise）と互換のダイジェスト保存を定めているため。ダイジェストの算出はパスワードリセット編の`ResetTokenDigester`が担う|推測ではない（②に基づく）|
|`GradeDirectory`の学年の存在確認を、学年が選択した高校に属するかを確認する`ExistsGradeInHighSchool(highSchoolID, gradeID)`とした|②「15. Validation設計」が、学年が選択した高校に属することを定めているため|推測ではない（②に基づく）|
|`HighSchoolSummary`に`SchoolCode`・`CSVManaged`を持たせた|登録編が学校コード・`csv_managed`を使い、`master-data`の`HighSchoolRef`が持つため|推測ではない（共通マスタ参照機能③_1に基づく）|
|`BcryptPasswordHasher.Hash`を`internal/shared/password.Hash`へ委譲する|②「3. Bounded Context」がハッシュ化を`internal/shared/password`に置くとし、既存実装がRails現行（bcrypt・コスト12・pepperなし）と互換であるため|推測ではない（②・既存実装に基づく）|
|`guardian`ロールを`UserRoleRepository`で`found == false`とし、ログイン・アクセストークン検証・`GET /api/v1/me`の対象外とした|②「19. API仕様」の`guardian`の扱い（ユーザー決定。一旦対象外）|推測ではない（②に基づく）|
|`ProfileReader`・`HighSchoolDirectory`・`GradeDirectory`の3つのインターフェースを`dependency.go`（基盤編が担当）に置き、実装は使用するスライス編（セッション編・登録編）に担当を分けた|アーキテクチャ規約「4. Bounded Context構成」の「代表例」が、`application/`配下が依存の型を使う場合は他Context依存のインターフェースを`application/dependency.go`に置くと定めている（ルート直下だと`application/dto/`との間でimportが循環する）。`dependency.go`は1ファイルのため、機能全体の共通ファイルを担当する基盤編にまとめ、実装ファイルは各スライス編に残すことで、旧版の文書分割（ファイル単位の担当）を変えずに規約へ追随した|推測ではない（規約に従い、既存の文書分割を保った判断）|
|`HighSchoolDirectory` / `GradeDirectory`を、GORMモデルの直接参照ではなく`master-data` Context（共通マスタ参照機能）が公開する`FindHighSchools` / `FindGrades`の呼び出しとして実装した|②「11. Repository設計」はHighSchool/GradeRepositoryを「参照専用」とするのみで実装方式までは指定していない。アーキテクチャ規約「5. Context間連携ルール」の「相手Contextが公開する参照手段を呼び出す」方針に従い、共通マスタ参照機能③_1側の確定済み公開操作（`FindHighSchools`・`FindGrades`）に合わせて実装方式を確定した|②からの補足（③間の整合を取るための具体化であり、新しい業務ルールの追加ではない）|
|`Account.CompleteInvitation`が`roleName string`を引数に取り、`ChangePasswordUseCase`が`UserRoleRepository.FindByID`で取得したロール名を渡す構成とした|②「6. Entity設計」「10. 状態遷移図」が、パスワード設定の成功時に管理者・教員・生徒の招待待ちを解消する遷移をAccountの責務と定めているが、`Account`は`UserRoleID`のみを保持し、②はメソッドシグネチャを規定していないため|②が規定していない実装判断（②の遷移規則を実装に落とし込むための判断）|
|`AccountRepository.UpdatePasswordAndConsumeResetToken`が`passwordResetRequired bool`引数を受け取り、パスワードハッシュ更新・トークン消費・招待状態の反映を1操作とした（`NewAccountInput`も`PasswordResetRequired`フィールドを持つ）|②「5. Aggregate設計」「14. Transaction設計」が、パスワード更新・トークン消費・招待待ちの解消を1トランザクションと定めているため。Account EntityのフィールドにあるPasswordResetRequiredを、ファクトリと永続化の双方で受け渡す必要がある|②の記載を実装に落とし込むための判断（②が規定していない実装判断）|
|`VerifyResetToken`のレスポンスを、有効な場合は200`{"message": "トークンは有効です。"}`、ユーザー不存在は404、有効期限切れは401（本文は`{"errors": [...]}`）とした|②「19. API仕様」が定めるRails現行どおりの挙動（①`PasswordResetsController#verify`）|推測ではない（①②に基づく）|
|`LoginResponse` / `RegisterResponse`を`UserResponse`という単一structに統合した|②「19. API仕様」がログイン・登録・`GET /api/v1/me`のレスポンスをすべて同形式としているため、旧版の別struct定義を統合した|②の記載をより正確に反映するための判断（推測ではない）|
|アクセストークンの検証を`VerifyAccessTokenUseCase`として本Contextに置き、`Context.VerifyAccessToken`を`main.go`が`AuthMiddleware`へ渡す形とした|共通部品のMiddlewareが、`users`・`user_roles`を所有する本ContextのRepositoryを直接知らないようにするため（Gin規約「3. ミドルウェア」の「AuthMiddleware」。ユーザーの判断。2026-12-05）|推測ではない（ユーザー判断）|
|JWTのclaimをRails現行と同じ（`sub`・`scp`・`jti`・`iat`・`exp`）とし、ロールをclaimに含めず検証のたびに`user_roles`から取得する|①「7. 権限制御」が、Rails現行のclaimにロールが含まれないこと・毎回`users`から取得することを示す。移行後もRailsが発行済みのトークンを有効にするため、署名鍵・アルゴリズム（HS256）・claimをRailsと揃える|推測ではない（①に基づく）|
|Rails現行の`scp`（`user`）の検証は行い、`aud`は検証せず、Go発行のトークンに含めない|Rails現行の`aud`はリクエストヘッダー`JWT_AUD`の値であり、リポジトリ内のクライアントはこれを送らない（①「7. 権限制御」）。Goは`aud`を扱わない設計とする|推測ではない（①に基づく設計判断）|
|JWTの署名鍵を、Railsと同じ値の環境変数`DEVISE_JWT_SECRET_KEY`から`config.JWTSecretKey`に読み込む|移行後もRailsが発行済みのトークンを有効にするため。Rails・Goが同じ環境変数を共有できるよう、環境変数名もRailsと同じ`DEVISE_JWT_SECRET_KEY`とする（`rails/.env.example`・`devise.rb`の`ENV.fetch('DEVISE_JWT_SECRET_KEY')`）|推測ではない（Railsの実体に基づく）|
|`AccountRepository.FindByID`が不存在・退会済みで`ErrAccountNotFound`を返す|アクセストークンの検証で「無効」と「DB障害」を区別するため。Rails現行は退会済みユーザーのトークンを失効扱いにする（①「7. 権限制御」）|推測ではない（①に基づく）|
|ログイン・登録・`GET /api/v1/me`の「ユーザー情報一式」を`dto.UserDetail`とし、合成を`UserDetailAssembler`に集約した|3つが同形式のレスポンスを返す（②「19. API仕様」）ため、合成の重複を避ける。`LoginResult`・`RegisterResult`・`GetCurrentUserResult`が`UserDetail`を保持する|推測ではない（②「19. API仕様」・①「ユーザー情報の項目」に基づく）|
|ログイン・`GET /api/v1/me`は`UserEnvelope`（`{"user": ...}`）、登録は`UserResponse`を包まずに返す|Rails現行の`SessionsController`・`UsersController`は`user`キーで包み、`RegistrationsController`は包まない（`active_model_serializers`の既定アダプタ`:attributes`）|推測ではない（①・Railsの実体に基づく）|
|`UserResponse`に`account_linked`・`teacher_permission`・`high_school.csv_managed`・`address.prefecture`・`user_personal_info.id`を含めた|Rails現行の`CurrentUserSerializer`・`HighSchoolSerializer`・`AddressSerializer`・`UserPersonalInfoSerializer`が返す項目であり、①「ユーザー情報の項目」に記載したため|推測ではない（①・Railsの実体に基づく）|
|`TeacherPermissionReader`を`dependency.go`に追加し、実装を`cmd/server/`の組み立て側に置いた|Rails現行がログイン・登録・`GET /api/v1/me`で`teacher_permission`を返すため。`teacher_permission`は`teacher-permission` Contextが所有する（教員権限管理機能③）。`contextadapter/`に置くと`authentication → teacher-permission → user → authentication`の循環になるため、アーキテクチャ規約「5. Context間連携ルール」の例外に従う（ユーザーの判断。2026-12-05）|推測ではない（ユーザー決定・①に基づく）。教員権限管理機能③に`FindTeacherPermission`相当の公開操作が無い点は「マージ順の制約」|
|401を返す`UnauthorizedError`を本Contextの`application/usecase/`に定義した|アーキテクチャ規約「12. Error変換パターン（AppError）」が、Rails現行が422以外を返すエラーは共通の型を設けず返すContext内に定義すると定めるため|推測ではない（規約に基づく）|
|DTOを`application/dto/`に`{usecase名}_dto.go`として置いた|アーキテクチャ規約「4. Bounded Context構成」が`application/dto/`を定めるため。ファイル名は他機能の③に合わせた|推測ではない（規約に基づく）|
|リセットトークンのダイジェスト用に`SECRET_KEY_BASE`を`config.Config.SecretKeyBase`へ読み込む|Deviseが`secret_key_base`から鍵を導出するため（パスワードリセット編「8. Infrastructure層設計」の根拠）。環境変数名はRailsが読む`SECRET_KEY_BASE`と同じにする|推測ではない（Devise 4.9.4のソースに基づく）|

上記以外の設計判断（Bounded Context・Aggregate・Entity・Value Object・Repository・UseCase・Transaction境界・Validation方針・Authorization方針・Error設計・Domain Event・API互換方針・DB方針・テスト戦略の基本方針）はすべて②の記載をそのまま踏襲しており、変更・追加した業務ルールはない。
