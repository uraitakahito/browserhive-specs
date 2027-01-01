# 変更履歴

BrowserHive WACZ Profile のバージョンごとの変更。

**バージョンどうしは、そのままでは移らない。** パッケージは `conformsTo` で 1 つのバージョンを名乗るので、
前のバージョン向けのパッケージが、そのまま次のバージョンのパッケージになるわけではない。要求を変えるバージョン
（WARC Profile を上げるバージョンなど）は後方互換ではない。任意の member を足すだけのバージョン（1.29.0 など）では、
前のバージョン向けの読み手は、その member を認識しない member として無視できる。
バージョンごとの互換は、各バージョンの「互換」「後方互換の注」などの項に書く。
BrowserHive は最新バージョンしか出力しないが、古いバージョンの文書は
それぞれの URL に残す —— 既存アーカイブの `conformsTo` がそこを指しており、消すと
「何に適合していたか」を辿れなくなるため。

| バージョン | 日付 | 一言で |
|---|---|---|
| [1.41.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.41.0/) | 2026-12-31 | `build` の `version` を SemVer 2.0.0 の版の字にし、読み手の比べ方（順位は `+` の後ろを見ない・同じ build かは `revision` と組で見る）を定める |
| [1.40.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.40.0/) | 2026-12-27 | `serviceWorkerScripts` を script ごとの object の配列にし、方針と伏せた文書の時は `url` を書かず、隠す値を置き換える（`crashedTargets` と同じ守り） |
| [1.39.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.39.0/) | 2026-12-27 | ページのリクエストに service worker を答えさせず（迂回）、service worker 自身の交信を記録する。`settings.serviceWorkers`・`serviceWorkerScripts`・索引の行の `target` と、鍵と時刻を同じくする行の並びを足す |
| [1.38.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.38.0/) | 2026-12-27 | 取り込みの shared worker の交信を、ページと同じく記録する（`#recording-scope`）。service worker は引き続き記録しない。`archive/` の WARC を WARC Profile 1.14.0 に上げる |
| [1.37.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.37.0/) | 2026-12-26 | `settings.limits` に 4 つ目の member `maxPendingRequests`（producer がリクエストを追う表の大きさ。超えると追うのを止め、`evictedUrls` に載る）を足し、`limits` が 4 つの member を 1 以上の整数で持つことを MUST にする。WARC Profile は 1.13.0 のまま |
| [1.36.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.36.0/) | 2026-12-26 | パッケージが記録するブラウザの部分（ページ・どの深さのフレーム・dedicated worker）を節 `#recording-scope` に定め、`completeness` に 7 つ目の一覧 `unrecordedUrls`（記録しない部分へ届いたレスポンスの URL）を足す。`complete` はこれも空のときだけ真。`archive/` の WARC を WARC Profile 1.13.0 に上げる |
| [1.35.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.35.0/) | 2026-12-26 | `completeness` に 6 つ目の一覧 `evictedUrls`（producer が終わる前に追うのを止めたリクエストの URL）を足し、`complete` はこれも空のときだけ真。そのリクエストは `interruptedUrls` に数えない。`archive/` の WARC を WARC Profile 1.12.0 に上げる |
| [1.34.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.34.0/) | 2026-12-26 | `completeness` に 5 つ目の一覧 `interruptedUrls`（ページが受け始めたのに、リクエストが終わらなかったので持たない本文の URL）を足し、`complete` はこれも空のときだけ真。`archive/` の WARC を WARC Profile 1.11.0 に上げる |
| [1.33.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.33.0/) | 2026-12-25 | `archive/` の WARC を WARC Profile 1.10.0 に上げる。URI が http(s) の URL である（またはそれで終わる）レコードの `WARC-Target-URI` が RFC 3986 の認めない字を持ちうることを、WACZ 1.1.1 の求めから外れるただ 1 つの例外として Conformance に書く |
| [1.32.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.32.0/) | 2026-12-23 | behavior と preload のスクリプトのコードを、要求がパッケージに入れないよう頼める。行は `source` の代わりに `digest`（nonce とコードの SHA-256）を持つ。行の profile は `/2`、`settings` の項目に `archive` |
| [1.31.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.31.0/) | 2026-12-21 | `archive/` の WARC を WARC Profile 1.9.0 に上げる。`WARC-Block-Digest`・`WARC-Payload-Digest` と索引の `digest` は `sha256:` と小文字の 16 進 64 字 |
| [1.30.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.30.0/) | 2026-11-28 | 時点 `after-behaviors` を `after-capture-scripts` に改め（`snapshots`・`screenshots`・storage と accessibility tree の file）、語 capture scripts を定義し、archive/ の WARC を WARC Profile 1.8.0 に上げる。1.29.0 と後方互換ではない |
| [1.29.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.29.0/) | 2026-11-28 | 取り込みを求めた側が「この URL は `robots.txt` が断っていたが、例外で外した」と申告したとき、その申告を任意の member `robotsOverride` に記録する。producer は `robots.txt` を読まず、申告を確かめない（WARC Profile は 1.7.0 のまま） |
| [1.28.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.28.0/) | 2026-11-28 | `archive/` の WARC を WARC Profile 1.7.0 に上げる。`request`・`response` レコードの HTTP の長さはレコードの持つ payload を言い、`Transfer-Encoding` を持たない。得られなかった要求の本文は `WARC-Truncated: unspecified` が言い、`completeness` には載らない |
| [1.27.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.27.0/) | 2026-11-15 | 写しと一緒に同じ origin の子フレームの文書も写し（WARC Profile 1.5.0 のフレームの写し）、どの枠を写したかを `snapshots` の `frames` と `frameCounts` に記録する。子の写しは CDXJ に載せ、ページ一覧には載せない |
| [1.26.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.26.0/) | 2026-11-14 | 取り込んだページの JS が乱数として受け取った値を、求められたときに `random/values.jsonl` に記録し、記録したかどうかを `random` で述べる |
| [1.25.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.25.0/) | 2026-11-14 | 適合するパッケージの呼び名「BrowserHive WACZ」を定め、中の WARC を `data-NNN.browserhive.warc.gz` と名付け、パッケージの名前に `.browserhive.wacz` を勧める（WARC Profile 1.4.0） |
| [1.24.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.24.0/) | 2026-11-14 | 取り込みの節目のスクリーンショットがどうなったかを `screenshots` に記録し、画像を残してはならない取り込みを定める（WARC Profile 1.3.0） |
| [1.23.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.23.0/) | 2026-11-13 | 取り込みの trace（要求ごとに 1 行）をパッケージに入れる（`trace/events.jsonl`） |
| [1.22.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.22.0/) | 2026-11-07 | シークレットを WARC に載せるかを `settings.secretArchive` に記録し、隠すシークレットの値をパッケージの全部のファイルから除く |
| [1.21.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.21.0/) | 2026-11-07 | 取り込みの間に renderer が落ちた target を `completeness.crashedTargets` に載せる |
| [1.20.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.20.0/) | 2026-11-06 | 取り込みが送った `User-Agent` を `settings` に記録する |
| [1.19.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.19.0/) | 2026-11-04 | 取り込みのログをパッケージに入れる（`logs/capture.jsonl`） |
| [1.18.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.18.0/) | 2026-11-04 | ページ一覧の最初の行を、取り込みを求められた文書にする（`pages`） |
| [1.17.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.17.0/) | 2026-11-02 | 時点ごとの文書の写しをページとして並べる（`snapshots`・`pages`） |
| [1.16.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.16.0/) | 2026-11-01 | WARC のレコードの決まりを BrowserHive WARC Profile へ移す |
| [1.15.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.15.0/) | 2026-11-01 | 要求が behavior に渡した値を `settings` に記録する（シークレットは名前だけ） |
| [1.14.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.14.0/) | 2026-10-31 | WARC を大きさで切り替え、`archive/` に連番で置く |
| [1.13.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.13.0/) | 2026-10-30 | 本文を、wire を渡ったバイト列のまま残す |
| [1.12.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.12.0/) | 2026-10-01 | 取り込みにウィンドウを開かせず、求めたことだけを記録する |
| [1.11.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.11.0/) | 2026-09-26 | deny を、取り込みが起こすすべてのリクエストに届かせる |
| [1.10.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.10.0/) | 2026-09-25 | ページから読んだ記録を、どの文書から読んだかで伏せる |
| [1.9.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.9.0/) | 2026-09-25 | 方針で省いた本文を、上限で落としたものとして載せない |
| [1.8.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.8.0/) | 2026-09-20 | 遷移の前に走らせたコードを規定する |
| [1.7.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.7.0/) | 2026-09-13 | 読み込み後の待ちの終わり方を必須にする |
| [1.6.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.6.0/) | 2026-09-08 | storage の値に上限を置く |
| [1.5.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.5.0/) | 2026-09-08 | 走らせたコードそのものを規定する |
| [1.4.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.4.0/) | 2026-09-08 | 記録の前にページから取り除いたものを規定する |
| [1.3.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.3.0/) | 2026-09-06 | URL への扱いを順序付きの policy にする |
| [1.2.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.2.0/) | 2026-09-06 | 落としたリクエストを規定する |
| [1.1.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.1.0/) | 2026-09-06 | web storage を規定する |
| [1.0.0](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.0.0/) | 2026-08-21 | 最初の版 |

---

## 訂正（2026-12-31）

公開済みの 1.28.0 と 1.40.0 の原稿（en・ja と、1.40.0 の写しの `latest/`）と、1.7.0〜1.40.0 の `build` の例と、1.41.0 の表を訂正した。
**規範（MUST・節・id）は変えていない。** 直したのは概要（Abstract）の最後の文、注 1 つの置き場、ja の言い回し 8 か所、`settings` の表に足した例、表の見た目、`build` の例の字だけで、
既存のパッケージが `conformsTo` で名乗る版の意味は動かない。

- **概要の目的:** 追加の member を記録する目的を「アーカイブだけを手にした読み手が判断できるようにするため」とだけ書いていて、
  再生の目的が抜けていた。目的は 2 つあると書き、「WACZ が定める情報だけでは再生できないものも、再生できるようにすること」を
  先に置いた。ほかの版の概要は元の文のまま
- **注「なぜ待ちを記録するのか」の置き場:** 待ちの終わり方を記録する理由を言う注が、概要のすぐ下の「この文書の位置づけ」
  （`sotd`）にあった。待ちの記録を定める `settle` の節の、最初の段落の後へ移した。注の文は変えていない。ほかの版の注は元の場所のまま
- **ja の「旅をする」:** 英語の travel を「旅をする」と直訳していた 6 か所を、「読み手に渡る」「パッケージに含める」に直した
  （Introduction の 1 文、ログ・trace・recorder の注の題、URL の個人データと `secretArchive` の文）。意味は変えていない。
  en の文と、ほかの版の ja は元のまま
- **ja の「自身の申告」:** 英語の its own account を「自身の申告」と直訳していた 2 か所を直した。Introduction の「自身の申告を運ぶことを
  要求します」は「次のことをパッケージに記録するよう要求します」に、`completeness` を定める文の「自身の申告である」は
  「自身の記録である」に。意味は変えていない。要求者や producer の「申告」はそのまま。en の文と、ほかの版の ja は元のまま
- **`settings` の表の例:** 表だけでは値の書き方が分からなかったので、全部の member に例を 1 つずつ書いた。例は書き方を示すだけで、
  認める値は変えていない。はじめは右端に「例」（Example）の列を足したが、列が 5 つになって狭く読みづらかったので、「意味」
  （Description）の欄の下に移した。1.41.0 の原稿は、例が入る前の 1.40.0 から作ったので、公開の時は `latest/` にだけ例が在った。
  版のページ（en・ja）にも足した。ほかの版の表は元のまま
- **表の見た目（1.28.0・1.40.0・1.41.0）:** 表に線も余白も無く、行の境が見えず、「はい」が 2 行に折れていた。原稿の head に
  `<style>` を足し、全部の表に行の線と余白を付け、「必須」の列に折れない幅を取った。狭い画面では「意味」をほかの欄の下に置き、
  横にはみ出さないようにした。`settings` の表の ja は、原稿の改行が文の途中の空白になって見えていたのも直した。ほかの版は元のまま
- **`build` の例（1.7.0〜1.40.0）:** リリースとリリースの間の build の `version` の例を `"3.4.0-12-gabc1234"`（`git describe` の形）と
  書いていた。BrowserHive は 1.7.0 の公開（2026-09-13）の前の 2026-09-11 から、この形を書かず `"3.4.0+12.gabc1234"` の形で書く
  （`-` だと SemVer では「そのリリースより前」と読めるため）。1.7.0〜1.40.0 の en・ja と `latest/` の例をその形に直した（CAPTURE-616）。
  `version` の書式は定めない、の文はそのまま。1.0.0〜1.6.0 は、公開の時に BrowserHive がこの形を書いていたので元のまま

## 訂正（2026-12-27）

公開済みの古い版の原稿を訂正した（CAPTURE-602）。**規範（MUST・節・id）は変えていない。** 直したのは head の注釈と、前の版の一覧の
読点だけで、既存のパッケージが `conformsTo` で名乗る版の意味は動かない。

- **head の注釈（`latestVersion`）:** 「次の版が出たときにこの文書が最新でなくなる」を言う注が、自分の版を名指していた。次の版に直した。
  en は 1.1.0・1.2.0・1.3.0・1.6.0・1.13.0・1.14.0・1.16.0・1.34.0・1.36.0 の 9 つ、ja は 1.1.0・1.2.0・1.3.0・1.6.0・1.8.0・1.13.0・
  1.14.0・1.16.0・1.34.0・1.36.0 の 10。描いた文書には出ない
