# parsec-tailwind-next-app

基于 **Next.js 16（Pages Router）+ TypeScript + Tailwind CSS v4** 的前端脚手架项目，内置多语言（i18n）、路由进度条、ESLint/Prettier 代码规范与 Git 提交校验。

## 技术栈

| 分类       | 技术                                                                  | 版本    |
| ---------- | --------------------------------------------------------------------- | ------- |
| 框架       | [Next.js](https://nextjs.org/)（Pages Router）                        | 16.5.0  |
| UI 库      | [React](https://react.dev/) / React DOM                               | 19.3.1  |
| 语言       | [TypeScript](https://www.typescriptlang.org/)                         | 6.0.x   |
| 样式       | [Tailwind CSS](https://tailwindcss.com/)（v4，PostCSS 插件）          | 4.3.x   |
| 国际化     | [next-intl](https://next-intl-docs.vercel.app/)                       | 4.16.x  |
| 进度条     | [NProgress](https://ricostacruz.com/nprogress/)                       | 0.2.x   |
| 代码检查   | [ESLint](https://eslint.org/)（Flat Config）                          | 10.16.x |
| 代码格式化 | [Prettier](https://prettier.io/) + tailwind 插件                      | 3.10.x  |
| Git 钩子   | [Husky](https://typicode.github.io/husky/) + lint-staged + commitlint | —       |
| 包管理器   | [pnpm](https://pnpm.io/)                                              | 10.x    |

## 环境要求

- **Node.js** ≥ 20（Next.js 16 要求，建议使用 LTS 版本）
- **pnpm** ≥ 10（项目使用 `pnpm-lock.yaml` 锁定依赖）

## 快速开始

```bash
# 1. 安装依赖
pnpm install

# 2. 配置环境变量（见下方“环境变量”章节）
cp .env.example .env   # 按需修改 .env 中的值

# 3. 启动开发服务器
pnpm dev
```

启动后访问 <http://localhost:3000> 查看页面。支持的语言路由为 `/en`、`/de`、`/zh`（默认 `en`）。

## 可用脚本

| 命令            | 说明                                             |
| --------------- | ------------------------------------------------ |
| `pnpm dev`      | 启动开发服务器（热更新）                         |
| `pnpm build`    | 生产环境构建（`output: standalone`）             |
| `pnpm start`    | 启动生产服务器（需先 `build`）                   |
| `pnpm lint`     | 对 `src/` 执行 ESLint 检查并自动修复             |
| `pnpm prettier` | 使用 Prettier 格式化 `src/**/*`                  |
| `pnpm prepare`  | 安装 Husky Git 钩子（`pnpm install` 后自动执行） |

## 目录结构

```
parsec-tailwind-next-app/
├── public/                     # 静态资源（favicon、SVG 等，按根路径访问）
│   ├── favicon.ico
│   ├── next.svg
│   └── vercel.svg
├── src/
│   ├── components/
│   │   └── Commons/
│   │       ├── LocaleSwitcher/
│   │       │   └── index.tsx   # 语言切换下拉组件
│   │       └── index.ts        # 通用组件统一出口（barrel export）
│   ├── locales/
│   │   ├── en.json             # 英文文案
│   │   ├── de.json             # 德文文案
│   │   └── zh.json             # 中文文案
│   ├── pages/                  # Pages Router 路由目录（按文件路径生成路由）
│   │   ├── api/
│   │   │   └── hello.ts        # API 路由示例 → /api/hello
│   │   ├── about/
│   │   │   └── index.tsx       # 关于页 → /about
│   │   ├── _app.tsx            # 全局 App：Provider、NProgress、i18n 注入
│   │   ├── _document.tsx       # 自定义 HTML 文档结构
│   │   └── index.tsx           # 首页 → /
│   ├── styles/
│   │   └── globals.css         # 全局样式 + Tailwind v4 主题定义
│   └── types/
│       └── typings.d.ts        # 全局类型声明（IntlMessages）
├── .husky/                     # Git 钩子
│   ├── commit-msg              # 校验提交信息（commitlint）
│   └── pre-commit              # 校验暂存文件（lint-staged）
├── commitlint.config.js        # 提交信息规范
├── eslint.config.mjs           # ESLint 扁平配置（Flat Config）
├── .lintstagedrc.js            # lint-staged 任务定义
├── next.config.mjs             # Next.js 配置
├── postcss.config.mjs          # PostCSS 配置（@tailwindcss/postcss）
├── .prettierrc                 # Prettier 配置
├── .prettierignore             # Prettier 忽略清单
└── tsconfig.json               # TypeScript 配置
```

## 架构说明

### 路由（Pages Router）

项目采用 Next.js **Pages Router**，路由由 `src/pages/` 下的文件结构决定：

- `pages/index.tsx` → `/`
- `pages/about/index.tsx` → `/about`
- `pages/api/hello.ts` → `/api/hello`（API 路由）

新增页面时，在 `src/pages/` 下创建同名文件或目录即可。

### 国际化（next-intl + Next.js i18n 路由）

- 语言列表与默认语言在 `next.config.mjs` 的 `i18n` 字段中配置：

  ```js
  i18n: {
    locales: ['en', 'de', 'zh'],
    defaultLocale: 'en',
  }
  ```

- 各语言文案位于 `src/locales/{en,de,zh}.json`。页面通过 `getStaticProps` 按当前 `locale` 动态导入对应文案，并作为 `messages` 传给页面：

  ```ts
  export async function getStaticProps({ locale }: GetStaticPropsContext) {
    return {
      props: {
        messages: (await import(`@/locales/${locale}.json`)).default,
      },
    };
  }
  ```

- `src/pages/_app.tsx` 中通过 `NextIntlClientProvider` 注入 `messages`、`locale`、`timeZone` 及日期时间格式化配置。
- 页面/组件内使用 `useTranslations('<命名空间>')` 获取文案，例如 `useTranslations('Index')`。
- 语言切换由 `src/components/Commons/LocaleSwitcher` 实现（基于 `next/router` 的 `replace` + `useTransition`）。
- `src/types/typings.d.ts` 依据 `en.json` 结构定义了全局类型 `IntlMessages`，为文案 key 提供类型安全。

> **新增语言**：在 `next.config.mjs` 的 `locales` 中加入语言代码，并在 `src/locales/` 下新增对应 `<locale>.json` 即可。

### 样式（Tailwind CSS v4）

项目使用 **Tailwind CSS v4**，采用 CSS-first 配置方式，**无需** `tailwind.config.js`：

- 全局样式入口为 `src/styles/globals.css`，通过 `@import 'tailwindcss';` 引入。
- 主题变量通过 `@theme { ... }` 定义（如 `--color-nprogress`）。
- 基础样式通过 `@layer base` 与 `@apply` 组合工具类。
- 由 PostCSS 插件 `@tailwindcss/postcss` 完成编译（见 `postcss.config.mjs`）。

### 路径别名

`tsconfig.json` 配置了 `@/*` → `./src/*` 别名，导入时可写：

```ts
import { LocaleSwitcher } from '@/components/Commons';
```

### 运行时配置（next.config.mjs）

- `output: 'standalone'`：构建产出可直接部署的独立目录（便于容器化部署）。
- `poweredByHeader: false`：关闭 `X-Powered-By` 响应头。
- `productionBrowserSourceMaps: true`：生产环境生成浏览器 Source Map。
- `compiler.removeConsole`：生产构建移除 `console.*`（保留 `console.error`、`console.info`）。
- 通过 `env` 字段把服务端环境变量透传给客户端（详见下节）。

## 环境变量

项目通过 `next.config.mjs` 的 `env` 字段向客户端注入以下变量（均以 `NEXT_PUBLIC_` 前缀暴露给浏览器）：

| 变量                         | 说明                                               |
| ---------------------------- | -------------------------------------------------- |
| `NEXT_PUBLIC_ENV`            | 当前运行环境标识（如 `dev` / `prod`）              |
| `NEXT_PUBLIC_API_URL`        | 后端 API 基础地址（示例：`http://127.0.0.1:8080`） |
| `NEXT_PUBLIC_2GIS_API_KEY`   | 2GIS 地图服务 API Key                              |
| `NEXT_PUBLIC_STORAGE_PREFIX` | 静态资源/存储路径前缀                              |

本地开发时在项目根目录 `.env` 中按需填写即可。`.env*.local` 已被 `.gitignore` 忽略，请勿将真实密钥提交到仓库。

## 代码规范与提交约定

### ESLint

使用 **ESLint Flat Config**（`eslint.config.mjs`），集成 `@next/eslint-plugin-next`、`@typescript-eslint`、`eslint-plugin-react-hooks` 与 Prettier，并对浏览器/Node 全局变量做了声明。

```bash
pnpm lint
```

### Prettier

- 配置见 `.prettierrc`：单引号、尾逗号、`printWidth: 120`，并集成 `prettier-plugin-tailwindcss`（自动排序 class）。
- 忽略清单见 `.prettierignore`。

```bash
pnpm prettier
```

### Git 钩子（Husky）

- **pre-commit**：执行 `lint-staged`，仅对暂存文件做 ESLint 修复与 Prettier 格式化（规则见 `.lintstagedrc.js`）。
- **commit-msg**：执行 `commitlint`，校验提交信息是否符合约定。

### 提交信息规范（commitlint）

遵循 [Conventional Commits](https://www.conventionalcommits.org/)，允许的类型：

| 类型       | 含义                 |
| ---------- | -------------------- |
| `feat`     | 新功能               |
| `fix`      | 缺陷修复             |
| `enhance`  | 功能增强             |
| `chore`    | 构建/工具/依赖等杂项 |
| `test`     | 测试相关             |
| `doc`      | 文档相关             |
| `refactor` | 重构                 |
| `style`    | 代码格式调整         |
| `revert`   | 回滚                 |

格式示例：

```
feat: 新增语言切换组件
fix(i18n): 修复默认语言回退问题
```

> 标题长度上限为 120 字符。

## 构建与部署

```bash
pnpm build   # 产出 .next/standalone 独立构建目录
pnpm start   # 以生产模式启动
```

由于启用了 `output: 'standalone'`，可将 `.next/standalone` 与 `.next/static`、`public` 一起复制到目标服务器，用 `node server.js` 运行，适合 Docker 等容器化部署场景。
