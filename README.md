# Jaylan

**AI Agent 全栈开发者** · [English](./README.en.md) · [全部仓库](https://github.com/jaylansun?tab=repositories) · [交流](https://github.com/jaylansun/jaylansun/issues)

我用 Java 和 Spring Boot 开发业务系统，用 Python 和 FastAPI 构建 Agent 服务，也用 TypeScript 做 Web 和桌面客户端。

从清理磁盘到核对发票，我都希望用户在点下「确认」之前，能看清**建议从哪来，操作会改动什么**。

## [DiskMori](https://github.com/jaylansun/DiskMori) · macOS 磁盘空间管理

用 Agent 做完一段视频，成片只有一份，渲染时却可能留下几千张图片。怎么清掉中间帧，又不误删成片？

DiskMori 按项目统计依赖和构建产物的占用，也能按原始标题查找 Codex 和 Claude Code 会话。对于通过 MCP 登记的任务，它会保护交付物，把临时文件单独列出来供你核对。

<p>
  <a href="https://github.com/jaylansun/DiskMori#readme"><img width="51%" src="https://raw.githubusercontent.com/jaylansun/DiskMori/a7cc12d223ae7e1fa72f0dbda3532469db69f830/docs/images/home.png" alt="DiskMori 首页截图，展示缓存、目录增长和待核对的任务，使用模拟数据"></a>
  <a href="https://github.com/jaylansun/DiskMori/blob/main/docs/refactor.md#用本机-agent-登记任务"><img width="47%" src="./assets/disk-task.svg" alt="视频任务示例，手动核对 2.4 GB 渲染帧，保留 300 MB 成片"></a>
</p>

[下载 Mac 版](https://github.com/jaylansun/DiskMori/releases/latest)　·　[使用指南](https://github.com/jaylansun/DiskMori/blob/main/docs/guide.md)　·　[MCP 任务登记](https://github.com/jaylansun/DiskMori/blob/main/docs/refactor.md#用本机-agent-登记任务)

## 其他项目

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/jaylansun/DevPilot">DevPilot</a> · AI 项目协作</strong></p>
      <a href="https://github.com/jaylansun/DevPilot/blob/main/docs/day12-approvals.md"><img width="100%" src="./assets/planning.svg" alt="从需求文档生成任务草案，审批通过后写入项目看板"></a>
      <p>Agent 对照需求文档和现有任务查找遗漏，起草任务和验收标准。审批人可以查看依据、修改草案，批准后任务才会进入看板。</p>
      <a href="https://github.com/jaylansun/DevPilot/blob/main/docs/day12-approvals.md">查看审批与恢复流程 →</a>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/jaylansun/procure-reconcile">procure-reconcile</a> · 采购对账</strong></p>
      <a href="https://github.com/jaylansun/procure-reconcile/blob/main/docs/evaluation-baseline.md"><img width="100%" src="./assets/review.svg" alt="模拟单据复核示例，将 OCR 识别的数量从 20 修正为 19，再生成业务草稿"></a>
      <p>本地 OCR 提取采购单据明细。把数量从 20 修正为 19 后，系统会同时保留识别值和修订值，核对发票时可以回到原件查证。</p>
      <a href="https://github.com/jaylansun/procure-reconcile/blob/main/docs/evaluation-baseline.md">查看单据复核示例 →</a>
    </td>
  </tr>
</table>

## 技术栈

**后端开发**

<p>
  <img src="./assets/tech/java.svg" alt="Java, Spring Boot">
  <img src="./assets/tech/python.svg" alt="Python, FastAPI">
</p>

**AI 应用**

<p>
  <img src="./assets/tech/agents.svg" alt="LangChain, LangGraph">
  <img src="./assets/tech/protocols.svg" alt="RAG, MCP, ACP">
</p>

**前端与客户端**

<p>
  <img src="./assets/tech/web.svg" alt="TypeScript, Vue 3, React">
  <img src="./assets/tech/desktop.svg" alt="Tauri, Rust, AppKit">
</p>

**数据与部署**

<p>
  <img src="./assets/tech/storage.svg" alt="PostgreSQL, SQLite, Chroma">
  <img src="./assets/tech/delivery.svg" alt="Docker, GitHub Actions">
</p>