- **前の版の一覧の読点（1.33.0〜1.36.0 の en）:** sotd の前の版の一覧で、1.30.0 と 1.31.0 の間に読点が無かった。ja の一覧（「・」）は抜けていない

## 訂正（2026-11-14）

公開済みの 1.25.0 の原稿（en・ja と、その写しの `latest/`）を訂正した。**規範（MUST・節・id）は変えていない。** 直したのは
例と head の注釈だけで、既存のパッケージが `conformsTo` で名乗る版の意味は動かない。

- **`settings` の例（2 つ）:** 同じ節の表が必須とする `preload` が、例に無かった。`behaviors` の後に `"preload": []` を足した
  （空の配列は「遷移の前に走らせるスクリプトは渡されなかった」の意味）。
- **head の注釈:** `latestVersion` の注釈が「1.25.0 が出たときにこの文書が最新でなくなる」と自分の版を名指していた。
  前の版までと同じく、次の版（1.26.0）に。

## 訂正（2026-11-01）

公開済みの古い版の原稿を訂正した。**規範（MUST・節・id）は変えていない。** 直したのは注釈・例の数・訳の版の表記だけで、
既存のパッケージが `conformsTo` で名乗る版の意味は動かない。

- **head の注釈（1.0.0〜1.15.0 の en・ja、32 ファイル）:** 「ReSpec を絶対 URL から読む」「spec-prod が焼くので読者は script に
  頼らない」と書いていたが、実物は同梱の写しを相対パスで読み、Pages が main をそのまま配って ReSpec は読者のブラウザで走る。
  1.16.0 と同じ注釈に替えた。respecConfig の注釈の「引く参照は 4 つしかない」も、実物（WACZ・RFC2119・RFC3339）に合わせて 3 つに。
- **例のレコードの `Content-Length`（28 ファイル）:** 止めた要求の記録の例（1.3.0〜1.15.0 の en・ja）の 112 を 87 に、1.2.0 の en・ja の
  `blocked: true` の例の 118 を 115 に。どちらも本文を CRLF で数えたバイト数。
- **ja の冒頭（1.10.0〜1.14.0、5 ファイル）:** 「1.9.0 の日本語訳です」を、それぞれの版に。

同じ型が戻らないよう、CI（`build.yml` の assets の job）に 2 つの検査を足した: WARC の例の `Content-Length` が本文のバイト数と
合うこと、ja の冒頭の版が置き場の版と合うこと。

---

## 1.41.0

`build` の `version` の書式を決める（CAPTURE-616）。1.40.0 までは「書式は定めない」で、読み手は値を版として比べられなかった。
BrowserHive が書いてきた値（`35.7.0`・`35.7.0+1.g302e8b9e`）は全て SemVer 2.0.0 の字なので、その字に決めた。

- **`build.version`:** [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html) の版の字でなければならない（MUST）。頭に `v` を付けない。
  pre-release と build metadata は SemVer が許すとおり持てる
- **比べ方:** 前後は SemVer の順位で見る。順位は build metadata（`+` の後ろ）を見ないので、`+` の後ろだけが違う 2 つの値は順位が等しく、
  別の build でありうる。`version` の字が同じでも同じ build とは限らず、同じ build かは `revision` と組で見る。
  1.40.0 の「同じ値なら同じ build という識別子として扱うべき」の文は、言えないことを言っていたので消した
- **注:** pre-release（`-` の後ろ）を持つ値は、そのリリースより前に並ぶ。リリースの後の build を `-` で書くと前と読まれる
- **参照:** `localBiblio` に SEMVER を足した（SpecRef を引かない決まりのまま）
- **互換:** 1.40.0 と後方互換ではない。1.40.0 のパッケージで `version` が SemVer の字でない物は 1.41.0 に合わない。`archive/` の WARC は WARC Profile 1.14.0 のまま

---

## 1.40.0

`serviceWorkerScripts` に、`crashedTargets` と同じ守りを入れる（CAPTURE-598）。1.39.0 は URL そのものの配列で、
方針（`no-archive`・`deny`）が残さないよう頼んだ URL や、主文書を伏せた取り込みの URL、隠すシークレットの値を持つ URL を、
そのまま持ち出しえた（browserhive の PR のレビューで見つかった。1.39.0 を名乗る release はまだ無い）。

- **`serviceWorkerScripts`:** script ごとに 1 つの object の配列。member `url`（隠す値は置き換える）は、最初に当たる
  `urlPolicies` の項が `no-archive` か `deny` の時と、`document` が `withheld` を持つ時は書かない（MUST NOT）。object は残るので、
  数は動いた script の数を言い続ける。script ごとに 1 つなので、置き換える前の URL は重ならない（置き換えた後は同じ `url` になりうる）。
  `#secret-values` の置き換える URL の一覧に足した
- **互換:** 1.39.0 と後方互換ではない。1.39.0 のパッケージはそこに文字列の配列を持つ。`archive/` の WARC は WARC Profile 1.14.0 のまま

---

## 1.39.0

ページ・そのフレーム・それらが起こす dedicated worker のリクエストに、取り込みの service worker を答えさせず、
service worker 自身の交信を記録する（CAPTURE-598・CEO の決め「案 C」）。1.38.0 までは service worker に答えさせ、
その自身のリクエストは記録せずに `unrecordedUrls` に載せ、service worker がページに返した応答は本文なしで記録していた。
再生するビューアは service worker を動かさないので、そうした応答は再生で空になり、同じ取り込みの絵と食い違っていた。

- **`#recording-scope`:** 記録する部分に service worker を足した。producer はページ・フレーム・dedicated worker の
  リクエストに service worker を答えさせてはならない（MUST NOT）。それらは網に出て、ページのものとして記録する。
  service worker は動き続け、その自身のリクエスト（install の間の物など）も記録する。service worker の script には
  ブラウザが応答を報せないので、producer が見たヘッダ部から記録し、そのヘッダ部は `Set-Cookie` を持たないことがある。
  shared worker のリクエストはこの決まりの外で、service worker を通りうる。
  聞き始めが遅れた交信だけが `not-recorded` で名乗られる
- **`settings.serviceWorkers`:** 文字列で MUST。値は `"bypass"` だけ（後の版が値を足しうる）
- **`serviceWorkerScripts`（新しい節 `#service-worker-scripts`）:** 取り込みの間に動いていた service worker（起きた物と、
  始まった時にもう動いていた物）の script の URL の配列で MUST。空なら service worker は動いておらず、迂回が見え方を変えた所も無い。
  ただし browser context を持ち越す取り込みでは、前の取り込みが登録した service worker が動かないままページを支配しうる
- **索引（`#archive-files`）:** service worker か shared worker から聞いたレスポンスの行は `target`
  （`"service_worker"`・`"shared_worker"`）を持ち（MUST）、ページの木の行は持たない（MUST NOT）。鍵と時刻を同じくする
  行どうしでは、`target` を持たない行が後ろに来る（MUST）。ビューア（wabac）は同じ URL・同じ秒の同じ種類の行の最後を残す
  （2xx は位置によらず 3xx より残す）ので、worker が同じ秒に同じ URL を取り、どちらも同じ種類の答えを受けた時、ページ自身が
  受けたレスポンスが配られる
- 事実と合わなくなった説明を直した: userAgent の節の「service worker の要求はパッケージに入らないことがある」、
  unrecordedUrls の節の service worker の素通しの例（同じ URL がここと `uninterceptedUrls` の両方に載る）
- 例の JSON の `settings` に `"serviceWorkers": "bypass"`
- **互換:** 1.38.0 と後方互換ではない。1.38.0 までのパッケージは `serviceWorkers` も `serviceWorkerScripts` も持たない。
  `archive/` の WARC は WARC Profile 1.14.0 のまま

---

## 1.38.0

取り込みの shared worker の交信を、ページの交信と同じく記録する（CAPTURE-598）。1.36.0 から 1.37.0 までは、shared worker の
リクエストは記録せず、producer がレスポンスのヘッダ部を見たものを `unrecordedUrls` に載せていたので、shared worker を使う
ページのパッケージは `complete` が偽になり、再生でも worker が答えなかった。shared worker のリクエストは取り込むページの
リクエストと重ならない（ページは shared worker を通らない）ので、service worker の素通しと違い、1 つの要求が shared worker の側と
ページの側の 2 つの記録にならない。

- **`#recording-scope`:** 記録する部分に「取り込みの shared worker」を足した。同じレコードで、同じ `urlPolicies`・
  `contentTypePolicies`・上限のもとで記録する（MUST）。記録しないのは service worker だけになり、その文から shared worker を外した
- **`archive/` の WARC を WARC Profile 1.14.0 に上げる。** 1.14.0 は `not-recorded` の説明から「service worker や
  shared worker など」を外し、どの部分の交信を記録するかをこのプロファイルに任せる（決まりは 1.13.0 と同じ）
- **互換:** 1.37.0 と後方互換ではない。1.37.0 までのパッケージは shared worker の交信を記録せず、WARC に WARC Profile 1.13.0 を
  名乗る。`browserhive:capture` の member は変えていない

---

## 1.37.0

`settings.limits` に、producer がリクエストを追う表の大きさ（`maxPendingRequests`）を足した（CAPTURE-602）。1.35.0 から、この線を
超えて追うのを止めたリクエストは `evictedUrls` が名乗るが、どの線で撮ったかはパッケージに無く、読み手は「線を上げて撮り直せば
戻るか」を読めなかった。

- **`maxPendingRequests`:** `limits` の新しい member。1 以上の整数で、ページと、記録するフレームと worker をまたいで数える。
  超えて producer がすることの主なものは追い出し（`#completeness-evicted`）で、それだけとは定めない
- **`limits` の member の MUST:** 1.36.0 までは、`limits` が在ることだけが MUST で、member は表の説明が挙げるだけだった。この版から
  `limits` は `maxResponseBytes`・`maxTaskBytes`・`maxWarcBytes`・`maxPendingRequests` を、それぞれ 1 以上の整数で持たなければ
  ならない（MUST）
- `#completeness-evicted` から、追うのを止める線が `limits` に記録されることを指した。例の JSON 2 つに `maxPendingRequests`
- **互換:** 1.36.0 と後方互換ではない。1.36.0 までのパッケージは `maxPendingRequests` を持たない。仕様の「認識しない member を
  無視する」の決まりは `browserhive:capture` の member について言うので、`limits` の中の member には及ぶと書いていない。ただし
  今の読み手（wacz-validator・capture-player など）は `limits` の member を数えも断りもしないので、この版のパッケージをそのまま
  読める。`archive/` の WARC は WARC Profile 1.13.0 のまま

---

## 1.36.0

パッケージが記録するブラウザの部分を定め、記録しない部分へ届いたレスポンスの一覧を `completeness` に足した（CAPTURE-420）。
1.35.0 までの BrowserHive は取り込むページの target しか聞かず、別サイトの iframe（文書も中の要求も）と worker の要求は
WARC に入らないのに、`complete` は真のままだった。

- **記録する範囲:** 新しい節 `#recording-scope`（Archive files の下）。WARC は、取り込むページ・それが持つどの深さのフレーム
  （別サイトのフレームも）・それらが起こす dedicated worker の交信を、ページ自身と同じレコードと方針・上限で記録しなければ
  ならない（MUST）。service worker と shared worker の交信は記録せず、レスポンスのヘッダ部を見たリクエストを名乗る。
  聞き始めるのが遅れて聞けなかった交信も同じく名乗る。dedicated worker はどの深さのもの（dedicated worker が起こすものも）も記録する
- **`unrecordedUrls`:** 新しい member（節 `#completeness-unrecorded`）。パッケージの WARC が、`reason` が `not-recorded` で、
  `method` と `status` が本文を送るレスポンスのものである unfinished request のレコードを持つ URL を載せる（全部を持つ URL は除く）。
  本文を読むためにまだ留めていたレスポンスは載らない（WARC Profile 1.13.0 がそのレコードを与えない）
- service worker が素通しした要求は、網の側が `unrecordedUrls` に、ページの側が `uninterceptedUrls` に載りうることを注に書いた
- 一覧どうしが互いを除くのはリクエストごとで URL ごとではない（同じ URL が `evictedUrls`・`interruptedUrls` とも並びうる）ことを注に書いた
- `interruptedUrls` は `reason: not-recorded` の記録を数えない。`endUnobservable` の注を、この版より前の producer の書いたものに
- `complete` は 7 つの配列から。例の JSON・整列（URL の配列 6 つ）・別の member にする訳・隠すシークレットの置き換えの対象
- `archive/` の WARC を WARC Profile 1.13.0 に。sotd の後方互換の注と前の版の一覧

---

## 1.35.0

`completeness` に、producer が追うのを止めた（追い出した）リクエストの一覧を足した（CAPTURE-594）。BrowserHive は、同時に進む
リクエストが上限（`maxPendingRequests`）を超えると古いものから追うのを止め、WARC に何も書かなかった。1.34.0 までの
`completeness` はそれを言わず、主文書を追い出した取り込みでも `complete` は真のままだった。

- **`evictedUrls`:** 新しい member（節 `#completeness-evicted`）。パッケージの WARC が、`reason` が `evicted` で、`method` が `HEAD` で
  なく、`status` を持つなら送る本文を持つレスポンスのもので、`endUnobservable` も `bodyOmitted` も持たない unfinished request の
  レコードを持つ URL を載せる。`status` は求めない。全部を持つ URL は載せない。コードポイント順・同じ URL は 1 度
