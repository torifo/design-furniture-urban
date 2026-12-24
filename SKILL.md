---
name: design-furniture-urban
description: "furniture brand landing-page design study — 'urban' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'urban'-style furniture brand site aesthetic. No Excuses. Just Furniture. furniture brandの「urban」テーマLPのデザイン参照スキル。"
---

# design-furniture-urban

A landing-page **design study** for a fictional **urban**-theme furniture brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「urban」テーマのfurniture brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'urban'-style furniture brand site — match its palette, typography and layout discipline.
- **JP:** 「urban」系のfurniture brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, CSS (design tokens in `:root`, `.dark` and `.light` at the top of `<style>`) and vanilla JS (end of `<body>`) / ページ全体。CSS の変数は `<style>` の先頭の `:root`・`.dark`・`.light`、JS は末尾
- `spec.md` — design decisions, plus the button and layout rules / 設計の決定と、ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — why it looks this way, and what to carry over / この形にした理由と、次に効くこと
- `README.md` — brand context and series links / ブランドの背景とシリーズへのリンク

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
**furniture design research series** の「アーバン」ペルソナ作品。

都市生活者（20〜35代）が求める「スタンスが瞬時に伝わる」体験を、黒白交互セクション×超大型コンデンストタイポグラフィで実現する。タイポグラフィが骨組みを作り、色は家具の写真だけが持つ、というグラフィックデザイン的実験。

---

### Brand
| | |
|--|--|
| **Brand** | BLOC |
| **Tagline** | No Excuses. Just Furniture. |
| **Aesthetic** | アーバン・グラフィック × 建築的ブルータリズム |
| **Target Persona** | 20–35代、東京/NY/ベルリン的都市生活者、狭い空間に個性を出したい |
| **Color** | Near Black `#0A0A0A` + Off White `#F5F5F3` + Hot Orange `#E84C1B` |
| **Text colors** | 本文は地の反対色。添え書きは黒の上 `#A3A3A0`・白の上 `#5A5A57`。細い線 `#2A2A28`・`#DCDCDA` は文字に使わない。オレンジは触れたときだけ |
| **Display Font** | Barlow Condensed（800・900） |
| **Body Font** | Barlow（400・500。日本語は端末のゴシック） |
| **Buttons** | 標準16px／高さ48px／幅14rem（スマホは横いっぱい）、小14px／高さ46px。太さ500、角丸0、枠1pxの内側に3px空けて面を置く |
| **Header / Menu** | 高さ64pxの固定の帯。760px以下は店名と「Menu」、761px以上はリンク3つ。リンクの一覧は1つだけ書き、狭い画面では `popover` で開く |
| **Section rhythm** | 上下の余白は 4rem（760px以下）／6rem（761px以上） |

---

### Design Approach
「グラフィックデザインがUIになる」という命題を検証する。

- **黒白交互セクション**: 製品ごとに背景色が反転。視線のリセットで各製品への集中を生む
- **超大型タイポ**: ヒーロー `min(幅いっぱい, 画面の高さの3割) / weight 900` — スマホでは「BLOC」の4文字が写真と同じ幅になる
- **色は写真だけ**: 最初の画面は街の見える窓辺の緑のソファ、製品は正方形の写真を1枚ずつ。止まっている画面で色を持つのは家具の写真だけ
- **装飾番号**: `opacity: 0.06` の番号を製品名の右に、底をそろえて置く。意識されるかどうかの境界線
- **部屋の図**: 使い方3つから製品へ。ソファ・棚・テーブルの線画は同じ縮尺で、寸法の違いが見て分かる
- **スペック比較テーブル**: 全製品を横断比較できる `<table>`。スマホでは1製品を2段に積み、値段と寸法を右端にそろえる
- **色が替わる帯**: 頭の帯は不透明で、すぐ下の節に合わせて黒・白が入れ替わる。スマホは「Menu」で開く
- **壁のスイッチのボタン**: 枠の中の面が、触れた側・押した側へ傾き、離すと弾んで戻る。見せ場の動きはここ1か所
- **アクセントカラーの制限**: `#E84C1B` は触れたとき・押したとき・キーボードで選んだときだけ

**排除したUI要素**: ローダー・マーキー・grain・カスタムカーソル・セリフフォント・柔らかいグラデーション

---

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed), [Barlow](https://fonts.google.com/specimen/Barlow)
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in `:root`, `.dark` and `.light` (top of the `<style>` in `index.html`: color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **最初の画面に題字と写真を両方入れる / Wordmark and photo share the first screen.** スマホは題字を幅いっぱいにして写真と左右の端をそろえ、残りの高さを写真で埋める。広い画面の題字は高さの3割まで。 / On phones the wordmark spans the same width as the photo; on wide screens cap it at about 30% of the height. Never leave the hero as type on empty black.
- **色は写真に任せる / Photos own the color.** 地は黒と白だけ。オレンジは触れた・押した・選んだときだけで、値段や見出しには使わない。 / Black and white grounds only; orange appears on hover, press and focus, never on prices or labels.
- **地ごとに変数を組で持つ / One variable set per ground.** 節に `.dark`・`.light` を付けるだけで、線・添え書き・ボタンの面まで反転させる。頭の帯も同じ2つを使い、すぐ下の節に合わせて替える。`mix-blend-mode` の反転は、見出しや写真と重なって読めないので使わない。 / Flip lines, labels, button plates and the opaque header with the same two classes; no `mix-blend-mode` header.
- **見せ場の動きはボタン1か所 / One signature motion: the button.** 壁のスイッチのように、触れた側へ6度、押した側へ13度傾け、0.45秒で弾んで戻す。開いているあいだの「Menu」は沈んだまま。ほかは下線・塗り・フェードの静かな動きにとどめる。 / The plate rocks toward the pointer (6°), sinks where it is pressed (13°) and springs back; the open menu button stays down. Everything else is a quiet underline, fill or fade.
- **番号と図は読める形で置く / Numbers and drawings must read.** 飾り番号は `h2` の中に置いて製品名の右に全部見せ、端で切らない。家具の線画は同じ縮尺で描く。 / Keep the oversized number inside the `h2`, uncropped; draw the furniture outlines to one scale.
- **日本語は「、」「。」と `<wbr>` でだけ折る / Break Japanese at punctuation and `<wbr>`.** 段落に `word-break: keep-all` を付け、「壁を／家具化する」のような切れ方を作らない。写真は仕様に書いた色・素材と合うかを見てから使う。 / Use `keep-all` on paragraphs, and check every photo against the listed color and material.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
