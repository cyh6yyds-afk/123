# 跨境牙科咨询网站 - 完整代码包

## 📦 包含内容

本压缩包包含完整的跨境牙科咨询网站代码，包括前端和后端。

### 项目结构

```
dental-website-complete/
├── src/                          # 源代码目录
│   ├── app/                      # Next.js App Router
│   │   ├── api/                  # API 路由（后端）
│   │   │   ├── admin/            # 管理员 API
│   │   │   │   └── testimonials/ # 评价管理 API
│   │   │   ├── testimonials/     # 公开评价 API
│   │   │   ├── visits/          # 访问统计 API
│   │   │   └── upload/          # 文件上传 API
│   │   ├── admin/                # 后台管理页面
│   │   │   ├── login/            # 登录页面
│   │   │   └── testimonials/     # 评价管理
│   │   ├── layout.tsx            # 布局组件
│   │   └── page.tsx              # 首页
│   ├── components/               # 组件目录
│   │   ├── ui/                   # shadcn/ui 组件
│   │   ├── admin/                # 管理后台组件
│   │   ├── navbar.tsx            # 导航栏
│   │   ├── footer.tsx            # 页脚
│   │   ├── whatsapp-float.tsx    # 浮动WhatsApp按钮
│   │   ├── testimonials-modal.tsx # 评价弹窗
│   │   └── visit-tracker.tsx     # 访问追踪器
│   ├── storage/                  # 数据存储层
│   │   └── database/             # 数据库相关
│   │       ├── shared/           # 共享配置
│   │       └── testimonialManager.ts # 评价管理器
│   ├── hooks/                    # React Hooks
│   └── lib/                      # 工具库
├── public/                       # 静态资源
│   └── assets/                   # 图片资源
├── assets/                       # 源图片资源
├── package.json                   # 项目依赖
├── tsconfig.json                 # TypeScript 配置
├── next.config.ts                # Next.js 配置
├── .coze                         # Coze CLI 配置
└── scripts/                      # 脚本目录
```

## 🚀 快速开始

### 1. 解压文件

```bash
tar -xzf dental-website-complete.tar.gz
cd projects
```

### 2. 安装依赖

```bash
pnpm install
```

### 3. 配置环境变量

确保 PostgreSQL 数据库可用，数据库配置在以下文件中：
- `src/storage/database/shared/schema.ts` - 数据库表结构
- `src/storage/database/shared/relations.ts` - 数据库关系定义

### 4. 运行开发环境

```bash
# 使用 Coze CLI（推荐）
coze dev

# 或直接使用 pnpm
pnpm dev
```

网站将在 `http://localhost:5000` 启动。

### 5. 构建生产版本

```bash
pnpm build
```

### 6. 启动生产环境

```bash
pnpm start
```

## 📁 核心文件说明

### 前端核心文件

| 文件 | 说明 |
|------|------|
| `src/app/page.tsx` | 首页，包含所有主要板块 |
| `src/app/layout.tsx` | 全局布局 |
| `src/components/navbar.tsx` | 顶部导航栏 |
| `src/components/footer.tsx` | 底部页脚 |
| `src/components/whatsapp-float.tsx` | 浮动WhatsApp按钮 |
| `src/components/testimonials-modal.tsx` | 评价弹窗 |

### 后端核心文件

| 文件 | 说明 |
|------|------|
| `src/app/api/testimonials/route.ts` | 评价数据API（GET/POST） |
| `src/app/api/admin/testimonials/route.ts` | 管理员评价API |
| `src/app/api/admin/testimonials/[id]/route.ts` | 单个评价管理API |
| `src/app/api/upload/route.ts` | 文件上传API |
| `src/app/api/visits/route.ts` | 访问统计API |

### 数据库文件

| 文件 | 说明 |
|------|------|
| `src/storage/database/shared/schema.ts` | Drizzle ORM 表定义 |
| `src/storage/database/shared/relations.ts` | 表关系定义 |
| `src/storage/database/testimonialManager.ts` | 评价数据管理器 |