- **用心の側に倒す:** `status` の無いレコードは、ページがレスポンスを受けなかったとは言わない（producer が追うのを止めた後に
  受けたかもしれない）ので載せる。そのため、実は本文を持たずに終わったリクエストの URL も載りうる。冒頭の `completeness` の定めと
  節「Security and privacy considerations」の「実証的に保持していない本文」に、この一覧の例外を書いた
- **`interruptedUrls`:** `reason` が `evicted` のレコードを数えない（`evictedUrls` が言う）
- **`complete`:** 6 つの配列がすべて空のときに限り真
- **隠すシークレット:** `evictedUrls` の URL も置き換える対象に足した
- **archive/ の WARC:** BrowserHive WARC Profile 1.12.0 に上げた（追うのを止めたリクエストに `reason: evicted` の記録を求める版）
- **互換:** 1.34.0 と後方互換ではない。1.34.0 までのパッケージは `evictedUrls` を持たず、WARC で WARC Profile 1.11.0 を名乗る

## 1.34.0

`completeness` に、終わらなかったリクエストの本文の一覧を足した（CAPTURE-417）。ページがレスポンスを受け始めたのに、
取り消し・接続の切れ・記録を止めるのが早かったためにリクエストが終わらなかった時、パッケージはその本文を持たないのに、
1.33.0 までの `completeness` はそれを言わず、`complete` は真のままだった（Chrome が途中で取り消した動画の要求など）。

- **`interruptedUrls`:** 新しい member（節 `#completeness-interrupted`）。パッケージの WARC が、`status` を持ち、送る本文を持つ
  レスポンスの（`HEAD`・`1xx`・`204`・`205`・`3xx`・`304` でない）、`endUnobservable` も `bodyOmitted` も持たない unfinished request の
  レコードを持つ URL を載せる。`reason` は問わない。コードポイント順・同じ URL は 1 度
- **全部を持つ URL は載せない:** 本文を持つ `200`、または同じ全体の長さと同じ `ETag` の `206` の範囲の和が全体を覆う時
  （語「holds the whole body」）。`bytes */N` と `/*` の `206` は覆いに数えない
- **`complete`:** 5 つの配列がすべて空のときに限り真
- **終わりを観測できないリクエスト**（`endUnobservable`。別サイトのフレームの文書・worker の script）は、この member の外。
  この版は、その本文を持つかを言わない
- **隠すシークレット:** `interruptedUrls` の URL も置き換える対象に足した
- **archive/ の WARC:** BrowserHive WARC Profile 1.11.0 に上げた（unfinished request のレコードを定めた版）
- **互換:** 1.33.0 と後方互換ではない。1.33.0 までのパッケージは `interruptedUrls` を持たず、WARC で WARC Profile 1.10.0 を名乗る

## 1.33.0

`archive/` の WARC を BrowserHive WARC Profile 1.10.0 に上げた（CAPTURE-589）。1.10.0 は、URI が `http`・`https` の URL である
（またはそれで終わる。写しとスクリーンショットの URI）レコードの `WARC-Target-URI` をブラウザが知らせた字のまま書くこと（RFC 3986 の認めない字も）を決め、それを WARC 1.1 の求めから
外れるただ 1 つの例外として Conformance に書いた版。BrowserHive は前からその字で書いていた。

- **archive/ の WARC:** BrowserHive WARC Profile 1.10.0 に上げた
- **Conformance:** 「適合するパッケージは適合する WACZ パッケージ。取り除かず、緩めない」に、WARC Profile から受け継ぐ
  この例外を書いた。WACZ 1.1.1 は `archive/` を WARC に適合するファイルと求めるので、その WARC の例外は、パッケージの
  例外でもある。ほかは緩めない
- **索引とページ一覧:** 字の形の決まりは変えない。索引の `url` は今までどおり、行が名指すレコードの `WARC-Target-URI`
- **互換:** 1.32.0 と後方互換ではない。1.32.0 までのパッケージの WARC は WARC Profile 1.9.0 を名乗る。ほかの決まりは
  1.32.0 と同じ

## 1.32.0

capture scripts のコードを、要求がパッケージに入れないよう頼めるようにした（CAPTURE-74）。頁で走らせる事は変えず、
パッケージがそのコードについて持つ物だけを変える。コードを見せたくない場合が在る一方で、「何を走らせて撮ったか」を
後から示せなくなるのは避けたいので、コードの代わりに、要求が渡した nonce とコードから作った digest を残す。

- **行の形:** `behaviors/custom.jsonl` と `preload/scripts.jsonl` の行は、`profile`・`id` と、`source` か `digest` の
  ちょうどどちらか 1 つを持つ。行の `profile` は `browserhive:behaviors/2`・`browserhive:preload/2` になる
- **digest:** `sha256:` に、「nonce の 64 字（ASCII）の直後に、届いたままのコードのバイト列」の SHA-256 を、小文字の
  16 進で続けた物。nonce は小文字の 16 進 64 字で、要求が渡す。producer は nonce をパッケージのどのファイルにも書かず、
  書くことになる取り込みはパッケージを作らない。コードだけから計算した値（nonce なしの SHA-256 など）も書かない
- **settings:** `behaviors` の `origin` が `custom` の項目と、`preload` の項目に、`archive`（`source` か `digest`）を足した
- **隠すシークレット:** パッケージに入れないコードも、隠すシークレットの値の検査の相手のまま。値が在ればパッケージを作らない
- **`settings.behaviors` の文:** 「走った behavior を、走った順に」を、「producer がページに置いた behavior を、要求が
  並べた順に。走り切ったかは問わない」に直した。BrowserHive は前からこう書いていて、文の方が違っていた。これに合わせて、
  `behaviors/custom.jsonl` の「対応する項目を持たない行が在ってよい」を、「どの行も項目を持つ」に改めた
- **新しい節:** `#withheld-sources`
- **互換:** 1.31.0 と後方互換ではない。1.31.0 までのパッケージの行は `browserhive:behaviors/1`・`browserhive:preload/1` を
  名乗り、`settings` の項目に `archive` が無い。読み手は `conformsTo` の版で読み分ける。ほかの決まりは 1.31.0 と同じ

**訂正（2026-12-24・CAPTURE-585）:** `settings.acceptLanguage` を「要求が送らせた `Accept-Language` の値」と書き直し、
節の頭の「値は解決した後の値（MUST）」の例外だと明かした。初めの文は「取り込みが設定したときにのみ存在する」とだけ言い、
節の頭の決まりとぶつかっていた（要求が何も設定しなくても、ブラウザは `en-US,en;q=0.9` などを送る）。BrowserHive は前から
頼まれた時だけ書いており、既存のパッケージの意味は動かない。

## 1.31.0

`archive/` の WARC を BrowserHive WARC Profile 1.9.0 に上げた（CAPTURE-367）。1.9.0 は `WARC-Block-Digest` と
`WARC-Payload-Digest` の値を、`sha256:` に小文字の 16 進数字 64 字を続けた形に決めた版。1.8.0 までの BrowserHive は
埋めない base32（52 字）で書いており、warcio（1.8.2 の `check`）と jwarc（0.37.0 の `validate`）がどのレコードでも
不合格にしていた。

- **archive/ の WARC:** BrowserHive WARC Profile 1.9.0 に上げた
- **索引の `digest`:** 各行の `digest` は `WARC-Payload-Digest` を写すので、同じ 16 進の形になる。この仕様は索引の
  `digest` の書き方を別に決めていない
- **互換:** 1.30.0 と後方互換ではない。1.30.0 までのパッケージの WARC と索引は埋めない base32 のまま。読み手は
  `conformsTo` の版か、値の長さ（16 進は 64 字、base32 は 52 字）で読み分ける。ほかの決まりは 1.30.0 と同じ

## 1.30.0

取り込みを頼む側が送り、producer がページで走らせるコード（behavior と preload のスクリプト）を **capture scripts** と呼び、
写しとスクリーンショットの時点の名 `after-behaviors` を `after-capture-scripts` に改めた。「behaviors」の時点は、ページ自身の
JavaScript のことと読まれやすかった（CAPTURE-506）。

- **時点の名:** `snapshots`・`screenshots` の項目、web storage と accessibility tree の file の `stage`（どちらも
  `"after-capture-scripts"` でなければならない）、`pages/pages.jsonl` の行の `stage`・`id`、写しとスクリーンショットの URN
- **語 capture scripts:** `snapshots` の節で定義した。behavior の語と、`settings.behaviors`・`behaviors/` の名は変えない
- **archive/ の WARC:** BrowserHive WARC Profile 1.8.0（時点を同じく改めた版）に上げた
- **file の版は上げない:** `browserhive:storage/2`・`browserhive:axtree/1` のまま。file の版を変えるのは記録する物・
  digest の計算・刈り込みの規則を変えた時で、時点の値は仕様の版（`conformsTo`）に結んである
- **互換:** 1.29.0 と後方互換ではない。1.29.0 までのパッケージは古い名のまま。読み手は `conformsTo` の版で読み分ける

## 1.29.0

`browserhive:capture` に、任意の member **`robotsOverride`** を足した（t-6bc6）。`robots.txt` を判じるのは取り込みを求める側
（要求者）で、producer は `robots.txt` を読まない。要求者が「取り込みを求める URL は `robots.txt` が断っていたが、登録された
例外で外した」と決めたとき、取り込みの要求にその申告を付け、producer はそれを確かめずにパッケージへ書く。いままでは、
例外で外して撮ったパッケージと、そうでないパッケージを、パッケージだけからは見分けられなかった。

- **`robotsOverride`（新しい節 `robotsoverride`）:** 在ってもなくてもよい（MAY）。在るなら `exemptionId`・`reason`
  （code point で 1〜500）・`pathPattern`（`/` で始まり、`robots.txt` の規則の path と同じ書き方）・`scope`（`"seeds"` か `"links"`）・
  `grantedBy`・`grantedAt`・`expiresAt`（RFC 3339 の date-time）をみな持つ（MUST）。`random`・`document` と同じ並びに置き、
  `settings` には入れない（`settings` は、パッケージの持つバイト列を決めた設定の記録）。
- **producer の決まり:** 要求に申告が無いときはこの member を書いてはならず（MUST NOT）、在るときは、要求が渡した値を
  変えずに書く（MUST）。`grantedAt`・`expiresAt` も書き直さない。申告が形に合わない要求は断る
  （MUST。適合しないパッケージを書かない。producer が申告について確かめるのは形だけ）。
- **在る・無いが言うこと:** 在るパッケージは「要求者が、その URL を `robots.txt` が断っていると判じ、例外で外した」と言う。
  無いパッケージは「外していない」か「申告しなかった」のどちらかで、`robots.txt` が許していたとは言わない。
- **申告は要求者のもの:** producer は `robots.txt` も申告の中身も確かめない。Security の節に、パッケージは申告を試せるものを
  持たないことと、`reason`・`grantedBy` が人の書いた言葉と呼び名を運ぶことを足した。
- **隠すシークレット:** 置き換えないものの並びに `robotsOverride` の member を足した（申告は変えずに書くので、
  そこに出現を書くことになる取り込みはパッケージを作らない、という今の決まりに入る）。
- **`archive/` の WARC:** WARC Profile 1.7.0 のまま。warcinfo の `robots-policy: ignore` は、producer が `robots.txt` を
  見ないことを今までどおり言う。
- **互換:** 読み手は認識しない member を無視する、という決まりは変えていない。1.28.0 向けの読み手は困らない。sotd の注は
  「後方互換ではありません」の題をやめ、任意の member を 1 つ足す版だと書いた。以前の版の一覧に 1.28.0 を足した。
- **参照:** `pathPattern` の書き方のために RFC 9309 を localBiblio に足した（引く参照は 5 つ）。Introduction の並びにも 1 句足した。
- **head の注釈:** `latestVersion` の注の次の版を 1.30.0 に。

**訂正（2026-11-28・t-6bc6）:** `grantedAt`・`expiresAt` を「UTC の RFC 3339 の date-time で、offset は `Z` と書く」と定め直した
（`+00:00` と `-00:00` は通さない。producer と読み手が、同じ字を形として見るため）。初めの文は
「producer は UTC に書き直さない」とだけ言い、表は UTC を求めていなかったので、時差つきの申告を変えずに書いたパッケージが
Conformance の節の「timestamp は UTC」とぶつかりえた。時刻が UTC でない申告は形に合わず、producer は断る。公開から
この訂正までの間に、この版を名乗る producer は出ていない。

## 1.28.0

`archive/` の WARC が適合する版を BrowserHive WARC Profile **1.7.0** に上げた（CAPTURE-366）。WARC Profile 1.7.0 は、
`request`・`response` レコードの HTTP の `Content-Length` が、あるならレコードの持つ payload のバイト数を言い、HTTP メッセージが
`Transfer-Encoding` を持たないことを求める（送る本文を持たないレスポンス —— リダイレクト・`304`・`HEAD` への答えなど —— も、
本文のある要求も同じ）。producer が本文を得られなかった要求（ファイルや `Blob` を本文にした要求）の `request` レコードは
`WARC-Truncated: unspecified` を持つ。いままでは、そうしたレコードにブラウザやサーバが送った長さや `chunked` が残っていた。
WARC Profile 1.6.0（`response` だけを決めた版）は、どのパッケージも名乗らないまま 1.7.0 に替わった。

