# 我們的帳本

兩人共用的家用記帳網頁。畫面用 Streamlit 顯示目前總餘額與本月消費，紀錄從 Google 試算表讀取；新增與刪除帳目會送到 Google Apps Script。

## 安裝

需要 Python 3.11 或以上。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows：

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## 設定

在專案根目錄建立 `.streamlit/secrets.toml`。這個檔案已列入 `.gitignore`，請不要提交。

```toml
API_URL = "你的 Apps Script Web App 網址"
SHEET_URL = "你的 Google 試算表編輯網址"
```

- `API_URL`：接收「新增」與「刪除」的 Apps Script 網址。
- `SHEET_URL`：試算表的編輯網址。程式會取 `/edit` 之前的部分，轉成 CSV 匯出網址來讀資料。

## 執行

```bash
streamlit run our_budget/shared_ledger.py
```

瀏覽器開 [http://localhost:8501](http://localhost:8501)。

若部署在 Streamlit Community Cloud，主檔路徑請設為 `our_budget/shared_ledger.py`。

## 資料夾配置

```text
.
├── our_budget/
│   ├── __init__.py           # 套件標記
│   └── shared_ledger.py      # 帳本介面：讀試算表、新增與刪除、餘額與本月消費圓餅圖
├── .devcontainer/
│   └── devcontainer.json     # Codespaces / Dev Container（啟動指令已指向新路徑）
├── requirements.txt          # 依賴：streamlit、pandas、requests
├── .gitignore
└── README.md
```

倉庫裡沒有獨立的資料檔、說明文件或測試，因此沒有另外建立 `data/`、`docs/`、`tests/`。

## 開發容器

接上容器後會安裝 `requirements.txt`，並執行：

```bash
streamlit run our_budget/shared_ledger.py --server.enableCORS false --server.enableXsrfProtection false
```
