# Passenger 个人网站协作交接

本次练习分支为 `cloud-practice`，起点是 `Passenger-0522/passenger-personal-site` 的 `main` 提交 `ac421b1`。交接时只新增本文件。下文以该提交中的 Next.js 站点为准。

## 从哪里读代码

| 入口 | 作用 |
| --- | --- |
| `app/layout.tsx`、`app/globals.css` | 全局元数据、主题初始化、导航和页脚。样式使用 Tailwind CSS 3。 |
| `app/page.tsx`、`app/{about,projects,contact}/page.tsx` | 首页、关于、项目和联系页。联系表单只在浏览器里切换提交状态，尚未接入消息投递。 |
| `app/blogs/page.tsx` | 手记列表。在当前语言的标题和摘要内搜索，再与分类条件取交集。 |
| `app/blogs/[slug]/page.tsx`、同目录的 `ArticleView.tsx` | 构建时按文章 slug 生成详情页，文章顺序决定上一篇和下一篇。 |
| `lib/content.ts` | 个人简介、里程碑、项目和文章的中英文内容。基线有 6 个项目、6 篇手记。 |
| `components/` | `LanguageContext` 处理语言，`Navbar` 处理主题开关。`ChatWidget` 使用本地预设和关键词匹配。 |
| `next.config.ts`、`public/` | Next.js 15 App Router、React 19 和 TypeScript。静态导出到 `out/`，页面路径带尾斜杠，静态资源来自 `public/`。 |

## 在本地或云端启动

在练习分支的仓库根目录运行。使用 Node.js 22 和 npm，保留现有锁文件。启动和构建均无需部署凭据。

```sh
git status -sb
npm ci
npm run dev -- --hostname 127.0.0.1 --port 3000
```

打开 [首页](http://127.0.0.1:3000/) 和 [手记列表](http://127.0.0.1:3000/blogs/)。用 Ctrl+C 停止开发服务器，再构建并预览静态文件。预览命令需要 Python 3。

```sh
npm run build
python3 -m http.server 4173 --bind 127.0.0.1 --directory out
```

访问 [静态预览](http://127.0.0.1:4173/)。项目使用静态导出，预览请直接提供 `out/` 中的文件。检查结束后停止服务器。

## 已验证的进度与已知问题

- 基线在 Node.js 22.19.0、npm 10.9.3 的干净副本中完成了依赖安装和构建。开发服务器的首页、手记列表和一篇详情页均返回 HTTP 200。
- 静态预览中，首页、关于、项目、联系、手记列表和 6 篇详情页共 11 个页面均返回 HTTP 200。交互和视觉效果仍需单独验收。
- `app/layout.tsx` 未设置 `metadataBase`，导出 HTML 中的分享图地址指向 `localhost`。等站点负责人确认公开域名后再处理，不要猜测线上地址。

## 建议的云端练习（待开始）

在 `app/blogs/page.tsx` 给手记列表的空结果提示增加一个中英文“清除筛选 / Clear filters”按钮，沿用现有翻译和样式。点击后清空搜索词、选回全部分类，恢复完整列表。只改这个页面，不引入依赖。

1. 先选一个分类并输入无匹配的词，确认空结果时出现按钮，有结果时不显示。
2. 用键盘触发按钮，确认不刷新页面就能恢复 6 篇文章，并能再次筛选、打开详情。
3. 切换中英文复测，在窄屏检查按钮和文字没有溢出。运行 `npm run build` 和 `git diff --check`。
4. 交回文件清单、差异摘要、实测结果和未验证项，留给本地复核。不要合并到 `main` 或发布网站。

## 协作边界

- 从 `cloud-practice` 开始工作。若云端另建任务分支，回交时以 `cloud-practice` 为比较基线。不要重置、清理或覆盖其他工作区。
- 这是公开仓库。只暂存逐项复核过的文件，用 `git diff --cached --name-status`、`git diff --cached` 和 `git diff --cached --check` 检查内容。确认提交身份使用公开别名和隐私邮箱。
- 当前忽略规则只覆盖部分环境文件。不要加入凭据、环境配置、个人目录路径、原始笔记、客户资料、构建产物或缓存。不要把敏感信息写进日志或提交说明。
- 本次不运行部署脚本，不手动触发工作流。仓库中的 `.github/workflows/deploy.yml` 监听 `main` 推送和手动触发，部署步骤已注释。推送前另行核实托管平台是否会自动生成分支预览，取得明确确认后再推送。