- **`archive/` の WARC:** WARC Profile 1.7.0 に適合し、warcinfo でその版を名乗る（参照と localBiblio を 1.7.0 へ）。
- **`completeness`:** 数える本文はレスポンスの本文で、得られなかったリクエストの本文は載らず `complete` を `false` にもしない
  （`request` レコードの `WARC-Truncated` が言う）、と 1 段落足した。決まりは変えていない（今までもレスポンスだけを数えていた）。
- **後方互換の注:** 1.27.0 向けのパッケージの WARC は 1.5.0 を名乗るので、1.28.0 に適合しない。以前の版の一覧に 1.27.0 を足した。
- **head の注釈:** `latestVersion` の注の次の版を 1.29.0 に。

## 1.27.0

写しを、主フレームの文書から、同じ origin の子フレームの文書まで広げた。いままで枠の中は、取り込みがその URL について
記録した文書（サーバが送ったままで、ページのスクリプトが後で変えたものは入っていない）を読み手が出すしかなかった。
`archive/` の WARC が適合する版を BrowserHive WARC Profile **1.5.0** に上げ（フレームの写しのレコードと、親の写しの枠が子を
名指す `data-browserhive-snapshot` はそちらが定める）、パッケージの側では、どの枠を写したかを `snapshots` が述べる。

- **`snapshots` の項目（写しを取った時点）に `frames`・`frameCounts`（新しい必須の member・新しい節 `snapshot-frames`）:**
  - `frames` は、その時点の番号を付けるフレーム（WARC Profile の numbered frame）ごとに 1 つ、番号の順（MUST）。写した子は
    `frame`・`parent`（主フレームは `0`）・`url`（子の URI）・`date`・`record`・`bytes`・`secretsReplaced`。写さなかった子は
    `frame`・`parent`・`skipped` だけ（MUST）で、`skipped` は `withheld`・`too-large`・`task-budget`・`failed`。
  - `withheld` は、`document` の `withheld` の決まりが子の文書（URL と media type）を伏せるとき、または伏せた子の下に在るとき。
    producer はそうした子を写さない（MUST）。`too-large` の上限は主の写しと同じ。
  - `frameCounts` は `read`・`unreadable`・`withheld`（MUST）。producer が進んだ文書（主フレームと、伏せなかった番号付きの子）の
    中の枠を数える。`withheld` は `skipped` が `withheld` の要素の数、`read` はそれ以外の要素の数以上。
  - 写しを取らなかった時点の項目はいままでどおり `stage` と `skipped` だけで、`frames` も `frameCounts` も持たない。
  - パッケージは、`frames` が名指さないフレームの写しを持たない（MUST）。
- **索引とページ一覧（`archive-files`・`pages`）:** フレームの写しの `resource` は CDXJ に載せ（MUST。鍵は
  `urn:browserhive:frame-snapshot:` の URI そのまま、`status` 無し）、`pages/pages.jsonl` には載せない（MUST NOT）。
  写しのエントリを開く素の読み手は枠に記録した元の文書を出し、`data-browserhive-snapshot` を読む読み手は子の写しを出せる、と注を足した。
- **ページ由来の記録・シークレット・Security:** フレームの写しをページ由来の記録に含め（`document` が伏せる文書の写しと一緒の子も
  持たない）、`url` の置き換えの一覧・残すシークレットを置き換える物・`maxTaskBytes` の線・Security の写しの段落に足した。
- **食い違いの直し（`preload-directory` の注）:** 「behaviors は主フレームで 1 度だけ走る」は誤りで、BrowserHive はページを
  読み込むたび（`devicePixelRatios` の要素ごと）に走らせる。事実に合わせた（BrowserHive の docs の behaviors の頁と同じ）。

## 1.26.0

取り込んだページのスクリプトが `Math.random`・`crypto.getRandomValues`・`crypto.randomUUID` から受け取った値を、
パッケージに入れられるようにした。BrowserHive は、取り込みの要求が `recordRandom` で求めたときに、値を変えずに、
呼んだスクリプトと共に書き留める。replay する読み手は同じ値を返せるので、見せるものを乱数で選ぶページが、
取り込みのときに選んだものを選ぶ。記録したかどうかは、`browserhive:capture` の新しい必須の member `random` が述べる。
`archive/` の WARC が適合する版は BrowserHive WARC Profile 1.4.0 のまま。

- **`random`（`browserhive:capture` の新しい必須の member）:** `recorded`（MUST）。`true` なら `documents`（文書の行の数）・
  `draws`（値の行の数）・`truncated` を持ち、`skipped` を持たない（MUST・MUST NOT）。`truncated` は、producer が
  自分の上限で値の行を残さなかったか記録を止めたとき、`document` の `withheld` の決まりが伏せる文書の行や、`snapshots` が
  `"withheld"` と記録するために文書の行を残さなかったとき、またはページの中の recorder が送った値が全部届いたと確かめられない
  ときに `true`（MUST）。表の説明も、文書の行が欠けうることを含めた。`false` なら `skipped`
  だけを持つ（MUST・MUST NOT）。`skipped` は `not-requested`・`withheld`（文書が伏せられた）・`failed` のどれかで、
  いくつも当てはまるときは、この並びで先に来るもの（MUST）。
  `datapackage.json` だけで、パッケージが記録した値を持つかどうかを見分けられる。
- **`random-directory`（新しい節）:** `recorded` が `true` なら `random/values.jsonl` と `random/recorder.js` を持ち、
  両方を `resources` に載せる（MUST）。`false` ならどちらも持たない（MUST NOT）。`random/values.jsonl` は JSON Lines で
  （MUST）、値の行が 0 でも在る（MUST）。`random/recorder.js` は、producer がページの中で評価したソースをバイト単位で
  そのまま（MUST。`behaviors/runtime.js` と同じ。取り込みの値を書き込んで評価したなら、その文字）。ZIP の中では圧縮してよい（MAY）。
- **`random-lines`（新しい節）:** 各行は `profile`（`"browserhive:random/1"`）と `kind`（`"document"` か `"draw"`）を持つ（MUST）。
  - 文書の行: `document`（番号。重なり無し・昇順）・`url`（fragment を除く）・`frame`（`"main"` か `"frame"`）・`dpr` を持つ（MUST）。
    文書を運んだ交信の `response` レコードをパッケージが持つときは、それを名指す `record` と、その `WARC-Date` と
    1 文字ずつ同じ `date` を持ち、そうでなければどちらも持たない（MUST・MUST NOT）。そのレコードの `WARC-Target-URI` は、
    `url` で残すシークレットの値を置き換えたことを除いて `url`（MUST）。2 つの文書の行が同じ `record` を持ってよい（MAY）。
    `data:` URL の `url` はデータを持たない（MUST NOT）。最初のコンマまで（コンマを含めて）書き、その後は書かない。
  - 値の行: `document`（それより前の文書の行のもの）・`seq`（文書ごとに 0 から 1 ずつ）・`api`（`"Math.random"`・
    `"crypto.getRandomValues"`・`"crypto.randomUUID"`）・`caller` を持つ（MUST）。`caller` は call stack の中で
    HTTP か HTTPS の URL を持ついちばん内側の frame の URL（recorder 自身の frame を除く）から fragment を除いたもので、
    無ければ空の文字列（MUST）。
    `crypto.getRandomValues` の行だけが `bytes`（typed array の `byteLength`）を持つ（MUST・MUST NOT）。
  - `value` は、在るなら、スクリプトが受け取った値を変えずに（MUST）: `Math.random` は 0 以上 1 未満の number（読み戻すと同じ
    IEEE 754 の double）、
    `crypto.randomUUID` は正準形（小文字）の UUID、`crypto.getRandomValues` はちょうど `bytes` バイトの標準の base64
    （RFC 4648 の 4 節）。producer は値を残さないと決めたとき `value` を除いてよい（MAY）。行は呼び出しを記録し続ける。
    書くとおりの値が隠すシークレットの値の出現を持つときは、`value` を除く（MUST）。
  - producer は、ページのスクリプトが受け取る値を変えない（MUST NOT）。1 つの文書の値の行は recorder が呼び出しを見た順
    （MUST）。例外を投げた呼び出しには値の行を書かない（MUST NOT）。別々の文書の行は混ざってよい（MAY）。
  - 上限で値の行を残さなくても、記録を止めてもよく（MAY。数は定めない）、そうしたら `truncated` を `true` に（MUST）。
    値の行を残さないか、recorder が送った値が届かなかったと知ったなら、同じ文書の、同じ `caller` と `api` の後の値の行も
    全部残さない（MUST）。ある caller と関数の n 番目の行は、recorder が見たその n 回目の呼び出し。
  - `document` が `withheld` を持たないとき、`document` が名指す文書であったなら `withheld` の決まりが伏せる主フレームの
    文書の行と、そのフレームの中の文書の行を残さなくてもよく（MAY）、`snapshots` が、どの文書か分からないためにある時点を
    `"withheld"` と記録したときは、`document` が名指す文書を除く主フレームのすべての文書の行を残さなくてもよい（MAY）。
    どちらかの理由で残さなかったら `truncated` を `true` に（MUST）。
  - `url` と `caller` は、隠すシークレットの値の出現も、残すシークレットのそのままの値も持たない（MUST NOT）。
    置き換えは URL として（`WARC-Target-URI` と同じく URL のまま）で、`caller` をアーカイブしたレコードの URL から引ける。
  - 行はページ由来の記録である、と書いた。
- **`random-reading`（新しい節）:** 読み手は `random/recorder.js` を実行しない（MUST NOT）。replay する読み手は、記録した
  値をページのスクリプトに返してよく（MAY）、返すなら、文書 D の中でスクリプト S が関数 A を呼んだ n 回目の呼び出しに、
  `caller` が S・`api` が A の、D の n 番目の値の行の `value` を返す（SHOULD）。S は producer が `caller` を求めたのと
  同じく求める（自分の frame を除く、HTTP か HTTPS の URL を持ついちばん内側の frame の、取り込んだページがスクリプトに
  付けた URL。アーカイブしたレコードから出したスクリプトならそのレコードの URL。fragment を除き、無ければ空の文字列）。
  URL が残すシークレットを持っていたスクリプトはどの `caller` にも当たらず、読み手は自分の値を返す。
  例外を投げた呼び出しは数えない。そうした行・値が無いか、呼び出しに
  合わないときは、自分の値を返してよく（MAY）、それを記録した値として伝えない（MUST NOT）。`caller` を producer の申告
  として読まない（MUST NOT）。digest と署名が覆うのはパッケージの中の行だけ。アーカイブしたレコード以外のもの（ページが
  受け取るのを producer が見たもの）を読み手がページのスクリプトへ渡すことを認める、最初の節であることを書いた
  （behaviors・preload の節は実行を禁じる）。注記に、producer 自身のコード（behavior・preload）の呼び出しも記録され、
  replay では走らないので数えが遅れ、その後の呼び出しが別の呼び出しのために記録した値を受け取りうること、行の無いことや
  `truncated` が false であることは、ページがほかに値を引かなかったとは述べないこと（別サイトのフレームや worker）を
  書いた。注記「どの文書の行か」に、`url` は fragment を持たないが `document` の `url` や replay した文書の URL は
  持ちうること、値が全部届いたと確かめられなかったときは、行がその位置より後の呼び出しを記録していることがあることを書いた。
- **`document`:** ページ由来の記録に `random/values.jsonl` の行を足した（`document` が名指す文書から読んだものとして扱う）。
  文書を伏せたパッケージは `random/` の下のエントリを持たない。
- **`secret-values`:** 隠すシークレットの出現を URL として置き換える所に、`random/values.jsonl` の文書の行の `url` と
  値の行の `caller` を足した。置き換えない物に、`random/recorder.js` と `random/values.jsonl` の行の（`value` を除く）
  ほかの member を足した（`value` は置き換えず、除く）。残すシークレットをそのままの値で持たない所に、同じ `url` と
  `caller` を足した。
- **Introduction と Security and privacy considerations:** パッケージが運ぶ申告に乱数の値を足した。値はページが安全の
  ために使うもの（識別子・鍵）を含みうること、シークレットを渡された producer は `crypto` の値を残すのを避けるべきこと、
  パッケージを持つ者は誰でも値を読めることを書いた。文書を伏せたパッケージが持たない物に乱数の値を足した。伏せられた
  文書から残された文書へ移ったときの行を producer が残さなくてもよい場合を、`random-lines` の 2 つの理由に合わせた。
- **`behaviors-reading`:** 注記の「中身が実行可能なエントリはこれだけ」を、preload のスクリプトと `random/recorder.js` と
  並ぶものの 1 つ、に直した。

**なぜ。** 見せるものを乱数で選ぶページ（ヒーローの画像・広告・A/B の振り分け）は、replay のたびに別のものを選び、
取り込んだときの姿を見せない。選んだ値は取り込みのときにしか知りえず、WARC のレコードには無い。`resources` に載せれば、
値と、それを記録したコードも digest（と署名）に覆われる。

`random` を持たない、1.25.0 に対して書いたパッケージは、1.26.0 に適合しない。

## 1.25.0

BrowserHive が書くファイルを、開かずに名前で見分けられるようにした。名前の印は手がかりで、
適合を名乗るのは今までどおり `conformsTo` だけ。

- **呼び名（Conformance）:** この仕様のいずれかの版に適合するパッケージを `BrowserHive WACZ` と呼ぶ。
  それ以外の WACZ パッケージが何を持つかについて、この仕様は何も求めない。
