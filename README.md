# 調声（ちょうせい）

「おはよう」とひとこと話すだけで、声の響きから今日のコンディションを確認できる Web アプリです。
ブラウザで録音した音声を [AmiVoice API](https://acp.amivoice.com/) に送り、文字起こしと感情分析の結果を表示します。

> 声の特徴をもとにした参考情報です。医療的な診断ではありません。

## 画面

### ホーム

マイクボタンを押すと録音が始まります。

![ホーム画面](docs/screenshots/home.png)

### 録音中

波形のアニメーションが表示されます。話し終えたら停止ボタンを押します。

![録音中の画面](docs/screenshots/recording.png)

### 分析中

AmiVoice の結果が返るまで待ちます（数秒〜数十秒）。

![分析中の画面](docs/screenshots/analyzing.png)

### 結果

声のエネルギー、強く表れていた指標の上位 3 つ、全 20 指標、文字起こしを表示します。

![結果画面](docs/screenshots/result.png)

## しくみ

```
ブラウザ (React)                FastAPI (server.py)              AmiVoice 非同期 API
──────────────                ──────────────────               ─────────────────
MediaRecorder で録音
(WebM/Ogg Opus)
      │  POST /api/analyze
      └──────────────────────▶  一時ファイルに保存
                                 analyze_amivoice()  ──────────▶  ジョブ登録
                                                       5 秒ごとに  結果をポーリング
                                 指標ごとに平均し    ◀──────────  文字起こし + 感情分析
                                 0〜1 に正規化
      ◀──────────────────────   JSON を返す（音声は削除）
結果画面を表示
```

- 録音した音声はサーバーに保存せず、分析が終わったら削除します。AmiVoice にも `loggingOptOut=True` を指定して送っています。
- 感情分析の各指標は、音声の区間ごとの値を平均し、指標ごとの取りうる範囲で 0〜1 に正規化しています（[main.py](main.py) の `SENTIMENT_PARAMETERS`）。

## ディレクトリ構成

```
.
├── main.py          AmiVoice の呼び出しと結果の整形（CLI としても動く）
├── server.py        FastAPI サーバー（POST /api/analyze）
├── .env             AmiVoice の API キー（Git 管理外）
└── frontend/        React + Vite + Tailwind CSS
    └── src/
        ├── App.tsx              録音と API 呼び出し、画面の切り替え
        └── components/
            ├── Home.tsx         ホーム / 録音中
            ├── Analyzing.tsx    分析中のオーバーレイ
            ├── Result.tsx       結果画面
            └── icons.tsx        ロゴとマイクのアイコン
```

## セットアップ

### 必要なもの

- Python 3.12
- Node.js 22
- AmiVoice API の API キー
- Chrome または Firefox（録音に WebM/Ogg Opus を使うため。Safari には対応していません）

### 1. API キーを設定する

リポジトリ直下に `.env` を作成します。

```
AMIVOICE_APIKEY=あなたのAPIキー
```

### 2. バックエンドを起動する

```sh
python -m venv .venv
.venv\Scripts\activate        # macOS / Linux: source .venv/bin/activate
pip install fastapi uvicorn python-multipart python-dotenv requests
uvicorn server:app --port 8000
```

### 3. フロントエンドを起動する

```sh
cd frontend
npm install
npm run dev
```

http://localhost:5173 を開きます。`/api` へのリクエストは Vite が `localhost:8000` に転送します。

### コマンドラインで試す

ブラウザを使わずに、音声ファイルを直接分析することもできます。

```sh
python main.py test.wav
```

## API

### `POST /api/analyze`

`multipart/form-data` の `audio` フィールドで音声ファイルを送ります。

```json
{
  "text": "文字起こし結果",
  "sentiment": { "エネルギー": 0.05, "ストレス": 0.41, "...": 0.0 },
  "sentiment_raw": { "エネルギー": 5.2, "ストレス": 41.0, "...": 0.0 }
}
```

- `sentiment`: 0〜1 に正規化した値（画面ではこれを 100 倍して表示）
- `sentiment_raw`: AmiVoice が返した値の平均

## 既知の課題

- 結果画面の「声から感じる気分」は全指標の上位 3 つを出しているため、「思考」「脳活動」のように気分ではない指標が選ばれることがあります。
- 指標によって最大値が違う（30 / 100 / 500）ので、正規化後の値を指標どうしで比べても意味がありません。
- サーバー側のエラーは 500 として返り、画面には原因が表示されません。
- 録音時間に制限がなく、短すぎると感情分析の結果が空になります。
- 測定結果は保存されないため、日ごとの推移は見られません。
