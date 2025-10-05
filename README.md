# 🚪 どこでもドア

開発者向けのChrome拡張機能です。よく使用されるローカルホストのポートへのクイックアクセスを提供します。

## 機能

- 開発でよく使用されるローカルホストポートへのワンクリックアクセス
- シンプルで直感的なインターフェース
- 新しいタブで自動的にリンクを開く

## 対応ポート

- **:3000** - React/Next.js
- **:3001** - Development Server
- **:8000** - Django/Python
- **:8080** - Webpack/Tomcat
- **:4200** - Angular
- **:5000** - Flask/Express
- **:5173** - Vite
- **:9000** - Development

## インストール方法

### 1. リポジトリをクローン

```bash
git clone https://github.com/YOUR_USERNAME/magicalDoor.git
cd magicalDoor
```

### 2. Chrome拡張機能として読み込み

1. Chromeブラウザを開く
2. アドレスバーに `chrome://extensions/` と入力してEnter
3. 右上の「デベロッパーモード」をオンにする
4. 「パッケージ化されていない拡張機能を読み込む」をクリック
5. クローンした `magicalDoor` フォルダを選択

### 3. 使用開始

- ブラウザのツールバーに「🚪」アイコンが表示されます
- アイコンをクリックしてポップアップを開き、アクセスしたいポートをクリック

## ファイル構成

```
magicalDoor/
├── manifest.json      # 拡張機能の設定ファイル
├── popup.html         # ポップアップのHTML
├── popup.css          # ポップアップのスタイル
├── popup.js           # ポップアップの動作制御
├── icons/             # アイコンファイル
│   ├── icon16.png
│   ├── icon48.png
│   ├── icon128.png
│   └── icon.svg
└── README.md          # このファイル
```

## カスタマイズ

`popup.html` を編集することで、ポートやラベルを追加・変更できます：

```html
<a href="http://localhost:YOUR_PORT" target="_blank" class="link-item">
  <span class="port">:YOUR_PORT</span>
  <span class="desc">YOUR_DESCRIPTION</span>
</a>
```

## 必要な権限

- `activeTab`: 新しいタブでリンクを開くために使用

## ライセンス

MIT License

## 貢献

プルリクエストやイシューの報告を歓迎します。

---

開発作業をより効率的に！ 🚀