- **パッケージの名前（新しい節 Package name）:** producer は BrowserHive WACZ に `.browserhive.wacz` で終わる名前を
  付けるのが望ましい（SHOULD）。`.wacz` で終わる別の名前でも適合は変わらない。WACZ 1.1.1 が求める拡張子 `.wacz` の前に印を置く形。
- **`archive/` の名前（Archive files）:** WARC ファイルは `data-NNN.browserhive.warc.gz` だけ（MUST。1.24.0 までは
  `data-NNN.warc.gz`）。`WARC-Filename` と索引の `filename` の決まりは形のまま、例を新しい名前に。
  WACZ 1.1.1 が gzip の WARC に求める拡張子 `.warc.gz` で終わる。
- **GZIP（Archive files）:** `archive/` の各 WARC ファイルは GZIP で圧縮する（MUST）。名前が `.warc.gz` で終わるので、
  WACZ 1.1.1 がその名前に求める圧縮を決まりにした（実装は前からそうしていたが、決まりが無かった）。
- **「Until this version」の直し:** 待ちの記録の注の「この版まで」を「1.7.0 より前は」に（1.7.0 から古くなっていた）。
- **適合は名前から推さない（Conformance declaration）:** 「`browserhive:capture` が在るだけで推してはならない」
  （MUST NOT）に、パッケージとその中のファイルの名前を足した。
- **WARC Profile 1.4.0:** `archive/` の WARC ファイルは BrowserHive WARC Profile 1.4.0 に適合し、warcinfo で
  その版を名乗る（1.4.0 は呼び名 BrowserHive WARC を定め、名前から推さないことを書いた版。レコードの決まりは 1.3.0 と同じ）。
- **後方互換ではない:** 1.24.0 向けのパッケージは WARC ファイルの名前が古く、WARC Profile 1.3.0 を名乗るので、
  1.25.0 に適合しない。

## 1.24.0

取り込みの節目のスクリーンショット（読み込みの後・behavior の後に、producer が撮ってよい、取り込んだページの画像）を
扱う版。画像そのもののレコード（`resource` と、それを名指す `metadata` の 1 組）は BrowserHive WARC Profile 1.3.0 が
定め、この版は、パッケージの側の決まりを定める: `archive/` の WARC が適合する版を 1.3.0 に上げ、スクリーンショットが
どうなったかを `browserhive:capture` の新しい必須の member `screenshots` で述べ、画像を残してはならないパッケージを決める。

- **`archive/` の WARC が適合する版:** BrowserHive WARC Profile 1.2.0 → 1.3.0（`archive-files`）。本文と参考文献が
  WARC Profile を指すリンクも 1.3.0 に替えた。
- **`screenshots`（`browserhive:capture` の新しい必須の member）:** `snapshots` と同じ並びの配列（MUST）。
  `"after-load"` の項目と、behavior を走らせた取り込みではその後に `"after-behaviors"` の項目を持ち、ほかの項目は
  持たない（MUST）。
  - スクリーンショットを持つ時点の項目は `stage`・`url`・`date`・`record`・`bytes` を持ち、`skipped` を持たない
    （MUST）。`url` は `resource` レコードの `WARC-Target-URI` で、索引を `url` と `date` で引ける。持たない時点の
    項目は `stage` と `skipped` だけ（MUST）。`skipped` は `disabled`（producer が撮る設定でない）・`secret`・
    `withheld`・`task-budget`・`failed` のどれかで、いくつも当てはまるときは、この並びで先に来るもの（MUST）。
  - パッケージは、項目が名指すスクリーンショットを全部持ち、どの項目も名指さないスクリーンショットを持たない（MUST）。
  - **スクリーンショットを 1 枚も持ってはならないパッケージ（MUST NOT）:** ① `settings.secrets` が空でない（隠す
    シークレットでも、残すシークレットでも）／② `settings.contentTypePolicies` が空でない／③ `document` が
    `withheld` を持つ／④ WARC が `action: no-archive` の withheld request のレコードを持ち、その `resourceType` が
    `Document`・`Image`・`Media` であるか、`resourceType` が無い／⑤ WARC が `truncated: url-policy` の
    body not kept のレコードを持ち、その `response` レコードを名指す trace の行の `resourceType` が `Document`・
    `Image`・`Media` であるか、行に `resourceType` が無いか、名指す行が無い。④・⑤ は応答が何だったかを問わない
    （⑤ は、body not kept のレコードがリダイレクトの中継のものでも当たる）。`document` の「中継だけに当たった
    方針は何も伏せない」とは別の線。
  - 3 つの語は `resourceType` の値と字のとおり比べる。ほかの語を使う browser の producer は、同じ要求を同じに扱う。
  - ある時点のスクリーンショットは、その時点の主フレームの文書を写す。その文書が伏せられるか、どの文書を写したかを
    producer が言えないなら、その時点のスクリーンショットを持たない（MUST NOT）。`snapshots` が `"withheld"` と
    記録する時点の項目は、`skipped` を持つ（MUST）。
  - producer は、browser が `Document`・`Image`・`Media` と伝えた要求に `urlPolicies` の `no-archive` か `no-body` の
    項目が当たった取り込みのスクリーンショットを残さない（MUST NOT）。browser は同じ要求を、場所によって別の語で
    伝えることがあるので（Chromium の字幕の要求は `Media` と `TextTrack`）、producer が読む報告のどれか 1 つが
    そう伝えれば足りる。その要求がどうなったかにも、取り込んだページのどこが出したかにも関わらない。
  - ④・⑤ と producer の決まりは、同じ取り込みを覆うわけではない。④・⑤ は、要求の種類をパッケージが示せないとき
    （`resourceType` が無い・trace の行が無い）にも当たる。逆に、producer がレコードを書かなかった要求（別サイトの
    フレームの中・応答が届かなかった `no-body` の要求・送る本文の無い応答が返った要求）と、レコードが別の語で
    呼んでいる要求は、パッケージを読む道具に見えない。そのとき項目は `"withheld"` を持つ。
  - 画像に写るのは viewport で、取り込みが手を入れた後のページ（何を取り除いたかは `dismissal`）。画像の大きさは
    WARC の `metadata` レコードが述べる（この版は、大きさを `settings.viewport` と等しいとは求めない）。
    スクリーンショットが、撮り始めたときの viewport・device pixel ratio・scroll の位置のままのページを写すことは
    WARC Profile 1.3.0 が求め、この版は、それが `settings` を正しいままにすることと、パッケージを読む道具からは
    見えないことを書いた。
  - producer は、自分の決めた時間でスクリーンショットを諦めてよく、1 枚を諦めたら、その取り込みの残りを試さなくて
    よい（MAY）。どれも `failed`。
  - この版に適合するパッケージが持つ項目は、上の 2 つの時点のものだけ。後の版は、別の種類の項目を足しうる。
  - スクリーンショットは `pages/pages.jsonl` にエントリを持たない。
- **`archive-files`:** スクリーンショットの `resource` レコードは、写しのものと同じく CDXJ 索引に現れ、鍵は
  `WARC-Target-URI` そのまま（`urn:browserhive:screenshot:` の URI）、行の JSON は `status` を持たない。
  `metadata` レコードは、現れることを求めない。
- **`document`:** ページ由来の記録にスクリーンショットを足した。文書を伏せる時点には、写しと同じくスクリーンショットも
  無い。文書を伏せたパッケージは、どの時点のスクリーンショットも持たない。
- **`urlPolicies` の表:** `no-archive` の行の「オリジンは応答した」を、応答が在ったとは言わない形（取り込みは
  要求を送らせ、パッケージはその交信のほかの何も保持しない）に直した。
- **`settings`・`snapshots`・`policies`・`secret-values`:** 写しとスクリーンショットも `maxTaskBytes` の線に
  照らすこと（残すと線を超えるものは残さない）を `settings` に書き、`snapshots` の `task-budget` の説明に
  スクリーンショットを足した。方針がスクリーンショットに何をするかは `screenshots` で定める、と書き、
  `contentTypePolicies` が空でないパッケージはスクリーンショットを持たない、と書いた。値の置き換えは文字と
  バイト列に働くもので、画像には出現が無いので、シークレットを渡されたパッケージはスクリーンショットを
  持たない、と書いた。
- **Introduction と Security and privacy considerations:** パッケージが運ぶ申告にスクリーンショットを足した。
  スクリーンショットが写すもの、条件が届かないもの（誰もシークレットと告げなかった値・スクリプトやスタイルシートや
  フォントの応答から描いたもの・スクリプトが小分けに取ってきて再生するメディア・producer に見えない要求）、
  条件が届きすぎるもの（見えない計測用の画像を 1 つ伏せただけで、どの取り込みにもスクリーンショットが無い・
  リダイレクトされただけの要求・メディア型の方針が在るだけ）、パッケージを読む道具に確かめられる範囲（パッケージが
  持つ印まで。producer を縛る決まりの全部ではない）を書いた。

**なぜ。** 画像は、文字のようには直せない。写しやログでは、シークレットの値を置き換え、伏せた文書の文字を省けるが、
ピクセルの中の値や、方針が伏せた画像は、見つけることも、そこだけ取り除くこともできない。パッケージに入れないと
決めたものを画像に入れない手は、画像を残さないことだけなので、残してはならない場合を決め、そのうちパッケージから
見える印を ①〜⑤ として挙げた。producer を縛る決まりはそれより広く、パッケージに跡を残さない要求にも及ぶ。
条件が 1 枚ごとでなく取り込みの全体を見るのは、どの画像がどの応答を写しているかを producer が言えないから。方針が
当たったかを応答でなく要求の時点で見るのは、producer が、応答が何だったかを、取り込んだページのどこででも
見られるわけではないから。

`screenshots` を持たず、WARC が 1.2.0 を名乗る、1.23.0 に対して書いたパッケージは、1.24.0 に適合しない。

## 1.23.0

取り込みの trace を、パッケージに入れるようにした。新しいエントリ `trace/events.jsonl` は、取り込みが始まりを見た
要求を、要求ごとに 1 行で持つ: いつ始まり、応答がどうで、どれだけ掛かり、どう終わったか。行の数と、上限で残さなかった
行の数は、`browserhive:capture` の新しい必須の member `trace` が述べる。`archive/` の WARC が適合する版は
BrowserHive WARC Profile 1.2.0 のまま。

- **`trace`（`browserhive:capture` の新しい必須の member）:** `lines`（`trace/events.jsonl` の行の数。MUST）と
  `dropped`（producer が作って残さなかった行の数。無ければ 0。MUST）。残さなかった行はエントリに跡を残さないので、
  間の抜けた trace かどうかを述べる場所はここ。
- **`trace-directory`（新しい節）:** `trace/events.jsonl` は必須（MUST）。`resources` に載せ（MUST）、JSON Lines で
  書く（MUST）。行が 0 でも空のファイルで置く（MUST）。ZIP の中では、ほかの文字のエントリと同じく圧縮してよい（MAY）。
- **`trace-lines`（新しい節）:** 各行は `profile`（`"browserhive:trace/1"`）・`kind`（`"request"`）・`id`・`hop`・
  `url`・`method`・`startedAt`・`ms`・`outcome` を持ち（MUST）、`dpr`・`urlCut`・`resourceType`・`initiator`・
  `response`・`timing`・`durationMs`・`encodedBytes`・`error`・`endUnobservable`・`record` を持ちうる。
  `outcome` は `finished`・`redirected`・`failed`・`pending`・`not-archived`・`denied`・`evicted` のどれか（MUST）。
  - 1 行 = 1 つの要求。リダイレクトは段ごとに別の行で、同じ `id` の行は `hop` の昇順・重なり無し（MUST・MUST NOT）。
  - 並びは producer が行を作った順（MUST）。時刻の順は求めない。記録を止めるまでに始まりの届いた要求と、送らせなかった
    要求の行を、上限で残さなかった行を除いて全部持つ（MUST）。
  - `record` は `archive/` の `response` レコードを名指し（MUST）、その行の `startedAt` はそのレコードの `WARC-Date` と
    1 文字ずつ同じ（MUST）。2 つの行が同じ `record` を持たない（MUST NOT）。レコードの無い交信の行は `record` を
    持たない（MUST NOT）。`dropped` が 0 なら、どの `response` レコードも、いずれかの行が名指す（MUST）。
  - `outcome` が `not-archived`・`denied` の行は、`initiator`・`response`・`timing`・`durationMs`・`encodedBytes`・
    `record` を持たない（MUST NOT）。残さないと決めた交信の応答の status・大きさ・掛かった時間を、trace から
    読めるようにしないため。並びから読めることが 1 つ在る、とも書いた: `no-archive` に当たった要求がリダイレクトされ、
    次の段を方針が伏せないとき、次の段の行（同じ `id`・次の `hop`）から、リダイレクトされたことと行き先が読める。
  - `error` は `failed` の行に在り（MUST）、ほかの行に無い（MUST NOT）。`endUnobservable` は `pending` の行にだけ
    （MUST NOT）。`durationMs` は `finished`・`redirected`・`failed` の行にだけ、`encodedBytes` は `finished` の
    行にだけ（MUST NOT）。`urlCut`・`endUnobservable`・`fromCache` は、在れば `true`（MUST）。
  - `url` は切ってよく（MAY）、切った行は `urlCut` を持つ（MUST）。`url` と `initiator` の `url` は、`data:` の URL の
    データを持たない（MUST NOT）。`data:` の URL が行の `url` のときは `urlCut` を持つ（MUST）。
  - 上限で行を残さなくてよく（MAY）、残さなかった数は `trace` の `dropped` で述べる（MUST）。
  - `url`・`initiator` の `url`・`error` は、隠すシークレットの値の出現も、残すシークレットのそのままの値も
    持たない（MUST NOT）。
  - 時計が 3 つ在ること（`startedAt` は browser の壁時計、`durationMs` と `timing` は browser の単調な時計の差、
    `ms` はログの行と同じ軸）と、長さが producer の止めていた時間を含むことを書いた。
