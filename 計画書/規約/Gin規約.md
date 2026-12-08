# Gin規約

## 0. 本プロジェクトでの採用方針

以下は、Gin標準の規約（1章以降）を前提として、本プロジェクトで実際に採用する仕様を確定したものである。

### ルーティング構成

ルートグループはBounded Context単位（アーキテクチャ規約「4. Bounded Context構成」）で切る。1つの`routes.go`は1つのContextのルートのみを登録する。

### Bindingの方針

入力バインドには`ShouldBind`系（`ShouldBindJSON`等）のみを使用し、`Bind`系（`BindJSON`等の自動400応答）は使用しない。エラーハンドリングをアプリケーション側で一元的に制御するため（詳細は「8. エラーハンドリングミドルウェア」）。

### エラーハンドリングの方針

Handlerは、UseCase（またはTransaction Script/Active Recordの場合は該当関数・Store）から返されたエラーを`c.Error(err)`でgin.Contextへ登録するだけに留める。実際のエラー種別判定・ログ出力・レスポンス整形は、集中エラーハンドリングミドルウェア1箇所で行う。これは、アーキテクチャ規約「12. Error変換パターン（AppError）」の「Presentation層で`errors.As`を1回だけ呼び出す」という方針を、Ginのミドルウェア機構で具体的に実現したものである。

### ミドルウェアの配置

アーキテクチャ規約「7. 横断的関心事の置き場所」に従い、以下をGinのMiddlewareとして実装する。

|関心事|Middleware|登録範囲|
|-|-|-|
|認証（本人確認）|`AuthMiddleware`|認証が必要なルートグループにのみ`Use`|
|認可（役割チェック）|`RequireRole(enforcer)`（Casbin RBAC、詳細は「4. 認可（Casbin RBAC）」）|`AuthMiddleware`の後段で、認証が必要なルートグループに`Use`|
|エラーハンドリング|`ErrorHandler`|ルーター全体に`Use`（`AccessLogger`の次）|
|アクセスログ|`AccessLogger`|ルーター全体に最初に`Use`（最も外側）|

`router.Use`は、先に登録したものが外側になる。`AccessLogger`を最初に登録し、`ErrorHandler`をその次に登録する。

```go
router.Use(
    AccessLogger(logger),
    ErrorHandler(logger),
)
```

`AccessLogger`は`c.Next()`の後に`c.Writer.Status()`を記録する（「3. ミドルウェア」）。`ErrorHandler`より内側に置くと、`ErrorHandler`がエラーレスポンスのステータスを書く前にログを出すことになり、失敗したリクエストのアクセスログに200が記録される。

---

## 1. ルーティング

パスパラメータは`:name`（1セグメント）または`*action`（それ以降すべて、先頭スラッシュを含む）で定義し、`c.Param("name")`で取得する。

```go
// Good
router.GET("/tasks/:id", func(c *gin.Context) {
    id := c.Param("id")
    // ...
})
```

クエリパラメータは`c.Query("key")`（未指定時は空文字列）または`c.DefaultQuery("key", "default")`（未指定時のデフォルト値）で取得する。`c.Query`はURLクエリ文字列のみを読み、`c.PostForm`はリクエストボディのみを読む。両者は混同しない。

```go
// Good
page := c.DefaultQuery("page", "1")
```

パス・クエリの単純な値取得を超えて、複数フィールドをまとめて扱う場合は「4. Model BindingとValidation」の`ShouldBindQuery`を使用する。

---

## 2. ルートグルーピング

`router.Group()`でURLプレフィックスとミドルウェアを共有するルート集合を作る。グループはネストでき、内側のグループは外側のプレフィックス・ミドルウェアを継承する。

```go
// Good
api := router.Group("/api")
{
    v1 := api.Group("/v1")
    {
        tasks := v1.Group("/tasks")
        tasks.Use(auth)
        {
            tasks.GET("", handler.ListTasks)
            tasks.POST("", handler.CreateTask)
        }
    }
}
```

Context単位でルート登録関数を分割し、各Contextのルート登録関数が自分のグループのみを構築する（配置はアーキテクチャ規約「4. Bounded Context構成」の「ディレクトリ構成」のとおり、Contextディレクトリ配下の`presentation/routes.go`）。

