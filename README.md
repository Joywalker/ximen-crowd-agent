# 西門紅樓人潮預測與西門町一日遊行程 Agent

生成式 AI 應用實務課程期末專案（建議題目第 29 題：觀光景點人潮預測與行程推薦）

本專案以臺北市政府觀光傳播局公開的「主要觀光遊憩區遊客人數調查」每月資料，訓練 LightGBM 模型預測西門紅樓的人潮，再以 Gemini 建立 AI Agent。Agent 會自行呼叫人潮預測模型、中央氣象署天氣 API 與景點資料庫，排出西門町周邊步行範圍內的一日遊行程，並以 Gradio 聊天網頁呈現。

![Agent 工具呼叫流程](images/agent_flowchart.png)

## 完整流程

| 階段 | 內容 | 筆記本 |
|---|---|---|
| 1. 資料 | 讀取遊客人次資料、標記疫情與春節、切分訓練／驗證／測試集 | `notebooks/step1_data_cleaning.ipynb` |
| 2. 模型選定與訓練 | Baseline（去年同月）與 LightGBM 比較、超參數調整、訓練曲線、錯誤分析 | `notebooks/step2_model_training.ipynb` |
| 3. AI Agent | Gemini function calling，串接 4 個工具，10 題工具呼叫測試 | `notebooks/step3_ai_agent.ipynb` |
| 4. 系統展示 | Gradio 聊天網頁：對話、工具呼叫紀錄、人潮預測圖、景點表 | `notebooks/step4_gradio_web.ipynb` |

## 資料來源

| 資料 | 來源 | 說明 |
|---|---|---|
| 主要觀光遊憩區遊客人數調查（2015/01–2026/09） | 臺北市政府觀光傳播局，[臺北旅遊網](https://www.travel.taipei) | 141 個月 × 68 個據點，每月一筆；本專案使用西門紅樓欄位 |
| 鄉鎮天氣預報（F-D0047-063） | [中央氣象署開放資料平臺](https://opendata.cwa.gov.tw) | 萬華區未來一週預報 |
| 西門町周邊景點表 | 自行整理，參考各景點官方公告的開放時間 | 8 個景點，存於 SQLite |

## 專案結構

```
ximen-crowd-agent/
├── README.md
├── requirements.txt
├── data/        遊客人次原始資料（.xls）
├── model/       訓練完成的模型權重 ximen_lgbm_model.txt
├── notebooks/   Step 1–4 的 Colab 筆記本
└── images/      流程圖與結果圖
```

## 執行說明（Google Colab）

所有程式都在 Google Colab 執行，不需要在自己電腦安裝 Python。

### 1. 準備金鑰

本專案需要兩把金鑰，請自行申請，**不要寫進程式碼或上傳 GitHub**：

- **Gemini API 金鑰**：至 [Google AI Studio](https://aistudio.google.com/apikey) 建立
- **中央氣象署 API 授權碼**：至 [中央氣象署開放資料平臺](https://opendata.cwa.gov.tw) 註冊會員後取得

在 Colab 左側點鑰匙圖示（Secrets），新增：

| 名稱 | 值 |
|---|---|
| `GEMINI_API_KEY` | Gemini API 金鑰 |
| `CWA_API_KEY` | 氣象署授權碼 |

並開啟兩者的「筆記本存取權」。

### 2. 依序執行筆記本

| 步驟 | 上傳到 Colab 檔案區的檔案 | 產出 |
|---|---|---|
| Step 1 | `data/taipei_visitors_201501-202609.xls` | `ximen_clean.csv`、折線圖 |
| Step 2 | `ximen_clean.csv` | `ximen_lgbm_model.txt`（模型權重）、比較表、訓練曲線 |
| Step 4 | `ximen_clean.csv`、`ximen_lgbm_model.txt` | Gradio 網頁網址 |

每份筆記本上傳後，按「執行階段 → 全部執行」即可。

若只想直接使用系統，可略過 Step 1、2：從本專案下載 `model/ximen_lgbm_model.txt`，搭配 Step 1 產生的 `ximen_clean.csv`，直接執行 Step 4。Step 4 已包含 Step 3 的全部程式。

### 3. 開啟網頁

Step 4 最後一格會顯示 `https://xxxx.gradio.live` 網址，點擊即可開啟聊天網頁。該格執行期間網頁才可使用；每次執行都會產生新網址。

## 模型結果

測試集為最後 12 個月（2025/10–2026/09），數字越小越好：

| 指標 | Baseline（去年同月） | LightGBM |
|---|---|---|
| MAE（人次） | 80,862 | 77,985 |
| RMSE（人次） | 87,831 | 100,257 |
| MAPE | 16.6% | 14.6% |

LightGBM 的 MAE 與 MAPE 略優於 baseline，但 RMSE 較差。主要誤差出現在 2026 年 3–5 月：當年西門紅樓人潮創下新高，樹模型無法預測超出訓練資料範圍的數值，因而低估約 28%。特徵重要性以「上個月人次」與「月份」最高。

## AI Agent 工具

| 工具 | 類型 | 功能 |
|---|---|---|
| `predict_crowd` | 自訓模型（LightGBM） | 預測西門紅樓指定日期的擁擠程度（低／中／高），週末調高一級，週一提醒休館 |
| `get_weather` | API（中央氣象署） | 查詢萬華區指定日期的降雨機率與天氣 |
| `search_spots` | 資料庫（SQLite） | 查詢當天有開放的西門町周邊景點，可只查室內景點 |
| `query_history` | 資料庫（SQLite） | 查詢西門紅樓某月份的歷史遊客人次 |

使用的大型語言模型為 `gemini-3.5-flash-lite`。若日後 Google 停用此模型，請依錯誤訊息修改 Step 3、4 中 `MODEL = ...` 一行。

## 限制

- 官方資料為每月統計，當日擁擠程度為推估值。
- 只預測西門紅樓一個據點；西門町商圈自 2024 年起才有統計，資料較短，未納入預測。
- 2020–2022 年疫情期間數據異常，以疫情特徵處理；2021 年 6 月因三級警戒閉館，未納入訓練。

## 使用套件

pandas、matplotlib、LightGBM、google-genai、Gradio、requests、SQLite（Python 內建）
