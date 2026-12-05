# 共通マスタ参照機能 Go実装仕様書（1. 基盤）

---

# 1. 機能概要

## 機能概要

会員登録・プロフィール編集・生徒登録などの入力フォームが選択肢として必要とする共通マスタ（都道府県・住所・在籍高校・学年）を参照できるようにする機能である（②「1. 機能概要」）。エンドポイントは4つで、いずれも参照のみである。

加えて、**他Contextが高校・学年・住所の実在確認や属性の取得に使う窓口**でもある。公開する参照手段は6つで、14のContextから呼ばれる（②「3. Bounded Context」の依存集約表）。

## 採用設計パターンとその理由（②からの要約）

**Transaction Script**（②「4. 設計パターン」）

アーキテクチャ規約「3. 設計パターンごとの構造適用方針」のTransaction Script節が対象とする「単純な一覧参照」に該当する。状態・書き込み・業務ルールを持たないため、domain層・usecase層・Repository Interfaceを設けない。

## 本書が対象とする実装範囲

機能全体で共通して使うものと、他Contextへ公開する参照手段を対象とする。

- `context.go`（依存関係の組み立て、公開操作の委譲、公開する型の再公開）
- `infrastructure/`のGORMモデルと4つの検索
- application層の`Service`と、他Contextへ渡す型
- application層のうち、エンドポイントと公開操作の両方が使う学年の表示名の変換
- **他Contextへ公開する6つの参照手段**
- 部分一致検索の検索語のエスケープ（`internal/shared/likeescape/`。Gorm規約「14. 部分一致検索のエスケープ」）
- テスト専用DBへの接続・テーブルの作成・テストごとのトランザクション（`internal/shared/testdb/`。コーディング規約「26. テスト」の「テスト専用DBのテーブルとテストの独立性」）

エンドポイントごとの`Service`のメソッド・Handler・Request / Response DTO・ルーティング、および`context.go`へのHandlerの組み立てとルート登録の追加は`共通マスタ参照機能_Go実装仕様書_2_エンドポイント.md`で扱う。

---

# 2. ディレクトリ構成

## 対象Bounded Context名

- `master-data`（②「3. Bounded Context」）

## ディレクトリ・パッケージ名

アーキテクチャ規約「4. Bounded Context構成」の「Contextディレクトリの命名」に従い、Context名`master-data`から`-`を取り除いて連結した全小文字の名前とする。ディレクトリ名は`internal/masterdata/`、package名は同じ`masterdata`となる。

Context名とディレクトリ名は規約から機械的に決まるため、②に明記がなくても推測にはならない。

4つのマスタ（都道府県・住所・高校・学年）ごとのサブディレクトリを設けない。1つのContextとして扱うと②「3. Bounded Context」が決めており、ファイル単位で分ければ足りる。

## ②で採用した設計パターン

Transaction Script（②「4. 設計パターン」）

## 作成するディレクトリ一覧

```
internal/masterdata/
internal/masterdata/application/
internal/masterdata/infrastructure/
internal/masterdata/presentation/handler/
internal/masterdata/presentation/request/
internal/masterdata/presentation/response/
internal/shared/likeescape/
internal/shared/testdb/
```

`domain/`は作成しない。②「6. Entity設計」「7. Value Object設計」「8. Domain Service」のとおりEntity・Value Object・Domain Serviceをいずれも定義しないためである（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節）。

GORMを使うDBアクセスは`infrastructure/`直下に置く（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節のツリー）。Repository Interfaceを持たないため、`infrastructure/gormrepo/`は作成しない。package名は`infrastructure`となる。

`infrastructure/contextadapter/`は作成しない。**本Contextから他Contextへの依存が存在しない**ためである（②「3. Bounded Context」の「他Contextとの依存関係（本Contextが依存する側）」）。本Contextは参照される側のみである。同じ理由で、他Contextへの依存のインターフェースを置く`dependency.go`（ルート直下・`application/`とも）も作成しない（アーキテクチャ規約「4. Bounded Context構成」）。

`internal/shared/likeescape/`は、部分一致検索の検索語をエスケープする関数を置く共通部品である（アーキテクチャ規約「4. Bounded Context構成」の「ルート構成」、Gorm規約「14. 部分一致検索のエスケープ」）。本Contextが最初に使うため本書で作成する。部分一致検索を行う他のContextも同じ関数を呼ぶ。

`internal/shared/testdb/`は、テスト専用DBへの接続・Railsのスキーマと同じテーブルの作成・テストごとのトランザクションを提供する、テストからのみ使う共通部品である（アーキテクチャ規約「4. Bounded Context構成」の「ルート構成」、コーディング規約「26. テスト」の「テスト専用DBのテーブルとテストの独立性」）。本Contextのテストが最初に使うため本書で作成し、本Contextが所有する4テーブルの定義を置く。他のテーブルは、それを必要とするContextが加える。

規約「4. Bounded Context構成」の「機能で不要なディレクトリは作成しない。『層として必要だから』という理由で空のディレクトリを置かない」に従う。

## 機能全体のファイル一覧と担当文書

|パス|担当文書|役割|
|-|-|-|
|`internal/masterdata/context.go`|1（本書）。2がHandlerの組み立てとルート登録を加える|`NewContext`、他Contextへ公開する6つの操作の委譲、公開する型の再公開|
|`internal/masterdata/application/service.go`|1（本書）|`Service`（`*gorm.DB`を保持する）|
|`internal/masterdata/application/dto.go`|1（本書）|他Contextへ渡す型|
|`internal/masterdata/application/grade_display_name.go`|1（本書）|年次から表示名への変換|
|`internal/masterdata/application/high_school_directory.go`|1（本書）|高校の属性の取得（公開）|
|`internal/masterdata/application/grade_directory.go`|1（本書）|学年の属性の取得・高校配下の学年一覧・年次による検索（公開）|
|`internal/masterdata/application/address_directory.go`|1（本書）|住所の属性の取得・住所の候補検索（公開）|
|`internal/masterdata/infrastructure/model.go`|1（本書）|4テーブルのGORMモデルと、検索が返す行の型|
|`internal/masterdata/infrastructure/prefecture_query.go`|1（本書）|都道府県の検索|
|`internal/masterdata/infrastructure/address_query.go`|1（本書）|住所の検索|
|`internal/masterdata/infrastructure/high_school_query.go`|1（本書）|高校の検索|
|`internal/masterdata/infrastructure/grade_query.go`|1（本書）|学年の検索|
|`internal/shared/likeescape/likeescape.go`|1（本書）|部分一致検索の検索語のエスケープ|
|`internal/shared/testdb/testdb.go`|1（本書）|テスト専用DBへの接続・テーブルの作成・テストごとのトランザクション（テストからのみ使う）|
|`internal/masterdata/application/list_prefectures.go`|2|`ListPrefectures`|
|`internal/masterdata/application/search_addresses.go`|2|`SearchAddresses`|
|`internal/masterdata/application/search_high_schools.go`|2|`SearchHighSchools`|
|`internal/masterdata/application/list_grades.go`|2|`ListGradesByHighSchool`|
|`internal/masterdata/presentation/handler/prefecture_handler.go`|2|`GET /prefectures`|
|`internal/masterdata/presentation/handler/address_handler.go`|2|`GET /addresses`|
|`internal/masterdata/presentation/handler/high_school_handler.go`|2|`GET /high_schools`と`GET /high_schools/:id/grades`|
|`internal/masterdata/presentation/request/address_request.go`|2|住所検索のRequest DTO|
|`internal/masterdata/presentation/request/high_school_request.go`|2|高校検索のRequest DTO|
|`internal/masterdata/presentation/request/id_param.go`|2|クエリ・パスパラメータの識別子の解釈|
|`internal/masterdata/presentation/response/prefecture_response.go`|2|都道府県のResponse DTO|
|`internal/masterdata/presentation/response/address_response.go`|2|住所のResponse DTO|
|`internal/masterdata/presentation/response/high_school_response.go`|2|高校のResponse DTO|
|`internal/masterdata/presentation/response/grade_response.go`|2|学年のResponse DTO|
|`internal/masterdata/presentation/routes.go`|2|ルーティング登録|

`errors.go`を作成しない。②「17. Error設計」のとおり、本Contextに意味を持つエラーが1つも存在しないためである。該当する行がないことはエラーにせず、空の結果として返す。

## 文書の分割

実装ファイルは29である。テストが付くもの（application 8・検索4・エスケープ1・テスト専用DB 1・Handler 3・識別子の解釈1の合計18）と、`context.go`のテスト（`context_test.go`）1つを加えると48となり、1文書あたり30〜35という範囲を超えるため分割する（③自動生成プロンプト「文書の分割（1文書あたり30〜35ファイル）」）。

|文書|担当|実装|テスト込みの目安|
|-|-|-|-|
|`共通マスタ参照機能_Go実装仕様書_1_基盤.md`|GORMモデル・4つの検索・エスケープ・テスト専用DB・`Service`・公開する型・表示名の変換・公開する6操作・`context.go`・実装方針|14|25|
|`共通マスタ参照機能_Go実装仕様書_2_エンドポイント.md`|4つのエンドポイントの`Service`のメソッド・Presentation層・ルーティング|15|23|

Handlerは3つになるが、スライスに割るといずれもテスト込みで6〜9にとどまり小さすぎるため、1つの文書にまとめる（同プロンプト「スライスの切り方」の「小さすぎる場合は複数のHandlerを1つのスライス編にまとめてください」）。

