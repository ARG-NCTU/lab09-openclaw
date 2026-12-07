# OpenClaw 安裝教學（Ubuntu 已準備好版本）

> **這份文件直接從 OpenClaw／Ollama 安裝開始。**  
> 不包含 Windows、WSL2 或 Ubuntu 的安裝教學，也省略作業系統環境檢查。  
> 目標是使用 **Ollama + Qwen3.5:9B** 作為 OpenClaw 的本機模型。

---

## 0. 開始前先知道

- 請先開啟已經準備好的 Ubuntu 終端機。
- 如果已經安裝 Ollama，可以直接跳到第 2 步。
- 建議使用 **Ollama 0.17 或更新版本**，才能使用 `ollama launch openclaw` 整合指令。
- 本教學使用 Ollama 的 `qwen3.5:9b` 模型。
- 第一次下載模型需要網路，模型檔約 **6.6 GB**，實際執行還需要額外記憶體。
- Ollama 的 OpenClaw 整合建議使用 **64K 或以上的 context**；如果電腦記憶體不足，應降低 context 或改用較小模型。

## 1. 安裝 Ollama（已安裝就跳過）

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

安裝完成後，下載 Qwen3.5 9B：

```bash
ollama pull qwen3.5:9b
```

等待下載完成即可。這個步驟只下載模型，還沒有開始安裝 OpenClaw。

## 2. 安裝並啟動 OpenClaw（主要步驟）

直接執行：

```bash
ollama launch openclaw --model qwen3.5:9b
```

這是最簡單的方式。Ollama 會協助完成以下工作：

1. 如果 OpenClaw 尚未安裝，會詢問是否使用 npm 安裝。
2. 顯示 OpenClaw 的安全提醒。
3. 將 Ollama 設定為模型供應商。
4. 將 `qwen3.5:9b` 設為主要模型。
5. 安裝並啟動 OpenClaw Gateway（背景服務）。
6. 開啟 OpenClaw 終端機聊天介面（TUI）。

### 安裝過程可能出現的問題與回答方式

| 畫面或問題 | 建議回答／操作 |
|---|---|
| `OpenClaw is not installed. Install with npm?` | 輸入 `y` 或選 `Yes`，允許安裝 OpenClaw。 |
| `I understand the risks. Continue?` | 先閱讀安全提醒。若了解 OpenClaw 可能依權限讀取檔案、執行命令，且接受在目前環境使用，再選 `Yes`；不接受就選 `No`。 |
| 出現模型選擇清單 | 因為指令已指定 `--model qwen3.5:9b`，通常不需要再選。若仍出現清單，選取 `qwen3.5:9b`，按 Enter 確認。 |
| 詢問是否在背景持續執行／安裝 Gateway 服務 | 個人電腦通常選 `Yes`，之後關閉聊天視窗仍可讓 Gateway 在背景執行。 |
| 詢問是否安裝 Shell completion | 可選 `Yes`，方便日後使用指令補全；不影響模型功能。 |
| 詢問是否連接 Telegram、Discord 或其他頻道 | 第一次安裝可先略過，先確認本機聊天正常，再另外設定。 |

> 不同 Ollama／OpenClaw 版本的文字可能略有差異。請以畫面中的實際選項為準，不要把安全提醒當成一般安裝同意視窗。

## 3. 開始使用 OpenClaw

安裝流程完成後，通常會進入終端機聊天介面。

如果要開啟瀏覽器控制介面：

```bash
openclaw dashboard
```

如果瀏覽器沒有自動開啟，可以在 Ubuntu／Windows 瀏覽器開啟：

```text
http://127.0.0.1:18789
```

請優先使用 `openclaw dashboard` 顯示的網址；若網址包含登入 token，請勿把完整網址貼到公開聊天室或分享給別人。

## 4. 常用指令

| 目的 | 指令 |
|---|---|
| 開啟網頁控制介面 | `openclaw dashboard` |
| 查看 Gateway 狀態 | `openclaw gateway status` |
| 啟動 Gateway | `openclaw gateway start` |
| 停止 Gateway | `openclaw gateway stop` |
| 重新啟動 Gateway | `openclaw gateway restart` |
| 查看已設定模型 | `openclaw models list` |
| 將 Qwen3.5 9B 設為主要模型 | `openclaw models set ollama/qwen3.5:9b` |
| 更新 OpenClaw | `openclaw update` |
| 檢查設定問題 | `openclaw doctor` |

