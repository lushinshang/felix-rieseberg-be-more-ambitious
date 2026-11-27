# 野心要跟上模型的步調：Felix Rieseberg 在 Slush 2026 談高度、深度、廣度

Slush 頻道影片〈"Be More Ambitious" | Felix Rieseberg (Member of Technical Staff, Anthropic)〉（2026-11-25 上傳，28:26）的深度導讀。Felix Rieseberg 是 Anthropic 的工程主管。他在這場 keynote 回答一個問題：模型照時程變強，人交給它的事要怎麼跟著變大。他把野心拆成速度、高度、深度、廣度四個面向，並談為什麼產品要押在模型會變強。導讀先呈現他的論述，再集中列出講者說法與公開紀錄的四處落差。

## 200字介紹

Anthropic 工程主管 Felix Rieseberg 在 Slush 2026 的演講〈Be More Ambitious〉，從一道 GPT-3 答錯的小學數學題講起，說明模型的進步比感覺的快，而多數人交給它的事沒有跟著變大。他提出四個面向：速度、高度（想清楚任務背後的目標）、深度（讓模型用頂尖專家的工具與方法）、廣度（把名詞換成動詞，引進公司裡沒有的領域），並以 Claude Code 與 Cowork 說明為什麼產品要為將來的模型而做。本導讀附中英雙語字幕播放器與全文譯本，並對照公開紀錄列出四處落差。

## 製作聲明

本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。分工（以主文〈製作說明〉為準）：

- 主控：Claude Fable 5.2。
- 全片聽音校對：agy 的 Gemini 4 Hydrogen 聽完全片，本機 Whisper 另轉寫一次；兩者用字一致且與 YouTube 機器字幕不同才修改英文字幕，共改動 47 個字幕區塊，兩者不一致的句子保留原字。
- 逐句翻譯：agy 的 Gemini 3.8 Flash（一批由 codex 的 gpt-6-luna 完成），Claude Sonnet 5.5 逐章修詞，Claude Opus 5.5 統一審查（361 句）。
- 查證：Claude Sonnet 5.5、codex 的 gpt-5.6-sol、agy 的 Gemini 3.8 Flash 各自獨立查證，Claude Opus 5.5 彙整，主控親自開啟一手頁面核對。
- 分析透鏡（`ai-mentor-agents`，只借分析框架）與撰稿：Claude Opus 5.5。
- 審稿：Claude Sonnet 5.5 核事實、Claude Opus 5.5 審編輯；Claude Opus 5.5 修稿、終審與潤稿。
- 版面審查：agy 的 Gemini 4 Neon 以 Awwwards、Webby 的評審面向審查導讀主頁的版面與互動，主控逐條核對後改了一輪樣式與互動（2026-11-28），文章內容沒有改動。
- 第二輪潤稿（2026-11-28）：Claude Opus 5.5 依總編輯準則把句子改得更白話，主控逐句看過改動；事實、引言與連結沒有變。
- 圖：七張示意圖由 Claude Opus 5.5 以 SVG 繪製（封面、數學時間軸、深度五個做法三張帶動態效果），都是本文對講者說法的整理，不是影片畫面；另有一張教室插畫由 codex CLI 的生圖功能產生，是氣氛示意，圖內沒有文字。

英文字幕是 YouTube 機器字幕，經 AI 依音訊校對，未經人工逐句校對，仍可能有誤；AI 聽音不等於人工對照原音。引言的中文是 AI 翻譯，不是講者原話。

## 檔案

| 檔案 | 說明 |
|---|---|
| `felix-rieseberg-be-more-ambitious.md` | 正式導讀 Markdown |
| `index.html` | 導讀網頁（可直接用瀏覽器開啟；圖片在 `images/`，七張 SVG 加一張 PNG 插畫；不依賴外部函式庫） |
| `player.html` | 中英雙語字幕同步播放器（YouTube 嵌入，361 句，9 個自訂章節） |
| `translation-zh.html` | 全文繁中譯本（非官方，依 YouTube 機器字幕並經 AI 聽音校對，AI 翻譯） |
| `images/` | 封面（`hero-zh.svg`、`og-hero.jpg`）、四個面向、數學時間軸、季度業務檢討階梯、當機例子對照、深度五個做法、名詞換動詞（以上 SVG），以及教室插畫 `fig-homework.png`；每張都有手機版 |
| `share_post.md` | 純文字分享文 |

## 原始來源

- 影片：Be More Ambitious | Felix Rieseberg (Member of Technical Staff, Anthropic)，Slush，https://www.youtube.com/watch?v=ig6qrUzLd1c
- 逐字稿：YouTube 自動字幕（en-orig），原檔不另外公開；播放器與譯文頁顯示的是校對後的逐句定稿。原影片沒有章節，章節為本導讀自訂。

## 重要來源

- Felix Rieseberg〈How to be more ambitious: A tutorial for humans with models〉（2026-10-13）與個人網站 About Me
- OpenAI GSM8K 官方資料檔（grade-school-math）
- Google DeepMind 2024、2025 年國際數學奧林匹亞公告
- Terence Tao〈A digestion of the Jacobian conjecture counterexample〉（2026-07-21）、Archive of Formal Proofs 的形式驗證條目
- Anthropic：Claude Fable 5.2 公告、提示文件、Claude release notes
- Platformer 的 Boris Cherny 訪談（2026-05-26）、Dantzig 1986 年訪談、Pavel Rabtsevich 的 Zenodo 預印本與 ExoFOP 登錄
- 完整清單見導讀文末〈來源清單〉

## 相關導讀

- 同一位講者的訪談導讀〈別再當 Claude 的輸送帶：Felix Rieseberg 談 2024 年之後的用法〉：https://lushinshang.github.io/claude-engineering-lead-stop-using-claude-like-2024/

## 狀態

已發布（2026-11-28）；同日更新導讀主頁的版面與互動。

- 導讀：https://lushinshang.github.io/felix-rieseberg-be-more-ambitious/
- 播放器：https://lushinshang.github.io/felix-rieseberg-be-more-ambitious/player.html
- 全文譯本：https://lushinshang.github.io/felix-rieseberg-be-more-ambitious/translation-zh.html
- repo：https://github.com/lushinshang/felix-rieseberg-be-more-ambitious