基盤編 → エンドポイント編の順に実装すれば、各PRは単体でコンパイルが通る。エンドポイント編の`Service`のメソッドは基盤編の`Service`・検索・表示名の変換に依存するためである。基盤編の`context.go`はHandlerを参照しない。`routes.go`と、`context.go`でのHandlerの組み立て・ルート登録はHandlerを参照するためエンドポイント編で加える。

**基盤編だけで`master-data`の公開参照手段が揃う。** 他Contextの実装（認証・ユーザー基盤・教員管理・分析等）が本Contextの公開操作を必要とするため、エンドポイント編より先に基盤編を実装できることに意味がある。

---

# 3. Domain層設計

対象外（Transaction Script採用のため、Domain層を設けない）。

②「6. Entity設計」「7. Value Object設計」「8. Domain Service」「18. Domain Event」のとおり、Entity・Value Object・Domain Service・Domain Eventをいずれも定義しない。`domain/`ディレクトリを作成しない。

関数の入出力・処理ステップは「6. Application層設計」（本書の表示名の変換と公開操作）および文書2の同節（エンドポイントの操作）に記載する。

## Domain Error

対象外。②「17. Error設計」のとおり、本Contextに業務ルール違反を表すエラーが存在しない。Application Errorも存在しない。

該当する行がないことはエラーとして扱わず、空の結果を返す。エンドポイントでも公開参照手段でも同じとする（②「17. Error設計」）。センチネルエラーを定義せず、`errors.go`も作成しない。

---

# 4. クラス図

Entityもstructの階層も持たないため、Domain Model相当のクラス図は存在しない。本Contextが持つのは、マスタを読む検索関数、依存を保持する`Service`、公開操作、および他Contextへ渡す型である。その関係を示す。検索関数はstructを持たないため、`<<functions>>`として1ファイルごとにまとめて示す。

```mermaid
classDiagram
    class prefecture_query {
        <<functions>>
        +FindAllPrefectures(ctx, db) ([]PrefectureRow, error)
    }
    class address_query {
        <<functions>>
        +SearchAddresses(ctx, db, uint, string, string) ([]AddressWithPrefectureRow, error)
        +FindAddressesByIDs(ctx, db, []uint) ([]AddressRow, error)
    }
    class high_school_query {
        <<functions>>
        +SearchHighSchools(ctx, db, *uint, string, int) ([]HighSchoolRow, error)
        +FindHighSchoolsByIDs(ctx, db, []uint) ([]HighSchoolRow, error)
    }
    class grade_query {
        <<functions>>
        +FindGradesByHighSchoolID(ctx, db, uint) ([]GradeRow, error)
        +FindGradesByIDs(ctx, db, []uint) ([]GradeRow, error)
        +FindGradeIDsByYear(ctx, db, int) ([]uint, error)
    }

    class Service {
        -db *gorm.DB
        +FindHighSchools(ctx, []uint) ([]HighSchoolRef, error)
        +FindGrades(ctx, []uint) ([]GradeRef, error)
        +FindGradesByHighSchoolID(ctx, uint) ([]GradeRef, error)
        +FindGradeIDsByYear(ctx, int) ([]uint, error)
        +FindAddresses(ctx, []uint) ([]AddressRef, error)
        +SearchAddressCandidates(ctx, uint, string, string) ([]AddressCandidate, error)
    }

    class HighSchoolRef {
        +uint ID
        +string Name
        +uint PrefectureID
        +*string SchoolCode
        +bool CSVManaged
    }
    class GradeRef {
        +uint ID
        +uint HighSchoolID
        +int Year
        +string DisplayName
    }
    class AddressRef {
        +uint ID
        +string PostalCode
        +string City
        +*string Town
        +*uint PrefectureID
    }
    class AddressCandidate {
        +uint ID
        +string PostalCode
        +string City
        +*string Town
        +*PrefectureRef Prefecture
    }
    class PrefectureRef {
        +uint ID
        +string Name
    }
    AddressCandidate --> PrefectureRef

    class Context {
        -svc *Service
        +FindHighSchools(ctx, []uint) ([]HighSchoolRef, error)
        +FindGrades(ctx, []uint) ([]GradeRef, error)
        +FindGradesByHighSchoolID(ctx, uint) ([]GradeRef, error)
        +FindGradeIDsByYear(ctx, int) ([]uint, error)
        +FindAddresses(ctx, []uint) ([]AddressRef, error)
        +SearchAddressCandidates(ctx, uint, string, string) ([]AddressCandidate, error)
    }

    class displayNameOf {
        <<function>>
    }

    Context --> Service : 委譲
    Service ..> high_school_query
    Service ..> grade_query
    Service ..> address_query
    Service ..> displayNameOf
    Service ..> HighSchoolRef
    Service ..> GradeRef
    Service ..> AddressRef
    Service ..> AddressCandidate
```

`prefecture_query`はエンドポイントの操作（文書2）のみが使う。

本Contextはインターフェースを1つも定義しない。他Contextへ依存しないため、依存を差し替えるためのインターフェースが必要にならない（②「3. Bounded Context」）。コーディング規約「7. インターフェース」は「インターフェースは利用するパッケージ側で定義する」と定めており、本Contextを利用する側が自身の`dependency.go`に定義する。テストのためのインターフェースも設けない（コーディング規約「26. テスト」の「Transaction Scriptの関数のテスト」）。

`Service`・`Context`の構成は、アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節の「`application/`の関数が`*gorm.DB`等を必要とする場合」に従う。公開操作は`Service`のメソッドとして実装し、ルートの`Context`は`Service`を保持して委譲する。

---

# 5. 状態遷移図

省略する。

理由: ②「10. 状態遷移図」のとおり、本Contextが扱う4つのマスタはいずれも状態を表すカラムを持たない。図示すべき遷移が存在しない。

---

# 6. Application層設計

本機能はTransaction Script採用のため、UseCase structを設けない（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」）。1つの業務操作を`Service`の1つのメソッドとし、ファイルは操作ごとに分ける。

本書では、`Service`、エンドポイントと公開操作の両方が使う表示名の変換、他Contextへ公開する6つの参照手段を扱う。エンドポイントの操作は文書2で扱う。

## `Service`（`application/service.go`）

|項目|内容|
|-|-|
|struct|`Service`。フィールドは`db *gorm.DB`のみ|
|コンストラクタ|`NewService(db *gorm.DB) *Service`|

アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節のとおり、`application/`の関数が`*gorm.DB`を必要とするため`Service`に保持させる。各メソッドは`infrastructure`の検索関数に`s.db`を渡して呼ぶ。エンドポイントの操作（文書2）も同じ`Service`のメソッドとする。

## DTO（Command / Query）

本書で定義する入力DTOはない。公開操作はいずれも識別子の集合または単一の値を引数に取る。

他Contextへ渡す出力の型は`application/dto.go`に置き、ルートの`context.go`で型エイリアス（`type HighSchoolRef = application.HighSchoolRef`等）により再公開する（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節）。他Contextはルートのpackage`masterdata`だけをimportする。型のフィールドは「8. Infrastructure層設計」の「他Contextへ渡す型」に記載する。

## 学年の表示名の変換（`application/grade_display_name.go`）

|項目|内容|
|-|-|
|関数|`displayNameOf(year int) string`|
|名称の表|年次0〜7に対応する8つの名称を、関数内に配列として置く|

|年次|名称|
|-|-|
|0|中３生|
|1|高１生|
|2|高２生|
|3|高３生|
|4|高卒生|
|5|新高１生|
|6|新高２生|
|7|新高３生|
|-1〜-8|表を末尾から数えた名称（-1は新高３生、-2は新高２生、…、-8は中３生）。表の位置は`8 + year`|
|8以上・-9以下|不明|

処理上の注意:

- 負の年次は「不明」にせず、表を末尾から数えた名称を返す。Rails現行と同じ結果である（①「5. API / 処理詳細」`Api::V1::GradesController#index`、②「19. API仕様」の「変更しないもの」）
- 8以上・-9以下では「不明」を返す（①同）
- 名称の表は関数内に置き、パッケージレベルの変数にしない。Goではパッケージレベルの配列も`var`となり変更できるためである（コーディング規約「4. パッケージ設計」の「パッケージレベルの可変変数（グローバル変数）を避ける」）
- 非公開関数とする。本Contextの外から年次だけを渡して変換させない。公開操作が返す型に表示名を含めるため、外部から変換を呼ぶ必要がない（②「3. Bounded Context」の「持たない責務」）

**この変換をエンドポイントと公開操作の両方から使う。** 年次と名称の対応が2か所に分かれないようにするためである（②「7. Value Object設計」）。

## 他Contextへ公開する参照手段

②「11. Repository設計」の「他Contextへ公開する参照手段」の6つである。いずれも検索を呼び、表示名の変換を添えるだけである。

### 高校の属性の取得（`application/high_school_directory.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) FindHighSchools(ctx context.Context, ids []uint) ([]HighSchoolRef, error)`|
|呼び出すinfrastructure関数|`infrastructure.FindHighSchoolsByIDs`|

処理ステップ:

1. `ids`が空の場合、検索を呼ばずに空スライスを返す（ガード節）
2. `infrastructure.FindHighSchoolsByIDs(ctx, s.db, ids)`で、識別子の集合に一致する高校を取得する
3. `HighSchoolRef`へ変換して返す。該当しない識別子は結果に含まれない

