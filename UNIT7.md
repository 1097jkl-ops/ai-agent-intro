# Unit 7：複雜場景應對：進階工作流與批次處理

- **學生姓名**：黃俊瑋
- **學號**：115501534
- **科系與班級**：國立中央大學電機工程學系 一年A班
- **專案儲存庫**：[ai-agent-intro](https://github.com/1097jkl-ops/ai-agent-intro)

---

## 1. 核心大重點

Unit 6 的 chatflow 是判斷一次就結束；Unit 7 要做的是「重複對話訪談」：agent 會一直追問，直到資料問齊為止。關鍵是讓它記得前面問過什麼：

- **Memory**：LLM 打開對話紀錄，看得到前幾輪說過的話。
- **Variable**：把抽出來的性別、職業、年紀、想上的課填回變數，用變數有沒有填滿決定要不要繼續問。
- **Knowledge**：四項都齊了才去查課綱知識庫，再讓 LLM 根據查到的內容回答。

---

## 2. Coze 實作

### 節點串接架構
`Start` ➔ `LLM`（抽取資料）➔ `Variable assign`（填回變數）➔ `Condition` ➔ 缺資料走 `LLM_1`（追問）／資料齊了走 `Knowledge retrieval` ➔ `LLM_2`（回答）➔ `Variable Merge` ➔ `End`

### 節點配置與邏輯
- **LLM 提示詞**：從對話中抽出 `gender`、`job`、`age`、`course`，沒提到的留空、不准亂猜。
- **Condition**：四個變數任一個是空的就走 If 去追問，全部填滿才走 Else 去查知識庫。
- **變數**：要先建一個 Agent，在它的 Memory 裡開好 `gender`、`job`、`age`、`course`，再綁進 chatflow 才選得到。

### 完整流程
![Unit 7 Chatflow](images/unit7/flow.jpg)

### 對話測試
在對話模式跟它聊了三輪：
- 「你好，我想了解你們的課程」：什麼資料都沒有，它先問性別和職業。
- 「我是男生，目前是大學生」：它記得前面的回答，只追問年紀和想上的課。
- 「19歲，想上 AI Agent 的課」：四項齊了，它去查課綱，回了單元 4（Knowledge）和單元 5（Plugin）的內容跟學習建議。

### 對話截圖
![對話截圖 1](images/unit7/chat1.jpg)
![對話截圖 2](images/unit7/chat2.jpg)

---

## 3. Galgame 實作進度

聽了老師建議，買了 Claude Pro，確實好用。這陣子主要在嘗試做 galgame，用 Claude 幫我寫成一個網頁版，女主角是原創的白髮傲嬌女僕「冬野澪」，年齡設定為大一（參考星光咖啡廳與死神之蝶的四季夏目）。

**目前做到的東西：**
- **劇情**：第 1～3 章，有好感度系統，會依好感度走到不同結局；講錯話會扣好感，好感度高低也會改變她的語氣。
- **對話**：有關鍵字的模擬模式，也可以接 LM Studio 跑本地的 Gemma，讓她用 LLM 自由回話（但有時會連接失敗，模擬模式也還行，沒有很認真弄這個，目前的對話都是預設的那幾句）。
- **介面**：仿 galgame 的工具列，存讀檔、快速存讀、自動、快進、對話紀錄、流程圖都有，還有程式生成的 BGM。
- **語音**：有嘗試裝日文語音，先用 Edge 的七海，後來裝了 VOICEVOX，但聽起來不合預期，強烈建議在玩時把語音先關掉。
- **立繪**：用 Fotor、ImgUpscaler 以 AI 生成，再丟給 Claude 去修，做了害羞、無言、嘟嘴生氣、鄙視等 7 種表情和姿勢，情緒一變就換圖，平常還會眨眼。
- **連結**：[https://claude.ai/artifact/9N7rujmHheC5B4AGoC4n2D](https://claude.ai/artifact/9N7rujmHheC5B4AGoC4n2D)（遊戲檔也放在 [`galgame/index.html`](galgame/index.html)）

---

## 4. 實作心得

**Coze 的部分：**
- 變數一開始在 chatflow 裡選不到，後來才知道要先建 Agent、在 Memory 開變數，再綁進 chatflow。
- Condition 的四個條件預設是 and，要改成 or，不然要四項都空才會追問。

**Galgame 的部分：**
- 立繪挺麻煩的，一開始直接給 Claude 生的立繪醜哭我自己，後來先丟一些圖到 Fotor 生出來，再餵給 Claude 去生成，然後一次生好幾張姿勢會黏在一起，切開後手肘、袖子都缺一塊，修了好幾次；去背時頭髮常被一起切掉。

  <img src="images/unit7/portrait1.png" width="45%"> <img src="images/unit7/portrait2.png" width="45%">

  <img src="images/unit7/portrait_setting.png" width="45%"> **(立繪可以在設定變更)**
- 版權問題：一開始想直接用夏和小的聲音，但那是別人的角色聲優，就算只是自己玩也不適合直接拿來用，最後改成原創角色，配音先用 VOICEVOX 的免費聲線。新立繪我覺得還夠看，但可能會有著作權問題，畢竟是拿別人的圖餵 AI。
- VOICEVOX 還要另外設定 CORS，網頁才連得到本機的語音引擎，這個也卡了一陣子。

「變數沒填滿就繼續問」的架構跟 galgame 很像：把變數換成好感度、事件旗標，條件滿足才解鎖下一段劇情。在想下一步的方向：
- 做成像 **Summer Pockets** 那種多種角色可以去自由對話，然後根據選擇推進劇情：

  ![Summer Pockets](images/unit7/summer_pockets.png)
- 往養成系的方向邁進，參考 Steam 遊戲（**菲涅斯特拉：我的專注，她的未來**）：

  ![菲涅斯特拉](images/unit7/fenestra.png)
- 之前老師分享另一個同學做的遊戲，讓我想到小說（香格里拉・開拓異境～糞作獵手挑戰神作～）中提到的一部遊戲：**pizza留學**：要求你要同時顧到 4 位女主的好感度才能通關的糞作。我在想乾脆往類魂方面走，參考（小早川さんはソウルライク）由對話展開攻擊，或（Teach My Little Sister How to Drive）那樣，反正就是用更自由的對話去取代原本的這類遊戲的按鍵。
- 最後就是我個人的興趣，我想訓練 AI 玩遊戲王，然後跟我打牌，但如果真往這方向走好像會走歪，小型 AI 應該很難去訓練他理解複雜的卡牌遊戲。