- **`trace-reading`（新しい節）:** 読み手は、アーカイブされたページの一部として、行から作った応答を配らず、行から
  組み立て直した要求を見せない（MUST NOT）。`initiator` を
  producer の申告として読まない（MUST NOT）。digest と署名が覆うのはパッケージの中の行だけで、答えや画面に出る行は
  その写しであることを書いた。
- **`secret-values`:** 隠すシークレットの出現を置き換える所と、残すシークレットをそのままの値で持たない所に、
  trace の行の `url`・`initiator` の `url`・`error` を足した。置き換えない物に、trace の行のほかの member を足した。
  trace の行の `url` と `initiator` の `url` は文字として置き換え、結果が URL のままとは限らないことを書いた。
- **`urlPolicies` と `document`:** `deny`・`no-archive` の要求についてパッケージが持つ物に、trace の行を足した
  （「リクエストの記録のみ」を、WARC の中の記録と trace の行に）。`document` の `withheld: "no-archive"` の説明も、
  持たないのは文書を運んだ応答と本文で、withheld request のレコードと trace の行は在る、と直した。
- **Introduction と Security and privacy considerations:** パッケージが運ぶ申告に trace を足した。trace が運ぶ URL
  （方針が伏せた要求と、応答の届かなかった要求のものを含む）、伏せた要求の行が述べる範囲、シークレットを置き換える
  範囲、`initiator` が取り込んだページの述べたことであること、写しは署名の下に無いことを書いた。

**なぜ。** WARC のレコードは、残した交信がいつ始まったかを述べるが、どれだけ掛かったか、取り込んだページの何がそれを求めたかは
述べず、取り込みを止めたときにまだ応答の届いていなかった要求は持たない。アーカイブの中のページに何かが欠けているとき、
読み手が要るのは「その要求は出されなかったのか、失敗したのか、まだ途中だったのか」で、それは BrowserHive の答えにしか
無かった。`resources` に載せれば、行も digest（と署名）に覆われる。行は BrowserHive の答えの `trace.lines` と同じで、
違いは各行の `profile` だけ。

`trace/events.jsonl` と `trace` を持たない、1.22.0 に対して書いたパッケージは、1.23.0 に適合しない。

## 1.22.0

シークレットのどれを WARC に残すかを `settings` の必須の member にし、シークレットの値の扱いを
パッケージの全部のファイルについて定め直した。`archive/` の WARC は BrowserHive WARC Profile 1.2.0 に適合する。
シークレット・隠すシークレット・出現・redacted のレコード・文字の本文の語は、WARC Profile の定義を指す。

- **`settings.secretArchive`（object・必須）:** 名前 → `"keep"`。無ければ `{}`。名前は `settings.secrets` の部分集合（MUST）。
  ここに名前のあるシークレットが残すシークレットで、ほかは隠すシークレット。producer は値を `secrets` と `secretArchive` に書かない（MUST NOT）。
- **新しい節 `secret-values`:** 断る要求（`secret-requests`）・隠すシークレット（`hidden-secret-values`）・
  残すシークレット（`kept-secret-values`）の 3 つの子の節を持つ。
- **断る要求（MUST）:** 隠すシークレットに 8 文字より短い値を渡す要求、取り込みの URL に隠す値の出現がある要求、
  隠すシークレットを持ち `storage/origins.jsonl` を持たせることになる要求。隠すシークレットを持つパッケージは
  `storage/origins.jsonl` を持たない（MUST NOT）。
- **隠すシークレット:** パッケージのどのファイルも、値の出現を持たない（MUST NOT）。WARC Profile が言えるのは 1 本の
  ファイルの中だけなので、ここで全部のファイルに広げた。パッケージが記録する URL（`document.url`・`completeness` の
  URL・`axtree.jsonl` の行とノードの `url`・CDXJ の `url` と鍵・写しの URL）は値を `***` に置き換えた形で、結果は URL のまま
  （scheme が無くなるときは元の scheme とコロンを前に書き、それでも URL にならないときは scheme とコロンと `***` だけ）。
  ページの文字と題・ツリーの名前と値・ログの行の `msg` と `data` も置き換える。WARC の外でほかに置き換えるものは無く
  （`source`・`behaviors/runtime.js`・`variables`・`urlPolicies`・`tls` の host・`storage` の origin・member の名前）、
  そこに出現を書くことになる取り込みは、パッケージを作らない（MUST NOT）。
- **Cookie:** WARC Profile が隠すシークレットの値として扱う cookie の値は、応答が届いた瞬間から、この節が置き換えさせる所で
  置き換える（MUST）。それより前に受け取ったものや書いたもの、取り込みの要求から写すもの、置き換えないものは、その値を
  持っていることがある。
- **残すシークレット:** 値は写しのレコードを除く `request`・`response`・`metadata` のレコードと、交信と文書の URL に残る。
  取り込みの URL にあれば、1 行目の `url`・`mainPageURL` と、その URL を書くときの `warcinfo` の `description`・
  `datapackage.json` の `title` にも残る。写しとその URL・ページの文字と題・ツリーのノードの `name`・`value`・`url`・
  ログの行の `msg` と `data` は、そのままの値を持たない（MUST NOT。長さに関わらず）。隠す値でもある分は、隠す側の決まりが先。
- **`completeness`:** `truncated: secret` の本文は未完了に数えない（MUST NOT で列挙しない）。`truncated` の表に `secret`。
- **方針の照合:** 値を置き換える前の URL に当てる。`***` を持つ URL に当てた結果を、取り込みがしたこととして受け取らない
  （読み手への MUST NOT）。
- **直した文:** `behaviors/runtime.js` の「値はどこにも記録されない」（ソースに値を書かない MUST NOT に）、ログの行の
  「パッケージのどこでも」「他のどの member にも」（`msg` と `data` の MUST NOT に。短い残す値は `level` などの決まった字と
  ぶつかる）、Security の「wire を渡ったバイト列」「そのとき WARC に入る」。

**なぜ。** 1.21.0 までの `settings.secrets` は「値はパッケージのどこにも現れない」と書き（MUST NOT）、Security は
「behavior が値を送れば WARC に入る」と書いていて、両立しなかった。実物は送った値を WARC に生のまま残していた。
もう 1 つ、ページ一覧の 1 行目の URL の MUST も、要求の URL に値があると `settings.secrets` の MUST NOT と両立しなかった。

`secretArchive` を持たない、1.21.0 に対して書いたパッケージは、1.22.0 に適合しない。

## 1.21.0

取り込みの間に renderer が落ちた、主文書以外の target を、`completeness` の必須の member にした。

- **`completeness`:** `crashedTargets`（array of object・必須）を足した。項目は `type`（必須）・`url`・`status`（必須）で、`type` と `status` はブラウザ自身の語のまま。
  `complete` は 4 つの配列がすべて空のときだけ `true` になる。
- **`url` を省く条件:** `url` に最初に当たる `urlPolicies` の項目の action が `no-archive` か `deny` のときと、`document` が `withheld` を持つとき（MUST）。
- **整列:** `url`、`type`、`status` の順（MUST）。`url` の無い項目を前に置く。

**なぜ。** 別サイトの iframe は自分の renderer プロセスを持つので、それが落ちても取り込みは終えられる。
しかしスクリーンショットのその場所に写るのは Chromium が描く灰色の枠で、画像の中の絵なのでアーカイブを読む道具には読めない。パッケージを証拠として読む人は、
ページの一部が取り込みの間に死んだことを、ファイルだけから知れなければならない。

`crashedTargets` を持たない、1.20.0 に対して書いたパッケージは、1.21.0 に適合しない。

**訂正（2026-11-07、公開と同じ日）:** `crashedTargets` の説明で、スクリーンショットのその場所を「空の枠」と書いたのは誤りだった。実物の取り込みの PNG には、Chromium が描く灰色の枠が写る。説明の文を直した。規範の文は変えていないので、版の数も変えない。

**訂正（2026-11-07、公開と同じ日）:** 整列の MUST は比べ方を定めていなかった。URL の 3 つの配列と `crashedTargets` を、コードポイント順と定めた。BrowserHive v28.0.0 は `crashedTargets` だけを言語の辞書順（`localeCompare`）で並べていて、機械の言語と ICU の版で並びが変わりえたため。締める向きの訂正だが、1.21.0 を名乗るパッケージはこの日に出たばかりで、確かめた物の `crashedTargets` は 0〜1 行で並びが無いので、版の数は変えない。

## 1.20.0

取り込みが送った `User-Agent` を、`settings` の必須の member にした。

- **`settings`:** `userAgent`（string・必須）を足した。要求が指定した値を解決した後の値で、指定が無ければブラウザ自身の値。
  `mainPageURL` を `WARC-Target-URI` に持つ `request` レコードは、どれもこの値を `User-Agent` ヘッダに持つ（MUST）。
  ページ自身のスクリプトが出す要求と、service worker の要求には掛からない。`browser` の節は変えない。

**なぜ。** `settings` は効いていた解決後の値を記録する節なのに、送った `User-Agent` はどこにも無かった。`User-Agent` は
オリジンが返すものを変える（`HeadlessChrome` を含む字に 404 を返すサイトがある）ので、パッケージを証拠として読む人は、
何と名乗って取ったかを言えなければならない。`request` レコードを読めば分かるが、レコードを 1 本ずつ読まずに言える場所が
無く、記録と実際の食い違いを見つける手立ても無かった。

`userAgent` を持たない、1.19.0 に対して書いたパッケージは、1.20.0 に適合しない。

## 1.19.0

取り込みのログを、パッケージに入れるようにした。新しいエントリ `logs/capture.jsonl` は、取り込みが
走っている間に producer（`browserhive`）・behavior（`script`）・取り込んだページ（`page`）が書いた行を、
パッケージを組んだ時点まで持つ。

- **`logs-directory`（新しい節）:** `logs/capture.jsonl` は必須（MUST）。`resources` に載せ（MUST）、
  JSON Lines で書く（MUST）。行が 0 でも空のファイルで置く（MUST）。
- **`logs-lines`（新しい節）:** 各行は `profile`（`"browserhive:log/1"`）・`at`（producer が受け取った
  時刻）・`ms`（取り込みの始まりからのミリ秒。0 以上の整数）・`source`（`script`・`page`・`browserhive`）・
  `level`（`debug`・`info`・`warn`・`error`）・`msg` を持ち（MUST）、`dpr`（`devicePixelRatios` の要素。
  読み込みの外の行には無い）・`script`・`data`・`truncated` を持ちうる。`script` は `source` が `script`
  の行にだけ在り（MUST・MUST NOT）、値は `settings.behaviors` の `id`（MUST）。行は受け取った順で、
  `ms` は減らない（MUST・MUST NOT）。パッケージを組むまでに受け取った行をすべて持ち（MUST）、その後の
  出来事（保管庫に置く・置いた後の検査）は入らない。切った行は `truncated: true`（MUST）。上限で行を
  残さなかったときは、残さなかった最初の行の場所に、その行の `at`・`ms` で、数と理由を述べる
  `browserhive` の行を置く（MUST）。`document` が `withheld` を持つときは `page` の行を置かず
  （MUST NOT）、数と理由を述べる `browserhive` の行を置く（MUST）。シークレットの値は、どの member にも、
  `data` のどの深さ（鍵も）にも、長さに依らず置かない（MUST NOT）。
- **`logs-reading`（新しい節）:** 読み手は行を実行しない（MUST NOT）。`page` の行を producer の申告と
  して読まない（MUST NOT）。`script` の行もページが書ける（行の通り道が main world に在る）ことを書いた。
- **`document`:** ページ由来の記録に、ログの `page` の行を足した。`page` の行は時点ごとに読む物ではなく、
  `document` が名指す文書から読んだものとして扱う。
- **Introduction と Security and privacy considerations:** 「読み手はログを持たない」を直した。ログが
  運ぶページの文字、シークレットを置き換える範囲、`page` の行の決まりが `document` の文書しか見ない
  ことを書いた。

**なぜ。** 取り込みのログは BrowserHive の機械に残り、機械と共に消えていた。behavior が何をしたか、
ページがどんな誤りを出したか、取り込みが何を待ったかは、アーカイブの中のページが思っていたものと違う
ときに読み手が要るのに、パッケージには無かった。`resources` に載せれば、ログも digest（と署名）に
覆われる。行は BrowserHive の答えの `log.lines` と同じで、違いは各行の `profile` だけ。

`logs/capture.jsonl` を持たない、1.18.0 に対して書いたパッケージは、1.19.0 に適合しない。

**訂正（2026-11-04、公開と同じ日）:** `logs-lines` に「`snapshots` がある時点を `withheld` と記録した取り込みでは、`document` が `withheld` を持たなくても `page` の行を全部残さなくてよい（MAY。行はどの文書が書いたかを名乗らない）」を足し、Security の段落を合わせた。残さなかった数と理由の行（MUST）はそのまま、版の数も変えない（緩めただけなので、これまで適合していたパッケージはそのまま適合する）。

## 1.18.0

ページ一覧（`pages/pages.jsonl`）の最初の行を、取り込みを求められた文書にした。写しの行は、その後に続く。

