# Gst Insights Api MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Gst Insights Api API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-gst_insights_api`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Gst Insights Api API.

- **PyPI Package**: `bach-gst_insights_api`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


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

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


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

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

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



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
