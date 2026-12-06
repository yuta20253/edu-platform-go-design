# 認証機能 Go実装仕様書（4. パスワードリセット）

---

# 1. 機能概要

## 本書が担当するエンドポイント

|Method|Path|Handler|概要|
|-|-|-|-|
|POST|`/api/v1/password/reset/request`|`PasswordResetHandler.RequestReset`|リセットトークンを発行し、メールを送る。退会済みユーザーは対象外とし、結果は常に同一のメッセージを返す|
|PATCH|`/api/v1/password/reset`|`PasswordResetHandler.ChangePassword`|トークンを消費してパスワードを更新する。招待メールのリンクからの初回設定もこの経路|
|POST|`/api/v1/password/verify`|`PasswordResetHandler.VerifyResetToken`|リセットトークンの有効性を確認する|

エンドポイントを持たない公開操作として、`user` Contextが招待メールの送信で呼ぶ`IssuePasswordSetupToken`（`IssuePasswordSetupTokenUseCase`。②「12. UseCase設計」）も本書が担当する。

あわせて、全エンドポイントのルート登録（`presentation/routes.go`）と依存関係の組み立て（`context.go`）を担当する。全スライスのUseCase・Handlerを参照するため、全スライス編がそろう本書が最後に実装する。

## 本書の位置づけ

本書は`認証機能_Go実装仕様書_1_基盤.md`（以下「基盤編」）のスライス編である。

基盤編が定めるもの（本書では繰り返さない）:

- Domain層のうち複数のスライスが使うもの（`Account` Entity・`PasswordResetToken` Entity・`Email`・`RawPassword`・`StudentNumber`・`ResetTokenValidityPeriod`・`AccountRepository`・`UserRoleRepository`・`CredentialVerificationService`・`PasswordHasher`・Domain Error）
- 共通Infrastructure（`AccountRepository`・`UserRoleRepository`実装・`BcryptPasswordHasher`・GORMモデル）
- 共通Presentation（`UserResponse`・`MessageResponse`）
- `dependency.go`、およびTransaction・Validation・Authorization・Error・GORMの実装方針

本書が定めるもの:

- 本スライス固有のDomain（`PasswordResetLifecyclePolicy`・`ResetTokenDigester`・`PasswordResetTokenIssued`イベント）
- 上記3エンドポイントと`IssuePasswordSetupToken`のApplication層（4つのUseCase・DTO）
- `AuthNotifier`・`DeviseResetTokenDigester`の実装
- 同Presentation層（Handler・Request DTO）、`routes.go`、`context.go`
- 同API仕様・テストケース設計

## 採用設計パターン

Domain Model（②「4. 設計パターン」）。基盤編「1. 機能概要」を参照。

基盤編・セッション編・登録編を実装・マージしたうえで本書の実装に着手する。

---

# 2. ディレクトリ構成

基盤編「2. ディレクトリ構成」の機能全体のファイル一覧のうち、本書が担当するものは以下の18である。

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

テストが付くのは`PasswordResetLifecyclePolicy`・4つのUseCase・`PasswordResetHandler`・`DeviseResetTokenDigester`・`TeacherPermissionReader`実装の8であり、テスト込みで約26となる。

`presentation/response/`配下に本書専用のファイルを作成しない（`MessageResponse`は基盤編が定義する。`VerifyResetToken`も成功時は`{"message": "トークンは有効です。"}`を返すため、`MessageResponse`を使う）。

---

# 3. Domain層設計

基盤編「3. Domain層設計」に記載したDomainは繰り返さない。本書は本スライスだけが使うDomainを扱う。

## Entity・Value Object

`PasswordResetToken` Entity・`ResetTokenValidityPeriod`は、`Account`が保持・参照するため、基盤編「3. Domain層設計」で定義する。

## Domain Service

### PasswordResetLifecyclePolicy（`domain/service/password_reset_lifecycle_policy.go`）

- struct名: `PasswordResetLifecyclePolicy`
- メソッドシグネチャ: `(p PasswordResetLifecyclePolicy) CanConsume(token *entity.PasswordResetToken, now time.Time, period valueobject.ResetTokenValidityPeriod) error`
- 責務: リセットトークンが現在の状態から見て消費（パスワード更新）可能かを判定する。未発行（`token`が`nil`）・期限切れをそれぞれ区別したDomain Error（`ErrResetTokenNotIssued`・`ErrResetTokenExpired`）を返す。トークンに一致するアカウントが無い場合（`ErrResetTokenNotFound`）は、検索を行うUseCaseが返す

> **②からの補足**: ②「6. Entity設計」の「PasswordResetToken」節は、リセット対象ユーザーの検索で退会済みユーザーを除外することも前提条件として言及している。本書では、この退会済み除外は`PasswordResetLifecyclePolicy`ではなく、`AccountRepository.FindByEmail`が退会済みを除外するクエリとして実装する（基盤編「3. Domain層設計」のRepository Interface参照）。退会済み判定は`deleted_at`のみで完結し、Policyに判定を重複させる必要がないためである。

