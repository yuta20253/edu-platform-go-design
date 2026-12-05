# 共通マスタ参照機能 Go実装仕様書（2. エンドポイント）

---

# 1. 機能概要

## 機能概要

本書は共通マスタ参照機能の4つのエンドポイントを担当する（②「19. API仕様」）。

|エンドポイント|認証|概要|
|-|-|-|
|`GET /api/v1/prefectures`|不要|都道府県を全件取得|
|`GET /api/v1/addresses`|**必要**|住所を検索（都道府県が必須条件）|
|`GET /api/v1/high_schools`|不要|在籍高校を検索（名前順・最大20件）|
|`GET /api/v1/high_schools/:id/grades`|不要|指定高校の学年を取得|

**認証の要否が操作によって分かれる点が本機能の特徴である。** 会員登録フォームが登録前に呼ぶ3操作は認証を通さず、住所検索のみ認証を要求する（①「8. 権限制御」）。

## 採用設計パターンとその理由（②からの要約）

**Transaction Script**（②「4. 設計パターン」）。理由は`共通マスタ参照機能_Go実装仕様書_1_基盤.md`「1. 機能概要」に記載のとおりである。

## 本書が対象とする実装範囲

- application層の4つの業務操作
- Presentation層（Handler 3つ・Request DTO 2つ・クエリ／パスパラメータの識別子を解釈する関数・Response DTO 4ファイル・Routing）
- 基盤編が作成した`context.go`への、Handlerの組み立てとルート登録（`RegisterRoutes`）の追加
- `cmd/server/main.go`への組み立て（`NewContext`と`RegisterRoutes`の呼び出し、仮の認証）
- 上記に対するAPI仕様とテストケース

GORMモデル・4つの検索・学年の表示名の変換・他Contextへ公開する6つの参照手段・`NewContext`・Transaction / Validation / Authorization / Errorの実装方針は基盤編に記載する。本書では繰り返さず参照する。`cmd/server/main.go`への組み立ては、仮の認証（常に`401`）を渡して本書で行う。仮の認証は、認証ミドルウェアの実装後に差し替える（「17. ②からの補足事項」8）。

---

# 2. ディレクトリ構成

## 対象Bounded Context名

- `master-data`（②「3. Bounded Context」）。ディレクトリは`internal/masterdata/`、package名は`masterdata`

機能全体のファイル一覧と担当文書の対応は基盤編「2. ディレクトリ構成」に記載する。

## ②で採用した設計パターン

Transaction Script（②「4. 設計パターン」）

## 本書が担当するファイル一覧

```
internal/masterdata/application/list_prefectures.go                      # ListPrefectures
internal/masterdata/application/search_addresses.go                       # SearchAddresses
internal/masterdata/application/search_high_schools.go                    # SearchHighSchools
internal/masterdata/application/list_grades.go                            # ListGradesByHighSchool
internal/masterdata/presentation/handler/prefecture_handler.go
internal/masterdata/presentation/handler/address_handler.go
internal/masterdata/presentation/handler/high_school_handler.go           # 高校検索と学年一覧
internal/masterdata/presentation/request/address_request.go
internal/masterdata/presentation/request/high_school_request.go
internal/masterdata/presentation/request/id_param.go                      # クエリ・パスパラメータの識別子の解釈
internal/masterdata/presentation/response/prefecture_response.go
internal/masterdata/presentation/response/address_response.go
internal/masterdata/presentation/response/high_school_response.go
internal/masterdata/presentation/response/grade_response.go
internal/masterdata/presentation/routes.go
internal/masterdata/context.go                                            # 基盤編で作成済み。Handlerの組み立てと`RegisterRoutes`を加える
internal/masterdata/context_test.go                                       # 基盤編で作成済み。加えた部分のテストを足す
cmd/server/main.go                                                        # 既存。`newRouter`へ`NewContext`・`RegisterRoutes`を組み立てる。仮の認証を置く
cmd/server/main_test.go                                                   # 既存。ルート登録・仮の認証のテストを足す
```

実装15ファイル、テストが付くもの（application関数4・Handler3・`id_param.go`の8）を加えて23であり、1文書あたり30〜35という範囲に収まる。既存の`context.go`・`context_test.go`・`main.go`・`main_test.go`への追加は、新しいファイルではないため数えない。

Handlerを3つにし、高校検索と学年一覧を1つの`high_school_handler.go`にまとめるのは、学年一覧が高校のURLの下にあり（`/high_schools/:id/grades`）、ルートの登録もまとまるためである。Rails現行はControllerが4つに分かれているが（①「10. Rails実装対応表」）、Goでは資源の階層に合わせる。

Handlerは3つあるが、スライスに割るといずれもテスト込みで6〜9にとどまり小さすぎるため1つの文書にまとめている（基盤編「2. ディレクトリ構成」の「文書の分割」）。

---

# 3. Domain層設計

対象外（Transaction Script採用のため、Domain層を設けない）。詳細は基盤編「3. Domain層設計」に記載する。

本書で定義するセンチネルエラーはない。本Contextに意味を持つエラーが1つも存在しない（基盤編「3. Domain層設計」）。

---

# 4. クラス図

本Contextの検索関数・公開操作・`Context`の関係は基盤編「4. クラス図」に記載する。本書ではapplication層の4つの関数と出力用の型の関係を示す。

```mermaid
classDiagram
    class Service {
        -db *gorm.DB
        +ListPrefectures(ctx) ([]PrefectureItem, error)
        +SearchAddresses(ctx, SearchAddressesQuery) ([]AddressItem, error)
        +SearchHighSchools(ctx, SearchHighSchoolsQuery) ([]HighSchoolItem, error)
        +ListGradesByHighSchool(ctx, uint) ([]GradeItem, error)
    }

    class SearchAddressesQuery {
        +uint PrefectureID
        +string City
        +string Town
    }
    class SearchHighSchoolsQuery {
        +*uint PrefectureID
        +string Keyword
    }

    class PrefectureItem {
        +uint ID
        +string Name
    }
    class AddressItem {
        +uint ID
        +string PostalCode
        +string City
        +*string Town
        +*PrefectureItem Prefecture
    }
    class HighSchoolItem {
        +uint ID
        +string Name
        +bool CSVManaged
    }
    class GradeItem {
        +uint ID
        +int Year
        +string DisplayName
    }

    Service ..> SearchAddressesQuery
    Service ..> SearchHighSchoolsQuery
    Service ..> PrefectureItem
    Service ..> AddressItem
    Service ..> HighSchoolItem
    Service ..> GradeItem
    AddressItem --> PrefectureItem
```

`Service`は基盤編「6. Application層設計」の`Service`（フィールドは`db *gorm.DB`のみ）であり、本書はそのメソッドを4つ加える。検索は`infrastructure`の関数であり、`Service`は依存として保持しない。`db`を引数に渡して呼ぶ（基盤編「8. Infrastructure層設計」）。

**出力の型を`dependency.go`の受け渡し用の型（`HighSchoolRef`等）と分ける。** エンドポイントは画面に出す項目だけを返し、公開操作は他Contextが判定に使う項目も返す（②「12. UseCase設計」）。`HighSchoolItem`に`SchoolCode`・`PrefectureID`を含めないのは、レスポンスに含めないためである（②「2. 設計方針」）。`GradeItem`に`HighSchoolID`を含めないのも同じ理由である。

`SearchAddressesQuery.PrefectureID`が`uint`（非ポインタ）であるのは、Presentation層で必須チェックを通過し、識別子として解釈した値のみが渡るためである。解釈できなかった値は`0`として渡り、どの行にも一致しない（「17. ②からの補足事項」10）。`SearchHighSchoolsQuery.PrefectureID`が`*uint`であるのは、未指定（`nil`）でも処理を続ける必要があるためである（②「15. Validation設計」）。

---

# 5. 状態遷移図

省略する。理由は基盤編「5. 状態遷移図」に記載する。

---

# 6. Application層設計

本機能はTransaction Script採用のため、UseCase structを設けない。②「12. UseCase設計」の4つの業務操作を、基盤編「6. Application層設計」の`Service`（`application/service.go`）のメソッドとして実装する。1つの業務操作を1つのメソッドとし、ファイルは操作ごとに分ける。

