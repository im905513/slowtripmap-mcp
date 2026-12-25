# 慢遊地圖上架工具（MCP）

把旅行照片和隨手寫的說明放進電腦的資料夾，跟 AI 說「把待上架的整理上架」，AI 就會看照片、讀說明、補查公開資訊，再上傳到慢遊地圖網站。

適用於能在您的電腦上執行程式、並支援 MCP 的 AI 工具，例如 Claude Code、Codex、opencode、Cursor、Gemini CLI、Claude 桌面版。網頁版或手機版的聊天 AI 讀不到電腦裡的照片，不能使用。

## 給 AI 的安裝步驟

請依序執行。**不要向使用者索取金鑰，也不要讀取、顯示或輸出設定檔的內容。**

1. 確認有 Node.js 22 以上：`node --version`。沒有的話，請使用者到 <https://nodejs.org> 安裝 LTS 版，再繼續。
2. 安裝工具：

   ```bash
   npm install -g https://github.com/im905513/slowtripmap-mcp/archive/refs/tags/v1.0.0.tar.gz
   ```

   出現權限錯誤時不要使用 `sudo`，改裝在使用者的資料夾，之後的 `slowtripmap-mcp` 都換成 `~/.slowtripmap/app/node_modules/.bin/slowtripmap-mcp`：

   ```bash
   npm install --prefix ~/.slowtripmap/app https://github.com/im905513/slowtripmap-mcp/archive/refs/tags/v1.0.0.tar.gz
   ```

3. 建立設定，網址使用使用者提供的網站網址。沒有提供就先問：

   ```bash
   slowtripmap-mcp setup --url https://網站網址
   ```

4. 上一步會列出各種 AI 工具的設定方式。選出您自己是哪一種，照著加入。要修改既有的設定檔時，只新增 `slowtripmap` 這一項，保留其他內容。
5. 請使用者自己打開 `~/.slowtripmap/config.env`，把網站管理員給的金鑰貼在 `EASY_TRAVEL_AI_TOKEN=` 後面並存檔。等使用者說完成了再繼續。
6. 檢查連線：

   ```bash
   slowtripmap-mcp check
   ```

7. 請使用者重新啟動 AI 工具，並告訴使用者下面的用法。

## 怎麼用

1. 在 `圖片` 資料夾裡的 `慢遊待上架`（`~/Pictures/慢遊待上架`），為每個地點建立一個子資料夾，資料夾名稱用地點名稱。
2. 放進照片，再放一個 `.txt` 說明檔。隨手寫就好，例如：「12/20 下午去的，停車不好找，咖啡 600 日圓，4 分」。
3. 跟 AI 說：**把待上架的整理上架**。

心得、評分和花費只會用您寫在說明裡的內容，沒寫就留空。AI 不會修改或刪除資料夾裡的檔案。金鑰沒有開放直接上架時，內容會先存成草稿，由網站管理員發布。

## 會傳出去的資料

- **傳給您使用的 AI 服務**：說明全文、照片預覽圖、拍攝日期與概略位置。不想外傳的內容，不要放進待上架資料夾。
- **傳到慢遊地圖網站**：說明原文（只有後台看得到）、整理好的內容，以及移除位置與相機資訊後的照片。

## 注意事項

- 金鑰等同密碼，每人一把，不要共用或貼到對話裡。外流或不再使用時，請網站管理員撤銷。
- iPhone 的 HEIC 照片只有 macOS 能直接轉檔。Windows 與 Linux 請先轉成 JPG。
- 目前只在 macOS 實際測試過。

## 更新與移除

更新：重新執行安裝步驟 2，設定與金鑰會保留。

移除：

```bash
npm uninstall -g slowtripmap-mcp
```

再從 AI 工具的 MCP 設定移除 `slowtripmap`，並刪除 `~/.slowtripmap`。待上架資料夾裡的照片不會被刪除。
