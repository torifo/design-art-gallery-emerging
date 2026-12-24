---
name: design-art-gallery-emerging
description: "art gallery landing-page design study — 'emerging' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'emerging'-style art gallery site aesthetic. Half-formed is the most honest state. art galleryの「emerging」テーマLPのデザイン参照スキル。"
---

# design-art-gallery-emerging

A landing-page **design study** for a fictional **emerging**-theme art gallery (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「emerging」テーマのart gallery LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'emerging'-style art gallery site — match its palette, typography and layout discipline.
- **JP:** 「emerging」系のart galleryサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (`:root` custom properties) and layout in `<style>`, vanilla JS in the `<script>` at the end
- `spec.md` — persona, design decisions, and the button / layout values
- `DESIGN_LEARNINGS.md` — why it looks and moves this way
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | HALF |
| **Persona** | emerging |
| **Live Site (planned)** | `design.art-gallery-emerging.riumu.net` |

### Design Concept
- **Color**: Yellowed paper `#F4F0E6` × printing ink `#161410` × fluo lime `#D7FF3A` + hot pink `#FF5C8A`. Lime and pink are for fills and tape only; pink text uses the darker `#C2124F`.
- **Typography**: IBM Plex Mono (display) × Times New Roman (body editorial) × Inter (nav)
- **Aesthetic**: DIY zine × asymmetric scrapbook × intentional imperfection
- **UX**: Price badges always visible. Tilted images (±2°, ±0.5° on phones). Open Call note pinned bottom right from 1100px up, below the headline on narrower screens. No cart — "DM to buy".
- **Header & menu**: One 64px row on phones (name, punchholes, menu button). The menu is a torn slip that lands first, then its tape. From 761px up the same list sits in a row with uneven gaps.
- **Buttons**: 16px or 14px text, both 46px high, weight 600, square corners.
- **Motion**: Loader letters jolt into place. Posters pull like jelly and spring back to their tilt (after UI Moments "Jelly Cube"). The note straightens when touched.
- **Photos**: What the photo shows matches its title and alt text: one work, one subject. No real painting or mural under a fictional name.
- **Texture**: SVG paper noise + punchholes + tape decorations.

### 概要
| | |
|---|---|
| **ブランド** | HALF |
| **ペルソナ** | emerging |
| **公開URL（予定）** | `design.art-gallery-emerging.riumu.net` |

### デザインコンセプト
- **カラー**: 黄ばんだ紙 × 印刷インク × フルオライム + ピンクハイライター。ライムとピンクは地とテープだけに使い、ピンクの文字は濃い `#C2124F` にする
- **フォント**: IBM Plex Mono（見出し）× Times New Roman（本文）× Inter（ナビ）
- **世界観**: DIY zine × 非対称スクラップブック × 意図的な不完全さ
- **UX**: 価格バッジ常時表示、画像が ±2° 傾く（スマホは ±0.5°）。Open Call の付箋は 1100px 以上で右下に固定、狭い画面では見出しの下。カート無し、"DM to buy"
- **頭の帯とメニュー**: スマホは高さ 64px の 1 行（店名・パンチホール・メニュー）。メニューはちぎった紙が貼られ、あとからテープが付く。761px 以上は同じリストを不揃いな間隔で横に並べる
- **ボタン**: 文字 16px か 14px、高さはどちらも 46px、太さ 600、角は丸めない
- **動き**: ローダーの文字がガタッと着地する。作品は引っぱると伸び、離すとばねで元の傾きに戻る（手本は UI Moments「Jelly Cube」）。付箋は触るとまっすぐになる
- **写真**: 題名・alt と写っているものを合わせる。1 つの作品に主役は 1 つ。実在の絵や壁画を、架空の作家名で載せない
- **テクスチャ**: SVG 紙ノイズ + パンチホール + テープ装飾

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (IBM Plex Mono + Inter) + system Times
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the `:root` custom properties in the `<style>` of `index.html` (color / type / spacing / easing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **EN:**
  1. Write tilts with `rotate` and entrances, hovers and pulls with `translate`. Put both in `transform` and the entrance wipes out the tilt.
  2. Lime and pink are paint, not ink: highlighter strokes, tape, stickers. Text stays ink, pencil grey or the dark pink.
  3. Pin the note only on wide screens, where it takes a corner and scrolling clears what is under it. On phones it would sit on a whole photo, so keep it in the flow. Never let it rest on the "fictional gallery" line at the end.
  4. One link list only: a `popover` slip on phones, a plain row on wide screens. Paper lands first, tape second.
  5. The pull belongs to the pictures, not to controls or captions. Let vertical swipes scroll (`touch-action: pan-y`) and keep titles selectable.
  6. Pick photos by looking at them. No hairlines, rounded corners or soft shadows.
- **JP:**
  1. 傾きは `rotate`、入り・触ったとき・引っぱりは `translate` で書く。両方を `transform` に入れると、入りの演出が傾きを消す。
  2. ライムとピンクは塗るための色で、文字の色ではない（マーカーの線・テープ・シール）。文字は黒・鉛筆の灰色・濃いピンクだけにする。
  3. 付箋を固定するのは広い画面だけにする（隅に収まり、下の作品は流せば見える）。スマホでは写真 1 枚を隠すので、流れの中に置く。頁の最後の「架空のギャラリー」の一文にも重ねない。
  4. リンクの一覧は 1 つだけ書く。スマホは `popover` の紙、広い画面は横並び。紙が先、テープがあと。
  5. 引っぱれるのは写真だけにし、ボタンや題名には付けない。縦に払ったら頁が流れるようにし（`touch-action: pan-y`）、題名は選んでコピーできるままにする。
  6. 写真は番号でなく目で見て選ぶ。細い罫線・角丸・ぼかした影は使わない。

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
