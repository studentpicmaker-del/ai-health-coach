# AI Health Coach | IEYI
繁體中文健康教育 Web App。前端在 GitHub Pages，AI 後端在 Cloudflare Workers。

## 公開網站
https://studentpicmaker-del.github.io/ai-health-coach/

## 部署
1. GitHub Settings → Pages → Deploy from a branch → main / (root) → Save。
2. 在 Cloudflare 建立 Worker，使用 backend/worker.js 和 backend/wrangler.toml；可在 backend 目錄執行 npx wrangler login、npx wrangler secret put OPENAI_API_KEY、npx wrangler deploy。
3. 將 Worker 的 HTTPS 網址設定為網站預設 API 端點。不要在前端或 GitHub 放 API Key。
4. 使用獨立 API 專案，設定用量告警，公開前檢查付費、隱私與防濫用；IP 限速與 CORS 不是身分驗證，也不是總費用上限。正式公開前需增加可靠的全域配額及機器人防護。
5. 驗證文字、照片、語音與未成年人安全情境。AI 尚未部署或測試時，不能宣稱已連線。

健康記錄存於本機瀏覽器；AI 僅供健康教育，不代替醫療。情緒標籤僅為文字線索。語音辨識不等同於聲學情緒分析。WHO、NIH、國健署連結為參考入口，尚非即時檢索系統。