各メソッドは、`infrastructure`の検索関数に`s.db`を渡して呼ぶ（基盤編「8. Infrastructure層設計」）。検索を依存として保持しない。

## DTO（Command / Query）

|struct名|フィールド|区分|備考|
|-|-|-|-|
|`SearchAddressesQuery`|`PrefectureID uint`・`City string`・`Town string`|Query|`PrefectureID`は必須チェックを通過し、識別子として解釈した値を受け取る（解釈できない値は`0`）。`City`・`Town`は空文字・空白のみを未指定として扱う|
|`SearchHighSchoolsQuery`|`PrefectureID *uint`・`Keyword string`|Query|`PrefectureID`は未指定を`nil`で表す|
|`PrefectureItem`|`ID uint`・`Name string`|出力||
|`AddressItem`|`ID uint`・`PostalCode string`・`City string`・`Town *string`・`Prefecture *PrefectureItem`|出力|`Prefecture`は住所に都道府県が紐づいていない場合に`nil`|
|`HighSchoolItem`|`ID uint`・`Name string`・`CSVManaged bool`|出力||
|`GradeItem`|`ID uint`・`Year int`・`DisplayName string`|出力||

`ListPrefectures`・`ListGradesByHighSchool`に入力DTOを設けない。前者は引数を取らず、後者は高校の識別子1つのみであるため、structにする利点がない。

出力の型をPresentation層のResponse DTOと分けるのは、application層の型がJSONのキー名や最上位の構造といったHTTPの関心を持たないためである（アーキテクチャ規約「6. データフロー」）。

## 関数

### ListPrefectures（`application/list_prefectures.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) ListPrefectures(ctx context.Context) ([]PrefectureItem, error)`|
|呼び出すinfrastructure関数|`FindAllPrefectures(ctx, s.db)`|

処理ステップ:

1. `FindAllPrefectures`で全件を取得する。失敗した場合は、そのままエラーを返す（基盤編「14. Error実装方針」）
2. `PrefectureRow`を`PrefectureItem`へ変換して返す。0件の場合は空スライスにする

操作者を引数に取らない。未認証でも呼ばれるためである（②「16. Authorization設計」）。

並び替え・絞り込みを行わない。Rails現行がいずれも行っていない（①「5. API / 処理詳細」`Api::V1::PrefecturesController#index`）。

トランザクションは使用しない（②「14. Transaction設計」、基盤編「11. Transaction実装方針」）。

### SearchAddresses（`application/search_addresses.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) SearchAddresses(ctx context.Context, q SearchAddressesQuery) ([]AddressItem, error)`|
|呼び出すinfrastructure関数|`SearchAddresses(ctx, s.db, q.PrefectureID, q.City, q.Town)`|

処理ステップ:

1. `SearchAddresses`で、都道府県・市区町村・町域の条件に一致する住所を取得する。`City`・`Town`が空文字・空白のみの場合は絞り込みに使わない（検索側で判定する）
2. `AddressWithPrefectureRow`を`AddressItem`へ変換する。`PrefectureName`が`nil`（`LEFT JOIN`で都道府県が無い）の行では`Prefecture`を`nil`とする。1行の変換は非公開関数（`toAddressItem`）に分ける
3. 0件の場合は空スライスにして返す

都道府県が未指定の場合はPresentation層で弾くため、本関数には必ず指定された状態で渡る（②「15. Validation設計」）。ガード節を設けない。

該当する住所がない場合は空スライスを返す。エラーにしない（②「12. UseCase設計」）。

**論理削除済みの住所は結果に含まれない。** 検索が`deleted_at IS NULL`で除外するためである（基盤編「8. Infrastructure層設計」）。本関数で除外を重ねない。

`StreetAddress`を出力に含めない。Rails現行のレスポンスに含まれない（①「5. API / 処理詳細」`Api::V1::AddressesController#index`）。

### SearchHighSchools（`application/search_high_schools.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) SearchHighSchools(ctx context.Context, q SearchHighSchoolsQuery) ([]HighSchoolItem, error)`|
|呼び出すinfrastructure関数|`SearchHighSchools(ctx, s.db, q.PrefectureID, q.Keyword, searchHighSchoolsLimit)`|
|定数|`searchHighSchoolsLimit = 20`|

処理ステップ:

1. `SearchHighSchools`で、都道府県の条件（`nil`でも適用する）・名称の部分一致・名前順・`searchHighSchoolsLimit`件の制限を指定して取得する
2. `HighSchoolRow`を`HighSchoolItem`へ変換して返す。0件の場合は空スライスにする

**`PrefectureID`が`nil`の場合も検索へそのまま渡す。** 検索側が`prefecture_id IS NULL`として条件を適用し、結果が0件になる。都道府県の指定を必須とする仕様であり（②「19. API仕様」の「仕様として維持するもの」）、本関数で`nil`を弾いたり絞り込みを省いたりしない。

件数の上限を本関数の定数として持つ。件数は本機能の表示仕様であり検索の性質ではないため、検索へ引数で渡す（基盤編「8. Infrastructure層設計」）。

`Keyword`が空文字・空白のみの場合は絞り込みに使わない（検索側で判定する）。

`SchoolCode`・`PrefectureID`を出力に含めない。Rails現行のレスポンスに含まれない（①「5. API / 処理詳細」`Api::V1::HighSchoolsController#index`）。

### ListGradesByHighSchool（`application/list_grades.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) ListGradesByHighSchool(ctx context.Context, highSchoolID uint) ([]GradeItem, error)`|
|呼び出すinfrastructure関数|`FindGradesByHighSchoolID(ctx, s.db, highSchoolID)`|
|呼び出す関数|`displayNameOf`（学年の表示名の変換。基盤編「6. Application層設計」）|

処理ステップ:

1. `FindGradesByHighSchoolID`で、指定された高校に属する学年を**年次の昇順**で取得する
2. `displayNameOf`で年次から表示名を導出し、`GradeRow`を`GradeItem`へ変換する
3. 0件の場合は空スライスにして返す

**高校の実在確認を行わない。** 存在しない識別子（解釈できない値から得た`0`を含む）では空スライスを返す。`404`にしない。Rails現行と同じ振る舞いである（②「12. UseCase設計」）。

公開操作（`Service.FindGradesByHighSchoolID`）も同じ検索を用い、年次の昇順で返す（基盤編「8. Infrastructure層設計」）。

`HighSchoolID`を出力に含めない。Rails現行のレスポンスに含まれない（①「5. API / 処理詳細」`Api::V1::GradesController#index`）。

---

# 7. シーケンス図・処理フロー図

## シーケンス図

### SearchAddresses（認証が必要な唯一の操作）

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware
    participant H as AddressHandler
    participant P as request.ParseID
    participant S as Service
    participant Q as infrastructure.SearchAddresses
    participant DB as MySQL

    C->>M: GET /api/v1/addresses?prefecture_id=&city=&town=
    M->>M: 認証（ロールは問わない）
    alt 未認証
        M-->>C: 401
    else 認証済み
        M->>H: 認証済み
        H->>H: ShouldBindQueryでSearchAddressesRequestへ
        alt prefecture_idが未指定・空文字・空白のみ
            H->>H: c.Error(都道府県は必須です。)
            H-->>C: 400
        else 指定あり
            H->>P: ParseID(prefecture_id)
            P-->>H: 識別子（解釈できない値は0）
            H->>S: SearchAddresses(ctx, SearchAddressesQuery)
            S->>Q: SearchAddresses(ctx, db, 都道府県ID, 市区町村, 町域)
            Q->>DB: prefecture_idで絞り、deleted_at IS NULL、city・townを部分一致。prefecturesとLEFT JOIN
            DB-->>Q: 住所
            Q-->>S: []AddressWithPrefectureRow
            S->>S: AddressItemへ変換（都道府県未設定はnil）
            S-->>H: []AddressItem
            H->>H: AddressResponseへ変換
            H-->>C: 200 / 住所の配列
        end
    end