`ids`が空のとき検索を呼ばないのは、空の集合での`IN`が意図せず全件として解釈される実装を避けるためである。

該当しない識別子をエラーにしない。属性の取得が実在確認を兼ねるため、呼び出し元が件数や内容で判断する（②「17. Error設計」）。

### 学年の属性の取得・高校配下の学年一覧・年次による検索（`application/grade_directory.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) FindGrades(ctx context.Context, ids []uint) ([]GradeRef, error)`|
||`(s *Service) FindGradesByHighSchoolID(ctx context.Context, highSchoolID uint) ([]GradeRef, error)`|
||`(s *Service) FindGradeIDsByYear(ctx context.Context, year int) ([]uint, error)`|
|呼び出すinfrastructure関数|`infrastructure.FindGradesByIDs`・`infrastructure.FindGradesByHighSchoolID`・`infrastructure.FindGradeIDsByYear`|

`FindGrades`の処理ステップ:

1. `ids`が空の場合、検索を呼ばずに空スライスを返す（ガード節）
2. `infrastructure.FindGradesByIDs(ctx, s.db, ids)`で、識別子の集合に一致する学年を取得する
3. `displayNameOf`で表示名を付け、`GradeRef`へ変換して返す

`FindGradesByHighSchoolID`の処理ステップ:

1. `infrastructure.FindGradesByHighSchoolID(ctx, s.db, highSchoolID)`で、指定された高校に属する学年を**年次の昇順**で取得する
2. `displayNameOf`で表示名を付け、`GradeRef`へ変換して返す
3. 該当がない場合は空スライスを返す

**高校の実在確認を行わない。** 存在しない高校の識別子では空スライスを返す（②「11. Repository設計」の「学年の検索」の「保持しない責務」）。実在確認が必要な呼び出し元（`school-directory`）は自身で確認する（管理者高校学年参照機能③「6. Application層設計」の`ListGrades`）。

`FindGradeIDsByYear`の処理ステップ:

1. `infrastructure.FindGradeIDsByYear(ctx, s.db, year)`で、指定された年次を持つ学年の識別子を取得する。**学校で絞り込まない**
2. 識別子のスライスをそのまま返す

学校で絞り込まない理由は②「11. Repository設計」の「年次による学年の検索が学校で絞り込まない理由」に記載のとおりである。

`GradeRef`に所属高校の識別子を含めるのは、呼び出し元が「この学年はこの高校に属するか」を突き合わせで判定するためである（②「3. Bounded Context」）。

### 住所の属性の取得・住所の候補検索（`application/address_directory.go`）

|項目|内容|
|-|-|
|メソッド|`(s *Service) FindAddresses(ctx context.Context, ids []uint) ([]AddressRef, error)`|
||`(s *Service) SearchAddressCandidates(ctx context.Context, prefectureID uint, city, town string) ([]AddressCandidate, error)`|
|呼び出すinfrastructure関数|`infrastructure.FindAddressesByIDs`・`infrastructure.SearchAddresses`|

`FindAddresses`の処理ステップ:

1. `ids`が空の場合、検索を呼ばずに空スライスを返す（ガード節）
2. `infrastructure.FindAddressesByIDs(ctx, s.db, ids)`で、識別子の集合に一致する住所を取得する。**論理削除済みを除外しない**
3. `AddressRef`へ変換して返す

論理削除済みを除外しない理由は②「11. Repository設計」の「公開操作における論理削除の扱い」に記載のとおりである。実在確認の用途で除外すると、論理削除済みの住所を既に参照しているユーザーのプロフィール更新が通らなくなる。

`FindAddresses`は都道府県との結合を行わない。呼び出し元（`profile`）が都道府県名を必要としないため、都道府県の識別子までを返す（②「21. DB操作仕様」）。

`SearchAddressCandidates`の処理ステップ:

1. `infrastructure.SearchAddresses(ctx, s.db, prefectureID, city, town)`で、都道府県・市区町村・町域の条件に一致する住所を取得する。**エンドポイントの住所検索と同じ検索を使う**
2. `AddressCandidate`へ変換して返す。都道府県が未設定の住所では`Prefecture`を`nil`とする
3. `nil`の場合は空スライスにする

**都道府県が未指定であることの検証を行わない。** 呼び出し元（`admin-account-management`）のPresentation層が`400`を返す（②「24. 採用しなかった設計」の「重複への対処」、管理者管理者ユーザー機能②「15. Validation設計」）。本Contextは`uint`で受け取り、必ず指定された状態で呼ばれる前提とする。`400`と文言（「都道府県は必須です。」）は、エンドポイントを持つ側の入力の前提確認であり、`/api/v1/admin/addresses`では呼び出し元が持つ。公開操作には持たせない。

`AddressCandidate`が都道府県の名称を含むのは、呼び出し元が住所候補の表示に使うためである（管理者管理者ユーザー機能②「12. UseCase設計」）。`AddressRef`と型を分けるのは、`profile`の実在確認が名称を必要とせず、公開範囲を最小に保つためである（②「2. 設計方針」）。

**エンドポイント（`/api/v1/addresses`）と公開操作（`admin-account-management`経由の`/api/v1/admin/addresses`）が同じ検索を使う。** 条件の組み立てと論理削除の扱いが1か所に残る（②「24. 採用しなかった設計」の「`/api/v1/admin/addresses`を本Contextのエンドポイントとして持つ」）。

トランザクションは使用しない（②「14. Transaction設計」、「11. Transaction実装方針」）。

---

# 7. シーケンス図・処理フロー図

## シーケンス図

### 公開操作（高校の属性の取得）

```mermaid
sequenceDiagram
    participant OC as 呼び出し元Context
    participant AD as 呼び出し元のアダプタ
    participant MC as masterdata.Context
    participant A as Service.FindHighSchools
    participant Q as infrastructure.FindHighSchoolsByIDs
    participant DB as MySQL

    OC->>AD: 自Contextのインターフェース
    AD->>MC: FindHighSchools(ctx, ids)
    MC->>A: 委譲
    alt idsが空
        A-->>MC: 空スライス（検索を呼ばない）
    else 1件以上
        A->>Q: FindHighSchoolsByIDs(ctx, s.db, ids)
        Q->>DB: id IN (...)
        DB-->>Q: 該当する高校
        Q-->>A: []HighSchoolRow
        A->>A: HighSchoolRefへ変換
        A-->>MC: []HighSchoolRef
    end
    MC-->>AD: []HighSchoolRef
    AD->>AD: 呼び出し元の型へ変換
    AD-->>OC: 呼び出し元の型
```

### 公開操作（高校配下の学年一覧の取得）

```mermaid
sequenceDiagram
    participant OC as 呼び出し元Context
    participant MC as masterdata.Context
    participant A as Service.FindGradesByHighSchoolID
    participant Q as infrastructure.FindGradesByHighSchoolID
    participant D as displayNameOf
    participant DB as MySQL

    OC->>MC: FindGradesByHighSchoolID(ctx, highSchoolID)
    MC->>A: 委譲
    A->>Q: FindGradesByHighSchoolID(ctx, s.db, highSchoolID)
    Q->>DB: high_school_id で絞り、year 昇順
    DB-->>Q: 学年
    Q-->>A: []GradeRow
    loop 学年ごと
        A->>D: displayNameOf(year)
        D-->>A: 表示名
    end
    A-->>MC: []GradeRef
    MC-->>OC: []GradeRef
    Note over A: 高校の実在確認を行わない。<br/>該当なしは空スライス
```

## 処理フロー図

### 識別子の集合を受け取る公開操作

```mermaid
flowchart TD
    S[識別子の集合を受け取る] --> E{空か}
    E -- はい --> OUT0[検索を呼ばず空スライスを返す]
    E -- いいえ --> Q[id IN で検索]
    Q --> C[受け渡し用の型へ変換]
    C --> OUT[返す。該当しない識別子は含まれない]
```

`FindHighSchools`・`FindGrades`・`FindAddresses`に共通の流れである。該当しない識別子をエラーにせず、結果に含めないことで表す。

### 学年の表示名の決定

```mermaid
flowchart TD
    S[年次] --> R{0〜7の範囲内か}
    R -- はい --> N[表の年次の位置の名称]
    R -- いいえ --> M{-1〜-8の範囲内か}
    M -- はい --> B[表の 8 + 年次 の位置の名称]
    M -- いいえ --> U[不明]
```

---

# 8. Infrastructure層設計

## Repository実装（Domain Model / Event Sourcing採用時）

対象外（Transaction Script採用のため）。

## Store実装（Active Record採用時）

対象外（同上）。

## Infrastructure関数（Transaction Script採用時）

`infrastructure/`直下に置く（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節）。package名は`infrastructure`である。各検索は、`ctx context.Context`と`db *gorm.DB`を最初の2つの引数に取る公開関数とする。structを設けず、`db`を保持しない。`db`は`application`の`Service`が保持し、呼び出しのたびに渡す。

各関数は、GORMのエラーを`fmt.Errorf("<対象>の取得に失敗しました: %w", err)`（条件で絞り込む関数は「検索に失敗しました」）の形で包んで返す（Gorm規約「9. エラーハンドリング」）。該当する行がないことはエラーにせず、空の結果を返す。

各関数は`gormtx.DBFromContext(ctx, db)`で接続を取得する。本Contextはトランザクションを開始しないが、**他Contextが開始したトランザクションの内側から呼ばれる場合がある**（②「14. Transaction設計」）。`db.WithContext(ctx)`を直接使わない。