### ResetTokenDigester（`domain/service/reset_token_digester.go`）

- interface名: `ResetTokenDigester`
- メソッドシグネチャ: `Digest(rawToken string) string`
- 責務: 生のリセットトークンから、DBに保存・照会するダイジェストを算出する。Rails現行（Devise）が保存するダイジェストと同じ値になる（②「6. Entity設計」の`PasswordResetToken`の保存形式）
- 実装: `infrastructure/security/devise_reset_token_digester.go`の`DeviseResetTokenDigester`（「8. Infrastructure層設計」）

> **②からの補足**: コーディング規約「7. インターフェース」の「利用側で定義する」方針に従い、利用側であるdomain/serviceパッケージにinterfaceを定義した（②に配置場所の明記はないが、コーディング規約が利用側定義を定めている）。

## Domain Event

### PasswordResetTokenIssued（`domain/event/password_reset_token_issued.go`）

- イベントstruct名: `PasswordResetTokenIssued`
- 保持するフィールド: `AccountID uint`, `Email string`, `Token string`（メールに載せる**生の**トークン。DBには保存しない）, `IssuedAt time.Time`
- 発火元: `RequestPasswordResetUseCase`（対象ユーザーが存在しリセットトークンが発行された時点）

---

# 4. クラス図

基盤編「4. クラス図」を参照。本書は`PasswordResetLifecyclePolicy`・`ResetTokenDigester`・4つのUseCaseを追加するのみである。

---

# 5. 状態遷移図

基盤編「5. 状態遷移図」の「PasswordResetToken」を参照。本書の4つのUseCaseが、`Issued`（`RequestPasswordResetUseCase`・`IssuePasswordSetupTokenUseCase`）→`Consumed`（`ChangePasswordUseCase`）の遷移、および`Issued`→`Expired`の判定（`VerifyResetTokenUseCase`・`ChangePasswordUseCase`いずれも読み取り）を担う。

---

# 6. Application層設計

## DTO（Command / Query）

DTOは`application/dto/`に、UseCaseごとに`{usecase名}_dto.go`として置く（`RequestPasswordResetCommand`・`RequestPasswordResetResult`は`request_password_reset_dto.go`、`ChangePasswordCommand`・`ChangePasswordResult`は`change_password_dto.go`、`VerifyResetTokenQuery`・`VerifyResetTokenResult`は`verify_reset_token_dto.go`、`IssuePasswordSetupTokenCommand`・`IssuePasswordSetupTokenResult`は`issue_password_setup_token_dto.go`）。

|struct名|フィールド|区分|
|-|-|-|
|`RequestPasswordResetCommand`|`Email string`|Command|
|`RequestPasswordResetResult`|`Message string`|出力（常に固定の成功メッセージ）|
|`ChangePasswordCommand`|`ResetPasswordToken string`, `Password string`, `PasswordConfirmation string`|Command|
|`ChangePasswordResult`|`Message string`|出力|
|`VerifyResetTokenQuery`|`ResetPasswordToken string`|Query|
|`VerifyResetTokenResult`|`Message string`|出力（有効な場合のみ。`トークンは有効です。`）|
|`IssuePasswordSetupTokenCommand`|`AccountID uint`|Command|
|`IssuePasswordSetupTokenResult`|`RawToken string`|出力（メールに載せる生のトークン）|

## UseCase

### RequestPasswordResetUseCase（`application/usecase/request_password_reset_usecase.go`）

- struct名: `RequestPasswordResetUseCase`
- コンストラクタが受け取る依存: `AccountRepository`, `ResetTokenGenerator`（Interface、後述）, `service.ResetTokenDigester`（Interface）, `transaction.Manager`, `PasswordResetNotifier`（Interface、`request_password_reset_usecase.go`で利用側定義）
- 公開メソッド: `(u *RequestPasswordResetUseCase) Execute(ctx context.Context, cmd dto.RequestPasswordResetCommand) (dto.RequestPasswordResetResult, error)`
- 処理ステップ:
  1. `valueobject.NewEmail`で入力形式を検証する
  2. `AccountRepository.FindByEmail`で対象アカウントを検索する（退会済みは対象外、②「11. Repository設計」）
  3. 存在する場合のみ、`ResetTokenGenerator.Generate`で生のトークンを生成し、`ResetTokenDigester.Digest`でダイジェストを算出して、`transaction.Manager.WithinTransaction`内で`AccountRepository.SaveResetToken`（ダイジェストと発行日時）を実行する
  4. 存在する場合、`PasswordResetNotifier.NotifyPasswordResetRequested(ctx, event.PasswordResetTokenIssued{...})`を呼び出す（イベントには生のトークンを載せる）
  5. 存在有無に関わらず、常に同一の`RequestPasswordResetResult{Message: "..."}`を返す
