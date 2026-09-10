<div align="center">

# XXD Panel 114｜レトロ・パステル手帳ドゥードル

写真を理解してから、紙の呼吸を持つパステル手描きコラージュへ再構成する

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

## 16:9 左右の作例

独立した4点の素材による 16:9 完成キャンバス。左が現実写真、右が本 Panel のデザイン、厳密に 50:50。

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 114 Sample 5"></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 114 Sample 6"></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 114 Sample 7"></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 114 Sample 8"></td>
  </tr>
</table>

## 3:4 上下の作例

16:9 組とは別の独立した4点で、3:4 上下の完成キャンバスを生成。上が現実写真、下がデザイン、厳密に 50:50。

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 114 additional top-bottom sample 1"></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 114 additional top-bottom sample 2"></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 114 additional top-bottom sample 3"></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 114 additional top-bottom sample 4"></td>
  </tr>
</table>

## サンプル

**16:9 左右構成サンプル**

| sample-05 | sample-06 |
|---|---|
| ![XXD Panel 114 16:9 左右構成サンプル 05](assets/examples/sample-05.png) | ![XXD Panel 114 16:9 左右構成サンプル 06](assets/examples/sample-06.png) |
| ![XXD Panel 114 16:9 左右構成サンプル 07](assets/examples/sample-07.png) | ![XXD Panel 114 16:9 左右構成サンプル 08](assets/examples/sample-08.png) |

**3:4 上下構成サンプル**

| sample-09 | sample-10 |
|---|---|
| ![XXD Panel 114 3:4 上下構成サンプル 09](assets/examples/sample-09.png) | ![XXD Panel 114 3:4 上下構成サンプル 10](assets/examples/sample-10.png) |
| ![XXD Panel 114 3:4 上下構成サンプル 11](assets/examples/sample-11.png) | ![XXD Panel 114 3:4 上下構成サンプル 12](assets/examples/sample-12.png) |

サンプル素材は異なる元の参照写真から選び、参照ディレクトリごとに分離して、本 Panel で1枚ずつ独立した単一パスの完全キャンバスとして生成しました。05–08は元写真を左、デザインを右に、09–12は元写真を上、デザインを下に配置し、どちらも厳密な50:50です。各サンプルの英語文案は現在の写真内容から生成し、画像の寸法・形式・基本メタデータを検証したうえで、AIメタデータを削除済みです。

## 適した場面と解決すること

ポスター、表紙、SNSコンテンツ、壁紙、インディペンデント出版物のために、Panel 114 はまず写真の中で最も記憶に残すべき中心テーマ、主体同士の関係、構造の流れ、感情的な雰囲気、視覚的な比喩を理解します。その後、レトロな紙の質感を持つパステル調の手描き落書きイラストへ翻訳します。物を一つずつ描き直す硬さ、画面を埋める息苦しさ、デジタル感の強さ、灰みのあるレトロ配色を避けます。

## 使い方のコツ

- **まず一枚の見やすい写真から始める：** 主体・動作・関係が分かる画像を選んでから、出力形式と比率を決めます。
- **パラメータを一文でつなぐ：** 「上下 / 左右 / デザインのみ + 16:9 / 3:4 / スマホ壁紙」のように指定し、PC・タブレット・スマートウォッチのサイズも追加できます。
- **残したい内容を明示する：** 人物、物、動作、関係、文字を指定し、レイアウトを細かく縛りすぎずスタイルに任せます。
- **文字の方法を選ぶ：** 画像から自動生成、`--text exact --copy` で逐字固定、または `--text none` で文字なしにできます。
- **写真領域とデザイン領域を伝える：** 上下・左右では写真を残す側と再設計する側を指定し、デザインのみ・壁紙では全画面を再設計すると伝えます。
- **一枚で試してから一括処理する：** モード、比率、文字、言語を一枚で確認し、同じ設定をフォルダに適用します。比較しやすいよう一度に一つだけ変更します。

## 使い始める

