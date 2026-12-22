# Open Embedded Probe Specification

[English](README.md)

Open Embedded Probe（OEP）は、組み込み開発用の probe（デバッガ、ロジックアナライザ、治具）が機能を共通の意味で公開し、異なる probe と host を組み合わせて使うためのプロトコルである。target 固有の知識は host が持つ。

## 状態と言語

OEP v1 は、適合の試験を持つ `oep-client-python` の 1.0.0 が最初の正式な版になる。仕様は変わっていき、互換性は保証しない。
1.0.0 より前は、revision を変えずに非互換な変更が入る。このリポジトリには版の番号もタグも付けない。実装は、対応する仕様の Git commit を明記する。

日本語の文書（`.ja.md`）と英語の文書（`.md`）を同時に保守する。1.0.0 からは英語が規範、日本語が対訳で、それより前は日本語が正である
（[版と変更](docs/versioning.ja.md) §2）。

## 仕様の正

- [OEP core](docs/oep-core.ja.md) と [transport](docs/oep-transports.ja.md)
- [標準インターフェース](interfaces/README.ja.md)
- wire 上の数値を定める [registry/oep-v1.toml](registry/oep-v1.toml)

wire 上の数値は registry が唯一の定義である。文書と registry が食い違う場合は仕様の欠陥として文書を正し、両方を同じ変更で一致させる。生成物 `generated/oep-v1/` は registry から作るため編集しない。

## 読む順番

1. [目的と範囲](docs/project-concept.ja.md)
2. [はじめに](docs/getting-started.ja.md)
3. [OEP core](docs/oep-core.ja.md)、[transport](docs/oep-transports.ja.md)、必要な[インターフェース](interfaces/README.ja.md)
4. [適合要件](docs/conformance.ja.md)

実装時は [host 開発ガイド](docs/host-development-guide.ja.md) または [probe 開発ガイド](docs/probe-development-guide.ja.md) も参照する。用語、セキュリティ、互換性の方針はそれぞれ [用語集](docs/glossary.ja.md)、[安全とセキュリティ](docs/security.ja.md)、[版と変更](docs/versioning.ja.md) にまとめた。レビューの入口は [レビューガイド](docs/review-guide.ja.md) である。

## ディレクトリ構成

各ディレクトリ直下の `README.ja.md` に、内容と更新方法をまとめている。

| ディレクトリ | 内容 |
|---|---|
| [docs/](docs/README.ja.md) | core・transport の規範、適合要件、開発ガイド、保守方針 |
| [interfaces/](interfaces/README.ja.md) | 標準インターフェースと、それらが使う共通部品・framing の規範 |
| [registry/](registry/README.ja.md) | wire 上の番号と定数の定義 |
| [generated/](generated/README.ja.md) | registry から生成した言語別の定数 |
| [generated/oep-v1/](generated/oep-v1/README.ja.md) | OEP v1 の C、C++、Python、JavaScript 用生成物 |
| [tools/](tools/README.ja.md) | registry の定数と共有テストベクタの生成・整合検査 |
| [tests/](tests/README.ja.md) | 仕様、registry、生成物、文書の自動検査 |
| [tests/registry_v1/](tests/registry_v1/README.ja.md) | v1 の番号規則と生成物の検査 |
| [tests/vectors/](tests/vectors/README.ja.md) | 実装間で共有する wire ベクタと、その自己整合検査 |

ルートには、この案内、[貢献手順](CONTRIBUTING.ja.md)、[変更一覧](CHANGELOG.md)、[ライセンス](LICENSE)を置く。

## リポジトリの境界

[リポジトリ間の責務](docs/repository-boundaries.ja.md)を正とする。要点は次のとおり。

- `oep-spec`: プロトコル、registry、生成物、共有テストベクタ、適合要件
- `oep-probe-arduino`: probe 実装、platform 固有の制約、firmware のビルドと試験
- `oep-client-python`: host 実装、API、CLI、適合の試験、実装試験
- `oep-client-js`: プローブの作成・設定・保守をする Web ページと、それが使う JavaScript の host のコード
- `wireskein` / `wireskein-web` / `pytest-embedded-wireskein`: OEP を利用するアプリケーションと、それぞれのデータ形式・運用

実装固有の手順、実機測定、製品の制約、調査ログ、適用済み提案、レビュー回答はこのリポジトリに複製しない。最終的な規則と、将来変更しにくい判断に必要な理由だけを現行文書へ残す。過去の経緯は Git 履歴で確認できる。

## 検証

```sh
python3 tools/oepgen1.py --check
python3 tools/oepvectors1.py --check
cd tests && uv run pytest
```

共有ベクタは `tests/vectors/` にある。各実装はこれを取り込み、自身のリポジトリで unit test と結合試験を持つ。

## 貢献

仕様変更、registry の追加、第三者インターフェース、errata の扱いは [CONTRIBUTING.ja.md](CONTRIBUTING.ja.md) を参照する。

仕様、registry、生成物は [MIT License](LICENSE) で公開する。このライセンスはプロジェクトの USB VID:PID の使用許可を含まない。VID:PID の利用条件は、それを管理する probe 実装リポジトリで定める。