- トランザクション境界: ユーザーが存在する場合のみ、トークン発行を1トランザクションとする
- 発生しうるApplication Error: なし（②の方針により、内部的な失敗理由は外部に露出させず常に成功として扱う。Infrastructure Errorのみ5xxとして伝播する）

> **②からの補足**: `ResetTokenGenerator`はセキュリティ用途の乱数生成であり、コーディング規約「23. `crypto/rand`」に従い`crypto/rand`ベースで実装する（`infrastructure/security/secure_token_generator.go`。セッション編が担当）。他Contextへの依存ではないため`dependency.go`には置かない（コーディング規約「7. インターフェース」の利用側定義）。

### IssuePasswordSetupTokenUseCase（`application/usecase/issue_password_setup_token_usecase.go`）

- struct名: `IssuePasswordSetupTokenUseCase`
- コンストラクタが受け取る依存: `AccountRepository`, `ResetTokenGenerator`, `service.ResetTokenDigester`, `transaction.Manager`
- 公開メソッド: `(u *IssuePasswordSetupTokenUseCase) Execute(ctx context.Context, cmd dto.IssuePasswordSetupTokenCommand) (dto.IssuePasswordSetupTokenResult, error)`
- 処理ステップ:
  1. `AccountRepository.FindByID`で対象アカウントを取得する（不存在・退会済みは`ErrAccountNotFound`）
  2. `ResetTokenGenerator.Generate`で生のトークンを生成し、`ResetTokenDigester.Digest`でダイジェストを算出する
  3. `transaction.Manager.WithinTransaction`内で`AccountRepository.SaveResetToken`を実行する（呼び出し側のトランザクションが`ctx`にあればそれに参加する。規約「11. Transaction実装パターン（TransactionManager）」の「呼び出し側トランザクションの引き継ぎ」）
  4. `IssuePasswordSetupTokenResult{RawToken}`を返す
- トランザクション境界: 呼び出し側のトランザクションがあればそれに参加し、なければ自分で開始する（②「12. UseCase設計」）
- 発生しうるApplication Error: `ErrAccountNotFound`

> **②からの補足**: 招待メールの文面・リンク・送信は呼び出し側（`user` Context）の責務であり、本UseCaseは生のトークンを返すのみである（②「12. UseCase設計」の`IssuePasswordSetupTokenUseCase`）。`user`③の`TokenIssuer.IssueInvitationToken(ctx, userID uint) (rawToken string, err error)`は、本Contextの`Context.IssuePasswordSetupToken`（「8. Infrastructure層設計」）へ委譲する。

### ChangePasswordUseCase（`application/usecase/change_password_usecase.go`）

- struct名: `ChangePasswordUseCase`
- コンストラクタが受け取る依存: `AccountRepository`, `UserRoleRepository`, `*service.PasswordResetLifecyclePolicy`, `service.ResetTokenDigester`, `valueobject.ResetTokenValidityPeriod`, `PasswordHasher`, `transaction.Manager`
- 公開メソッド: `(u *ChangePasswordUseCase) Execute(ctx context.Context, cmd dto.ChangePasswordCommand) (dto.ChangePasswordResult, error)`
- 処理ステップ:
  1. `valueobject.NewRawPassword`で入力を検証し、`ValidateLength`で文字数を検証し、確認用パスワードとの一致を検証する
  2. `PasswordHasher.Hash`で新パスワードをハッシュ化する
  3. `transaction.Manager.WithinTransaction`内で以下を実行する（②「12. UseCase設計」: 検証と消費の間に別のリクエストが割り込む二重使用を防ぐため、検索から更新までを1トランザクションとする）
     1. `ResetTokenDigester.Digest`でトークンのダイジェストを算出し、`AccountRepository.FindByResetToken`で対象アカウントを検索する（見つからない場合は`ErrResetTokenNotFound`）
     2. `PasswordResetLifecyclePolicy.CanConsume`でトークンの有効性を判定する
     3. `UserRoleRepository.FindByID(ctx, account.UserRoleID)`でアカウントのロール名を取得する。`found == false`（`guardian`）の場合は、`CompleteInvitation`の対象外（変更なし）として扱う。ロール自体が不存在の場合はInfrastructure Error扱い
     4. `account.CompleteInvitation(roleName)`で招待待ちを解消する（管理者・教員・生徒の`PasswordResetRequired`が偽になる）
     5. `AccountRepository.UpdatePasswordAndConsumeResetToken(ctx, account.ID, newPasswordHash, account.PasswordResetRequired)`を実行する（パスワードハッシュ更新・トークン消費・招待状態の反映を1操作で行う）
  4. `ChangePasswordResult`を返す
- トランザクション境界: トークンの検索・有効性判定からパスワード更新・トークン消費・招待待ちの解消（教員・生徒の場合）までを1トランザクションとする
- 発生しうるApplication Error: `ErrResetTokenNotFound`, `ErrResetTokenExpired`, `ErrResetTokenNotIssued`, `ErrPasswordConfirmationMismatch`, `ErrPasswordTooShort`, `ErrPasswordTooLong`

