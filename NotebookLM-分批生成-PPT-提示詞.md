# NotebookLM 分批生成 PPT 提示詞

**Date**: April 27, 2026 at 02:23 PM
**Turns**: 2
**Source**: [Gemini Chat](https://gemini.google.com/u/1/app/1bb51de37972f28b)

---

## Turn 1

### 👤 User

我利用notebookLM 生成PPT 但因notebook生成頁數有上限 一次10頁 我想要將我的頁數分別生成
我需要什麼樣的提示詞
我總共需要30頁的PPT
slide1:標題
slide2:outline (Introduction Related Work Proposed SchemeSimulation Conclusion)
slide3:Abstract (Attention) 隨著微服務普及，容器環境的資源動態調度成為維持系統高可用性的關鍵。(But) 然而，傳統靜態閾值擴縮容機制缺乏預見性，突發流量常導致服務延遲或資源閒置浪費。(Cure) 為此，本研究提出基於深度強化學習（DRL）的微型自動擴縮容架構，實現主動式資源分配。(Development) 方法基於 PPO 演算法建構模擬環境，並設計「雙重懲罰機制」的獎勵函數，兼顧服務品質與雲端成本管控，讓模型自主學習最佳策略。(Experiments) 我們在隨機波動流量的環境中進行實驗，對比 DRL 模型與傳統靜態規則方法的效能。(Findings) 結果顯示，本模型能在確保零延遲的前提下，平滑調度資源並顯著降低伺服器閒置成本。
slide 4: 01 Introduction
slide 5:Introduction–背景
slide 6:Introduction–動機
slide 7:Introduction-解決方法

### 🤖 Assistant

使用 NotebookLM 生成長篇內容時，遇到 10 頁（或字數/Token 限制）中斷是非常常見的情況。你想要「分批生成（Chunking）」的策略非常正確！
為了解決這個問題，你必須先給 NotebookLM 一個**「全局視野（Global Context）」，然後再「分批下達指令（Step-by-step Prompts）」**。另外，請確保你已經將你的研究論文、筆記或相關參考資料上傳到該 Notebook 中，這樣它才能根據你的真實數據來生成。
以下我為你設計了**分三次（每次 10 頁）**的漸進式提示詞（Prompts）。你可以直接複製貼上給 NotebookLM：

### 🎯 第一階段：建立全局認知 ＆ 生成 Part 1 (Slide 1-10)
這個提示詞會先告訴 AI 整個計畫的樣貌，並嚴格規定前 7 頁必須照你的要求寫，8-10 頁則順利過渡到相關研究。
**請輸入以下提示詞：**
「我正在準備一份共 30 頁的學術簡報（PPT），主題是關於『基於深度強化學習（DRL）的微服務自動擴縮容架構』。因為你有生成長度的限制，我們將分為三次生成，每次 10 頁。整份簡報的大綱為：1. Introduction, 2. Related Work, 3. Proposed Scheme, 4. Simulation, 5. Conclusion。現在，請根據我上傳的資料，生成【第 1 頁到第 10 頁】的簡報內容。每一頁請明確列出『Slide 標題』、『條列式重點（Bullet points）』以及『講者備忘稿（Speaker Notes）』。請嚴格遵守以下前 7 頁的指定架構：Slide 1: 標題頁Slide 2: Outline (Introduction, Related Work, Proposed Scheme, Simulation, Conclusion)Slide 3: Abstract (包含 Attention: 微服務資源調度重要性, But: 靜態閾值缺乏預見性, Cure: 提出 DRL/PPO 架構, Development: 雙重懲罰機制獎勵函數, Experiments: 隨機波動流量測試, Findings: 零延遲且降成本)Slide 4: Section Header (01 Introduction)Slide 5: Introduction – 背景 (Background)Slide 6: Introduction – 動機 (Motivation)Slide 7: Introduction - 解決方法 (Solution)第 8 到 10 頁，請順著邏輯幫我安排 Introduction 的收尾（例如貢獻總結），並過渡到第二章（02 Related Work）的開頭。請開始生成第一批。」
---

### 🎯 第二階段：生成 Part 2 (Slide 11-20)
當 NotebookLM 順利生成完前 10 頁後，請**在同一個對話視窗**中繼續輸入以下指令，這樣它才會記得前面的上下文。
**請輸入以下提示詞：**
「太棒了，格式非常精確！現在請繼續生成【第 11 頁到第 20 頁】的內容。這 10 頁的重心請放在『Related Work 的探討』以及核心的『03 Proposed Scheme（提出方法）』。 必須包含的重點有：傳統靜態規則與其他研究的侷限性比較。基於 PPO 演算法建構的模擬環境介紹。狀態 (State)、動作 (Action) 的定義。核心創新：「雙重懲罰機制」的獎勵函數 (Reward Function) 設計，如何兼顧服務品質 (QoS) 與雲端成本管控。請保持與上一批完全相同的輸出格式（Slide 標題、條列式重點、講者備忘稿）。請開始生成第二批。」
---

### 🎯 第三階段：生成 Part 3 (Slide 21-30)
最後一批，專注於實驗結果與結論。
**請輸入以下提示詞：**
「完美！最後，請幫我生成【第 21 頁到第 30 頁】的內容，為整份簡報做個強而有力的收尾。這 10 頁請涵蓋『04 Simulation（實驗與模擬）』以及『05 Conclusion（結論）』。 必須包含的重點有：實驗環境與參數設定。隨機波動流量環境的測試條件。效能對比：我們提出的 DRL 模型 vs 傳統靜態規則方法的圖表/數據預期結果（請強調確保零延遲與平滑調度資源）。降低伺服器閒置成本的成效分析。整份研究的 Conclusion 與未來展望 (Future Work)。請保持相同格式，並在最後一頁加上 Q&A 與致謝。請開始生成最後一批。」
---

### 💡 額外小建議：

- **不要讓 AI 自己幻想數據：** 如果你的論文裡已經有具體的圖表（例如：降低了 20% 的成本、延遲控制在 5ms 內），建議在 Part 2 和 Part 3 的提示詞中直接把這些具體數字寫進去，NotebookLM 生成出來的內容會更貼近你可以直接複製貼上的狀態。
你希望我幫你進一步擴寫「Proposed Scheme（提出方法）」或「Simulation（實驗）」這幾頁的具體單頁大綱，好讓你填入上述提示詞中，讓 NotebookLM 生成的內容更精準嗎？

## Turn 2

### 👤 User

分開生成的風格明顯不一樣

### 🤖 Assistant

你說得完全正確，這是使用 AI 分批生成長篇內容時最常遇到的痛點（所謂的「風格偏移」或「格式遺忘」）。因為當對話拉長，AI 的注意力會集中在最新的指令上，而慢慢忘記第一批的排版規則、字數長短，甚至是說話的語氣。
要解決這個問題，我們不能只說「請保持相同格式」，而是要使用**「模板錨定（Template Anchoring）」的技巧。也就是在每一次**的提示詞開頭，都強制貼上一個死板的「格式與風格規範」，讓它沒有自由發揮的空間。
既然這份報告涉及 DRL、PPO 和微服務架構，這應該是你的碩士研究或專題報告。我們可以把語氣設定為「資工系研究生學術報告」的專業口吻。
這裡為你準備了升級版的解決方案。請在後續的生成中，**每一次都把下面這個【風格與格式規範】連同你的要求一起貼上去**：

### 必須每次都貼上的【風格與格式規範】
【全局設定與輸出模板（請嚴格遵守）】語氣風格：資工系碩士生的學術報告。用詞需專業、嚴謹、邏輯清晰。專有名詞：保留英文縮寫與專業術語（如 DRL, PPO, QoS, Microservices, Auto-scaling），不要強制翻譯成生硬的中文。格式要求：每一頁 Slide 必須且只能按照以下模板輸出，絕對不要改變標點符號、排版或增減欄位：[Slide 頁碼]: [這頁的標題] ■ 重點摘要 (Bullet Points):[重點 1：精簡有力，不超過兩行，適合放在 PPT 上][重點 2：...][重點 3：...]■ 講者備忘稿 (Speaker Notes): [以講者第一人稱口語表達，約 80-100 字。自然順暢地解釋上方重點，像是真正的上台演講，例如：「各位好，這頁我們可以看到...」]
---

### 如何補救或繼續生成？
如果你**已經覺得 Part 1 (1-10頁) 的某幾頁寫得特別好**，你可以用「範例提供法（One-Shot Prompting）」來逼它模仿。
在你要生成 Part 2 (11-20頁) 時，你可以這樣下提示詞：
「接下來我們要生成【第 11 頁到第 20 頁】。 內容重心為：『02 Related Work』以及核心的『03 Proposed Scheme（提出方法：雙重懲罰機制獎勵函數、PPO 環境、狀態與動作定義）』。請你完全模仿我下面提供的這頁風格、字數和排版來寫接下來的 10 頁：（這裡貼上一頁你覺得 Part 1 裡最滿意、格式最對的生成結果讓它看，例如：） Slide 5: Introduction–背景 ■ 重點摘要: - 微服務架構普及：系統被拆分為輕量化、獨立的服務單元... (...省略...)請嚴格套用上述的【全局設定與輸出模板】與這個範例風格，現在開始生成第 11 頁到第 20 頁。」這樣一來，無論是第 11 頁還是第 29 頁，NotebookLM 的輸出就像是用同一個模子印出來的，排版會非常整齊，講者備忘稿的長度與語氣也會一致。
關於中間最核心的『Proposed Scheme（提出方法）』，這部分的邏輯很容易被 AI 寫得太過空泛。需要我幫你先把這章節的具體技術細節（例如 State 包含了哪些特徵、Action 是什麼、雙重懲罰機制的具體公式或邏輯概念）整理成更明確的單頁大綱，好讓它生成出來的內容直接符合你真實的研究設計嗎？

---

*Exported from [Voyager](https://github.com/Nagi-ovo/gemini-voyager)*  
*Generated on April 27, 2026 at 02:23 PM*