## 🎨 主要功能

### 前台功能

1. **首页横幅**
   - 大标题展示
   - WhatsApp在线咨询按钮（带呼吸动画）
   - 特性展示

2. **服务板块**
   - 三个服务卡片（带阴影效果）
   - 图片悬停缩放效果
   - 服务：口腔咨询与诊所推荐、跨境交通与陪同服务、粤语翻译与预约协助

3. **客户评价**
   - 自动滚动图片轮播
   - "更多评价"按钮（打开弹窗）
   - 分页显示（每页6条）

4. **关于我们**
   - 服务介绍
   - 价格优势说明

5. **联系板块**
   - 三个联系卡片（带阴影效果）
   - 电话咨询
   - WhatsApp在线咨询
   - 在线咨询

6. **浮动WhatsApp按钮**
   - 固定在右侧中间
   - 带动画效果
   - 包含提示文字

### 后台管理功能

1. **登录页面**
   - 简单的用户名密码验证
   - 本地存储登录状态

2. **评价管理**
   - 查看所有评价列表
   - 添加新评价
   - 编辑评价内容
   - 上传/更换评价图片
   - 删除评价
   - 设置发布日期
   - 启用/禁用评价

## 🔧 技术栈

### 前端

- **框架**: Next.js 16 (App Router)
- **语言**: TypeScript 5
- **UI库**: shadcn/ui (基于 Radix UI)
- **样式**: Tailwind CSS 4
- **图标**: Lucide React

### 后端

- **运行时**: Next.js API Routes
- **数据库**: PostgreSQL
- **ORM**: Drizzle ORM
- **文件上传**: 本地存储

## 📦 主要依赖

```json
{
  "dependencies": {
    "next": "^16.0.0",
    "react": "^19.0.0",
    "typescript": "^5.0.0",
    "drizzle-orm": "^0.33.0",
    "@neondatabase/serverless": "^0.9.0",
    "lucide-react": "^0.454.0",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "tailwind-merge": "^2.5.5"
  }
}
```

## 🗄️ 数据库表结构

### testimonials 表

```typescript
{
  id: string,              // UUID
  customerName: string,    // 客户姓名
  content: string,        // 评价内容
  imageUrl: string,        // 客户照片URL
  treatmentType: string,   // 治疗类型
  order: number,          // 排序顺序
  isActive: boolean,       // 是否启用
  publishedAt: Date,      // 发布日期
  createdAt: Date,        // 创建时间
  updatedAt: Date,        // 更新时间
}
```

## 🎯 API 端点

### 公开 API

- `GET /api/testimonials` - 获取所有启用的评价
- `POST /api/testimonials` - 创建新评价
- `GET /api/visits` - 获取访问统计
- `POST /api/upload` - 上传文件

### 管理员 API

- `GET /api/admin/testimonials` - 获取所有评价
- `POST /api/admin/testimonials` - 创建评价
- `PUT /api/admin/testimonials/[id]` - 更新评价
- `DELETE /api/admin/testimonials/[id]` - 删除评价

## 📝 注意事项

1. **数据库连接**: 需要配置有效的 PostgreSQL 数据库连接字符串
2. **文件存储**: 文件上传默认存储在 `public/uploads/` 目录
3. **环境变量**: 如有需要，可在项目根目录创建 `.env.local` 文件
4. **端口**: 默认使用 5000 端口
5. **包管理器**: 必须使用 `pnpm` 管理依赖

## 🐛 常见问题

### Q: 启动后页面空白？
A: 检查数据库连接是否正常，查看浏览器控制台错误信息

### Q: 图片不显示？
A: 确保 `public/assets/` 目录下有对应的图片文件

### Q: API 404 错误？
A: 检查 `src/app/api/` 目录下对应的路由文件是否存在

### Q: 样式异常？
A: 运行 `pnpm build` 检查构建错误

## 📄 许可证

本项目为跨境牙科咨询网站的完整源代码。

---

**创建日期**: 2026-01-27
**版本**: 1.0.0