> **②からの補足**: 招待メールのリンクからのパスワード設定は、パスワードリセットと同じトークンの消費であるため、`ChangePasswordUseCase`が招待待ち→招待完了の遷移を担う（②「10. 状態遷移図」「12. UseCase設計」）。招待待ちの解消の対象ロールは、Rails現行の`Auth::ChangePasswordService`に従い管理者・教員・生徒である。既に招待完了のアカウント（招待とは無関係の通常のパスワードリセット）では、`PasswordResetRequired`は偽のまま変化しない。新たなDomain Errorは追加しない。

### VerifyResetTokenUseCase（`application/usecase/verify_reset_token_usecase.go`）

- struct名: `VerifyResetTokenUseCase`
- コンストラクタが受け取る依存: `AccountRepository`, `*service.PasswordResetLifecyclePolicy`, `service.ResetTokenDigester`, `valueobject.ResetTokenValidityPeriod`
- 公開メソッド: `(u *VerifyResetTokenUseCase) Execute(ctx context.Context, query dto.VerifyResetTokenQuery) (dto.VerifyResetTokenResult, error)`
- 処理ステップ:
  1. `ResetTokenDigester.Digest`でダイジェストを算出し、`AccountRepository.FindByResetToken`で対象アカウントを検索する
  2. 見つからない場合は、`ErrResetTokenNotFound`を404の`AppError`（`apperror.NewNotFound`）に変換して返す
  3. 見つかった場合、`PasswordResetLifecyclePolicy.CanConsume`で判定し、`ErrResetTokenExpired`の場合は`UnauthorizedError`（401、メッセージ「トークンの有効期限が切れています。」。基盤編「6. Application層設計」）に変換して返す
  4. 有効な場合、`VerifyResetTokenResult{Message: "トークンは有効です。"}`を返す
- トランザクション境界: なし（読み取りのみ）
- 発生しうるApplication Error: トークン不存在（404）、有効期限切れ（401）。②「19. API仕様」のとおり、Rails現行と同じ挙動である

---

---

# 7. シーケンス図・処理フロー図

## シーケンス図（ChangePasswordUseCase）

```mermaid
sequenceDiagram
    participant H as PasswordResetHandler
    participant UC as ChangePasswordUseCase
    participant PH as PasswordHasher
    participant TM as transaction.Manager
    participant D as ResetTokenDigester
    participant AR as AccountRepository
    participant P as PasswordResetLifecyclePolicy
    participant URR as UserRoleRepository

    H->>UC: Execute(ctx, ChangePasswordCommand)
    UC->>PH: Hash(newPassword)
    PH-->>UC: newPasswordHash
    UC->>TM: WithinTransaction(ctx, fn)
    TM->>D: Digest(rawToken)
    D-->>TM: tokenDigest
    TM->>AR: FindByResetToken(ctx, tokenDigest)
    AR-->>TM: *entity.Account
    TM->>P: CanConsume(account.ResetToken, now, period)
    P-->>TM: nil(有効)
    TM->>URR: FindByID(ctx, account.UserRoleID)
    URR-->>TM: ロール名
    TM->>TM: account.CompleteInvitation(roleName)
    TM->>AR: UpdatePasswordAndConsumeResetToken(ctx, account.ID, newPasswordHash, account.PasswordResetRequired)
    AR-->>TM: nil
    TM-->>UC: nil
    UC-->>H: dto.ChangePasswordResult
```

## 処理フロー図

省略する。理由: トークン検証の分岐（`PasswordResetLifecyclePolicy.CanConsume`）はDomain Serviceに閉じており、Handler・UseCaseレベルの条件分岐は単純な直列処理である。

---

# 8. Infrastructure層設計

## 認証技術アダプタ（本書の担当）

|実装対象|呼び出し元|実装方針|
|-|-|-|
|`DeviseResetTokenDigester`（`infrastructure/security/devise_reset_token_digester.go`）|`RequestPasswordResetUseCase`・`IssuePasswordSetupTokenUseCase`・`ChangePasswordUseCase`・`VerifyResetTokenUseCase`（`service.ResetTokenDigester`）|`domain/service.ResetTokenDigester`を実装する。Rails現行（Devise 4.9.4・Rails 8.0・`load_defaults 7.1`）が保存するダイジェストと同じ値を返す。算出手順は次のとおり。(1) 鍵を`crypto/pbkdf2`の`pbkdf2.Key(sha256.New, secretKeyBase, []byte("Devise reset_password_token"), 1000, 64)`で導出する（`ActiveSupport::KeyGenerator`の既定の反復回数1000・鍵長64バイト、ダイジェストはSHA256）。(2) その鍵で`HMAC-SHA256(rawToken)`を算出し、16進小文字文字列を返す。鍵の導出はコンストラクタ`NewDeviseResetTokenDigester(secretKeyBase string) (*DeviseResetTokenDigester, error)`で1回だけ行う。`pbkdf2.Key`が`error`を返した場合、コンストラクタは`fmt.Errorf`で包んだ`error`を返し、`main.go`が起動時に失敗させる。`secretKeyBase`は`config.Config.SecretKeyBase`（環境変数`SECRET_KEY_BASE`）から渡す|

