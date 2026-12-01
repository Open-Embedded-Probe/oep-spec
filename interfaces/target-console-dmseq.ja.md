# OEP コンソールの方式 dmseq

状態: **規範**（v1）。凍結状態と言語・互換性の方針は[版と安定性](../docs/versioning.ja.md)を参照。この文書は `oep.target.console` の方式 `dmseq`（[コンソール](oep-if-console.ja.md) §3）の framing を規定する。

dmseqは両方向に1bitの通し番号とCRC-8を持たせ、同期中の再読フレームと新しいフレームを区別する。
target は郵便受けを見るだけで、答えを待って止まらない。host の有無を最後の答えからの時間で決め、host が居ない間の書込みは捨て、
捨てたことを次のデータのフレームの D で知らせる。
この文書のtarget側の規則は、dmseqを採用するtarget firmwareへの要件である。
全OEP probe/hostへtarget firmwareや常時pollを要求するものではない。targetの再起動や同期状態喪失の制限は下記のとおり。

## 搬送と所有権

debug moduleのDATA0とDATA1を使う（[コンソール](oep-if-console.ja.md) §3）。

- targetはbit7が0のときに新しいフレームを書き、答えが来るまでは同じフレームの出し直しだけを行う。
  bit7が1でも自分の語と違う場合は、無効な語との待ち合いを防ぐため、すぐ出し直す（targetの規則0）。
- begin()は同期の初期化であり、上の交代にかかわらずDATA0を0にしてよい。その後SYN付きのフレームを出す。
- hostはbit7が1の有効なtargetフレームにだけ答える。DATA1を読んでからDATA0を書き、相手の新しいDATA1を先に上書きさせない。

## target のフレーム（target → host）

    DATA0 byte0  status   bit7 T=1  bit6 D  bit5 S  bit4 A  bit3 SYN  bits2..0 N
    DATA0 byte1..3        payload 0..2
    DATA1 byte0..3        payload 3..6
    CRC-8 は payload の直後（byte 1+N）。N = 0..6。

- N <= 2 のフレームは DATA0 に収まり、target は DATA1 を書かず、host は読まない。
- target は DATA1 を（使うときは）DATA0 より先に書く。
- **S**: このフレームの通し番号。ack されると反転する。
- **A**: target が最後に受け取った host payload の番号（H）。
- **SYN**: begin() から最初の有効な答えを受けるまでの全フレームで 1。
- **D**: 前のデータのフレームが渡った後に、target が送る byte を捨てた（「host の有無」参照）。捨てた後に出す最初のデータの
  フレーム（N > 0）で 1 にし、そのフレームが渡ったら 0 に戻す。空フレームでは 0。出し直したフレームでは、出した時の値のまま。
- **N = 0** は空フレーム（送るものが無いときに置く。host に答えを促し、入力を受ける機会になる）。空でもフレームには番号があり、
  答えを受ける。
- **byte の順**: DATA0 の byte k（k = 0〜3）はレジスタの bit 8k〜8k+7（byte0 が最下位の byte）。DATA1 の byte k は DATA1 の bit 8k〜8k+7
  で、payload の byte 3+k を運ぶ。例: S = 0、A = 1 の空の SYN フレームは byte0 が 0x98、CRC が 0x32 なので DATA0 = 0x00003298。
  K = 0、H = 0、M = 0 の host の答えは DATA0 = 0x0000F300。
- **begin() のとき** target は DATA0 に 0 を書いてよく、その後、SYN を立てた空フレームを出す。S と A はどの値から始めてもよい。
  host は SYN で再同期する（host の規則 3）。

## host の答え（host → target）

    DATA0 byte0  status   bit7 0  bit6 0  bit5 K  bit4 H  bit3 0  bits2..0 M
    DATA0 byte1..3        payload、その直後（byte 1+M）に CRC-8。M = 0..2。

- **K**: 答えるフレームの S。
- **H**: この payload の番号。M = 0 のときは意味を持たない。

## CRC-8

poly 0x07、init 0xFF、反転なし、最終 XOR なし。byte0からpayloadの末尾までの合計1+N byte（target→host）または1+M byte（host→target）にかけ、payloadの直後にCRCを置く。

計算方法は問わない（同じ値が出れば適合）。
検査値: ASCII の 9 byte "123456789" → 0xFB。1 byte の 0x00 → 0xF3。

## host の状態

- `synced`: この同期状態でフレームを1つ以上受理した。
- `last_s`: 最後に受理したフレームの S。
- `last_syn`: 最後に受理したフレームが SYN 付きだった。
- `h`、`pending`: まだ届いたと分かっていない host payload の番号と中身。

同期状態は未同期で始まる。**targetをresetしたhostは同期状態を初期化する**（上の状態を全部捨てる）。
これはOEP coreのsession_id/ロックとは別の状態である。
OEP の probe については [線とデバッグ](oep-if-debug.ja.md) §4.6。

## host の規則（bit 7 が 1 の word を読んだとき）

1回のpollの順序: DATA0を読み、bit7とNを確かめる。bit7が1で3 ≤ N ≤ 6ならDATA1を読み、CRCを検査する。
答えを書くのはその後（答えた時点で target は次のフレームを出して DATA1 を上書きしてよい）。

