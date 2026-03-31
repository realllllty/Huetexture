<script lang="ts">
  import './app.css'

  /* ── Simulated vibrant.js presets (H, C values) ── */
  const presets: Record<string, { label: string; h: number; c: number }> = {
    none:   { label: '原始（无色相）', h: 0,   c: 0 },
    warm:   { label: '暖橙（日落照片）', h: 55,  c: 0.14 },
    cool:   { label: '冷蓝（海洋照片）', h: 240, c: 0.12 },
    forest: { label: '森林绿', h: 150, c: 0.10 },
    rose:   { label: '玫瑰粉', h: 350, c: 0.13 },
  }

  /* ── State ── */
  let activePreset = $state('none')
  let isDark = $state(false)

  /* C-value scale per role (from our TODO plan) */
  const cScale: Record<string, number> = {
    background: 0.012,
    foreground: 0.025,
    card: 0.012,
    'card-foreground': 0.025,
    primary: 1.0,         /* full C */
    'primary-foreground': 0.02,
    secondary: 0.6,
    'secondary-foreground': 0.03,
    muted: 0.25,
    'muted-foreground': 0.04,
    accent: 0.9,
    'accent-foreground': 0.03,
    border: 0.15,
    input: 0.15,
    ring: 0.3,
    destructive: 0,       /* keep destructive as-is */
  }

  /* Original L values from blog CSS */
  const lightL: Record<string, number> = {
    background: 1, foreground: 0.145,
    card: 1, 'card-foreground': 0.145,
    primary: 0.205, 'primary-foreground': 0.985,
    secondary: 0.97, 'secondary-foreground': 0.205,
    muted: 0.97, 'muted-foreground': 0.556,
    accent: 0.97, 'accent-foreground': 0.205,
    border: 0.922, input: 0.922, ring: 0.708,
    destructive: 0.577,
  }
  const darkL: Record<string, number> = {
    background: 0.098, foreground: 0.985,
    card: 0.145, 'card-foreground': 0.985,
    primary: 0.922, 'primary-foreground': 0.098,
    secondary: 0.205, 'secondary-foreground': 0.985,
    muted: 0.205, 'muted-foreground': 0.708,
    accent: 0.205, 'accent-foreground': 0.985,
    border: 0.205, input: 0.269, ring: 0.556,
    destructive: 0.704,
  }

  function applyPalette(presetKey: string) {
    activePreset = presetKey
    const p = presets[presetKey]
    const lMap = isDark ? darkL : lightL
    const root = document.documentElement

    for (const [role, baseL] of Object.entries(lMap)) {
      const scale = cScale[role] ?? 0
      if (role === 'destructive') continue
      const c = p.c * scale
      const h = p.c === 0 ? 0 : p.h
      root.style.setProperty(`--${role}`, `oklch(${baseL} ${c.toFixed(4)} ${h})`)
    }
  }

  function toggleDark() {
    isDark = !isDark
    document.documentElement.classList.toggle('dark', isDark)
    applyPalette(activePreset)
  }
</script>

<!-- ============================================================
     CONTROL PANEL — Simulated HueTexture color switcher
     ============================================================ -->
