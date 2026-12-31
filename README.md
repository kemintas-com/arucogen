# arucogen

Single-file ArUco marker generator for OpenCV-compatible dictionaries.

OpenCV互換辞書向けの、単一HTMLで動作するArUcoマーカー生成ツールです。

## Features / 機能

- Runs as a single `index.html` file.
- Runs locally in a browser.
- Generates ArUco markers as SVG and PNG.
- Requires no server, build step, external CSS, or external JavaScript.
- Includes OpenCV-compatible predefined ArUco dictionaries from 4x4 to 7x7, 1000 markers each.

- 単一の`index.html`ファイルとして動作します。
- ローカルブラウザで動作します。
- ArUcoマーカーをSVGおよびPNGとして生成します。
- サーバー、ビルド処理、外部CSS、外部JavaScriptは不要です。
- OpenCV互換のpredefined ArUco dictionaryとして、4x4から7x7まで各1000個のマーカーを含みます。

## Usage / 使い方

### Local file / ローカルファイル

1. Open `index.html` in a browser.
2. Select a dictionary and enter a marker ID (0–999). The preview updates automatically.
3. Download the marker as SVG or PNG.

ブラウザで`index.html`を開き、辞書を選んでマーカーID（0〜999）を入力します。自動で更新されるプレビューを確認し、SVGまたはPNG形式で保存します。

### Web versions / Web版

The hosted pages are convenience copies. You can use the local file offline without either URL.

公開ページは利便性のためのコピーです。どちらのURLにも依存せず、ローカルのファイルだけでオフラインでも動作します。

- [Hosted version / 公開版](https://kemintas.com/arucogen/)
- [GitHub Pages demo / デモ](https://kemintas-com.github.io/arucogen/)

## Dictionaries / 辞書データ

This project includes predefined ArUco dictionary data derived from OpenCV.
The following dictionaries are embedded in `index.html` for offline use.

このプロジェクトには、OpenCV由来のpredefined ArUco dictionary dataが含まれます。
オフラインで使えるように、以下の辞書を`index.html`に埋め込んでいます。

```text
DICT_4X4_1000
DICT_5X5_1000
DICT_6X6_1000
DICT_7X7_1000
```

## License / ライセンス

The original code in this repository is released under the MIT License.

The predefined ArUco dictionary data is derived from OpenCV and is provided under the Apache License 2.0 as third-party data.
OpenCV 4.5.0 and later are licensed under the Apache License 2.0.

See `NOTICE` for third-party attribution and `THIRD_PARTY_LICENSES/OpenCV-Apache-2.0.txt` for the Apache License 2.0 text.

このリポジトリの自作コードはMIT Licenseで公開します。

predefined ArUco dictionary dataはOpenCV由来の第三者データであり、Apache License 2.0に基づいて含めています。
OpenCV 4.5.0以降はApache License 2.0で提供されています。

第三者由来データの表記は`NOTICE`、Apache License 2.0本文は`THIRD_PARTY_LICENSES/OpenCV-Apache-2.0.txt`を確認してください。

## Notes / 注意

- This project does not include OpenCV itself.
- This project does not include the original ArUco GPLv3 library.
- This project is not based on the source code of existing online ArUco marker generators.

- このプロジェクトはOpenCV本体を同梱しません。
- このプロジェクトには、元祖ArUco GPLv3ライブラリは含めません。
- このプロジェクトは、既存のオンラインArUcoマーカー生成ツールのソースコードを流用していません。
