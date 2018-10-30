## 實做內容:
----------------------------------------
演算法: Token Bucket

資料結構儲存後端: 
    1. Redis (提供生產環境使用)
    2. Memory (提供 unit test 環境使用)

執行方式: (詳見 README.md)
    1. docker-compose
    2. Makefile (僅在 Linux 環境測試過)

額外說明:
  實務上，佈署到生產環境 ( Production ) 可能會有多伺服器共同存取 Redis，然而 Redis 在高併發並無法保證原子性。
根據 Redis 官方說明，撰寫 Lua 腳本來存取 Redis 可保證高併發下的原子性。