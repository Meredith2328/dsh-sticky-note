<p align="center"><strong>dsh-sticky-note</strong> 是 DeepSeek Harness（DSH）的左下角便签插件：随手记录点子、感想与 TODO，自动落盘归档，一键发送到当前对话。</p>

<p align="center">
  <img src="assets/screenshot.png" alt="dsh-sticky-note" width="80%" />
</p>

<p align="center">
  <a href="CONTRIBUTING.md">贡献指南</a> ·
  <a href="https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.1">DSH 0.2.2-rc.1</a>
</p>

---

## 快速上手

### 安装

```sh
dsh plugin --profile web add github:Meredith2328/dsh-sticky-note
```

本地目录安装：

```sh
dsh plugin --profile web add file:/path/to/dsh-sticky-note
```

安装后重启 DSH（Web 或 Desktop）。请勿使用裸包名 `dsh-sticky-note`（npm 上同名包非本项目）。

### 核心能力

- **随手记与固定**：点击输入框工具栏便签按钮弹出，支持固定到屏幕边缘、整体缩放（`Cmd/Ctrl + +/-/0`）与可选草稿续写。
- **分类与归档**：点子 / 感想 / TODO 三分类（`Ctrl+Shift+1/2/3`），自动定时保存（`Ctrl+S` 立即存），支持保留标记与 30 天回收站。
- **Markdown 与发送**：编辑与实时预览切换（`Ctrl+Shift+V`），支持表格、任务列表与图片，一键发送或追加到当前对话。
- **跟随主题**：自动适配 DSW 深浅色主题，历史便签可二次编辑并在外部修改后自动刷新。

## 存储结构

默认保存在 `~/.dsh/sticky-notes`（可在插件设置页修改）：

```text
<root>/
├── 点子/      # 时间戳命名的 .md 文件
├── 感想/
├── TODO/
├── 归档/      # 可一键恢复
└── 已清除/    # 自动清理回收站（保留 30 天）
```

## 兼容性

当前 **v0.6.1** 兼容 DSH `0.2.x`（`>=0.2.0-rc.2 <0.3.0-0`，已实测 `0.2.2-rc.1`），通过 `engines.dsh` 自动校验。

<details>
<summary>历史版本对应表</summary>

| 便签版本 | 支持的 DSH 版本 | 说明 |
|---|---|---|
| **v0.6.1（当前）** | `0.2.x`（`>=0.2.0-rc.2`） | 推荐；声明 `engines.dsh`，已验证至 `0.2.2-rc.1` |
| v0.6.0 | `0.2.x`（`>=0.2.0-rc.2`） | 已验证 `0.2.0-rc.2`、`0.2.1-rc.5` |
| v0.5.0 / v0.2.4 | `0.1.0-rc.7` ~ `0.1.6-alpha.2` | 旧版 DSH |
| v0.2.2 ~ v0.2.3 | `0.1.0-rc.7` ~ `0.1.1-rc.2` | 早期 DSH |

</details>

外部贡献请先提 Issue，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。MIT License.
