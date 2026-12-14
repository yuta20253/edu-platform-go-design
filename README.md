# edu-platform-go-design（更新停止）

edu-platform の Rails から Go への移行設計（①Rails現行仕様書・②Go移行・設計仕様書・③Go実装仕様書・規約・作成プロンプト）を保管していたリポジトリ。

**2026-12-09 に移行し、以後は更新しない。** ここにある内容は、移行した時点（コミット `3fad99e`）のもの。

- 最新の設計書・規約・作成プロンプトと、実装の工程記録は、非公開の `projects_kanri` の `data/docs/go-migration/` にある。
- edu-platform からは `kanri doc list` / `kanri doc show` で読み、`kanri doc save` で書く。
- 設計書は edu-platform の `/spec-rails` `/spec-design` `/spec-impl`、実装は `/go` で行う（旧 `/spec:*` `/impl:*` の後継）。

このリポジトリの仕様書・規約・`.claude/commands/` を直しても、移行先には反映されない。変更は移行先に対して行う。
