# DODGE — 弾幕サバイバル

全方向から飛んでくる弾を避けながら生き残れ！

🎮 **[今すぐプレイ](https://YOUR_USERNAME.github.io/dodge-game/)**

---

## 操作方法

| 操作 | 動作 |
|------|------|
| WASD / 矢印キー | 移動 |
| マウス / タッチ | 移動（カーソルを追う） |
| SPACE | ダッシュ（無敵） |

## ゲームルール

- 弾に当たったらゲームオーバー
- 生き残るほど高スコア（10pt/秒）
- **ニアミス（弾スレスレ回避）でコンボボーナス** ×combo × 5pt
- 時間経過で弾が速く・多くなる

## 弾の出現パターン 5種

| パターン | 説明 |
|----------|------|
| scatter  | ランダム方向から1発 |
| fan      | 扇形に3〜5発 |
| spiral   | 螺旋状に全方向から |
| cross    | 上下左右同時4発 |
| aim      | プレイヤーを狙い打ち |

## 技術スタック

- **HTML5 Canvas** — レンダリング
- **Vanilla JavaScript** — ゲームロジック・物理
- **localStorage** — ベストスコア保存
- **GitHub Pages** — ホスティング（無料）

## 開発

```bash
# ローカル確認（任意のHTTPサーバー）
npx serve .
# または index.html をブラウザで直接開く
```

---

Made with ❤️ — Solo dev, single HTML file