```bash
git clone https://github.com/nevertoday/xxd-panel-114.git
mkdir -p ~/.codex/skills
ln -s "$(pwd)/xxd-panel-114" ~/.codex/skills/xxd-panel-114
```

`npx skills` でも直接インストールできます：

```bash
npx skills add https://github.com/nevertoday/xxd-panel-114 --skill xxd-panel-114
```

GitHub から取得して同名の Skill をインストールします。ユーザー単位の Codex へ入れる場合は `--global --agent codex --yes` を追加してください。Agent セッションを再起動してから `$xxd-panel-114` を呼び出します。

## 原始プロンプト · 5言語

[简体中文](references/original-prompt/zh-CN.md) · [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

中文ファイルは提供された原文を一字一句保存したもので、実行時の創作・美的判断における唯一の権威です。他の4ファイルは完全で忠実な閲覧用翻訳であり、画像生成プロンプトを書き換えません。

**キーワード：** 手描きドゥードル · 素材コラージュ · パステルクレヨン · クラフト紙／再生紙／手漉き紙の質感 · 小さな印章モチーフ · 意識的な余白 · レトロなタイプライター微組版

## クイックチェック：Panel 114 は合っていますか？

| 求めること | Panel 114 の答え |
|---|---|
| 写真の同一性を保ちつつ、すべての物を写し取りたくない | テーマ、関係、流れ、感情、比喩を理解し、必要な構造と記憶点だけを残します。 |
| 子ども向けイラストではなく手帳の感覚がほしい | 不揃いな手描き線、乾いたパステル粒子、実在する紙の質感、抑制された編集レイアウト。 |
| 画面に呼吸を残したい | 小さな印章モチーフと大きな意識的余白が、間と空間、非対称の均衡をつくります。 |

## 写真が完成画像になるまで

```text
テーマと関係を理解 → 無関係な細部を削除 → 構造の流れと視覚的記憶を抽出 → 落書き・紙片・パステルクレヨンを再構成 → 紙粒子、印章の尺度、意識的余白、タイプライター風の微細文字で仕上げる
```

## 仕上がりの特徴

- 元写真とデザインは一枚の完全なキャンバスに属し、`top-bottom` と `left-right` は第三の帯を加えず厳密に50:50です。
- クラフト紙、再生紙、手漉き紙のような本物の質感を基盤に、細かな粒子を残してデジタル感を抑えます。
- 線は意図的に不揃い、色面の縁は乾いた質感とし、クレヨン、チョーク、色鉛筆で軽く塗った痕跡にします。被写体と少数の補助要素は物語を中心に、ステッカーや紙片、記号のように再構成します。
- 被写体は小さな印章モチーフとし、余白を正負形、疎密、集合と分散、非対称の能動的な構成言語として扱います。
- 文字は小さく抑制的で、わずかに機械的かつ位置ずれのあるレトロなタイプライター書体を少量だけ用い、商業見出しを積み重ねません。

## 能力と境界

4つのモード、一般的な比率または正確なピクセル、`prompt`／`exact`／`none` の文字設定、ディレクトリ一括処理、連動または独立した4端末壁紙に対応します。ディレクトリは再帰的に走査し、数を報告して共有設定を一度だけ解決します。各ソースは独立生成し、PNG は一つの新規タスクフォルダーへ直接保存します。既定では完全なキャンバスを一度だけ生成し、中間画像、サンプル、他 Panel の成果物を二度目の変換に渡しません。`compose_panel.py` は最終的な無損失サイズ・分割調整と監査だけに使います。

## 文字と言語

文字を使う場合は対象言語または地域を明示します。`prompt` は原文の少量のレトロなタイプライター文字に従い、`exact` はユーザー文案をそのまま保ち、`none` は文字、数字、ロゴ、擬似文字を禁止します。人物、場所、ファイル名から言語を推測したり、タイトルを先に用意したりしません。

## 4つの出力モード

- `top-bottom`：元写真を上、Panel 114 のデザインを下に置き、各50%。
- `left-right`：元写真を左、デザインを右に置き、各50%。上下構成へ回転しません。
- `design-only`：全面を本 Panel の翻訳デザインとし、写真は参照だけにします。
- `wallpaper-pack`：端末ごとに完全なキャンバスを生成します。連動型は元写真からアンカーを作り、端末ごとに独立再構成します。

<!-- xxd-readme-ads:start -->
## XXD について

XXD は Xiaoxiaodong のブランド名略称です。本プロジェクトの作成・管理：[@xiaoxiaodong01](https://x.com/xiaoxiaodong01)。

## Xiaoxiaodong マルチプラットフォーム会員 · 年額 CNY 699

> **広告表示：** 以下のQRコード、会員および有料サービスのリンクはXXDの広告情報です。スキャンや購入は任意であり、オープンソースの利用には影響しません。

年額会員ひとつで、**Knowledge Planet＋XXD会員プロンプトライブラリ＋すべてのGeneral Skills会員**の3つを利用できます。別々に購入する必要はありません。

<!-- xxd-panel-command-system:start -->

### Skills の連携方法

| 区分 | 含まれるもの | 役割 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 利用可能な番号付きSkillsを検出し、画像・テーマ・用途から推薦し、複数スタイルや一括タスクを整理します。 |
| **Soldier** | `xxd-panel-NNN` | 各番号が固有の原文プロンプトと美学に従い、Generalから割り当てられた具体的な作業を完成させます。 |

<!-- xxd-panel-command-system:end -->

### 会員の内容

1. **WeChatでの一対一AI学習・プロジェクト相談**
   下のQRコードからXiaoxiaodongのWeChatを追加し、AI学習、ツール、実際のプロジェクトについて一対一で相談できます。代表的な質問は会員向けコンテンツに整理されます。
2. **継続更新する会員プロンプトライブラリ**
   [XXD会員プロンプトライブラリ](https://vip.xiaoxiaodong.ai/)には現在約3.2万件のプロンプトがあり、10万件超を目標に継続して拡充します。
3. **すべてのGeneral Skillsと利用サポート**
   ひとつの会員で全General Skillsを利用でき、使い方に困ったときは案内やQ&Aを受けられます。
4. **必要性の高い要望を優先**
   会員から寄せられた頻度と必要性の高いプロンプトやSkillsは、優先して検討・開発します。

### 開設方法

- [会員サイトから自分で開設](https://vip.xiaoxiaodong.ai/)できます。
- または下のQRコードからXiaoxiaodongのWeChatを追加し、一対一で開設サポートを受けられます。

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodongへの連絡" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## ライセンス

本プロジェクト（Skill、プロンプト、スクリプト、文書、付属サンプル画像を含む）は **PolyForm Noncommercial License 1.0.0** の下で提供されます。完全な法的条文は [LICENSE](LICENSE)、公式ページは <https://polyformproject.org/licenses/noncommercial/1.0.0> を参照してください。

分かりやすく言うと：

- 個人は学習、研究、実験、テスト、趣味のプロジェクト、私的娯楽に使用できます。慈善団体、教育機関、公的研究・安全・保健機関、環境保護団体、政府機関も使用できます。
- **非商業目的**であれば、使用、複製、変更、派生物の作成、共有が可能です。共有時には本ライセンス（または上記リンク）と、作者が示したすべての `Required Notice:` 文を添付する必要があります。
- 商用製品・サービス、有料納品、アクセス権やライセンスの販売、商業利用につながることが予想される用途には使用できません。商用利用には著作権者から別途書面による許可を得てください。
- 本契約が付与するのは明記された著作権ライセンスと限定的な特許ライセンスだけです。商標、ブランド名、その他明記されていない権利は付与されず、ライセンスを第三者へ再許諾することもできません。
- 書面で違反通知を受けた場合、32 日以内に遵守状態へ戻り、実際の是正措置を取らなければライセンスは直ちに終了します。特許侵害を書面で主張した場合も特許ライセンスが終了します。
- 内容は法律が認める範囲で「現状のまま」提供され、保証はありません。利用に伴うリスクと損失は利用者が負います。
