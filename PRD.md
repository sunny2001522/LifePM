*agent pm 品需求文件 (PRD): LifePlanner App

  文件版本: 1.0
  更新日期: 2025年11月11日
  作者: Gemini

  1. 簡介

  產品名稱: LifePlanner

  產品願景:
  LifePlanner 是一款全方位個人生活管理與目標達成應用程式。它旨在幫助使用
  者整合長期願景、中期目標與日常任務，透過視覺化的時間軸和智能化的工具，
  將遠大的理想分解為可執行的步驟，最終實現個人成長與生活平衡。

  目標使用者:
  追求個人成長、希望提高生產力、並渴望將日常行動與長期人生目標相結合的學
  生、年輕專業人士，以及任何對自我提升有強烈動機的個人。

  2. 產品目標

   * 連結願景與行動: 幫助使用者建立從「人生願景」到「年度目標」，再到「每
     日任務」的清晰連結。
   * 提高任務效率: 提供多維度的任務管理工具（如艾森豪矩陣、時間軸視圖），
     幫助使用者專注於最重要的事情。
   * 激發內在動機:
     透過「願景板」和「人生時間軸」等視覺化工具，持續激勵使用者。
   * 智能化規劃: 利用 AI
     技術輔助使用者設定目標、拆解行動計劃，降低規劃門檻。
   * 無縫跨平台體驗: 確保使用者在行動裝置上能獲得流暢、直觀的操作體驗。

  3. 核心功能 (根據現有專案推斷)

  3.1 儀表板 (Dashboard)
  儀表板是使用者每日開啟 App 的第一個畫面，提供個人狀態的快照。
   * 個人化頭像與問候 (ProfilePhoto, UserName): 顯示使用者頭像和姓名。
   * 人生時間軸 (LifeTimeline): 視覺化展示使用者從出生到預期壽命的時間軸，
     並標示出重要的人生階段與目標。
   * 願景板 (VisionBoard):
     允許使用者上傳圖片、引言，建立一個激勵自己的視覺化看板。
   * 摘要卡片 (SummaryCard): 顯示今日任務完成數、本週進度等關鍵指標。
   * 快速操作 (QuickActions):
     提供「新增任務」、「新增目標」等常用功能的快捷入口。
   * 時間追蹤統計 (TimeTrackingStats):
     統計分析使用者在不同任務和生活領域上的時間花費。
   * 標籤雲 (Tags): 顯示使用者最常用的任務標籤。

  3.2 任務管理 (Task Management)
  提供強大而靈活的任務管理系統。
   * 任務增刪改查 (AddTaskForm, TaskList, TaskItem):
     核心的任務創建、編輯、刪除和查看功能。
   * 子任務系統 (SubtaskList): 支援將複雜任務分解為更小的子任務。
   * 多維度時間視圖:
       * 日/週/年時間軸 (DayTimeline, WeekTimeline, YearTimeline):
         在時間軸上視覺化排程與查看任務。
       * 月曆視圖 (MonthCalendarView): 以傳統月曆形式展示任務。
   * 艾森豪矩陣 (EisenhowerMatrix): 根據「重要性」和「緊急性」將任務分類
     為四個象限，幫助使用者確定優先級。

   * 詳細的任務屬性:
       * 分類 (CategorySelector): 如工作、學習、健康等。
       * 生活領域 (LifeAreaSelector):
         關聯到更宏觀的人生領域，如事業、家庭、財務等。
       * 時間設定 (DateTimeSelector): 設定開始與結束時間、提醒。
   * 拖放排程 (DroppableCell in WeekTimeline):
     在週視圖中，可能支援拖放任務以快速調整排程。

  3.3 目標管理 (Goal Management)
  幫助使用者設定、追蹤並實現長期和短期目標。
   * 目標增刪改查 (AddGoalForm, GoalsList):
     管理個人的人生目標、年度目標等。
   * 行動步驟拆解 (ActionStepsList):
     將每個目標分解為具體的、可執行的行動步驟。
   * AI 輔助功能:
       * AI 目標建議 (AIGoalSuggestions): 根據使用者的興趣和生活領域，由
         AI 提供目標建議。
       * AI 行動計劃生成 (GenerateActionPlanButton): 選定目標後，由 AI
         自動生成推薦的行動步驟。
   * 目標空狀態引導 (GoalEmptyState):
     在使用者尚未建立目標時，提供引導和激勵。

  3.4 日曆 (Calendar)
   * 全頁月曆 (MonthCalendar): 提供一個完整的月曆視圖，整合任務和事件。

  3.5 系統與底層
   * 統一的 UI/UX (components/ui): 採用基於 shadcn/ui 的設計系統，確保 App
     介面風格一致、美觀且現代化。
   * 中心化狀態管理 (contexts/task): 透過 Context API
     統一管理任務和目標的數據流，確保數據的一致性。
   * 後端服務 (integrations/supabase): 使用 Supabase
     作為後端，處理數據儲存、使用者認證等。

  4. 行動端轉換考量 (Mobile App Conversion)

  將現有 React Web 專案轉換為行動 App，建議採用 React Native 或
  Flutter。若選擇 React Native，可最大化程式碼複用率。

   * UI/UX 調整:
       * 導航: 將 Web 的側邊欄 (Sidebar) 轉換為行動 App 常見的底部標籤欄
         (Tab Bar) 導航（例如：儀表板、任務、目標、日曆、我）。
       * 響應式設計: 所有元件需重新審視，確保在不同尺寸的手機螢幕上都能良
         好顯示。shadcn/ui 的元件需要被替換為對應的 React Native 元件。
       * 手勢操作: 增加滑動刪除、長按編輯等行動裝置原生手勢。
   * 後端與數據:
       * Supabase: Supabase 提供了優秀的行動端 SDK
         (supabase-js)，可以無縫接軌。現有的後端邏輯幾乎不需改動。
       * 離線支援: 這是行動 App
         的關鍵。需要設計一套離線數據儲存方案（例如使用 WatermelonDB 或
         AsyncStorage），當網路恢復時與 Supabase 同步。useTaskStorage 和
         useGoalStorage 的邏輯需要加強以支援此功能。
   * 原生功能整合:
       * 推播通知 (Push Notifications):
         用於任務提醒、目標進度鼓勵等。這是行動 App 必須具備的核心功能。
       * 小工具 (Widgets): 在主畫面提供小工具，顯示今日任務或目標進度。
       * 日曆整合: 讀取或寫入系統原生行事曆。
   * AI 服務:
       * aiService.ts 中的邏輯可以保留，繼續透過 API 呼叫後端或第三方 AI
         服務。

  5. 未來可能方向


ℹGemini CLI update available! 0.8.2 → 0.13.0
  Installed with npm. Attempting to automatically update now...
   * 社交功能:
     允許使用者分享目標進度（可選），或與朋友組成互相監督的小組。
   * 進階數據分析:
     提供更詳細的週報/月報，分析使用者的時間分配和目標達成率。
   * 第三方整合: 與 Google Calendar, Todoist, Notion
     等其他生產力工具整合。
   * Web Clipper: 提供瀏覽器擴充功能，快速將網頁內容收藏為任務或參考資料。 幫我把此份prd寫入 並挑選技術 我要用native wind(tailwind） 後端在考慮用firebase或node.js（這兩個我都還沒用過）