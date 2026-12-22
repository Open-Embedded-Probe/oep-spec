# OEP の版と変更

状態: **ガイド**（規範ではない）。仕様の版の指し方と、変えるときの決まりをまとめる。規則そのものは [OEP core](oep-core.ja.md)（core §2.3、§2.5、§2.8、§7.1、§12）と、core と `registry/oep-v1.toml`
の冒頭にあり、このページと食い違えばそちらが正しい。

## 1. 版を持つもの

| もの | 運ぶ所 | 変わるとき |
|---|---|---|
| **プロトコルの revision** | confirm の revision（u8。v1 = 1）。経路ごとに取り決める（core §7.1） | core の形や既存の契約を壊す振る舞いが変わるとき（core §2.8）。confirm そのもの、その magic、64 byte の決まりは変わらない |
| **インターフェースの revision** | list の fn ごとの revision（u8）と、registry のインターフェースごとの `revision` | 固定部分、必須機能、状態遷移、資源寿命など、既存の契約を壊すとき（core §2.8） |
| **インターフェースの名前** | list | インターフェースの意味が変わるとき（名前が違えば別のインターフェース） |
| **registry の schema** | `[registry] schema`（1） | registry のファイルの形が変わるとき（線の上ではない） |
| **REGISTRY_HASH** | 生成したファイル | registry のどこかの byte が変わるとき。生成したコードが registry と合うかを示すだけで、線の上の互換については何も言わない |
| **仕様の本文** | このリポジトリの commit（§6） | 規範の文か registry が変わるとき |

## 2. 1.0.0 と仕様の変更

**仕様は変わっていく。互換性は保証しない。** 互換性を崩す更新もある。

「OEP 1.0.0 に準拠」とは、適合の試験を持つ `oep-client-python` の 1.0.0 が対応する仕様の commit（`tests/vectors/SPEC_COMMIT`）に合うことを言う。
後の版でも同じように、その版の `oep-client-python` が対応する commit を指す。

- **1.0.0 より前**: 互換性を崩す変更も、**どの revision も上げずに** 入る。revision 1 だけでは互換性を判定できず、違う commit から作った
  2 つの実装が、どちらも revision 1 と言いながらつながらないことがある。だから実装は、合わせた commit を明記する。削除した番号は再利用してよい。
- **1.0.0 から**: 互換性を崩す変更は revision を上げて入れる（§3）。

版どうしの移行の手順は仕様に残さない。

本体には必須の操作・宣言・状態表をできるだけ足さず、機能は任意のインターフェースで定義する。

**文書の言語**: どの日本語の文書（`.ja.md`）にも、同じ名前から `.ja` を除いた英語の文書（`.md`）を置き、同時に保守する（片方を変えたら、同じ変更で
もう片方も変える）。1.0.0 からは英語を規範、日本語を対訳とする。それより前は日本語が正で、英語の文書は冒頭でそう示す。

## 3. 互換性を崩す変更

次のものが変わると、古い host と新しい probe（またはその逆）がつながらないか、意味を取り違えることがある。変えるときは revision を上げ、
相手が違いに気づけるようにする（core §2.8）。

- フレームの形: COBS + CRC-16、`length(u16)`、HID の report、見出しの順と長さ、confirm の前の 64 byte（core §3）;
- メッセージの形: 要求 / 応答 / 出来事 / データの固定部分、TLV の形と critical の規則、断りの理由、outcome、断り方の順（core §2、§4）;
- 名前が `oep.` で始まるインターフェースの payload: op の表、固定部分、TLV の tag、出来事、status、資源の寿命（`interfaces/oep-if-*.ja.md`）;
- `registry/oep-v1.toml` の数: op、tag、reason、status、enum、`timing`、`limits`、`usb`、インターフェースの名前。

インターフェースの変更ならその revision を、core の形や振る舞いの変更ならプロトコルの revision を上げる。任意のものを必須にする変更も同じに扱う。

ガイドとその中の参考の数字、仕様が probe に選び方を任せる所での仮想ベンチの動き、参照の firmware の値（max_op_ms、線の時間と回数）、各実装の
方針と宣言する値は、revision に関わらない。

### 3.1 今の形の理由と、広げる所

今の境界を選んだ理由と、機能を足すときの行き先を示す。固有操作の規則と理由は各インターフェースに置く。

| 境界 | 理由 | 拡張先 |
|---|---|---|
| 1つのロックと再送順序状態 | 所有者と資源の寿命を小さく保つ | 複数hostの共有はbroker。独立した複数sessionはプロトコルの新revision |
| boot内で固定のlist/describe | cacheとページングの一貫性を保つ | 接続や空き容量は状態照会op。公開機能集合の変更は再起動 |
| 固定部分と配列要素の形を伸ばさない | revisionから長さと意味を確定できる | 任意TLV、要素index付きTLV、または新revision |
| op/tagなどの有限の番号空間 | 名前ごとに小さいparserで扱える | 所有者による任意の追加、別名のインターフェース |
| confirm前の64byteと経路ごとのframe | 能力を知る前にも発見できる | 必要な機能は大きいmax_frameを使う。分割可能な新しい一覧は専用照会op |
| 認証・firmware更新の方式をコアへ必須化しない | 製品固有の状態を最小実装へ課さない | 認証済み経路、任意の方針拒否、専用インターフェース |

