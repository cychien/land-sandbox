測試沒過時，先打開 CI 裡 `test` 這個 job，它只執行 `test ! -f src/FAIL`。
接著檢查 PR 分支上是否有 `src/FAIL`，有的話移除它再推一次。
這份說明的檔名是 `FAIL.md`，不會觸發該檢查。