### prefecture_query.go

|関数|引数|戻り値|発行するクエリ内容|
|-|-|-|-|
|`FindAllPrefectures`|`ctx context.Context, db *gorm.DB`|`([]PrefectureRow, error)`|`prefectures`の全件取得。絞り込み・並び替え・ページネーションを行わない（①「5. API / 処理詳細」`Api::V1::PrefecturesController#index`）|

### address_query.go

|関数|引数|戻り値|発行するクエリ内容|
|-|-|-|-|
|`SearchAddresses`|`ctx context.Context, db *gorm.DB, prefectureID uint, city, town string`|`([]AddressWithPrefectureRow, error)`|`prefecture_id`で絞り込み、`deleted_at IS NULL`を加える。`city`が空白のみでなければ`city`に対する部分一致、`town`が空白のみでなければ`town`に対する部分一致を加える。`prefectures`と`LEFT JOIN`して都道府県名を取得する。並び替え・ページネーションを行わない|
|`FindAddressesByIDs`|`ctx context.Context, db *gorm.DB, ids []uint`|`([]AddressRow, error)`|`id IN (...)`で取得する。`deleted_at`を条件に含めない。`prefectures`と結合しない|

**`SearchAddresses`は`deleted_at IS NULL`を条件に含める。** Rails現行の`AddressesQuery`は`active`スコープ（`deleted_at`がNULL）を既定で適用し、論理削除済みの行を返さない（①「5. API / 処理詳細」`Api::V1::AddressesController#index`）。**`FindAddressesByIDs`は`deleted_at`を条件に含めない。** 実在確認の用途であり、Rails現行の`Address.exists?`が絞り込みを持たないためである（①「6. データモデル」）。

`prefectures`との結合に`LEFT JOIN`を使う。`addresses.prefecture_id`が未設定を許すためである（①「6. データモデル」）。内部結合にすると都道府県が未設定の住所が結果から落ちる。ただし`SearchAddresses`は`prefecture_id`で絞り込むため、実際には未設定の行が対象になることはない。それでも`LEFT JOIN`とするのは、絞り込みの条件が将来変わったときに行が静かに落ちないようにするためである。

部分一致は検索語の前後にワイルドカードを置く形になる。検索語に含まれるワイルドカード文字（`%`・`_`）とエスケープ文字（`\`）をそのまま渡すと、利用者の入力が意図しないパターンとして解釈される。**`likeescape.Escape`でエスケープしてから前後に`%`を付け、プレースホルダの値として渡す**（Rails現行も同じ。①「5. API / 処理詳細」。方法はGorm規約「14. 部分一致検索のエスケープ」）。

**空文字と空白のみの検索語は未指定として扱い、絞り込みに使わない。** 判定は`strings.TrimSpace`の結果が空文字かどうかで行う（Unicodeの空白。全角スペースを含み、Rails現行の`blank?`と同じ範囲）。空白以外の文字を含む値は、前後の空白を除かずにそのままエスケープして検索語に使う（①「5. API / 処理詳細」`Api::V1::AddressesController#index`、②「23. Railsとの責務対応」）。判定を検索関数に置くのは、エンドポイントの住所検索と公開操作（住所の候補検索）が同じ検索を使うためである。

### high_school_query.go

|関数|引数|戻り値|発行するクエリ内容|
|-|-|-|-|
|`SearchHighSchools`|`ctx context.Context, db *gorm.DB, prefectureID *uint, keyword string, limit int`|`([]HighSchoolRow, error)`|`prefecture_id`で絞り込む。**`prefectureID`が`nil`の場合も`prefecture_id IS NULL`として条件を適用する。** `keyword`が空白のみでなければ`name`に対する部分一致を加える。`name`昇順、`limit`件に制限する|
|`FindHighSchoolsByIDs`|`ctx context.Context, db *gorm.DB, ids []uint`|`([]HighSchoolRow, error)`|`id IN (...)`で取得する|

**`prefectureID`が`nil`のときも条件を適用する点が本検索の要である。** `high_schools.prefecture_id`は未設定を許さないカラムであるため、条件が`prefecture_id IS NULL`となり結果が0件になる。都道府県の指定を必須とする仕様であり（②「19. API仕様」の「仕様として維持するもの」）、Rails現行の`HighSchoolsQuery#filter_prefecture`も引数の有無を問わず`where(prefecture_id: id)`を適用している（①「5. API / 処理詳細」`Api::V1::HighSchoolsController#index`）。

`HighSchool.by_prefecture`（未指定なら絞り込まないモデルのスコープ）は本機能のエンドポイントが使っていない。同じ振る舞いの検索を本Contextに持たない（②「23. Railsとの責務対応」）。`school-directory`は未指定なら絞り込まない参照を自前で持つ（管理者高校学年参照機能③「8. Infrastructure層設計」）。

`limit`を引数に取るのは、件数が本機能の表示仕様（20件）であり検索の性質ではないためである。呼び出し側が渡す。

`keyword`の部分一致も`likeescape.Escape`でエスケープする。空白のみの`keyword`を未指定として扱う判定と、前後の空白を除かずに使う点も`address_query.go`と同じである（①「5. API / 処理詳細」`Api::V1::HighSchoolsController#index`）。

`deleted_at`を条件に含めない。`high_schools`は論理削除の列を持たない（①「6. データモデル」）。

### grade_query.go

|関数|引数|戻り値|発行するクエリ内容|
|-|-|-|-|
|`FindGradesByHighSchoolID`|`ctx context.Context, db *gorm.DB, highSchoolID uint`|`([]GradeRow, error)`|`high_school_id`で絞り込み、`year`昇順で返す|
|`FindGradesByIDs`|`ctx context.Context, db *gorm.DB, ids []uint`|`([]GradeRow, error)`|`id IN (...)`で取得する|
|`FindGradeIDsByYear`|`ctx context.Context, db *gorm.DB, year int`|`([]uint, error)`|`year`で絞り込み、`id`のみを取得する。**学校で絞り込まない**|

エンドポイントと公開操作はどちらも年次の昇順で返すため、`FindGradesByHighSchoolID`は並び順を切り替える引数を持たない（①「5. API / 処理詳細」`Api::V1::GradesController#index`、②「19. API仕様」、「17. ②からの補足事項」の2）。

`FindGradeIDsByYear`が識別子のみを取得するのは、呼び出し元（`learning-analytics`）が識別子しか使わないためである（分析機能③基盤編「8. Infrastructure層設計」の`GradeDirectory`）。

`deleted_at`を条件に含めない。`grades`は論理削除の列を持たない。

### GORMモデルと行の型（`infrastructure/model.go`）

GORMモデルはテーブルとの対応だけを表す非公開structとし、検索は`Model(&xxxModel{})`で対象テーブルを指定したうえで、公開の行の型へ読み込んで返す（**②からの補足**。「17. ②からの補足事項」の10）。

|モデル|テーブル|フィールド|備考|
|-|-|-|-|
|`prefectureModel`|`prefectures`|`ID uint`・`Name string`|`TableName()`で`prefectures`を返す|
|`addressModel`|`addresses`|`ID uint`・`PostalCode string`・`City string`・`Town *string`・`PrefectureID *uint`・`DeletedAt *time.Time`|`TableName()`で`addresses`を返す|
|`highSchoolModel`|`high_schools`|`ID uint`・`Name string`・`PrefectureID uint`・`SchoolCode *string`・`CSVManaged bool`|`TableName()`で`high_schools`を返す|
|`gradeModel`|`grades`|`ID uint`・`HighSchoolID uint`・`Year int`|`TableName()`で`grades`を返す|

**各モデルに`TableName()`を定義する。** 型名に`Model`が付くため、Gorm規約「2. 複数形のテーブル名」の既定の命名規則では`prefecture_models`等となり、実際のテーブル名と一致しない。Gorm規約「2」のTabler（`TableName()`）でテーブル名を指定する。理由をモデル定義のそばに一言添える。

|行の型|フィールド|返す関数|
|-|-|-|
|`PrefectureRow`|`ID uint`・`Name string`|`FindAllPrefectures`|
|`AddressRow`|`ID uint`・`PostalCode string`・`City string`・`Town *string`・`PrefectureID *uint`|`FindAddressesByIDs`|
|`AddressWithPrefectureRow`|`AddressRow`と同じ項目（埋め込まずに並べる）・`PrefectureName *string`|`SearchAddresses`。`PrefectureName`は`LEFT JOIN`で都道府県が無い場合に`nil`|
|`HighSchoolRow`|`ID uint`・`Name string`・`PrefectureID uint`・`SchoolCode *string`・`CSVManaged bool`|`SearchHighSchools`・`FindHighSchoolsByIDs`|
|`GradeRow`|`ID uint`・`HighSchoolID uint`・`Year int`|`FindGradesByHighSchoolID`・`FindGradesByIDs`|

`created_at`・`updated_at`・`street_address`はモデルにも行の型にも持たせない。参照のみで、レスポンスにも公開操作の戻り値にも含めないためである（②「2. 設計方針」）。

カラム対応はGorm規約の既定命名規則（フィールド名のsnake_case）に従う。`PostalCode`→`postal_code`、`SchoolCode`→`school_code`、`HighSchoolID`→`high_school_id`等。

**`CSVManaged`は`gorm:"column:csv_managed"`でカラム名を明示する。** `highSchoolModel`と、読み込み先の`HighSchoolRow`の両方に付ける。連続大文字を含む略語であり、Gorm規約「0. 本プロジェクトでの採用方針」の「カラム名の例外（連続大文字・略語）」に従う。