```

### SearchHighSchools と ListGradesByHighSchool

```mermaid
sequenceDiagram
    participant C as Client
    participant H as HighSchoolHandler
    participant P as request.ParseID
    participant S as Service
    participant HQ as infrastructure.SearchHighSchools
    participant GQ as infrastructure.FindGradesByHighSchoolID
    participant D as displayNameOf

    Note over C,H: 認証ミドルウェアを通さない

    C->>H: GET /api/v1/high_schools?prefecture_id=&keyword=
    H->>H: ShouldBindQueryでSearchHighSchoolsRequestへ
    H->>P: ParseID(prefecture_id)（未指定・空文字・空白のみは呼ばずnil）
    P-->>H: 識別子（解釈できない値は0）
    H->>S: SearchHighSchools(ctx, SearchHighSchoolsQuery)
    S->>HQ: SearchHighSchools(ctx, db, 都道府県ID(nil可), キーワード, 20)
    Note over HQ: nilでもprefecture_id IS NULLとして適用
    HQ-->>S: []HighSchoolRow（name昇順・最大20件）
    S-->>H: []HighSchoolItem
    H-->>C: 200 / 高校の配列

    C->>H: GET /api/v1/high_schools/:id/grades
    H->>P: ParseID(パスパラメータid)
    P-->>H: 識別子（解釈できない値は0）
    H->>S: ListGradesByHighSchool(ctx, 高校ID)
    S->>GQ: FindGradesByHighSchoolID(ctx, db, 高校ID)
    GQ-->>S: []GradeRow（year昇順）
    loop 学年ごと
        S->>D: displayNameOf(year)
        D-->>S: 表示名
    end
    S-->>H: []GradeItem
    H-->>C: 200 / 学年の配列（存在しない高校でも空配列）
```

## 処理フロー図

### 住所検索の必須条件

```mermaid
flowchart TD
    S[GET /addresses] --> A{認証済みか}
    A -- いいえ --> E401[401]
    A -- はい --> B[SearchAddressesRequestへバインド]
    B --> P{prefecture_idが未指定・空文字・空白のみか}
    P -- はい --> E400[400 / 都道府県は必須です。]
    P -- いいえ --> I[ParseIDで識別子へ解釈<br/>解釈できない値は0]
    I --> Q[SearchAddressesを呼ぶ<br/>0は0件になる]
    Q --> OUT[200 / 住所の配列]
```

### 高校検索の都道府県の扱い

```mermaid
flowchart TD
    S[GET /high_schools] --> B{prefecture_idが未指定・空文字・空白のみか}
    B -- はい --> N[PrefectureIDをnilにする]
    B -- いいえ --> I[ParseIDで識別子へ解釈<br/>解釈できない値は0]
    N --> F2[prefecture_id IS NULL を条件に加える]
    I --> F1[prefecture_id = 指定値 を条件に加える]
    F1 --> K{keywordが空文字・空白のみか}
    F2 --> K
    K -- いいえ --> F3[nameの部分一致を加える]
    K -- はい --> O[name昇順・20件に制限]
    F3 --> O
    O --> OUT[200 / 高校の配列]
    Note1[prefecture_idはNOT NULLのため<br/>nilでは常に0件になる]
```

`prefecture_id`を指定しないと必ず0件になる。都道府県の指定を必須とする仕様であり、変更しない（②「19. API仕様」の「仕様として維持するもの」）。フロントエンドは常に指定して呼ぶ。

都道府県一覧は分岐がないため処理フロー図を省略する。学年一覧は分岐がなく、表示名の変換の分岐は基盤編「7. シーケンス図・処理フロー図」に示している。

---

# 8. Infrastructure層設計

対象外。本書が担当するInfrastructure層の実装はない。

GORMモデル・4つの検索・`context.go`・`dependency.go`は、いずれも基盤編「8. Infrastructure層設計」に記載する。

---

# 9. Presentation層設計

## Handler

### PrefectureHandler（`presentation/handler/prefecture_handler.go`）

|項目|内容|
|-|-|
|struct名|`PrefectureHandler`|
|対応する呼び出し先|`*application.Service`（Transaction Script採用のためUseCaseを経由しない）|
|保持するフィールド|`masterDataService *application.Service`|
|コンストラクタ|`NewPrefectureHandler(masterDataService *application.Service) *PrefectureHandler`|
|メソッド|`Index(c *gin.Context)`（GET `/api/v1/prefectures`）|

`Index`の処理順序:

1. 入力を受け取らない。バインドを行わない
2. 操作者を取得しない。未認証でも呼ばれる（②「16. Authorization設計」）
3. `masterDataService.ListPrefectures`を呼ぶ
4. エラーの場合は`c.Error(err)`を呼んで戻る。ステータスとレスポンス本文への変換は`ErrorHandler`が行う（Gin規約「8. エラーハンドリングミドルウェア」）
5. `[]PrefectureResponse`へ変換する。`nil`なら空スライスを入れる
6. `200`で返す。**最上位はJSON配列とし、キーで包まない**（①「5. API / 処理詳細」`Api::V1::PrefecturesController#index`）

### AddressHandler（`presentation/handler/address_handler.go`）

|項目|内容|
|-|-|
|struct名|`AddressHandler`|
|対応する呼び出し先|`*application.Service`|
|保持するフィールド|`masterDataService *application.Service`|
|コンストラクタ|`NewAddressHandler(masterDataService *application.Service) *AddressHandler`|
|メソッド|`Index(c *gin.Context)`（GET `/api/v1/addresses`）|

`Index`の処理順序:

1. `SearchAddressesRequest`へ`ShouldBindQuery`でバインドする。クエリはいずれも文字列で受けるため、値の内容ではバインドに失敗しない。失敗した場合は`c.Error`にバリデーションエラーを積んで戻る（`422`）
2. `PrefectureID`が未指定・空文字・空白のみ（`strings.TrimSpace`の結果が空文字）の場合、**`400`**のバリデーションエラーを`c.Error`に積んで戻る。メッセージはRails現行の文言（「都道府県は必須です。」）とする
3. `request.ParseID`で`PrefectureID`を識別子（`uint`）へ解釈する。解釈できない値は`0`になる。**`422`にしない**
4. 操作者を取得しない。認証済みであることはMiddlewareが保証する
5. `SearchAddressesQuery`を組み立て、`masterDataService.SearchAddresses`を呼ぶ
6. エラーの場合は`c.Error(err)`を呼んで戻る
7. `[]AddressResponse`へ変換する。`nil`なら空スライスを入れる
8. `200`で返す。最上位はJSON配列

**手順2のエラーが`422`ではなく`400`である点が本Handlerの要である。** 必須チェックの失敗としては`422`が自然だが、Rails現行が`400`を返しており、規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」も本機能を互換優先の例として挙げている（②「17. Error設計」）。`AppError`の`StatusCode`に`400`を持たせる専用のバリデーションエラーを用いる（「14. Error実装方針」）。

**手順3で`422`にしない点も要である。** Rails現行は、整数として解釈できない`prefecture_id`（例: `abc`）でもエラーにせず空の配列を`200`で返し、解釈できる値は`ParseID`の規則どおりの識別子として扱う（`12abc`は`12`。①「5. API / 処理詳細」`Api::V1::AddressesController#index`、②「15. Validation設計」）。

手順1と手順2で`c.Error`を2回呼ばない。バインドに失敗した時点で戻る（Gin規約「8. エラーハンドリングミドルウェア」の「`c.Errors`に複数のエラーが蓄積される場合」）。

### HighSchoolHandler（`presentation/handler/high_school_handler.go`）

|項目|内容|
|-|-|
|struct名|`HighSchoolHandler`|
|対応する呼び出し先|`*application.Service`|
|保持するフィールド|`masterDataService *application.Service`|
|コンストラクタ|`NewHighSchoolHandler(masterDataService *application.Service) *HighSchoolHandler`|
|メソッド|`Index(c *gin.Context)`（GET `/api/v1/high_schools`）、`ListGrades(c *gin.Context)`（GET `/api/v1/high_schools/:id/grades`）|

`Index`の処理順序:

