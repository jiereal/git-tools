# 贡献指南

感谢你对 git-tools 的兴趣！我们欢迎各类贡献：报告 Bug、提出功能、提交代码或改进文档。

## 开发流程
1. Fork 本仓库并创建你的分支 (`git checkout -b feature/awesome-script`)
2. 脚本请放到 `bin/` 目录，确保 `chmod +x`
3. 本地自检：
   - `shellcheck bin/*`
   - 运行 `tests/*.sh`（如有）
4. 更新 README「脚本清单」与 CONTRIBUTING 相关章节
5. 提交 PR，CI 通过后由维护者 Review

## 编码规范
- 使用 POSIX Shell（`#!/usr/bin/env sh`），避免 Bash 特有语法
- 函数/变量使用小写加下划线命名
- 所有脚本必须支持 `-h/--help`
- 错误输出到 `stderr`，正常输出到 `stdout`
- 退出码：`0` 成功，`1` 通用错误，`2` 参数错误

## 提交信息
遵循 [Conventional Commits](https://www.conventionalcommits.org/)：
```
feat: 新增 git-multi-pull 脚本
fix: 处理路径含空格问题
docs: 补充 examples 用法
```

## 发布周期
维护者每月合并一次 `main` 分支，并打 Tag 发布补丁版本；功能累积后发布次版本。

再次感谢你的贡献！