**`addressModel`の`DeletedAt`は`*time.Time`とし、`gorm.DeletedAt`を使わない。** 本Contextは`addresses`に対する削除操作を持たない（②「3. Bounded Context」の「持たない責務」）。`gorm.DeletedAt`を使うと`Find`系が`deleted_at IS NULL`を自動付与し、論理削除済みも返すべき住所の属性の取得（`FindAddressesByIDs`）から行が落ちる（Gorm規約「0. 本プロジェクトでの採用方針」の「論理削除（ソフトデリート）」）。論理削除済みを除外する`SearchAddresses`は、条件を明示的に書く。

`prefectureModel`・`highSchoolModel`・`gradeModel`は`DeletedAt`を持たない。対象テーブルに列が存在しない。

NULL可のカラムはポインタとする。

|フィールド|型|理由|
|-|-|-|
|`Town`|`*string`|`addresses.town`がNULL可（①「6. データモデル」）|
|`PrefectureID`（住所）|`*uint`|`addresses.prefecture_id`がNULL可|
|`SchoolCode`|`*string`|`high_schools.school_code`がNULL可。一意制約があるが未設定を許す|

`PrefectureID`（高校）・`HighSchoolID`・`Year`は非ポインタとする。`high_schools.prefecture_id`・`grades.high_school_id`・`grades.year`が未設定を許さないためである。

### 検索語のエスケープ（`internal/shared/likeescape/likeescape.go`）

