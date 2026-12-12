# REVERSI 1.0.0 素材とライセンス

| 用途 | 作成元 | 取り扱い |
|---|---|---|
| 盤面、石、額縁、反転 | `style.css` のグラデーションと3D変形 | 本作オリジナル |
| タイトルの盤と背景の質感 | `tools/art.mjs` で合法な21手目の局面を投影して描画。木枠や影、粒状感も生成 | 本作オリジナル |
| ファビコン、操作アイコン | `assets/icon.svg` と `src/icons.js` の自作SVG | 本作オリジナル |
| OGP | `tools/poster.mjs` で本作のタイトルと盤を1200×630に配置 | 本作オリジナル |
| BGM | `src/audio.js` のピアノ風小品。ヘ長調、6/8拍子、32小節、約84秒 | 本作オリジナル |
| 効果音 | 同ファイルで着手、反転、クリック、パス、勝ち、負け、引き分けの7種を合成 | 本作オリジナル |
| フォント | 端末のシステムフォント | フォントファイルの同梱なし |

オリジナル部分の扱いは同梱の LICENSE に従います。他者の楽曲や録音、画像、アイコンセット、外部フォントは使用していません。音源は楽譜と波形生成コードを収録し、再生時にブラウザ内で合成します。

ビルドには Vite 7.3.6（MIT）、開発時の画像出力とブラウザテストには playwright-core 1.65.2（Apache-2.0）を使用します。テストランナー、ブラウザ、ビルドツール本体は配布版に含みません。Worker 起動用に Vite が生成するコードのライセンスを以下に記載します。
# Vite core license
Vite is released under the MIT license:

MIT License

Copyright (c) 2019-present, VoidZero Inc. and Vite contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
