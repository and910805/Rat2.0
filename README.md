

# Remote Access Trojan (RAT) — Security Research Demo

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)](https://www.python.org/)  
[![Socket](https://img.shields.io/badge/Socket-Networking-orange)](https://docs.python.org/3/library/socket.html)  
[![License](https://img.shields.io/badge/License-Educational-lightgrey)](#)

---

## 📖 專案簡介
本專案是一個 **遠端控制後門 (RAT) 的研究性範例**，用於學習與分析常見的惡意軟體技術。  
**⚠️ 僅限教育用途，請勿用於任何非法行為。**

此程式模擬了攻擊者如何建立 **C2 (Command & Control) 通道**，並遠端控制受害端。  
研究此程式能幫助防守方更好地理解並偵測此類攻擊。

---

## ⚡ 功能模擬
- 📂 **檔案操作**：上傳 / 下載 / 取得指定 URL 檔案  
- 🖼 **螢幕截圖**：回傳受害端當前畫面  
- ⌨️ **鍵盤側錄**：記錄受害者輸入內容  
- 🔧 **系統操作**：啟動程式、切換目錄  
- 🔄 **持久化機制**：寫入登錄檔，自動隨開機啟動  

---

## ⚙️ 環境需求
- Python 3.9+
- 必要套件：
     ```bash
    pip install mss pynput requests
    ```

---

## 📂 專案結構

```
.
├── client.py        # 模擬受害端，連線至 Server
├── server.py        # 控制端，發送指令並接收回應
├── demo_screens/    # 測試過程截圖
└── README.md        # 說明文件
```



## 🚀 使用流程

1. 啟動 `server.py`（模擬攻擊者端），等待受害端連線。
2. 執行 `client.py`（模擬受害端），建立與伺服器的 socket 連線。
3. 在伺服器端輸入指令，即可進行檔案操作、截圖、鍵盤側錄等測試。
4. 支援的指令包括：

   ```
   cd [path]        # 切換目錄
   download [file]  # 下載檔案
   upload [file]    # 上傳檔案
   get [url]        # 從網路下載檔案
   start [program]  # 執行程式
   screenshot       # 螢幕截圖
   keylog_start     # 開始鍵盤側錄
   keylog_dump      # 傾印側錄檔案
   check            # 檢查系統權限
   q                # 中斷連線
   ```

---

## 🛡️ 防禦觀點

透過分析此程式，可以學到以下防禦啟示：

* **異常持久化行為**：偵測登錄檔新增 `Run` 項目。
* **異常網路連線**：監控持續對外 TCP 連線的行為。
* **可疑檔案行為**：觀察是否有頻繁的檔案上傳 / 下載。
* **鍵盤與螢幕存取**：偵測 `pynput`、`mss` 相關 API 呼叫。

企業可藉由 **EDR / SIEM** 建立行為規則，有效攔截此類攻擊。

---

## 📝 聲明

本專案 **僅限於教育研究用途**，目的是幫助學習資安攻防概念。
請勿將程式用於任何未授權的環境，否則可能觸犯法律。


---

