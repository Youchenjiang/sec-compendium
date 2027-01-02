# Agent Persistent Memory

> **Every agent session MUST read this file first** (defined in AGENTS.md).
> **Every agent session MUST update this file before ending.**

---

## 🔑 User Preferences
- **Language**: 繁體中文 preferred for casual conversation; code/commits in English.
- **Style**: Direct, no fluff. Get things done with high engineering rigor.

---

## 📋 Current Active Tasks
- **CTF 解題賽工具箱**：在公開倉庫 `sec-range-kit` 的 `rangekit/ctf/`；設計見該倉庫 ADR-0002，測試方法與踩過的坑見 `rangekit/ctf/setup/README.md`。本倉庫不再收相關工具。
- **2026-11-24 拆分後待辦**：
  - 向 GitHub Support 申請清除含 dump 的舊 commit（舊 commit 編號仍可讀取到 dump；編號不記在此公開檔案），並決定是否通知參賽者。
  - PR-Agent AI 審查暫停中（SiliconFlow 餘額不足）；儲值後把 `.github/workflows/pr_agent.yml` 的 `false && ` 拿掉即恢復。
  - `ctfd-platform` worktree 仍掛在本 repo 下；CTFd 工作改由 clone 私人倉庫 `sec-ctfd-platform` 進行後再移除此 worktree。
  - 本機 `backup/*`、`docs/golden-shield-sprint-materials`、`chore/ctfd-archive-and-practice` 等舊分支歷史仍含 dump，絕不可推上公開倉庫。
- **金盾獎初賽隊員 A 衝刺專案**：
  - 確立專屬目錄：`tracks/lab/golden_shield_sprint/member_a/`（教材索引 `README.md` 與 30 篇實戰 Playbook；隊伍分工、7 天計畫與賽後複盤已移到私有倉庫）。
  - **確立隊員 A「6 大核心作戰單元」體系**：
    - 單元一：Web 伺服器端核心注入 (SQLi / OS 命令注入 / SSTI)
    - 單元二：Web 前端與跨站信任邊界 (XSS / CSRF / CORS / Cookie 旗標)
    - 單元三：Web 架構、語意與深層利用 (SSRF / 反序列化 / 請求走私 / JWT / OWASP 2025)
    - 單元四：Android / Java 逆向工程 (APK 結構 / Smali 語法 / 四大工具分工)
    - 單元五：隊員 A 專屬通識 1/3 (Linux 權限 / 14 大 Ports / 雲端共同責任模型 / 隱寫)
    - 單元六：工具總表辨識與全真出題對抗 (防誘答陷阱 / 15 題出題 / 一頁紙速查表)
  - 全面升級 `R10.1_sql_query_injection.md`：補齊「攻擊者決策樹」、「白話頻寬定義」、「四大 DB 延遲函數對比」、「寬字節逃逸」與「SQL 五大維度及秒殺公式」。（2026-11-24 因手冊 150~210 行上限，擴充內容已移至學習路徑 `05_web_interpreter_injections.md` 1.2 節）
