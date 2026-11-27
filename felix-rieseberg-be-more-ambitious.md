---
title: 野心要跟上模型的步調：Felix Rieseberg 在 Slush 2026 談高度、深度、廣度
subtitle: Slush 2026 keynote〈Be More Ambitious〉，Anthropic 工程主管 Felix Rieseberg（Slush 頻道 2026-11-25 上傳，28 分鐘）
date: 2026-11-27
description: 模型約五年內從答錯小學應用題，走到協助找出數學猜想的反例，不少人交給它的事卻沒有跟著變大。Felix Rieseberg 把野心拆成速度、高度、深度、廣度四個面向，示範怎麼把季度業務檢討往上推一層、怎麼讓模型照頂尖專家的方法做事、怎麼一次引進公司裡沒有的領域，也談為什麼產品要押在模型會變強。
language: zh-Hant-TW
sources:
  - type: 影片
    title: "Be More Ambitious | Felix Rieseberg (Member of Technical Staff, Anthropic)（Slush 頻道，2026-11-25 上傳，28:26）"
    url: https://www.youtube.com/watch?v=ig6qrUzLd1c
  - type: 文章
    title: "How to be more ambitious: A tutorial for humans with models（Felix Rieseberg，2026-10-13）"
    url: https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/
---

# 野心要跟上模型的步調：Felix Rieseberg 在 Slush 2026 談高度、深度、廣度

![抽象封面示意圖：一條越往右越陡的曲線，代表步調加快；曲線下方有一組指向上、下、左右兩側與斜前方的箭頭，暗示野心的四個面向。](images/hero-zh.svg)
*本文製作的抽象示意圖，不是影片畫面；圖中曲線與節點不代表任何實際數據。*

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿，見〈製作說明〉。

英文字幕是 YouTube 機器字幕，經 AI 聽音校對，未經人工逐句校對；全文中譯見[全文譯本](translation-zh.html)，中英對照見[字幕同步播放器](player.html)。

2021 年有一道小學數學題：足球隊踢了 22 場，贏的比輸的多 8 場，贏了幾場？答案是 15。Felix Rieseberg 在台上說，當時的 GPT-3「非常自信地說正確答案是 22」（[05:04](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=304s)）。約五年後的 2026 年 7 月，他說一位同事借助模型找到 Jacobian 猜想的反例，那是一個他說八十多年沒人解開的問題。

他對這段進步的評語是：「這發生得相當快，但除此之外，它完全照著預期時程走。」（[06:56](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=416s)）既然照著時程走，為什麼還讓人覺得意外？他說，這種步調很難真的消化。他也覺得，跟客戶聊的時候，仍有相當多人看著這種智慧，不太知道該拿它做什麼。

**他要回答的問題很實際：模型照時程變強，人要怎麼把交給它的事跟著變大？**他把野心拆成四個面向：速度（speed）、高度（altitude）、深度（depth）、廣度（range）。速度他一筆帶過，力氣花在後三個。最後兩段分別寫給做產品的人和所有人。前者是產品要押在模型會變強，他認為圍著模型眼前做不到的缺口開公司不是好主意；後者是把看似不可能的題目當作業交給模型。

