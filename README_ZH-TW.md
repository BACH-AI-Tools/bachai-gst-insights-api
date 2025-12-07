# Gst Insights Api MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Gst Insights Api API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-gst_insights_api`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Gst Insights Api API。

- **PyPI 套件名**: `bach-gst_insights_api`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-gst_insights_api
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-gst_insights_api bach_gst_insights_api

# 或指定版本
uvx --from bach-gst_insights_api@latest bach_gst_insights_api
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-gst_insights_api

# 运行（命令名使用下划线）
bach_gst_insights_api
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-gst_insights_api": {
      "command": "uvx",
      "args": ["--from", "bach-gst_insights_api", "bach_gst_insights_api"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-gst_insights_api": {
      "command": "uvx",
      "args": ["--from", "bach-gst_insights_api", "bach_gst_insights_api"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `get_gst_details_using_gst_number_`

Endpoint: /getGSTDetailsUsingGST/:gst  Method: GET  Description: Fetches GST details using the provided GST number.  Parameters:  gst (string, required): A valid GST number (15 characters). Responses:  200 OK: Returns GST details along with a timestamp. 400 Bad Request: Invalid GST number. 500 Internal Server Error: An error occurred on the server. Example Request:   `GET /getGSTDetailsUsingGST/22ABCDE1234F1Z5`

**端点**: `GET /getGSTDetailsUsingGST/{gstNumber}`


**参数**:

- `gstNumber` (string) *必需*: Example value: 27AABCI6363G3ZH



---


### `get_gst_details_using_pan_`

Endpoint: /getGSTDetailsUsingPAN/:pan  Method: GET  Description: Fetches GST details using the provided PAN number.  Parameters:  pan (string, required): A valid PAN number (10 characters). Responses:  200 OK: Returns GST details along with a timestamp. 400 Bad Request: Invalid PAN number. 500 Internal Server Error: An error occurred on the server. Example Request:  `GET /getGSTDetailsUsingPAN/ABCDE1234F`

**端点**: `GET /getGSTDetailsUsingPAN/{panCard}`


**参数**:

- `panCard` (string) *必需*: Example value: AABCI6363G



---


### `get_gst_status_`

Endpoint: /getGSTStatus/:gst  Method: GET  Description: Retrieves the status of the provided GST number.  Parameters:  gst (string, required): A valid GST number (15 characters). Responses:  200 OK: Returns GST status along with a timestamp. 400 Bad Request: Invalid GST number. 500 Internal Server Error: An error occurred on the server.  `GET /getGSTStatus/22ABCDE1234F1Z5`

**端点**: `GET /getGSTStatus/{GSTNumber}`


**参数**:

- `GSTNumber` (string) *必需*: Example value: 27AABCI6363G3ZH



---


### `get_gst_return_filing_status_for_a_specific_year_`

Endpoint: /getGSTReturnFilingStatusSpecificYear/:gst/:year  Method: GET  Description: Fetches the GST return filing status for a specific year using the provided GST number.  Parameters:  gst (string, required): A valid GST number (15 characters). year (string, required): The year for which the status is to be fetched. Responses:  200 OK: Returns GST return filing status for the specific year along with a timestamp. 400 Bad Request: Invalid GST number or year. 500 Internal Server Error: An er...

**端点**: `GET /getGSTReturnFilingStatusSpecificYear/{GSTNumber}/{year}`


**参数**:

- `GSTNumber` (string) *必需*: Example value: 27AABCI6363G3ZH

- `year` (string) *必需*: Example value: 2022-2023



---


### `get_address_using_gst_`

Endpoint: /getAddressUsingGST/:gst  Method: GET  Description: Retrieves the address associated with the provided GST number.  Parameters:  gst (string, required): A valid GST number (15 characters). Responses:  200 OK: Returns the address associated with the GST number along with a timestamp. 400 Bad Request: Invalid GST number. 500 Internal Server Error: An error occurred on the server.  `GET /getAddressUsingGST/22ABCDE1234F1Z5`

**端点**: `GET /getAddressUsingGST/{GSTNumber}`


**参数**:

- `GSTNumber` (string) *必需*: Example value: 27AABCI6363G3ZH



---


### `get_gst_return_filing_status_`

Endpoint: /getGSTReturnFilingStatus/:gst  Method: GET  Description: Fetches the GST return filing status of the provided GST number.  Parameters:  gst (string, required): A valid GST number (15 characters). Responses:  200 OK: Returns GST return filing status along with a timestamp. 400 Bad Request: Invalid GST number. 500 Internal Server Error: An error occurred on the server. Example Request:  `GET /getGSTReturnFilingStatus/22ABCDE1234F1Z5`

**端点**: `GET /getGSTReturnFilingStatus/{GSTNumber}`


**参数**:

- `GSTNumber` (string) *必需*: Example value: 27AABCI6363G3ZH



---


### `validate_gst_number_`

Endpoint: /validateGSTNumber/:gst  Method: GET  Description: Validates the provided GST number.  Parameters:  gst (string, required): A valid GST number (15 characters). Responses:  200 OK: Returns validation results along with a timestamp. 400 Bad Request: Invalid GST number. 500 Internal Server Error: An error occurred on the server.  `GET /validateGSTNumber/22ABCDE1234F1Z5`

**端点**: `GET /validateGSTNumber/{GSTNumber}`


**参数**:

- `GSTNumber` (string) *必需*: Example value: 27AABCI6363G3ZH



---


### `get_gst_details_using_company_name_`

Endpoint: /getGSTDetailsUsingCompanyName/:companyName  Method: GET  Description: Fetches GST details using the provided company name.  Parameters:  companyName (string, required): The name of the company. Responses:  200 OK: Returns GST details along with a timestamp. 400 Bad Request: Invalid company name. 500 Internal Server Error: An error occurred on the server. Example Request:  `GET /getGSTDetailsUsingCompanyName/jio`

**端点**: `GET /getGSTDetailsUsingCompanyName/{name}`


**参数**:

- `name` (string) *必需*: Example value: Reliance Jio Infocomm Limited



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
