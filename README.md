# hanshino

**Backend & Infrastructure Engineer | AI-Augmented Problem Solver**

## About Me

從後端開發走到 Infrastructure 的工程師。

PHP、Go、Node.js 都寫過，最近也在探索 Rust。比起選擇哪個程式語言，我更在意問題有沒有被解決，以及半年後的自己會不會後悔當初的決定。

平常處理的事情涵蓋應用程式開發、系統維運、雲端架構、資安事件調查與成本優化。工作範圍越來越廣，但核心目標始終差不多：讓系統穩定運作，讓人少做一點不必要的事。

對於重複性的工作，有一種近乎本能的自動化慾望。即使手動處理只需要五分鐘，我還是可能花三個小時把它自動化。

因為我不想有下一個五分鐘。

## Engineering with AI

Claude、ChatGPT、Gemini、Codex，各家都用。

沒有特別忠誠於哪個模型。工具會進步、模型會迭代，今天最好用的不一定是明天最好用的。比起爭論哪個 AI 最強，我更在意如何組合不同模型與工具，解決實際的工程問題。

以前是我寫 Code，AI 偶爾幫忙。

後來是 AI 寫 Code，我負責驗收。

現在則開始思考，為什麼有些事情還需要我親自驗收？

AI 對我而言，已經不只是 Coding Assistant，而是延伸個人工程能力的工具。

### What I'm Exploring

- **Context Engineering** — 如何讓 AI 取得正確且足夠的資訊，而不是單純堆疊 Prompt。
- **Agent Orchestration** — 拆解複雜問題，讓不同模型、Agent 與工具協同工作。
- **Evidence-Based Reasoning** — 透過實際證據驗證 AI 提出的假設，而不是相信看起來合理的答案。
- **Agent Governance** — 將文字規範轉化為 Types、Lint、Tests 與 CI，讓規則可以被機器驗證。
- **Human-in-the-Loop** — 在高度自動化的環境中，保留必要的人類判斷與決策權。
- **Capability Expansion** — 利用 AI 跨越既有的知識邊界，解決過去未曾處理過的工程問題。

以前，我用 AI 加速自己會做的事情。

現在，我用 AI 挑戰自己原本不會做的事情。

當寫程式變得越來越容易，知道什麼不該寫，可能反而更有價值。

## Selected Engineering Cases

一些實際處理過的工程問題，比技術棧更能說明我平常在做什麼。

### AI-Assisted Ransomware Incident Investigation

`Incident Response` `Digital Forensics` `Root Cause Analysis` `Cloud Security` `Human-AI Collaboration`

一次真實的企業正式環境勒索軟體事件。

發現事件時，伺服器已經遭到勒索。沒有完整的攻擊路徑，也不知道最初的入侵方式，需要從現有的證據反向還原整起事件。

透過與 AI 協作，進行了一系列調查與應變工作：

- 保存磁碟快照與原始鑑識證據。
- 分析並交叉比對不同來源的系統與應用程式日誌。
- 從勒索結果反向追溯漏洞利用與可能的攻擊入口。
- 重建具備秒級精度的攻擊事件時間軸。
- 盤查其他伺服器，評估受影響範圍與潛在風險。
- 透過雲端網路與存取控制進行威脅隔離。
- 將調查過程整理成事件報告與視覺化紀錄。

整個過程皆透過 Human-AI Collaboration 完成。

我負責掌握環境脈絡、定義調查方向、驗證證據與做出關鍵決策；AI 則協助建立假設、分析資料、補足領域知識與加速調查。

這不是一道有標準答案的程式設計題，而是一個正在發生、資訊不完整，且每個決策都可能產生實際影響的工程問題。

這次經驗讓我更確定，AI 的價值不只是提高生產力，也在於擴大一個工程師有能力處理的問題範圍。

**AI 可以提出一百種可能性，但最後留下來的，必須是有證據支持的那一種。**

> Internal infrastructure details and sensitive information are intentionally omitted.

### Cloud Infrastructure & Cost Optimization

`AWS` `Infrastructure` `FinOps` `Cost Optimization` `System Reliability`

雲端資源不是能跑就好，還需要考慮成本、效能、安全性與長期維護負擔。

日常工作包含：

