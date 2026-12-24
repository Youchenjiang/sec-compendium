# Web、Android 與通識教材（隊員 A 範圍）

初賽分工中「隊員 A」負責的類別：Web 應用安全、Android / Java 逆向，以及三分之一的 Misc 與網路通識。

### 📁 Web 應用教學文檔 (`./web/`)
1. [`R10.1_sql_query_injection.md`](web/R10.1_sql_query_injection.md) - SQL 注入四大類型、MySQL/MSSQL/PG 函數與寬字節
2. [`R10.2_os_command_shell_injection.md`](web/R10.2_os_command_shell_injection.md) - OS 指令注入與空白 `${IFS}` 繞過
3. [`R10.3_server_side_template_injection.md`](web/R10.3_server_side_template_injection.md) - Jinja2 / Twig 模板注入與沙盒逃逸
4. [`R11.1_server_side_request_forgery.md`](web/R11.1_server_side_request_forgery.md) - SSRF 原理、偽協定與 DNS Rebinding
5. [`R11.2_file_path_traversal.md`](web/R11.2_file_path_traversal.md) - 路徑穿越與目錄結構欺騙
6. [`R11.3_local_file_inclusion.md`](web/R11.3_local_file_inclusion.md) - 本地檔案包含 (LFI) 與 PHP 偽協定利用
7. [`R11.4_remote_file_inclusion.md`](web/R11.4_remote_file_inclusion.md) - 遠端檔案包含 (RFI) 條件與防禦
8. [`R12.1_unsafe_deserialization_object_injection.md`](web/R12.1_unsafe_deserialization_object_injection.md) - PHP 魔術方法與反序列化鏈
9. [`R12.2_xml_external_entity_processing_abuse.md`](web/R12.2_xml_external_entity_processing_abuse.md) - XXE 實體宣告與 OOB 外帶
10. [`R12.3_mass_assignment_unsafe_object_binding.md`](web/R12.3_mass_assignment_unsafe_object_binding.md) - 批量賦值與物件綁定漏洞
11. [`R13.1_http_request_smuggling_desynchronization.md`](web/R13.1_http_request_smuggling_desynchronization.md) - HTTP 請求走私 CL.TE / TE.CL
12. [`R13.2_web_cache_poisoning_cache_key_normalization_confusion.md`](web/R13.2_web_cache_poisoning_cache_key_normalization_confusion.md) - Web 快取投毒原理
13. [`R13.3_host_forwarded_header_routing_origin_selection_trust_abuse.md`](web/R13.3_host_forwarded_header_routing_origin_selection_trust_abuse.md) - 路由標頭偽造與信任濫用
14. [`R14.1_reflected_cross_site_scripting.md`](web/R14.1_reflected_cross_site_scripting.md) - 反射型 XSS 攻擊
15. [`R14.2_stored_cross_site_scripting.md`](web/R14.2_stored_cross_site_scripting.md) - 儲存型 XSS 攻擊
16. [`R14.3_dom_based_cross_site_scripting.md`](web/R14.3_dom_based_cross_site_scripting.md) - DOM 型 XSS Source 與 Sink 拆解
17. [`R14.4_cross_site_request_forgery.md`](web/R14.4_cross_site_request_forgery.md) - CSRF 與 SameSite / Token 防護
18. [`R14.5_cross_origin_resource_sharing_trust_abuse.md`](web/R14.5_cross_origin_resource_sharing_trust_abuse.md) - CORS 設定錯誤與憑證竊取
19. [`R15.1_workflow_state_transition_bypass.md`](web/R15.1_workflow_state_transition_bypass.md) - 業務邏輯與狀態流轉繞過
20. [`R15.2_business_action_replay_idempotency_abuse.md`](web/R15.2_business_action_replay_idempotency_abuse.md) - 重放與冪等性破壞
21. [`R15.3_application_race_condition_concurrency_abuse.md`](web/R15.3_application_race_condition_concurrency_abuse.md) - 競爭條件 (Race Condition) 與條件競爭
22. [`R09.1_application_session_state_forgery_validation_bypass.md`](web/R09.1_application_session_state_forgery_validation_bypass.md) - JWT 偽造與 Session 機制防禦
23. [`04.1_supply_chain_dependency_confusion.md`](web/04.1_supply_chain_dependency_confusion.md) - 軟體供應鏈安全（OWASP 2025 新主題）
24. [`05.4_s3_bucket_leak_imds_ssrf_defense.md`](web/05.4_s3_bucket_leak_imds_ssrf_defense.md) - IMDS 元數據濫用與 S3 防禦
25. [`16.4_http_request_smuggling_defense.md`](web/16.4_http_request_smuggling_defense.md) - 請求走私藍隊防禦手冊
26. [`20.1_java_memshell_filter_servlet_forensics.md`](web/20.1_java_memshell_filter_servlet_forensics.md) - Java 記憶體馬排查取證

### 📁 Android / Java 逆向教學文檔 (`./android/`)
1. [`26.1_android_apk_malware_static_decompilation.md`](android/26.1_android_apk_malware_static_decompilation.md) - APK 結構拆解、jadx/apktool、Smali 語法、ProGuard 混淆
2. [`26.2_android_runtime_logs_sqlite_forensics.md`](android/26.2_android_runtime_logs_sqlite_forensics.md) - Frida 動態注入、Runtime 日誌、SQLite 鑑識

### 📁 Misc 與雲端責任模型教學文檔 (`./misc_cloud/`)
1. [`05.1_cloud_shared_responsibility_matrix.md`](misc_cloud/05.1_cloud_shared_responsibility_matrix.md) - 雲端 IaaS / PaaS / SaaS 共同責任模型劃分全表
2. [`R18.1_linux_suid_sgid_binary_abuse.md`](misc_cloud/R18.1_linux_suid_sgid_binary_abuse.md) - Linux SUID/SGID 權限設定與提權防護

### 📁 速查表、模擬卷與考前整理
- [`CHEATSHEET_1PAGE.md`](CHEATSHEET_1PAGE.md) - 一頁紙秒選速查表（特徵 → 秒選對照）
- [`考前整理版.md`](考前整理版.md) - 考前 30 分鐘掃描版 ＋ 脈絡故事版（Web 到 App 滲透之旅）
- [`exams/FINAL_SPRINT_MASTER_60Q.md`](exams/FINAL_SPRINT_MASTER_60Q.md) - 60 題跨單元總衝刺大卷（實戰深度版）
- [`exams/MASTER_60Q_DEEPDIVE_NOTES.md`](exams/MASTER_60Q_DEEPDIVE_NOTES.md) - 大卷 Q1~Q15 逐題深度精講 ＋ 前端信任邊界概念釐清
- [`exams/REMAINING_Q16-Q60_DEEPDIVE.md`](exams/REMAINING_Q16-Q60_DEEPDIVE.md) - 大卷 Q16~Q60 逐題深度解析
- [`exams/unit_1_exam_25q.md`](exams/unit_1_exam_25q.md) - 單元一（Web 注入）25 題檢定卷
- [`exams/final_mock_25q.md`](exams/final_mock_25q.md) - 跨單元 25 題模擬卷
- [`exams/weakpoint_drill_12q.md`](exams/weakpoint_drill_12q.md) - 弱點強化 12 題變化卷
- [`exams/artifact_reading_10q.md`](exams/artifact_reading_10q.md) - 現場證據判讀 10 題（看 payload 反推漏洞）
