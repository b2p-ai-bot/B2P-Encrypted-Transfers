# B2P-Encrypted-Transfers

公開密文暫存專用庫（Temporary encrypted file transfers only）。

- 僅使用 Release 放置經驗證式加密的短期密文；不存明文、金鑰、個資或永久資料。
- 每次交付使用獨立隨機金鑰及隨機檔名；預設期限 3 小時，可指定 24 小時。
- 完成交付後或到期時，由獲授權的管理者依保留規則清理該次 Release、附件及專用 tag。到期不等於已完成刪除；不得假設排程準點運行。
- 原始檔及金鑰必須另行安全保管，不可放入此庫。
