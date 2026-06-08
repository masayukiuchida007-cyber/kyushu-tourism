# 九州 体験型観光ガイド（Flask版）

## ファイル構成

```
kyushu_tourism/
├── app.py                  # Flaskサーバー・APIルーティング・データ定義
├── requirements.txt        # 依存パッケージ
├── templates/
│   └── index.html          # Jinja2テンプレート（画面HTML）
└── README.md
```

## セットアップ・起動手順

```bash
# 1. 仮想環境を作成（推奨）
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows

# 2. 依存パッケージをインストール
pip install -r requirements.txt

# 3. サーバーを起動
python app.py

# 4. ブラウザで開く
#    http://localhost:5000
```

## アーキテクチャ

```
ブラウザ
  │
  │  GET /                          ← 初回アクセス
  ▼
Flask (app.py)
  │  render_template("index.html", prefs=..., cats=...)
  ▼
index.html (Jinja2)
  │  県リスト・カテゴリーリストをHTMLに埋め込む
  ▼
ブラウザ（表示）
  │
  │  フィルター操作（県・カテゴリー切り替え）
  │  GET /api/experiences?prefs=福岡県,佐賀県&cats=食・料理
  ▼
Flask (app.py) → /api/experiences
  │  Pythonでフィルタリング → JSON返却
  ▼
ブラウザ（JavaScriptでカード再描画）
```

## 主な機能

- 九州7県・沖縄県（計8県）の複数選択フィルタリング
- カテゴリー（自然・伝統文化・食・農漁業・工芸・スポーツ・温泉）フィルタリング
- `/api/experiences` REST APIによるサーバーサイドフィルタリング
- カードクリックで詳細モーダル表示
