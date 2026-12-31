# VoiceBridge Cloud（聲音之橋雲端版）
Notebook 名：voicebridge（英文）
部署：Cloudflare Workers 新增 → 連接 GitHub → 選擇 VoiceBridge 項目 → 確認。
配置：wrangler.toml 綁 D1（用戶/任務）、KV（設定/成片索引）；用戶 Kaggle token 存 D1 加密欄位。

影片儲存：先讓用戶建立 Cloudflare 數據庫（D1），再綁定數據庫到 Workers，
任務同成片記錄存入數據庫。部署時 wrangler.toml 填 database_id。
