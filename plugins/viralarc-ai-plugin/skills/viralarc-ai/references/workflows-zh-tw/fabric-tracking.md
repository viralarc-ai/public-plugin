# Fabric：脆文曲線追蹤

Fabric 持續追蹤指定的公開 Threads 貼文網址；海巡大師則依主題與關鍵字發現
貼文，兩者是不同流程。使用 Fabric 不需要先連結社群帳號。

1. 用 `list_post_tracking_projects` 找到指定的追蹤專案。需要新增時，用
   `create_post_tracking_project` 設定名稱與支援的同步間隔；新專案預設暫停。
2. 對每個指定的公開 Threads 網址呼叫 `add_tracked_threads_post`。既有貼文
   會去重。新增成功不代表已完成新一輪爬取，也不代表留言已全部收集。
3. 用 `update_post_tracking_project` 改名、暫停、繼續追蹤或變更同步間隔。
   啟用後會開始既有排程與點數扣款；單純查詢資料不代表同意啟用持續扣點。
4. 用 `list_tracked_threads_posts` 查看讀取時間、下次同步時間、執行狀態與
   留言涵蓋範圍。「等待點數」不等於沒有貼文，也不等於同步成功。
5. 用 `get_tracked_threads_post` 讀取歷史指標與快取的公開留言，分別延續指標
   與留言游標。某一類已讀完時，不要把重複回傳的資料再次計算。說明擷取時間、
   缺少的指標及留言涵蓋不完整的限制。
6. 使用者明確要求停止追蹤時，用 `remove_tracked_threads_post` 移除指定項目。
   這不會刪除原始 Threads 貼文。

範例：「每小時追蹤這三篇公開脆文，再用已儲存的讀取紀錄比較瀏覽與回覆成長。」