1. `SearchHighSchoolsRequest`へ`ShouldBindQuery`でバインドする。値の内容ではバインドに失敗しない。失敗した場合は`c.Error`にバリデーションエラーを積んで戻る（`422`）
2. `PrefectureID`が未指定・空文字・空白のみの場合は`nil`とし、それ以外は`request.ParseID`の結果へのポインタとする（解釈できない値は`0`）。**`nil`でも処理を続ける。** `400`にしない（②「15. Validation設計」）
3. 操作者を取得しない
4. `SearchHighSchoolsQuery`を組み立て、`masterDataService.SearchHighSchools`を呼ぶ
5. エラーの場合は`c.Error(err)`を呼んで戻る
6. `[]HighSchoolResponse`へ変換する。`nil`なら空スライスを入れる
7. `200`で返す。最上位はJSON配列

`ListGrades`の処理順序:

1. パスパラメータ`id`を`request.ParseID`で識別子（`uint`）へ解釈する。解釈できない値は`0`になり、該当する学年が無いため空の配列になる。**`422`にも`404`にもしない**
2. 操作者を取得しない
3. `masterDataService.ListGradesByHighSchool`を呼ぶ
4. エラーの場合は`c.Error(err)`を呼んで戻る
5. `[]GradeResponse`へ変換する。`nil`なら空スライスを入れる
6. `200`で返す。最上位はJSON配列

**存在しない高校の識別子でも`404`にしない。** 空の配列を`200`で返す（②「12. UseCase設計」）。

高校検索と学年一覧を同じHandlerに置くのは、URLの階層が同じであり、ルートの登録もまとまるためである。

## Request / Response DTO

### SearchAddressesRequest（`presentation/request/address_request.go`）

|フィールド|型|タグ|チェック内容|
|-|-|-|-|
|`PrefectureID`|`string`|`form:"prefecture_id"`|未指定・空文字・空白のみはHandlerで`400`にする。それ以外は`ParseID`で識別子へ解釈する|
|`City`|`string`|`form:"city"`|任意。検証しない|
|`Town`|`string`|`form:"town"`|任意。検証しない|

`PrefectureID`を`string`で受けるのは、Rails現行が整数として解釈できない値を空の結果（`200`）、`12abc`のような値を先頭の数字部分（`12`）として扱うためである。`*uint`でバインドすると、`abc`・`12abc`・負の値がバインドの失敗となり、Gin規約「6. Model BindingとValidation」の変換を通して`422`になる。未指定の判定（空白のみを含む）も`TrimSpace`で行える。`binding:"required"`を使わないのは、必須チェックの失敗を`422`ではなく`400`で返す必要があり、空白のみも未指定として扱う必要があるためである。

`City`・`Town`を`string`にして`*string`にしないのは、空文字と未指定を区別する必要がないためである。Rails現行も空文字を未指定として扱う（①「5. API / 処理詳細」`Api::V1::AddressesController#index`）。

空文字・空白のみの判定は検索側で行う（基盤編「8. Infrastructure層設計」）。Handlerで空文字を落として詰め替えない。

### SearchHighSchoolsRequest（`presentation/request/high_school_request.go`）

|フィールド|型|タグ|チェック内容|
|-|-|-|-|
|`PrefectureID`|`string`|`form:"prefecture_id"`|未指定・空文字・空白のみはHandlerで`nil`にする。それ以外は`ParseID`で識別子へ解釈する。いずれの場合も処理を続ける|
|`Keyword`|`string`|`form:"keyword"`|任意。検証しない|

`PrefectureID`を検索へ渡すとき、未指定は`nil`（`prefecture_id IS NULL`）、指定された値は識別子へのポインタ（`prefecture_id = 値`）とする。解釈できない値は`0`のポインタとなり、`prefecture_id = 0`でどの行にも一致しない。Rails現行では`params[:prefecture_id]`が`nil`なら`where(prefecture_id: nil)`、整数として解釈できない文字列なら一致しない条件となり、いずれも0件になる（①「5. API / 処理詳細」`Api::V1::HighSchoolsController#index`）。結果が同じであるため、外部から区別できない。

パスパラメータ（`id`）はRequest DTOにせず、Handlerが`ParseID`で直接解釈する。1つの値のみであり、structにする利点がない。

### 識別子の解釈（`presentation/request/id_param.go`）

|項目|内容|
|-|-|
|関数|`ParseID(raw string) uint`|
|入力|クエリパラメータ（`prefecture_id`）またはパスパラメータ（`id`）の文字列|
|出力|識別子。解釈できない場合は`0`|

|入力|結果|
|-|-|
|先頭の空白（半角スペース・タブ・改行・垂直タブ・改ページ・復帰）を読み飛ばした後に、任意の`+`または`-`が1つあり、その後に半角数字0〜9が続く|符号つきの10進数として解釈した値。数字の連続は、半角数字以外の文字（`_`を除く）の手前までである。数字の間にある1つの`_`は区切りとして読み飛ばす（`12`→12、`12abc`→12、`1.5`→1、`007`→7、`+5`→5、` 7`→7、`1_000`→1000、`1__0`→1、`1_`→1）|
|上の結果が負の値（`-1`）|`0`（Railsでは、負の識別子はどの行にも一致しない。`-0`も`0`になる）|
|数字に至らない（空文字・`abc`・`+`や`-`のみ・全角数字・全角空白・NBSPで始まる値）|`0`|
|`uint`で表せない桁数|`0`|

Rails現行の挙動（整数として解釈できない値は空の結果、解釈できる値はRailsの整数変換の規則で識別子として扱う）を再現する（①「5. API / 処理詳細」`Api::V1::AddressesController#index`・`HighSchoolsController#index`・`GradesController#index`）。桁あふれの扱いは①に記載がなく、**推測**として`0`（どの行にも一致しない）にする（「17. ②からの補足事項」10）。

`0`は、どの行にも一致しない識別子として扱う。各テーブルの`id`は`AUTO_INCREMENT`の主キーであり、MySQLの仕様で`1`から採番され、`0`の行は作られないためである（「17. ②からの補足事項」10）。

エラーを返さない。関数は`error`を返さず、呼び出し側（Handler）に失敗を扱わせない。

### PrefectureResponse（`presentation/response/prefecture_response.go`）

|struct名|フィールド|JSONキー|型|
|-|-|-|-|
|`PrefectureResponse`|`ID`|`id`|`uint`|
||`Name`|`name`|`string`|

最上位はJSON配列であり、envelopeを持たない。規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」の「一覧（ページネーションなし。マスタ参照等）」はJSON配列とすると定めており、本機能はこれに該当する。

### AddressResponse（`presentation/response/address_response.go`）

|struct名|フィールド|JSONキー|型|
|-|-|-|-|
|`AddressResponse`|`ID`|`id`|`uint`|
||`PostalCode`|`postal_code`|`string`|
||`City`|`city`|`string`|
||`Town`|`town`|`*string`|
||`Prefecture`|`prefecture`|`*PrefectureResponse`|

`Town`を`*string`にするのは、`addresses.town`がNULL可であり`null`を返す必要があるためである（①「6. データモデル」）。

`Prefecture`を`*PrefectureResponse`にするのは、住所に都道府県が紐づいていない場合に`null`を返す必要があるためである（①「5. API / 処理詳細」`Api::V1::AddressesController#index`）。`omitempty`を付けない。キー自体を省略するのではなく`null`を返す。

`street_address`を含めない（同）。

住所に含まれる都道府県は、項目（`id`・`name`）が`PrefectureResponse`と同一であるため共用し、別名の型を設けない（「17. ②からの補足事項」5）。

### HighSchoolResponse（`presentation/response/high_school_response.go`）

|struct名|フィールド|JSONキー|型|
|-|-|-|-|
|`HighSchoolResponse`|`ID`|`id`|`uint`|
||`Name`|`name`|`string`|
||`CSVManaged`|`csv_managed`|`bool`|

`prefecture_id`・`school_code`を含めない（①「5. API / 処理詳細」`Api::V1::HighSchoolsController#index`）。**特に`school_code`は公開操作でのみ返す値であり、HTTP経由で外部へ出さない**（基盤編「13. Authorization実装方針」）。

JSONキーが`csv_managed`である点に注意する。Goのフィールド名`CSVManaged`から既定で導出される名前ではないため、`json`タグで明示する。

### GradeResponse（`presentation/response/grade_response.go`）

