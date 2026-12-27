---
name: sync-upstream
description: Sync new commits from the source fork SandyYuR/fcitx5-android (branch Zhongzhou-Goose, formerly fx-rime-only) into this repo's fx-rime-only and push to origin. Use when the user asks to sync/merge upstream, pull from the source fork, or "同步上游".
---

# 同步上游并推送

上游：`https://github.com/SandyYuR/fcitx5-android` 分支 `Zhongzhou-Goose`（原 fx-rime-only，2026-11 改名并重写历史）
目标：本仓库 `fx-rime-only` → `origin`

调用本技能即视为已授权本次合并提交与推送（普通推送，不强推）。

## 步骤

1. **检查现场**：`git status --short --branch`。工作区不干净或不在 `fx-rime-only` 时停下并询问，不要 stash 或丢弃改动。
2. **确保 upstream 远端**：
   `git remote get-url upstream`，不存在则
   `git remote add upstream https://github.com/SandyYuR/fcitx5-android`。
3. **获取**：
   `git fetch --no-recurse-submodules --prune origin`
   `git fetch --no-recurse-submodules upstream Zhongzhou-Goose`
4. **本地与 origin 对齐**：若本地落后 `origin/fx-rime-only`，先 `git merge --ff-only origin/fx-rime-only`；若分叉则停下询问。
5. **查看新提交**：`git log --oneline HEAD..upstream/Zhongzhou-Goose`。为空则报告"已是最新"并结束。
6. **合并**（沿用仓库既有风格，使用合并提交）：
   ```
   git merge --no-ff upstream/Zhongzhou-Goose -m "合并(上游): 同步 SandyYuR/fcitx5-android Zhongzhou-Goose"
   ```
   提交信息末尾追加当前会话要求的署名行。
7. **冲突处理**：逐文件查看冲突，保留本 fork 的功能改动并接纳上游修复；无法判断意图的冲突列出给用户决定，不要 `-X ours/theirs` 一刀切。解决后 `git add` 指定文件并 `git commit --no-edit`。
8. **子模块**：若上游改了 `native/rime-prelude` 指针，只报告，不自动 `submodule update`。
9. **推送**：`git push origin fx-rime-only`。被拒（远端有新提交）时回到步骤 3，不强推。
10. **报告**：合并进来的提交数与摘要、冲突文件及处理方式、推送结果。不在本地构建 APK，由 Actions 构建。