|関数|引数|戻り値|内容|
|-|-|-|-|
|`Escape`|`s string`|`string`|`\`・`%`・`_`の直前に`\`を付ける。前後の`%`は付けない|

Gorm規約「14. 部分一致検索のエスケープ」の規則どおりである。`\`を最初に処理し、後から付けた`\`を二重にエスケープしない。GORMに依存しない。前後の`%`は呼び出し側（検索関数）が付ける（Gorm規約「14」の例と同じ形）。

### テスト専用DB（`internal/shared/testdb/testdb.go`）

テストからのみimportする共通部品である（コーディング規約「26. テスト」の「テスト専用DBのテーブルとテストの独立性」）。package名は`testdb`。GORMとMySQLドライバに依存する。

|関数・定数|シグネチャ|内容|
|-|-|-|
|`Open`|`Open(t testing.TB) *gorm.DB`|環境変数`TEST_DATABASE_DSN`で接続する。DSNに`test`を含まない場合は`t.Fatalf`する（コーディング規約「26」の「テストによるデータ破壊の禁止」）。ロガーは`logger.Silent`。呼ぶたびに新しい接続を開き、`t.Cleanup`で閉じる|
|`Table`|`type Table string`|テーブルの識別子|
|`Prefectures`・`Addresses`・`HighSchools`・`Grades`|`Table`の定数|本書で定義を置く4テーブル|
|`CreateTables`|`CreateTables(t testing.TB, db *gorm.DB, tables ...Table)`|指定されたテーブルを`CREATE TABLE IF NOT EXISTS`で作る。外部キーの参照先（`addresses`・`high_schools`に対する`prefectures`、`grades`に対する`high_schools`）も含めて、参照先から順に作る。トランザクションの外で呼ぶ|
|`Begin`|`Begin(t testing.TB, db *gorm.DB) *gorm.DB`|トランザクションを開始して返す。`t.Cleanup`でロールバックする|
|`Insert`|`Insert(t testing.TB, tx *gorm.DB, table Table, values map[string]any) uint`|1行を挿入し、採番された`id`を返す。`values`に`created_at`・`updated_at`が無ければ現在時刻（UTC）を補う。失敗したら`t.Fatalf`する|
|`Unique`|`Unique(t testing.TB) string`|呼ぶたびに異なる8文字の16進文字列を返す（`crypto/rand`。コーディング規約「23. `crypto/rand`」）。一意制約のある列の値の接尾辞に使う|

テーブルの定義はRails側の`db/schema.rb`と同じにする（文字コード`utf8mb4`、照合順序`utf8mb4_0900_ai_ci`）。

|テーブル|列|インデックス・制約|
|-|-|-|
|`prefectures`|`id` bigint 自動採番・主キー、`name` varchar(255) NOT NULL、`created_at`・`updated_at` datetime(6) NOT NULL|`name`一意|
|`addresses`|`id`、`postal_code` varchar(8) NOT NULL、`city` varchar(50) NOT NULL、`town` varchar(50)、`street_address` varchar(100)、`deleted_at` datetime(6)、`created_at`・`updated_at`、`prefecture_id` bigint|`prefecture_id`のインデックス、`prefectures`への外部キー|
|`high_schools`|`id`、`name` varchar(50) NOT NULL、`created_at`・`updated_at`、`prefecture_id` bigint NOT NULL、`school_code` varchar(255)、`csv_managed` tinyint(1) NOT NULL 既定値0|`(name, prefecture_id)`一意、`prefecture_id`のインデックス、`school_code`一意、`prefectures`への外部キー|
|`grades`|`id`、`high_school_id` bigint NOT NULL、`year` int NOT NULL、`created_at`・`updated_at`|`(high_school_id, year)`一意、`high_school_id`のインデックス、`high_schools`への外部キー|

`created_at`・`updated_at`は本Contextのモデルに無い列だが、Railsのスキーマに合わせて作る。テストデータは`Insert`で作り、これらの列を補う。

## 外部連携実装

対象外。本Contextから外部サービス・キャッシュ・キューへ直接アクセスしない。マスタのキャッシュも設けない（②「20. DB設計方針」）。

## 他Contextへ渡す型（`application/dto.go`）

他Contextへ渡す型を`application/dto.go`に置き、ルートの`context.go`で型エイリアスにより再公開する（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節）。ルートに型を定義すると、`application/`がルートをimportし、ルートの`context.go`が`application/`をimportする循環になるためである。

|型|フィールド|渡す先|
|-|-|-|
|`HighSchoolRef`|`ID uint`・`Name string`・`PrefectureID uint`・`SchoolCode *string`・`CSVManaged bool`|`authentication`・`user`・`account-linking`・`teacher-management`・`announcement`・`admin-analytics`|
|`GradeRef`|`ID uint`・`HighSchoolID uint`・`Year int`・`DisplayName string`|`authentication`・`teacher-management`・`student-directory`・`student-import`・`school-class`・`learning-analytics`・`school-directory`・`announcement`・`teacher-dashboard`|
|`AddressRef`|`ID uint`・`PostalCode string`・`City string`・`Town *string`・`PrefectureID *uint`|`profile`|
|`AddressCandidate`|`ID uint`・`PostalCode string`・`City string`・`Town *string`・`Prefecture *PrefectureRef`|`admin-account-management`|
|`PrefectureRef`|`ID uint`・`Name string`|同（`AddressCandidate`に含まれる）|

`HighSchoolRef`に`SchoolCode`を含めるのは、`user`が生徒番号の発行に必要とするためである（ユーザー基盤機能②「10. master-dataの公開参照における学校コードの取得（決定済み）」）。本機能のエンドポイントのレスポンスには含めない（②「2. 設計方針」）。

`GradeRef`に`HighSchoolID`を含めるのは、呼び出し元が所属の判定を突き合わせで行うためである（②「3. Bounded Context」）。`school-directory`はこの項目を使わないが、型を呼び出し元ごとに分けない。

`GradeRef`に`DisplayName`を含めるのは、年次と名称の対応規則を本Contextに閉じ込めるためである（②「7. Value Object設計」）。

`AddressRef`・`AddressCandidate`のいずれにも`StreetAddress`を含めない。`profile`の住所IDの実在確認も、`admin-account-management`の住所候補の表示も必要としないためである。公開範囲を最小に保つ（②「2. 設計方針」）。

`AddressRef`と`AddressCandidate`を分けるのは、前者が都道府県の識別子までを返し、後者が名称を含む点が異なるためである。1つの型にまとめて名称を任意にすると、どの呼び出し元で名称が入るのかが型から読めなくなる。

いずれの型も`DeletedAt`を含めない。論理削除の状態を呼び出し元に判断させないためである。住所の属性の取得は論理削除済みも返す仕様であり、呼び出し元は区別せずに扱う。住所の候補検索は論理削除済みを返さない（②「11. Repository設計」）。

## 依存関係の組み立てと公開操作（`context.go`）

アーキテクチャ規約「14. 依存関係の組み立て（DI配線）」の「Context単位の組み立て関数」に従う。

|項目|内容|
|-|-|
|関数|`NewContext(db *gorm.DB, logger *slog.Logger) *Context`|
|struct|`Context`。フィールドは`svc *application.Service`（本書）。Handlerのフィールドは文書2で加える|
|組み立てる内容|`application.NewService(db)`で`Service`を生成して保持する（本書）。Handlerの生成は文書2で加える|
|公開するもの|他Contextへ公開する6つの操作（本書）と、公開する型の型エイリアス（本書）。ルート登録（`RegisterRoutes`）は文書2で加える|

`logger`は規約「14」の`NewContext(db, logger)`の形に合わせて受け取るが、本Contextはログを出さないため使わない。DBアクセスの失敗は検索関数で包んだエラーとして返し、ログは呼び出し元（エンドポイントではエラーハンドリングミドルウェア）が出す（「14. Error実装方針」）。

**他Contextへの依存を引数に取らない。** 本Contextが他Contextへ依存しないためである（②「3. Bounded Context」）。そのため`main.go`での組み立て順は、本Contextを参照する14のContextより**先**になる。

型エイリアスで再公開する型:

```go
type (
    HighSchoolRef    = application.HighSchoolRef
    GradeRef         = application.GradeRef
    AddressRef       = application.AddressRef
    AddressCandidate = application.AddressCandidate
    PrefectureRef    = application.PrefectureRef
)
```

公開する操作は`Context`のメソッドとして定める。

|メソッド|委譲先|
|-|-|
|`FindHighSchools(ctx context.Context, ids []uint) ([]HighSchoolRef, error)`|`c.svc.FindHighSchools`|
|`FindGrades(ctx context.Context, ids []uint) ([]GradeRef, error)`|`c.svc.FindGrades`|
|`FindGradesByHighSchoolID(ctx context.Context, highSchoolID uint) ([]GradeRef, error)`|`c.svc.FindGradesByHighSchoolID`|
|`FindGradeIDsByYear(ctx context.Context, year int) ([]uint, error)`|`c.svc.FindGradeIDsByYear`|
|`FindAddresses(ctx context.Context, ids []uint) ([]AddressRef, error)`|`c.svc.FindAddresses`|
|`SearchAddressCandidates(ctx context.Context, prefectureID uint, city, town string) ([]AddressCandidate, error)`|`c.svc.SearchAddressCandidates`|

いずれも委譲するだけである。業務ルールを持たない。認可も行わない。HTTPを経由せず他Contextから呼ばれ、どの対象を取得するかは呼び出し元が決めている（②「16. Authorization設計」）。

**`cmd/server/main.go`は本書では変更しない。** 本Contextの`NewContext`を`main.go`で組み立てる作業は、文書2が`RegisterRoutes`とあわせて行う（文書2「17. ②からの補足事項」8）。本書の時点では、本Contextを呼ぶContextもルートも存在せず、組み立てても使われないためである。組み立てる順序（呼び出し元の14のContextより先）は上記のとおりである。

---

# 9. Presentation層設計

Handler・Request / Response DTO・ルーティングは文書2で扱う。

本書が担当するPresentation層の実装はない。公開操作はHTTPを経由せず呼ばれるため、Presentation層を持たない。

---

# 10. API仕様

本書ではエンドポイントの一覧のみ示す。Request / Response・Errorケースの詳細は文書2に記載する。

|Method|Path|認証|担当文書|
|-|-|-|-|
|GET|`/api/v1/prefectures`|不要|2|
|GET|`/api/v1/addresses`|必要|2|
|GET|`/api/v1/high_schools`|不要|2|
|GET|`/api/v1/high_schools/:id/grades`|不要|2|

他Contextへ公開する6つの操作はHTTPエンドポイントを持たない。Goのパッケージとして直接呼ばれる（「8. Infrastructure層設計」）。

---

# 11. Transaction実装方針

トランザクションを開始しない。

- **Transaction開始箇所**: なし
- **Transaction終了箇所**: なし

②「14. Transaction設計」のとおり、本機能は1件のデータも作成・更新・削除せず、原子性を保証する対象が存在しない。アーキテクチャ規約「11. Transaction実装パターン（TransactionManager）」の`TransactionManager`を注入しない。`gormtx.RunInTx`も呼ばない。

**他Contextが開始したトランザクションの内側から呼ばれる場合がある。** 公開する6つの操作は他Contextから呼ばれるため、呼び出し元がトランザクションを開始している可能性がある。たとえば認証の登録処理が、高校・学年の実在確認とユーザーの作成を1つのトランザクションで行う（認証機能②「14. Transaction設計」）。

そのため検索関数は`gormtx.DBFromContext(ctx, db)`で接続を取得する。トランザクション中であればその接続を、そうでなければ通常の接続を使う（規約「11. Transaction実装パターン（TransactionManager）」の「呼び出し側トランザクションの引き継ぎ」）。`db.WithContext(ctx)`を直接使わない。

---

# 12. Validation実装方針

## Presentation

Request DTOでのチェック内容は文書2に記載する。

## 業務ルール検証

Transaction Script採用のため、`Service`のメソッド内のガード節で検証する（アーキテクチャ規約「3. 設計パターンごとの構造適用方針」）。本書が担当する関数のガード節は以下である。

|関数|ガード節|
|-|-|
|`FindHighSchools` / `FindGrades` / `FindAddresses`|識別子の集合が空の場合、検索を呼ばずに空スライスを返す|
|`displayNameOf`|年次が-1〜-8の場合は表の`8 + 年次`の位置の名称を、0〜7・-1〜-8のいずれでもない場合は「不明」を返す|

公開操作に入力検証を設けない。識別子の妥当性は呼び出し元が判断し、該当しない識別子は結果に含めないことで表す（②「17. Error設計」）。

**公開操作で認可を行わない。** 呼び出し元が操作者を特定しており、本Contextは渡された識別子の属性を返すだけである（②「16. Authorization設計」）。

---

# 13. Authorization実装方針

②「16. Authorization設計」を実装に落とし込む。

|層|処理|
|-|-|
|Middleware|**操作ごとに認証の要否が分かれる。** 住所検索のみ認証を要求し、都道府県一覧・高校検索・学年一覧は認証を通さない。いずれもロールによる制限を行わない。ルートのグループ分けで表現する（文書2「9. Presentation層設計」のRouting）|
|Handler|操作者を参照しない|
|`Service`のメソッド|判定しない。参照対象が操作者に依存しない|
|Domain|存在しない（Domain層を設けない）|

公開する6つの操作は認可を行わない。HTTPを経由せず他Contextから呼ばれ、どの対象を取得するかは呼び出し元が決めている。

**`SchoolCode`を公開操作が返すことについて**: 学校コードは生徒番号の発行に使われる値であり、本機能のエンドポイントのレスポンスには含めない。公開操作でのみ返す。呼び出し元が必要とするためであり、本Contextが公開の可否を判定するものではない（②「16. Authorization設計」）。エンドポイントのResponse DTOに含めないことで、HTTP経由で外部へ出ないようにする（文書2「9. Presentation層設計」）。

---

# 14. Error実装方針

## Domain Error → Application Errorへの変換方針

対象外。②「17. Error設計」のとおり、Domain ErrorもApplication Errorも存在しない。

## Application Error → HTTPレスポンスへの変換方針

本Contextが定義するApplication Errorはない。

|業務シナリオ|Error変数名／型|発生層|HTTP Status|
|-|-|-|-|
|住所検索で都道府県が未指定|Request DTOのバリデーションエラー（文書2）|Presentation|400|
|クエリ・パスパラメータが整数に変換できない|エラーにしない（Railsの整数変換で解釈できる値はその識別子で検索し、解釈できない値は0件。変換は文書2のPresentation層）|—|200|
|住所検索で未認証|認証ミドルウェアが返す|Middleware|401|
|DBアクセスの失敗|検索関数が`%w`で包んだエラー（`AppError`ではないためミドルウェアで500）|Infrastructure|500|
|該当する行がない|エラーにしない|-|200（空の配列）|

住所検索の必須条件違反が`422`ではなく`400`である点の根拠は②「17. Error設計」に記載のとおりである。規約「15. API規約（レスポンス形式・ページネーション・URL・クエリパラメータ）」が本機能をその例として挙げている。

`errors.go`を作成しない。センチネルエラーが1つも存在しない（「3. Domain層設計」）。

## Infrastructure Errorのハンドリング方針

検索関数は、GORMのエラーを`fmt.Errorf("<対象>の取得に失敗しました: %w", err)`（`SearchAddresses`・`SearchHighSchools`のように条件で絞り込む関数は「検索に失敗しました」）の形で包んで返す。GORMのエラーをそのまま上位層へ伝播させないためである（Gorm規約「9. エラーハンドリング」）。`%w`で包むため、呼び出し元は`errors.Is`で元のエラーを判定できる。

application層・公開操作は、検索関数が返したエラーをさらに包み直さず、そのまま返す。本Contextで意味づけし直す余地がないためである（②「17. Error設計」）。業務上の意味を持つエラーが無いため、`AppError`への変換もしない（アーキテクチャ規約「12. Error変換パターン（AppError）」のTransaction Script採用時の変換。`AppError`でないエラーはエラーハンドリングミドルウェアで500になる）。

**該当する行がないことをエラーにしない。** エンドポイントでも公開操作でも同じとする。公開操作では、識別子を渡しても該当しない行があり得るが、これを「存在しない」というエラーにせず、結果に含めないことで表す（②「17. Error設計」）。

公開操作が空の結果を返した場合の解釈は呼び出し元に委ねる。たとえば`school-directory`は高校の実在確認を自前の参照で行い、`authentication`は`FindHighSchools`の件数で実在を判断する。

---

# 15. GORM / DBクエリ設計

②「20. DB設計方針」のとおり、既存Rails DBを継続利用し、スキーマ変更は行わない。

## 利用するGORMモデルとテーブルの対応

|Goモデル|テーブル名|備考|
|-|-|-|
|`prefectureModel`|`prefectures`|`TableName()`でテーブル名を指定する（型名に`Model`が付き、既定の命名規則では一致しないため。Gorm規約「2. 複数形のテーブル名」）|
|`addressModel`|`addresses`|同|
|`highSchoolModel`|`high_schools`|同|
|`gradeModel`|`grades`|同|

詳細は「8. Infrastructure層設計」のGORMモデルに記載する。要点を再掲する。

- `addressModel.DeletedAt`は`*time.Time`とし、`gorm.DeletedAt`を使わない（自動付与を避ける）
- 他の3モデルは`DeletedAt`を持たない（列が存在しない）
- `highSchoolModel.CSVManaged`・`HighSchoolRow.CSVManaged`は`gorm:"column:csv_managed"`でカラム名を明示する
- 4つのモデルはいずれも`TableName()`でテーブル名を指定する
- NULL可のカラムはポインタとする

## 主要クエリの条件・ソート・ページネーション方針

- **`deleted_at`を条件に含めるのは`SearchAddresses`のみ**（`deleted_at IS NULL`）。`FindAddressesByIDs`は含めない。他のテーブルは列を持たない（②「11. Repository設計」の「公開操作における論理削除の扱い」）
- `FindAllPrefectures`: 条件・並び替え・ページネーションなし
- `SearchAddresses`: `prefecture_id`で絞り、`deleted_at IS NULL`を加え、`city`・`town`を部分一致で加える。`prefectures`と`LEFT JOIN`。並び替え・ページネーションなし
- `FindAddressesByIDs`: `id IN (...)`。結合しない
- `SearchHighSchools`: `prefecture_id`を**常に**条件に加える（`nil`なら`IS NULL`）。`keyword`を部分一致で加える。`name`昇順、`LIMIT`で件数を制限
- `FindHighSchoolsByIDs`: `id IN (...)`
- `FindGradesByHighSchoolID`: `high_school_id`で絞る。`year`昇順を付ける
- `FindGradesByIDs`: `id IN (...)`
- `FindGradeIDsByYear`: `year`で絞り、`id`のみを`Pluck`相当で取得
- 部分一致の検索語は、`likeescape.Escape`でエスケープしてから渡す。空文字・空白のみの検索語は絞り込みに使わない（「8. Infrastructure層設計」）
- GORMのエラーは`%w`で包んで返す（Gorm規約「9. エラーハンドリング」）
- 各関数は`gormtx.DBFromContext`で接続を取得する（「11. Transaction実装方針」）

インデックスについて: 部分一致の検索（`addresses.city`・`addresses.town`・`high_schools.name`）は前後にワイルドカードを置くためB-treeインデックスを利用できない。②「20. DB設計方針」のとおり、全文検索インデックスの導入は検索の挙動が変わるため本移行の範囲としない。走査範囲は、住所検索が都道府県で必ず絞られること、高校検索が20件に制限されることで限定される。

## 既存Schemaへの変更

②「20. DB設計方針」のとおり、変更なし。

---

# 16. テストケース設計

区分は②が採用した設計パターンに応じて読み替える（③自動生成プロンプト「16. テストケース設計」）。

いずれのテストもテスト専用DBを使い、コーディング規約「26. テスト」の「Transaction Scriptの関数のテスト」「テスト専用DBのテーブルとテストの独立性」に従う。

- Transaction Scriptの関数はRepository Interfaceを持たないため、検索をモックに差し替えない
- 接続は`testdb.Open`、テーブルは`testdb.CreateTables`（トランザクションの前）、データは`testdb.Begin`で開始したトランザクションの中で`testdb.Insert`により作る。検索関数・`Service`にはそのトランザクションを渡す。テストの終了時にロールバックされる
- 都道府県名・高校名・学校コードには`testdb.Unique`の接尾辞を付ける（一意制約）
- 全件を返す`FindAllPrefectures`、学校で絞らない`FindGradeIDsByYear`は、自分が作った行が含まれること（と、含まれるべきでない自分の行が含まれないこと）で確かめる。他のテストの行が見えるためである
- 「クエリを発行しないこと」は、`testdb.Open`で開いた専用の接続にGORMのコールバックを登録して発行クエリを数え、0件であることで確かめる
- 「DBアクセスが失敗した場合」は、専用の接続の`sql.DB`を閉じて`Service`に渡して起こす。期待するエラーは、同じ閉じた接続に直接クエリを発行して得る

## Domain Test

対象外（Transaction Script採用のため）。

## Application関数 Test

本書が担当する表示名の変換と公開操作（`Service`のメソッド）を対象とする。

|対象|テストケース|
|-|-|
|`displayNameOf`|年次0〜7がそれぞれ「中３生」「高１生」「高２生」「高３生」「高卒生」「新高１生」「新高２生」「新高３生」になること|
||年次-1が「新高３生」、-8が「中３生」になること（表を末尾から数えた名称）|
||年次8・-9で「不明」になること|
|`FindHighSchools`|識別子の集合に一致する高校の属性が返ること|
||`SchoolCode`が含まれること、未設定の高校で`nil`になること|
||該当しない識別子が結果に含まれないこと（エラーにしないこと）|
||空の集合でクエリを発行せずに空スライスを返すこと|
||DBアクセスが失敗した場合にエラーを返すこと|
|`FindGrades`|識別子の集合に一致する学年の属性が返ること|
||`DisplayName`が年次から導出されること|
||`HighSchoolID`が含まれること|
||該当しない識別子が結果に含まれないこと|
||空の集合でクエリを発行せずに空スライスを返すこと|
||DBアクセスが失敗した場合にエラーを返すこと|
|`FindGradesByHighSchoolID`|**年次の昇順で返ること**|
||`DisplayName`が付くこと|
||存在しない高校の識別子で空スライスを返すこと（エラーにしないこと）|
||DBアクセスが失敗した場合にエラーを返すこと|
|`FindGradeIDsByYear`|指定された年次の学年の識別子が返ること|
||**学校をまたいで同じ年次の学年がすべて返ること**|
||該当がないとき空スライスを返すこと|
|`FindAddresses`|識別子の集合に一致する住所の属性が返ること|
||**論理削除済みの住所も返ること**|
||`PrefectureID`が未設定の住所で`nil`になること|
||空の集合でクエリを発行せずに空スライスを返すこと|
||DBアクセスが失敗した場合にエラーを返すこと|
|`SearchAddressCandidates`|都道府県・市区町村・町域で絞り込まれた住所が返ること|
||都道府県の名称が`Prefecture`に入ること|
||**論理削除済みの住所が返らないこと**|
||`city`・`town`が空文字・空白のみ（全角スペースを含む）のとき絞り込まれないこと|
||`prefectureID`が`0`でもエラーにせず、0件を返すこと（必須チェックを行わないこと）|
||0件のとき空スライス（`nil`ではない）を返すこと|
||DBアクセスが失敗した場合にエラーを返すこと|
|`Context`（`context.go`）|`NewContext`で組み立てた`Context`から6つの公開操作を呼び、`Service`のメソッドと同じ結果が返ること（`context_test.go`）|

`StreetAddress`を返さないことは、型（`AddressRef`・`AddressCandidate`）にフィールドが無いことで保証されるため、テストケースにしない。

## Repository Test

本Contextが所有するテーブルへの検索（`infrastructure`の関数）のテストである。

|対象|テストケース|
|-|-|
|`FindAllPrefectures`|全件が返ること|
|`SearchAddresses`|都道府県で絞られること|
||`city`が**部分一致**であること（前方一致でないこと）|
||`town`が部分一致であること|
||`city`・`town`が同時に効くこと|
||空文字・空白のみ（半角・全角スペース）の`city`・`town`で絞り込まれないこと|
||前後に空白を含む検索語は、空白を除かずにそのまま部分一致に使われること|
||**論理削除済みの住所が返らないこと**|
||都道府県名が取得できること|
||該当なしのとき空のスライスが返ること|
||検索語に`%`・`_`・`\`が含まれてもパターンとして解釈されず、文字どおりに検索されること|
|`FindAddressesByIDs`|`id IN`で絞られること、**論理削除済みも返ること**|
|`SearchHighSchools`|都道府県で絞られること|
||**`prefectureID`が`nil`のとき0件になること**（`prefecture_id IS NULL`として適用されること）|
||`keyword`が部分一致であること|
||空文字・空白のみ（半角・全角スペース）の`keyword`で絞り込まれないこと|
||`name`昇順で返ること|
||**`limit`を超える件数が返らないこと**（21件登録して20件が返ること）|
||検索語に`%`・`_`・`\`が含まれてもパターンとして解釈されず、文字どおりに検索されること|
|`FindHighSchoolsByIDs`|`id IN`で絞られること、`school_code`・`csv_managed`が取得できること|
|`FindGradesByHighSchoolID`|`high_school_id`で絞られること|
||`year`昇順になること|
||他の高校の学年が含まれないこと|
||存在しない高校の識別子で空になること|
|`FindGradesByIDs`|`id IN`で絞られること|
|`FindGradeIDsByYear`|`year`で絞られること、**学校をまたいで返ること**|
|検索関数8つ（`FindAllPrefectures`・`SearchAddresses`・`FindAddressesByIDs`・`SearchHighSchools`・`FindHighSchoolsByIDs`・`FindGradesByHighSchoolID`・`FindGradesByIDs`・`FindGradeIDsByYear`）|DBアクセスが失敗した場合に、結果を返さず、元のエラーを`%w`で包んだエラーを返すこと（接続を閉じたDBを渡す。`errors.Is`で元のエラーと一致し、かつ元のエラーそのものではないこと）|
|`FindAllPrefectures`・`SearchHighSchools`|呼び出し側が`gormtx.RunInTx`で開始したトランザクションの内側から呼ばれたとき、同じトランザクションの未コミットの行が結果に含まれること（他の検索関数は`context_test.go`のIntegration Testで確かめる）|
|`likeescape.Escape`|`%`・`_`・`\`の直前に`\`が付くこと（`50%`→`50\%`、`a_b`→`a\_b`、`a\b`→`a\\b`）|
||エスケープ対象の文字を含まない文字列はそのまま返ること、空文字は空文字を返すこと|
||前後に`%`を付けないこと|
|`testdb`|`CreateTables`を2回呼んでもエラーにならないこと|
||`CreateTables`で作った`high_schools`が`csv_managed`・`school_code`の列と一意制約を持つこと（Railsのスキーマと同じ定義であること）|
||`Grades`だけを指定しても、参照先の`prefectures`・`high_schools`が作られること|
||`Begin`で開始したトランザクションで`Insert`した行が、テスト（サブテスト）の終了後に残らないこと|
||`Insert`が採番された`id`を返し、`created_at`・`updated_at`を補うこと|
||`Unique`が呼ぶたびに異なる値を返すこと|

## Handler Test

文書2に記載する。

## Integration Test

本書では公開操作に関するものを挙げる（`internal/masterdata/context_test.go`）。エンドポイントに関するものは文書2に記載する。`Context`の委譲のテストは`context.go`の単体テストとして「Application関数 Test」に置き、本節にはトランザクションをまたぐ2件を置く。

|対象|テストケース|
|-|-|
|公開操作|**`gormtx.RunInTx`で開始したトランザクションの内側から呼んだとき、同じ接続を使うこと**（トランザクション内で作成した未コミットの高校・学年・住所が、公開操作の結果に含まれること）|
|公開操作|トランザクションをロールバックした後は、上の行が公開操作の結果に含まれないこと|

公開操作がトランザクションの内側で動作することは、認証の登録処理のように実在確認と書き込みを同一トランザクションで行う経路で必要になる（②「14. Transaction設計」）。呼び出し元のContextは本書の実装時点で存在しないため、本Contextだけでトランザクションを開始して確かめる。

呼び出し元ごとの確認（`authentication`・`user`・`profile`・`admin-account-management`・`learning-analytics`・`school-directory`等から呼ばれて正しい結果を返すこと、`/api/v1/addresses`と`/api/v1/admin/addresses`が同じ結果を返すこと）は、各呼び出し元の機能のIntegration Testで行う。

---

# 17. ②からの補足事項

## 1. 部分一致の検索語をエスケープする

- 判断した内容: `city`・`town`・`keyword`の値に含まれるワイルドカード文字（`%`・`_`）とエスケープ文字を、`likeescape.Escape`でエスケープしてから`LIKE`のパターンへ渡す。関数は`internal/shared/likeescape/`に置き、本書で作成する
- 判断理由: Rails現行も`sanitize_sql_like`でエスケープしており（①「5. API / 処理詳細」`Api::V1::AddressesController#index`・`Api::V1::HighSchoolsController#index`）、利用者が`%`を含む語を入力しても入力どおりの結果になる。Goでも同じ結果にする。関数の置き場所はGorm規約「14. 部分一致検索のエスケープ」とアーキテクチャ規約「4. Bounded Context構成」の「ルート構成」が定めている。本Contextが最初の利用者であるため本書で作成する
- 推測かどうか: 推測ではない。①の記述と規約に根拠がある。②は検索語に制限を設けないとしており、エスケープはその実装手段として矛盾しない（②「15. Validation設計」）

