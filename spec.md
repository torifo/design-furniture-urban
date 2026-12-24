# BLOC — design-furniture-urban Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-19  
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
都市生活者（20〜35代）向けの家具サイトは「おしゃれ感」を出そうとして柔らかく曖昧になり、製品のスペックが埋もれる。一方でIKEA的な機能重視サイトは個性がなく、「この家具を選んだ」という所有感・自己表現が薄い。

### Goal
「BLOC」という架空の都市型家具ブランドのランディングページを、**ブラック/ホワイト交互セクション×超大型コンデンストタイポグラフィ**で実装する。タイポグラフィが骨組みを作り、色は家具の写真だけが持つグラフィックデザイン的アプローチで、情報が明快かつスタイリッシュに見える体験を作る。

### Non-Goals
- EC機能
- ローダー・マーキー・grain overlay・カスタムカーソル・セリフフォント
- 柔らかいグラデーション・有機的な形状

### Background
- BLOCは架空ブランド。東京・NY・ベルリンの都市的なアパートを想定
- `design-furniture-urban` リポジトリ予定
- 「グラフィックデザインがUIになる」実験。黒白の地と極太の文字だけで画面の骨組みが立つか検証

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 都市生活者 (20–35代) | 一瞬でブランドのスタンスを感じたい | 「自分向け」かどうかを即判断できる |
| US-02 | 同上 | 製品名・価格・サイズをストレスなく確認したい | 余計な説明文を読まずに決断できる |
| US-03 | 同上 | スペックを一覧で比較したい | 複数製品を同時に見て選べる |
| US-04 | 同上 | 360pxでも同じ力強さを感じたい | モバイルで見ても印象が落ちない |

### Acceptance Criteria (EARS notation)

**US-01: ヒーロー体験**
- WHEN ページを開いた THEN 全黒背景に超大型「BLOC」、1行のタグライン、街の見える窓辺のソファの写真が、最初の画面にそろって表示される
- WHEN ヒーローが表示された THEN 題字・タグライン・写真がopacity 0 → 1 の0.8sフェードで現れる

**US-02: 製品番号制セクション**
- WHEN 各製品セクションをスクロールした THEN 背景色が交互に切り替わる（黒背景・白背景）
- WHEN 製品セクションを見た THEN 「01」などの超大型番号が、製品名の右に薄く、欠けずに表示される（decorative）
- WHEN 部屋の図を見た THEN ソファ・棚・テーブルの線画が同じ縮尺で並び、寸法の違いが見て分かる
- WHEN 製品セクションを見た THEN 製品名・素材・価格・サイズが一読で把握できるレイアウトになっている

**US-03: スペック一覧テーブル**
- WHEN スペックセクションに到達した THEN 全製品の主要スペックが比較可能なテーブル形式で表示される
- WHEN 360px幅で見た THEN 横に流さずに、値段と寸法が右端にそろって全部見える

**US-04: モバイル対応**
- WHEN 360px幅で閲覧した THEN 全セクションが横スクロールなしで表示される
- WHEN モバイルで製品セクションを見た THEN どの製品も「写真 → 名前 → 仕様 → ボタン」の順に縦積みになる
- WHEN モバイルで「Menu」を押した THEN Products / Specs / Collection が帯の下に開き、外側・Esc・リンクのどれでも閉じる

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | 全黒ヒーロー（超大型ブランド名＋1行タグライン＋スクロール指示＋家具の写真1枚） | P0 | フェードイン0.8s |
| FR-02 | 製品セクション×3（黒・白・黒 交互、製品名の右にoversized番号） | P0 | 761px以上は各min-height 100svh |
| FR-03 | 各製品セクションに画像＋製品名＋素材＋価格＋CTA | P0 | |
| FR-04 | スペック比較テーブル（全製品、白背景） | P1 | `<table>`。760px以下は1製品を2段に積む |
| FR-05 | ミニマルコレクショングリッド（全3製品、ハードボーダー。760px以下は1列） | P1 | |
| FR-06 | フルブラックCTAセクション（大型コピー＋ボタン） | P1 | |
| FR-07 | 1行フッター | P2 | |
| FR-08 | スクロールリビール（opacity only、0.6s、translateYなし） | P1 | 画面の下にあるものだけ。通り過ぎたものも現す |
| FR-09 | モバイル対応 | P0 | 360px基準。帯に「Menu」 |
| FR-10 | 部屋の図（使い方3つから製品へ。線画は同じ縮尺） | P1 | |