## 4. revision を変えずに足せるもの

次のものは、互換性を崩さずに足せる（core §12.1）。足しても、どの revision も変わらない。それを知らない host や probe は動き続ける（core §2.8）:

| 道 | 決まり |
|---|---|
| 任意の要求 / 応答 / 出来事の TLV | op の文脈の新しい tag。host は知らない非 critical の tag を読み飛ばし、probe は知らない critical の tag を unsupported で断る（core §2.2、§2.3） |
| 任意の op と出来事 | インターフェースの op 0x10〜0xFF、出来事の kind 0x01〜0x7F。あるかどうかは describe で宣言する（core §2.5、§2.8） |
| 新しい enum の値と予約の bit | 要求では: 定義が使っていなかった値は、それを知らない probe が unsupported で断る（core §2.5、§4.3）。応答、出来事、データでは: どのフィールドのあるなし、長さ、位置もその値に依らず、core §2.4 の知らない値の扱いが安全で、意味がその値に依るフィールドはどれも、その値を知らない読み手が無視するか生のまま見せるときだけ足せる（core §2.5）。そうでなければ新しい TLV、revision、インターフェース |
| インターフェースの断りの理由、unavailableのcauseとstatusの値 | 0x40〜0x7F（core §2.5、common §3） |
| describe の tag | 共通 0x01〜0x3F、インターフェース 0x40〜0x7E。どの固定の形とも同じく、describe の値は延ばさない（core §2.3、§7.4） |
| 名前つきの拡張 TLV | どの文脈でも tag 0x7F、`name_len、name、data`。ほかの者も自分の逆 DNS の名前で足せる。番号は取らない（core §2.2、§12 規則 7） |
| 名前の並び | コンソールの方式、ネットワークの口。標準の名前は registry、ほかの者は逆 DNS の名前。番号は probe の並びの位置（core §7.7） |
| 設定の項目と線の名前 | 本体と `oep.` のインターフェースの新しい項目（registry の settings。名前の意味と形は変えない、core §13.1）。ほかの者は自分の名前のインターフェースに項目を置く。標準の線の名前はregistryとhostガイド §5.3に（hostの慣行） |
| 新しいインターフェース | `oep.` の名前はこのリポジトリを通して。逆 DNS の名前は誰でも登録なしに（core §12） |
| 新しい共通操作 | coreが未割当の0x03〜0x0Fへ割り当て、対応するfnがopsで宣言する（core §12.1） |
| 新しい経路 | フレームの方式と一緒に新しい transport の kind を（transports §1） |

インターフェースの revision を上げる probe は、できれば古い revision も別の fn で出し続ける（core §2.8）。古い host が動き続けるように。

## 5. registry の番号

- 1.0.0 から後に外した値は retired として残し、同じ revision の中では別の意味に使わない。
- 生成した識別子はキーから作るので、キーの名前を変えると、それを使うコードの直しが要る。変えたときは CHANGELOG に書く。
- 何かを試すときは、自分の逆 DNS の名前のインターフェースを使う（core §12）。
- 新しい表の種類や、インターフェースや op の新しいキーは、pull request による registry の変更（CONTRIBUTING）。

## 6. 仕様の版と適合の試験

- このリポジトリにはリリースの版もタグも付けない。仕様の版は **commit** で指す。
- **OEP v1 への適合の基準は、`oep-client-python` の適合の試験である**
  （[試験の入口](https://github.com/Open-Embedded-Probe/oep-client-python/blob/main/docs/conformance-checks.ja.md)）。
  [規則ごとの対応表](https://github.com/Open-Embedded-Probe/oep-client-python/blob/main/docs/trace/README.ja.md) が、規範の規則 1 つずつに、
  それを確かめる試験か、試験できない理由を結び付ける。試験は、見直した仕様の本文をハッシュで固定する。
- 期待値は仕様の条項から作り、実装の振る舞いからは作らない。仕様の規則を変えるときは、試験も一緒に変える。
- 文書と試験が食い違ったら、試験を正とし、文書を直す。試験の無い規則は、文書が正である。
- 試験の成功が示すのは、実行した項目だけである（[適合](conformance.ja.md)）。
- 実装が対応する commit は、`python3 tools/oepgen1.py --check` と `python3 tools/oepvectors1.py --check` が通り、
  `cd tests && uv run pytest` が通るものにする。
- 根の **CHANGELOG.md** に、規範の文と registry の変更を新しい順に並べる。文言だけの変更はまとめてよい。
- 実装は、対応する仕様の commit を、扱うプロトコルとインターフェースの revision と一緒に書く（README など）。probe は、
  fn 0 の describe の `firmware`（0x40）の自由な文にも commit を入れてよい。host が食い違いを調べるときに見せられるように。

## 7. 文言の直し

文言だけの直しは、どの revision も上げない。振る舞いを変えるものは規則の変更で、上の決まりと [CONTRIBUTING](../CONTRIBUTING.ja.md) に従う。