```go
// Good
// internal/taskmanagement/presentation/routes.go
func RegisterRoutes(rg *gin.RouterGroup, h *Handler) {
    tasks := rg.Group("/tasks")
    tasks.GET("", h.ListTasks)
    tasks.POST("", h.CreateTask)
}
```

認証が必要なルートグループを持つContextの`RegisterRoutes`は、認証ミドルウェア（`AuthMiddleware`）を`gin.HandlerFunc`の引数`auth`として受け取り、認証が必要なグループにのみ`Use(auth)`する。`main.go`が`AuthMiddleware`を渡す。Contextが認証ミドルウェアの生成を知らずに済み、テストでは任意のミドルウェアを渡して認証の有無ごとの挙動を検証できる。認証が不要なルートだけを持つContextは、`auth`を受け取らない。

Cookieで認可される状態変更（POST / PATCH / PUT / DELETE）のルートを持つContextの`RegisterRoutes`は、CSRF検証ミドルウェア（「5. CSRF対策」の`CSRFMiddleware`）も`auth`と同じ形で`gin.HandlerFunc`の引数`csrf`として受け取り、該当ルートにのみ`Use(csrf)`する。`main.go`が`CSRFMiddleware(...)`を渡す。引数の順序は`rg`、`auth`、`csrf`、Handlerとする。

```go
// Good
// internal/masterdata/presentation/routes.go
func RegisterRoutes(rg *gin.RouterGroup, auth gin.HandlerFunc, h *Handler) {
    rg.GET("/prefectures", h.ListPrefectures) // 認証なし

    authed := rg.Group("")
    authed.Use(auth)
    authed.GET("/addresses", h.SearchAddresses) // 認証あり
}
```

```go
// Bad
// main.go にすべてのContextのルートを直接書き並べる
router.GET("/tasks", taskHandler.List)
router.GET("/goals", goalHandler.List)
router.GET("/announcements", announcementHandler.List)
// ...Contextをまたいだ大量のルートが1ファイルに集中する
```

---

## 3. ミドルウェア

ミドルウェアは`gin.HandlerFunc`を返す関数として定義する。`c.Next()`の前が「リクエスト処理前」、後が「レスポンス後処理」にあたる。

```go
// Good
func AccessLogger(logger *slog.Logger) gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()

        c.Next() // ハンドラを実行

        logger.InfoContext(c.Request.Context(), "request",
            "method", c.Request.Method,
            "path", c.Request.URL.Path,
            "status", c.Writer.Status(),
            "duration_ms", time.Since(start).Milliseconds(),
        )
    }
}
```

認証・認可のように処理を中断する必要がある場合は`c.Next()`を呼ばず`c.Abort()`（または`c.AbortWithStatus()`）を使用する。

### AuthMiddleware

`AuthMiddleware`は`internal/shared/middleware`に置く。トークンの取り出しとcurrent userの格納だけを行い、トークンの検証（署名・有効期限・アカウントの失効・ロールの取得）は認証Contextが公開する関数（`VerifyFunc`）に委ねる。`internal/shared/`は複数のContextが共有する部品を置く場所であり（アーキテクチャ規約「4. Bounded Context構成」）、特定のContextが所有する`users`等のテーブルを直接引かない。

|項目|内容|
|-|-|
|型|`type VerifyFunc func(ctx context.Context, token string) (currentuser.User, bool, error)`|
|生成|`AuthMiddleware(verify VerifyFunc) gin.HandlerFunc`。`main.go`が`AuthMiddleware(authCtx.VerifyAccessToken)`を組み立て、`auth`として各Contextの`RegisterRoutes`へ渡す（「2. ルートグルーピング」）|
|トークンの出所|`Authorization: Bearer <token>`ヘッダーを優先し、無ければCookie`access_token`。どちらにも無い場合は`verify`を呼ばず401|
|`verify`の戻り値|`ok == false`: トークンが無効（署名・有効期限・失効）。401。`err != nil`: 検証の途中で起きた技術的障害（DB障害等）。`c.Error(err)`で登録して`c.Abort()`し、`ErrorHandler`が500にする|
|401の本文|`{"errors": ["ログインしてください"]}`（アーキテクチャ規約「15. API規約」の「全機能に共通するエラー」）。`c.AbortWithStatusJSON`で返す|
|成功時|`currentuser.WithUser`でcurrent userを`c.Request.Context()`に格納し、`c.Next()`を呼ぶ。Ginの`c.Set`は使わない（`RequireRole`・UseCase・application関数が`context.Context`から読むため。コーディング規約「20. context.Context」）|

