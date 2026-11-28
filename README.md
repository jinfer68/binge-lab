# binge-lab

「2026 年度電影 PK 賽」的公開網頁（影視追劇研究所）。

- 正式網址：https://jinfer68.github.io/binge-lab/
- 原始專案（私人，含設計文件、檢查工具、收票小程式）：`~/Desktop/🎬 Netflix相關/文化推薦紀錄平台`
- 這個倉庫只放「跑得動的成品」，**不放**設計文件、工具、測試、收票小程式的原始碼

## 這裡有什麼

| 檔案 | 說明 |
|---|---|
| `index.html` | 整個遊戲（純靜態，不需要建置、不需要 Node） |
| `data/pools.js` | 片單與開關（換片單只改這個檔） |
| `.nojekyll` | 告訴 GitHub Pages 不要跑 Jekyll |

## 怎麼更新

**不要直接改這裡的檔案。** 來源在原始專案的 `prototype-gpt/`，改完再複製過來：

```
cp ~/Desktop/🎬\ Netflix相關/文化推薦紀錄平台/prototype-gpt/index.html .
cp ~/Desktop/🎬\ Netflix相關/文化推薦紀錄平台/prototype-gpt/data/pools.js data/
```

複製前請先在原始專案跑過檢查：

```
cd ~/Desktop/🎬\ Netflix相關/文化推薦紀錄平台/prototype-gpt
python3 tools/check_pools.py        # 平常
python3 tools/check_pools.py --release   # 正式上線前要通過這個
node tools/test_engine.js
```

## 注意

- 收票小程式（Cloudflare Worker）的 `ALLOWED_ORIGIN` 是 `https://jinfer68.github.io`，只認網域不認路徑，所以這個倉庫改名會影響網址但不影響收票；**改成自訂網域就一定要同步改 Worker 並重新部署**。
- `data/pools.js` 的 `site_url` 會印在結果卡上。第一張結果卡被分享出去之後，網址就不能再改了。
- 兩個開關（`vote_stats_enabled`、`suggestions_enabled`）預設 `false`，關著時整個頁面完全不連線。
