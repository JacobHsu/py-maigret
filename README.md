# Maigret

<div align="center">
  <div>
    <a href="https://pypi.org/project/maigret/">
        <img alt="PyPI version badge for Maigret" src="https://img.shields.io/pypi/v/maigret?style=flat-square" />
    </a>
    <a href="https://pepy.tech/project/maigret">
      <img alt="Total downloads" src="https://static.pepy.tech/badge/maigret" />
      <img alt="Downloads/month" src="https://static.pepy.tech/badge/maigret/month" />
    </a>
  </div>
  <div>
    <a href="https://github.com/soxoj/maigret">
        <img alt="View count for Maigret project" src="https://komarev.com/ghpvc/?username=maigret&color=brightgreen&label=views&style=flat-square" />
    </a>
    <a href="https://github.com/soxoj/maigret">
        <img alt="Minimum Python version required: 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-brightgreen?style=flat-square" />
    </a>
    <a href="https://github.com/soxoj/maigret/blob/main/LICENSE">
        <img alt="License badge for Maigret" src="https://img.shields.io/github/license/soxoj/maigret?style=flat-square" />
    </a>
  </div>
  <br>
  <div>
    <img src="https://raw.githubusercontent.com/soxoj/maigret/main/static/maigret.png" height="300" alt="Maigret logo"/>
  </div>
  <br>
  <div>
    <a href="https://codewiki.google/github.com/soxoj/maigret">
        <img alt="Ask Code Wiki about Maigret" src="https://img.shields.io/badge/Code_Wiki-ask_about_repo-yellow?logo=googlegemini" />
    </a>
    <a href="https://deepwiki.com/soxoj/maigret">
        <img alt="Ask DeepWiki about Maigret" src="https://img.shields.io/badge/DeepWiki-ask_about_repo-yellow" />
    </a>
  </div>
  <br>
  <div>
    <a href="README.en.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <b>繁體中文</b>
  </div>
  <br>
</div>

