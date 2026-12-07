# translate-agent

逐段翻译，每一段都要人审过才继续。同一套 agent 有两个入口：终端里的 Ink，和 `web/` 里的网页。

模型先给出一段草稿。界面停下，等人接受、拒绝，或改一版。通过或改过的内容会收进记忆，下一轮请求带上。

## 准备

在仓库根目录放 `.env`：

```
OPENROUTER_API_KEY=
```

模型可以不写，默认是：

| 变量 | 默认 |
| --- | --- |
| `TRANSLATOR_MODEL` | `z-ai/glm-4.5` |
| `MEMORY_MODEL` | `google/gemini-2.5-flash` |
| `COMPACT_MODEL` | `google/gemini-2.5-flash` |

本地网页还要一个 `DEV_USER_ID`。非 production 时用它当当前用户。

三个 Langfuse 变量都有值时才上报：`LANGFUSE_PUBLIC_KEY`、`LANGFUSE_SECRET_KEY`、`LANGFUSE_BASE_URL`。

## 运行

终端：

```bash
npm install
npm run dev
```

输入 `/` 可以选指令：

| 指令 | 作用 |
| --- | --- |
| `/memory` | 查看记忆 |
| `/compact` | 压缩当前对话 |
| `/exit` | 退出 |

网页（本地 Cloudflare 绑定，会话在 D1，文件在 KV）：

```bash
npm ci --prefix web
npm run db:migrate:local --prefix web
npm run dev --prefix web
```

打开 [http://localhost:3000](http://localhost:3000)。

## 一次翻译怎么走

1. 用户给出一段文字、一个文件，或一个网页地址。
2. Agent 用工具读取内容。网页会先抓取，再转成 Markdown。
3. `Translate` 一次交一段，源文不超过 300 字。循环停住，等人审。
4. 接受或修改后写下一段。拒绝则重译这一段。
5. 审核结果抽成记忆。终端写在 `memory.json`，网页按用户存在数据库里。

译文只从 `Translate` 出来。`Write` 用来记笔记或保存转换后的文档。

可用工具：`LS`、`Read`、`Write`、`Translate`、`WebFetch`、`webDocTransfer`、`convertHtmlToMarkdown`。

翻译要求可以放在 `.skills/`。每个 skill 一个目录，里面要有 `SKILL.md`。

## 代码在哪

```
src/agent/          一步循环。用已有 messages 就能恢复
src/application/    Ink 界面。循环停在用户输入或待审核
src/tools/          读文件、写文件、抓网页、逐段翻译
src/memory/         从审核结果抽取记忆
src/prompts/        工作流、记忆、压缩
src/skills/         发现并加载 .skills
web/                Next.js。部署目标是 Cloudflare
```

## 检查

```bash
npm test
npm run typecheck
```

`npm run build` 构建网页。

协作约定见 [路线图](docs/roadmap.md) 和 [迭代方式](docs/workflow.md)。进度以 GitHub milestone 和 issue 为准。
