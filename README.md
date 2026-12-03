# 調声（ちょうせい）

「おはよう」とひとこと話すだけで、声の響きから今日のコンディションを確認できる Web アプリです。
ブラウザで録音した音声を [AmiVoice API](https://acp.amivoice.com/) に送り、感情分析の結果を表示します。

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

声のエネルギー、強く表れていた指標の上位 3 つ、全 20 指標を表示します。右上には「今日の記録」と表示されます。

![結果画面](docs/screenshots/result.png)

## しくみ

```
ブラウザ (React)                FastAPI (server.py)              AmiVoice 非同期 API
──────────────                ──────────────────               ─────────────────
MediaRecorder で録音
(ブラウザの標準形式)
      │
WAV に変換 (wav.ts)
(16kHz・モノラル・16bit)
      │  POST /api/analyze
      └──────────────────────▶  一時ファイルに保存
                                 analyze_amivoice()  ──────────▶  ジョブ登録
                                                       5 秒ごとに  結果をポーリング
                                 指標ごとに平均し    ◀──────────  文字起こし + 感情分析
                                 0〜1 に正規化
      ◀──────────────────────   JSON を返す（音声は削除）
結果画面を表示
```

- 録音形式はブラウザごとに違います（Chrome: WebM、Firefox: Ogg、Safari: MP4）。Safari の MP4 は AmiVoice が対応していないため、ブラウザ側でどれも WAV に変換してから送ります（[frontend/src/wav.ts](frontend/src/wav.ts)）。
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
        ├── wav.ts               録音した音声を WAV に変換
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
- Chrome / Edge / Firefox / Safari のいずれか

PC 以外（スマートフォンなど）から開発サーバーにアクセスする場合、ブラウザがマイクを使えるのは HTTPS か `localhost` のときだけです。HTTPS で配信する設定が別途必要になります。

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

`multipart/form-data` の `audio` フィールドで音声ファイルを送ります。画面からは WAV で送りますが、AmiVoice が対応する形式（WAV / WebM / Ogg / MP3 / FLAC）ならそのまま分析できます。

```json
{
  "text": "文字起こし結果",
  "sentiment": { "エネルギー": 0.05, "ストレス": 0.41, "...": 0.0 },
  "sentiment_raw": { "エネルギー": 5.2, "ストレス": 41.0, "...": 0.0 }
}
```

- `sentiment`: 0〜1 に正規化した値（画面ではこれを 100 倍して表示）
- `sentiment_raw`: AmiVoice が返した値の平均
- `text`: 文字起こし（API は返しますが、画面には表示していません）

## 既知の課題

### コンセプトとのずれ

- ホーム画面は「『おはよう』とひとこと話すだけ」と案内していますが、AmiVoice の感情分析は発話区間でおよそ 2 秒に 1 回値を出すため、短い発話では結果が空になりやすいです。
- 測定結果は保存されないため、日ごとの推移や自分の普段との比較ができません。右上に「今日の記録」と表示していますが、実際には何も記録されていません。
- 結果画面は AmiVoice の 20 指標をそのまま並べたもので、体調や調子として解釈できる形になっていません。

### 分析・スコア

- 結果画面の「声から感じる気分」は全指標の上位 3 つを出しているため、「思考」「脳活動」「感情バランス論理」のように気分ではない指標が選ばれることがあります。
- 「ストレス」「不満」などのネガティブな指標も、ほかの指標と同じ見た目で「強く表れていた」と表示されます。
- 指標によって最大値が違う（30 / 100 / 500）ので、正規化後の値を指標どうしで比べても意味がありません。上位 3 つの並び順にも根拠がありません。
- 声のエネルギーのラベルの区切り（34 / 67）は実データに合わせておらず、ほとんどの場合「おだやかな声」になる可能性があります（`test.wav` のエネルギーは 6 / 100）。

### エラー処理・使い勝手

- サーバー側のエラー（API キーの不備、AmiVoice のエラー、タイムアウト）はすべて 500 として返り、画面には原因が表示されません。
- 録音時間に制限がありません。短すぎると感情分析の結果が空になり、長すぎると AmiVoice の処理が長引きます。
- 分析中の画面にキャンセルの手段や経過時間の表示がありません。サーバー側では最大 300 秒待ちます。
- AmiVoice の結果を 5 秒間隔で確認しているため、結果の表示が最大 5 秒遅れることがあります。

### 公開・運用

- Vite のプロキシを使う開発環境でしか動きません。本番用の配信方法（FastAPI からビルド済みの画面を返すなど）がありません。
- API に認証がないため、公開すると誰でも `/api/analyze` を呼べて AmiVoice の利用料が発生します。
- スマートフォンでマイクを使うには HTTPS が必要ですが、その環境がありません。
- Safari での動作は実機で確認していません。

### 開発環境

- Python の依存パッケージを記録した `requirements.txt` がありません。
- `.gitignore` の `__pychache__/` は `__pycache__/` の入力ミスです（現状は `*.py[cod]` で中身は除外されています）。
- `docs/screenshots/` の画像が現在の画面と合っていません。
- 推移グラフで使う予定の Recharts が依存パッケージから外れています。
- テストがありません（`main.py` の `_parse_amivoice_result` はダミーデータで簡単にテストできます）。
- `frontend/vite.config.ts` だけ文字列がシングルクォートで、ほかのファイルと書き方が揃っていません。
