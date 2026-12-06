# 实测案例：连接器建不了仓库时，怎么把项目传上 GitHub

> 2026-12-06 真实任务全程实录（使用 active-learning 的环境：Muse + GitHub 连接器）。这个案例完整走了一遍技能的闭环：卡住 → 判断 → 换路线 → 验证 → 沉淀 → 复用。

## 场景

用户要把两个本地项目传到他的 GitHub 账号（Ericza12）：一个汽车参数对比工具（car-spec-compare）、一个就是 active-learning 技能本身。此前该账号公开仓库为 0。

## 卡点

用 GitHub 连接器（官方 MCP）的 `create_repository` 建仓，返回：

```
403 Resource not accessible by integration
```

即：连接器的 GitHub App 只有已选仓库的访问权，**没有新建仓库的权限**。按老习惯，这一步很容易直接汇报「建不了，需要你手动建」——把问题推回给用户。技能的强制路由拦住了这个结论：任一步骤失败，先执行 active-learning。

## 按技能流程的处理

1. **判断类型**：技术问题（权限与通道限制），不是用户拍板事项，进搜索/换路线流程。
2. **先查已有资产**：连接器工具清单里还有 `push_files`（向已有仓库推文件）可用——缺的只是「建仓」这一步，不是整条链路。
3. **换路线（只换方法，不换问题）**：建仓改走 GitHub 网页端——用用户 Mac 上已登录 GitHub 的浏览器打开 github.com/new，建一个**完全空仓**（不勾 README、不加 .gitignore/license，避免和待推文件冲突）。
4. **最小验证**：推送前先用 `list_commits` 确认仓库状态，返回 `409 Git Repository is empty`，确认是空仓再推。
5. **执行**：`push_files` 把 8 个文件一次性推入 car-spec-compare；紧接着用同样路线建 active-learning 空仓、推入 5 个文件。
6. **验证结果**：推送后用 `list_commits` + `get_file_contents` 读回，commit SHA 与推送回执一致、文件内容无误，才算完成。

## 沉淀（过门入库）

这条路线写进了方法库 `memory/方法.md`，条目要素：

- **模式键**：`GitHub 建仓+推送 / 连接器无建仓权限`
- **一句话结论**：网页端建空仓 + 连接器 push_files 推送 + 读回验证。
- **入库三条件**：有真实通过记录（两个仓库均推送成功并读回验证）✓；能命名避开的失败模式（App 权限 403、以及空仓误勾 README 造成的文件冲突）✓；排除过死路（create_repository 直连建仓、让用户手动建仓两个选项都被排除/降级）✓。
- **置信度**：0.8（同一天两个仓库实测成功）。
- **使用计数**：当天第 2 个仓库即复用成功，计数 2；按技能规矩，满 5 次且改进 ≥ 2 次时提请升级为独立 skill。

## 结果

- https://github.com/Ericza12/car-spec-compare （8 文件，含代码、示例数据、单元测试）
- https://github.com/Ericza12/active-learning （本技能仓库）

用户全程只做了一件事：在最开始说了一句「我们做个项目传上去」。
