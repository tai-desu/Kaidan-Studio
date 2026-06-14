# KAIDAN STUDIO

階段の基本寸法から、最適な蹴上げ・踏面を試算するブラウザツール。
A browser tool that estimates the optimal riser and tread from basic stair dimensions.

**Version 1.0**

## 使い方 / Usage
`index.html` をブラウザで開くだけ（ビルド不要・1ファイル完結）。
Just open `index.html` in a browser. Single file, no build step.

- 言語切替：右上の「日本語 / EN」 / Language toggle: top-right "日本語 / EN"
- 入力モード：快適優先 / 寸法に合わせる / S・A を検証
  Input modes: Comfort-first / Fit to space / Verify S・A

## 公開 / Hosting (GitHub Pages)
1. このリポジトリの直下に `index.html` を置く / Put `index.html` at the repo root.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**
3. **Branch: `main` / `/ (root)` → Save**
4. 1〜2分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開 /
   After ~1–2 min the site is live at `https://<username>.github.io/<repo>/`.

## クレジット / Credits
寸法の考え方は宮前行成『階段を構成する基本寸法』に基づく参考実装です。
Dimension reasoning is based on Yukinari Miyamae, *Basic Dimensions that Compose a Stair*.
本ツールは設計の補助であり、法適合性の判断や構造設計者によるレビューの代わりにはなりません。
This tool is a design aid and does not replace code-compliance judgement or review by a structural engineer.