1. **無効**なら答えず、次の poll で読み直す。無効とは N > 6、または CRC 不一致。CRC の位置を求める前に N を見る
   （N = 7 では byte 1+N が存在せず、attach が残すことのある全 1 の word `0xffffffff` はちょうど N = 7 になる）。
   target は規則 0 でフレームを出し直す。
2. **重複**: synced かつ S == `last_s` かつ（SYN が 0、または `last_syn`）なら payload を捨て、5 のとおり答える。
   （出し直された SYN フレームも、ほかと同じく重複である。）
3. **再同期**: 未同期、または SYN が 1 で 2 の重複でないなら、`last_s` := not S（このフレームを新しいものとして数えるため）、
   `h` := not A、`pending` を捨て、`synced` := true。
   **3 のあとはそのまま 4 へ進む**（別の分岐ではない）。host が SYN フレームを受理した直後に target が再起動し、
   たまたま同じSを使った場合、その1フレームは落ちる。1bitでは区別できないため、targetをresetしたhostは同期状態を初期化する。
4. **受理**: S != `last_s` なら payload を渡し、`last_s` := S、`last_syn` := SYN。
5. `pending` があり A == `h` なら届いている: `h` := not `h`、`pending` を空にする。
   `pending` が空なら、送るものの次の最大 2 byte を入れる（OEP の probe では送りの列の先頭から、[コンソール](oep-if-console.ja.md) §2）。K = S、H = `h`、M = len(`pending`)、CRC で答える。

OEP probe がこれらの観測をストリームの mark として通知する条件は、[コンソール §2](oep-if-console.ja.md#2-ストリームの規則)で定める。
D付きも普通のフレームとして重複/受理を判定し、Dを再同期の理由にしない。受理したフレームの D が 1 なら、host はその payload の前で
出力が途切れている（行の切れ目として扱う）。

**host の要件.** host は、ストリーム（コンソールのセッション）を開いている間、有効なフレームに答える間隔を、target が host の有無を
決める時間（100 ms）より十分短く保つ。ストリームを閉じたら、すぐ答えるのをやめる（答えが止まれば、target は 100 ms で host が
居ないと決め、待たずに書込みを捨てる）。長い debug 操作の間など答えが途切れた間に target が捨てた分は、D で分かる。

## target の規則

**待たない.** target は郵便受けを見るだけで、答えを待って止まらない。DATA0 を読むのは、書込みや読出しの呼び出しのたびと、
target が決める間隔の見回り（割込みなど）で、どちらも 1 回読んで判断するだけである。

**いつもフレームを置く.** target は、送るものがあればデータのフレームを、無ければ空フレームを、いつも置いておく。

DATA0 を読んだとき:

0. **bit 7 が 1 で、自分が置いた語と違う**（attach が残した `0xffffffff` など）なら、同じフレームを置き直す。bit 7 が 1 の語は
   host の番なので、放っておくと、未同期の host は無効な word として答えず、target は「まだ自分のフレーム」と読み、双方が止まる。
   置き直す頻度は target が決めてよい。

bit 7 が 0 を読んだとき:

**0 の語は答えではない.** DATA0 が 0 と読めたら（attach の跡、debug module が止められた間など）、同じフレームを置き直す。0 を規則 1 では
扱わない。bit 7 が 0 のほかの語については:

1. 無効（M > 2、または CRC 不一致。CRC の位置を求める前に M を見る）、または K != S なら、同じフレームを置き直す
   （host は重複として扱う）。
   bit3とbit6は受信側では無視する。ただしCRCの計算は、そのbitも含め受信したbyte0全体にかける。
2. それ以外は ack: S を反転、以後 SYN は 0。M > 0 で H が最後に受け取った H と違い、置き場所があれば
   payload を取り、最後に受け取った H := H。置き場所がなければ取らない（host が送り直す）。
3. 次のフレームを置く: 送るものがあればデータのフレーム、無ければ空フレーム。

## host の有無

target は、最後に有効な答え（規則 2 の ack）を受けた時刻からの時間で host の有無を決める。

- **居る**: 最後の有効な答えから 100 ms 経っていない。
- **居ない**: begin() の後まだ有効な答えを受けていないか、最後の有効な答えから 100 ms 以上経った。

- **居ない間** の書込みは、待たずに捨てる。捨てたら、次に出すデータのフレームに D を立てる。
- **居る間** の書込みは送りの置き場に入れる。置き場が満ちたら、host が答えて空くまで待ってよい（UART の送りと同じく host の速さで
  進む）。待つ間に host が居なくなったら、待つのをやめ、残りを捨てる（D を立てる）。この待ちの 100 ms は、割込み禁止中でも進む
  やり方で測る（待ちが終わらなくならないように）。

答えを待って止まることは無いので、host が居ないときに target が払うのは、書込みのたびに DATA0 を 1 回読む分だけである。

**後から来た host.** 後から attach した host は、置かれているフレームに答えたところから受け取る。それより前の居ない間の書込みは
捨てられていて、その後の最初のデータのフレームの D で分かる。

- DATA0 / DATA1 を使う抽象コマンドの後の書き戻しは [線とデバッグ](oep-if-debug.ja.md) §4。