> **根拠**: 算出手順は、Devise 4.9.4の`Devise::TokenGenerator#digest`（`OpenSSL::HMAC.hexdigest("SHA256", key_for(column), value)`、`key_for`は`generate_key("Devise reset_password_token")`）と、Rails 8.0の`load_defaults 7.0`以降が`ActiveSupport::KeyGenerator`のダイジェストをSHA256とする設定を読み、Railsアプリのコンテナで`secret_key_base`＝128桁の`a`、トークン＝`sampletoken123`から得た実測値`7398fd58f64cbed90cac84d812b1e4559d9b223b9175d60796ba1830f8f38ce6`が、上記の手順による値と一致することを確認して確定した。`SECRET_KEY_BASE`には、Railsが実際に使う`secret_key_base`（本番はRailsの`credentials.yml.enc`、または環境変数`SECRET_KEY_BASE`）と同じ値を設定する。値が異なると、Rails発行済みのリセットトークンを照会できなくなる。

`SecureTokenGenerator`は、セッション編が担当する（`LogoutUseCase`の`JTIGenerator`と、本書の`ResetTokenGenerator`の両方に使う）。

## 外部連携実装（本書の担当）

### 通知（`infrastructure/mail/auth_notifier.go`）

- struct名: `AuthNotifier`（`application/usecase`層で利用側が定義する2つのインターフェース、`PasswordResetNotifier`（本書）と`AccountActivationNotifier`（登録編）の両方を実装する）
- インターフェース定義（`application/usecase`層、利用側で定義。コーディング規約「7. インターフェース」）:

```go
// request_password_reset_usecase.go（本書）
type PasswordResetNotifier interface {
    NotifyPasswordResetRequested(ctx context.Context, evt event.PasswordResetTokenIssued) error
}

// AccountActivationNotifier は登録編の`register_usecase.go`で定義する（本実装が満たすメソッド: NotifyAccountActivated(ctx, event.AccountActivated) error）
```

- 実装方針: アーキテクチャ規約「13. 非同期ジョブ実行パターン（JobQueue）」の「ベストエフォートで良い処理」区分に従い、`jobs`テーブルを経由せず、各メソッド内で`go func() { ... }()`によりgoroutineを直接起動してメール送信基盤を呼び出す。`ctx`はリクエストの生存期間に紐づけず`context.Background()`を使用する（規約13章の例に準拠）。送信失敗はログ出力のみで、呼び出し元（UseCase）へはエラーを伝播させない
- 2つのインターフェースはメール送信という技術的関心事の抽象化であり、他Contextの業務データを参照しないため`dependency.go`には置かない（利用側で定義するインターフェースとして`application/usecase`に置く）

`cache/`・`queue/`は対象外（②に該当要件の記載なし。非同期メール送信は上記のとおり規約13章の「ベストエフォート処理」で扱うため`jobs`テーブル基盤は不要）。

## 依存関係の組み立て（`context.go`）

規約「14. 依存関係の組み立て（DI配線）」の「Context単位の組み立て関数」に従い、`NewContext`を`context.go`に置く。

|項目|内容|
|-|-|
|関数|`NewContext(db *gorm.DB, cfg *config.Config, profileContext *profile.Context, masterDataContext *masterdata.Context, teacherPermissionReader TeacherPermissionReader) *Context`|
|組み立てる内容|`AccountRepository`・`UserRoleRepository`実装、3つのアダプタ（`ProfileReader`・`HighSchoolDirectory`・`GradeDirectory`。`TeacherPermissionReader`は引数で受け取る）、`UserDetailAssembler`、各Domain Service・`ResetTokenValidityPeriod`（6時間）・`DeviseResetTokenDigester`・`SecureTokenGenerator`・`JWTTokenIssuer`・`JWTTokenVerifier`・`AuthNotifier`を生成し、共通の`transaction.Manager`（`gormtx`）とあわせて各UseCaseへ注入する。4つのHandlerへ注入する|
|公開するもの|ルーティング登録に必要な4つのHandler、`VerifyAccessToken`、`IssuePasswordSetupToken`|
|型の再公開|`NewContext`の引数と`cmd/server/`の実装が使う型（`TeacherPermissionReader`・`TeacherPermissionSummary`）を、`application/dependency.go`の型の型エイリアス（`type X = application.X`）として`context.go`で再公開する（アーキテクチャ規約「4. Bounded Context構成」の「代表例」）。他Contextと`cmd/server/`はルートのpackage（`authentication`）だけをimportする|

