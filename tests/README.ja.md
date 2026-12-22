# 仕様の自動検査

このディレクトリは、現行仕様そのものを検査するものだけを持つ。

- [registry_v1/](registry_v1/README.ja.md): `registry/oep-v1.toml`、生成物、番号の規則の整合
- [vectors/](vectors/README.ja.md): 規範の規則から計算した共有 wire ベクタと、その自己整合
- `test_docs.py`: どの日本語の文書にも英語の文書があり、その冒頭が日本語版へのリンクと正式リリースまでの正の示しであること、ローカル文書リンク

```sh
cd tests
uv run pytest
```

probe / host の実装試験、実機試験、過去の設計候補の比較はここに置かず、それぞれを所有する実装リポジトリで行う。
