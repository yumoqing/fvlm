---
name: fvlm-repo
version: 1.0.0
description: A FastVLM webserver
trigger_conditions:
  - 需要理解、修改或排障 fvlm 的代码
  - 在 fvlm 里定位入口、数据表、对外契约或构建方式
---

# fvlm 仓库技能

> 由仓库实际内容生成的骨架（README/目录/模型定义/契约/构建脚本逐项取证）。新增判断与坑位请直接在下面对应小节补充。

## 定位

**A FastVLM webserver**

[fastvlm](https://github.com/apple/ml-fastvlm) is apple released a open source multiple modal llm, it can input image, promt and generate text the server will bind on port 9994

- 远端：`https://github.com/yumoqing/fvlm.git`
- 默认分支：`main`（共 2 个提交）
- 最近提交：2026-11-03 `a84ca1d` chore: 忽略构建/测试临时文件
- 规模：14 个文件；Shell 2，Python 1，JSON 1

## 目录结构

- `wwwroot/` — 前端页面与 `.dspy` 契约（服务端渲染入口）（4 个文件）
- `app/` — 应用级初始化 / 菜单与页面装配（1 个文件）
- `conf/` — 配置（`config.json`；密码为 AES 密文）（1 个文件）
- `files/` — 静态文件（1 个文件）
- `logs/` — 1 个文件
- 根文件：`.gitignore`、`README.md`、`fvlm.service`、`requirements.txt`、`start.sh`、`stop.sh`

## 对外契约（`.dspy`，1 个）

- `wwwroot/v1/generate/`：1 个 — index.dspy

## 构建与运行

- `requirements.txt`：4 项（llava、git+https://git.kaiyuancloud.cn/yumoqing/apppublic、git+https://git.kaiyuancloud.cn/yumoqing/sqlor、git+https://git.kaiyuancloud.cn/yumoqing/ahserver）
- `start.sh`
- `stop.sh`

## README 要点与注意（摘自 `README.md`）

- 章节：Create  virtual environment、Installation、start web server、Usage

## 建议阅读顺序

1. `README.md`
2. `wwwroot/`