**`TeacherPermissionReader`の実装（`cmd/server/authentication_teacher_permission_reader.go`、package `main`）**: `teacher-permission` Contextが公開する教員権限の参照操作を呼び出し、`authentication.TeacherPermissionSummary`へ変換する非公開structで、`main.go`が`authentication.NewContext`へ渡す。権限設定が無い場合は`nil, nil`を返す。本Contextは`teacher-permission`のpackageをimportしない（基盤編「2. ディレクトリ構成」の「`TeacherPermissionReader`の実装を`cmd/server/`に置く理由」）。

**本Contextが他Contextへ公開する操作は次の2つである。**

- `(c *Context) VerifyAccessToken(ctx context.Context, token string) (currentuser.User, bool, error)`。`VerifyAccessTokenUseCase`（セッション編）を呼び、`ok == false`（無効）・`error`（技術的障害）・有効な場合の`currentuser.User`（`AccountID`・`Role`）へ変換して返す。`main.go`が`middleware.AuthMiddleware(authCtx.VerifyAccessToken)`として認証Middlewareを組み立て、各Contextの`RegisterRoutes`へ`auth`として渡す（Gin規約「2. ルートグルーピング」「3. ミドルウェア」）
- `(c *Context) IssuePasswordSetupToken(ctx context.Context, accountID uint) (rawToken string, err error)`。`IssuePasswordSetupTokenUseCase`を呼ぶ。`user` Contextが招待メールの送信で呼ぶ（②「3. Bounded Context」・`user`②「論点と決定」3。`user`③の`TokenIssuer.IssueInvitationToken`の委譲先）

他Contextが参照する必要のある事実（ロール・所属校・学年）は、従来どおり`user` Contextが別途公開する（ユーザー基盤機能③「2. ディレクトリ構成」の`Context`）。

---

# 9. Presentation層設計

## Handler

### PasswordResetHandler（`presentation/handler/password_reset_handler.go`）

- struct名: `PasswordResetHandler`
- 対応する呼び出し先: `*usecase.RequestPasswordResetUseCase`, `*usecase.ChangePasswordUseCase`, `*usecase.VerifyResetTokenUseCase`
- メソッド一覧:

|メソッド|HTTPメソッド|パス|
|-|-|-|
|`RequestReset`|POST|`/api/v1/password/reset/request`|
|`ChangePassword`|PATCH|`/api/v1/password/reset`|
|`VerifyResetToken`|POST|`/api/v1/password/verify`|

- 各メソッド処理順序: リクエストバインド → Presentation Validation（型・必須・メール形式チェック）→ 対応するUseCase呼び出し → `response.MessageResponse`へ変換して返却

## Request / Response DTO

### Request（`presentation/request/password_reset_request.go`）

|struct名|フィールドと型|バリデーションタグ／チェック内容|
|-|-|-|
|`PasswordResetRequestRequest`|`Email string`|`binding:"required,email"`|
|`ChangePasswordRequest`|`ResetPasswordToken string`, `Password string`, `PasswordConfirmation string`|`binding:"required"`|
|`VerifyResetTokenRequest`|`ResetPasswordToken string`|`binding:"required"`|

### Response

本書専用のResponse DTOは作成しない。`RequestReset`・`ChangePassword`・`VerifyResetToken`のResponseは、いずれも基盤編「9. Presentation層設計」の`MessageResponse`に従う（`VerifyResetToken`は成功時`{"message": "トークンは有効です。"}`）。

## Routing（`presentation/routes.go`）

全エンドポイントのルートを1ファイルに登録する（Gin規約「2. ルートグルーピング」）。`RegisterRoutes(rg *gin.RouterGroup, auth gin.HandlerFunc, csrf gin.HandlerFunc, ...)`は、`auth`（認証Middleware）と、ログアウトのCSRF検証用の`csrf`を`gin.HandlerFunc`で受け取る（`main.go`が渡す。Gin規約「2. ルートグルーピング」）。

|Method|Path|Handler|Middleware|
|-|-|-|-|
|POST|`/api/v1/user/login`|`SessionHandler.Login`|なし|
|DELETE|`/api/v1/user/logout`|`SessionHandler.Logout`|`auth`・`csrf`|
|GET|`/api/v1/me`|`CurrentUserHandler.GetCurrentUser`|`auth`|
|POST|`/api/v1/student/signup`・`/api/v1/teacher/signup`・`/api/v1/admin/signup`|`RegistrationHandler.SignUp`|なし|
|POST|`/api/v1/password/reset/request`|`PasswordResetHandler.RequestReset`|なし|
|PATCH|`/api/v1/password/reset`|`PasswordResetHandler.ChangePassword`|なし|
|POST|`/api/v1/password/verify`|`PasswordResetHandler.VerifyResetToken`|なし|

CSRF検証の適用範囲は、Gin規約「5. CSRF対策」の「適用範囲」のとおり、Cookieで認可される状態変更であるログアウトのみである。ログイン・登録・パスワードリセット系はCookieで認可されないため対象外とする。

