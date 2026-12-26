---
version: alpha
name: クロの部屋
description: 黒猫メイドのクロが住む、淡い青と温かい色の個人ダッシュボード
colors:
  primary: "#7FB3D5"
  secondary: "#F5CBA7"
  accent: "#E5989B"
  surface: "#FDF8F0"
  surface-dim: "#F3E9D8"
  on-surface: "#3D3436"
  on-surface-variant: "#7A6E6A"
  outline: "#D8C9B8"
typography:
  h1:
    fontFamily: sans-serif
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: sans-serif
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
  caption:
    fontFamily: sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
spacing:
  sm: 8px
  md: 16px
  lg: 24px
rounded:
  sm: 8px
  md: 16px
  lg: 24px
---

# クロの部屋 DESIGN.md

2026-12-26作成。形式は google-labs-code/design.md の DESIGN.md 仕様（alpha）に準拠。
色トークンは現在の見た目からの代表値で、実装の実値とは多少ずれることがある。

## 世界観

- 黒猫メイドのクロが住む部屋。淡い青（primary）と温かいクリーム・オレンジ（secondary）の組み合わせ。
- ネオン系・暗色ガラス調・紫グラデーションは使わない。AIっぽい無難なUIに寄せない。
- ドット絵の部屋とクロ（立ち・座り・寝てる・傘の4ポーズ）が主役。窓の外は実際の天気と時刻で変わる。

## レイアウト

- タブは お部屋／天気／音楽／進行中・日課／ゲスタロカ。下部タブバー。
- スマホとPCで同じように見られること。横溢れさせない。
- 今日の全体像を最上部に置く。予定・期限・天気を中心に。

## コンポーネント

- カードは rounded.md、surface色、outline色の細い境界。カードの入れ子はしない。
- ステータスカードに今日の歩数・移動距離と直近7日の棒グラフ。
- 天気は詳細グリッド＋時間ごとの横スクロール。
- 地図は地域色分けのcanvas描画。黒猫湯と四色広場に目立つマーカー。

## データ表示の約束

- 見本ではなく実データを表示する。
- 取れない値は0と断定せず「未同期」などと明記する。
- 変動する情報は確認時点を明記する。

## 検品

- 候補出しはUI UX Pro Max、検品・磨きはImpeccable（critique/audit/polish＋検出器）。
- デザインの決定者は本人と要件。スキルは道具であって決定者ではない。