- **`pages`:** 最初の行は文書の行（MUST）。`url` は取り込みを求められた URL を URL Standard の
  serializer で書き、fragment を除いたもの（MUST）。これは文書のための最初の要求の URL で、path が空なら
  末尾の `/` が付く。`ts` は取り込みの開始。`stage` を持たない（MUST NOT）。`id` は互いに違う（MUST）。
  `title` と `text` は、behavior の後に `document` が名指す文書から読む。写しがあれば、その後に写しごとに
  1 行を `snapshots` の順に（写しの行の決まりは 1.17.0 と同じ）。`mainPageURL` は、いつでも最初の行の
  `url`（MUST）。
- **`document`:** 伏せたとき（`withheld`）、文書の行は `text` と `title` を持たない（MUST NOT）。
  理由を `textWithheld` に書いてよい（MAY）。1.17.0 は、写しが無いときの 1 行にだけ当てていた。
- **注記:** 「なぜ最初の写しを main page にするのか」を外し、「なぜ最初のエントリを文書にするのか」と
  「読み手が最初に開くエントリ」を足した。

**なぜ。** 写しは頁の script を除いた DOM なので、script が出す絵（アニメーションの後に置かれる
静止画など）が、写しに無いことがある。1.17.0 では写しを持つパッケージの一覧に文書の行が無く、記録した
応答を script を動かして開く入口が、一覧から消えていた（Jira CAPTURE-29・CAPTURE-48）。1.17.0 は
「読み手は `mainPageURL` を最初に開く」を理由にしていたが、ReplayWeb.page 2.5.0 は `mainPageURL` を
読まず、一覧を新しい順に並べる。

写しを持つとき写しの行だけを並べる、1.17.0 に対して書いたパッケージは、1.18.0 に適合しない。

## 1.17.0