---

# 10. API仕様

|Method|Path|Handler|Request|Response|Status Code|
|-|-|-|-|-|-|
|POST|/api/v1/password/reset/request|`PasswordResetHandler.RequestReset`|`PasswordResetRequestRequest`|`MessageResponse`|200|
|PATCH|/api/v1/password/reset|`PasswordResetHandler.ChangePassword`|`ChangePasswordRequest`|`MessageResponse`|200|
|POST|/api/v1/password/verify|`PasswordResetHandler.VerifyResetToken`|`VerifyResetTokenRequest`|`MessageResponse`|200|

## Errorケース

|条件|Status Code|Error内容|
|-|-|-|
|`PATCH /password/reset`: リセットトークンに一致するアカウントが存在しない|422|`ErrResetTokenNotFound`|
|`PATCH /password/reset`: リセットトークンが有効期限切れ|422|`ErrResetTokenExpired`|
|`PATCH /password/reset`: リセットトークンが発行されていない状態での消費操作|422|`ErrResetTokenNotIssued`|
|`PATCH /password/reset`: パスワードと確認用パスワードが一致しない|422|`ErrPasswordConfirmationMismatch`|
|`PATCH /password/reset`: パスワードが6文字未満|422|`ErrPasswordTooShort`|
|`PATCH /password/reset`: パスワードが128文字超|422|`ErrPasswordTooLong`|
|`RequestReset`の対象ユーザー不存在・退会済み|200|エラーにしない。常に固定の成功メッセージを返す（②「17. Error設計」）|
|`POST /password/verify`: トークンに紐づくユーザーが存在しない|404|`{"errors": ["ユーザーが見つかりません。"]}`（`ErrResetTokenNotFound`を変換）|
|`POST /password/verify`: トークンが有効期限切れ|401|`{"errors": ["トークンの有効期限が切れています。"]}`（`ErrResetTokenExpired`を`UnauthorizedError`へ変換）|
|Request DTOバリデーションエラー|422|Presentation Validation|

---

# 11. Transaction実装方針

基盤編「11. Transaction実装方針」を参照。本書のUseCaseは以下のとおりである。

|UseCase|終了箇所|
|-|-|
|`RequestPasswordResetUseCase`|`AccountRepository.SaveResetToken`完了時点でCommit（対象ユーザーが存在する場合のみトランザクションを使用）|
|`ChangePasswordUseCase`|トークンの検索・有効性判定から`AccountRepository.UpdatePasswordAndConsumeResetToken`までを1つの`WithinTransaction`内で行い、完了時点でCommit、トークン検証失敗時はRollback|
|`IssuePasswordSetupTokenUseCase`|`AccountRepository.SaveResetToken`完了時点でCommit（呼び出し側のトランザクションがあればそれに参加する）|
|`VerifyResetTokenUseCase`|トランザクションを使用しない（読み取りのみ）|

`PasswordResetNotifier`の呼び出しはCommit後に行い、トランザクションのスコープ外とする（②「14. Transaction設計」）。

---

# 12. Validation実装方針

基盤編「12. Validation実装方針」の各Requestの行を参照。本書に固有の業務ルール検証は以下のとおりである。

- `ChangePasswordUseCase` / `VerifyResetTokenUseCase`: `PasswordResetLifecyclePolicy.CanConsume`によるトークン有効性判定（期間は6時間）
- `ChangePasswordUseCase`: `RawPassword.Matches`によるパスワード確認一致判定

---

# 13. Authorization実装方針

基盤編「13. Authorization実装方針」を参照。パスワードリセット系エンドポイントは認証チェック対象外（Middlewareを適用しない）であり、各UseCaseは認証済みユーザーの有無に依存しない業務ルールの検証のみを行う。

---

# 14. Error実装方針

基盤編「14. Error実装方針」のエラー対応表を参照。本書固有の追加はない（上記「10. API仕様」のErrorケースは基盤編の表の抜粋である）。

---

# 15. GORM / DBクエリ設計

基盤編「15. GORM / DBクエリ設計」を参照。本書固有のGORMモデルはない。

---

# 16. テストケース設計（本書の担当分）

基盤編が担当するDomain Test・Repository Testは基盤編を参照。本書は本スライス固有のDomain・UseCase・Handlerのテストを扱う。

## Domain Test

|対象|テストケース|
|-|-|
|`PasswordResetLifecyclePolicy.CanConsume`|未発行・期限切れ（6時間経過）・有効の3状態での判定|

## Infrastructure Test

|対象|テストケース|
|-|-|
|`TeacherPermissionReader`実装（`cmd/server/`）|`teacher-permission`側への呼び出しパラメータが正しいこと／戻り値が`TeacherPermissionSummary`へ正しく変換されること／権限設定が無い場合に`nil`を返すこと|
|`DeviseResetTokenDigester.Digest`|同じ入力で同じダイジェストになること／入力が異なれば別のダイジェストになること／`secret_key_base`が128桁の`a`・トークンが`sampletoken123`のとき`7398fd58f64cbed90cac84d812b1e4559d9b223b9175d60796ba1830f8f38ce6`になること（Rails（Devise）で得た値。Rails現行との互換の確認）|

