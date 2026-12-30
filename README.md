# BLOC — design-furniture-urban

> **架空ブランド注記**: BLOCは本デザイン研究のために作成した架空ブランドです。実在のブランド・店舗・商品ではありません。

---

## Overview

**furniture design research series** の「アーバン」ペルソナ作品。

都市生活者（20〜35代）が求める「スタンスが瞬時に伝わる」体験を、黒白交互セクション×超大型コンデンストタイポグラフィで実現する。タイポグラフィが骨組みを作り、色は家具の写真だけが持つ、というグラフィックデザイン的実験。

---

## Brand

| | |
|--|--|
| **Brand** | BLOC |
| **Tagline** | No Excuses. Just Furniture. |
| **Aesthetic** | アーバン・グラフィック × 建築的ブルータリズム |
| **Target Persona** | 20–35代、東京/NY/ベルリン的都市生活者、狭い空間に個性を出したい |
| **Color** | Near Black `#0A0A0A` + Off White `#F5F5F3` + Hot Orange `#E84C1B` |
| **Display Font** | Barlow Condensed |
| **Body Font** | Barlow |

---

## Design Approach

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

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed), [Barlow](https://fonts.google.com/specimen/Barlow)
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```

---

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-furniture-urban
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-furniture-urban
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-furniture-urban`). / エージェント再起動後、`description` に基づき自動マッチします。

## Series

このリポジトリは **furniture design research series** の一作です。

| Theme | Brand | Aesthetic | Persona | Site |
|-------|-------|-----------|---------|------|
| nordic | HVILE | 北欧オーガニック | 30–45代、素材重視の住まい手 | [design.furniture-nordic.riumu.net](https://design.furniture-nordic.riumu.net/) |
| luxury | VELA | ラグジュアリー・アトリエ | 40–60代、ラグジュアリー層 | [design.furniture-luxury.riumu.net](https://design.furniture-luxury.riumu.net/) |
| artisan | BURL | 職人工房・カタログ | 25–45代、クラフト志向 | [design.furniture-artisan.riumu.net](https://design.furniture-artisan.riumu.net/) |
| **urban** | **BLOC** | **アーバン・グラフィック** | **20–35代、都市生活者** | [design.furniture-urban.riumu.net](https://design.furniture-urban.riumu.net/) |

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