---

## 4. Architecture

### Page Structure

```
index.html
├── header.bar                   # 固定の帯（ロゴ左・リンク右／760px以下は「Menu」）
├── section.hero-black           # 全黒ヒーロー（題字・タグライン・家具の写真）
├── section.room-system          # 部屋の図（使い方3つ → 製品へ）
├── section.product-sec.dark     # 製品01（黒背景）
├── section.product-sec.light    # 製品02（白背景）
├── section.product-sec.dark     # 製品03（黒背景）
├── section#specs                # スペック比較テーブル（白）
├── section#collection           # ミニコレクショングリッド（白）
├── section.cta-full             # フルブラックCTA
└── footer                       # 1行
```

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| テーマ | 黒白交互 | 単調さを防ぎつつコントラストを維持 | 全黒（暗すぎる）・全白（軽すぎる） |
| フォント | Barlow Condensed（Heavy/Black） | 狭い画面でも大型タイポが機能する | Archivo Black（HVILE/ARCHと差が小さい） |
| 番号 | decorative oversized（opacity 0.06）。製品名の右に、名前と底をそろえて置く | タイポグラフィが構造を作る。番号で選ぶブランドなので、読める場所に置く | なし（単調）・フォアグラウンド（うるさい）・画面の端で切る（表や写真に隠れて数字に見えない） |
| 頭の帯 | 不透明。地の色が、すぐ下の節の黒・白に合わせて替わる | 黒白交互をナビでも保ちつつ、流れてくる文字や写真と重ならない | mix-blend-mode: difference（見出しや写真と重なると読めない） |
| ヒーローの写真 | 高層ビルの見える窓辺の緑のソファ。枠1px | 黒と白の画面で、家具と街だけに色を持たせる | 文字だけ（何の店か伝わらない） |
| 製品の写真 | カラー・正方形・各1枚。仕様に書いた色と素材に合うもの | 家具そのものを唯一の色として見せる | 白黒化（値段だけが目立つ）・4:3（黒い余白が勝つ） |
| ローダー | なし | インスタントに始まるべき。都市生活者は待たない | あり |
| grain/cursor | なし | グラフィックデザインの純度を下げない | あり |
| CTAボタン | 壁のスイッチ（border 1px の枠＋中の面。触れるとオレンジに塗られて傾く） | 建築的・直線的。部屋にある物の押し心地 | 丸角・グラデーション |

---

## 5. Design System

### Color Palette
```css
--black:    #0A0A0A;   /* ほぼ黒（pure blackより温度がある） */
--white:    #F5F5F3;   /* オフホワイト */
--accent:   #E84C1B;   /* ホットオレンジレッド。触れたとき・押したとき・選んだときだけ */

/* 線（--line）・添え書きの文字（--muted、どの地でも4.5:1以上）・ボタンの面（--plate）は、地ごとに持つ */
.dark  { --line: #2A2A28; --muted: #A3A3A0; --plate: #232321; }
.light { --line: #DCDCDA; --muted: #5A5A57; --plate: #E2E2DF; }
```

### Typography
```css
--font-display: 'Barlow Condensed', sans-serif;
--font-body:    'Barlow', sans-serif;
```
- Google Fonts: `Barlow+Condensed:wght@800;900` + `Barlow:wght@400;500`。`media="print"` から切り替えて、最初の描画を待たせない

