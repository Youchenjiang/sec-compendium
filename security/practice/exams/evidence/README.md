# 🧪 鑑識分析跡證標本庫

本目錄收錄演練用的鑑識標本，對應 [全真模擬測驗 B 卷](../mock_exam_b_lab_questions.md) 與藍隊作戰手冊。封包與記憶體題目前只有題本裡的紙上資料，沒有標本檔。

| 檔案路徑 | 類型 | 檔案大小 | SHA-256 雜湊值 | 對應手冊 / 題組 |
| :--- | :--- | :--- | :--- | :--- |
| `evtx/windows_ir_security_sample.json` | 事件日誌 | 2.5 KB | `c6ab881122a847a1e31d395d94b5e426131578aab0bf2cfc2412cdafdfb9353e` | `15.3`, `18.4` / Mock Exam B (證據 C) |

## Windows 安全事件獵捕

```bash
# 快速檢視 Event ID 統計分佈
jq '.[].EventID' evtx/windows_ir_security_sample.json | sort | uniq -c

# 提取暴力破解 (4625) 與提權服務安裝 (7045)
jq '.[] | select(.EventID == 4625 or .EventID == 7045)' evtx/windows_ir_security_sample.json
```
