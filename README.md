# 考照練習場

小客車考照練習：筆試原題、場地駕駛與道路駕駛。

- 公開網址：https://yuanmi-dev.github.io/kaozhao-lianxi/
- 原本放在 https://yuanmi-dev.github.io/wendang-lushi/license/ ，2026-12-15 搬到這裡成為獨立網站；舊網址會自動轉過來。
- 進度存在瀏覽器 `localStorage`（鍵名 `kaozhaoLianxi.v1`）。第一次打開時，如果同一網域還留著舊的 `wendangLicense.v1`，會沿用那份進度。
- 設計規格：`docs/design-spec.md`。

部署：GitHub Pages 由 `main` 分支根目錄發布。一般 `git push`，不要 force push。
