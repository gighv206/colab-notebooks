# Colab Notebooks

Google Colab GPU 自動化與影音處理筆記本備份。

## Notebooks

### 🎬 Whisper GPU 自動字幕轉錄 (`Whisper_GPU_AutoSubtitle.ipynb`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gighv206/colab-notebooks/blob/main/Whisper_GPU_AutoSubtitle.ipynb)

使用 **Google Colab GPU（`faster-whisper` + OpenCC 繁體轉換）** 批次轉錄 Google 雲端硬碟裡的影片／音訊，並自動在原檔案旁邊輸出：

- `<檔名>.srt`：標準字幕檔（支援 `auto-editor`、`HyperFrames`、Premiere、DaVinci、剪映）
- `<檔名>.txt`：純文字逐字稿
- `<檔名>.words.json`：逐字時間軸 JSON

#### 使用步驟
1. 點擊上方 **Open In Colab** 按鈕開啟筆記本。
2. 確認上方選單 **執行階段 → 變更執行階段類型 → `T4 GPU`**。
3. 依序執行掛載 Google 雲端硬碟、安裝套件、填入 `INPUT_PATH` 開始轉錄。