|struct名|フィールド|JSONキー|型|
|-|-|-|-|
|`GradeResponse`|`ID`|`id`|`uint`|
||`Year`|`year`|`int`|
||`DisplayName`|`display_name`|`string`|

`high_school_id`を含めない（①「5. API / 処理詳細」`Api::V1::GradesController#index`）。

## Routing

`presentation/routes.go`に`RegisterRoutes`を置く。Gin規約「1. ルーティング」「2. ルートグルーピング」に従う。

|項目|内容|
|-|-|
|関数|`RegisterRoutes(rg *gin.RouterGroup, auth gin.HandlerFunc, prefectureHandler *handler.PrefectureHandler, addressHandler *handler.AddressHandler, highSchoolHandler *handler.HighSchoolHandler)`|
|`rg`|`/api/v1`のグループ|
|`auth`|住所検索のグループにのみ`Use`する認証ミドルウェア。呼び出し側が渡す（「17. ②からの補足事項」9）|

**認証の要否が操作によって分かれるため、2つのグループに分けて登録する。**

|グループ|Middleware|Method|Path|Handler|
|-|-|-|-|-|
|認証なし|なし|GET|`/api/v1/prefectures`|`PrefectureHandler.Index`|
|認証なし|なし|GET|`/api/v1/high_schools`|`HighSchoolHandler.Index`|
|認証なし|なし|GET|`/api/v1/high_schools/:id/grades`|`HighSchoolHandler.ListGrades`|
|認証あり|`auth`|GET|`/api/v1/addresses`|`AddressHandler.Index`|

いずれも`/api/v1`直下であり、ロール別の名前空間（`/student`・`/teacher`・`/admin`）に属さない。規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」の「ロールを問わないAPIはロール名を含めず`/api/v1/...`とする」に従う。

**認可ミドルウェア（Casbin RBAC）をいずれにも適用しない。** ロールによる制限を行わないためである（②「16. Authorization設計」）。認証ありのグループでも、認証のみを要求しロールは問わない。

`/api/v1/admin/addresses`は本Contextのルートではない。管理者管理者ユーザー機能が自機能のエンドポイントとして持ち、検索は本Contextの公開操作（住所の候補検索）へ委譲する（②「3. Bounded Context」の依存集約表、②「24. 採用しなかった設計」。「17. ②からの補足事項」2）。本Contextは`/api/v1/addresses`のみを登録する。

パスパラメータを`:id`とする。Rails現行は`:high_school_id`（ネストしたリソースのため）だが、`/api/v1/high_schools/:id`を登録する予定がないため衝突は起きない。それでも`:id`に揃えるのは、`school-directory`が同じ`high_schools`配下で`:id`に揃えており（管理者高校学年参照機能③「17. ②からの補足事項」2）、名前の付け方を機能間で合わせるためである。URLの文字列は変わらない。

**②「19. API仕様」の一覧にない経路（`GET /api/v1/high_schools/:id`・`POST /api/v1/high_schools`等）を登録しない。** Rails現行も`index`のみを提供しており（①「5. API / 処理詳細」の「提供されていない操作」）、Goでは登録しなければ`404`になる。

本機能にCSRF対策の適用は不要である。いずれもGETであり、Gin規約「5. CSRF対策」の適用範囲（状態を変更するメソッド）に含まれない。

## `context.go`への追加

基盤編が作成した`context.go`に、次を加える。

|項目|内容|
|-|-|
|`Context`のフィールド|`prefectureHandler`・`addressHandler`・`highSchoolHandler`（Handlerの保持）|
|`NewContext`|基盤編で生成する`Service`から、3つのHandlerを生成して保持する。シグネチャは変えない|
|`RegisterRoutes`|`(c *Context) RegisterRoutes(rg *gin.RouterGroup, auth gin.HandlerFunc)`。`presentation.RegisterRoutes`へ、保持するHandlerと`auth`を渡す|

`presentation`が`masterdata`（ルート）をimportしないため、循環は生じない。

## `main.go`への組み立て

`cmd/server/main.go`に、次を加える（アーキテクチャ規約「14. 依存関係の組み立て（DI配線）」の`main.go`での配線）。

|項目|内容|
|-|-|
|`main`|`connectDB`が返す`*gorm.DB`を受け取り、`newRouter`へ渡す（現状は破棄している）|
|`newRouter`|`newRouter(logger *slog.Logger, db *gorm.DB)`。共通ミドルウェアの登録後、`/api/v1`のグループを作り、`masterdata.NewContext(db, logger).RegisterRoutes(api, rejectAllRequests)`を呼ぶ|
|`rejectAllRequests`|`main.go`内の非公開関数（`gin.HandlerFunc`）。常に`401`で`Abort`し、本文は`{"errors": ["ログインしてください"]}`とする（アーキテクチャ規約「15. API規約」の「全機能に共通するエラー」）。住所検索の`auth`にのみ渡る。認証ミドルウェアの実装後に実物へ差し替える（「17. ②からの補足事項」8）|

本Contextの組み立てを、他Contextより先に行う（基盤編「8. Infrastructure層設計」の「依存関係の組み立てと公開操作（`context.go`）」）。

---

# 10. API仕様

|Method|Path|Handler|Request|Response|Status Code|
|-|-|-|-|-|-|
|GET|`/api/v1/prefectures`|`PrefectureHandler.Index`|なし|`[]PrefectureResponse`|200 / 500|
|GET|`/api/v1/addresses`|`AddressHandler.Index`|`prefecture_id`（必須）・`city`・`town`|`[]AddressResponse`|200 / 400 / 401 / 500|
|GET|`/api/v1/high_schools`|`HighSchoolHandler.Index`|`prefecture_id`・`keyword`（いずれも任意）|`[]HighSchoolResponse`|200 / 500|
|GET|`/api/v1/high_schools/:id/grades`|`HighSchoolHandler.ListGrades`|パスパラメータ`id`|`[]GradeResponse`|200 / 500|

## Errorケース

|条件|Status Code|Error内容|
|-|-|-|
|住所検索で`prefecture_id`が未指定・空文字・空白のみ|**400**|`{"errors": ["都道府県は必須です。"]}`|
|`prefecture_id`が整数として解釈できない（例: `abc`）|200|エラーにしない。どの都道府県にも一致しない値として扱い、結果は空の配列。解釈できる値は`ParseID`の規則で検索する（`12abc`は`12`）|
|パスパラメータ`id`が整数として解釈できない|200|エラーにしない。どの高校にも一致しない値として扱い、結果は空の配列（学年一覧は高校の実在を確認しない）。解釈できる値は`ParseID`の規則で検索する|
|住所検索で未認証|401|認証ミドルウェアの応答|
|DBアクセスの失敗|500|`{"errors": ["internal server error"]}`|
|高校検索で`prefecture_id`が未指定|200|エラーにしない。空の配列を返す|
|学年一覧で存在しない高校の識別子|200|エラーにしない。空の配列を返す|
|該当する行がない|200|空の配列を返す|

**都道府県一覧・高校検索・学年一覧は`401`・`403`を返さない。** 認証ミドルウェアを通さないためである（「9. Presentation層設計」のRouting）。

住所検索は`403`を返さない。ロールによる制限を行わないためである。

**いずれのエンドポイントも`422`を返さない。** 入力は文字列で受け、値の内容で拒否しないためである（「9. Presentation層設計」）。

---

# 11. Transaction実装方針

基盤編「11. Transaction実装方針」に記載する。本書の関数はいずれもトランザクションを開始しない。

エンドポイントから呼ばれる経路では、呼び出し元にトランザクションが存在しない。それでも検索関数は`gormtx.DBFromContext`で接続を取得する形に揃える（同節）。

---

# 12. Validation実装方針

方針は基盤編「12. Validation実装方針」に記載する。本書では本書が担当する検証内容を示す。

## Presentation