## 2. 学年の検索は常に年次の昇順で取得する

- 判断した内容: `FindGradesByHighSchoolID`（`infrastructure`）は並び順を切り替える引数を持たず、常に`year`昇順で返す
- 判断理由: Rails現行の`Api::V1::GradesController#index`が`order(:year)`を付けており、公開操作（`FindGradesByHighSchoolID`）も年次の昇順である（②「19. API仕様」）。エンドポイントと公開操作で並び順が同じであるため、切り替えは不要である
- 推測かどうか: 推測ではない。①②の内容を実装手段に落としたものである

## 3. 公開操作を`Service`のメソッドとし、`Context`は委譲する

- 判断した内容: 6つの公開操作とエンドポイントの操作を、`application/service.go`の`Service`（`*gorm.DB`を保持する）のメソッドとして実装する。ルートの`Context`は`Service`を保持し、公開操作を委譲するメソッドを持つ。他Contextへ渡す型は`application/dto.go`に置き、`context.go`で型エイリアスにより再公開する
- 判断理由: アーキテクチャ規約「3. 設計パターンごとの構造適用方針」Transaction Script節が、`application/`の関数が`*gorm.DB`を必要とする場合の構成としてこの形を定めている。型をルートに置くと、`application/`とルートの間でimportが循環する
- 推測かどうか: 推測ではない。規約の適用である