Felix Rieseberg 是 Anthropic 的工程主管，依他網站的寫法，他領導過 Claude.ai、Cowork（Claude 桌面版裡讓模型替人處理實際工作的工具）與 Claude Code Desktop 的工程（[About me](https://felixrieseberg.com/about-me/)）。這場 keynote 在 Slush 2026 發表（主活動 11 月 18–19 日在赫爾辛基舉行，[Slush](https://slush.org/event-info)）。內容和他 10 月 13 日的文章〈[How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)〉出自同一套想法；文章把幾個前提寫得更完整，本文在用得到的地方會引用。

## 先看重點

| 面向 | 他的意思 | 他給的做法 |
|---|---|---|
| 速度（speed） | 同樣的事做得更快；目前 AI 的許多經濟價值在這裡 | （本場跳過） |
| 高度（altitude） | 想清楚任務背後的目標 | 從修一個當機改成讓應用程式維持不當機，再把模型需要的存取權準備好 |
| 深度（depth） | 把一件事做到頂尖專家的水準 | 用專家的工具與方法、檢驗公司內部的說法、找新知識、設不合理的目標、找外部裁判 |
| 廣度（range） | 一次引進更多領域 | 把名詞換成動詞，召集一支公司裡沒有的團隊 |

![示意圖：中心是一件任務，往上是高度（任務背後的目標），往下是深度（用專家的工具與方法），往左右兩側是廣度（引進更多領域），斜向前方的淡色虛線是速度（同樣的事更快），標示本場跳過。](images/fig-four-dimensions-zh.svg)
*本文依講者在 09:34–10:28 的說法整理的示意。斜向的淡色虛線代表往前，也就是速度，他說在場許多人都體會過，本場不談；每支等長，長短不代表重要性。*

## 步調有多快：數學這五年

開場時，他把赫爾辛基的照片交給 Claude，請它重現成 3D 場景。他說模型很長一段時間都做不好這件事，現在沒受過特別訓練、也沒有特別的 3D 工具就做得到（[02:07](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=127s)）；台上的場景，他說是用 11 月 9 日才[發布](https://www.anthropic.com/claude-fable-and-mythos-5-2)的 Claude Fable 5.2 生成的。

他說，身為工程師，他相當習慣模型在某些事情上比他強。但他認為，對大多數人來說，步調加快代表什麼很難體會，連在大型 AI 實驗室工作的人也一樣。程式設計大家談得夠多了，他改用數學說明：

- 2021 年，GSM8K（Grade School Math 8K，比較模型用的小學數學考題）出現。他形容這是大約 8,500 道、比方說 10 歲的孩子應該能輕鬆解出的題目，而 GPT-3 大約解出 30%（[05:10](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=310s)）。開場那題就出自 GSM8K 測試集；在 OpenAI 公開的範例輸出裡，fine-tune 過（再額外訓練過）的 GPT-3 175B 答的是 22（[OpenAI 資料檔](https://raw.githubusercontent.com/openai/grade-school-math/master/grade_school_math/data/example_model_solutions.jsonl)）。他由此推論，當時最強的模型之一，數學還不如一般小學生。
- 2024 年，他說 Google DeepMind 靠專門訓練的模型，加上專門的數學 harness（包在模型外、替它接上工具與流程的一整套系統），第一次在國際數學奧林匹亞（IMO）達到[銀牌水準](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/)；他想，那大體上是整個產業第一次醒過來、覺得模型也許能做數學的時刻（[05:54](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=354s)）。
- 再過一年，他說通用模型開始拿金牌（[06:04](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=364s)）。Google 這邊的公開紀錄，是一個當時尚未公開的進階版 Gemini Deep Think，經 IMO 協調員評分認證達到金牌標準（[Google DeepMind，2025-07-21](https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/)）。
- 2026 年 7 月，他說同事解開了 Jacobian 猜想（[06:14](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=374s)）。與這段說法對得上的公開紀錄，是 Levent Alpöge 宣布的反例，公告註明 Claude Fable 參與了找出反例的工作（[Archive of Formal Proofs](https://isa-afp.org/entries/Jacobian_Counterexample.html)、[Terence Tao 部落格](https://terrytao.wordpress.com/2026/07/21/a-digestion-of-the-jacobian-conjecture-counterexample/)）。

![時間軸示意圖，四個節點依年份等比例排列：2021，GSM8K 小學數學題，GPT-3 大約解出 30%；2024，數學奧林匹亞銀牌水準，專門訓練的模型；2025，數學奧林匹亞金牌標準，通用模型；2026，Jacobian 猜想的反例。括號標示講者概括：大約 5 年。](images/fig-math-timeline-zh.svg)
*本文依講者在 04:14–06:56 的說法整理的示意，用詞照他的說法：2025 那格的通用模型是他的講法，他說的是通用模型開始拿金牌。四個時間點是不同公司、不同模型的成果，公開紀錄的細節見上方各點的連結。*

他的概括是：**模型大約花了五年，從基本上做不了任何數學，走到推動人類在數學上的前沿。**步調加快了，野心也要跟上，別再停在「親愛的 Claude，法國首都在哪裡？」（[07:46](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=466s)）這種用法。

難的是，模型的能力高低不平，他說這叫參差不齊的智慧前沿（jagged intelligence frontier）：同一個模型有時還會寫出相當複雜又拙劣的句子，卻也是你能用的最強數學家之一，這讓人很難摸清它的底（[08:29](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=509s)）。

他說，今年遇到用 Claude 做出驚人成果的人，他相當少是為模型本身佩服。三週前他遇到一位來自西班牙的產品經理 Pavel，Pavel 讓 Claude 去看一堆 NASA 的行星資料，問有沒有漏掉的行星（[09:05](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=545s)）；照 Felix 的說法，Claude 就這樣找到一顆新行星（公開紀錄是候選；見〈講者說法與公開紀錄的落差〉）。

他要強調的是另一件事：**「當人用 AI 做出有意思的事時，讓我佩服的通常是人。」（[09:25](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=565s)）**這顆候選行星的來龍去脈，他另一場訪談的導讀〈[別再當 Claude 的輸送帶](https://lushinshang.github.io/claude-engineering-lead-stop-using-claude-like-2024/)〉有整理。

## 高度：任務背後的目標

速度他直接跳過，理由是在場許多人都體會過，目前 AI 的許多經濟價值在這裡，沒什麼爭議也不太有意思。高度從一句他特地講了兩次的話開始：你叫 Claude 做某件事，「它執行的是你對如何達成某個成果的最佳猜測。」（[10:50](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=650s)）**你給的步驟，本身就是你的猜測。**

所以他建議先問自己：為什麼要做這件事，做完之後希望發生什麼，也就是「目標背後的目標是什麼」（[11:04](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=664s)）。

![示意圖：同一份季度業務檢討，往上問為什麼要做這件事，由下往上分成四階：更新範本和數字；上一季變了什麼、為什麼；開會決定資金與資源放哪裡；分配資金、資源與人力，讓模型建立替代方法。最上方虛線是天花板：只說去賺錢，目前還不太行得通。](images/fig-qbr-ladder-zh.svg)
*本文依講者在 11:22–12:47 與 14:45 的說法整理的示意。*

他拿季度業務檢討（quarterly business review，每季回顧業績的簡報和會議）當例子，一層一層往上推：

1. 最簡單的用法：把範本或上次的簡報交給模型，請它更新。Claude 會做出漂亮的投影片、更新數字（[11:22](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=682s)）。
2. 往上一層：做這份簡報，真正想知道的是上一季變了什麼、為什麼變（[11:47](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=707s)）。
3. 再往上：知道這些，是為了開一場會，對業務方向做出有意義的決策，決定資金和資源放在哪裡（[12:08](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=728s)）。
4. 最後一層：往往是要把資金、資源與人力分配到問題和機會上，讓業務最終賺更多錢。他認為有了前沿模型（能力領先的模型），你甚至可以直接把這當成目標（[12:27](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=747s)）。

到了這一層，他說只要有足夠的資料，模型往往強到足以做出替代做法，通常比人做簡報、盯著 PowerPoint 裡的數字苦思好得多（[12:47](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=767s)）。

> 重點：他的結論是，在很多情況下，只是讓 AI 自動重做以前做過的工作，並不是真正用 AI 放大成果的最好辦法。

他的文章在決策這一層給了更具體的提示：請模型找出最急的三個決策，列出正反論點。最後一層，則請它設計一個比季度簡報更好的做法，拿公司過去的紀錄證明它能更早抓到問題，再和現行做法同時跑一季。文章也寫明，往上拉高度這招，在有明確最終成果的工作上最有效，創作型工作比較不適用（[文章](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)）。

### 從修一個當機到維持不當機

他說自己是在 Claude 的 app 上學到這件事的。去年年初，他把收到的當機報告收集起來交給 Claude，請它修這一個當機；後來他意識到，直接告訴 Claude 讓應用程式維持不當機，效果會好得多（[13:40](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=820s)）。

他特別強調：「這不只是改改提示詞而已。」（[13:51](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=831s)）他說這其實是很辛苦的工作。

為了讓 Claude 接下這個目標，他得先問自己：「如果我是那個模型，我會需要什麼？」（[14:05](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=845s)）答案是一台電腦、每一份當機報告的存取權，以及在 Windows、macOS 和 Linux 上執行東西的能力。他說，若要投入時間與人才，他越來越會投在這裡：**替模型備齊能力，讓它朝成果去做，不必一件一件交任務。**

![示意圖：以前，一份一份交當機報告，每次說幫我修這個當機；後來，只交一個目標，讓應用程式維持不當機，並先備齊三項：一台電腦、每一份當機報告的存取權、能在 Windows、macOS、Linux 上執行。](images/fig-crash-access-zh.svg)
*本文依講者在 13:28–14:43 的說法整理的示意；這是他的自述。*

文章另寫了兩項前置工作：讓模型知道哪個 app 版本對應哪個 git commit（程式碼的存檔紀錄），並能自己重現問題、驗證修正。他也寫明，文中所有拉高野心的做法都需要模型有一台能安裝軟體的電腦，並接得到各種相關資料，例如透過 MCP connector（讓模型連上外部工具與資料的連接器）（[文章](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)）。

高度也有天花板。他說只告訴 Claude 去賺錢，目前還不太行得通，他試過，不過模型每個月、每年都在進步（[14:45](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=885s)）。

他建議先看看你交給模型的問題在哪個高度，再試著往上走一小步，看會發生什麼。他說許多人經常驚訝地發現，成果比原本也許預期的好得多（[14:59](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=899s)）。

## 深度：要專家的做法，不要專家的口吻

深度處理的是另一種情況：有一件事就是要做到極好。他的定義是：把該領域最頂尖的人會用的工具、流程與資料交給模型，做出連那些人看了都能學到東西的結果。

開始之前，他先點出一個常見陷阱：對模型說你是一位優秀的資料科學家。他說這方面的資料好壞參半；這麼做充其量對你無害，但在很多情況下反而讓模型表現更差（[15:50](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=950s)）。就他們所能判斷，大多數前沿模型聽到這句話，會理解成：我是優秀的資料科學家，也是相當糟糕的工程師。結果各領域的輸出都變差，模型只是在演一個角色（Anthropic 的提示文件建議設定角色，研究結果也不一；見〈講者說法與公開紀錄的落差〉）。

他要的是專家級的成果：「你不要叫模型聽起來像個專家。」（[16:28](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=988s)）文章的說法是，被要求扮演專業人士時，**模型常常換了用詞，卻沒換方法。**他接著給了五個做法。

**第一，用頂尖專家的工具與流程。**分析新創公司的資料時，光是聽起來像資料科學家不夠；你大概會要 Claude 用真正的工具，拿使用者怎麼用產品的資料，建立統計模型（[16:42](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1002s)）。

他說最棒的是你不必知道專家用什麼，他自己也不是資料科學家。先問模型：「告訴我，如果我是該領域的專家，我會使用哪些工具和方法？」（[17:14](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1034s)）再問怎麼判斷結果好不好，列出來之後，叫它照那份清單做。

**第二，挑戰你以為知道的事。**公司內部往往流傳一些說法，解釋事情為什麼是現在這樣。以客戶流失為例，大家可能相信原因是新手引導（帶新使用者上手的流程）做得不夠好。模型既然已經接上公司資料，就請它去證實這些看法。依他的經驗，在大多數組織和新創公司裡，很快會發現有些你以為屬實的事其實不成立、也無法證明，這本身就是有意思的資訊（[18:25](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1105s)）。

**第三，順便產生新知識。**既然在驗證，不妨順便找新東西，Pavel 找行星就是一例。他說，給 AI 大量資料和一個你在意的目標，它相當擅長比你以為的更早看出東西（[18:49](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1129s)）。

**第四，設不合理的目標。**他說這是他的最愛之一，對人也有效。網站載入要 10 秒、你需要 5 秒，那就「直接告訴模型讓它在 100 毫秒內載入，看看會發生什麼事。」（[19:14](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1154s)）他說用現有最好的模型尤其有效，因為它們的做法會最有創意、最有意思。

**第五，找外部裁判（outside judge）。**「如果說目前模型有一件事不太擅長，那就是在同一個 session 內評判自己。」（[19:45](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1185s)；session 指同一段對話）

![示意圖：四個做法並列，分別是用頂尖專家的工具與流程、挑戰你以為知道的事、順便產生新知識、設不合理的目標；最下方橫跨的底座是找外部裁判，標示前面許多做法都靠它。](images/fig-depth-judge-zh.svg)
*本文依講者在 16:28–20:25 的說法整理的示意；他說前面許多點子都依賴模型有辦法證明自己方向對不對。*

第五點和前面幾點綁在一起。他說前面許多點子，都要靠模型有辦法證明自己是否朝正確的方向前進；網頁載入時間好量，模型自己就能找出量法，其他情境可能難一點。他建議不管哪種，都要先在工作流程裡放進一個外部機制，用來衡量方向對不對（[20:16](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1216s)）。他在文章裡寫明，這是 2026 年 10 月的建議，他預期模型更聰明之後這件事會解決。在那之前，最理想的外部裁判，是模型自己就能跑、能立刻拿到回饋的工具（[文章](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)）。

他在另一場訪談講過具體做法：另開 session，讓幾個攻擊者各自挑錯，再由一個裁判判斷哪些批評成立，見〈[別再當 Claude 的輸送帶](https://lushinshang.github.io/claude-engineering-lead-stop-using-claude-like-2024/)〉。

他的文章還附了一段他常用的提示詞，大意是：我要這件任務更深的版本，不是更大的版本。改寫之前先說明四件事：這個領域的頂尖專業人士會做哪些我沒要求的事、他們會從哪些最原始的材料開始、會用哪些具體方法和工具、除了你我之外有什麼能證明結果是對的；然後把我的提示詞改寫成要求這些（[文章](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)）。

## 廣度：把名詞換成動詞

廣度是盡可能找來更多領域的專業，一起解決眼前的問題。他用劫盜片比喻：《瞞天過海》這類電影前 30 分鐘總在召集騙子、開保險箱的人，通常不會只找 5 個開保險箱的（[20:50](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1250s)）。有了 AI，一個問題能找來的專業，遠多於公司裡現有的。

卡住的是人。他想大家往往跳不出眼前現有的角色：新創公司往往只想到資料科學家、產品經理和工程師，agent（替人自動跑任務的 AI）也就照這三種角色跑。他說它應該扮演動態設計師、影像合成師、說故事的人，以及公司裡大概沒有的其他領域，價值就在那裡（[21:22](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1282s)）。

他的訣竅是「把名詞換成動詞」（[21:38](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1298s)）。簡報是名詞；**做簡報這件事，通常是要讓時間有限、非常忙碌的人相信某些問題和解決方案。**他說想通怎麼換成動詞，模型會有效得多，因為它會替你考慮更廣的資訊。

![示意圖：同一件事用名詞說是簡報；換成動詞，通常是讓忙碌的人相信某些問題和解決方案；右側是可以引進的領域，例如動態設計師、影像合成師、說故事的人。](images/fig-range-crew-zh.svg)
*本文依講者在 21:17–21:58 的說法整理的示意；三個領域是他先舉的例子，不是從這句動詞推導出來的名單。*

他舉這場簡報的動畫為例：他大概不一定會想到為動畫花大量 token（模型用量的計算單位），但只要說要一套很有說服力、容易跟上、帶點趣味的簡報，Claude 就開始帶進更有意思的領域專業（[22:12](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1332s)）。文章舉的例子是，季度檢討其實是讓忙碌的人在 30 分鐘內相信一個因果故事、在不確定下做決定；這招出自 Tom Kelley 與 Jonathan Littman 的《The Art of Innovation》。

最後一步是召集團隊。他說這需要一點人類的創造力，去想公司裡欠缺哪些領域，再真正倚重它們（[22:39](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1359s)）。文章列了一份名單：要有成品品質，找分析師、記者和編輯；要上台報告，大概也要加動態與音效設計師；或許也值得找一支專門挑毛病的紅隊，例如放空者（押注股價下跌的投資人）和鑑識會計師。

這和深度一節看似衝突：一邊叫你別讓模型扮演資料科學家，一邊叫 agent 當動態設計師。他的文章這樣解開：角色扮演容易讓對話紀錄變怪，成果卻沒變好；那份名單是拿來找出該引進哪些領域與技術。別叫模型寫得像放空者，要它去做放空者押注前會做的研究。

## 為將來的模型而做

為什麼要說這些？他用 Claude Code（Anthropic 讓 Claude 直接在開發者電腦上讀寫程式碼、執行指令的工具）的起源回答。

他說同事 Boris（Boris Cherny，Claude Code 的創造者）在 2024 年底開始做 Claude Code，當時的 Sonnet 3.5 可以說寫程式很糟，在 SWE-bench（以真實開源專案的問題測試模型能否修好程式的基準）上大約 30%（[23:18](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1398s)）。那時的產品大多是 IDE（寫程式用的編輯軟體）裡的自動補全，讓 Claude 替你寫程式的想法本身就有點荒謬；他說 Boris 第一次把它貼到內部 Slack，大概只得到兩個表情符號回應。

他說幾個月後公開發布，大約同時 Sonnet 3.7 讓 SWE-bench 分數翻倍，從大約 30% 到他想是 67%（[23:57](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1437s)）。

這對很多人來說非常意外，他形容那是一個「喔，模型現在會寫程式了」（[24:03](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1443s)）的時刻。他認為 Boris 的反應則是「當然，模型現在會寫程式了」，因為 Boris 對步調往哪裡走很有感覺。

他想這可以在很多領域重現：**做產品時，依模型將來會具備的能力來規劃。**這背後是他的產品理念。很多人看著今天公開模型的能力，找到一個有價值的缺口，就想圍著填補這個缺口開一整間新創公司；他說他不覺得這是好主意（[25:02](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1502s)）。

> 重點：他主張以模型會不斷進步為前提來建公司，把重心放在人這一邊：模型大幅進步之後，怎麼讓使用工具的人更能發揮。

他舉自己參與推出的 Cowork 為例，它 2026 年 1 月 12 日以研究預覽推出（[Claude release notes](https://support.claude.com/en/articles/12138966-release-notes)）。他說它的理念是，模型到底有多好其實沒那麼重要，介面可以維持原樣（[25:25](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1525s)）。他說 Cowork 第一版做不出開場那種 3D 場景，因為缺少底層模型能力（例如不懂 Blender 這套 3D 軟體、沒有空間感）；現在可以相當輕鬆地放進去，而且行得通。

Cowork 的核心主張是：「如果模型能替你工作，一個好的介面該長什麼樣子？」（[25:58](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1558s)）他最後懇請做產品的人，把模型會大幅進步這個想法真正放進產品裡；他說模型很可能會在很短的時間內進步到讓所有人驚訝，要把這點放在產品核心。

## 先相信做得到

怎麼真正做到這些？他承認這有點棘手，講了兩個故事。

第一個是數學家 George Dantzig：有一天他走進教室，看到白板上的兩道題，以為是作業，抄回家解出來交了，那其實是兩道還沒有人解開的難題（[26:52](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1612s)；Dantzig 本人在[1986 年的訪談](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/Albers-InterviewGeorgeB-1986.pdf)裡也講過）。Felix 說，人真的很難理解什麼是可能、什麼是不可能；Dantzig 只是心想這應該做得到，所以就做到了。

![插畫：午後的空教室，白板上有兩組抽象線條，前景課桌上攤開的筆記本抄著同樣的線條，旁邊放著一支筆。](images/fig-homework.webp)
*AI 生成的示意插畫，不是影片畫面，也不是歷史照片。*

第二個是馬拉松。他自己也跑步，他說有一種想法是，只要有一個人做到，其他人就會突然覺得自己也能跑進兩小時。他在文章裡寫的是今年四月的倫敦馬拉松，Sabastian Sawe 跑出第一個正式的破二成績，同場亞軍也跑進兩小時（[文章](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)）。

他把兩個故事接回 Claude：人類花了很長的時間學會什麼叫不可能，**「Claude 還沒學會什麼是可能、什麼是不可能。」（[27:56](https://www.youtube.com/watch?v=ig6qrUzLd1c&t=1676s)）**他說 Claude 很樂意替你做任何事。他的結語是：把兩道看似不可能的題目交給 Claude，就當成作業，請它去完成。

## 可以馬上試的事

下面幾件今天就能試：

1. **往上走一小步。**先寫下做完之後希望發生什麼，把那句話當成任務交出去一次，和原本的做法比較。
2. **用更深的版本改寫一次。**拿〈深度〉一節最後那段提示詞，請模型先說明頂尖專家會怎麼做，再改寫你手上的任務。
3. **先架裁判，再設不合理的目標。**選一個能量測的指標（載入時間、測試通過率），讓模型能自己量；裁判不要是同一個 session 裡的模型自己。
4. **把名詞換成動詞。**把手上要交的東西改用一句動詞來講，列出做到它需要哪些領域，再請模型照那些領域的方法做。
5. **交一道看似不可能的作業。**挑一個你原本覺得做不到的題目，照他的結語，當成作業交給模型，看它做到哪裡。

## 講者說法與公開紀錄的落差

演講中有四處，照原話理解會被誤導：

- **Jacobian 猜想的維度**：他說同事在二維或更高維度推翻了它；公開紀錄是三維及以上被推翻，二維仍是開放問題（[Terence Tao](https://terrytao.wordpress.com/2026/07/21/a-digestion-of-the-jacobian-conjecture-counterexample/)、[Archive of Formal Proofs](https://isa-afp.org/entries/Jacobian_Counterexample.html)）。
- **「你是專家」式提示**：他自己也說資料好壞參半，但判斷這充其量無害、很多時候讓模型更差；Anthropic 的提示文件建議設定角色來聚焦行為與語氣，一篇 EMNLP 2025 研究則發現專家角色通常帶來正面或不顯著的變化，同時模型對無關的人設細節很敏感，表現最多掉近 30 個百分點（[Claude 提示文件](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)、[EMNLP 2025](https://aclanthology.org/2025.emnlp-main.1364/)）。
- **新行星**：他說 Pavel 讓 Claude 找到一顆新行星；與這個故事對得上的公開紀錄，是 Pavel Rabtsevich 的預印本，它把 TIC 4206066 的訊號標為系外行星候選、寫明不主張已完成統計驗證，ExoFOP 登錄也還沒有確認的行星，Felix 自己的文章只寫可能幫忙發現（[Zenodo 預印本](https://zenodo.org/records/22967456)、[ExoFOP](https://exofop.ipac.caltech.edu/tess/target.php?id=4206066)、[文章](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)）。
- **Dantzig 的「100 年」**：他說那兩題此前 100 年沒人解開；Dantzig 本人只說是兩個著名的統計學未解問題，Felix 的文章也沒有這個年數（[Dantzig 1986 年訪談](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/Albers-InterviewGeorgeB-1986.pdf)）。

## 讀這場演講要記得的限制

- **講者談的是自家產品**：他是 Anthropic 員工，說建議適用任何前沿模型，但例子都在 Claude、Claude Code 與 Cowork 上。
- **內部故事只有他的說法**：當機報告的做法、開場場景由哪個模型生成、Cowork 第一版做不出 3D 場景，外人無從查核；Slack 只得到兩個回應那則，Boris Cherny 本人在訪談裡也說過（[Platformer](https://www.platformer.news/boris-cherny-interview-ai-jobs/)）。
- **單人演講**：這是一場 28 分鐘的單人 keynote，沒有提問與追問。

## 製作說明：這篇導讀由 AI 模型完成

本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。分工如下：整體流程由 Claude Fable 5.2 主控；全片聽音校對由 agy 的 Gemini 4 Hydrogen 與本機 Whisper 兩路進行；逐句翻譯由 agy 的 Gemini 3.8 Flash 批次完成（其中一批由 codex 的 gpt-6-luna 完成），再由 Claude Sonnet 5.5 逐章修詞、Claude Opus 5.5 統一審查；事實查證由兩位 Claude Sonnet 5.5、codex 的 gpt-5.6-sol、agy 的 Gemini 3.8 Flash 各自獨立進行，Claude Opus 5.5 彙整，主控再親自開啟一手頁面核對；分析透鏡與撰稿由 Claude Opus 5.5 完成。

初稿之後有兩位互相獨立的審稿人：一位 Claude Sonnet 5.5 核對事實，並重新開啟主要的一手來源；一位 Claude Opus 5.5 審編輯與可讀性。主控裁決兩份意見後，由 Claude Opus 5.5 修稿，再由另一位 Claude Opus 5.5 終審。最後由 Claude Opus 5.5 依總編輯準則潤稿並標示重點。發布後又做了兩件事：請 agy 的 Gemini 4 Neon 審查導讀主頁的版面與互動，主控逐條核對後改了一輪樣式；再由一位 Claude Opus 5.5 做第二輪潤稿，把句子改得更白話，主控逐句看過改動，文中的事實、引言與連結沒有變。

本文的示意圖由 Claude Opus 5.5 以 SVG 繪製，都是本文對講者說法的整理，不是影片畫面；其中封面、數學時間軸與深度五個做法三張帶緩慢的動態效果，系統設定「減少動態效果」時會自動停止。〈先相信做得到〉一節的教室插畫由 codex CLI 的生圖功能產生，是氣氛示意，圖內沒有文字。

英文字幕來自 YouTube 機器字幕。依兩路 AI 聽音一致的結果，部分英文用字在翻譯前已修正，所以與 YouTube 上的原始機器字幕不完全相同；兩路聽法不一致的少數句子保留原字，本文只轉述、不當直接引言。字幕沒有經過人工逐句校對，引言的中文是 AI 翻譯，可能有誤。重要說法以兩方以上查證加上官方或第一手來源為準，只有單方說法的標為講者說法。

完整中文譯本見[全文譯本](translation-zh.html)，中英對照可用[字幕同步播放器](player.html)。

## 來源清單

### 講者本人

- [Be More Ambitious | Felix Rieseberg (Member of Technical Staff, Anthropic)](https://www.youtube.com/watch?v=ig6qrUzLd1c)，Slush 頻道，2026-11-25 上傳
- [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)，Felix Rieseberg，2026-10-13
- [About Me](https://felixrieseberg.com/about-me/)，Felix Rieseberg 個人網站，日期未載
- [Event Info](https://slush.org/event-info)（Slush 2026），Slush，日期未載

### 模型與數學史

- [GSM8K example_model_solutions.jsonl](https://raw.githubusercontent.com/openai/grade-school-math/master/grade_school_math/data/example_model_solutions.jsonl)，OpenAI（grade-school-math），2021
- [AI achieves silver-medal standard solving International Mathematical Olympiad problems](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/)，Google DeepMind，2024-07-25
- [Advanced version of Gemini with Deep Think officially achieves gold-medal standard at the International Mathematical Olympiad](https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/)，Google DeepMind，2025-07-21
- [A digestion of the Jacobian conjecture counterexample](https://terrytao.wordpress.com/2026/07/21/a-digestion-of-the-jacobian-conjecture-counterexample/)，Terence Tao 部落格，2026-07-21
- [Formal Verification of an Explicit Counterexample to the Jacobian Conjecture](https://isa-afp.org/entries/Jacobian_Counterexample.html)，Archive of Formal Proofs，2026-07-20

### 產品與提示

- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)，Anthropic，2026-11-09
- [Release notes](https://support.claude.com/en/articles/12138966-release-notes)（Cowork 研究預覽條目），Claude 說明中心，2026-01-12
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)（Give Claude a role 一節），Claude 平台文件，日期未載
- [Principled Personas: Defining and Measuring the Intended Effects of Persona Prompting on Task Performance](https://aclanthology.org/2025.emnlp-main.1364/)，EMNLP 2025（ACL Anthology），2025

### 故事與其他

- [Claude Code's creator on the end of the software engineer](https://www.platformer.news/boris-cherny-interview-ai-jobs/)，Casey Newton，Platformer，2026-05-26
- [Two Transit-like Signals in TESS Photometry of the Nearby K Dwarf TIC 4206066](https://zenodo.org/records/22967456)，Pavel Rabtsevich，Zenodo，2026-09-25
- [ExoFOP TIC 4206066](https://exofop.ipac.caltech.edu/tess/target.php?id=4206066)，ExoFOP-TESS，日期未載
- [An Interview with George B. Dantzig: The Father of Linear Programming](https://www.cs.umd.edu/~gasarch/BLOGPAPERS/Albers-InterviewGeorgeB-1986.pdf)，Albers、Reid、Dantzig，College Mathematics Journal 17(4)，1986-09
- [Sawe breaks two-hour barrier with 1:59:30 world record at London Marathon](https://worldathletics.org/competitions/world-athletics-label-road-races/news/sawe-two-hour-assefa-world-record-london-marathon)，World Athletics，2026-04-26

### 延伸閱讀

- [別再當 Claude 的輸送帶：Felix Rieseberg 談 2024 年之後的用法](https://lushinshang.github.io/claude-engineering-lead-stop-using-claude-like-2024/)，同一位講者的訪談導讀，2026-10-24