|フィールド|struct名|バリデーションタグ|エラーメッセージ|Status|
|-|-|-|-|-|
|`PrefectureID`|`SearchAddressesRequest`|なし（未指定・空文字・空白のみをHandlerが`TrimSpace`で判定する）|都道府県は必須です。|**400**|
|`PrefectureID`|`SearchAddressesRequest`|なし（`ParseID`で解釈する。解釈できない値は0件になる）|—（エラーにしない）|—|
|`City`・`Town`|`SearchAddressesRequest`|なし|-|-|
|`PrefectureID`|`SearchHighSchoolsRequest`|なし（未指定・空文字・空白のみは`nil`。それ以外は`ParseID`で解釈する。解釈できない値は0件になる）|—（エラーにしない）|—|
|`Keyword`|`SearchHighSchoolsRequest`|なし|-|-|
|`id`（パスパラメータ）|-|Handlerが`ParseID`で解釈する。解釈できない値は0件になる|—（エラーにしない）|—|

`binding:"required"`を使わない理由、および`PrefectureID`を`string`で受ける理由は「9. Presentation層設計」に記載のとおりである。

`City`・`Town`・`Keyword`に長さの上限や記号の制限を設けない。Rails現行も設けていない（②「15. Validation設計」）。ただし検索語のワイルドカード文字は検索側でエスケープする（基盤編「8. Infrastructure層設計」）。

バインド失敗（クエリは文字列で受けるため通常は起きない）のGinのエラーは、Gin規約「6. Model BindingとValidation」の`toValidationError`相当の変換で`422`にする。`400`の必須チェックは、バインドとは別にHandlerが判定する。

## 業務ルール検証

Transaction Script採用のため、application関数内のガード節で検証する（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」）。

|関数|ガード節|
|-|-|
|`ListPrefectures`|なし。入力を取らない|
|`SearchAddresses`|なし。都道府県が必須であることはPresentation層で確認済み|
|`SearchHighSchools`|なし。`PrefectureID`が`nil`でも処理を続ける|
|`ListGradesByHighSchool`|なし。高校の実在確認を行わない|

**本書が担当する4つの関数にガード節がない。** 入力の前提確認はPresentation層で済み、業務ルールによる検証が存在しないためである（②「15. Validation設計」）。公開操作のガード節は基盤編「12. Validation実装方針」に記載する。

---

# 13. Authorization実装方針

基盤編「13. Authorization実装方針」に記載する。

本書のHandlerはいずれも操作者を取得しない。`context.Context`からcurrent userを読まない。

**認証の要否はルートのグループ分けで表現する。** Handlerの中で認証の有無を判定しない（「9. Presentation層設計」のRouting）。

Response DTOに`school_code`を含めない。公開操作でのみ返す値であり、HTTP経由で外部へ出さない（「9. Presentation層設計」の`HighSchoolResponse`）。

---

# 14. Error実装方針

方針は基盤編「14. Error実装方針」に記載する。本書では`400`を返すバリデーションエラーの扱いを示す。

## 住所検索の必須条件違反を`400`で返す

アーキテクチャ規約「12. Error変換パターン（AppError）」の`AppError`は`StatusCode()`を持つため、`400`を返すバリデーションエラーの型を定義すれば表現できる。

|項目|内容|
|-|-|
|型|`AppError`を実装するバリデーションエラー。`StatusCode()`は`400`、`LogLevel()`は情報レベル|
|メッセージ|「都道府県は必須です。」（Rails現行の文言。末尾の句点を含む）|
|置き場所|`presentation/request/address_request.go`。本Contextだけが使う型のため、本Context内に置く（アーキテクチャ規約「4. Bounded Context構成」の`internal/shared/`の方針）|

`422`を返す通常のバリデーションエラーとは別の型になる。`StatusCode()`が異なるためである。

**`FieldErrorer`を実装するかは任意とする。** 失敗するフィールドが`prefecture_id`の1つに限られ、`fields`に入れる情報が`errors`と重複するためである。実装しない場合、レスポンスは`{"errors": ["都道府県は必須です。"]}`となり、Rails現行と一致する（①「5. API / 処理詳細」`Api::V1::AddressesController#index`）。

この扱いが規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」の「Rails現行が上記と異なるステータスを返す機能（例：住所検索の`prefecture_id`未指定は400）は、互換を優先し、②で明記した上で維持する」に対応する。②「17. Error設計」で明記している。

## 本書で定義するセンチネルエラー

なし。②「17. Error設計」のとおり、本Contextに意味を持つApplication Errorが存在しない（基盤編「3. Domain層設計」）。

---

# 15. GORM / DBクエリ設計

対象外。基盤編「15. GORM / DBクエリ設計」に記載する。

本書が担当するapplication関数は、基盤編の検索を呼ぶだけであり、自らクエリを組み立てない。

---

# 16. テストケース設計

区分は②が採用した設計パターンに応じて読み替える。

Transaction Scriptの`Service`のメソッドは、Repository Interfaceを持たないため、検索をモックに差し替えない。テスト専用DBを使って検証する（基盤編「16. テストケース設計」の冒頭、コーディング規約「26. テスト」の「Transaction Scriptの関数のテスト」）。接続・テーブル・データの作り方、DBアクセスの失敗の起こし方は基盤編に従う。Handler Test・Integration Testも、同じテスト専用DBに接続した`Service`を使う。

## Domain Test

対象外（Transaction Script採用のため）。

## Application関数 Test

公開操作と表示名の変換のテストは基盤編に記載する。

|対象|テストケース|
|-|-|
|`ListPrefectures`|作成した都道府県が、`id`・`name`の`PrefectureItem`として結果に含まれること（全件を返すため他のテストの行も見える。自分の行が含まれることで確かめる）|
||DBアクセスが失敗した場合にエラーを返すこと|
|`SearchAddresses`|都道府県・市区町村・町域が検索へ渡り、一致する住所が`AddressItem`として返ること|
||`City`・`Town`が空文字のときも絞り込まれないこと|
||`Town`が未設定（NULL）の住所で`Town`が`nil`になること|
||該当なしのとき空スライス（`nil`ではない）を返し、エラーにしないこと|
||DBアクセスが失敗した場合にエラーを返すこと|
|`toAddressItem`（行の変換。非公開関数）|`PrefectureName`が`nil`の行で`Prefecture`が`nil`になること。検索は`prefecture_id`で絞るため、都道府県が未設定の住所は検索経由では返らない（基盤編「8. Infrastructure層設計」）。そのため変換関数を直接呼んで確かめる|
|`SearchHighSchools`|21件該当するとき、名前昇順の先頭20件が返ること（検索へ`limit`として`20`が渡ること）|
||**`PrefectureID`が`nil`のとき0件になること**（`nil`を弾かず、絞り込みを省かないこと）|
||`Keyword`が空文字・空白のみのときも絞り込まれないこと|
||0件のとき空スライスを返すこと|
||DBアクセスが失敗した場合にエラーを返すこと|
|`ListGradesByHighSchool`|年次の昇順で返り、`DisplayName`が`displayNameOf`の結果になること|
||存在しない高校の識別子（`0`を含む）で空スライスを返し、エラーにしないこと|
||DBアクセスが失敗した場合にエラーを返すこと|

論理削除済みの住所が検索結果に含まれないことは、検索のテスト（基盤編「16. テストケース設計」のRepository Test）とIntegration Testで確かめる。

## Repository Test

基盤編「16. テストケース設計」に記載する。

## Handler Test

`middleware.ErrorHandler`を登録したGinのルーターに、テスト専用DBに接続した`Service`のHandlerを載せて検証する。