## UseCase Test

|対象|テストケース|
|-|-|
|`RequestPasswordResetUseCase`|対象ユーザーが存在する場合にダイジェストが保存され、生のトークンで通知されること／存在しない場合も同一の成功メッセージが返ること（列挙防止）／退会済みユーザーが対象から除外されること|
|`IssuePasswordSetupTokenUseCase`|生のトークンが返りダイジェストが保存されること／不存在・退会済みで`ErrAccountNotFound`になること／呼び出し側のトランザクションに参加すること|
|`ChangePasswordUseCase`|正しいトークンでパスワードが更新されること／期限切れ・未発行・不一致トークンでそれぞれ区別されたエラーになること／教員・生徒で招待待ちが解消されること／管理者で招待待ちが変化しないこと／検索から更新までが1つのトランザクション内で行われること|
|`VerifyResetTokenUseCase`|有効なトークンで成功メッセージ／不存在で404／期限切れで401になること|

## Handler Test

|対象|テストケース|
|-|-|
|`PasswordResetHandler.RequestReset`|正常系で200（常に同一メッセージ）|
|`PasswordResetHandler.ChangePassword`|正常系で200／トークン不正で422|
|`PasswordResetHandler.VerifyResetToken`|正常系で200と`{"message": "トークンは有効です。"}`／トークン不存在で404／期限切れで401|

## Integration Test

|対象|テストケース|
|-|-|
|`POST /api/v1/password/reset/request` → `PATCH /api/v1/password/reset`|一連の流れでパスワードリセットが完了し、新しいパスワードでログインできること|
|`POST /api/v1/user/login` → `GET /api/v1/me` → `DELETE /api/v1/user/logout`（`Context.VerifyAccessToken`経由の`AuthMiddleware`）|ログアウトのCSRF検証が有効であること（トークンなしで403）／ログイン・登録・パスワードリセット系はCSRF検証なしで成功すること／ログアウト後の同じトークンで401になること|

---

# 17. ②からの補足事項

②に明記がなく、実装のために本書で補った内容である。基盤編「17. ②からの補足事項」に記載した内容に加え、本書固有のものを以下に示す。

|判断した内容|判断理由|推測か|
|-|-|-|
|`ResetTokenDigester`を設け、リセットトークンを`Digest`したうえで保存・照会する|②「6. Entity設計」の`PasswordResetToken`が、Rails現行（Devise）と互換のダイジェスト保存を定めているため。算出手順はDevise 4.9.4のソースとRailsアプリのコンテナでの実測値で確認済み（「8. Infrastructure層設計」の「根拠」）|推測ではない（①②・Devise 4.9.4のソース・Railsでの実測に基づく）|
|`RegisterRoutes`が`csrf gin.HandlerFunc`を引数に受け取る|Gin規約「2. ルートグルーピング」が、Cookieで認可される状態変更のルートを持つContextは`auth`と同じ形で`csrf`を受け取ると定めているため|推測ではない（Gin規約に基づく）|
|`TeacherPermissionReader`の実装を`cmd/server/authentication_teacher_permission_reader.go`に置き、`NewContext`の引数で受け取る|`authentication → teacher-permission → user → authentication`の循環を避けるため。アーキテクチャ規約「5. Context間連携ルール」の例外に従う（②「3. Bounded Context」）|推測ではない（規約・②に基づく。ユーザーの判断、2026-12-05）|
|`IssuePasswordSetupTokenUseCase`が、メールの送信・文面を持たず生のトークンを返すのみとした|②「12. UseCase設計」が、メールの送信依頼は呼び出し側（`user` Context）の責務としているため|推測ではない（②・`user`②に基づく）|
|`ChangePasswordUseCase`で、`guardian`ロール（`UserRoleRepository.FindByID`が`found == false`）のアカウントは招待待ちの解消の対象外とした|②「19. API仕様」で`guardian`は一旦対象外としたが、パスワードリセットの対象から外すかは②に記載がない。Rails現行の`ChangePasswordService`は`password_reset_required`のクリア対象を管理者・教員・生徒に限る（①「5. API / 処理詳細」のパスワード更新。`guardian`は対象外）|推測ではない（①・Railsの実体に基づく）|
|通知のインターフェースを、利用側ごとに`PasswordResetNotifier`（本書）・`AccountActivationNotifier`（登録編）に分け、`dependency.go`に置かず`application/usecase`層で利用側定義した。実装の`mail.AuthNotifier`が両方を実装する|メール送信という技術的関心事の抽象化であり、他Contextの業務データを参照する依存ではないため（コーディング規約「7. インターフェース」）|推測ではない|

上記以外の設計判断は基盤編の記載をそのまま踏襲する。