## 4. 本Contextがインターフェースを1つも定義しない

- 判断した内容: 他Contextへの依存のインターフェースも、テスト用のインターフェースも定義しない。`dependency.go`を作成しない
- 判断理由: 本Contextから他Contextへの依存が存在しないため、依存を差し替えるためのインターフェースが必要にならない（②「3. Bounded Context」）。コーディング規約「7. インターフェース」は「インターフェースは利用するパッケージ側で定義する」と定めており、本Contextを利用する側が自身の`dependency.go`に定義する。テストは実DBで行う（コーディング規約「26. テスト」の「Transaction Scriptの関数のテスト」）
- 推測かどうか: 推測ではない。規約の適用である

## 5. `StreetAddress`を公開操作の戻り値に含めない

- 判断した内容: `AddressRef`・`AddressCandidate`のいずれにも番地（`street_address`）を含めない
- 判断理由: 呼び出し元（`profile`の住所IDの実在確認、`admin-account-management`の住所候補の表示）がいずれも必要としない。②「2. 設計方針」の「公開範囲を絞る」に従い、他の②が実際に必要としている項目に限る
- 推測かどうか: **②からの補足**。②「11. Repository設計」は住所の属性として「識別子・郵便番号・市区町村・町域・所属都道府県の識別子」を挙げており、番地を含めていない。管理者管理者ユーザー機能②「12. UseCase設計」も住所候補の出力を「id・郵便番号・市区町村・町域・都道府県名」としている。本書はそれに従う

## 6. `AddressRef`と`AddressCandidate`を分ける

- 判断した内容: 住所の属性の取得と住所の候補検索で、戻り値の型を分ける。前者は都道府県の識別子まで、後者は都道府県の名称を含む
- 判断理由: `profile`の実在確認は都道府県名を必要とせず、`admin-account-management`の候補表示は必要とする（②「11. Repository設計」）。1つの型にまとめて名称を任意にすると、どの呼び出し元で名称が入るのかが型から読めなくなる。公開範囲を最小に保つ方針（②「2. 設計方針」）とも合う
- 推測かどうか: **②からの補足**。②は2つの公開操作が返す内容を分けて記載しているが、型を分けるかまでは定めていない

## 7. 住所の候補検索で都道府県の必須チェックを行わない

- 判断した内容: `SearchAddressCandidates`が`prefectureID`を`uint`（非ポインタ）で受け取り、未指定であることの検証を行わない
- 判断理由: `400`と文言（「都道府県は必須です。」）は、エンドポイントを持つ側の入力の前提確認であり、`/api/v1/admin/addresses`では呼び出し元（`admin-account-management`）が持つ（②「24. 採用しなかった設計」の「重複への対処」、管理者管理者ユーザー機能②「15. Validation設計」）。同機能③も`400`を返す設計である（管理者管理者ユーザー機能③「10. API仕様」）
- 推測かどうか: 推測ではない。②「24」に従う

## 8. 表示名の変換を非公開関数とする

- 判断した内容: `displayNameOf`を本Contextの外から呼べない形にする
- 判断理由: 公開操作が返す型に表示名を含めるため、外部から年次だけを渡して変換させる必要がない。公開すると、呼び出し元が学年を自前で保持して後から変換する使い方が可能になり、規則の適用箇所が広がる（②「3. Bounded Context」の「持たない責務」）
- 推測かどうか: 推測ではない。②の責務分担に従う

## 9. 高校の作成時の学校コードの発行を実装しない

- 判断した内容: Rails現行の`HighSchool#generate_school_code`（作成前に学校コードを自動発行する処理）を移行対象に含めない
- 判断理由: 高校の作成経路がAPIとして存在しない（①「5. API / 処理詳細」の「提供されていない操作」）。移行対象の振る舞いがない。②「23. Railsとの責務対応」も移行対象外としている
- 推測かどうか: 推測ではない。①②に従う。マスタの管理画面が必要になった時点で、②「24. 採用しなかった設計」の「マスタの更新操作を本Contextに設ける」の判断から見直す

## 10. GORMモデルと、検索が返す行の型を分ける

- 判断した内容: GORMモデル（`prefectureModel`等）は非公開とし、検索関数は公開の行の型（`PrefectureRow`等）を返す
- 判断理由: `application`は別packageであり、`infrastructure`の非公開の型を名前で扱えない。そのため検索が返す型は公開名にする必要がある。モデルはテーブルとの対応（`TableName()`・`DeletedAt`等の検索条件に使う列）、行の型は`application`へ返す項目、と役割を分け、返す項目にない列（`DeletedAt`）を`application`へ渡さない
- 推測かどうか: **②からの補足**。②は検索が返す項目を定めているが、Goの型の分け方までは定めていない