**Maigret** 僅憑**使用者名稱**就能蒐集個人檔案，於海量網站上檢查帳號是否存在，並從網頁中擷取所有可取得的資訊。**無需任何 API Key**。**[AI 剖析（Demo）](#ai-analysis)**。

## 目錄

- [一分鐘入門](#in-one-minute)
- [主要功能](#main-features)
- [示範](#demo)
- [安裝](#installation)
- [使用方式](#usage)
- [貢獻](#contributing)
- [商業用途](#commercial-use)
- [關於](#about)

<a id="in-one-minute"></a>
## 一分鐘入門

請確認你已安裝 Python 3.10 或更高版本。

```bash
pip install maigret
maigret YOUR_USERNAME
```

不想安裝？可以試試 [社群 Telegram 機器人](https://sites.google.com/view/maigret-bot-link) 或 [Cloud Shell](#cloud-shells)。

想要 Web UI？請參閱 [如何啟動](#web-interface)。

延伸閱讀：[快速開始](https://maigret.readthedocs.io/en/latest/quick-start.html)。

<a id="main-features"></a>
## 主要功能

- 支援 3,000+ 網站（[查看完整清單](https://github.com/soxoj/maigret/blob/main/sites.md)）。預設執行會檢查流量排名前 500 的網站；使用 `-a` 可掃描全部，或以 `--tags` 依分類/國家篩選。
- 可內嵌至 Python 專案 — 直接 `import maigret` 以程式化方式執行搜尋（請見 [函式庫使用方式](https://maigret.readthedocs.io/en/latest/library-usage.html)）。
- 透過 [socid_extractor](https://github.com/soxoj/socid_extractor) 從個人頁面與站點 API [擷取](https://github.com/soxoj/socid_extractor) 所有可取得的帳號擁有者資訊，包含其他帳號的連結。
- 以發現的使用者名稱與其他 ID 進行遞迴搜尋。
- 可依標籤（網站分類、國家）進行篩選。
- 偵測並部分繞過封鎖、審查與 CAPTCHA。
- 每次執行皆會從 GitHub 取得[自動更新的站點資料庫](https://maigret.readthedocs.io/en/latest/settings.html#database-auto-update)（每 24 小時更新一次），離線時則回退至內建資料庫。
- 可搭配 Tor 與 I2P 網站使用，並可檢查網域。
- 內附 [Web 介面](#web-interface)，可在單一頁面瀏覽結果圖譜並下載各種格式的報告。
- 可選的 [AI 分析模式](#ai-analysis)（`--ai`），透過 OpenAI 相容 API 將原始結果轉為簡短的調查摘要。

完整功能清單請見 [features 文件](https://maigret.readthedocs.io/en/latest/features.html)。

### 採用者

基於 Maigret 打造的專業 OSINT 與社群媒體分析工具：

<a href="https://github.com/SocialLinks-IO/sociallinks-api"><img height="60" alt="Social Links API" src="https://github.com/user-attachments/assets/789747b2-d7a0-4d4e-8868-ffc4427df660"></a>
<a href="https://sociallinks.io/products/sl-crimewall"><img height="60" alt="Social Links Crimewall" src="https://github.com/user-attachments/assets/0b18f06c-2f38-477b-b946-1be1a632a9d1"></a>
<a href="https://usersearch.ai/"><img height="60" alt="UserSearch" src="https://github.com/user-attachments/assets/66daa213-cf7d-40cf-9267-42f97cf77580"></a>

<a id="demo"></a>
## 示範

### 影片

<a href="https://asciinema.org/a/Ao0y7N0TTxpS0pisoprQJdylZ">
  <img src="https://asciinema.org/a/Ao0y7N0TTxpS0pisoprQJdylZ.svg" alt="asciicast" width="600">
</a>

### 報告範例

[PDF 報告](https://raw.githubusercontent.com/soxoj/maigret/main/static/report_alexaimephotographycars.pdf)、[HTML 報告](https://htmlpreview.github.io/?https://raw.githubusercontent.com/soxoj/maigret/main/static/report_alexaimephotographycars.html)

![HTML 報告截圖](https://raw.githubusercontent.com/soxoj/maigret/main/static/report_alexaimephotography_html_screenshot.png)

![XMind 8 報告截圖](https://raw.githubusercontent.com/soxoj/maigret/main/static/report_alexaimephotography_xmind_screenshot.png)

[完整 Console 輸出範例](https://raw.githubusercontent.com/soxoj/maigret/main/static/recursive_search.md)

<a id="installation"></a>
## 安裝

已經跑過 [一分鐘入門](#in-one-minute) 了？那就完成了。以下是其他安裝方式。

不想安裝任何東西？請使用 [社群 Telegram 機器人](https://sites.google.com/view/maigret-bot-link)。

### Windows

從 [Releases](https://github.com/soxoj/maigret/releases) 下載 `maigret_standalone.exe`。有兩種啟動方式：

- **直接雙擊執行** — Maigret 會詢問使用者名稱、執行預設搜尋，並在最後暫停，讓報告連結保持可見。
- **從終端機執行** — 開啟命令提示字元（按 `Win+R`，輸入 `cmd`，按 Enter）或 PowerShell，以傳入額外參數：

```cmd
cd %USERPROFILE%\Downloads
maigret_standalone.exe USERNAME
maigret_standalone.exe USERNAME --html       :: 同時儲存 HTML 報告
maigret_standalone.exe --help                :: 列出所有選項
```

影片教學：https://youtu.be/qIgwTZOmMmM 。

<a id="cloud-shells"></a>
### Cloud Shells

透過 Cloud Shell 或 Jupyter Notebook 在瀏覽器中執行 Maigret：

<a href="https://console.cloud.google.com/cloudshell/open?git_repo=https://github.com/soxoj/maigret&tutorial=cloudshell-tutorial.md"><img src="https://user-images.githubusercontent.com/27065646/92304704-8d146d80-ef80-11ea-8c29-0deaabb1c702.png" alt="Open in Cloud Shell" height="50"></a>
<a href="https://repl.it/github/soxoj/maigret"><img src="https://replit.com/badge/github/soxoj/maigret" alt="Run on Replit" height="50"></a>

<a href="https://colab.research.google.com/gist/soxoj/879b51bc3b2f8b695abb054090645000/maigret-collab.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" height="45"></a>
<a href="https://mybinder.org/v2/gist/soxoj/9d65c2f4d3bec5dd25949197ea73cf3a/HEAD"><img src="https://mybinder.org/badge_logo.svg" alt="Open In Binder" height="45"></a>

### 本機安裝（pip）

```bash
# 從 PyPI 安裝
pip3 install maigret

# 使用
maigret username
```

### 從原始碼安裝

```bash
# 或自行 clone 並手動安裝
git clone https://github.com/soxoj/maigret && cd maigret

# 建置與安裝
pip3 install .

# 使用
maigret username
```

### Docker

提供兩種映像檔變體：

- `soxoj/maigret:latest` — CLI 模式（預設）
- `soxoj/maigret:web` — 自動啟動 [Web 介面](#web-interface)

```bash
# 官方映像檔（CLI）
docker pull soxoj/maigret

# CLI 使用方式
docker run -v /mydir:/app/reports soxoj/maigret:latest username --html

# Web UI（開啟 http://localhost:5000）
docker run -p 5000:5000 soxoj/maigret:web

# 自訂連接埠的 Web UI
docker run -e PORT=8080 -p 8080:8080 soxoj/maigret:web

# 手動建置
docker build -t maigret .                  # CLI 映像檔（預設 target）
docker build --target web -t maigret-web . # Web UI 映像檔
```

### 疑難排解

建置錯誤？請參閱 [疑難排解指南](https://maigret.readthedocs.io/en/latest/installation.html#troubleshooting)。

PDF 報告（`--pdf`）為選用功能 — 透過 `pip install 'maigret[pdf]'` 安裝。在 Linux/macOS 上需要系統層級的繪圖函式庫；各 OS 的安裝步驟請參閱 [PDF 報告章節](https://maigret.readthedocs.io/en/latest/installation.html#optional-pdf-reports-maigret-pdf)。

<a id="usage"></a>
## 使用方式

### 範例

```bash
# 產生 HTML、PDF 與 Xmind8 報告
maigret user --html
maigret user --pdf
maigret user --xmind # 輸出格式不相容於 xmind 2022+

# 機器可讀的匯出格式
maigret user --json ndjson   # newline-delimited JSON（也可用 --json simple）
maigret user --csv
maigret user --txt
maigret user --graph         # 互動式 D3 圖表（HTML）

# 在標籤為 photo 與 dating 的網站搜尋
maigret user --tags photo,dating

# 在標籤為 us 的網站搜尋
maigret user --tags us

# 標示頁面同時提及特定關鍵字的網站
maigret user --keywords python rust
# 命中關鍵字的網站會以亮綠色「[++]」標示

# 同時搜尋三個使用者名稱於所有可用網站
maigret user1 user2 user3 -a

# AI 輔助調查摘要（需要 OPENAI_API_KEY）
maigret user --ai
```

執行 `maigret --help` 可查看所有選項。文件：[CLI 選項](https://maigret.readthedocs.io/en/latest/command-line-options.html)、[更多範例](https://maigret.readthedocs.io/en/latest/usage-examples.html)。遇到 403 或逾時？請參閱 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)。

<a id="web-interface"></a>
### Web 介面

Maigret 內建 Web UI，提供結果圖譜與可下載的報告。

<details>
<summary>Web 介面截圖</summary>

![Web 介面：起始畫面](https://raw.githubusercontent.com/soxoj/maigret/main/static/web_interface_screenshot_start.png)

![Web 介面：結果畫面](https://raw.githubusercontent.com/soxoj/maigret/main/static/web_interface_screenshot.png)

</details>

```console
maigret --web 5000
```

開啟 http://127.0.0.1:5000 ，輸入使用者名稱，即可查看結果。

### Python 函式庫

**Maigret 可內嵌至你自己的 Python 專案。** CLI 只是一個薄薄的包裝層，背後是一個你可以直接呼叫的非同步函式 — 你可以自由打造客製化的工作流程、將結果餵入自家工具，或嵌入更大型的 OSINT 工作流程中。

完整可運作範例、async 模式以及如何依標籤篩選網站，請見 [函式庫使用指南](https://maigret.readthedocs.io/en/latest/library-usage.html)。

### 實用的 CLI 參數

- `--parse URL` — 解析個人頁面、擷取 ID/使用者名稱，並以此觸發遞迴搜尋。
- `--permute` — 由兩個或多個輸入產生可能的使用者名稱變形（例如 `john doe` → `johndoe`、`j.doe`…）並全部搜尋。
- `--self-check [--auto-disable]` — 對線上網站驗證 `usernameClaimed` / `usernameUnclaimed` 配對，供維護者稽核資料庫使用。
- `--ai` / `--ai-model` — 對搜尋結果執行 [AI 分析](#ai-analysis)，並將簡短的調查摘要串流輸出至終端機。

<a id="ai-analysis"></a>
### AI 分析

[![asciicast](https://asciinema.org/a/979404.svg)](https://asciinema.org/a/979404)

`--ai` 會蒐集搜尋結果、建立內部 Markdown 報告，並送至 OpenAI 相容的 chat completion 端點，產生一份簡短、中性的調查摘要（可能的本名、所在地、職業、興趣、語言、信心度、後續調查線索）。逐站進度將被抑制，模型輸出會串流至 stdout。

```bash
export OPENAI_API_KEY=sk-...
maigret user --ai

# 指定其他模型
maigret user --ai --ai-model gpt-4o-mini
```

API Key 也可在 `settings.json` 中以 `openai_api_key` 設定。端點預設為 `https://api.openai.com/v1`，但可透過 `settings.json` 中的 `openai_api_base_url` 指向任何 OpenAI 相容 API（Azure OpenAI、OpenRouter、本機伺服器…）。完整選項請見 [settings 文件](https://maigret.readthedocs.io/en/latest/settings.html)。

### Tor / I2P / 代理

Maigret 可透過代理、Tor 或 I2P 執行檢查 — 對於 `.onion` / `.i2p` 網站，以及繞過封鎖機房 IP 的 WAF，特別有用。

```bash
# 任意 HTTP/SOCKS 代理
maigret user --proxy socks5://127.0.0.1:1080

# Tor（預設閘道 socks5://127.0.0.1:9050）
maigret user --tor-proxy socks5://127.0.0.1:9050

# I2P（預設閘道 http://127.0.0.1:4444）
maigret user --i2p-proxy http://127.0.0.1:4444
```

執行指令前請先啟動你的 Tor / I2P 服務 — Maigret 不會代為管理這些閘道。

### Cloudflare 繞過

> **實驗性功能。** Cloudflare webgate 仍在積極開發中；設定 schema、CLI 行為與納入路由的網站清單皆可能變動，不保證向下相容。

資料庫中有一部分網站需要真正的瀏覽器來解開 JavaScript 挑戰。Maigret 可將這些檢查交給本機的 [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) 實例處理：

```bash
docker run -d -p 8191:8191 --name flaresolverr ghcr.io/flaresolverr/flaresolverr:latest
maigret --cloudflare-bypass <username>
```

此繞過功能為 opt-in（`--cloudflare-bypass` 或於 `settings.json` 中設定 `cloudflare_bypass.enabled`），且僅對 `protection` 欄位相符的網站觸發。後端選項與設定方式請見 [功能文件](https://maigret.readthedocs.io/en/latest/features.html#cloudflare-bypass)。

<a id="contributing"></a>
## 貢獻

請以最小幅度的方式於 `data.json` 中新增或修正網站（請勿使用 `json.load`/`json.dump`），接著執行 `./utils/update_site_data.py` 以重新產生 `sites.md` 與資料庫 metadata，最後開啟 Pull Request。更多細節請見 [CONTRIBUTING 指南](https://github.com/soxoj/maigret/blob/main/CONTRIBUTING.md) 與 [開發文件](https://maigret.readthedocs.io/en/latest/development.html)。版本紀錄：[CHANGELOG.md](CHANGELOG.md)。

<a id="commercial-use"></a>
## 商業用途

開源版 Maigret 採 MIT 授權，可無限制免費商用 — 但網站檢查邏輯會隨時間失效，需要持續維護。

如需正式商業應用 — 例如 **每日更新的站點資料庫** 或 **使用者名稱檢查 API** — 歡迎洽詢：📧 [maigret@soxoj.com](mailto:maigret@soxoj.com)

- 私有站點資料庫 — 5,000+ 網站，每日更新（與公開的開源資料庫分離）
- 使用者名稱檢查 API — 將 Maigret 整合進你的產品

<a id="about"></a>
## 關於

### 免責聲明

**僅限教育與合法用途。** 使用者需自行負責遵守所在地的相關法律（GDPR、CCPA 等）。作者不對任何濫用行為負責。

### 意見回饋

[開立 Issue](https://github.com/soxoj/maigret/issues) · [GitHub Discussions](https://github.com/soxoj/maigret/discussions) · [Telegram](https://t.me/soxoj)

### SOWEL 分類

使用到的 OSINT 技術：
- [SOTL-2.2. Search For Accounts On Other Platforms](https://sowel.soxoj.com/other-platform-accounts)
- [SOTL-6.1. Check Logins Reuse To Find Another Account](https://sowel.soxoj.com/logins-reuse)
- [SOTL-6.2. Check Nicknames Reuse To Find Another Account](https://sowel.soxoj.com/nicknames-reuse)

### 授權

MIT © [Maigret](https://github.com/soxoj/maigret)
