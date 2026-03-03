# 藥品仿單問答系統 — Groq + Llama-3

利用 Groq 雲端推理平台呼叫 Llama-3.3-70b 大型語言模型，對藥品仿單進行生成式問答（Generative QA）。

## 專案說明

本專案以 Arimidex（anastrozole，安美達錠）中文仿單為資料來源，透過 Prompt-based Generative QA 方式，讓使用者用自然語言詢問藥品相關問題，並由 LLM 根據仿單內容生成繁體中文回答。

- **資料來源**：Arimidex（anastrozole）中文仿單（`arimidex_full_parsed.md`）
- **模型**：`llama-3.3-70b-versatile`（透過 Groq API）
- **方法**：Prompt-based Generative QA

> Phase 1（萃取式問答 / Extractive QA）請見：[medical-leaflet-extractive-qa](../medical-leaflet-extractive-qa/)

## 問答範例

| 問題 | 答案摘要 |
|------|---------|
| 這個藥的適應症是什麼？ | 治療停經後婦女晚期及早期侵犯性乳癌 |
| 副作用有哪些？ | 熱潮紅、關節痛、頭痛、噁心等 |
| 什麼人不能吃？ | 停經前婦女、懷孕或授乳婦女、嚴重腎損傷或肝病患者 |
| 怎麼服用？ | 成人每天口服一錠（1 毫克） |

## 環境設定

### 1. 安裝套件

```bash
pip install groq python-dotenv
```

### 2. 設定 API Key

在專案資料夾建立 `.env` 檔：

```
GROQ_API_KEY=your_groq_api_key_here
```

> 申請 Groq API Key：https://console.groq.com/keys

### 3. 執行 Notebook

用 Jupyter Notebook 或 JupyterLab 開啟 `medical-leaflet-generative-qa-groq-llama3.ipynb`，依序執行各格即可。

## 檔案結構

```
.
├── medical-leaflet-generative-qa-groq-llama3.ipynb  # 主要 Notebook
├── arimidex_full_parsed.md                           # 仿單 Markdown 資料
├── requirements.txt                                  # 套件清單
├── .env                                              # API Key（請自行建立，勿上傳）
└── .gitignore
```

## 技術棧

- Python 3.13
- [Groq](https://groq.com/) — 雲端 LLM 推理平台
- [Llama-3.3-70b-versatile](https://console.groq.com/docs/models) — Meta 開源大型語言模型
- [python-dotenv](https://github.com/theskumar/python-dotenv) — API Key 管理