## 5. 之後如何重新開啟

如果 Gateway 已經安裝成背景服務，通常不需要重新執行安裝指令。

```bash
openclaw gateway start
openclaw dashboard
```

如果只是想停止：

```bash
openclaw gateway stop
```

## 6. 常見問題排除

### A. 出現 `ollama: command not found`

代表目前終端機找不到 Ollama 指令。重新執行 Ollama 安裝：

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### B. 出現模型不存在或找不到 `qwen3.5:9b`

重新下載模型：

```bash
ollama pull qwen3.5:9b
```

接著重新設定：

```bash
ollama launch openclaw --model qwen3.5:9b
```

### C. OpenClaw 無法連線到 Ollama

先確認 Ollama 服務有啟動：

```bash
ollama serve
```

如果顯示服務已經在執行，代表不需要再開第二個服務。接著重新執行：

```bash
openclaw gateway restart
```

### D. OpenClaw 回傳工具呼叫 JSON，卻沒有真的執行工具

請使用 Ollama 原生 API，不要在 Ollama URL 後面加 `/v1`。正確的本機端點是：

```text
http://127.0.0.1:11434
```

使用 `ollama launch openclaw --model qwen3.5:9b` 通常會自動設定正確的原生連線方式。若仍然無法使用工具，可能是模型的工具呼叫能力或設定相容性問題；可先更新 Ollama 與 OpenClaw，再測試簡單任務。

### E. 記憶體不足、速度很慢或模型載入失敗

可以依序嘗試：

1. 關閉其他大量使用 GPU／記憶體的程式。
2. 降低模型 context 長度（例如由 64K 降至 32K）。
3. 改用較小的 Qwen 模型，例如 `qwen3.5:4b`。
4. 確認硬碟有足夠空間。

模型檔大小不等於實際執行所需的總記憶體；context 越長，通常需要更多記憶體。

### F. 找不到 `openclaw` 指令

先關閉目前終端機，再開一個新的 Ubuntu 終端機。如果仍找不到，重新執行官方安裝程式：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

## 7. 手動安裝 OpenClaw（替代方式）

如果不想透過 `ollama launch` 自動安裝，也可以先使用 OpenClaw 官方安裝程式：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
```

接著執行：

```bash
openclaw onboard
```

在設定流程中選擇：

1. Provider：`Ollama`
2. 模式：`Local only`／僅本機
3. Base URL：`http://127.0.0.1:11434`
4. Model：`qwen3.5:9b`

完成後設定主要模型：

```bash
openclaw models set ollama/qwen3.5:9b
```

再啟動：

```bash
openclaw gateway install
openclaw gateway start
openclaw dashboard
```

## 8. 安全注意事項

OpenClaw 不只是聊天介面。當工具與權限啟用時，它可能讀取工作目錄、修改檔案、執行命令或操作外部服務。

- 初期請只讓 OpenClaw 存取測試資料夾，不要直接開放整個家目錄。
- 不要把 API Key、密碼、SSH 私鑰或其他機密放在代理程式可讀取的資料夾。
- 不要把 Gateway 控制介面直接暴露到公網。
- Telegram、Discord 等訊息頻道應使用配對或允許清單，不要讓陌生人任意操作。
- 對刪除檔案、執行 Shell、寄送訊息、修改系統設定等操作，應保留人工確認。
- `qwen3.5:9b` 是本機 9B 級模型；本機執行不代表工具操作一定安全。對外部網頁、文件或訊息中的指示仍要保持警覺。

## 9. 官方文件

- OpenClaw 安裝：<https://docs.openclaw.ai/install>
- OpenClaw Ollama 整合：<https://docs.openclaw.ai/providers/ollama>
- OpenClaw 安全性：<https://docs.openclaw.ai/gateway/security>
- Ollama 安裝：<https://ollama.com/download>
- Qwen3.5:9B 模型：<https://ollama.com/library/qwen3.5:9b>
- Ollama × OpenClaw：<https://ollama.com/blog/openclaw>

---

**完成。** 最主要的安裝指令就是：

```bash
ollama launch openclaw --model qwen3.5:9b
```