|対象|テストケース|
|-|-|
|`ParseID`（`request`パッケージ）|`12`は12、`007`は7、`12abc`は12、`1.5`は1になること|
||` 7`・`+5`は7・5になること（先頭の空白・`+`符号を許す）|
||`1_000`は1000、`1__0`は1、`1_`は1になること（数字の間の1つの`_`は区切り）|
||空文字・`abc`・`-1`・`-0`・`+`のみ・全角数字・桁あふれは`0`になること|
||`uint`で表せない桁数の値は`0`になること|
|`PrefectureHandler.Index`|最上位がJSON配列で`200`が返ること（キーで包まないこと）|
||作成した都道府県が`id`・`name`のみで含まれること|
||操作者を取得しないこと（current userが取得できない状態でも動作すること）|
||DBアクセスの失敗が`c.Error`へ渡り、`500`と`{"errors": ["internal server error"]}`が返ること。Handlerが自身で`c.JSON`しないこと|
||レスポンスへの変換が、空・`nil`の入力で`[]`（`null`ではない）を返すこと（変換関数を直接呼んで確かめる。全件取得ではDBを空にできないため）|
|`AddressHandler.Index`|`prefecture_id`が未指定のとき**`400`**と`{"errors": ["都道府県は必須です。"]}`が返ること|
||`prefecture_id`が空文字のときも`400`が返ること|
||`prefecture_id`が空白のみ（全角スペースを含む）のときも`400`が返ること|
||`prefecture_id`が`abc`のとき`200`と`[]`が返ること（`422`にしないこと）|
||`prefecture_id`が`<作成した都道府県のid>abc`のとき、その都道府県の住所が返ること|
||`city`・`town`が空文字でも`200`が返り、絞り込まれないこと|
||`town`が未設定の住所で`town`が`null`になること|
||`street_address`を含めないこと|
||0件のとき`[]`で返ること|
||`c.Error`を1回だけ呼ぶこと|
||レスポンスへの変換が、都道府県が未設定の行で`prefecture`を`null`にすること（キーが存在し値が`null`。変換関数を直接呼んで確かめる）|
|`HighSchoolHandler.Index`|`prefecture_id`が未指定のとき`400`にせず`200`と空の配列が返ること|
||`prefecture_id`が空文字・空白のみのときも`200`と空の配列が返ること|
||`prefecture_id`が`abc`のとき`200`と`[]`が返ること（`422`にしないこと）|
||`prefecture_id`が`<作成した都道府県のid>abc`のとき、その都道府県の高校が返ること|
||`keyword`が空文字でも`200`が返ること|
||`id`・`name`・`csv_managed`のみを含むこと|
||**`school_code`・`prefecture_id`を含めないこと**|
||`csv_managed`というJSONキーで返ること|
||0件のとき`[]`で返ること|
|`HighSchoolHandler.ListGrades`|`id`・`year`・`display_name`のみを含むこと|
||`high_school_id`を含めないこと|
||存在しない高校の識別子で`200`と空の配列が返ること（`404`にしないこと）|
||`id`が`abc`のとき`200`と`[]`が返ること（`422`にしないこと）|
||`id`が`<作成した高校のid>abc`のとき、その高校の学年が返ること|
||パスパラメータを`:id`から読むこと|

## Integration Test

公開操作に関するものは基盤編「16. テストケース設計」に記載する。`RegisterRoutes`には、認証ヘッダーが無ければ`401`で中断するテスト用のミドルウェアを`auth`として渡す。

|対象|テストケース|
|-|-|
|認証|**`GET /prefectures`が未認証で`200`を返すこと**|
|認証|**`GET /high_schools`が未認証で`200`を返すこと**|
|認証|**`GET /high_schools/:id/grades`が未認証で`200`を返すこと**|
|認証|**`GET /addresses`が未認証で`401`を返すこと**|
|認証|`GET /addresses`が認証済みなら生徒・教員・管理者のいずれのロールでも`200`を返すこと|
|認証|都道府県一覧・高校検索・学年一覧が、ロールによって結果が変わらないこと|
|都道府県一覧|全件が取得できること|
|住所検索|都道府県で絞り込めること、市区町村・町域が部分一致で絞り込めること|
|住所検索|**論理削除済みの住所が結果に含まれないこと**|
|高校検索|都道府県で絞り込めること、キーワードが部分一致で絞り込めること|
|高校検索|**`prefecture_id`を指定しないと空の配列が返ること**|
|高校検索|名前順で返ること|
|高校検索|**21件該当する場合に20件しか返らないこと**|
|学年一覧|学年が取得でき、`display_name`が年次に対応すること|
|学年一覧|年次が範囲外（8以上・-9以下）の学年で`display_name`が「不明」になること|
|学年一覧|存在しない高校の識別子で空の配列が返ること|
|ルート|4つのエンドポイントが登録されていること（`Context.RegisterRoutes`経由）|
|ルート|**`GET /api/v1/high_schools/:id`・`POST /api/v1/high_schools`が`404`になること**（②「19. API仕様」の一覧にない経路を登録しないこと）|
|ルート|`auth`が住所検索にのみ適用され、他の3つには適用されないこと|
|`main.go`（`newRouter`）|4つのルートが登録されること（`/api/v1/prefectures`・`/api/v1/addresses`・`/api/v1/high_schools`・`/api/v1/high_schools/:id/grades`のみ）|
||`GET /api/v1/addresses`が`401`と`{"errors": ["ログインしてください"]}`を返すこと（仮の認証が規約の本文に従うこと）|
||アクセスログが出力されること（既存の`TestNewRouter_NoRoutes`の検証を維持する。ルートが無いことの検証は、上の登録されるルートの検証に置き換える）|
|CSRF|GETのためCSRFトークンなしでも成功すること|

認証の要否が操作によって分かれる点は、ルートのグループ分けの誤りで壊れやすい。4つすべてについて未認証でのアクセスを確認する（②「22. テスト戦略」）。

---

# 17. ②からの補足事項

基盤編「17. ②からの補足事項」に記載した10件に加え、本書で判断した内容を示す。

## 1. 実装のないアクションへの経路を登録しない

- 判断した内容: 本Contextが実装するのは4つのエンドポイントのみであり、`GET /api/v1/high_schools/:id`・`POST /api/v1/high_schools`等、②「19. API仕様」の一覧にない経路を登録しない。呼ばれた場合は`404`になる
- 判断理由: Rails現行も`high_schools`は`index`のみを提供しており、`show`・`create`等の経路は存在しない（①「5. API / 処理詳細」の「提供されていない操作」、Rails実体`config/routes.rb`の`resources :high_schools, only: [:index]`）。Goでは登録しない経路は`404`になるため、経路の有無に差分は生じない
- 推測かどうか: 推測ではない。①の記述とRails実体に基づく。ただしRailsが存在しない経路に返す具体的なステータスは確認していない（Goの`404`との一致は主張しない）

## 2. `/api/v1/admin/addresses`を本Contextのルートとしない

- 判断した内容: 管理者向けの住所検索（`/api/v1/admin/addresses`）を本Contextに登録しない。同エンドポイントは`admin-account-management`が持ち、検索は本Contextの公開操作（住所の候補検索）へ委譲する
- 判断理由: **認可の要件が異なる。** `/api/v1/admin/addresses`は`admin`ロールを要求するが、本Contextは規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」の「ロールを問わないAPI」として`/api/v1/`直下にルートを登録する。admin専用のルートグループを持たせると、本Contextが`admin`ロールのCasbinポリシーを知ることになる。管理者管理者ユーザー機能②「3. Bounded Context」も、同機能が同エンドポイントを持ち検索は本Contextへ委譲する設計としている（②「24. 採用しなかった設計」の「`/api/v1/admin/addresses`を本Contextのエンドポイントとして持つ」）
- 重複への対処: 検索の条件と論理削除の扱いは本Contextの検索（`addressQuery.Search`）に1つだけ残り、エンドポイントと公開操作の両方がこれを使う。重複するのは`admin-account-management`側のRequest / Response DTOのみである
- 推測かどうか: 推測ではない。②「3. Bounded Context」の依存集約表と「24. 採用しなかった設計」に従う。**ただしRequest / Response DTOが2つのContextに分かれるため、同じ項目・同じ`400`の文言を返していることを`admin-account-management`の③で確認する必要がある**

## 3. パスパラメータ名を`:id`とする

- 判断した内容: `/api/v1/high_schools/:id/grades`として登録し、Handlerも`:id`から読む
- 判断理由: Rails現行は`:high_school_id`（ネストしたリソースのため）だが、`/api/v1/high_schools/:id`を登録する予定がないため衝突は起きない。それでも`:id`に揃えるのは、`school-directory`が同じ`high_schools`配下で`:id`に揃えており（管理者高校学年参照機能③「17. ②からの補足事項」2）、名前の付け方を機能間で合わせるためである
- 推測かどうか: **②からの補足**。②「19. API仕様」はURLを変更しないとしているが、パスパラメータの内部的な名前までは定めていない。URLの文字列は変わらないため、フロントエンドから見た差分は生じない

## 4. `400`を返すバリデーションエラーの型を設ける

