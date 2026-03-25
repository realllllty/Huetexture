# HueTexture 开发计划

> 输入一张照片 → 提取配色 → 处理图片(tint/saturate/grain) → 平铺背景 → 向子组件传递配色(CSS变量)

## 技术选型

- **框架**: Svelte 5 → 编译为 Web Component (`<hue-texture>`)
- **构建**: Vite lib 模式输出
- **颜色提取**: node-vibrant (vibrant.js)
- **图片处理**: Canvas 像素级操作
- **色彩空间**: oklch（与博客 shadcn 体系一致）
- **背景平铺**: 先 `background-repeat: repeat`，后续可加无缝纹理
- **配色传递**: CSS 自定义属性注入，直接对接 shadcn 变量体系

## 核心算法：oklch 映射策略

从照片提取 6 色（vibrant.js），转为 oklch 后：
- **L（亮度）**: 保留博客原始变量的 L 值，不动。这是 light/dark 模式的核心差异
- **H（色相）**: 替换为提取色的 H 值
- **C（色度）**: 替换为提取色的 C 值，但按变量角色 clamp：
  - `--background` / `--card`: C 极小 (0.01~0.02)
  - `--border` / `--muted`: C 小 (0.02~0.04)
  - `--foreground` / `*-foreground`: C 很小 (0.02~0.04)，保证可读性
  - `--muted-foreground`: C 中等偏小 (0.03~0.06)
  - `--secondary`: C 中等
  - `--primary` / `--accent`: C 较大（直接用提取值 0.1~0.2）

## 颜色映射表

| vibrant.js 输出 | → CSS 变量 | 说明 |
|---|---|---|
| Vibrant | `--primary` | 最鲜艳色做主色 |
| LightVibrant | `--accent` | 亮鲜艳色做点缀 |
| DarkVibrant | `--secondary` | 暗鲜艳色做辅助 |
| Muted | `--muted` | 柔和色做柔和背景 |
| LightMuted | `--background` / `--card` | 浅柔和色做页面背景 |
| DarkMuted | `--border` | 暗柔和色做边框 |
| 自动计算 | `--foreground` / `*-foreground` | 根据背景亮度计算对比色 |

## 组件 Props 设计

| prop | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `src` | string | 必填 | 照片 URL |
| `tint` | number | 0.3 | 色调叠加强度 0~1 |
| `saturate` | number | 0.8 | 饱和度 0~2 |
| `grain` | number | 0.15 | 噪点强度 0~1 |
| `overlay` | string | 'none' | 遮罩类型: none / gradient / uniform / blur |
| `overlay-opacity` | number | auto | 遮罩透明度（auto 时 light:0.3~0.5, dark:0.65~0.85）|
| `tile-size` | number | 256 | 平铺单元尺寸 px |

## 任务清单

### 1. 项目初始化
- [x] Svelte + Vite + TypeScript 骨架（已完成）
- [ ] 安装 node-vibrant 依赖

### 2. 色彩工具模块 (`src/lib/color.ts`)
- [ ] RGB → oklch 转换函数
- [ ] oklch → CSS 字符串函数
- [ ] oklch 通道操作：替换 H/C 保留 L
- [ ] C 值 clamp 工具（按角色分层）

### 3. 颜色提取模块 (`src/lib/extract.ts`)
- [ ] vibrant.js 封装，输入图片 → 输出 6 色 oklch 对象
- [ ] 错误处理（图片加载失败、跨域等）

### 4. 配色映射模块 (`src/lib/palette.ts`)
- [ ] 6 色 → shadcn CSS 变量映射逻辑
- [ ] 读取博客原始 L 值作为基准
- [ ] 生成 light + dark 两套 CSS 变量值
- [ ] foreground 自动计算（WCAG 对比度）

### 5. Canvas 图片处理模块 (`src/lib/canvas.ts`)
- [ ] 加载图片到 Canvas
- [ ] tint 效果：像素级色调叠加
- [ ] saturate 效果：像素级饱和度调整
- [ ] grain 效果：像素级噪点叠加
- [ ] 输出处理后的 DataURL 或 Blob

### 6. 文字保护模块 (`src/lib/protect.ts`)
- [ ] WCAG 相对亮度计算
- [ ] 自动黑/白文字判定（阈值 0.18）
- [ ] 遮罩层 CSS 生成（gradient / uniform / blur）
- [ ] dark/light 模式下遮罩透明度自动调整

### 7. HueTexture 主组件 (`src/lib/HueTexture.svelte`)
- [ ] 接收 props（src, tint, saturate, grain, overlay 等）
- [ ] 调用提取 → 映射 → 处理流水线
- [ ] 平铺背景渲染（background-repeat: repeat）
- [ ] CSS 变量注入（style.setProperty）
- [ ] 遮罩层渲染
- [ ] `<slot>` 子内容

### 8. Web Component 编译
- [ ] svelte.config.js 配置 `customElement: true`
- [ ] vite.config.ts 配置 lib 模式输出
- [ ] 导出 `<hue-texture>` 自定义元素
- [ ] 打包测试

### 9. Demo 页面 (`src/App.svelte`)
- [ ] 可选择/上传不同照片
- [ ] 实时调节 tint / saturate / grain 滑块
- [ ] 切换 overlay 模式
- [ ] light/dark 模式切换
- [ ] 显示提取的配色板

### 10. 文档
- [ ] README: 安装、使用、Props 说明
- [ ] 在 Next.js 中集成的示例代码