### Motion
```css
/* フェードイン: opacity 0 → 1, 0.8s ease */
/* リビール: opacity only (translateYなし) */
/* ボタン: 押し込み 0.09s、戻り 0.45s cubic-bezier(.3,1.45,.5,1) */
/* 帯の色替え: 0.15s / メニューの開閉: 0.28s / 部屋の図の塗り: 0.3s */
```

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | 黒白交互確認・oversized番号・スペックテーブル・ボタンの傾き（左右） |
| Tablet (768px) | 部屋の図の線画が名前に重ならないか・寸法が1行に収まるか |
| Mobile (360px) | 題字と写真の左右の端がそろうか・メニュー・縦積みの順・比較表が横に流れないか |
| フォント | Barlow Condensed Black / ExtraBold の読み込み確認・字体が届かないときに題字がはみ出さないか |
| コントラスト | 黒背景の白テキスト（WCAG AA: 4.5:1以上） |

---

## 10. Implementation Notes

- ヒーロー大型ブランド名: `font-size: min((100vw - 2 * var(--edge)) * .58, 31svh); font-weight: 900; letter-spacing: -0.04em`。スマホでは4文字がちょうど幅いっぱい、広い画面では高さの3割。字体が届くまでは `.48`
- ヒーローの写真: 761px以上は `aspect-ratio: 2`、760px以下は残りの高さいっぱい（`flex: 1 1 0`）で、題字・写真・タグラインを1画面に収める
- 番号: `h2` の中に置き、`position: absolute; right: .01em; bottom: 0; font-size: 2.8em; opacity: 0.06; pointer-events: none; user-select: none`
- 製品セクション: `display: grid; grid-template-columns: 1fr 1fr; min-height: 100svh; align-items: center`。HTMLの順は全部「写真 → 文」、白い節だけ `order` で写真を右に
- 部屋の図の線画: 3つとも同じ `viewBox`（1単位 = 1cm）と同じ幅。寸法を変えたら線画も描き直す
- スペックテーブル: `<table>`。760px以下は行を `grid-template: "name price" "mat size"` に積み替え、見出しの行も同じ並びにする
- CTAセクション: `min-height: 80svh; display: flex; flex-direction: column; justify-content: center; padding: var(--sec) var(--edge)`
- 頭の帯: スクロールのたびに、帯のすぐ下にある節を調べて `.light` を付け外しする。JSが動かないときは黒のまま
- アクセントカラー `#E84C1B` は **触れたとき・押したとき・キーボードで選んだときのみ** に限定。価格・kicker・scrollなど情報ラベルからは外す（FB-020: 価格がアクセント色だと「高さ」に注目が集中し製品自体への関心が下がるため）
- 製品画像は **カラーのまま** 表示（旧版の `filter: grayscale(100%)` を撤廃）。モノクロームのフレームをベースに、家具そのものを唯一のカラー要素として浮かび上がらせる

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタン（標準） | 文字16px・高さ48px・幅14rem（760px以下は横いっぱい） |
| ボタン（小） | 文字14px・高さ46px。頭の帯の「Menu」 |
| 太さ・角丸 | 500・0 の1種類ずつ。枠1pxの内側に3px空けて面を置く |
| 頭の帯 | 高さ64px（`--bar`）。760px以下は店名と「Menu」の1行、761px以上はリンク3つを横に並べる。見出しへ飛ぶ位置（`scroll-padding-top`）も `--bar` |
| 節の上下 | 狭い画面4rem・広い画面6rem（`--sec`）。左右の端は `--edge` でそろえ、大きな見出しは `margin-left: -.025em` で字の左の余白ぶん寄せる |
| 文字の色 | 本文は地の反対色（`--ink`）、添え書きは `--muted`。`--line` は線だけ |
| 文字の大きさ | 本文16px、添え書きは12px以上 |
| 日本語の折れ | 段落は `word-break: keep-all`。「、」「。」と `<wbr>` でだけ折る |
| その店らしい動き | ボタン＝壁のスイッチ。触れた側へ6度、押した側へ13度傾き、沈んだ半分が暗くなって、離すと弾んで戻る。「Menu」は開いているあいだ沈んだまま。手本は UI Moments の Rocker Switch |
