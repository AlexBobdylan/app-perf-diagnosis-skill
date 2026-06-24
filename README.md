# 🔍 App Performance Diagnosis Skill

[![SKILL.md](https://img.shields.io/badge/format-SKILL.md-blue)](https://github.com/anthropics/skill-md-spec)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.0-green.svg)]()

> **行動 App 效能異常全自動化診斷技能** — 手機發熱/卡頓/耗電？讓 AI 自動幫你找出根因！

---

## ✨ 這個 Skill 做什麼？

當使用者回報 App 出現**手機發熱、高耗電、畫面卡頓**等效能異常時，這個 AI 技能會**自動執行 7 個診斷階段**，從環境檢查到程式碼掃描，最終產出一份結構化的修復報告。

```
使用者描述症狀
    ↓
【階段 1】問題確認與環境準備
    ↓
【階段 2】自動清理舊進程 → 啟動 Profile 模式
    ↓
【階段 3】透過 VM Service API 自動收集 CPU 數據
    ↓
【階段 4】Log 關鍵字自動判讀（🔴致命/🟡警告/🟢資訊）
    ↓
【階段 5】原始碼反模式掃描（16 種已知反模式）
    ↓
【階段 6】記憶體分析（Heap / External Memory）
    ↓
【階段 7】產出標準化效能診斷報告
```

---

## 🎯 適用情境

| 症狀 | 本 Skill 能做的事 |
|------|------------------|
| 📱 手機異常發熱 | 自動定位 CPU 熱點函式，區分 WebView / Widget / 原生層問題 |
| 🔋 電池消耗過快 | 掃描 Timer.periodic、setInterval 等持續性運算 |
| 🐌 畫面卡頓掉幀 | 分析 build() 複雜度、setState 高頻呼叫 |
| 💥 App 閃退 / ANR | 記憶體洩漏偵測、資源未釋放掃描 |
| 🌐 WebView 頁面過熱 | JavaScript 注入反模式分析 |

---

## 🚀 安裝方式

### 方式一：複製到專案（推薦）

```bash
# 在你的 Flutter 專案根目錄下執行
mkdir -p .agents/skills
cd .agents/skills
git clone https://github.com/YOUR_USERNAME/app-perf-diagnosis-skill.git app-perf-diagnosis
```

安裝後的目錄結構：
```
your-flutter-project/
└── .agents/
    └── skills/
        └── app-perf-diagnosis/
            └── SKILL.md
```

### 方式二：全域安裝

```bash
# 安裝到全域 skills 目錄，所有專案都能使用
# Windows
mkdir %USERPROFILE%\.gemini\config\skills\app-perf-diagnosis
copy SKILL.md %USERPROFILE%\.gemini\config\skills\app-perf-diagnosis\
```

---

## 📖 使用方式

安裝完成後，在 AI 對話中**直接描述症狀**，Skill 就會自動觸發：

```
💬 「我的 App 用了一段時間後手機很燙」
💬 「WebView 那個畫面好像很耗電」
💬 「製程監控頁面很卡頓，幫我看看」
💬 「flutter run --profile 的截圖在這，幫我分析」
```

---

## 🔬 核心功能詳解

### 1. 具體可執行的 VM Service API 指令
不只是「告訴你概念」，而是**直接提供完整的 PowerShell 腳本**，AI 可以自動呼叫 Dart VM Service API 收集 CPU Samples 並解析 Top 10 熱點函式。

### 2. 擴大版反模式掃描清單（4 大類 16 項）

| 類別 | 掃描項目數 |
|------|-----------|
| 🔴 WebView 致命反模式 | 4 項 |
| 🟡 Widget 重建過度 | 3 項 |
| 🟡 資源未釋放 | 6 項 |
| 🟡 圖片與資源效能 | 3 項 |

### 3. Log 關鍵字自動判讀
自動比對終端機輸出，將 `Skipped N frames!`、`OutOfMemoryError`、`MutationObserver` 等關鍵字歸類為三個嚴重等級。

### 4. 記憶體分析
透過 `getAllocationProfile` API 取得 Heap 使用率與 External Memory，搭配判讀規則表自動評估。

### 5. 標準化報告範本
固定六大區塊：問題摘要、CPU 數據、記憶體數據、原始碼定位、修復前後對比、後續建議。

---

## 📋 實際產出範例

使用本 Skill 診斷後，會自動產出如下格式的報告：

```markdown
# 📋 效能診斷報告

## 一、問題摘要
| 項目 | 內容 |
|------|------|
| 使用者回報症狀 | 手機發熱 + 畫面卡頓 |
| 根因判定 | WebView 高頻 JS 注入導致 Platform Channel 過載 |
| 嚴重等級 | 🔴 致命 |

## 二、CPU 分析數據
| 排名 | 函式名稱 | 佔比 | 歸因 |
|------|---------|------|------|
| 1 | PigeonCodec.writeValue | 23.5% | WebView 通訊 |
| 2 | StandardMessageCodec.encodeMessage | 18.2% | 訊息序列化 |
...
```

---

## 🛠️ 技術需求

- **Flutter SDK**：2.x 以上
- **開發環境**：Android Studio 或 VS Code
- **裝置**：實體 Android/iOS 裝置（Profile 模式不支援模擬器）
- **AI 助手**：支援 SKILL.md 格式的 AI 編碼助手

---

## 🤝 貢獻

歡迎透過 Issue 或 Pull Request 貢獻：
- 新增更多效能反模式
- 擴充對 React Native / Capacitor 等框架的支援
- 補充 macOS / Linux 的指令版本
- 翻譯成其他語言

---

## 📄 授權

本專案採用 [MIT License](LICENSE) 授權。

---

## 📌 開發背景

本 Skill 源自一個真實的生產環境案例：Flutter App 的 WebView 製程監控頁面導致手機嚴重發熱。經過完整的診斷流程後，我們發現根因是 `Timer.periodic` + `runJavaScript` + `setInterval` + `MutationObserver` 的四層堆疊，導致 CPU 持續高負載。

為了讓這套診斷經驗**不再只存在於個人腦中**，我們將整個流程標準化為 SOP，並進一步封裝為這個可重複呼叫的 AI 技能。
