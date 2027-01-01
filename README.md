# browserhive-specs

[BrowserHive](https://github.com/uraitakahito/browserhive) が書き出すファイル形式の仕様。

BrowserHive WACZ Profile は、[specs](https://github.com/uraitakahito/specs) に在る WACZ（Web Archive Collection Zipped）1.1.1 の、
**後方互換性を持った拡張規格**である。WACZ 1.1.1 が認める範囲で要求を足すだけで、取り除くことも緩めることもしない。
だから、この Profile に適合する WACZ は WACZ 1.1.1 にも適合し、ReplayWeb.page など WACZ を読むソフトウェアでそのまま開ける。
逆は成り立たない。ふつうの WACZ 1.1.1 は `browserhive:capture` などを持たないので、この Profile には適合しない。
この Profile に適合する WACZ を **BrowserHive WACZ** と呼ぶ（1.25.0 から仕様の Conformance で定義）。
1.25.0 から、BrowserHive WACZ の名前は `.browserhive.wacz` で終わるのが望ましく、中の WARC は
`archive/data-NNN.browserhive.warc.gz` と名付ける。名前の印は手がかりで、適合を名乗るのは `conformsTo` だけ。

`specs` は Webrecorder の仕様書（[webrecorder/specs](https://github.com/webrecorder/specs)）の fork で、
WACZ 1.1.1 の[日本語訳](https://uraitakahito.github.io/specs/wacz/1.1.1/)を持つ。
この repo の仕様が基底として名指しするのは、本家の[英語版](https://specs.webrecorder.net/wacz/1.1.1/)である。

WARC のレコードの決まりは [browserhive-warc-spec](https://github.com/uraitakahito/browserhive-warc-spec)
（BrowserHive WARC Profile）に在る。この repo の WACZ Profile は 1.16.0 から、`archive/` の WARC が
その仕様に適合することを求めて、そちらを指す。

| 仕様 | バージョン | 日本語訳 |
|---|---|---|
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.41.0/) | **1.41.0** | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.41.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.40.0/) | 1.40.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.40.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.39.0/) | 1.39.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.39.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.38.0/) | 1.38.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.38.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.37.0/) | 1.37.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.37.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.36.0/) | 1.36.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.36.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.35.0/) | 1.35.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.35.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.34.0/) | 1.34.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.34.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.33.0/) | 1.33.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.33.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.32.0/) | 1.32.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.32.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.31.0/) | 1.31.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.31.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.30.0/) | 1.30.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.30.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.29.0/) | 1.29.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.29.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.28.0/) | 1.28.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.28.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.27.0/) | 1.27.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.27.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.26.0/) | 1.26.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.26.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.25.0/) | 1.25.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.25.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.24.0/) | 1.24.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.24.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.23.0/) | 1.23.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.23.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.22.0/) | 1.22.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.22.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.21.0/) | 1.21.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.21.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.20.0/) | 1.20.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.20.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.19.0/) | 1.19.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.19.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.18.0/) | 1.18.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.18.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.17.0/) | 1.17.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.17.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.16.0/) | 1.16.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.16.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.15.0/) | 1.15.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.15.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.14.0/) | 1.14.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.14.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.13.0/) | 1.13.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.13.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.12.0/) | 1.12.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.12.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.11.0/) | 1.11.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.11.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.10.0/) | 1.10.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.10.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.9.0/) | 1.9.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.9.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.8.0/) | 1.8.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.8.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.7.0/) | 1.7.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.7.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.6.0/) | 1.6.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.6.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.5.0/) | 1.5.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.5.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.4.0/) | 1.4.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.4.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.3.0/) | 1.3.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.3.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.2.0/) | 1.2.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.2.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.1.0/) | 1.1.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.1.0/ja/) |
| [BrowserHive WACZ Profile](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.0.0/) | 1.0.0 | [あり](https://uraitakahito.github.io/browserhive-specs/wacz-profile/1.0.0/ja/) |

Profile のバージョンどうしは、**そのままでは移らない**。パッケージは `conformsTo` で 1 つのバージョンを名乗るので、
前のバージョン向けのパッケージが、そのまま次のバージョンのパッケージになるわけではない。要求を変えるバージョン
（WARC Profile を上げるバージョンなど）は後方互換ではない。任意の member を足すだけのバージョン（1.29.0 など）では、
前のバージョン向けの読み手は、その member を認識しない member として無視できる。
BrowserHive は最新バージョンしか出力しないが、古いバージョンの文書は
それぞれの URL に残す —— 既存アーカイブの `conformsTo` がそこを指しており、消すと
「何に適合していたか」を辿れなくなるため。バージョンごとに何が変わったか（互換を含む）は
[変更履歴](CHANGELOG.md)。

バージョンを固定せず参照するなら
[`wacz-profile/latest/`](https://uraitakahito.github.io/browserhive-specs/wacz-profile/latest/)
（[日本語](https://uraitakahito.github.io/browserhive-specs/wacz-profile/latest/ja/)）。
その時点で最新バージョンの写しで、各バージョンの文書がヘッダの「最新バージョン」としてここを指す。
転送ではないので、新しいバージョンを出すときは、そのバージョンの `index.html` と `ja/index.html` で上書きする。

正典は英語版。訳は非公式で、食い違った場合は英語版が優先する。

## 作り方

原稿は [ReSpec](https://respec.org/docs/)。GitHub Pages が `main` をそのまま配り、ReSpec は
読者のブラウザで走る。ReSpec は w3.org から読まず、repo に同梱した `assets/js/respec-w3c.js`
を相対パスで読む。同一オリジンのファイルが読めないのは「無い」か「パスが違う」ときだけで、
CI の assets job がブラウザを使わずにその 2 つを確かめる。

CI（`.github/workflows/build.yml`）は公開の経路に居らず、`main` への push と PR で検査だけをする。
描いたものは公開しない:

- 各バージョンを [`w3c/spec-prod`](https://github.com/w3c/spec-prod) で描けること（markup の検査を含む）
- 同梱の ReSpec が各原稿から解決すること
- 最新バージョン（`latest/`）の節が、原稿に id を持つこと
- 例の WARC レコードの `Content-Length` が、本文のバイト数と合うこと
- 日本語訳の冒頭のバージョンが、置き場のバージョンと合うこと
- PR が足した外のリンクが 200 を返すこと（PR を落とすのは、その PR が足したリンクだけ。外のサイトは
  この repo の変更と関わりなく応えなくなるので、全部のリンクは毎日の回 `.github/workflows/linkwatch.yml`
  が引き、切れた物・応えないサイトを赤にする。判定は `scripts/check-links.py`）。姉妹の仕様（[browserhive-warc-spec](https://github.com/uraitakahito/browserhive-warc-spec) など）の
  新しいバージョンを指すバージョンは、指す先の PR が merge・公開されるまで linkcheck が赤になる（揺れではない）。PR は先に出してよいが、
  merge は、指す先の公開の後に linkcheck を流し直して緑にしてから
- そのリンクの判定が、偽のサイトに当てた試験（`scripts/test-check-links.py`）を通ること

公開が CI を通らないので、壊れた原稿の merge を止められるのはこの検査だけ —— だから赤は merge を止める。同梱した ReSpec が上流から
離れていないかは、`.github/workflows/respec-drift.yml` が週に 1 回見る。

ローカルで見るには `wacz-profile/1.41.0/index.html` をブラウザで開く。