取り込みの時点ごとの文書の写しを、ページとして開けるようにした。写しの WARC のレコードの決まりは
[BrowserHive WARC Profile 1.1.0](https://uraitakahito.github.io/browserhive-warc-spec/1.1.0/)
の節 `snapshots` に在る（`resource` と `metadata` の組。`WARC-Target-URI` は
`urn:browserhive:snapshot:<時点>:<文書の URL>`）。

- **`snapshots`（必須）:** `browserhive:capture` に足した配列。`after-load` の項目と、behavior を
  走らせたときはその後に `after-behaviors` の項目。写したら `stage`・`url`・`date`・`record`
  （山括弧の無い URI）・`bytes`・`secretsReplaced`、写さなかったら `stage` と `skipped`
  （`withheld`・`too-large`・`task-budget`・`failed`）。
- **`pages`（新しい節）:** 写しが在れば、写しごとに 1 行を `snapshots` の順に（`url` と `ts` は
  写しの `WARC-Target-URI` と `WARC-Date`、`stage` を持ち、`id` は互いに違う）。写しが無ければ、
  これまでどおり要求の URL の 1 行。写しが在るとき、`mainPageURL` は最初の行の `url`（MUST）。
- **索引（`archive-files`）:** 写しの `resource` は CDXJ に載せる（MUST）。行の鍵は
  `WARC-Target-URI` そのまま（MUST）、`status` は書かない（MUST NOT）。
- **`document`:** ページ由来の記録に写しを足した。記録は時点ごとに読み、`withheld` の決まりは
  時点ごとの文書に当てる（伏せる時点は写さず、`skipped` は `withheld`）。
- **WARC Profile の版:** `archive/` の WARC は BrowserHive WARC Profile 1.1.0 に適合し、
  `conformsTo` で 1.1.0 を名乗る（MUST）。

**なぜ。** behavior が頁の中で検索の結果を描くと、その結果は URL も文書も持たず、replay は
起点の頁を開き直すだけで結果を出せなかった。写しを時点ごとのページにすれば、replay を変えずに、
検索前と検索後を一覧の 2 行として開ける。

`snapshots` を持たない、1.16.0 に対して書いたパッケージは、1.17.0 に適合しない。

## 1.16.0

WARC のレコードそのものへの決まりを、新しい仕様
[BrowserHive WARC Profile 1.0.0](https://uraitakahito.github.io/browserhive-warc-spec/1.0.0/)
（[browserhive-warc-spec](https://github.com/uraitakahito/browserhive-warc-spec)）へ移した。
節 `payloads`（`response-payloads`・`request-payloads`）・`records-of-bodies-not-kept`・
`records-of-withheld-requests` は 1.16.0 から消した。`archive-files`・`windows`・
`replay-constraints` は分け、WARC の 1 本だけで読める決まり —— 各ファイルの先頭の `warcinfo`、
レコードがファイルをまたがないこと、1 つの交信が同じファイルに入ること、開かなかったウィンドウの
記録の形、response のペイロードが HTTP/1.1 形であること —— を移した。

`archive-files` に足した: `archive/` のどの WARC ファイルも BrowserHive WARC Profile 1.0.0 に
適合し、その `warcinfo` の `conformsTo` で 1.0.0 を名乗らなければならない（MUST）。
`WARC-Filename` が `archive/` を付けない名前であること（MUST）と、WARC Profile が定める
`metadata` レコードを CDXJ 索引に載せなくてよいことは、ここに残した。

`completeness` に、WARC Profile の `truncated` の値と `settings` の上限・方針の結び付き
（`too-large` は `maxResponseBytes`、`task-cap` は `maxTaskBytes`、`url-policy` は
`urlPolicies` の `no-body`、`content-type` は `contentTypePolicies`）と、どの値の URL が
どの一覧に載るかを書いた。`urlPolicies` に、止めた要求の記録の `pattern` は項目の `pattern` を
ここに現れるとおりの綴りで書かなければならない（MUST）ことを書いた。

**なぜ。** WARC の決まりが WACZ Profile の中にあると、WACZ から取り出した WARC は、自分が
どの決まりに従って書かれたかを言えない。WARC 自身が `warcinfo` で仕様の版を名乗れば、WARC の
1 本だけを手にした読み手も BrowserHive の決まりに辿り着ける。

WARC ファイルが BrowserHive WARC Profile を名乗っていない、1.15.0 に対して書いたパッケージは、
1.16.0 に適合しない。

## 1.15.0

`settings` に `variables`（必須・object）と `secrets`（必須・array of string）を足した。
`variables` は、behavior が読むために要求が渡した値を名前ごとに持つ（値は文字列）。`secrets` は、
要求が秘密として渡した値の名前だけを名前順に持つ。シークレットの値はパッケージのどこにも
現れてはならない（MUST NOT）—— `settings` にも `behaviors/runtime.js` にも、他のどの member や
エントリにも。要求が何も渡さなかったときも、どちらも在らなければならない（MUST。空の object と
空の配列）。

`behaviors/runtime.js` の規定に足した: producer は runtime を評価した後、runtime が定めた関数を
引数つきで呼んでよい（MAY）。その呼び出しと引数はソースではなく、記録しない。Security and privacy
considerations に、シークレットはページからは隠せず（main world）、behavior がネットワークへ
送れば WARC に残ることを書いた。

**なぜ。** 検索語のような値をクロールごとに behavior へ渡せるようにすると、同じコードが違う値の
下で走る。どの値で走ったかはコードからは分からないので、パッケージが値を持たなければならない。
一方、認証に使う値は記録してはならないが、behavior がパッケージの持たない何かを読んだことは
読み手に分からなければならない —— だから名前だけを残す。値をソースに埋めると `runtime.js` が
取り込みごとに変わり、シークレットも一緒に記録されるので、runtime は定数のまま、値は引数で渡す。

`variables` と `secrets` を持たない、1.14.0 に対して書いたパッケージは、1.15.0 に適合しない。

## 1.14.0

節 `archive-files`（Archive files）を足した。`archive/` ディレクトリは `data-NNN.warc.gz`
（10 進 3 桁・`000` から飛びなく）という名前のファイルだけを持たなければならない（MUST）。
各ファイルは、`WARC-Filename` が自分の名前である `warcinfo` レコードで始まらなければならない
（MUST）。レコードはファイルをまたいではならず（MUST NOT）、1 つの交信の `response`・
`request`・`metadata` は同じファイルに在らなければならない（MUST）。producer は、いまの
ファイルが `settings.limits.maxWarcBytes` 以上なら、次の交信を書く前に新しいファイルを
始めなければならない（MUST）。したがって最後以外のファイルは `maxWarcBytes` 以上で、超えるのは
交信 1 つ分まで。CDXJ の `filename` は `archive/` からの相対（MUST）。

`settings.limits` に `maxWarcBytes`（必須・整数・バイト）を足した。本文の上限ではなく、
ファイルを切り替える大きさ。

**なぜ。** リンクを辿る取り込みではクロールの間ずっと記録が続き、1 本の WARC が際限なく育つ。
育った 1 本は一部だけ読むことも検証することも、途中で落ちたとき一部だけ残すこともできない。
WARC の世界の慣習（Heritrix・Browsertrix Crawler の既定はどちらも 1 GB）どおり、大きさで
切り替えて索引の `filename` で繋ぐ。

`archive/data.warc.gz` を持つ、1.13.0 に対して書いたパッケージは、1.14.0 に適合しない。

## 1.13.0

節 `payloads`（Payloads）を足した。`response` レコードの payload は、サーバが送ったバイト列から
content-coding だけを外したもの、`request` レコードの payload は、ブラウザが送ったバイト列で
なければならない（MUST）。文字の本文を、ある文字符号から別の文字符号に変換してはならない
（MUST NOT）。`data:` URL の payload は、URL が運ぶデータを復号したもの。

本文をバイト列として得られないときは、文字から組み直した本文を保存してはならず（MUST NOT）、
本文なしで記録する。これまで仕様が形を定めていなかった、本文を持たずに記録したレスポンスの
`metadata` レコード（body not kept のレコード）を定めた。`WARC-Refers-To` で `response`
レコードを指し、`truncated`（必須）と `encodedDataLength`（任意）を持つ。`truncated` の値は
`too-large`・`task-cap`・`url-policy`・`content-type` と、新しい `not-intercepted`
（本文は wire を渡ったが、バイト列として得られなかった）。サイズ上限で落とした本文の
`response` レコードは `WARC-Truncated: length`、取り込めなかった本文のものは
`WARC-Truncated: unspecified` を持つ。

`completeness` に `uninterceptedUrls`（必須・整列）を足し、`complete` は 3 つの配列が
すべて空のときだけ `true` とする。

**なぜ。** ブラウザは文字の本文を文字に読み替えてから道具に渡す。BrowserHive は v19 まで、
それをすべて UTF-8 で書き戻していたので、Shift_JIS で送られた本文（文書・CSS・script が読んだ
text）と、charset の無い文字の本文を script が読んだもの（ブラウザは windows-1252 として読む）は、
サーバが送ったことのないバイト列でアーカイブされ、payload digest もそのバイト列のものだった。
e-Gov 法令検索の取り込みでは、同じ CSS が `@import` では正しく、`fetch()` では化けた写しで
残っていた。

そうして書き換えた本文を持つ、1.12.0 に対して書いたパッケージは、1.13.0 に適合しない。

## 1.12.0

取り込みは、ページに新しいウィンドウやタブを開かせてはならない（MUST NOT）と定めた。
求めたのがページ自身の script でも、その中のフレームでも、取り込みのリクエストが運んだ
script でも同じで、ページへの答えは browser が popup を止めたときと同じになる
（`window.open` は `null`、link や form は何も開かない）。

ページが求めた 1 回ごとに、WARC の `metadata` レコード（window not opened のレコード）を
書く。`WARC-Target-URI` はウィンドウが読み込むはずだった URL、本文は `window: not-opened`
（必須）、`windowName`（任意。名指ししない遷移では置かない）、`target`（任意。`page` か
`iframe`）。このレコードは `urlPolicies` に当たるかどうかに関わらず書き、`action` を持たない。
withheld request のレコードとして数えてはならない。それでもウィンドウが開いた取り込みは、
パッケージを作ってはならない（MUST NOT）。

あわせて、`deny` の届く範囲から「ページが開くウィンドウ」を外した。ウィンドウは開かないので、
項目が届くべきウィンドウが無い。

**なぜ開かせないのか。** BrowserHive は v18.0.1 まで、ページで script を評価するたびに
ユーザー操作の印（user activation）をページに渡していた。印を持つページは popup blocker を
通せるので、取り込みのスクリプトや、評価の後のページの timer がウィンドウを開いていた。
開いたウィンドウのリクエストは相手に届き、パッケージのどこにも現れず、`session: "shared"`
では取り込みのたびに 1 枚ずつ残った。印を渡さなければ browser が断るので、開かせずに
求めたことだけを残す。

ウィンドウが開いた取り込みが 1.11.0 に対して書いたパッケージは、1.12.0 に適合しない。

## 1.11.0

`deny` の項目は、取り込みが起こす**すべての**リクエストに働くと定めた。主フレームの遷移
（サーバのリダイレクトの先と、script が始めた遷移を含む）、フレーム（別サイトのものを含む）、
dedicated worker と service worker、ページが開くウィンドウ。文書そのもののリクエストを
断ったときは、`document` が `withheld: "deny"` を名乗り、`url` は断った URL になる。
最初の遷移を断った取り込みと、`deny` に当たる WebSocket を開いた取り込みは、パッケージを
作ってはならない（MUST NOT）。前者は読み込み後の待ち（`settle`）が走らず、後者は
handshake を止める手段が無い。

あわせて、`urlPolicies` の `pattern` の当て方を仕様に書いた。URL 全体に当て、特別な字は
`*` だけで、大文字と小文字を区別する。withheld request のレコードには任意の欄 `target`
（`page`・`iframe`・`worker`・`service_worker`）を足し、`deny` のレコードは、ページの
どの部分がリクエストを出したかに関わらず書くと定めた。

**なぜ届く範囲なのか。** BrowserHive は v17.0.0 まで、`deny` を Chrome の
`Network.setBlockedURLs` に任せていた。この仕組みは、描画の process がページの部分資源を
取りに行く前にしか照らさない。そのため遷移（直接・リダイレクトの先・script の遷移）、
popup、別サイトのフレームの中、dedicated worker のリクエストは相手に届き、archive は
それでも `action: deny` と名乗っていた。

文書に `deny` の項目が当たる 1.10.0 のパッケージは、1.11.0 に適合しない。

## 1.10.0

`document` を足した。パッケージの文字（`pages/pages.jsonl` の `text`）・題（同じ行の
`title` と `datapackage.json` の `title`）・アクセシビリティツリーを、**どの文書から読んだか**
を名乗る必須の member で、値は `url` と、伏せたときだけの `withheld`（`url-policy`・
`content-type`・`no-archive`・`unattributed`）。その文書の本文を方針が archive に入れな
かったときは、これらの記録を持ってはならない（MUST NOT）。ツリーの `url` は `document.url`
と等しくなければならない。privacy の節の「ツリーの文字は既に WARC の本文にあるので、新たに
晒すものは無い」を直し、決まりが文書の単位でしか働かない限界（副資源の中身は描画に入る）を
書いた。

**なぜ文書なのか。** これらの記録はネットワークではなく描画されたページから読むので、WARC
の本文は縛らない。方針で本文を省いても、同じ本文から作った文字・題・ツリーは残りえた。
しかも「主文書」は要求した URL の文書とは限らない —— サーバのリダイレクトやページ自身の
遷移が文書を置き換える。BrowserHive は 2026-09-25 まで、主文書を要求の URL の文字列で
探していて、末尾の `/`・リダイレクト・遷移・`no-archive` のとき、保存しないよう頼まれた
ページの文字を書いていた。題とツリーは、方針を見ずに常に書いていた。

新しい member は必須なので、1.9.0 に対して書かれたパッケージは 1.10.0 に適合しない。

## 1.9.0

`completeness` に載せてはならないものを広げた。`urlPolicies` の `no-body` で省いた本文を、
content-type フィルタで省いた本文と並べて挙げ、**方針で省いた本文は大きさに関係なく**
`truncatedUrls` に載せない、と明記した。`no-body` の注記も同じ内容に直した（「他の欠けて
いる本文と同じ形で報告される」は、上限で落とした本文と同じ扱いに読めた）。

**なぜ大きさに関係なくなのか。** 方針で省いた本文は、取り込みがそもそも取りに行かなかった
もので、上限で落とされたはずがない。上限で落としたと報告すれば、要求者が保存しないよう
頼んだ本文を、上限を上げれば取り戻せると読み手に伝えることになる。BrowserHive は
2026-09-25 まで、上限を超える大きさの本文でこれを取り違えていた —— 方針で省いた本文を
`truncated: too-large` と記録し、`truncatedUrls` に載せていた。

URL の方針で省いた本文を `truncatedUrls` に載せたパッケージは、1.8.0 には適合しえても
1.9.0 には適合しない。content-type の方針で省いた本文を載せたパッケージは、1.8.0 にも
適合していなかった。

## 1.8.0

`preload` ディレクトリを定め、`browserhive:capture.settings` に `preload` を足して
必須にした。リクエストが持ち込み、**遷移の前に、すべてのフレームで**走らせたスクリプトの
記録。`behaviors` の語彙はそのままで、あちらは読み込み後・主フレーム・1 回のコードを指す。

**なぜ behaviors に足さず、2 つ目のディレクトリにしたのか。** 読み手が「このコードは何を
見えたか、何回走ったか」と問うたとき、答えが両者で違うからである。behaviors のコードは
ページが読み込まれた後に主フレームで 1 度だけ走り、何を判断したかを報告できる。preload の
コードはページ自身の script より前に、サブフレームを含むすべてのフレームで、遷移のたびに
走り、**報告する手段を持たない**。1 つの一覧に混ぜたパッケージは、どちらの問いにも
答えられなくなる。

**報告できないからこそ、`settings.preload` が必須になる。** behaviors は走れば報告を残すが、
preload は走っても何も残さない —— パッケージが「何が持ち込まれたか」を述べなければ、
持ち込まれなかったのと区別が付かない。空の配列が「1 本も持ち込まれなかった」を述べる。

`preload/scripts.jsonl` が無いことと `settings.preload` が空であることは、合わせて 1 つの
主張として扱う。片方だけを持つパッケージは適合しない —— 2 つが食い違ったとき、どちらが
正しいのか誰も言えないため。

`id` が項目の名前を決めてはならない規則は、リクエストが持ち込む behavior と同じ。名前は
送った側が決めたもので、制約が無い。

---

## 1.7.0

`browserhive:capture` に `settle` を足し、必須にした。読み込み後の待ちがどう終わったか ——
ページが静まって終わったのか、まだ動いているうちに期限で終わったのか —— の、パッケージ
自身の申告。`storage` の `profile` は `browserhive:storage/2` のまま。

**取り込みは、ページをいつ撮ってよいかを決めなければならず、どの決め方も賭けになる。**
固定の間は揃っていたページから時間を奪い、揃っていないページには足りない。合図で終える
待ちは、合図より先に期限に当たることがある。今までのパッケージは、そのどれが起きたかを
言えなかった。「ページはこう見えていた」と「まだ読み込み中に、こう見えていた」の違いは、
パッケージの他のどこからも取り戻せない —— 記録が言うのは届いたものであって、取り込みが
先へ進んだときにまだ向かっていたものではない。

この版が定める `strategy` は `"fully-loaded"` の 1 つ。Lighthouse の waitForFullyLoaded と
同じ順序で、`load` を見てから `limits.minMs` の間を置き、`network`・`cpu`・`dom` の静止を
並べて待つ。合図ごとに満ちた時刻を書き、満ちなかった合図は **`null` を書く** —— 省くと
「見ていなかった」と読まれ、別の事実になる。`null` が 1 つでもあれば `endedBy` は
`"deadline"`、1 つも無ければ `"quiet"`。

**`deadline` は失敗ではない。** パッケージはその時点までにページがなったものを持っている。
記録しているのは「静まっていなかった」という観測で、証拠として読む人が知る必要のあること。

静止の合図が問うのは「窓 (`limits.quietMs`) のあいだ動かなかったか」であって、「この先も
動かないか」ではない。窓より長く黙ってから変わるページは、変わる前に静まったと読まれる。
この限界は本文にも書いた。

1.6.0 でも `browserhive:capture` の未定義の member として運べた（読み手は無視しなければ
ならない）ので、BrowserHive v10.1.0 と v10.2.0 のパッケージは `settle` を持ちつつ 1.6.0 を
名乗っている。v10.1.0 の `strategy` は `network-idle`（通信だけ）で、この版の形とは違う。
1.7.0 が定めるのは v10.2.0 の形で、それを必須にした。

---

## 1.6.0

`storage` ディレクトリが運ぶ値の大きさに上限を設け、その上限で値を落とされた
origin を示す `valuesOversize` を足した。`storage` の `profile` は
`browserhive:storage/2` になる。

**パッケージが運ぶ他のものは、いずれも何かに縛られている。** 応答の body は
`settings` が宣言する上限に縛られ、しかもその上限自体が記録されるので、読み手は
天井がどこにあったかを見られる。`storage/origins.jsonl` の値だけが何にも
縛られていなかった —— オリジンから受け取ったものではなく**ページから読み出した**
ものなので、宣言されたどちらの上限にも数えられず、しかも署名の内側にある。
`localStorage` に大きなキャッシュを持つページが 1 枚あれば、開くのが遅い、
あるいはまったく開けないパッケージができる。

`valuesOversize` を持つ項目は、それでも `local` と `session` を持つ。ここが
`unreadable` との違いで、意図的なもの —— 取り込みはその origin を**読めている**ので、
鍵の数と大きさを知っている。読み手は「値が欠けていること」と「どれだけ欠けているか」
の両方を知り、上限を上げて撮り直すかどうかを判断できる。

`valuesRecorded` の意味も動く。今までは「値を運んでいる」だったが、以後は
「値を求められた」であって「すべての origin の値が在る」ではない。据え置くと
それを信じる読み手が間違うので、`profile` を上げた。

---

## 1.5.0

`behaviors` ディレクトリを足し、`settings.behaviors` を名前の配列から
オブジェクトの配列へ広げた。

1.4.0 までのパッケージは「保存の前にページ上でコードが走った」とは言えても、
**どのコードかは言えなかった**。`settings.behaviors` の名前は behavior を提供した側が
決めるものなので、同じ名前で中身の違うコードが走った 2 回を区別できない。

**その影響は一様ではない。** producer が同梱するコードは少なくとも `build` が
固定しているが、リクエストが運んできたコードはリクエストと共に来て、応答を捨てた
時点で**どこからも取り出せなくなる**。`completeness` が解いたのと同じ形の喪失。

`behaviors/runtime.js` は評価したソースをバイト単位でそのまま持つ。**要求しているのは
「そのまま」であって読みやすさではない** —— minify する producer は minify された形を
記録する。それがページの受け取ったものだから。

`behaviors/custom.jsonl` はリクエスト由来のものを 1 行 1 件で持つ。**名前を
ファイル名にしない**のは、behavior の名前を決めるのが提供した側で、現に使われている
名前が `:` も `/` も含むため —— パスに使えば名前がパッケージの中の置き場所を決めてしまう。

`settings.behaviors` の `origin` は、この仕様が綴りを定める唯一の behavior 関連の値。
`id` の綴りは producer のものだが、`origin` が答えるのは behavior についての問いではなく
**パッケージについての問い**（そのコードは producer から来たのか、リクエストから来たのか）
だから。

読み手がこのディレクトリの中身を**実行してはならない**ことも明記した。適合する
パッケージの中で中身が実行可能なエントリはこれだけで、しかも replay する読み手は
既に実行の context を開いている。

`storage` と `accessibility` の節が追加ディレクトリを「2 つ目」「1 つ」と数えていたのも
直した。3 つ目を足す以上、数えるのをやめるほうが正しい。

## 1.4.0

`dismissal` を足した。取り込みが記録の前にページから何を取り除いたか、そして
**何を探したか**。

同意バナーを取り除いた取り込みは、そのあと保存する文書そのものを変えている。
それまでのパッケージはそれを一言も述べていなかった —— 取り除かれた要素は WARC にも
索引にも描画後のスナップショットにも痕跡を残さないので、**もともとバナーの無いページと
区別が付かなかった**。

**結果だけを書いても検証できない。** 取り除きが空であることは、20 本の選択子を
探した場合でも 1 本も探さなかった場合でも「何にも当たらなかった」と読める。
だから `selectors` と `heuristic` —— 効いていた入力 —— を必須にした。
1 件も濾さなかった取り込みにも `urlPolicies` を必須にしているのと同じ理屈で、
両方が在って初めて取り除きは「読み手が保存された HTML に対して確かめられる部分集合」
になる。

`unusableSelectors` は別枠にした。選択子として成立していなかったものを
「当たらなかった」に数えると、パッケージは探しもしなかったものについて
「無かった」と述べることになる。`unreadable: true` も同じ性質で、
遂行できなかった除去は何も観測していないので、結果を並べてはならない。

スクロールは `coverage` が既に記録しているのでここには置かない。同じ行為の
2 つ目の申告は写しであり、いずれ片方が古くなる。

## 1.3.0

`settings.blockUrlPatterns` を **順序付きの `settings.urlPolicies`** に置き換えた。
各項目が「パターン」と「取り込みがそれに対して何をしたか」を持つ。

1.2.0 の `blockUrlPatterns` は名前が実態と食い違っていた —— 「block」と言いながら
リクエストは送られており、落としていたのは**記録のほう**だった。3 つの扱い
（送らない / 送るが記録しない / 記録するが本文を持たない）を 1 つの名前で
表せていなかった。

**順序が意味を持つ。** 最初に当たった項目がその URL の扱いを決めるので、
並べ替えると archive が述べていることも変わる。

`settings.contentTypePolicies` も同時に足した。メディア型で本文を落とす指定で、
action は `no-body` に限る —— 型は応答が届いてからしか分からないので、
「送らない」は表せない。

## 1.2.0

`settings.blockUrlPatterns` を足し、`settings.cache` を `settings.session` に
置き換えた。

### `cache` → `session` は訂正でもある

1.1.0 が必須と書いた `cache` を書いた producer は無く、その member が述べていた
設定は実装側でより広い設定に畳まれていた。

**どの実装も書かない必須 member は、適合を何についての主張でもなくしてしまう。**
名前を変えたのは、実装に合わせたというより、仕様が主張していた内容を実際に
主張できる形へ戻したため。

## 1.1.0

`capture.storage` を**必須** member として足した。取り込んだ origin が保持していた
web storage の目録（鍵の数・バイト数・digest）。

必須にしたのは、書き忘れが型で落ちるようにするため —— 仕様が MUST と言っている
ものは、実装でも書かないと通らない形にしておく。値そのものは入らず、求められた
ときだけ `storage/origins.jsonl` に出る。

## 1.0.0

最初の版。
