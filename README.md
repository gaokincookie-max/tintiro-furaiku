# 賽ノ目 — Chinchiro Roguelike v0.07b

チンチロ × ローグライクのブラウザゲーム試作版です。

## GitHub Pages で公開する方法

1. このフォルダの中身を GitHub リポジトリのルートへアップロードします。
2. GitHub のリポジトリで `Settings` → `Pages` を開きます。
3. `Build and deployment` の Source を `Deploy from a branch` にします。
4. Branch を `main`、Folder を `/(root)` にして保存します。
5. しばらくすると GitHub Pages のURLからプレイできます。

## ファイル

- `index.html` — ゲーム本体。CSS / JavaScript も含んだ単体HTMLです。
- `.nojekyll` — GitHub PagesでJekyll処理を無効化します。
- `README.md` — この説明。

## 現在の主な内容

- 1人用ローグライク
- 通常卓 / 低配当卓 / 高配当卓
- 地下商店 / 支度場
- 遺物・改造骰子
- レア度
- 5階中ボス《鉄火の銀次》
- 10階大ボス《四ツ目の玄》
- ボス戦は青天井・破産勝負
- ボス撃破時の専用報酬
- 4骰子システム
- 自動投擲 / 演出速度設定
