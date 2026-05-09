# 🌸 背景、お疲れ様でした

**画像の背景を綺麗に透過する、Mac 用のかわいいアプリです。**  
LINE スタンプ作りに最適化されています。

---

## ✨ できること

- **AI で背景を自動透過**（最新の `isnet-anime` / `birefnet-general-lite` 使用）
- **イラスト・キャラ画像にめっぽう強い** — LINE スタンプのキャラクターが綺麗に切り抜けます
- **「文字も残す」モード** — 白系背景の画像で、キャラだけじゃなく一緒に書いた文字や装飾も残せます
- **複数枚まとめて処理OK**
- **色を指定して透過**（白背景の写真など、AI を使わない透過もOK）

## 📥 ダウンロード

👉 **[最新版をダウンロード（v1.0.0）](https://github.com/mi-ya-no-so-ko/mi-ya/releases/latest)**

ファイル名：`haikei-otsukaresama-v1.0.0.zip`（約 128MB）

## 💻 動作環境

- macOS 11 (Big Sur) 以降
- Apple Silicon（M1/M2/M3）推奨
- 初回 AI 処理時にネット接続必要（モデルを約170MB自動DL）

## 📝 使い方

1. zip を解凍 → 出てきた **「背景、お疲れ様でした.app」** をアプリケーションフォルダにドラッグ
2. 初回のみ：アプリを **右クリック** →「開く」→「開く」を選択  
   （初回だけ「開発元を確認できません」と出ますが、2回目以降は普通にダブルクリックで開きます）
3. ① 画像を選ぶ → ② 透過の方法を選ぶ → ③ 保存先を確認 → ④「✨ 透過する ✨」を押す
4. デスクトップに `元のファイル名_stamp.png` が保存されます

## ⚠️ 初回起動時の警告について

このアプリは Apple の有料証明書（年$99）を使っていないため、初回だけ macOS が警告を出します。

- **手順A（おすすめ）：** アプリを **右クリック →「開く」→「開く」**
- **手順B：** システム設定 → プライバシーとセキュリティ → 一番下にある「このまま開く」

## 🔧 使われているもの

| ライブラリ | 用途 | ライセンス |
|---|---|---|
| [rembg](https://github.com/danielgatis/rembg) | AI 背景透過のフレームワーク | MIT |
| [isnet-anime](https://github.com/SkyTNT/anime-segmentation) | アニメ・イラスト用AIモデル | — |
| [birefnet](https://github.com/ZhengPeng7/BiRefNet) | 写真用AIモデル（2024 SOTA） | — |
| [Pillow](https://github.com/python-pillow/Pillow) | 画像処理 | HPND |
| [NumPy](https://numpy.org/) | 数値計算 | BSD |
| [pymatting](https://github.com/pymatting/pymatting) | アルファマッティング | MIT |

商用利用の可否は各モデルのライセンスを確認してください。

## 🐛 うまく動かないとき

ログファイルが以下に書かれます。中身を Issue で教えてもらえると原因特定に役立ちます：

```
~/Library/Logs/HaikeiOtsukaresama.log
```

---

楽しいスタンプ作りを 🌸