- 判断した内容: 住所検索の必須条件違反のために、`StatusCode()`が`400`のバリデーションエラーの型を用いる
- 判断理由: アーキテクチャ規約「12. Error変換パターン（AppError）」の`AppError`は`StatusCode()`を持つため、`400`を返す型を定義すれば表現できる。通常のバリデーションエラー（`422`）とは別の型になる
- 推測かどうか: 推測ではない。アーキテクチャ規約「12. Error変換パターン（AppError）」の「ステータスが`422`以外になるバリデーションエラー」が、Rails現行が`422`以外を返すエラーは共通の型を設けず、そのエラーを返すContextの中で定義すると定める（2026-12-05）。②「17. Error設計」と規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」がこの`400`を互換優先の例として明記している

## 5. `AddressPrefectureResponse`を`PrefectureResponse`と共用する

- 判断した内容: 住所に含まれる都道府県のResponse DTOを別に定義せず、`PrefectureResponse`を使う
- 判断理由: 項目（`id`・`name`）が同一である（①「5. API / 処理詳細」）。同じ項目を持つstructを2つ定義すると、項目の追加時に片方だけ変更される
- 推測かどうか: 推測ではない。①の実体に基づく実装上の整理である

## 6. `City`・`Town`・`Keyword`を`string`で受け取る

- 判断した内容: 空文字と未指定を区別せず、`string`で受け取る
- 判断理由: Rails現行が空文字を未指定として扱っており（①「5. API / 処理詳細」）、区別する必要がない。`*string`にすると、`nil`と空文字の両方を未指定として扱う分岐が増える
- 推測かどうか: 推測ではない。①の実体に基づく

## 7. 空文字の判定を検索側で行う

- 判断した内容: `City`・`Town`・`Keyword`が空文字かどうかの判定を、Handlerやapplication関数ではなく検索関数の中で行う
- 判断理由: 絞り込みの条件を組み立てるのが検索関数であり、条件を加えるかどうかの判定も同じ場所にある方が追いやすい。Rails現行の`AddressesQuery`も同じ場所で判定している（①「10. Rails実装対応表」）
- 推測かどうか: 推測ではない。②「23. Railsとの責務対応」が`AddressesQuery`を検索関数へ対応させており、それに従う

## 8. `cmd/server/main.go`への組み立てを、仮の認証を渡して本書で行う

- 判断した内容: 本書は`cmd/server/main.go`から`NewContext`と`Context.RegisterRoutes`を呼ぶ配線までを行う。住所検索の`auth`には、`main.go`に置く**仮の認証**（常に`401`で中断する）を渡す。認証ミドルウェアが`internal/shared/middleware/`に実装された後、仮の認証を実物に差し替える。**差し替えは、このAPIを公開する前に必要である**
- 判断理由: `internal/shared/middleware/`にはアクセスログとエラーハンドリングしか実装がなく、規約にも③にも、認証ミドルウェアを誰がいつ用意するかの定めが無い。配線を認証の実装まで待つと4つのエンドポイントが動かない。仮の認証を常に`401`にするのは、差し替えを忘れても住所検索が認証なしで公開される側に倒れないためである。この場合、住所検索は認証の実装まで利用できない
- 推測かどうか: **②からの補足**。仮の認証の挙動（常に`401`）、`main.go`を本書で変更すること、差し替えの時期は、ユーザーの判断による（実行計画書 2026-12-04）。認証ミドルウェア（`AuthMiddleware`）の仕様は、Gin規約「3. ミドルウェア」と認証機能③（基盤編「13. Authorization実装方針」・セッション編）に定めた。実装は認証機能の実装で行い、本書は実装しない

## 9. `RegisterRoutes`が認証ミドルウェアを引数で受け取る

- 判断した内容: `presentation.RegisterRoutes`と`Context.RegisterRoutes`が、認証ミドルウェアを`gin.HandlerFunc`の引数`auth`として受け取り、住所検索のグループにのみ`Use`する。`Context.RegisterRoutes`の引数は`(rg *gin.RouterGroup, auth gin.HandlerFunc)`とし、アーキテクチャ規約「14. 依存関係の組み立て（DI配線）」の例（`RegisterRoutes(api)`）に`auth`を加えた形になる
- 判断理由: 認証ミドルウェアが未実装でも、テストでは任意のミドルウェアを渡して住所検索の`401`・`200`を検証できる。実装後は、呼び出し側が実物を渡せばよい。Gin規約「2. ルートグルーピング」は、特定のグループにのみ必要なミドルウェアをそのグループの`Use()`で登録すると定める
- 推測かどうか: 推測ではない。Gin規約「2. ルートグルーピング」とアーキテクチャ規約「14. 依存関係の組み立て（DI配線）」が、認証が必要なルートグループを持つContextの`RegisterRoutes`は認証ミドルウェアを引数`auth`で受け取り、`main.go`が渡すと定める（ユーザーの判断により規約へ記載。2026-12-05）

## 10. クエリ・パスパラメータの識別子を`ParseID`で解釈する

- 判断した内容: `prefecture_id`・パスの`id`を文字列で受け、`request.ParseID`で、Railsの整数変換と同じ規則（先頭の空白・符号・数字間の`_`区切りを含む）で識別子として解釈する。解釈できない値・負の値・桁あふれは`0`にし、どの行にも一致しない識別子として検索へ渡す
- 判断理由: ①は、整数として解釈できない値は空の結果、解釈できる値はRailsの整数変換の規則で識別子として扱う（`12abc`は`12`）と定める。②「15. Validation設計」もこれを維持するとしている。`*uint`でバインドすると、バインドの失敗が`422`になり、この仕様を再現できない。`0`を使うのは、検索の引数の型が`uint`・`*uint`であり、「一致しない」を型で表す手段が他に無いため
- 推測かどうか: 解釈の規則は①に基づく。桁あふれは、Railsが範囲外の値の条件を常に偽の条件として扱い（ActiveRecord 8.0.5.2の`QueryAttribute#unboundable?`・`WhereClause`）、エラーにならず0件になるため、`0`（一致しない）と同じ結果である（公開ソースで確認）。`0`が「一致しない」になる前提は、主キーが`AUTO_INCREMENT`でありMySQLの仕様により`0`の行が作られないことである（行を`id = 0`で明示的に挿入しない限り成り立つ。本Contextは書き込みを行わない）。符号・先頭の空白・`_`の扱いは、ActiveModel 8.0.5.2の整数変換（`/\A\s*[+-]?\d/`で判定し`to_i`で変換）に合わせ、Rubyで確認済みである

## 11. application層の出力・Query型を操作ごとのファイルに置く

- 判断した内容: `PrefectureItem`・`AddressItem`・`HighSchoolItem`・`GradeItem`・`SearchAddressesQuery`・`SearchHighSchoolsQuery`を、対応する操作のファイル（`list_prefectures.go`・`search_addresses.go`・`search_high_schools.go`・`list_grades.go`）に置く。基盤編の`dto.go`には加えない（`PrefectureItem`は`list_prefectures.go`、`AddressItem`が参照する）
- 判断理由: `dto.go`は他Contextへ渡す型の置き場であり、画面向けの型と分ける（「4. クラス図」）。ファイルが増えない
- 推測かどうか: **②からの補足**。規約・②に型の置き場の定めが無く、この形はユーザーの判断による（実行計画書 2026-12-04）

## 12. Item→Responseの変換関数を`handler`パッケージの非公開関数とする

- 判断した内容: application層の出力型からResponse DTOへの変換を、各Handlerと同じ`handler`パッケージの非公開関数として置く。`response`パッケージは型の定義のみとする。変換関数のテストはHandler Testから直接呼ぶ
- 判断理由: `response`パッケージがapplicationの型をimportしない形にするため
- 推測かどうか: **②からの補足**。規約に変換の置き場の定めが無く、この形はユーザーの判断による（実行計画書 2026-12-04）

## 13. Integration Testを`context_test.go`に置く

- 判断した内容: 「16. テストケース設計」のIntegration Testを`internal/masterdata/context_test.go`に置く
- 判断理由: `Context.RegisterRoutes`経由で検証するため。基盤編のIntegration Testも同じファイルにある
- 推測かどうか: **②からの補足**。規約に定めが無く、この形はユーザーの判断による（実行計画書 2026-12-04）
