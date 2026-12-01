# JavaScript 学习代码 (Monorepo)

这是一个使用 pnpm 管理的 JavaScript 学习代码 monorepo。所有代码都按照功能组织在 packages 目录下。

## 目录结构

### packages/

```
packages/
├── frontend/                 前端
│   ├── browser/              浏览器 API、Canvas、特效、编辑器等 HTML/JS 单页 demo
│   ├── css/                  布局、@layer、Less、gulp-scss
│   ├── webgl/                WebGL / Three.js
│   └── visualization/        图表
├── backend/                  后端
│   ├── node/                 Node 核心模块、HTTP、Unix domain socket
│   ├── databases/            Drizzle / Prisma
│   ├── redis/                Redis 缓存
│   └── trpc/                 tRPC 服务端
├── lang-features/            语言特性
│   ├── es6-plus/             ES6+ 语法与新特性
│   ├── typescript/           类型体操、RxJS、unbuild
│   └── babel/                Babel、tiny compiler
├── tooling/                  构建工具（每个都是一次完整实践）
│   ├── webpack/              webpack 插件/loader/parser + tapable
│   ├── esbuild/              插件与打包脚本
│   ├── rolldown/             rolldown 打包
│   └── radix/                Vite + React + Radix UI 起步模板
├── utilities/                通用模式
│   ├── design-patterns/      JavaScript / TS 设计模式
│   └── functional-programming/ 函数式编程
└── examples/                 练习
    ├── interview/            面试题
    └── practice/             其他练习
```

约定：每一层目录都直接存放内容，不再出现 `browser/browser`、`css/css` 这类同名嵌套。

## 使用说明

这个 monorepo 使用 pnpm workspaces 进行管理。

### 安装依赖
```bash
pnpm install
```

### 运行脚本
所有包支持以下通用脚本：
- `pnpm build` - 构建所有包
- `pnpm dev` - 开发模式
- `pnpm test` - 运行测试
- `pnpm lint` - 代码检查

也可以单独运行特定包的命令：
```bash
pnpm --filter @js-example/frontend dev
pnpm --filter @js-example/backend build
```

## 添加新包

如果要添加新功能，创建一个新的包：
```bash
mkdir packages/<new-package-name>
cd packages/<new-package-name>
npm init  # 或使用预设的 package.json 模板
```

## 优势

1. **统一的依赖管理** - 通过 pnpm workspace 共享依赖
2. **易于维护** - 按功能模块组织，职责清晰
3. **可扩展性** - 轻松添加新的功能模块
4. **独立的包** - 每个包都可以独立开发和测试
5. **一致的作者信息** - 所有包都归属于 DimplesY