```go
// Good
func AuthMiddleware(verify VerifyFunc) gin.HandlerFunc {
    return func(c *gin.Context) {
        token, ok := tokenFromRequest(c.Request)
        if !ok {
            abortUnauthenticated(c)
            return
        }

        user, ok, err := verify(c.Request.Context(), token)
        if err != nil {
            c.Error(err)
            c.Abort()
            return
        }

        if !ok {
            abortUnauthenticated(c)
            return
        }

        c.Request = c.Request.WithContext(currentuser.WithUser(c.Request.Context(), user))
        c.Next()
    }
}
```

`internal/shared/currentuser`は、current userの型（`User{AccountID uint, Role string}`。`Role`は`student`・`teacher`・`admin`）と、`WithUser`・`FromContext`・`RoleFromContext`を提供する。

グローバルに適用するミドルウェア（エラーハンドリング・アクセスログ等）は`router.Use()`で登録し、特定のルートグループにのみ必要なミドルウェア（認証・認可）はそのグループの`Use()`で登録する。すべてのミドルウェアをグローバルに登録しない。

### CORSミドルウェアは使わない

CORSミドルウェア（`gin-contrib/cors`等）は登録しない。フロントエンド（Next.js）がAPIリクエストを`rewrites`で中継しており、ブラウザから見るとAPIは同一オリジンになるため、CORSヘッダーを返す必要がない。詳細な前提と、別オリジン構成に変更する場合の見直し項目はアーキテクチャ規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」の「CORS」節に従う。

---

## 4. 認可（Casbin RBAC）

