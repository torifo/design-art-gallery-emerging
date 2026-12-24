[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# HALF — design-art-gallery-emerging

> **"Half-formed is the most honest state."**

A design study exploring a fictional emerging art gallery — Off Paradise / Bridget Donahue / 56 Henry tier — targeting **creative professionals aged 25–40** who follow artists on Instagram, attend NADA and Felix Art Fair, and value transparency over polish.

HALF is a fictional gallery created for this design study. It is not a real gallery, dealer, artist, or work.

## Overview

| | |
|---|---|
| **Brand** | HALF |
| **Persona** | emerging |
| **Live Site** | [design.art-gallery-emerging.riumu.net](https://design.art-gallery-emerging.riumu.net/) |

## Design Concept

- **Color**: Yellowed paper `#F4F0E6` × printing ink `#161410` × fluo lime `#D7FF3A` + hot pink `#FF5C8A`. Lime and pink are for fills and tape only; pink text uses the darker `#C2124F`.
- **Typography**: IBM Plex Mono (display) × Times New Roman (body editorial) × Inter (nav)
- **Aesthetic**: DIY zine × asymmetric scrapbook × intentional imperfection
- **UX**: Price badges always visible. Tilted images (±2°, ±0.5° on phones). Open Call note pinned bottom right from 1100px up, below the headline on narrower screens. No cart — "DM to buy".
- **Header & menu**: One 64px row on phones (name, punchholes, menu button). The menu is a torn slip that lands first, then its tape. From 761px up the same list sits in a row with uneven gaps.
- **Buttons**: 16px or 14px text, both 46px high, weight 600, square corners.
- **Motion**: Loader letters jolt into place. Posters pull like jelly and spring back to their tilt (after UI Moments "Jelly Cube"). The note straightens when touched.
- **Photos**: What the photo shows matches its title and alt text: one work, one subject. No real painting or mural under a fictional name.
- **Texture**: SVG paper noise + punchholes + tape decorations.

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (IBM Plex Mono + Inter) + system Times
- No framework, no build step — GitHub Pages ready

## Spec

See [spec.md](./spec.md) for the full design specification.

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-art-gallery-emerging
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-art-gallery-emerging
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-art-gallery-emerging`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **art-gallery persona series**:

| Persona | Brand | Aesthetic |
|---------|-------|-----------|
| bluechip | NORE | Museum-grade white cube |
| **emerging** | HALF | DIY zine, anti-luxury |
| digital | HEX | Terminal, Web3 native |
| institutional | MASS | Scholarly, multilingual |

Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# HALF — design-art-gallery-emerging（日本語）

> **「半分のままが、いちばん正直だ」**

新進アートギャラリー（Off Paradise / Bridget Donahue / 56 Henry 級）のデザイン研究。**25–40代、Instagram でアーティストを追うクリエイティブ業のアート愛好家** — NADA / Felix Art Fair 来場、ポリッシュより透明性を重んじる層 — に特化した架空ギャラリーのサイトです。

HALF は本デザイン研究のために作成した架空ギャラリーです。実在のギャラリー・ディーラー・作家・作品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | HALF |
| **ペルソナ** | emerging |
| **公開URL** | [design.art-gallery-emerging.riumu.net](https://design.art-gallery-emerging.riumu.net/) |

## デザインコンセプト

- **カラー**: 黄ばんだ紙 × 印刷インク × フルオライム + ピンクハイライター。ライムとピンクは地とテープだけに使い、ピンクの文字は濃い `#C2124F` にする
- **フォント**: IBM Plex Mono（見出し）× Times New Roman（本文）× Inter（ナビ）
- **世界観**: DIY zine × 非対称スクラップブック × 意図的な不完全さ
- **UX**: 価格バッジ常時表示、画像が ±2° 傾く（スマホは ±0.5°）。Open Call の付箋は 1100px 以上で右下に固定、狭い画面では見出しの下。カート無し、"DM to buy"
- **頭の帯とメニュー**: スマホは高さ 64px の 1 行（店名・パンチホール・メニュー）。メニューはちぎった紙が貼られ、あとからテープが付く。761px 以上は同じリストを不揃いな間隔で横に並べる
- **ボタン**: 文字 16px か 14px、高さはどちらも 46px、太さ 600、角は丸めない
- **動き**: ローダーの文字がガタッと着地する。作品は引っぱると伸び、離すとばねで元の傾きに戻る（手本は UI Moments「Jelly Cube」）。付箋は触るとまっすぐになる
- **写真**: 題名・alt と写っているものを合わせる。1 つの作品に主役は 1 つ。実在の絵や壁画を、架空の作家名で載せない
- **テクスチャ**: SVG 紙ノイズ + パンチホール + テープ装飾

## 技術

- 純粋な HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN（IBM Plex Mono + Inter）+ OS の Times
- ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。

## シリーズ

このリポジトリはアートギャラリー・ペルソナシリーズ4作のうちの1つ。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
