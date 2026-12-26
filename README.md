# 寵物紀錄（Netlify 版）

多寵物紀錄網站：名字、晶片號碼、貓/狗品種分類、出生日期同現在歲數、收養資料、體重成長曲線、疫苗同杜蟲紀錄（分年），支援 Save、導入、PDF 輸出同 Gist 備份／還原。

## 私隱同資料放喺邊

- 呢個 repo 同 Netlify 網站**唔包含任何寵物資料**，只係一個空 app，邊個開條網址都只會見到空白紀錄。
- 紀錄存喺你部裝置嘅瀏覽器入面（localStorage），跨裝置同步靠你自己嘅**私密 Gist**。
- GitHub 權杖（token）只喺 Backup 嗰陣用，唔會儲存，成功後即刻清除。**唔好將 token 俾任何人**；俾人參閱／還原，只需俾 Gist 連結或 Gist ID。
- 唔需要任何付費服務、API key 或環境變數。GitHub 同 Netlify 免費版就夠。

## 第一次使用

1. 開網站，會見到空白畫面（冇 sample 資料）。
2. 如果你之前已經用 Muse 版 Backup 過去 Gist：撳「Gist 還原」，填你嘅 Gist ID（或成條連結），唔使 token，就可以 Recover 全部寵物。
3. 之後喺任何裝置改完紀錄，撳「Gist 備份」→ 入 token →「Backup 全部寵物」，更新返同一個私密 Gist；其他裝置填 ID Recover 就攞到最新。
4. 建議將網站「加入主畫面」（Safari 分享掣），當 app 咁用。

## GitHub 權杖點整（只 Backup 需要）

1. GitHub 網站 → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)。
2. 只勾 `gist` 一項，設定到期日，Generate。
3. 複製 `ghp_` 開頭嘅權杖，自己保管好，Backup 嗰陣先貼入 app。唔好寫入任何檔案、唔好上載去 repo。

同一個 token 可以配唔同 Gist ID 俾唔同 app 用，互不影響；但唔同 app 千祈唔好用同一個 Gist ID，會互相覆寫。

## 部署（GitHub + Netlify）

檔案得三個，全部喺最頂層：

- `index.html`（成個 app）
- `netlify.toml`（Netlify 設定）
- `README.md`（呢份說明）

步驟（iPhone Safari，GitHub app 加唔到檔案，要用 Safari）：

1. Safari 開 github.com，登入後撳右上角「＋」→ New repository，名例如 `pet-record`，揀 Private 或 Public 都得（入面冇寵物資料），Create repository。
2. 喺新 repo 頁面撳「uploading an existing file」連結（或 Add file → Upload files），揀齊上面三個檔案上載，確認清單見到 `index.html`、`netlify.toml`、`README.md` 三個名，撳 Commit changes。
3. Safari 開 app.netlify.com，登入後 Add new site → Import an existing project → GitHub，授權後揀 `pet-record` repo，設定用預設（publish directory 會讀 `netlify.toml`），撳 Deploy。
4. 等一陣攞到 `https://xxxx.netlify.app` 網址，開嚟確認見到空白「寵物紀錄」畫面，再按上面「第一次使用」Recover 你嘅紀錄。
5. 之後改版：將新版檔案上載去 GitHub repo commit，Netlify 一般會自動 deploy；如果冇自動更新，先喺 Netlify 撳 Trigger deploy → Deploy site。

## 功能說明

- 三格分頁：體重成長（連曲線圖）／疫苗紀錄／杜蟲紀錄，紀錄分年顯示，今年展開、以前年份撳一下展開。
- Save：揀「只存喺 App 入面」或者「存到本機檔案」（JSON 備份檔，經分享表揀儲存位置）。
- 導入：揀返之前 Save 嘅 JSON 備份，預覽後揀取代或加入現有紀錄。
- PDF 輸出：A4 報告存入手機檔案；多過一隻寵物會問輸出全部定而家睇緊嗰隻。
- Gist 備份：Backup 全部寵物要 token（ID 留空會自動建立私密 Gist 連 ID；填咗 ID 就更新嗰個，公開 Gist 會停低唔上載）；Recover 只需 Gist ID，唔使 token。