<div class="control-panel">
  <h3>🎨 HueTexture 模拟控制台</h3>
  <p class="subtitle">假装组件已写好，切换配色预设看效果</p>

  <div class="preset-row">
    {#each Object.entries(presets) as [key, p]}
      <button
        class="preset-btn"
        class:active={activePreset === key}
        onclick={() => applyPalette(key)}
      >
        {#if key !== 'none'}
          <span class="swatch" style="background: oklch(0.65 {p.c} {p.h})"></span>
        {/if}
        {p.label}
      </button>
    {/each}
  </div>

  <button class="dark-toggle" onclick={toggleDark}>
    {isDark ? '☀️ 切换 Light' : '🌙 切换 Dark'}
  </button>
</div>

<!-- ============================================================
     MOCK ARTICLE PAGE — Mirrors blog structure
     ============================================================ -->
<div class="page-wrapper">

  <!-- ── Header (blog uses HARDCODED bg-[#E0DFD9]) ── -->
  <header class="mock-header hardcoded-bg">
    <div class="header-inner">
      <span class="logo">📝 Blog</span>
      <nav class="header-nav">
        <a href="#" class="nav-link hardcoded-text">Blog</a>
        <a href="#" class="nav-link hardcoded-text-muted">Gallery</a>
        <a href="#" class="nav-link hardcoded-text-muted">About</a>
      </nav>
      <span class="tag tag-hardcoded">❌ 硬编码</span>
    </div>
  </header>

  <!-- ── Main Layout (blog uses HARDCODED bg) ── -->
  <div class="blog-layout hardcoded-bg">
    <main class="article-main">

      <!-- ── Article Card (neumorphic, HARDCODED bg + shadow) ── -->
      <div class="article-card hardcoded-bg">
        <span class="tag tag-hardcoded">❌ 卡片背景硬编码</span>

        <!-- Article Header -->
        <div class="article-header">
          <h1 class="article-title">深入理解 Web Components</h1>
          <div class="article-meta" style="color: var(--muted-foreground);">
            📅 2025年3月25日 &nbsp;·&nbsp; 🕐 8 min read &nbsp;·&nbsp;
            <span class="badge-css-var">Article</span>
            <span class="tag tag-css-var">✅ muted-foreground</span>
          </div>
        </div>

        <!-- Article Content (prose area — mostly CSS variables!) -->
        <article class="article-content">

          <h2>什么是 Web Components？</h2>
          <p>
            Web Components 是一组浏览器原生 API，包括
            <code class="inline-code">Custom Elements</code>、
            <code class="inline-code">Shadow DOM</code> 和
            <code class="inline-code">HTML Templates</code>。
          </p>
          <span class="tag tag-css-var">✅ inline code 用 primary</span>

          <blockquote class="bq">
            Web Components 让你可以创建可复用的自定义元素，
            将功能封装在你的代码之外。
          </blockquote>
          <span class="tag tag-css-var">✅ blockquote 用 primary + muted</span>

          <h3>示例代码</h3>
          <div class="code-block">
            <div class="code-header">
              <span>javascript</span>
            </div>
            <pre><code>class HueTexture extends HTMLElement &#123;
  connectedCallback() &#123;
    this.style.background = 'var(--background)';
  &#125;
&#125;</code></pre>
          </div>
          <span class="tag tag-css-var">✅ code block 用 muted + border</span>

          <p>
            更多信息请参考
            <a href="#" class="prose-link">MDN 文档</a> 和
            <a href="#" class="prose-link">Svelte 官方教程</a>。
          </p>
          <span class="tag tag-css-var">✅ 链接用 primary</span>

          <h2>按钮示例</h2>
          <div class="button-row">
            <button class="btn-primary">Primary 按钮</button>
            <button class="btn-secondary">Secondary 按钮</button>
            <button class="btn-outline">Outline 按钮</button>
            <button class="btn-ghost">Ghost 按钮</button>
          </div>
          <span class="tag tag-css-var">✅ 按钮全部走 CSS 变量</span>

          <!-- Footer of article -->
          <div class="article-footer">
            <span style="color: var(--muted-foreground);">Thanks for reading!</span>
            <button class="btn-outline">📤 Share Article</button>
          </div>
        </article>
      </div>
    </main>

    <!-- ── Sidebar TOC (ForestBookmark — HARDCODED colors) ── -->
    <aside class="sidebar">
      <div class="toc-card hardcoded-bg">
        <span class="tag tag-hardcoded">❌ TOC 硬编码</span>
        <div class="toc-item active">
          <span class="toc-dot big"></span>
          <span class="hardcoded-text">什么是 Web Components？</span>
        </div>
        <div class="toc-item">
          <span class="toc-dot medium"></span>
          <span class="hardcoded-text-muted">示例代码</span>
        </div>
        <div class="toc-item">
          <span class="toc-dot big"></span>
          <span class="hardcoded-text-muted">按钮示例</span>
        </div>
      </div>
    </aside>
  </div>

  <!-- ── Progress Bar (uses --primary via CSS var) ── -->
  <div class="progress-bar"></div>
</div>

<!-- ============================================================
     LEGEND
     ============================================================ -->
<div class="legend">
  <h3>图例说明</h3>
  <div class="legend-row">
    <span class="tag tag-css-var">✅ CSS 变量</span>
    <span>这些元素使用 CSS 自定义属性，HueTexture 切换配色后<strong>会变化</strong></span>
  </div>
  <div class="legend-row">
    <span class="tag tag-hardcoded">❌ 硬编码</span>
    <span>这些元素使用硬编码 hex 颜色，HueTexture <strong>无法影响</strong>，需要先重构博客代码</span>
  </div>
</div>

<style>
  /* ── Control Panel ── */
  .control-panel {
    position: sticky;
    top: 0;
    z-index: 100;
    background: var(--card);
    border-bottom: 2px solid var(--border);
    padding: 16px 24px;
    text-align: center;
  }
  .control-panel h3 { margin-bottom: 4px; color: var(--foreground); }
  .subtitle { font-size: 13px; color: var(--muted-foreground); margin-bottom: 12px; }

  .preset-row { display: flex; gap: 8px; justify-content: center; flex-wrap: wrap; margin-bottom: 12px; }
  .preset-btn {
    display: flex; align-items: center; gap: 6px;
    padding: 6px 14px; border-radius: 8px; border: 1px solid var(--border);
    background: var(--background); color: var(--foreground);
    cursor: pointer; font-size: 13px; transition: all 0.2s;
  }
  .preset-btn:hover { border-color: var(--ring); }
  .preset-btn.active { border-color: var(--primary); background: var(--accent); font-weight: 600; }
  .swatch { width: 14px; height: 14px; border-radius: 50%; display: inline-block; }

  .dark-toggle {
    padding: 6px 16px; border-radius: 8px; border: 1px solid var(--border);
    background: var(--secondary); color: var(--secondary-foreground);
    cursor: pointer; font-size: 13px;
  }

  /* ── Page Wrapper ── */
  .page-wrapper { max-width: 1400px; margin: 0 auto; padding: 24px; }

  /* ── HARDCODED elements (simulating blog's actual behavior) ── */
  .hardcoded-bg {
    background: #E0DFD9;
    transition: background 0.3s;
  }
  :global(.dark) .hardcoded-bg {
    background: #1A1C1A;
  }
  .hardcoded-text { color: #3A3834; }
  :global(.dark) .hardcoded-text { color: #E3E1D9; }
  .hardcoded-text-muted { color: #8F918C; }
  :global(.dark) .hardcoded-text-muted { color: #666666; }

  /* ── Header ── */
  .mock-header {
    border-radius: 12px; margin-bottom: 16px; position: relative;
    box-shadow: -4px -4px 10px rgba(255,255,255,0.8), 4px 4px 10px rgba(0,0,0,0.1);
  }
  :global(.dark) .mock-header {
    box-shadow: -4px -4px 10px rgba(255,255,255,0.05), 4px 4px 10px rgba(0,0,0,0.5);
  }
  .header-inner { display: flex; align-items: center; justify-content: space-between; padding: 12px 24px; }
  .logo { font-size: 18px; font-weight: 700; color: var(--foreground); }
  .header-nav { display: flex; gap: 24px; }
  .nav-link { text-decoration: none; font-size: 14px; font-weight: 500; }

  /* ── Blog Layout ── */
  .blog-layout { display: flex; gap: 24px; border-radius: 12px; padding: 24px; }

  /* ── Article Card (neumorphic hardcoded) ── */
  .article-main { flex: 1; min-width: 0; }
  .article-card {
    border-radius: 24px; padding: 32px 48px; position: relative;
    box-shadow: -4px -4px 10px rgba(255,255,255,0.8), 4px 4px 10px rgba(0,0,0,0.1);
  }
  :global(.dark) .article-card {
    box-shadow: -4px -4px 10px rgba(255,255,255,0.05), 4px 4px 10px rgba(0,0,0,0.5);
  }

  .article-header { margin-bottom: 24px; padding-bottom: 16px; border-bottom: 1px solid var(--border); }
  .article-title { font-size: 2.2em; font-weight: 800; color: var(--foreground); margin-bottom: 12px; letter-spacing: -0.5px; }
  .article-meta { font-size: 13px; display: flex; align-items: center; gap: 4px; flex-wrap: wrap; }

  /* ── Article Content (CSS-variable powered) ── */
  .article-content { color: var(--foreground); }
  .article-content h2 { font-size: 1.5em; font-weight: 700; color: var(--foreground); margin: 28px 0 12px; }
  .article-content h3 { font-size: 1.2em; font-weight: 700; color: var(--foreground); margin: 20px 0 8px; }
  .article-content p { margin: 8px 0; line-height: 1.7; }

  .inline-code {
    background: color-mix(in oklch, var(--primary) 10%, transparent);
    color: var(--primary);
    padding: 2px 6px; border-radius: 4px; font-size: 0.9em;
    font-family: ui-monospace, Consolas, monospace;
  }

  .bq {
    border-left: 4px solid color-mix(in oklch, var(--primary) 50%, transparent);
    padding: 8px 16px; margin: 16px 0;
    color: var(--muted-foreground);
    background: color-mix(in oklch, var(--muted) 20%, transparent);
    border-radius: 0 8px 8px 0; font-style: italic;
  }

  .code-block {
    border: 1px solid color-mix(in oklch, var(--border) 50%, transparent);
    border-radius: 8px; overflow: hidden; margin: 16px 0;
    box-shadow: 0 1px 3px rgba(0,0,0,0.05);
  }
  .code-header {
    padding: 8px 16px; font-size: 12px;
    background: color-mix(in oklch, var(--muted) 50%, transparent);
    color: var(--muted-foreground);
    border-bottom: 1px solid color-mix(in oklch, var(--border) 50%, transparent);
    font-family: ui-monospace, Consolas, monospace;
  }
  .code-block pre {
    padding: 16px; margin: 0; overflow-x: auto;
    background: color-mix(in oklch, var(--muted) 20%, transparent);
  }
  .code-block code {
    font-family: ui-monospace, Consolas, monospace;
    font-size: 14px; color: var(--foreground); line-height: 1.5;
  }

  .prose-link {
    color: var(--primary); text-decoration: none;
  }
  .prose-link:hover { text-decoration: underline; }

  /* ── Buttons ── */
  .button-row { display: flex; gap: 8px; flex-wrap: wrap; margin: 12px 0; }
  .btn-primary {
    padding: 8px 16px; border-radius: 6px; border: none; cursor: pointer;
    background: var(--primary); color: var(--primary-foreground);
    font-size: 14px; font-weight: 500;
  }
  .btn-secondary {
    padding: 8px 16px; border-radius: 6px; border: none; cursor: pointer;
    background: var(--secondary); color: var(--secondary-foreground);
    font-size: 14px; font-weight: 500;
  }
  .btn-outline {
    padding: 8px 16px; border-radius: 6px; cursor: pointer;
    background: var(--background); color: var(--foreground);
    border: 1px solid var(--border); font-size: 14px; font-weight: 500;
  }
  .btn-ghost {
    padding: 8px 16px; border-radius: 6px; border: none; cursor: pointer;
    background: transparent; color: var(--foreground); font-size: 14px; font-weight: 500;
  }
  .btn-ghost:hover { background: var(--accent); color: var(--accent-foreground); }

  .badge-css-var {
    display: inline-block; padding: 1px 8px; border-radius: 6px; font-size: 12px;
    border: 1px solid var(--border); color: var(--foreground);
  }

  .article-footer {
    margin-top: 32px; padding-top: 16px;
    border-top: 1px solid color-mix(in oklch, var(--border) 10%, transparent);
    display: flex; justify-content: space-between; align-items: center;
  }

  /* ── Sidebar TOC ── */
  .sidebar { width: 280px; flex-shrink: 0; }
  .toc-card {
    position: sticky; top: 80px; border-radius: 20px; padding: 24px; position: relative;
    box-shadow: -4px -4px 10px rgba(255,255,255,0.8), 4px 4px 10px rgba(0,0,0,0.1);
  }
  :global(.dark) .toc-card {
    box-shadow: -4px -4px 10px rgba(255,255,255,0.05), 4px 4px 10px rgba(0,0,0,0.5);
  }
  .toc-item { display: flex; align-items: center; gap: 12px; padding: 6px 0; cursor: pointer; }
  .toc-dot { border-radius: 50%; background: #8F918C; }
  :global(.dark) .toc-dot { background: #666666; }
  .toc-dot.big { width: 10px; height: 10px; }
  .toc-dot.medium { width: 6px; height: 6px; margin-left: 4px; opacity: 0.7; }
  .toc-item.active .toc-dot { background: #1A1C1A; }
  :global(.dark) .toc-item.active .toc-dot { background: #FFFFFF; }
  .toc-item span:last-child { font-size: 14px; font-weight: 500; }
  .toc-item.active span:last-child { font-weight: 600; }

  /* ── Progress Bar ── */
  .progress-bar {
    position: fixed; top: 0; left: 0; height: 3px; width: 35%;
    background: var(--primary); z-index: 200;
  }

  /* ── Tags ── */
  .tag {
    display: inline-block; padding: 2px 8px; border-radius: 4px;
    font-size: 11px; font-weight: 600; margin: 4px 2px; white-space: nowrap;
  }
  .tag-css-var { background: #d1fae5; color: #065f46; }
  :global(.dark) .tag-css-var { background: #064e3b; color: #6ee7b7; }
  .tag-hardcoded { background: #fee2e2; color: #991b1b; }
  :global(.dark) .tag-hardcoded { background: #7f1d1d; color: #fca5a5; }

  /* ── Legend ── */
  .legend {
    max-width: 1400px; margin: 32px auto; padding: 24px;
    background: var(--card); border: 1px solid var(--border); border-radius: 12px;
  }
  .legend h3 { color: var(--foreground); margin-bottom: 12px; }
  .legend-row { display: flex; align-items: center; gap: 12px; margin-bottom: 8px; font-size: 14px; color: var(--foreground); }

  /* ── Responsive ── */
  @media (max-width: 768px) {
    .blog-layout { flex-direction: column; }
    .sidebar { width: 100%; }
    .article-card { padding: 24px; }
  }
</style>
