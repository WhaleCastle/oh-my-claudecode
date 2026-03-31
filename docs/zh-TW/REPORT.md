# oh-my-claudecode (OMC) 完整介紹報告

## 一、這是什麼？

**oh-my-claudecode**（簡稱 **OMC**）是一套建構在 **Claude Code** 之上的**智慧多代理協作框架（Multi-Agent Orchestration Layer）**。它讓多個專門化的 AI 代理（**Agents**）像一個軟體開發團隊一樣分工合作，自動完成複雜的程式開發任務。

簡單來說：你只需要用自然語言下達指令，OMC 就會自動把工作拆分、分配給最適合的代理，並且追蹤進度直到任務完成並驗證通過。

---

## 二、核心架構

OMC 的系統由四大核心元件組成：

```
使用者輸入 → Hooks（事件偵測） → Skills（行為注入）
          → Agents（任務執行） → State（進度追蹤）
```

### 1. Hooks（鉤子系統）

**Hooks** 是事件驅動機制，在特定生命週期節點自動觸發行為：

| Hook 名稱 | 作用 |
|-----------|------|
| **UserPromptSubmit** | 偵測關鍵字，自動觸發對應技能 |
| **SessionStart** | 載入上下文與專案記憶 |
| **PreToolUse** | 強制執行模型參數（例如指定使用 **Opus**） |
| **PostToolUse** | 驗證結果與更新狀態 |
| **PreCompact** | 上下文壓縮前的最佳化處理 |

### 2. Agents（代理系統）

OMC 內建 **19 個專門化代理**，分為四大類：

#### 建構與分析類（Build/Analysis Lane）
| 代理 | 模型 | 職責 |
|------|------|------|
| **explore** | Haiku | 快速探索程式庫結構 |
| **analyst** | Opus | 需求分析、發現約束條件 |
| **planner** | Opus | 任務排序、制定執行計畫 |
| **architect** | Opus | 系統設計、介面定義（唯讀） |
| **debugger** | Sonnet | 根因分析、故障診斷 |
| **executor** | Sonnet | 程式碼實作、重構 |
| **verifier** | Sonnet | 完成度驗證、測試充分性評估 |
| **tracer** | Sonnet | 證據導向的因果追蹤 |

#### 審查類（Review Lane）
| 代理 | 模型 | 職責 |
|------|------|------|
| **code-reviewer** | Opus | 全面程式碼審查 |
| **security-reviewer** | Sonnet | 安全漏洞掃描 |

#### 領域專家類（Domain Lane）
| 代理 | 模型 | 職責 |
|------|------|------|
| **test-engineer** | Sonnet | 測試策略與覆蓋率規劃 |
| **designer** | Sonnet | UI/UX 設計 |
| **writer** | Haiku | 文件撰寫 |
| **qa-tester** | Sonnet | 互動式品質驗證 |
| **scientist** | Sonnet | 數據分析與統計研究 |
| **git-master** | Sonnet | Git 操作與提交策略 |
| **document-specialist** | Sonnet | 外部文件查找 |
| **code-simplifier** | Opus | 程式碼簡化與可讀性改善 |

#### 協調類（Coordination Lane）
| 代理 | 模型 | 職責 |
|------|------|------|
| **critic** | Opus | 計畫缺漏分析、多角度審查 |

### 3. Skills（技能系統）

**Skills** 是可呼叫的工作流程，共有 **32 個技能**，透過 `/oh-my-claudecode:<name>` 或**關鍵字（Magic Keywords）**自動觸發。

### 4. State（狀態管理）

所有進度、記憶、計畫都持久化存放在 `.omc/` 資料夾中，確保跨**會話（Session）**的連續性。

---

## 三、最佳使用場景

### 場景 1：從模糊想法到完整功能（Full Pipeline）

> 「我想做一個使用者認證系統」

推薦流程：
```
/deep-interview → 蘇格拉底式問答，釐清需求（模糊度 ≤ 20%）
  → /ralplan → 共識規劃（Planner + Architect + Critic 三方核准）
  → /autopilot → 自動執行 → QA → 驗證 → 完成
```

這是最完整的流程，適合**需求不明確、規模較大**的任務。

### 場景 2：有明確目標的團隊協作（Team Mode）

> 「修復所有 TypeScript 錯誤」

```
/team 3:executor "fix all TypeScript errors"
```

這會啟動 **3 個 executor 代理**平行工作，自動分配子任務、追蹤進度、處理失敗。

其他範例：
```
/team 5:debugger "debug the auth module"        # 5 個除錯代理
/team 2:designer "implement responsive layouts"  # 2 個設計代理
/team N:codex "review architecture"              # 使用 Codex CLI
```

### 場景 3：保證完成的持久迴圈（Ralph Mode）

> 「建一個 REST API 並確保所有功能正常」

```
ralph build a complete REST API with CRUD operations
```

**Ralph Mode** 會：
1. 自動產生 **PRD（產品需求文件）**
2. 逐一完成每個 **User Story**
3. 每完成一項就用新鮮證據驗證
4. 失敗則自動重試
5. 全部完成後執行 **deslop（清理冗餘程式碼）**

適合**必須保證完成**的重要任務。

### 場景 4：快速全自動執行（Autopilot Mode）

> 「為現有 API 加上分頁功能」

```
autopilot add pagination to all API endpoints
```

六個階段自動執行：
1. **Expansion** — 需求展開
2. **Planning** — 實作計畫
3. **Execution** — 平行實作
4. **QA** — 測試與修復循環（最多 5 輪）
5. **Validation** — 多角度審查
6. **Cleanup** — 清理狀態

### 場景 5：程式碼審查與安全掃描