- **先前完成之治理任務**：
  - 四階段 PR 拆分（PR #28 ~ PR #31）已全數合併至 `main`。
  - 工具腳本 Scaffolding 規則已反向同步至 `tool-scripts` (PR #4)。
  - 安全解綁並刪除冗餘的 `red-team-curriculum` worktree 目錄。

---

## 🏗️ Architectural Context
- **Project**: NCtfU 資安研訓平台與技術知識庫 (NCtfU Security Platform & Knowledge Base)
- **Core Modules**:
  - `security/` (公共技術基石庫):
    - `knowledge/`:
      - `blue_team/`: Phase 0~6 藍隊職涯課表、31 大領域學習路徑、107 篇原子化實戰防禦手冊、實體靶場 ranges/
      - `red_team/`: Phase 1~6 課表、23 大領域、110 篇原子特戰手冊、22 篇深度自學路徑 (Block 1~6)、作戰編排 operations/ (6 篇全流程方法論)
    - `practice/`:
      - `challenges/`: 8 大主流攻防平台 (HTB, THM, CyberDefenders, PortSwigger, etc.) 3,945+ 免費關卡目錄與全自動爬蟲
      - `exams/`: 金盾獎/技能競賽 A/B 卷全真題本解析、離線取證封包標本 (evidence/) 與考點 Cheatsheets
    - `tools/`: Playbook 品質驗證器 (`validate_playbooks.py`, `validate_red_team_playbooks.py`) 與 Code Auditor 白箱審計引擎
  - `tracks/` (三大研訓專軌庫):
    - `lab/`: 實驗室專屬深耕計畫 (180 天 90-Runs 課表與 CyLab 教室建置、金盾 30 天衝刺、HITCON Range 與 Wargame 案例庫)
    - `club/`: NCtfU 資安社讀書會 (週五讀書會 14 週雙軌課表、Discord 分流、CTF 戰隊 6 個月培訓與出國指南，已徹底清除冗餘 archive/ 歷史目錄)
    - `courses/`: 大學學術課程與教學出題專軌 (中央資管陳奕明教授《電腦網路安全》14 週課表與 CyLab 出題指南)
  - CTFd 平台：2026-11-24 起移至私人倉庫 `Youchenjiang/sec-ctfd-platform`（只含 `ctfd/` 歷史、不含資料庫 dump），本 repo 不再收 CTFd 程式、賽事資料與參賽者資訊。

---

## ✅ Completed Decisions & Lessons Learned
- **2027-01-02 SSRF / CSRF 手冊**：R11.1 範例改為驗證全部解析位址並鎖定 IP（覆寫 `http.client` 內部掛鉤）；R14.4 修正 SameSite 預設範圍。`tracks/lab/golden_shield_sprint/member_a/web/` 下同名副本要跟著同步。`validate_playbooks.py --all` 會掃到 `node_modules` 的斷鏈而失敗。
- **2026-12-24 競賽備賽模板**：
  - `tracks/lab/_templates/competition_prep/` 提供分工檢核表、隊員備賽包、脈絡故事版 SOP 與賽後複盤範本，下屆可直接複製。範例一律用自編題。
  - 初賽的隊伍分工、衝刺計畫與賽後複盤改放私有倉庫；筆記、速查表與自編模擬卷留在 `tracks/lab/golden_shield_sprint/`。
  - 教訓：從落後的本地 main 搬 commit 時，改從 `origin/main` 開分支再 cherry-pick；推送前也要查分支的歷史，不只看最新版。
- **2026-11-24 倉庫拆分與個資清除**：
  - 原 `docs/golden-shield-sprint-materials` 混裝分支拆成主題 PR：#32 金盾、#33 移除 `ctfd/`、#34 暫停 AI 審查、#35 練習與知識庫、#36 《電腦網路安全》課程教材，全數合併。
  - 公開 `main` 以 filter-branch 移除 `database/ctfd_dump_2026.sql` 與 `ctfd/database/`（437 commits 訊息、作者、日期不變），暫停 ruleset 後 force push；dump 只留在 repo 外的 `Security-LabData/ctfd-event-2026/`。
  - 教訓：公開 repo 不放真實賽事資料；PR 前先跑 `lint_commits.py --strict`、`validate_playbooks.py --all`、敏感資料掃描；PR 說明照 `.github/pull_request_template.md`。
  - CI 例外：TruffleHog 排除 CVE 講義內嵌 base64 截圖（`.github/trufflehog-exclude.txt`）；Sonar 排除課程攻擊腳本與 deck-studio 重複率。
- Initialized with `research` scaffolding preset.
- **2026-09-13 專案轉型決策**：確立以「讀書會輔助」為核心主體，CTFd 套件收斂為「實戰靶場演練模組」。
- 更新 `policy.yml` 允許 scope 擴充 `study`, `plan`, `ctfd`, `labs`, `challenge`, `infra`, `build`, `release`, `governance`, `sec`, `agent`, `tracks`。
- 配置 Conventional Commits、TruffleHog 機敏金鑰防外洩與 PR-Agent 自動審查。
- 解決 Sourcery-AI 與 LlamaPReview 提出的 7 則審查建議，PR #2 審查執行緒全數標記 Resolved 並達 100% 通過。
- **2026-09-13 知識庫與讀書會真實歷史重構（Phase 1 Ingestion）**：
  - 徹底清除未經授權開立的 PR #3 及 5 個虛構提交，關閉 PR #3 並刪除遠端分支。
  - 嚴格遵守版本演進原則：透過 `git mv` 100% Rename 無損銜接歷史。
  - 採納「公共技術基石 $\times$ 雙軌執行計畫」架構，撰寫並通過 `docs/rfc/0001_architecture_redesign_rfc.md`。
- **PR #4 合併完成**：包含核心資安資產、RFC 文檔與 PR-Agent 韌性架構。
- **Phase 3 CyberDefenders 全自動化同步與題庫整併（2026-09-16）**：
  - 建立官方 API 自動化爬取工具，精準標記 82 題完全免費與 174 題需訂閱。
  - 建立 `security/blue_team/learning_paths/cyberdefenders_free_catalog_mapping.md`。
- **2026-09-20 專案全域架構清理與標準化重構（Branch: `refactor/security-tracks-structure-cleanup`）**：
  - **學術專軌獨立**：由 `competitions/` 剝離並建立獨立 `tracks/courses/`，收納中央資管《電腦網路安全》出題指南。
  - **社團計畫模組化**：`tracks/club/` 劃分為 `friday_study_group/`（現行課表＋歷史存檔 `archive/`）與 `competitions/`（純競賽培訓）。
  - **實驗室培訓導覽體系化**：補齊 `tracks/lab/` 總覽及 4 個子目錄 README 導覽，明確界定「培訓課表」與「Docker 容器靶場」分工。
  - **藍隊知識庫門戶化**：建立 `security/blue_team/README.md` 首頁入口。
  - **超連結與語法零缺陷**：全庫 240 份 Markdown、747 個相對路徑連結 100% 暢通無死鏈；修復目錄錨點跳轉；`ctfd/README.md` 圍欄修復。
  - **品質驗收基準線**：`python security/tools/validate_playbooks.py` 107 篇手冊（31,971 行）100% 全數通過驗收。
  - **解散架構大雜燴**：解散 `security/framework/`，白黑盒審計方法論移入 `security/tools/code_auditor/audit_methodology.md`，RFC 提升至 `docs/rfc/`，90-Runs 課綱規範與地圖移入 `tracks/lab/90_runs/`。
  - **考點速查全面收斂**：消滅單薄的 `security/notes/` 目錄，將速查表整併至 `security/exams/cheatsheets/`。
  - **競賽實戰案例歸位**：將 `security/challenges/hitcon-2026-wargame/` 搬移至 `tracks/lab/hitcon_range/wargame_case_study/`，使 `challenges/` 專注於平台題庫與爬蟲。
  - **清理二進制編譯垃圾**：從 `ctfd/challenges/binaries/` 刪除亂碼 `.obj` 與 `vc140.pdb`，在 `.gitignore` 加入 C/C++ 編譯產物規則。
  - **架構整頓方案 A 落地**：`security/` 收斂為 `knowledge/`（`blue_team/`, `red_team/`）＋ `practice/`（`challenges/`, `exams/`）＋ `tools/`；實體容器靶場歸位至 `blue_team/playbooks/phase_6_capstone/ranges/`。
  - **誤放檔案與名不符實精準歸位**：
    - `ctf_event_guide.md`（中央資管碩一茶會 Mini-CTF 活動手冊暨 Write-Up）從社團專軌遷移至 `ctfd/event_guide.md`。
    - `skills_competition.md` 檔名名不符實問題：正式重命名為 `tracks/club/competitions/ctf_competition_roadmap.md`（CTF 戰隊 6 個月培訓與國際賽指南），並增設標準 H1 標題與導覽。
    - `tracks/lab/setup/` 單檔案碎片化問題：將 `cylab_classroom_setup_guide.md` 移入 `tracks/lab/90_runs/`，刪除冗餘目錄。
    - 修復全庫所有相對路徑斷鏈，達成全庫 Markdown 內部超連結 0 broken links 與 107 篇 Playbooks 100% 綠燈通過。
    - **自動化腳本收納**：將 `ctfd/sync_challenges.py` 移入 `ctfd/automation/`，消除 `ctfd/` 根目錄雜散腳本。
    - **社團專軌層級扁平化**：將 `ctf_competition_roadmap.md` 提升至 `tracks/club/` 根目錄，刪除僅容納單一檔案的 `competitions/` 冗餘目錄。
    - **內部離線教材與題庫規範化標註**：全面將各學習路徑與解析手冊（`full_learning_path.md`、`cyber_range_blue_team_roadmap.md`、`exam_analysis_manual.md`、`30days_sprint_roadmap.md`）中的本機目錄引用標記為 `[內部離線教材]` / `[內部離線題庫]`，並統一超連結至 `tracks/lab/90_runs/sources_index.md`，消除外部閱讀者對工作區不存在目錄的混淆。
    - **挑戰題庫同步引擎修復 (P0)**：修復 `security/practice/challenges/sync/` 內 12 份 Python 檔案的舊模組路徑，改採相對導入（`from ..base import ...`），並修正 `base.py` 輸出目錄至 `security/practice/challenges/platforms/`，`python -m security.practice.challenges.sync.main --list` 恢復 100% 正常。
    - **CI/CD 門禁路徑更新 (P1)**：修正 `.github/workflows/validate-playbooks.yml` 的 `paths:` 觸發條件為 `security/knowledge/blue_team/**`，保障 PR/push 正常執行手冊合規校驗。
    - **代碼品質排除規則對齊 (P2)**：同步 `.sonarcloud.properties` 排除路徑至最新架構，避免 SonarCloud 自動掃描靶場故意漏洞造成誤報。
    - **文檔全景樹補齊 (P3)**：更新 `tracks/lab/README.md`、`security/knowledge/blue_team/README.md` 與專案根目錄 `README.md`，收錄 `sources_index.md`、`event_guide.md` 等重要資產。
    - **實踐中心導覽樞紐補齊**：建立 `security/practice/README.md`，統整 8 大線上攻防平台實戰題庫與全真模擬評量題本，並同步更新 `security/README.md` 索引入口。
    - **PR-Agent CI 忽略規則對齊**：更新 `.github/workflows/pr_agent.yml` 與 `.pr_agent.toml`，排除 `security/practice/exams/evidence/**`、`tracks/lab/**/datasets/**` 與練習題庫，避免大型二進制封包耗損 AI Review 配額。
    - **DeepSource 幽靈排除項清理**：從 `.deepsource.toml` 移除已廢棄之舊版 `study/**` 排除項，維持靜態分析設定與現行倉庫一致。
    - **Agent 治理規範對齊專軌架構**：更新 `AGENTS.md` 與 `.agent/rules.md` 中的課程模組化描述，全面對齊 `tracks/` 體系（`tracks/lab/`, `tracks/club/`, `tracks/courses/`）。
    - **課表內容截斷與 Markdown 反引號修復**：修正 `tracks/lab/90_runs/cylab_classroom_setup_guide.md` 中 Run 3 Day 5 與 Day 6 的語法截斷與命令符未閉合問題，還原完整 Lab 連結與帶練指引。
    - **根目錄 CTFd 自動化能力標註對齊**：更新 `README.md` 中的架構圖與 ASCII 樹，完整呈現 `ctfd/automation/` 包含之題目同步與結算雙重能力。
    - **CI/CD 門禁規範全面對齊新架構**：更新 `.github/workflows/policy.yml` 允許 commit scopes 包含 `practice`, `tools`, `knowledge`, `memory`, `deepsource`, `links`，並恪守標準 72 字元上限，使全分支所有原子提交 100% 符合 Conventional Commits 與 PR Policy 檢查標準。
    - **驗證工具升級為全庫超連結守門員**：重構 `security/tools/validate_playbooks.py`，將斷鏈檢查從原本僅限藍隊手冊，擴展至全專案 235 份 Markdown 文檔（嚴格遵守不變更 `red_team` 之防護邊界），並擴充 `.github/workflows/validate-playbooks.yml` 監聽路徑至所有專軌與文檔，實現全專案跨模組斷鏈即時自動化攔截。
    - **專案全庫 Git 排除規則與部署腳本對齊**：在 `.gitignore` 補齊 OS 桌面中繼資料（`.DS_Store`、`Thumbs.db` 等）與 Zig 編譯快取（`.zig-cache/`、`zig-out/`），並同步更新 `ctfd/install.sh` 提示訊息，完整涵蓋 `sync_challenges.py` 與 `send_final_top10.py` 雙重維運能力。
    - **全庫 Shell 腳本執行權限與專軌導覽補齊**：使用 `git update-index --chmod=+x` 為全庫 4 份 `.sh` 腳本標記標準 POSIX 執行位元（`100755`），並在 `tracks/README.md` 補齊 HITCON 2026 Wargame 實戰案例庫索引，全專案 235 份 Markdown 超連結 100% 暢通。
    - **安全審計器暫態 IO 競爭防護**：強化 `security/tools/code_auditor/core/scanner_utils.py` 之 `read_php_file`，在檔案讀取時兼捕 `(PermissionError, OSError)` 暫態檔案鎖，並增至 5 次指數退避重試，徹底消除 Windows/CI 環境下快速單元測試的偶發 IO 競爭，15/15 測試穩定通過。
  - **2026-09-30 紅藍紫三位一體大成：紅隊自學路徑補齊、雙軌校驗器與紫隊對抗聯防矩陣落地**：
    - **紅隊自學指南全量落成 (Block 1~6, 22 篇)**：新增 Block 4 (14~16 本機提權與身分憑據)、Block 5 (17~19 內網穿透與 C2 指揮)、Block 6 (20~22 EDR 規避與雲原生滲透) 共 9 篇深度指南，全庫達成 22 條完整自學路徑。
    - **方向一 (藍隊專屬品質校驗器與雙軌一鍵總入口)**：
      - 建立獨立 `security/tools/validate_blue_team_playbooks.py`，檢驗藍隊 107 篇手冊之七大黃金規格與行數門檻。
      - 升級 `security/tools/validate_playbooks.py` 為全能一鍵雙軌守門員，統一檢驗藍隊 107 篇、紅隊 110 篇手冊與全庫跨模組斷鏈，支援 `--all`, `--blue`, `--red`, `--links-only`。
    - **方向二 (紫隊對抗聯防體系與 ATT&CK 熱圖閉環)**：
      - 建立 `security/knowledge/purple_team/`，包含營運架構 `README.md`、橫跨 ATT&CK 14 大戰術之 `attack_defense_matrix.md`（紅藍 1:1 映射 41 項關鍵 TTP）。
      - 撰寫 `purple_layer_generator.py`，自動驗證引用手冊並匯出標準 MITRE ATT&CK Navigator v4.5 JSON Layer（`layers/enterprise_attack_defense_layer.json`）。
      - 撰寫 `SPECIFICATION.md`，定義 TTP 雙向映射標準、L0~L4 防禦成熟度指標與圖層編譯流程。
    - **方向三 (治理強化與自動化 Commit 審核器)**：
      - 重構 `.agent/atomic_commit_rules.md`，制定「四權分立（目的/功能/脈絡/治理）」原子化提交法則，嚴禁搭便車（HANDOVER/MEMORY 混裝）。
      - 撰寫 `security/tools/lint_commits.py`，本機自動化校驗 Conventional Commits 正則、白名單 scope、72 字元上限與四權分立搭便車偵測。
      - 重構與校驗全部分支 Commit 歷史，達成全庫 100% 合規。
    - **全庫超連結與規範 100% 綠燈**：全專案 381 份 Markdown 文檔共 741 處內部超連結 100% 暢通，無任何死鏈！
  - **嚴格原子化提交**：全流程無任何 `git add .` 或 `git add -A`，全部採顯式檔案暫存，提交歷史極度乾淨且每步可獨立 Revert。