- AWS 資源管理與使用狀況分析。
- Reserved Instances、Savings Plans 與成本優化策略評估。
- 系統監控、異常排查與服務穩定性維護。
- 存取權限管理與基礎設施安全性檢視。
- 將重複性的維運工作逐步自動化。

對 Infrastructure 的理解是：好的基礎設施，應該讓使用它的人不需要經常意識到它的存在。

當然，帳單寄來的時候還是會意識到。

## Tech Stack

| Domain | Technologies |
| --- | --- |
| **Backend** | PHP / Laravel / Go / Node.js |
| **Exploring** | Rust / Agentic Engineering |
| **Infrastructure** | AWS / Docker / Linux |
| **DevOps** | GitHub Actions / GitLab CI/CD / GitLab Runner |
| **Security** | Incident Response / Log Analysis / Digital Forensics / Access Control |
| **AI Tooling** | Claude / ChatGPT / Gemini / Codex / Agent Workflows |
| **Engineering Practices** | Automation / Observability / Cost Optimization |
| **Operating Systems** | macOS / Windows / Ubuntu / CentOS / Raspbian |

技術棧不是信仰，而是工具箱。

只是這個工具箱好像越來越大了。

## Side Projects

### 10k+ User LINE Bot

`Backend Development` `LINE Messaging API` `Long-term Maintenance`

一個跟著我一起成長的 Side Project，從解決自己的需求開始，逐漸累積了一萬多名使用者。

早期功能全靠手刻，現在則大量透過 AI 協作開發。

翻閱 Git History，就像在看自己的工程進化史。從能跑就好，到考慮架構與維護性，再到思考如何讓開發流程本身變得更有效率。

某一天開始，Commit 裡的命名風格突然變得很一致，那大概就是 AI 加入的地層分界線。

### [Genbu — 玄武資料站](https://genbu.hanshino.dev)

`Data Processing` `Web Development` `CI/CD` `SEO` `AI-Assisted Development`

一個遊戲資料站，整理了超過兩萬筆遊戲資料。

| Dataset | Records |
| --- | ---: |
| Items | 13,348 |
| Skills | 6,442 |
| Monsters | 2,829 |
| **Total** | **22,619** |

除了資料本身，也是一個實驗各種工程實踐的地方：

- 大量結構化資料的處理與呈現。
- 自動化建置與部署流程。
- 搜尋引擎最佳化與 Sitemap 管理。
- AI Agent 協作開發與專案維護。
- 架構設計與長期可維護性。

Side Project 最有趣的地方，就是可以自己當工程師、架構師、PM，以及那個半夜突然想改需求的人。

## Current Interests

目前比較感興趣的事情：

- Agentic Engineering
- Multi-Agent Collaboration
- Context Engineering
- Executable Specifications
- Automated Verification
- AI-Assisted Digital Forensics
- Cloud Security & FinOps
- Rust Ecosystem
- Developer Experience

尤其對一個問題很感興趣：

**如果一條規則可以被程式驗證，為什麼還要讓 AI 每次重新閱讀、理解，然後期待它遵守？**

比起不斷增加 Agent 的指令文件，我更想探索如何讓工程環境本身具備約束、驗證與回饋的能力。

讓正確的行為更容易發生，讓錯誤的行為更早被發現。

## Beyond Code

不在電腦前的時候，通常在打羽球、研究咖啡，或者做麵包。

不過似乎也沒有真正離開工程思維。

- **Badminton** — 研究動作、步伐與發力效率。
- **Coffee** — 調整研磨、萃取與風味。
- **Baking** — 控制材料比例、觀察結果、迭代配方。

只是把 Debug 的對象從程式碼換成了麵團。

好消息是麵包不會有 Production Incident。

壞消息是失敗的麵包還是得自己吃。

## Engineering Philosophy

- 能自動化的，就不要依賴記憶。
- 能被驗證的，就不要只依賴信任。
- 能透過證據確認的，就不要停留在猜測。
- 能簡單解決的，就不要為了技術而增加複雜度。
- 技術債不可怕，不知道自己欠了多少才可怕。
- AI 可以降低實作成本，但不能取代工程判斷。
- 保持好奇，允許自己推翻昨天的結論。

---

*認真花一個月寫工具來偷懶，是工程師最浪漫的事。*

*現在有了 AI，工具一個下午就能寫完。至於省下來的時間，通常被我拿去寫下一個工具了。*