```
/oh-my-claudecode:code-reviewer "review the auth module"
/oh-my-claudecode:security-reviewer "scan for vulnerabilities"
```

使用 **Opus** 級別的代理進行深度程式碼審查，涵蓋邏輯缺陷、可維護性、安全漏洞等。

### 場景 6：除錯與根因追蹤

```
/oh-my-claudecode:debugger "investigate why tests fail intermittently"
/oh-my-claudecode:tracer "trace the request flow through auth middleware"
```

### 場景 7：程式碼清理（Anti-Slop）

```
deslop clean up duplicate code in the utils module
```

自動執行回歸安全的程式碼清理：先鎖定行為測試，再刪除死碼、消除重複、改善命名。

---

## 四、快速入門指南

### 安裝

**方法一：Plugin（推薦）**
```bash
/plugin marketplace add https://github.com/Yeachan-Heo/oh-my-claudecode
/plugin install oh-my-claudecode
```

**方法二：npm 全域安裝**
```bash
npm install -g oh-my-claude-sisyphus@latest
```

### 初始設定

```bash
# 全域設定
/oh-my-claudecode:omc-setup

# 專案級設定（推薦）
/oh-my-claudecode:omc-setup --local
```

### 系統需求

- **Claude Code** CLI
- **Claude Max/Pro** 訂閱 或 **Anthropic API Key**
- **tmux**（團隊模式需要）
- 可選：**Codex CLI**、**Gemini CLI**（多供應商協作）

---

## 五、Magic Keywords（魔法關鍵字）

OMC 支援在對話中直接輸入關鍵字來觸發技能，**不需要記住指令格式**：

| 關鍵字 | 觸發的技能 | 說明 |
|--------|-----------|------|
| `ralph` / `don't stop` | **Ralph Mode** | 持久完成迴圈 |
| `autopilot` / `build me` | **Autopilot Mode** | 全自動端到端執行 |
| `ultrawork` / `ulw` | **Ultrawork** | 最大平行化執行 |
| `team` | **Team Mode** | 團隊協作模式 |
| `deep interview` | **Deep-Interview** | 蘇格拉底式需求釐清 |
| `ralplan` | **RalPlan** | 共識規劃 |
| `tdd` / `test first` | **TDD Mode** | 測試驅動開發 |
| `deslop` / `cleanup` | **AI-Slop-Cleaner** | 程式碼清理 |
| `cancel` / `stop` | **Cancel** | 停止當前執行模式 |

---

## 六、智慧模型分級（Model Routing）

OMC 會根據任務複雜度自動選擇最適合的模型：

| 等級 | 模型 | 適用場景 | 成本 |
|------|------|---------|------|
| **LOW** | Haiku | 快速查詢、簡單任務 | 低 |
| **MEDIUM** | Sonnet | 程式碼實作、除錯、測試 | 中 |
| **HIGH** | Opus | 架構設計、深度分析、安全審查 | 高 |

你不需要手動指定模型——**Delegation Enforcer** 會根據代理定義自動注入正確的模型參數。

---

## 七、團隊執行流水線（Team Pipeline）

```
team-plan → team-prd → team-exec → team-verify → team-fix（循環）
```

1. **team-plan**：分析任務、拆分子任務
2. **team-prd**：建立產品需求文件
3. **team-exec**：N 個代理平行執行
4. **team-verify**：驗證所有子任務完成
5. **team-fix**：修復失敗項（有限次數循環）

---

## 八、驗證機制（Verification Protocol）

OMC 堅持**先驗證再宣告完成**的原則：

| 變更規模 | 驗證等級 |
|----------|---------|
| 小型（< 5 檔案, < 100 行） | 輕量驗證（**Haiku**） |
| 中型 | 標準驗證（**Sonnet**） |
| 大型（> 20 檔案）或涉及安全 | 深度驗證（**Opus**） |

驗證流程：
1. 識別能證明任務完成的證據
2. 執行驗證（跑測試、讀輸出）
3. 用**新鮮證據**（不是假設）報告結果
4. 失敗則繼續迭代，直到通過

---

## 九、狀態持久化

所有工作狀態存放在 `.omc/` 資料夾：

```
.omc/
├── state/              # 模式狀態（JSON）
├── notepad.md          # 會話筆記
├── project-memory.json # 跨會話專案記憶
├── plans/              # 規劃文件（PRD、測試規格等）
├── research/           # 研究結果
└── logs/               # 稽核日誌
```

這讓 OMC 即使在**上下文重置（Context Reset）**後也能恢復工作進度。

---

## 十、一句話總結

> **oh-my-claudecode** 就像是給 **Claude Code** 裝上了一個「AI 開發團隊管理系統」——你只需要說出想要什麼，它就會自動組建團隊、分配工作、追蹤進度、驗證品質，直到任務真正完成為止。

---

## 附錄：常見工作流程速查表

| 我想做什麼 | 該怎麼說 |
|-----------|---------|
| 從模糊想法開始開發 | `deep interview` → `ralplan` → `autopilot` |
| 快速修 Bug | 直接描述問題，OMC 自動派 **debugger** |
| 平行處理多個任務 | `/team N:executor "任務描述"` |
| 保證完成一個大功能 | `ralph 建立完整的用戶管理系統` |
| 全自動開發 | `autopilot 加上搜尋功能` |
| 程式碼審查 | 使用 **code-reviewer** 或 **security-reviewer** |
| 清理冗餘程式碼 | `deslop 清理 utils 模組` |
| 測試驅動開發 | `tdd 為 auth 模組撰寫測試` |
| 檢查系統狀態 | `/oh-my-claudecode:omc-doctor` |