ロールレベルの粗い認可（アーキテクチャ規約「7. 横断的関心事の置き場所」の「認可（役割チェック）」）には[Casbin](https://casbin.org/)のRBACモデルを使用する。所有権・業務権限の判定（同「認可（所有権・業務権限）」）はCasbinの対象外とし、従来どおりUseCase/Domainに置く。「最後の有効教員は削除できない」のような、DBの状態に依存する業務ルールをCasbinのポリシーで表現しない。

### モデル定義

`sub`（ロール名: `student` / `teacher` / `admin`）・`obj`（URLパスパターン）・`act`（HTTPメソッド）の組み合わせで許可を判定する、ロールの上下関係を持たない単純なRBACモデルを使用する。ロール自体の割当（ユーザー→ロール）はCasbinで管理せず、既存の`users`/ロールテーブル（User Context）を単一の情報源とする。JWT検証（`AuthMiddleware`）で解決したロール文字列をそのまま`sub`として渡す。

```ini
# model.conf
[request_definition]
r = sub, obj, act

[policy_definition]
p = sub, obj, act

[policy_effect]
e = some(where (p.eft == allow))

[matchers]
m = r.sub == p.sub && keyMatch2(r.obj, p.obj) && r.act == p.act
```

### ポリシー定義

ポリシーはリポジトリに含む静的ファイル（`configs/casbin_policy.csv`）で管理する。ルート・ロールは開発者がコードと合わせて変更するものであり、管理画面から動的に変更する要件は現時点でないため、GORMアダプタ（DBでのポリシー管理）は導入しない。将来、実行時にポリシーを変更する要件が生じた場合に検討する。

```csv
p, admin, /api/v1/admin/*, *
p, teacher, /api/v1/teacher/*, *
p, teacher, /api/v1/tasks/*, GET
p, student, /api/v1/tasks/*, *
```

### ミドルウェア実装

`internal/shared/middleware`に、`AuthMiddleware`の後段で動作する`RequireRole`を実装する（0章の表のとおり、認証が必要なルートグループにのみ`Use`する）。

```go
// Good
func RequireRole(enforcer *casbin.Enforcer) gin.HandlerFunc {
    return func(c *gin.Context) {
        role, ok := currentuser.RoleFromContext(c.Request.Context()) // AuthMiddlewareが設定したロール
        if !ok {
            c.AbortWithStatus(http.StatusUnauthorized)
            return
        }

        allowed, err := enforcer.Enforce(role, c.Request.URL.Path, c.Request.Method)
        if err != nil {
            c.Error(fmt.Errorf("認可判定に失敗しました: %w", err))
            c.Abort()
            return
        }

        if !allowed {
            c.AbortWithStatus(http.StatusForbidden)
            return
        }

        c.Next()
    }
}
```

```go
// Bad
func RequireRole(role string) gin.HandlerFunc {
    return func(c *gin.Context) {
        // ルートごとに許可ロールをハードコードし、ルート追加のたびにミドルウェア定義を増やす
        if getRole(c) != role {
            c.AbortWithStatus(http.StatusForbidden)
        }
        c.Next()
    }
}
```

`enforcer`は`main.go`でファイルアダプタ（`casbin.NewEnforcer("model.conf", "configs/casbin_policy.csv")`）を用いて1つ生成し、アーキテクチャ規約「14. 依存関係の組み立て（DI配線）」に従ってコンストラクタ引数として各Contextの`NewContext`に渡す。

---

## 5. CSRF対策

認証機能はJWTをHTTP Only Cookieでクライアントに渡す方式を採用している（②文書「Cookie仕様は維持する」）。Authorizationヘッダーでトークンを送る方式と異なり、Cookieはブラウザが同一オリジン制約を受けずに自動送信するため、CSRF（Cross-Site Request Forgery）対策が必須になる。

### 方針

単一の対策に依存せず、多層防御とする。

1. JWT Cookieに`SameSite=Lax`（`Secure`・`HttpOnly`と併用）を設定する
2. 状態変更を伴うリクエスト（POST/PUT/PATCH/DELETE）に対し、Double Submit Cookieパターンによる追加のCSRFトークン検証を行う

SameSiteのみに依存しない理由: ブラウザの実装差異や設定によりSameSiteが期待どおりに機能しないケースがあるため、CSRFトークンによる検証を組み合わせる。

### Cookieの設定

```go
// Good
c.SetSameSite(http.SameSiteLaxMode)
c.SetCookie("jwt", token, maxAge, "/", domain, true /* secure */, true /* httpOnly */)
```

```go
// Bad
c.SetCookie("jwt", token, maxAge, "/", domain, true, true) // SameSite未設定（デフォルトのDefaultModeに委ねてしまう）
```

### CSRFトークン検証

サーバー側にセッションストアを持たないため、Double Submit Cookieパターンを実装する`gorilla/csrf`（`github.com/gorilla/csrf`）を使用する。`net/http`ミドルウェアとして提供されるため、Ginでは以下のようにラップする。

```go
// Good
func CSRFMiddleware(secret []byte) gin.HandlerFunc {
    protect := csrf.Protect(
        secret,
        csrf.Secure(true),
        csrf.SameSite(csrf.SameSiteLaxMode),
    )

    return func(c *gin.Context) {
        protect(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            c.Request = r
            c.Next()
        })).ServeHTTP(c.Writer, c.Request)
    }
}
```

`secret`はコーディング規約「4. パッケージ設計」の設定値読み込み方針に従い、`Config`経由で環境変数から読み込む。GET/HEAD/OPTIONSはgorilla/csrfの既定動作により検証対象外となる。

### 適用範囲

Cookie経由の認証を用いるルートグループにのみ`Use`する（0章の表のとおり、認証が必要なルートグループへの適用に準じる）。

判断の基準は「そのリクエストがCookieによって認可されるか」である。**Cookieで認可される状態変更（POST / PATCH / PUT / DELETE）はすべて検証対象に含める。** Cookieを使わないエンドポイントは対象外とする。攻撃者のサイトからブラウザに自動送信させられる資格情報がなく、CSRFトークンを検証しても守るものがないためである。

検証対象に含める:

- ログアウト（`DELETE /api/v1/user/logout`）。Cookieで認可されるため、含めないと意図しないログアウトを強制されうる
- Cookie認証下の更新操作（例：`PATCH /api/v1/profile`）
- 今後追加するCookie認証下のPOST / PATCH / PUT / DELETE。トークン更新のようなエンドポイントを追加する場合も、Cookieで認可されるなら含める（Rails現行に該当するエンドポイントはない）

検証対象に含めない:

- ログイン（`POST /api/v1/user/login`）。Cookie発行前であり、検証対象にできない
- サインアップ（`POST /api/v1/{student,teacher,admin}/signup`）。認証不要で、Cookieも発行しない（Rails現行の`RegistrationsController#create`はサインインしない）
- パスワードリセット（`POST /api/v1/password/reset/request`・`POST /api/v1/password/verify`・`PATCH /api/v1/password/reset`）。Cookieではなく、メールで送ったトークンで本人確認するため、Cookieに依存しない

---

## 6. Model BindingとValidation

リクエストのバインドには`ShouldBind`系メソッド（`ShouldBindJSON` / `ShouldBindQuery` / `ShouldBindUri`等）を使用する。バインドに失敗した場合の応答はアプリケーション側（エラーハンドリングミドルウェア）で制御する。

```go
// Good
func (h *Handler) CreateTask(c *gin.Context) {
    var req CreateTaskRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.Error(toValidationError(err))
        return
    }

    // ...
}
```

```go
// Bad
func (h *Handler) CreateTask(c *gin.Context) {
    var req CreateTaskRequest
    c.BindJSON(&req) // 失敗時にGinが直接400を返し、エラーハンドリングを一元化できない
    // ...
}
```

検証には`go-playground/validator`ベースの`binding`タグを使用する。型・必須・フォーマットの検証に留め、業務ルールの検証は行わない（コーディング規約「9. 関数・メソッド設計」の「入力検証とドメイン検証の責務分離」に従う）。

```go
// Good
type CreateTaskRequest struct {
    Name    string    `json:"name" binding:"required"`
    DueDate time.Time `json:"due_date" binding:"required"`
}
```

バインドエラーは、アーキテクチャ規約「12. Error変換パターン（AppError）」の「複数フィールドのバリデーションエラー」で定義した`apperror.ValidationError`へ変換する。`validator.ValidationErrors`（フィールド単位のエラー）と、それ以外（JSON構文エラー等）を区別する。

```go
// Good
func toValidationError(err error) *apperror.ValidationError {
    var ve validator.ValidationErrors
    if errors.As(err, &ve) {
        fields := make([]apperror.FieldError, 0, len(ve))
        for _, fe := range ve {
            fields = append(fields, apperror.FieldError{
                Field:   fe.Field(),
                Message: fe.Tag(), // 必要に応じてタグごとの日本語メッセージへ変換する
            })
        }

        return &apperror.ValidationError{Fields: fields}
    }

    // フィールド単位に分解できないエラー（JSON構文エラー等）
    return &apperror.ValidationError{Fields: []apperror.FieldError{{Message: err.Error()}}}
}
```

### 一覧取得（クエリパラメータ）のバインド

GETによる一覧取得等、クエリ文字列のみをバインドする場合は`ShouldBindQuery`を使用する。`ShouldBindJSON`と異なりリクエストボディは読まない。

```go
// Good
type ListTasksRequest struct {
    Status string `form:"status" binding:"omitempty,oneof=not_started in_progress completed"`
    Page   int    `form:"page,default=1" binding:"omitempty,min=1"`
}

func (h *Handler) ListTasks(c *gin.Context) {
    var req ListTasksRequest
    if err := c.ShouldBindQuery(&req); err != nil {
        c.Error(toValidationError(err))
        return
    }

    // ...
}
```

```go
// Bad
func (h *Handler) ListTasks(c *gin.Context) {
    status := c.Query("status") // 個々のクエリを手動取得し、型変換・バリデーションが分散する
    page, _ := strconv.Atoi(c.DefaultQuery("page", "1"))
    // ...
}
```

クエリタグには`json`ではなく`form`を使用する。デフォルト値は`binding:"required"`ではなく`form:"page,default=1"`のように`form`タグ側で指定する。

---

## 7. ファイルアップロード（multipart/form-data）

管理者問題インポート機能のCSVアップロード等、`multipart/form-data`でファイルを受け取る機能に適用する。

### 制限

- ファイルサイズの上限を明示的に設定する（`router.MaxMultipartMemory`、および個々のファイルサイズは`FileHeader.Size`で検証する）
- 許可する拡張子・Content-Typeをホワイトリストで検証する
- 検証エラーは「6. Model BindingとValidation」の`apperror.ValidationError`として扱う

```go
// Good
func (h *Handler) UploadCSV(c *gin.Context) {
    fileHeader, err := c.FormFile("file")
    if err != nil {
        c.Error(apperror.NewValidation("ファイルが指定されていません"))
        return
    }

    if fileHeader.Size > maxUploadSize {
        c.Error(apperror.NewValidation("ファイルサイズが上限を超えています"))
        return
    }

    if ext := filepath.Ext(fileHeader.Filename); ext != ".csv" {
        c.Error(apperror.NewValidation("CSVファイルを指定してください"))
        return
    }

    // ...
}
```

```go
// Bad
func (h *Handler) UploadCSV(c *gin.Context) {
    fileHeader, _ := c.FormFile("file") // サイズ・拡張子を検証せずそのまま保存する
    c.SaveUploadedFile(fileHeader, dst)
}
```

### 保存先

アップロードされたファイルは、リクエスト処理中にサーバーのローカルディスク上の所定のディレクトリへ保存し、そのパス（またはファイル名）を業務データ（ImportHistory等）に記録する。オブジェクトストレージ（S3等）は現時点では導入しない。理由はアーキテクチャ規約「13. 非同期ジョブ実行パターン（JobQueue）」と同様（追加インフラなしで完結させる、単一インスタンス運用を前提とする）であり、この2つの方針は前提を共有する。将来、複数インスタンスでの水平スケーリングを行う際は、JobQueueの排他制御見直しと合わせてファイル保存先（共有ストレージ化）も再検討する。

```go
// Good
dst := filepath.Join(cfg.UploadDir, uuid.NewString()+filepath.Ext(fileHeader.Filename))

if err := c.SaveUploadedFile(fileHeader, dst); err != nil {
    c.Error(fmt.Errorf("ファイルの保存に失敗しました: %w", err))
    return
}
```

CSVの実際の解析・処理は、保存したファイルパスをジョブのpayloadに含めて「13. 非同期ジョブ実行パターン（JobQueue）」のワーカーに委譲する。同期リクエスト処理内でファイル内容を全件パースしない。

### クリーンアップ

処理完了（成功・失敗を問わず）後、アップロード済みファイルを削除する。削除タイミング（処理完了直後か、調査のため一定期間保持するか）は機能ごとに③Go実装仕様書で定める。放置されたアップロードファイルがディスクを圧迫しないよう、削除方針を必ず明記する。

---

## 8. エラーハンドリングミドルウェア

Handlerは、業務処理の呼び出しで得たエラーを`c.Error(err)`でgin.Contextへ登録し、以降の処理をエラーハンドリングミドルウェアに委ねる。

```go
// Good
func (h *Handler) CreateTask(c *gin.Context) {
    var req CreateTaskRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.Error(toValidationError(err))
        return
    }

    task, err := h.usecase.Execute(c.Request.Context(), req.ToCommand())
    if err != nil {
        c.Error(err) // ログ出力・レスポンス整形はErrorHandlerミドルウェアが行う
        return
    }

    c.JSON(http.StatusCreated, toResponse(task))
}
```

エラーハンドリングミドルウェアは`c.Next()`の後で`c.Errors`を確認し、アーキテクチャ規約「12. Error変換パターン（AppError）」の`AppError`インターフェースを`errors.As`で判定して、ログ出力とレスポンスを1箇所にまとめる。レスポンスの形式はアーキテクチャ規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」の「エラーレスポンス」に従い、`{"errors": ["メッセージ", ...]}`とする。エラーが1件でも配列で返す。`AppError`が同時に`Messages`（同12章「複数のメッセージを同時に返すエラー」）を満たす場合は、`errors`配列に全件を入れる。満たさない場合は`appErr.Error()`の1件のみを入れる。`AppError`が同時に`FieldErrorer`（同12章「複数フィールドのバリデーションエラー」）を満たす場合は、レスポンスに`fields`を含める。登録は`AccessLogger`の次とする（「0. 本プロジェクトでの採用方針」の「ミドルウェアの配置」）。

```go
// Good
type ErrorResponse struct {
    Errors []string              `json:"errors"`
    Fields []apperror.FieldError `json:"fields,omitempty"`
}

func ErrorHandler(logger *slog.Logger) gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()

        if len(c.Errors) == 0 {
            return
        }

        err := c.Errors.Last().Err
        ctx := c.Request.Context()

        var appErr apperror.AppError
        if errors.As(err, &appErr) {
            resp := ErrorResponse{Errors: []string{appErr.Error()}}

            var msgsErr apperror.Messages
            if errors.As(err, &msgsErr) {
                resp.Errors = msgsErr.Messages()
            }

            var fieldErr apperror.FieldErrorer
            if errors.As(err, &fieldErr) {
                resp.Fields = fieldErr.Fields()
            }

            attrs := []any{"error", appErr}
            if cause := errors.Unwrap(appErr); cause != nil {
                attrs = append(attrs, "cause", cause) // 500のように利用者向けメッセージが原因を隠す場合に備え、原因はログにだけ出す
            }

            logger.Log(ctx, appErr.LogLevel(), "request failed", attrs...)
            c.JSON(appErr.StatusCode(), resp)
            return
        }

        logger.ErrorContext(ctx, "unexpected error", "error", err)
        c.JSON(http.StatusInternalServerError, ErrorResponse{Errors: []string{"internal server error"}})
    }
}

router.Use(AccessLogger(logger), ErrorHandler(logger)) // ErrorHandlerはAccessLoggerの次に登録する（「0. 本プロジェクトでの採用方針」の「ミドルウェアの配置」）
```

```go
// Bad
func (h *Handler) CreateTask(c *gin.Context) {
    task, err := h.usecase.Execute(c.Request.Context(), cmd)
    if err != nil {
        // Handlerごとにログ出力とステータスコード判定を書く（多重ログ・判定ロジックの重複）
        log.Printf("failed to create task: %v", err)
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }

    c.JSON(http.StatusCreated, toResponse(task))
}
```

### `c.Errors`に複数のエラーが蓄積される場合

`c.Error()`は複数回呼び出すと`c.Errors`に追記される（`[]*gin.Error`）。1つのHandler内で`c.Error()`を複数回呼ばない設計を基本とするが、複数のミドルウェアがそれぞれ`c.Error()`を呼ぶ構成もあり得るため、`ErrorHandler`は`c.Errors.Last()`で最後（＝最も内側、Handlerに近い側）のエラーのみを採用する。

```go
// Good
func (h *Handler) CreateTask(c *gin.Context) {
    var req CreateTaskRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.Error(toValidationError(err)) // 1回だけ呼ぶ
        return
    }
    // ...
}
```

```go
// Bad
func (h *Handler) CreateTask(c *gin.Context) {
    var req CreateTaskRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.Error(toValidationError(err))
        c.Error(fmt.Errorf("bind failed")) // 同一Handler内で複数回呼び、意図が曖昧になる
        return
    }
    // ...
}
```

`c.Errors.Last()`ではなく`c.Errors`全件をレスポンスに含める設計は採用しない（内部実装の詳細やスタック情報が意図せず露出するおそれがあるため）。

---

## 9. テスト

HTTPハンドラのテストには`net/http/httptest`を使用する。実際にサーバーを起動せず、`router.ServeHTTP(w, req)`でルーターへ直接リクエストを投げる。

```go
// Good
func TestCreateTask(t *testing.T) {
    gin.SetMode(gin.TestMode)

    router := setupRouter()

    body := strings.NewReader(`{"name":"test"}`)
    req := httptest.NewRequest(http.MethodPost, "/api/v1/tasks", body)
    req.Header.Set("Content-Type", "application/json")

    w := httptest.NewRecorder()
    router.ServeHTTP(w, req)

    if w.Code != http.StatusCreated {
        t.Errorf("status = %d, want %d", w.Code, http.StatusCreated)
    }
}
```

`gin.SetMode(gin.TestMode)`でデバッグ出力を抑制する。ミドルウェア単体のテストは、対象のミドルウェアと簡易なハンドラのみを持つ最小構成のルーターで行い、他のミドルウェアの影響を受けないようにする。複数ケースを検証する場合は、コーディング規約「26. テスト」のテーブル駆動テストに従う。

