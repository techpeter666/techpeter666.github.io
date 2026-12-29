<!DOCTYPE html>
<html lang="zh-Hant" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PC 修復與進化誌 / Hardware Fleet Archive</title>

  <!-- Google Fonts: Noto Sans TC & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Noto+Sans+TC:wght@300;400;500;700&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            paper: '#F4F4F0',
            ink: '#1C1C1C',
            muted: '#5A5A56',
            line: '#D6D6D2',
            accent: '#D94E28',
            surface: '#ECECE6',
          },
          fontFamily: {
            sans: ['"Noto Sans TC"', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
        },
      },
    };
  </script>

  <style>
    /* 基礎紙張質感與排版微調 */
    body {
      background-color: #F4F4F0;
      color: #1C1C1C;
      font-family: 'Noto Sans TC', system-ui, -apple-system, sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* 平滑淡入轉場 */
    @keyframes fadeSlide {
      from {
        opacity: 0;
        transform: translateY(6px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .panel-enter {
      animation: fadeSlide 0.3s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* 手風琴平滑展開（使用 CSS Grid 技巧） */
    .accordion-content {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .accordion-item[data-open="true"] .accordion-content {
      grid-template-rows: 1fr;
    }

    .accordion-inner {
      overflow: hidden;
    }

    .accordion-icon {
      transition: transform 0.25s ease;
    }

    .accordion-item[data-open="true"] .accordion-icon {
      transform: rotate(45deg);
    }

    /* 時間軸底線按鈕 */
    .timeline-tab {
      position: relative;
      transition: color 0.2s ease;
    }

    .timeline-tab::after {
      content: '';
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      height: 2px;
      background-color: #D94E28;
      transform: scaleX(0);
      transform-origin: left center;
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .timeline-tab[aria-selected="true"]::after {
      transform: scaleX(1);
    }

    /* 預算堆疊長條圖互動 */
    .budget-seg {
      transition: opacity 0.2s ease;
    }

    .budget-seg.dimmed {
      opacity: 0.28;
    }

    /* 隱藏時間軸原生水平捲軸（保留滑動與程式捲動能力） */
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }

    /* 自訂捲軸（低調極簡） */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F4F4F0;
    }
    ::-webkit-scrollbar-thumb {
      background: #C4C4BE;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #9A9A94;
    }
  </style>
</head>
<body class="selection:bg-accent selection:text-white">

  <!-- 0. 頂部多主機切換導覽（Top Fleet Switcher） -->
  <header class="sticky top-0 z-40 bg-paper/95 backdrop-blur-sm border-b border-line">
    <div class="max-w-6xl mx-auto px-5 sm:px-8 h-14 flex items-center justify-between gap-4">
      <a href="#top" class="font-mono text-xs tracking-[0.12em] uppercase text-ink hover:text-accent transition-colors whitespace-nowrap">
        HARDWARE FLEET ARCHIVE
      </a>

      <!-- 機器切換按鈕 -->
      <nav aria-label="主機切換導覽" class="flex items-center gap-2 sm:gap-3" role="tablist">
        <button
          type="button"
          role="tab"
          aria-selected="true"
          data-machine="shibing"
          class="fleet-tab px-2.5 sm:px-3 py-1 font-mono text-[11px] sm:text-xs border border-ink bg-ink text-paper rounded-[2px] transition-colors cursor-pointer whitespace-nowrap"
        >
          01 / 石並
        </button>
        <button
          type="button"
          role="tab"
          aria-selected="false"
          data-machine="feihan"
          class="fleet-tab px-2.5 sm:px-3 py-1 font-mono text-[11px] sm:text-xs border border-line text-muted hover:text-ink hover:border-ink rounded-[2px] transition-colors cursor-pointer whitespace-nowrap"
        >
          02 / 飛漢
        </button>
        <button
          type="button"
          role="tab"
          aria-selected="false"
          data-machine="aipi"
          class="fleet-tab px-2.5 sm:px-3 py-1 font-mono text-[11px] sm:text-xs border border-line text-muted hover:text-ink hover:border-ink rounded-[2px] transition-colors cursor-pointer whitespace-nowrap"
        >
          03 / 唉皮
        </button>
        <button
          type="button"
          role="tab"
          aria-selected="false"
          data-machine="mieba"
          class="fleet-tab px-2.5 sm:px-3 py-1 font-mono text-[11px] sm:text-xs border border-line text-muted hover:text-ink hover:border-ink rounded-[2px] transition-colors cursor-pointer whitespace-nowrap"
        >
          04 / 滅霸
        </button>
        <button
          type="button"
          role="tab"
          aria-selected="false"
          data-machine="weishi"
          class="fleet-tab px-2.5 sm:px-3 py-1 font-mono text-[11px] sm:text-xs border border-line text-muted hover:text-ink hover:border-ink rounded-[2px] transition-colors cursor-pointer whitespace-nowrap"
        >
          05 / 微時
        </button>
      </nav>
    </div>
  </header>

  <main id="top" class="max-w-6xl mx-auto px-5 sm:px-8">

    <!-- 1. 總覽式大標題 + 當前主機 Hero 區 -->
    <section class="pt-12 sm:pt-16 md:pt-20 pb-10 sm:pb-14 border-b border-line">
      <!-- 全站大標題 -->
      <div class="pb-8 sm:pb-10 border-b border-line flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <p class="font-mono text-[11px] tracking-[0.14em] uppercase text-accent mb-2.5">
            HARDWARE FLEET ARCHIVE · MULTI-MACHINE LOG
          </p>
          <h1 class="text-3xl sm:text-5xl font-bold tracking-tight text-ink leading-tight">
            PC 修復與進化誌
          </h1>
        </div>
        <p class="text-sm text-muted max-w-sm leading-relaxed">
          多台老主機的維修、除錯與形態重塑紀錄。透過頂部標籤切換不同機體，檢視各自的演變歷程。
        </p>
      </div>

      <!-- 當前選擇的主機封面資訊 -->
      <div id="hero-machine-panel" class="pt-8 sm:pt-10 panel-enter">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-end">
          <div class="lg:col-span-8">
            <p id="hero-lineage" class="font-mono text-[11px] tracking-[0.12em] uppercase text-muted mb-3">
              ARCHIVE 01 · 海賊王 &gt; 海賊 &gt; 石並
            </p>
            <h2 id="hero-name" class="text-5xl sm:text-7xl font-bold tracking-tight text-ink leading-none">
              石並
            </h2>
            <p id="hero-sub" class="mt-3 sm:mt-4 text-base sm:text-lg text-muted font-normal tracking-tight">
              原：海賊王 <span class="text-line mx-1.5">/</span> 一台老主機的十四年進化誌
            </p>
          </div>
          <div class="lg:col-span-4 lg:pb-1">
            <p id="hero-desc" class="text-sm leading-relaxed text-muted">
              從 2012 年大學時期的戰友，歷經顯示卡燒毀、主機板更換、除錯與小型化重塑，最終蛻變為現代化文書影音機的完整紀錄。
            </p>
          </div>
        </div>

        <!-- 底部極簡數據欄 -->
        <div class="mt-10 sm:mt-12 pt-6 border-t border-line grid grid-cols-1 sm:grid-cols-3 gap-6">
          <div class="sm:border-r sm:border-line sm:pr-6">
            <p class="font-mono text-[11px] tracking-wider text-muted uppercase mb-1.5" id="hero-span-label">總跨度</p>
            <p id="hero-span-val" class="font-mono text-base sm:text-lg font-medium text-ink tabular-nums">2012 — 2026</p>
            <p id="hero-span-sub" class="text-xs text-muted mt-1">橫跨 14 年服役紀錄</p>
          </div>
          <div class="sm:border-r sm:border-line sm:pr-6">
            <p class="font-mono text-[11px] tracking-wider text-muted uppercase mb-1.5">總投入升級費</p>
            <p id="hero-cost-val" class="font-mono text-base sm:text-lg font-medium text-accent tabular-nums">NT$ 4,293</p>
            <p id="hero-cost-sub" class="font-mono text-[11px] text-muted mt-1 tabular-nums">1.0 $620 + 1.5 $1,699 + 2.0 $1,974</p>
          </div>
          <div>
            <p class="font-mono text-[11px] tracking-wider text-muted uppercase mb-1.5">關鍵蛻變</p>
            <p id="hero-shift-val" class="font-mono text-[13px] sm:text-sm font-medium text-ink leading-snug">
              i5-2400 → Xeon E3-1270 v2
            </p>
            <p id="hero-shift-sub" class="font-mono text-[11px] text-muted mt-1">1333 → 1600 MHz / 全塔 → 迷你 M-ATX</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. 互動式版本時間軸（核心互動區） -->
    <section id="timeline" class="py-12 sm:py-16 border-b border-line scroll-mt-14">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
        <div>
          <p class="font-mono text-[11px] tracking-[0.14em] uppercase text-muted mb-2">01 / EVOLUTION TIMELINE</p>
          <h3 class="text-2xl sm:text-3xl font-medium tracking-tight text-ink">進化時間軸</h3>
        </div>
        <p class="font-mono text-[11px] text-muted flex items-center gap-2">
          <span class="inline-block w-2 h-2 bg-accent"></span>
          <span>支援鍵盤 <kbd class="px-1.5 py-0.5 border border-line bg-surface text-ink rounded-[1px]">←</kbd> <kbd class="px-1.5 py-0.5 border border-line bg-surface text-ink rounded-[1px]">→</kbd> 鍵切換版本</span>
        </p>
      </div>

      <!-- 水平版本切換列（JS 動態生成，含左右雜誌感漸層遮罩） -->
      <div class="relative border-b border-line -mx-5 sm:mx-0">
        <div id="timeline-fade-left" class="pointer-events-none absolute inset-y-0 left-0 w-10 sm:w-14 bg-gradient-to-r from-paper via-paper/80 to-transparent z-10 opacity-0 transition-opacity duration-300"></div>
        <div id="timeline-tabs" role="tablist" aria-label="硬體升級版本" class="no-scrollbar flex overflow-x-auto overflow-y-hidden gap-6 sm:gap-10 pb-0 px-5 sm:px-0"></div>
        <div id="timeline-fade-right" class="pointer-events-none absolute inset-y-0 right-0 w-10 sm:w-14 bg-gradient-to-l from-paper via-paper/80 to-transparent z-10 opacity-0 transition-opacity duration-300"></div>
      </div>

      <!-- 動態渲染雙欄內容 -->
      <div id="timeline-panel" class="mt-8 sm:mt-10 grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 panel-enter">
        <!-- 左欄：硬體配置表 -->
        <div class="lg:col-span-7">
          <div class="flex items-center justify-between pb-3 border-b border-ink">
            <span class="font-mono text-xs uppercase tracking-wider text-ink">硬體規格清單</span>
            <div class="flex items-center gap-4 font-mono text-[11px] text-muted">
              <span class="flex items-center gap-1.5">
                <span class="inline-block w-1.5 h-3 bg-accent"></span>
                <span>此版更動／新增</span>
              </span>
              <span id="spec-count" class="tabular-nums">10 項</span>
            </div>
          </div>
          <div id="spec-list" class="divide-y divide-line border-b border-line"></div>
        </div>

        <!-- 右欄：版本升級手記 -->
        <div class="lg:col-span-5 flex flex-col justify-between">
          <div>
            <!-- 階段摘要條 -->
            <div class="border-t border-b border-line py-4 flex items-center justify-between gap-4 mb-7">
              <div>
                <p class="font-mono text-[11px] text-muted uppercase tracking-wider mb-1">更新日期</p>
                <p id="note-date" class="font-mono text-sm text-ink tabular-nums"></p>
              </div>
              <div class="text-right">
                <p class="font-mono text-[11px] text-muted uppercase tracking-wider mb-1">此階段總費用</p>
                <p id="note-cost" class="font-mono text-base sm:text-lg font-medium text-accent tabular-nums"></p>
              </div>
            </div>

            <h4 id="note-title" class="text-xl font-medium text-ink mb-5 tracking-tight"></h4>

            <div class="space-y-6 text-sm leading-[1.85] text-muted">
              <div>
                <h5 class="font-mono text-[11px] uppercase tracking-wider text-ink mb-2">升級背景與目標</h5>
                <p id="note-bg"></p>
              </div>
              <div>
                <h5 class="font-mono text-[11px] uppercase tracking-wider text-ink mb-2">施工紀錄與註記</h5>
                <p id="note-log"></p>
              </div>
            </div>
          </div>

          <!-- 底部前後切換快捷按鈕 -->
          <div class="mt-10 pt-5 border-t border-line flex items-center justify-between">
            <button id="prev-version-btn" type="button" class="font-mono text-xs text-muted hover:text-ink disabled:opacity-30 disabled:cursor-not-allowed transition-colors cursor-pointer">
              ← 上一版本
            </button>
            <span id="version-indicator" class="font-mono text-[11px] text-muted tabular-nums">01 / 04</span>
            <button id="next-version-btn" type="button" class="font-mono text-xs text-muted hover:text-ink disabled:opacity-30 disabled:cursor-not-allowed transition-colors cursor-pointer">
              下一版本 →
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. 施工筆記與除錯實錄（折疊面板 Accordion） -->
    <section id="notes" class="py-12 sm:py-16 border-b border-line scroll-mt-14">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12">
        <div class="lg:col-span-4">
          <p class="font-mono text-[11px] tracking-[0.14em] uppercase text-muted mb-2">02 / FIELD NOTES</p>
          <h3 class="text-2xl sm:text-3xl font-medium tracking-tight text-ink mb-4">施工實錄與<br class="hidden lg:inline" />除錯筆記</h3>
          <p id="notes-intro" class="text-sm leading-relaxed text-muted"></p>
        </div>

        <div id="accordion-container" class="lg:col-span-8 border-t border-ink"></div>
      </div>
    </section>

    <!-- 4. 新舊完全體對比表（Diff Matrix） -->
    <section id="diff" class="py-12 sm:py-16 border-b border-line scroll-mt-14">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
        <div>
          <p class="font-mono text-[11px] tracking-[0.14em] uppercase text-muted mb-2">03 / DIFF MATRIX</p>
          <h3 class="text-2xl sm:text-3xl font-medium tracking-tight text-ink">新舊完全體對比</h3>
        </div>

        <div class="inline-flex border border-line bg-surface p-0.5 rounded-[2px] self-start sm:self-auto" role="group" aria-label="對比篩選">
          <button
            id="filter-all"
            type="button"
            class="px-3 py-1.5 font-mono text-[11px] rounded-[1px] transition-colors cursor-pointer bg-ink text-paper"
          >
            顯示全部零件
          </button>
          <button
            id="filter-changed"
            type="button"
            class="px-3 py-1.5 font-mono text-[11px] rounded-[1px] transition-colors cursor-pointer text-muted hover:text-ink"
          >
            僅顯示已更換
          </button>
        </div>
      </div>

      <div class="overflow-x-auto -mx-5 px-5 sm:mx-0 sm:px-0">
        <table class="w-full min-w-[680px] border-collapse text-left">
          <thead>
            <tr class="border-t border-b border-ink font-mono text-[11px] uppercase tracking-wider text-muted">
              <th class="py-3 pr-4 font-medium w-[15%]">硬體項目</th>
              <th class="py-3 px-4 font-medium w-[28%]" id="diff-col-old">起點（0.0）</th>
              <th class="py-3 px-4 font-medium w-[28%]" id="diff-col-new">終點（2.0）</th>
              <th class="py-3 pl-4 font-medium w-[29%]">升級效益／備註</th>
            </tr>
          </thead>
          <tbody id="diff-tbody" class="divide-y divide-line border-b border-line text-sm"></tbody>
        </table>
      </div>
    </section>

    <!-- 5. 預算結構視覺化 -->
    <section id="budget" class="py-12 sm:py-16 scroll-mt-14">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
        <div>
          <p class="font-mono text-[11px] tracking-[0.14em] uppercase text-muted mb-2">04 / BUDGET BREAKDOWN</p>
          <h3 class="text-2xl sm:text-3xl font-medium tracking-tight text-ink">預算結構分析</h3>
        </div>
        <div class="sm:text-right">
          <p class="font-mono text-[11px] uppercase tracking-wider text-muted mb-0.5">總投入升級金額</p>
          <p id="budget-total" class="font-mono text-2xl sm:text-3xl font-medium text-ink tabular-nums"></p>
        </div>
      </div>

      <div class="flex items-center justify-between gap-4 mb-3 font-mono text-xs text-muted min-h-[1.25rem]">
        <span id="budget-hover-label">滑鼠移至下方色塊檢視各類別佔比</span>
        <span id="budget-hover-value" class="text-ink tabular-nums font-medium shrink-0"></span>
      </div>

      <!-- 水平堆疊長條圖 -->
      <div class="w-full h-11 sm:h-12 flex border border-ink bg-surface overflow-hidden mb-10" id="budget-bar"></div>

      <!-- 細項清單 -->
      <div id="budget-cards" class="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8"></div>

      <p id="budget-footnote" class="mt-8 font-mono text-[11px] text-muted leading-relaxed"></p>
    </section>
  </main>

  <!-- 6. 頁尾 -->
  <footer class="border-t border-line bg-paper">
    <div class="max-w-6xl mx-auto px-5 sm:px-8 py-6 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2 font-mono text-[11px] text-muted tracking-wider">
      <span>PC 修復與進化誌 · HARDWARE FLEET ARCHIVE</span>
      <span>01 SHIBING · 02 FEIHAN · 03 AIPI · 04 MIEBA · 05 WEISHI</span>
    </div>
  </footer>

  <!-- 多主機資料與互動腳本 -->
  <script>
    const FLEET_DATA = {
      shibing: {
        id: 'shibing',
        name: '石並',
        lineage: 'ARCHIVE 01 · 海賊王 > 海賊 > 石並',
        sub: '原：海賊王 / 一台老主機的十四年進化誌',
        desc: '從 2012 年大學時期的戰友，歷經顯示卡燒壞、主機板更換、除錯與小型化重塑，最終蛻變為現代化文書影音機的完整紀錄。',
        spanLabel: '總跨度',
        spanVal: '2012 — 2026',
        spanSub: '橫跨 14 年服役紀錄',
        costVal: 'NT$ 4,293',
        costSub: '1.0 $620 + 1.5 $1,699 + 2.0 $1,974',
        shiftVal: 'i5-2400 → Xeon E3-1270 v2',
        shiftSub: '1333 → 1600 MHz / 全塔 → 迷你 M-ATX',
        notesIntro: '老主機升級從來不是照著清單鎖螺絲就好。這裡收錄了三次讓人印象深刻的現場插曲：寄錯的驚喜、黑屏的羅生門，以及小機殼裡的空間魔術。',
        diffColOld: '2012 原始配置（海賊王）',
        diffColNew: '2026 石並完全體',
        versions: [
          {
            id: '0.0',
            shortLabel: '原始配置・海賊王',
            date: '約 2012',
            cost: 'NT$ 0（基準）',
            bg: '大學時期的戰友，中間經歷顯示卡燒壞、主機板更換，最終輾轉成為家人的日常用機。因無法確認最初原始配置，故以維修後的配置作為後續升級基準。',
            log: '系統與儲存空間皆仰賴 WD Blue HDD 1TB，記憶體為 Transcend DDR3 1333 4GB×2。機殼側板風扇當時紀錄為 25cm×1（1.0 版本實測紀錄為 20cm）。',
            specs: [
              { key: 'CPU', val: 'Intel i5-2400', status: 'base', price: '' },
              { key: '顯示卡', val: 'Intel HD Graphics 2000 (內顯)', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS B75M-PLUS', status: 'base', price: '' },
              { key: '記憶體', val: 'Transcend DDR3 1333 4GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: '同系統碟', status: 'base', price: '' },
              { key: '電供', val: 'Super Flower Zillion DB 650W', status: 'base', price: '' },
              { key: '散熱器', val: 'Intel CPU Cooler', status: 'base', price: '' },
              { key: '機殼', val: 'aibo Pirate', status: 'base', price: '' },
              { key: '風扇', val: '12cm×1(前)、25cm×1(側) ※1.0 紀錄為 20cm', status: 'base', price: '' },
            ],
          },
          {
            id: '1.0',
            shortLabel: '海賊',
            date: '升級階段 1.0',
            cost: 'NT$ 620',
            bg: '改善開機與執行速度，因此優先針對 SSD 與記憶體進行小預算整新，並規劃未來升級 Xeon E3-1230 v2 與 GT 1030 獨立顯示卡。',
            log: '加裝 SP A55 SATA SSD 256GB 作為系統碟，原 WD Blue 1TB 改為純儲存碟；記憶體升級為 Crucial DDR3 1600 8GB×2（受限 CPU 暫降頻 1333）；後方補上 Xigmatek 8cm 風扇強化排熱。',
            specs: [
              { key: 'CPU', val: 'Intel i5-2400', status: 'base', price: '' },
              { key: '顯示卡', val: 'Intel HD Graphics 2000 (內顯)', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS B75M-PLUS', status: 'base', price: '' },
              { key: '記憶體', val: 'Crucial DDR3 1600 8GB×2（降頻 1333）', status: 'upgraded', price: '$300' },
              { key: '系統碟', val: 'SP A55 SATA SSD 256GB', status: 'upgraded', price: '$260' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'Super Flower Zillion DB 650W', status: 'base', price: '' },
              { key: '散熱器', val: 'Intel CPU Cooler', status: 'base', price: '' },
              { key: '機殼', val: 'aibo Pirate', status: 'base', price: '' },
              { key: '風扇', val: '12cm×1(前)、20cm×1(側)、Xigmatek 8cm×1(後)', status: 'added', price: '$60' },
            ],
          },
          {
            id: '1.5',
            shortLabel: '核心躍升',
            date: '2026 / 04 / 02',
            cost: 'NT$ 1,699',
            bg: '執行核心躍升計畫，升級 4 核心 8 執行緒的伺服器級 Xeon 處理器，並補齊獨立顯示卡以獲得更好的顯示與影音解碼能力。',
            log: '賣家給錯成高一階的 E3-1270 v2，查證同為 LGA1155、4C8T、69W TDP 後無痛直上。裝機時遇無法亮機插曲，清潔接觸不良的美光記憶體後成功點亮，記憶體時脈順利升至 1600MHz。',
            specs: [
              { key: 'CPU', val: 'Intel Xeon E3-1270 v2', status: 'upgraded', price: '$499' },
              { key: '顯示卡', val: 'ASUS GT1030-2GD5 VGA FOR GS', status: 'upgraded', price: '$1,200' },
              { key: '主機板', val: 'ASUS B75M-PLUS', status: 'base', price: '' },
              { key: '記憶體', val: 'Crucial DDR3 1600 8GB×2（順利升至 1600MHz）', status: 'base', price: '' },
              { key: '系統碟', val: 'SP A55 SATA SSD 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'Super Flower Zillion DB 650W', status: 'base', price: '' },
              { key: '散熱器', val: 'Intel CPU Cooler', status: 'base', price: '' },
              { key: '機殼', val: 'aibo Pirate', status: 'base', price: '' },
              { key: '風扇', val: '12cm×1(前)、20cm×1(側)、Xigmatek 8cm×1(後)', status: 'base', price: '' },
            ],
          },
          {
            id: '2.0',
            shortLabel: '石並',
            date: '2026 / 04 / 16',
            cost: 'NT$ 1,974',
            bg: '正式更名為「石並」。進行小型化 M-ATX 機殼重塑與電源翻新，並補齊現代化 WiFi 與藍牙連線能力。',
            log: '換裝 aibo infotec MRS301 黑機殼、FSP T450 MIT 450W 電供與 JONSBO CR-1200 塔散。利用前方面板內側 SSD 後方的畸零空間藏線；豆狀散熱膏短測約 35–45°C。',
            specs: [
              { key: 'CPU', val: 'Intel Xeon E3-1270 v2', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS GT1030-2GD5 VGA FOR GS', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS B75M-PLUS', status: 'base', price: '' },
              { key: '記憶體', val: 'Crucial DDR3 1600 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'SP A55 SATA SSD 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP T450 MIT 450W', status: 'upgraded', price: '$1,090' },
              { key: '散熱器', val: 'JONSBO CR-1200', status: 'upgraded', price: '$285' },
              { key: '機殼', val: 'aibo infotec MRS301 黑', status: 'upgraded', price: '$599' },
              { key: '風扇', val: 'Xigmatek 8cm×1(後)', status: 'base', price: '' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'added', price: '未標價' },
            ],
          },
        ],
        episodes: [
          {
            code: 'EPISODE 01',
            title: '將錯就錯的驚喜（E3-1230 v2 變 E3-1270 v2）',
            body: [
              '原本下單鎖定的是 Intel Xeon E3-1230 v2，收到貨後發現賣家給錯成高一階的 E3-1270 v2。',
              '當下擔心腳位不合，查詢官網資料後發現兩者皆為 Ivy Bridge LGA1155 腳位、4 核心 8 執行緒、TDP 69W，規格幾乎一模一樣，僅差別在於時脈更高，無痛成功安裝上 ASUS B75M-PLUS。',
            ],
          },
          {
            code: 'EPISODE 02',
            title: '無法亮機的羅生門（排查 BIOS 與搬運震動導致記憶體接觸不良）',
            body: [
              '裝上新 CPU 與 ASUS GT 1030 後第一次亮機失敗，甚至換回原本的 i5-2400 仍無法開機。',
              '一度懷疑 BIOS 設定只偵測內顯，但馬上聯想到換回舊 CPU 也不亮，極可能是搬運主機時的震動導致接觸不良。拔除其中一條美光 8GB 記憶體後一次成功點亮，清潔後裝回兩條皆順利辨識。',
            ],
          },
          {
            code: 'EPISODE 03',
            title: '迷你機殼的空間魔術（MRS301 藏線與 CR-1200 彈性卡扣巧勁）',
            body: [
              'aibo infotec MRS301 內部空間較緊湊，最後決定將較重的 WD Blue 1TB 鎖在底部、輕巧的 SP A55 SSD 裝於前方面板內側，並利用面板內側後方剩餘的畸零空間藏線。',
              'JONSBO CR-1200 採用較粗鐵絲延伸的彈性卡扣而非螺絲固定，安裝時需掌握巧勁一瞬間壓扣到位。豆狀散熱膏短測溫度表現約 35–45°C。',
            ],
          },
        ],
        diff: [
          { item: 'CPU', oldVal: 'Intel i5-2400', newVal: 'Intel Xeon E3-1270 v2', note: '升級為 4 核心 8 執行緒，LGA1155 完全體', changed: true },
          { item: '顯示卡', oldVal: 'Intel HD Graphics 2000 (內顯)', newVal: 'ASUS GT1030-2GD5 VGA FOR GS', note: '獨立顯示與硬體解碼能力大幅提升', changed: true },
          { item: '主機板', oldVal: 'ASUS B75M-PLUS', newVal: 'ASUS B75M-PLUS', note: '沿用十四年長青基底', changed: false },
          { item: '記憶體', oldVal: 'Transcend DDR3 1333 4GB×2', newVal: 'Crucial DDR3 1600 8GB×2', note: '容量翻倍至 16GB，且隨 CPU 解鎖 1600MHz', changed: true },
          { item: '系統碟', oldVal: 'WD Blue HDD 1TB', newVal: 'SP A55 SATA SSD 256GB', note: '告別機械硬碟慢速開機，操作流暢度大增', changed: true },
          { item: '儲存碟', oldVal: '同系統碟', newVal: 'WD Blue HDD 1TB', note: '轉為純資料儲存碟，分工明確', changed: true },
          { item: '電供', oldVal: 'Super Flower Zillion DB 650W', newVal: 'FSP T450 MIT 450W', note: '換新降低老電源風險，功耗配置更合適', changed: true },
          { item: '散熱器', oldVal: 'Intel CPU Cooler', newVal: 'JONSBO CR-1200', note: '短測約 35–45°C，散熱餘裕充足', changed: true },
          { item: '機殼', oldVal: 'aibo Pirate', newVal: 'aibo infotec MRS301 黑', note: '全塔縮小為迷你 M-ATX，大幅節省空間', changed: true },
          { item: '風扇', oldVal: '12cm×1(前)、25cm×1(側)', newVal: 'Xigmatek 8cm×1(後)', note: '精簡為後方獨立排熱配置', changed: true },
          { item: '無線網卡', oldVal: '無', newVal: 'TP-Link Archer T3U Plus', note: '新增 WiFi 與藍牙，補齊現代連線能力', changed: true },
        ],
        budgetTotal: 'NT$ 4,293',
        budgetFootnote: '* 註：TP-Link Archer T3U Plus 無線網卡於原始紀錄中未標價，視為未計價／既有項目，未納入總金額計算。',
        budgetCategories: [
          {
            key: 'core',
            label: '核心與顯示',
            amount: 'NT$ 1,699',
            pct: 39.6,
            colorClass: 'bg-accent text-white',
            borderClass: 'border-accent',
            textAccent: 'text-accent',
            items: [
              { name: 'ASUS GT1030-2GD5', price: '$1,200' },
              { name: 'Xeon E3-1270 v2', price: '$499' },
            ],
          },
          {
            key: 'chassis',
            label: '電力與機殼',
            amount: 'NT$ 1,689',
            pct: 39.3,
            colorClass: 'bg-ink text-paper',
            borderClass: 'border-ink',
            textAccent: 'text-ink',
            items: [
              { name: 'FSP T450 MIT 450W', price: '$1,090' },
              { name: 'aibo MRS301 黑機殼', price: '$599' },
            ],
          },
          {
            key: 'cooling',
            label: '儲存 / 記憶體 / 散熱',
            amount: 'NT$ 905',
            pct: 21.1,
            colorClass: 'bg-[#7A7A72] text-paper',
            borderClass: 'border-[#7A7A72]',
            textAccent: 'text-muted',
            items: [
              { name: 'Crucial DDR3 8GB×2', price: '$300' },
              { name: 'JONSBO CR-1200 塔散', price: '$285' },
              { name: 'SP A55 SATA SSD 256GB', price: '$260' },
              { name: 'Xigmatek 8cm 後風扇', price: '$60' },
            ],
          },
        ],
      },

      feihan: {
        id: 'feihan',
        name: '飛漢',
        lineage: 'ARCHIVE 02 · 酷石 > 酷魂 > 飛漢',
        sub: '原：酷石／酷魂 / 酷碼魂復活與客廳遊戲機轉型誌',
        desc: '收集「酷飛」「石漢」汰換零件復活酷碼魂，歷經無痛升級與去 SATA 線化重塑，從客廳影音機 (HTPC) 蛻變為客廳遊戲機 (HTGPC)。',
        spanLabel: '記錄跨度',
        spanVal: '2026/3 — 2026/9',
        spanSub: '半年內完成四階段演進',
        costVal: 'NT$ 2,799',
        costSub: '1.0/1.5 無痛 $0 + 2.0 M.2 $2,799',
        shiftVal: 'i7-7700 + GTX 1060 → 5600G + GTX 1660 Ti',
        shiftSub: '定位轉型：HTPC → HTGPC（客廳遊戲機）',
        notesIntro: '這是一台依靠「家族零件流轉」不斷進化的主機。從老將電源與顯卡的實測驗證、窄背板小機殼的理線挑戰，到最後完全告別 SATA 線材的清爽快感。',
        diffColOld: '0.0 原始配置（酷石）',
        diffColNew: '2.0 HTGPC 完全體（飛漢）',
        versions: [
          {
            id: '0.0',
            shortLabel: '原始配置・酷石',
            date: '復活基準',
            cost: 'NT$ 0（流轉組裝）',
            bg: '收集「酷飛」「石漢」兩台電腦汰換下來的健康零組件重新組裝，讓「酷碼魂」得以復活，並定位為客廳的影音播放機（HTPC）。',
            log: '將 i7-7700、ASUS DUAL GTX 1060 6GB 與 Strix B250F Gaming 裝入 Mavoly 松聖石榴機殼，搭配 ADATA SU800 SSD 與 WD Blue 1TB HDD。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS DUAL GTX 1060 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS ROG Strix B250F Gaming', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 2400 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'ADATA SU800 Ultimate 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'Intel CPU Cooler', status: 'base', price: '' },
              { key: '無線網卡', val: 'Intel AX210 Wi-Fi 6E PCIe', status: 'base', price: '' },
              { key: '機殼', val: 'Mavoly 松聖石榴 USB3.0 黑', status: 'base', price: '' },
              { key: '風扇', val: 'Cooler Master 12cm×1(前)、Xigmatek 8cm×1(後)', status: 'base', price: '' },
            ],
          },
          {
            id: '1.0',
            shortLabel: '酷魂',
            date: '2026/3/4 — 3/10',
            cost: 'NT$ 0',
            bg: '家人開始在客廳遊玩 Steam 輕度遊戲，因此將石漢汰換的六核心 5600G + PRIME B450M-A 與酷飛的 DK353 機殼結合升級，讓「酷碼魂」進一步延續。',
            log: '確認電供型號為品質極佳的金牌老將 FSP AURUM V 550W，以及 SSD 為 LEVEN SATA JS-600 256GB。實測《零紅蝶》重製版試玩版 1080p 低畫質開啟 FSR 可順暢鎖定 60 FPS。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5600G', status: 'upgraded', price: '' },
              { key: '顯示卡', val: 'ASUS DUAL GTX 1060 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'upgraded', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 2400 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'LEVEN SATA JS-600 256GB', status: 'upgraded', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'Jonsbo CR-1400 EVO', status: 'upgraded', price: '' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'upgraded', price: '' },
              { key: '機殼', val: 'darkFlash DK353', status: 'upgraded', price: '' },
              { key: '風扇', val: 'DK353 12cm×3(前)、DK353 12cm×1(後)', status: 'upgraded', price: '' },
            ],
          },
          {
            id: '1.5',
            shortLabel: '飛漢',
            date: '2026/4/3 — 4/25',
            cost: 'NT$ 0',
            bg: '無痛接收「滅霸」汰換下來的 Kingston DDR4 3200 16GB×2，容量與時脈同步提升；同時為了更適合客廳擺放，將機殼改裝為體積較小的 CST130。',
            log: 'CST130 內部空間較小、背板理線區域較窄，整線過程較為棘手但仍順利轉移。汰換下來的 DK353 機殼則暫存閒置的 i7-7700 三件套與 650W 電供作為備用機。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5600G', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS DUAL GTX 1060 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2', status: 'upgraded', price: '' },
              { key: '系統碟', val: 'LEVEN SATA JS-600 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'Jonsbo CR-1400 EVO', status: 'base', price: '' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'base', price: '' },
              { key: '機殼', val: 'FSP CST130 Basic 黑', status: 'upgraded', price: '' },
              { key: '風扇', val: 'CST130 12cm×2(前)、CST130 12cm×1(後)', status: 'upgraded', price: '' },
            ],
          },
          {
            id: '2.0',
            shortLabel: 'HTGPC 完全體',
            date: '2026/9/8 — 9/17',
            cost: 'NT$ 2,799',
            bg: '強化客廳電競能力並補齊無線手把連線環境，正式從原本的 HTPC（影音機）轉型為家機般的 HTGPC（客廳遊戲機）。',
            log: '裝上 GTX 1660 Ti 6GB 並與「石並」對調 AX210 Wi-Fi 6E PCIe 網卡；購入二手 SK hynix M.2 Gen3 1TB（CrystalDiskInfo 確認 100% 健康度）搭配 Jonsbo M.2-6 散熱片，並徹底撤除 SATA 線材與傳統硬碟。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5600G', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'upgraded', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'SK hynix M.2 Gen3 1TB (OEM)', status: 'upgraded', price: '$2,799' },
              { key: '儲存碟', val: '已撤除（僅留 M.2）', status: 'upgraded', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'Jonsbo CR-1400 EVO', status: 'base', price: '' },
              { key: 'SSD 散熱片', val: 'Jonsbo M.2-6', status: 'added', price: '舊品沿用 / $0' },
              { key: '無線網卡', val: 'Intel AX210 Wi-Fi 6E PCIe', status: 'upgraded', price: '' },
              { key: '機殼', val: 'darkFlash DK353', status: 'upgraded', price: '' },
              { key: '風扇', val: 'DK353 12cm×3(前)、12cm×1(後)、Cooler Master 12cm×1(上)', status: 'upgraded', price: '' },
            ],
          },
        ],
        episodes: [
          {
            code: 'EPISODE 01',
            title: '十年老將的實測驗證（FSP 金牌電供與 GTX 1060 實測《零紅蝶》重製版試玩版）',
            body: [
              '在 1.0 改裝時終於確認這顆從 2017 年服役至今的電源型號為 FSP AURUM V 550W 金牌轉換率老將，品質依舊穩定。',
              '實測 Steam《零紅蝶》重製版試玩版，在 1080p 解析度、低畫質並開啟 FSR 的設定下能順暢鎖定 60 FPS，證明了 GTX 1060 6GB 在 2026 年依然能勝任輕中度遊戲任務。',
            ],
          },
          {
            code: 'EPISODE 02',
            title: 'CST130 小機殼的理線挑戰（窄背板空間轉移，並讓 DK353 保留舊三件套作備用機）',
            body: [
              '為了更貼合客廳空間，1.5 版嘗試將 B450M-A 轉移進 FSP CST130 Basic 黑機殼。雖然主機板尺寸完全相容，但窄小的背板區域讓理線格外棘手，最終仍順利完成。',
              '同時將換下來的 DK353 機殼用來接收閒置的 i7-7700 + ROG Strix B250F GAMING + DDR4 8GB×4 與 650W 電供，完整保存為備用機。',
            ],
          },
          {
            code: 'EPISODE 03',
            title: '去 SATA 線化的終極清爽（二手 SK hynix M.2 Gen3 1TB 健康度驗證與轉型 HTGPC）',
            body: [
              '2.0 版換上二手 OEM SK hynix M.2 Gen3 1TB SSD 搭配 Jonsbo M.2-6 散熱片，外觀整潔且經 CrystalDiskInfo 檢測確認為 100% 健康度。',
              '重灌 Windows 11 並穩定運行一週後，正式撤除 2.5 吋 SSD 與 3.5 吋 HDD 的 SATA 線與電源線，機殼內部視覺與心理上都感到無比舒暢。',
            ],
          },
        ],
        diff: [
          { item: 'CPU', oldVal: 'Intel i7-7700', newVal: 'AMD Ryzen 5 5600G', note: '升級為六核心處理器，日常與遊戲皆充裕', changed: true },
          { item: '顯示卡', oldVal: 'ASUS DUAL GTX 1060 6GB', newVal: 'ASUS TUF GTX 1660 Ti 6GB', note: '遊戲效能再上層樓，支撐客廳遊戲機定位', changed: true },
          { item: '主機板', oldVal: 'ASUS ROG Strix B250F Gaming', newVal: 'ASUS PRIME B450M-A', note: '平台轉移至 AM4 M-ATX 架構', changed: true },
          { item: '記憶體', oldVal: 'Kingston DDR4 2400 8GB×2', newVal: 'Kingston DDR4 3200 16GB×2', note: '容量翻倍至 32GB，時脈升至 3200MHz', changed: true },
          { item: '系統碟', oldVal: 'ADATA SU800 Ultimate 256GB', newVal: 'SK hynix M.2 Gen3 1TB (OEM)', note: '容量四倍跳，徹底消除 SATA 線材', changed: true },
          { item: '儲存碟', oldVal: 'WD Blue HDD 1TB', newVal: '已撤除（僅留 M.2）', note: '簡化硬碟配置，機殼內部極致清爽', changed: true },
          { item: '電供', oldVal: 'FSP AURUM V 550W', newVal: 'FSP AURUM V 550W', note: '從 2017 年服役至今的金牌老將', changed: false },
          { item: '散熱器', oldVal: 'Intel CPU Cooler', newVal: 'Jonsbo CR-1400 EVO', note: '升級塔式散熱，壓制力與靜音度提升', changed: true },
          { item: 'SSD 散熱片', oldVal: '無', newVal: 'Jonsbo M.2-6', note: '輔助 M.2 SSD 維持穩定溫度', changed: true },
          { item: '無線網卡', oldVal: 'Intel AX210 Wi-Fi 6E PCIe', newVal: 'Intel AX210 Wi-Fi 6E PCIe', note: '與石並對調回歸，滿足無線手把連線需求', changed: false },
          { item: '機殼', oldVal: 'Mavoly 松聖石榴 USB3.0 黑', newVal: 'darkFlash DK353', note: '回歸散熱與擴充空間更佳的 DK353', changed: true },
          { item: '風扇', oldVal: 'Cooler Master 12cm×1(前)、Xigmatek 8cm×1(後)', newVal: 'DK353 12cm×3(前)、12cm×1(後)、CM 12cm×1(上)', note: '風道強化為 5 顆 12cm 風扇配置', changed: true },
        ],
        budgetTotal: 'NT$ 2,799',
        budgetFootnote: '* 註：飛漢的 1.0 與 1.5 階段皆為家族既有零件流轉，花費為 NT$ 0。2.0 階段新增之 Jonsbo M.2-6 散熱片為舊品沿用（$0 / 無費用），全部升級費用為 SK hynix M.2 Gen3 1TB 的 NT$ 2,799。',
        budgetCategories: [
          {
            key: 'flow',
            label: '1.0 & 1.5 零件流轉升級',
            amount: 'NT$ 0',
            pct: 0,
            colorClass: 'bg-ink text-paper',
            borderClass: 'border-ink',
            textAccent: 'text-ink',
            items: [
              { name: 'R5 5600G + B450M-A（石漢流轉）', price: '$0' },
              { name: 'DDR4 3200 16GB×2（滅霸流轉）', price: '$0' },
              { name: 'CST130 / DK353 / 1660 Ti 等', price: '$0' },
            ],
          },
          {
            key: 'storage',
            label: '2.0 儲存升級（M.2 SSD）',
            amount: 'NT$ 2,799',
            pct: 100,
            colorClass: 'bg-accent text-white',
            borderClass: 'border-accent',
            textAccent: 'text-accent',
            items: [
              { name: 'SK hynix M.2 Gen3 1TB (OEM)', price: '$2,799' },
              { name: 'Jonsbo M.2-6 散熱片', price: '舊品沿用 / $0' },
            ],
          },
        ],
      },

      aipi: {
        id: 'aipi',
        name: '唉皮',
        lineage: 'ARCHIVE 03 · 石榴 > 石漢 > 漢皮 > 唉皮',
        sub: '原：石榴／石漢／漢皮 / 從陽春文書機到 RX 9060 XT 主力電競機',
        desc: '2019 年家人組裝的無風扇陽春文書機，因 BX500 SSD 災情契機展開整修。歷經九個階段的平台躍升、機殼風道重塑與家族零件流轉，最終進化為具備 Wi-Fi 6 與 RX 9060 XT 的現代化主力遊戲機。',
        spanLabel: '總跨度',
        spanVal: '2019 — 2026/7',
        spanSub: '橫跨 9 階段完整進化史',
        costVal: 'NT$ 31,260',
        costSub: '1.0 $8,608 + 2.0 $1,090 + 2.5 $5,340 + 3.0 $3,090 + 3.5 $2,800 + 4.0 $10,332',
        shiftVal: 'Athlon 3000G → R5 5700X + RX 9060 XT',
        shiftSub: 'Vega 3 內顯 → 320 FPS CS2 / B450M → B550M',
        notesIntro: '這是目前記錄最完整、踩坑與數據實測也最豐富的一台主機。從老系統 MBR 轉 GPT 的無痛升級、同張顯卡在不同機殼的驚人溫差，到 RX 9060 XT 關螢幕觸發插拔音效的奇特現象。',
        diffColOld: '2019 原始配置（石榴）',
        diffColNew: '2026 唉皮完全體（v4.5）',
        versions: [
          {
            id: '0.0',
            shortLabel: '原始配置・石榴',
            date: '約 2019',
            cost: 'NT$ 0（基準）',
            bg: '家人於 2019 年左右組裝的陽春文書主機，機殼內沒有安裝任何進風或排熱風扇，僅靠 AMD 原廠風扇散熱。',
            log: 'Crucial BX500 240GB 發生故障災情，開機與操作極度緩慢（光開機就要 10–15 分鐘），成為整修與升級的起點。',
            specs: [
              { key: 'CPU', val: 'AMD Athlon 3000G', status: 'base', price: '' },
              { key: '顯示卡', val: 'AMD Vega 3 Graphics (內顯)', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'Crucial DDR4 3200 8GB×1', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial BX500 SATA SSD 240GB', status: 'base', price: '' },
              { key: '儲存碟', val: '同系統碟', status: 'base', price: '' },
              { key: '電供', val: 'JAWIN 主力 400W', status: 'base', price: '' },
              { key: '散熱器', val: 'AMD FHSA7015S-1460', status: 'base', price: '' },
              { key: '機殼', val: 'Mavoly 松聖石榴 USB3.0 黑', status: 'base', price: '' },
              { key: '風扇', val: '無', status: 'base', price: '' },
            ],
          },
          {
            id: '1.0',
            shortLabel: '整修與影音站',
            date: '升級階段 1.0',
            cost: 'NT$ 8,608',
            bg: '意外發現 B450M-A 頗具升級潛力，先購置 Intel N150 迷你電腦（$6,500）給家人使用，並將石榴定位為專職影音下載工作站，解放主力機「黑龍」。',
            log: '升級 R5 5600G、雙通道記憶體、雙 SSD 與 FSP 聖武士 550W，並補齊前後風扇與酷飛汰換的 TP-Link 無線網卡。暫時關閉防火牆後順利將 Win10 更新至 22H2。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5600G', status: 'upgraded', price: '$3,300' },
              { key: '顯示卡', val: 'AMD Vega 7 Graphics (內顯)', status: 'upgraded', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'upgraded', price: '$850' },
              { key: '系統碟', val: 'LEVEN SATA JS-600 256GB', status: 'upgraded', price: '$260' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'upgraded', price: '$1,850' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'upgraded', price: '$1,590' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'upgraded', price: '$499' },
              { key: 'SSD 散熱片', val: '喬思伯 Jonsbo M.2-6', status: 'added', price: '$199' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus（酷飛汰換）', status: 'added', price: '' },
              { key: '機殼', val: 'Mavoly 松聖石榴 USB3.0 黑', status: 'base', price: '' },
              { key: '風扇', val: 'Cooler Master 12cm×1(前)、Xigmatek 8cm×1(後)', status: 'added', price: '$60' },
            ],
          },
          {
            id: '1.5',
            shortLabel: '接收獨顯與 Win11',
            date: '2025/11/25 更新',
            cost: 'NT$ 0',
            bg: '配合「酷飛」升級，臨時對調電供（改用 FSP AURUM V 550W）並接收酷飛汰換的 ASUS DUAL GTX 1060 6GB，開始具備中輕度遊戲能力。',
            log: '透過安全模式 + 命令提示字元無損將系統碟從 MBR 轉為 GPT，成功升級至 Windows 11 24H2，並於 2025/11/25 更新至 25H2。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5600G', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS DUAL GTX 1060 6GB', status: 'upgraded', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'LEVEN SATA JS-600 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W（臨時與酷飛對調）', status: 'upgraded', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: 'SSD 散熱片', val: '喬思伯 Jonsbo M.2-6', status: 'base', price: '' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'base', price: '' },
              { key: '機殼', val: 'Mavoly 松聖石榴 USB3.0 黑', status: 'base', price: '' },
              { key: '風扇', val: 'Cooler Master 12cm×1(前)、Xigmatek 8cm×1(後)', status: 'base', price: '' },
            ],
          },
          {
            id: '2.0',
            shortLabel: '石漢・風道重塑',
            date: '2025/11/19 — 12/23',
            cost: 'NT$ 1,090',
            bg: '解決原機殼積熱導致 CPU 待機高達 61–63°C 的異常，添購 FSP CST130 Basic 黑機殼並更名為「石漢」。',
            log: '換回聖武士 550W 並接收酷飛汰換的 GTX 1660 Ti 6GB。CS2 達 90–110 FPS、顯卡僅 53–55°C，CPU 待機異常徹底消除；2025/12/23 免費接收 Acer 120Hz 螢幕。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5600G', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'upgraded', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'LEVEN SATA JS-600 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'upgraded', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: 'SSD 散熱片', val: '喬思伯 Jonsbo M.2-6', status: 'base', price: '' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'base', price: '' },
              { key: '機殼', val: 'FSP CST130 Basic 黑', status: 'upgraded', price: '$1,090' },
              { key: '風扇', val: 'CST130 12cm×2(前)、12cm×1(後)', status: 'upgraded', price: '' },
            ],
          },
          {
            id: '2.5',
            shortLabel: '核心升級 5700X',
            date: '2026/1/6 — 1/9',
            cost: 'NT$ 5,340',
            bg: '考量壽命與效能提升幅度，在 5600/5600X/5700X 中選定 8 核心 Ryzen 7 5700X（原文筆誤為 R5 5700X），L3 快取恢復至 32MB。',
            log: 'CS2 平均 210–250 FPS、待機 26–29°C；三角洲行動調整為「中」畫質並開啟 FSR 2.0 平衡模式後，平均躍升至 150–170 FPS 且最為滑順。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5700X', status: 'upgraded', price: '$5,340' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ASUS PRIME B450M-A', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'LEVEN SATA JS-600 256GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: 'SSD 散熱片', val: '喬思伯 Jonsbo M.2-6', status: 'base', price: '' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'base', price: '' },
              { key: '機殼', val: 'FSP CST130 Basic 黑', status: 'base', price: '' },
              { key: '風扇', val: 'CST130 12cm×2(前)、12cm×1(後)', status: 'base', price: '' },
            ],
          },
          {
            id: '3.0',
            shortLabel: '升級 B550M 主板',
            date: '2026 / 02 / 28',
            cost: 'NT$ 3,090',
            bg: '換裝全新 GIGABYTE B550M GAMING X WIFI 6 主機板，內建 Wi-Fi 與藍牙以解決過往 USB 網卡造成的遊戲延遲與回朔。',
            log: '順勢將 Windows 24H2 系統安裝在 Crucial P3 1TB 並移除 TP-Link USB 網卡。CS2 真人對戰徹底消除延遲與卡頓，穩定維持 200 FPS、峰值約 310 FPS。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5700X', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'GIGABYTE B550M GAMING X WIFI 6', status: 'upgraded', price: '$3,090' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'upgraded', price: '' },
              { key: '儲存碟', val: '同系統碟', status: 'base', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: 'SSD 散熱片', val: '喬思伯 Jonsbo M.2-6', status: 'base', price: '' },
              { key: '機殼', val: 'FSP CST130 Basic 黑', status: 'base', price: '' },
              { key: '風扇', val: 'CST130 12cm×2(前)、12cm×1(後)', status: 'base', price: '' },
            ],
          },
          {
            id: '3.5',
            shortLabel: '漢皮 / 唉皮・Gen4',
            date: '2026/4/8 — 5/5',
            cost: 'NT$ 2,800',
            bg: '接收「滅霸」汰換的 ASUS PRIME AP201 機殼（啟用前置 Type-C）並更名為漢皮／唉皮，底部補裝兩顆 TL-C12B V2 進氣。',
            log: '5/1 添購 Gen4 ADATA XPG GAMMIX S70 Blade 512GB 作為新系統碟，Crucial P3 1TB 轉為純儲存碟；移除舊有 M.2-6 散熱片。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5700X', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'GIGABYTE B550M GAMING X WIFI 6', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'ADATA XPG GAMMIX S70 Blade 512GB', status: 'upgraded', price: '$2,800' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'upgraded', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: '機殼', val: 'ASUS PRIME AP201', status: 'upgraded', price: '' },
              { key: '風扇', val: 'AP201 12cm×1(後)、TL-C12B V2×2(下)', status: 'upgraded', price: '' },
            ],
          },
          {
            id: '4.0',
            shortLabel: 'RX 9060 XT 完全體',
            date: '2026 / 06 / 02',
            cost: 'NT$ 10,332',
            bg: '5/21 正式升級技嘉 Radeon RX 9060 XT Gaming OC 8GB；官網建議供電 450W，既有 550W 電供綽綽有餘無須升級。',
            log: 'CS2 平均約 320 FPS（峰值 450 FPS），三角洲行動約 200 FPS（關閉 FSR 原生渲染最滑順）。發現關閉螢幕電源會觸發 Windows 插拔音效。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5700X', status: 'base', price: '' },
              { key: '顯示卡', val: 'GIGABYTE Radeon RX 9060 XT Gaming OC 8GB', status: 'upgraded', price: '$10,332' },
              { key: '主機板', val: 'GIGABYTE B550M GAMING X WIFI 6', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'ADATA XPG GAMMIX S70 Blade 512GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: '機殼', val: 'ASUS PRIME AP201', status: 'base', price: '' },
              { key: '風扇', val: 'AP201 12cm×1(後)、TL-C12B V2×2(下)', status: 'base', price: '' },
            ],
          },
          {
            id: '4.5',
            shortLabel: '煙囪式風道微調',
            date: '2026 / 07 / 01',
            cost: 'NT$ 0',
            bg: '使用閒置的三顆機殼專用風扇 Thermalright TL-C12C 替換原先定位為塔散扇的 TL-C12B V2，強化機殼整體排熱效率。',
            log: '底部安裝兩顆進氣、頂部安裝一顆搭配後方原廠扇排熱，正式構成「煙囪式風道」。',
            specs: [
              { key: 'CPU', val: 'AMD Ryzen 5 5700X', status: 'base', price: '' },
              { key: '顯示卡', val: 'GIGABYTE Radeon RX 9060 XT Gaming OC 8GB', status: 'base', price: '' },
              { key: '主機板', val: 'GIGABYTE B550M GAMING X WIFI 6', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG Z1 3200 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'ADATA XPG GAMMIX S70 Blade 512GB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 M.2 Gen3 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO', status: 'base', price: '' },
              { key: '機殼', val: 'ASUS PRIME AP201', status: 'base', price: '' },
              { key: '風扇', val: 'AP201 12cm×1(後)、TL-C12C×2(下)、TL-C12C×1(上)', status: 'upgraded', price: '' },
            ],
          },
        ],
        episodes: [
          {
            code: 'EPISODE 01',
            title: 'BX500 災情與 MBR 轉 GPT 的無損升級之路',
            body: [
              '最初的 Crucial BX500 240GB 故障導致開機需耗費 10–15 分鐘，成為整個升級計畫的導火線。',
              '在 1.5 版準備升級 Windows 11 時，嘗試多種第三方分割區軟體皆失敗或需付費，最終透過「安全模式 + 命令提示字元」教學無損轉換 GPT 格式，順利升級 Windows 11 24H2／25H2。',
            ],
          },
          {
            code: 'EPISODE 02',
            title: '同張顯卡的溫差謎題與 FSR 2.0 反轉實測',
            body: [
              '同一張 ASUS TUF GTX 1660 Ti 6GB 在酷飛內遊戲溫度最高達 75°C，移裝到石漢 CST130 機殼後玩 CS2 竟然只有 53–55°C，而原本高達 61–63°C 的 CPU 待機異常也隨之根治。',
              '2026/1/9 實測三角洲行動時，起初以為 1660 Ti 已達極限；但第二次將畫質設為「中」並開啟 FSR 2.0 平衡模式後，平均幀數竟穩定躍升至 150–170 FPS，帶來最流暢的遊玩體驗。',
            ],
          },
          {
            code: 'EPISODE 03',
            title: 'RX 9060 XT 關螢幕插拔音效與 AP201 煙囪式風道',
            body: [
              '換裝技嘉 RX 9060 XT 8GB 後遊戲效能大爆發（CS2 峰值 450 FPS），有趣的是三角洲行動關閉 FSR 改用原生渲染反而比開 FSR 更順暢。但只要手動按下螢幕實體電源鍵關閉螢幕，Windows 就會發出裝置插拔音效。',
              '4.5 版換上三顆閒置的 Thermalright TL-C12C 組成「下進、上後排」煙囪式風道，解決原先 AP201 僅有一顆後排風扇略顯吃力的問題。',
            ],
          },
        ],
        diff: [
          { item: 'CPU', oldVal: 'AMD Athlon 3000G', newVal: 'AMD Ryzen 5 5700X', note: '雙核文書入門躍升至 8 核遊戲核心（32MB L3）', changed: true },
          { item: '顯示卡', oldVal: 'AMD Vega 3 Graphics (內顯)', newVal: 'GIGABYTE RX 9060 XT Gaming OC 8GB', note: '從基本亮機內顯進化至 CS2 320+ FPS 獨顯', changed: true },
          { item: '主機板', oldVal: 'ASUS PRIME B450M-A', newVal: 'GIGABYTE B550M GAMING X WIFI 6', note: '內建 Wi-Fi 6 / 藍牙，徹底根治遊戲延遲回朔', changed: true },
          { item: '記憶體', oldVal: 'Crucial DDR4 3200 8GB×1', newVal: 'ADATA XPG Z1 3200 8GB×2', note: '單通道 8GB 升級為雙通道 16GB', changed: true },
          { item: '系統碟', oldVal: 'Crucial BX500 SATA SSD 240GB', newVal: 'ADATA XPG GAMMIX S70 Blade 512GB', note: '擺脫 BX500 災情，升級 Gen4 高速 SSD', changed: true },
          { item: '儲存碟', oldVal: '同系統碟', newVal: 'Crucial P3 M.2 Gen3 SSD 1TB', note: '轉為純下載與資料儲存碟，空間充裕', changed: true },
          { item: '電供', oldVal: 'JAWIN 主力 400W', newVal: 'FSP 聖武士 HEXA 85+ 550W', note: '品牌電源轉換效率與供電餘裕更安心', changed: true },
          { item: '散熱器', oldVal: 'AMD FHSA7015S-1460', newVal: 'JONSBO CR-1400 EVO', note: '升級塔式散熱，壓制力顯著改善', changed: true },
          { item: '機殼', oldVal: 'Mavoly 松聖石榴 USB3.0 黑', newVal: 'ASUS PRIME AP201', note: '啟用前置 Type-C，質感與風道全面翻新', changed: true },
          { item: '風扇', oldVal: '無', newVal: 'AP201×1(後)、TL-C12C×2(下)、×1(上)', note: '從零風扇進化為煙囪式四風扇配置', changed: true },
        ],
        budgetTotal: 'NT$ 31,260',
        budgetFootnote: '* 註：為方便家人維修期間使用而另購的 Intel N150 迷你電腦（$6,500）未計入本主機升級總額；1.5 與 4.5 階段為家族既有零件流轉與微調（$0）。',
        budgetCategories: [
          {
            key: 'core',
            label: '核心與顯示',
            amount: 'NT$ 18,972',
            pct: 60.7,
            colorClass: 'bg-accent text-white',
            borderClass: 'border-accent',
            textAccent: 'text-accent',
            items: [
              { name: 'RX 9060 XT Gaming OC 8GB', price: '$10,332' },
              { name: 'Ryzen 5 5700X (v2.5)', price: '$5,340' },
              { name: 'Ryzen 5 5600G (v1.0)', price: '$3,300' },
            ],
          },
          {
            key: 'platform',
            label: '主板 / 記憶體 / 儲存',
            amount: 'NT$ 8,850',
            pct: 28.3,
            colorClass: 'bg-ink text-paper',
            borderClass: 'border-ink',
            textAccent: 'text-ink',
            items: [
              { name: 'B550M GAMING X WIFI 6', price: '$3,090' },
              { name: 'XPG S70 Blade 512GB', price: '$2,800' },
              { name: 'Crucial P3 M.2 1TB', price: '$1,850' },
              { name: 'XPG Z1 DDR4 8GB×2', price: '$850' },
              { name: 'LEVEN JS-600 256GB', price: '$260' },
            ],
          },
          {
            key: 'chassis',
            label: '機殼 / 電源 / 散熱',
            amount: 'NT$ 3,438',
            pct: 11.0,
            colorClass: 'bg-[#7A7A72] text-paper',
            borderClass: 'border-[#7A7A72]',
            textAccent: 'text-muted',
            items: [
              { name: 'FSP 聖武士 550W', price: '$1,590' },
              { name: 'FSP CST130 Basic 黑', price: '$1,090' },
              { name: 'JONSBO CR-1400 EVO', price: '$499' },
              { name: 'Jonsbo M.2-6 散熱片', price: '$199' },
              { name: 'Xigmatek 8cm 風扇', price: '$60' },
            ],
          },
        ],
      },

      mieba: {
        id: 'mieba',
        name: '滅霸',
        lineage: 'ARCHIVE 04 · 酷碼 > 酷飛 > 酷龍 > 霸龍 > 滅霸',
        sub: '原：酷碼／酷飛／酷龍／霸龍 / 九年長征與 13 階段頂配旗艦進化誌',
        desc: '2017 年組裝的四萬元主力機「酷碼」，陪伴八年多後交棒家人轉攻電競。歷經 13 個演化階段、RMA 送修、MBR/GPT 除錯、水冷與 X400 機殼大改裝，最終成為 DDR4 時代的頂配旗艦「滅霸」。',
        spanLabel: '總跨度',
        spanVal: '2017 — 2026/4',
        spanSub: '橫跨 9 年、13 階段史詩級演進',
        costVal: 'NT$ 75,308',
        costSub: '含自費階段：v6.5 $9,850 + v7.0 $6,750',
        shiftVal: 'i7-7700 + GTX 1060 → i5-14600K + RX 9060 XT',
        shiftSub: '2400 → 3600 MHz / 風冷 → 280 水冷 + X400 旗艦機殼',
        notesIntro: '資料量最龐大、升級曲線也最戲劇化的旗艦機。這裡精煉出三次最具代表性的技術插曲：從 95°C 顯卡 RMA 與磁碟格式除錯、14600K 敏感風扇緩解，到新莊門市壓扣 ZA-240 的神奇瞬間。',
        diffColOld: '2017 原始配置（酷碼）',
        diffColNew: '2026 滅霸完全體（v7.0）',
        versions: [
          {
            id: '0.0',
            shortLabel: '原始配置・酷碼',
            date: '約 2017',
            cost: 'NT$ 0（基準）',
            bg: '2017 年以約四萬元預算組裝的主力機，因採用 Cooler Master 機殼命名為「酷碼」。服役八年多未升級任何配件，直至 2024 年 7 月底交棒家人轉攻電競射擊遊戲。',
            log: '最初訴求為後製剪接與 1080p 高畫質順跑 Battlefield 4。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS DUAL GTX 1060 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ROG STRIX B250F GAMING', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 2400 8GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'ADATA SU800 Ultimate 256GB SSD', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'Intel CPU Cooler', status: 'base', price: '' },
              { key: '機殼', val: 'Cooler Master CM 690 III', status: 'base', price: '' },
              { key: '風扇', val: 'CM 12cm×1(後)、CM 20cm×1(前)', status: 'base', price: '' },
            ],
          },
          {
            id: '0.5',
            shortLabel: '小白探索期',
            date: '升級階段 0.5',
            cost: 'NT$ 3,198',
            bg: '電腦小白時期，以為單純擴充記憶體就能提升遊戲效能，購入同品牌 DDR4 2400 8GB×2 擴充至 32GB，並添購 Crucial P3 M.2 1TB 與 USB 無線網卡。',
            log: '體驗一個月後發現遊戲效能無感，才理解真正的瓶頸在於 CPU 與 GPU。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS DUAL GTX 1060 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ROG STRIX B250F GAMING', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 2400 8GB×4 (32GB)', status: 'upgraded', price: '$600' },
              { key: '系統碟', val: 'ADATA SU800 Ultimate 256GB SSD', status: 'base', price: '' },
              { key: '儲存碟1', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '儲存碟2', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'added', price: '$1,850' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'Intel CPU Cooler', status: 'base', price: '' },
              { key: 'SSD 散熱片', val: 'Jonsbo M.2-6', status: 'added', price: '$199' },
              { key: '無線網卡', val: 'TP-Link Archer T3U Plus', status: 'added', price: '$549' },
              { key: '機殼', val: 'Cooler Master CM 690 III', status: 'base', price: '' },
            ],
          },
          {
            id: '1.0',
            shortLabel: '大型升級與 PCIe 網卡',
            date: '升級階段 1.0',
            cost: 'NT$ 6,314',
            bg: '歷經「石榴」拆裝經驗後執行第一次大型升級，鎖定顯卡、塔散、重購記憶體與 PCIe 無線網卡。',
            log: 'DDR4 3200 受限平台降頻 2400MHz；為保留前置 USB 2.0，放棄 Intel AX210 的藍牙功能僅使用 Wi-Fi。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'upgraded', price: '$3,450' },
              { key: '主機板', val: 'ROG STRIX B250F GAMING', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2 (降頻 2400)', status: 'upgraded', price: '$1,550' },
              { key: '系統碟', val: 'ADATA SU800 Ultimate 256GB SSD', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue 1TB + Crucial P3 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO 黑', status: 'upgraded', price: '$499' },
              { key: 'SSD 散熱片', val: '喬思伯 Jonsbo M.2-6', status: 'base', price: '' },
              { key: '無線網卡', val: 'Intel AX210 Wi-Fi 6E PCIe', status: 'upgraded', price: '$815' },
              { key: '機殼', val: 'Cooler Master CM 690 III', status: 'base', price: '' },
            ],
          },
          {
            id: '1.5',
            shortLabel: '顯卡 RMA 與補風扇',
            date: '升級階段 1.5',
            cost: 'NT$ 479',
            bg: '新購 GTX 1660 Ti 出現燒機飆升至 92–95°C 後閃退關機，送修華碩原廠 RMA 並加購三顆利民 TL-C12C 風扇強化排風。',
            log: '工程師重塗散熱膏後順利修復，遊戲溫度回復至正常的 75–78°C。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB (RMA 修復)', status: 'base', price: '' },
              { key: '主機板', val: 'ROG STRIX B250F GAMING', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2 (降頻 2400)', status: 'base', price: '' },
              { key: '系統碟', val: 'ADATA SU800 Ultimate 256GB SSD', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue 1TB + Crucial P3 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO 黑', status: 'base', price: '' },
              { key: '無線網卡', val: 'Intel AX210 Wi-Fi 6E PCIe', status: 'base', price: '' },
              { key: '機殼', val: 'Cooler Master CM 690 III', status: 'base', price: '' },
              { key: '風扇', val: 'CM 20cm×1(前)、TL-C12C×2(上)、×1(後)', status: 'upgraded', price: '$479' },
            ],
          },
          {
            id: '2.0',
            shortLabel: '酷飛・換殼 DK353',
            date: '升級階段 2.0',
            cost: 'NT$ 899',
            bg: '追求千元內預裝四風扇的高性價比機殼，換裝大飛 darkFlash DK353 並改名為「酷飛」。',
            log: '將作業系統重裝至 Crucial P3 M.2 1TB，並撤除原本的 ADATA SU800 256GB SSD。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ROG STRIX B250F GAMING', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2 (降頻 2400)', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'upgraded', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO 黑', status: 'base', price: '' },
              { key: '無線網卡', val: 'Intel AX210 Wi-Fi 6E PCIe', status: 'base', price: '' },
              { key: '機殼', val: '大飛 darkFlash DK353', status: 'upgraded', price: '$899' },
              { key: '風扇', val: 'DK353 12cm×3(前)、×1(後)、TL-C12C×2(上)', status: 'upgraded', price: '' },
            ],
          },
          {
            id: '2.5',
            shortLabel: '軟體轉 GPT / Win11',
            date: '升級階段 2.5',
            cost: 'NT$ 0',
            bg: '為了升級 Windows 11，透過 EaseUS 軟體將舊有 MBR 系統碟格式轉為 GPT。',
            log: '雖成功升級，但碟內仍殘留部分 MBR 資料，為後續 3.0 階段的系統安裝埋下插曲。',
            specs: [
              { key: 'CPU', val: 'Intel i7-7700', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'ROG STRIX B250F GAMING', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2 (降頻 2400)', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial P3 1TB (MBR → GPT / Win11)', status: 'upgraded', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP AURUM V 550W', status: 'base', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO 黑', status: 'base', price: '' },
              { key: '機殼', val: '大飛 darkFlash DK353', status: 'base', price: '' },
            ],
          },
          {
            id: '3.0',
            shortLabel: '平台大躍升 12400F',
            date: '升級階段 3.0',
            cost: 'NT$ 8,640',
            bg: '升級 Intel i5-12400F 與 TUF GAMING B760M-PLUS WIFI D4，解放記憶體至 3200MHz，並內建 Wi-Fi 與 M.2 鎧甲（拆除 AX210 與 M.2-6）。',
            log: '遇 AURUM V 缺 8+4 pin，緊急與石榴對調 FSP 聖武士 550W；並於安裝畫面 Shift+F10 清除殘留 MBR 資料順利安裝 Win11 25H2。',
            specs: [
              { key: 'CPU', val: 'Intel i5-12400F', status: 'upgraded', price: '$3,650' },
              { key: '顯示卡', val: 'ASUS TUF GTX 1660 Ti 6GB', status: 'base', price: '' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'upgraded', price: '$4,990' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2 (全速 3200)', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: 'WD Blue HDD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'FSP 聖武士 HEXA 85+ 550W (對調)', status: 'upgraded', price: '' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO 黑', status: 'base', price: '' },
              { key: '機殼', val: '大飛 darkFlash DK353', status: 'base', price: '' },
            ],
          },
          {
            id: '4.0',
            shortLabel: 'RX 9060 XT + 750W',
            date: '2025/12/3 — 12/23',
            cost: 'NT$ 19,768',
            bg: '升級 RX 9060 XT 16GB OC、TUF 750W 金牌電源與 Crucial T500 Gen4 M.2 SSD，並移除 WD Blue 1TB 傳統硬碟。',
            log: 'CS2 達 230–250 FPS、B4B 遊戲溫度最高僅 54°C（冬天 50°C 內）。12/23 換上 TUF 210Hz 2K IPS 螢幕，畫面極度滑順。',
            specs: [
              { key: 'CPU', val: 'Intel i5-12400F', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS Prime Radeon RX 9060 XT 16GB OC', status: 'upgraded', price: '$13,590' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial T500 Gen4 M.2 SSD 1TB', status: 'upgraded', price: '$2,688' },
              { key: '儲存碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'upgraded', price: '' },
              { key: '電供', val: 'ASUS TUF GAMING 750G (750W)', status: 'upgraded', price: '$3,490' },
              { key: '散熱器', val: 'JONSBO CR-1400 EVO 黑', status: 'base', price: '' },
              { key: '機殼', val: '大飛 darkFlash DK353', status: 'base', price: '' },
            ],
          },
          {
            id: '5.0',
            shortLabel: 'i5-14600K + PS120',
            date: '2026/2/3 — 2/25',
            cost: 'NT$ 11,030',
            bg: '升級 Intel i5-14600K 與利民 Phantom Spirit 120 雙塔散熱器。',
            log: '遭遇開網頁 CPU 風扇突然轉動 7 秒的「敏感問題」，意外發現關閉四顆 E-Core 小核（改為 6P+4E）後獲得明顯改善。',
            specs: [
              { key: 'CPU', val: 'Intel i5-14600K', status: 'upgraded', price: '$9,836' },
              { key: '顯示卡', val: 'ASUS Prime Radeon RX 9060 XT 16GB OC', status: 'base', price: '' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial T500 Gen4 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'ASUS TUF GAMING 750G', status: 'base', price: '' },
              { key: '散熱器', val: 'Thermalright Phantom Spirit 120', status: 'upgraded', price: '$1,194' },
              { key: '機殼', val: '大飛 darkFlash DK353', status: 'base', price: '' },
            ],
          },
          {
            id: '5.5',
            shortLabel: '酷龍・AP201 + TB4',
            date: '2026 / 03 / 03',
            cost: 'NT$ 5,380',
            bg: '換裝全鋼鐵可拆式機殼 ASUS PRIME AP201 改善風道與整線，並加裝 ThunderboltEX4 擴充卡提供 40G 高速傳輸，改名「酷龍」。',
            log: '整體機身穩固且理線空間充足，並同步下訂 280mm 一體式水冷準備進行下一階段改造。',
            specs: [
              { key: 'CPU', val: 'Intel i5-14600K', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS Prime Radeon RX 9060 XT 16GB OC', status: 'base', price: '' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial T500 Gen4 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'ASUS TUF GAMING 750G', status: 'base', price: '' },
              { key: '散熱器', val: 'Thermalright Phantom Spirit 120', status: 'base', price: '' },
              { key: '擴充卡', val: 'ASUS ThunderboltEX4 (40G)', status: 'added', price: '$3,490' },
              { key: '機殼', val: 'ASUS PRIME AP201', status: 'upgraded', price: '$1,890' },
              { key: '風扇', val: 'AP201 12cm×1(後)、TL-C12C×2(下)', status: 'upgraded', price: '' },
            ],
          },
          {
            id: '6.0',
            shortLabel: '升級 280 水冷',
            date: '2026 / 03 / 08',
            cost: 'NT$ 3,290',
            bg: '換裝厚排 ARCTIC Liquid Freezer III Pro 280 A-RGB，壓制力極佳並將 CPU 還原為預設 6P+8E 共 14 核心。',
            log: '因冷排與主機板 VRM 鎧甲相撞，暫時拆除該部位鎧甲；水冷頭內建小風扇可協助排除 VRM 熱量。',
            specs: [
              { key: 'CPU', val: 'Intel i5-14600K (還原 14 核)', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS Prime Radeon RX 9060 XT 16GB OC', status: 'base', price: '' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'base', price: '' },
              { key: '記憶體', val: 'Kingston DDR4 3200 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial T500 Gen4 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'ASUS TUF GAMING 750G', status: 'base', price: '' },
              { key: '散熱器', val: 'ARCTIC Liquid Freezer III Pro 280 A-RGB', status: 'upgraded', price: '$3,290' },
              { key: '擴充卡', val: 'ASUS ThunderboltEX4', status: 'base', price: '' },
              { key: '機殼', val: 'ASUS PRIME AP201', status: 'base', price: '' },
            ],
          },
          {
            id: '6.5',
            shortLabel: '霸龍・Trident Z 3600',
            date: '2026 / 04 / 03',
            cost: 'NT$ 9,850（自費）',
            bg: '升級芝奇 Trident Z RGB DDR4 3600MHz 16GB×2 並改名「霸龍」，將 DDR4 平台效能推向頂峰。',
            log: '開啟 XMP 穩定 3600MHz，CS2 幀數約 350–400 FPS，1% Low 與流暢度皆有感提升。',
            specs: [
              { key: 'CPU', val: 'Intel i5-14600K', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS Prime Radeon RX 9060 XT 16GB OC', status: 'base', price: '' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'base', price: '' },
              { key: '記憶體', val: 'Trident Z RGB DDR4 3600 16GB×2', status: 'upgraded', price: '$9,850' },
              { key: '系統碟', val: 'Crucial T500 Gen4 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'ASUS TUF GAMING 750G', status: 'base', price: '' },
              { key: '散熱器', val: 'ARCTIC Liquid Freezer III Pro 280 A-RGB', status: 'base', price: '' },
              { key: '擴充卡', val: 'ASUS ThunderboltEX4', status: 'base', price: '' },
              { key: '機殼', val: 'ASUS PRIME AP201', status: 'base', price: '' },
            ],
          },
          {
            id: '7.0',
            shortLabel: '滅霸・X400 完全體',
            date: '2026/4/8 — 4/16',
            cost: 'NT$ 6,750（自費）',
            bg: '換裝內部空間寬敞的 JONSBO X400 機殼，將 VRM 鎧甲裝回並補齊 ZA 系列一體式風扇，正式達成完全體「滅霸」。',
            log: '4/16 前往喬思伯新莊門市返修 ZA-240，經按壓扇葉軸心發出「波」一聲瞬間修復！順勢再購第二把 ZA-360 反向扇統一底部視覺。',
            specs: [
              { key: 'CPU', val: 'Intel i5-14600K', status: 'base', price: '' },
              { key: '顯示卡', val: 'ASUS Prime Radeon RX 9060 XT 16GB OC', status: 'base', price: '' },
              { key: '主機板', val: 'TUF GAMING B760M-PLUS WIFI D4', status: 'base', price: '' },
              { key: '記憶體', val: 'Trident Z RGB DDR4 3600 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'Crucial T500 Gen4 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '儲存碟', val: 'Crucial P3 Gen3 M.2 SSD 1TB', status: 'base', price: '' },
              { key: '電供', val: 'ASUS TUF GAMING 750G', status: 'base', price: '' },
              { key: '散熱器', val: 'ARCTIC Liquid Freezer III Pro 280 A-RGB', status: 'base', price: '' },
              { key: '擴充卡', val: 'ASUS ThunderboltEX4', status: 'base', price: '' },
              { key: '機殼', val: 'JONSBO X400', status: 'upgraded', price: '$3,990' },
              { key: '風扇', val: 'ZA-360 反×2(側/下) + ZA-240 正×1(後)', status: 'upgraded', price: '$2,770' },
            ],
          },
        ],
        episodes: [
          {
            code: 'EPISODE 01',
            title: '95°C 顯卡 RMA 與雙重 MBR/GPT 格式除錯',
            body: [
              '1.0 購置的 ASUS TUF GTX 1660 Ti 6GB 在 1.5 版出現開機與燒機飆至 92–95°C 後閃退的問題，送修華碩原廠 RMA 並重塗散熱膏後恢復正常。',
              '2.5 版雖用 EaseUS 轉為 GPT，但 3.0 升級 B760M 時仍因殘留 MBR 資料卡住安裝；最終在安裝畫面按下 Shift+F10 透過指令清除，才順利裝好 Windows 11 25H2。',
            ],
          },
          {
            code: 'EPISODE 02',
            title: '14600K 敏感風扇謎題（關閉 E-Core 緩解與水冷壓制）',
            body: [
              '5.0 版裝上 i5-14600K 與 PS120 塔散後，只要開網頁或看 YouTube 風扇就會突然拉轉約 7 秒（拔除獨顯僅用內顯則完全不會）。',
              '測試調整 PL1/PL2 無效後，意外發現關閉 4 顆 E-Core（變成 6P+4E）即可明顯緩解。後來在 6.0 換上 ARCTIC 280 水冷後，除了壓制力更強也蓋過敏感拉轉聲，這才放心將核心數還原回 6P+8E。',
            ],
          },
          {
            code: 'EPISODE 03',
            title: '拆除 VRM 鎧甲與新莊門市壓扣 ZA-240 的神奇瞬間',
            body: [
              'AP201 機殼空間緊湊，6.0 安裝 38mm 厚排 280 水冷時撞到主機板 VRM 鎧甲，最終靠拆除鎧甲搭配水冷頭小風扇化解；直至 7.0 換裝頂部預留 95mm 的 JONSBO X400 才裝回鎧甲。',
              '4/16 因 ZA-240 只有一顆扇葉會轉，親自送往喬思伯新莊區門市檢修。人員試探性按壓扇葉中心發出清楚的「波」聲後竟瞬間復原，原來是原廠組裝未完全扣緊軸心！',
            ],
          },
        ],
        diff: [
          { item: 'CPU', oldVal: 'Intel i7-7700', newVal: 'Intel i5-14600K', note: '4 核 8 緒躍升至 14 核（6P+8E）現代旗艦', changed: true },
          { item: '顯示卡', oldVal: 'ASUS DUAL GTX 1060 6GB', newVal: 'ASUS Prime RX 9060 XT 16GB OC', note: '2K 210Hz 電競體驗，溫度大幅降低至 50–54°C', changed: true },
          { item: '主機板', oldVal: 'ROG STRIX B250F GAMING', newVal: 'TUF GAMING B760M-PLUS WIFI D4', note: '內建 Wi-Fi/藍牙與 M.2 鎧甲，解放記憶體時脈', changed: true },
          { item: '記憶體', oldVal: 'Kingston DDR4 2400 8GB×2', newVal: 'Trident Z RGB DDR4 3600 16GB×2', note: '容量翻倍至 32GB，時脈拉滿至 3600MHz', changed: true },
          { item: '系統碟', oldVal: 'ADATA SU800 Ultimate 256GB', newVal: 'Crucial T500 Gen4 M.2 SSD 1TB', note: '空間四倍跳，升級高速 Gen4 系統碟', changed: true },
          { item: '儲存碟', oldVal: 'WD Blue HDD 1TB', newVal: 'Crucial P3 Gen3 M.2 SSD 1TB', note: '全面 M.2 化，移除傳統硬碟大幅減少線材', changed: true },
          { item: '電供', oldVal: 'FSP AURUM V 550W', newVal: 'ASUS TUF GAMING 750G (750W)', note: '金牌 750W 對應高階獨顯與處理器餘裕充足', changed: true },
          { item: '散熱器', oldVal: 'Intel CPU Cooler', newVal: 'ARCTIC Liquid Freezer III Pro 280', note: '升級 280mm 厚排 A-RGB 一體式水冷', changed: true },
          { item: '擴充卡', oldVal: '無', newVal: 'ASUS ThunderboltEX4', note: '新增 40G 高速傳輸介面', changed: true },
          { item: '機殼', oldVal: 'Cooler Master CM 690 III', newVal: 'JONSBO X400', note: '寬敞中塔空間，完整容納 280 厚排水冷與鎧甲', changed: true },
          { item: '風扇', oldVal: 'CM 12cm×1(後)、20cm×1(前)', newVal: 'ZA-360 反×2(側/下) + ZA-240 正×1(後)', note: '一體式風扇統一視覺，強化進排氣風道', changed: true },
        ],
        budgetTotal: 'NT$ 75,308',
        budgetFootnote: '* 註：總金額涵蓋所有硬體升級階段（含使用者自費的 v6.5 記憶體 $9,850 與 v7.0 機殼／風扇 $6,750）；原 PDF 後記曾試算若 4.0 直接到位可省下約 $6,092 學習成本。',
        budgetCategories: [
          {
            key: 'core',
            label: '核心與顯示',
            amount: 'NT$ 30,526',
            pct: 40.5,
            colorClass: 'bg-accent text-white',
            borderClass: 'border-accent',
            textAccent: 'text-accent',
            items: [
              { name: 'RX 9060 XT 16GB OC', price: '$13,590' },
              { name: 'Intel i5-14600K', price: '$9,836' },
              { name: 'Intel i5-12400F', price: '$3,650' },
              { name: 'GTX 1660 Ti 6GB (v1.0)', price: '$3,450' },
            ],
          },
          {
            key: 'platform',
            label: '主板 / 記憶體 / 儲存 / 擴充',
            amount: 'NT$ 26,066',
            pct: 34.6,
            colorClass: 'bg-ink text-paper',
            borderClass: 'border-ink',
            textAccent: 'text-ink',
            items: [
              { name: 'Trident Z RGB 3600 32G', price: '$9,850' },
              { name: 'TUF B760M-PLUS WIFI D4', price: '$4,990' },
              { name: 'ThunderboltEX4 擴充卡', price: '$3,490' },
              { name: 'Crucial T500 Gen4 1TB', price: '$2,688' },
              { name: 'Crucial P3 + 散熱片', price: '$2,049' },
              { name: '其他 DDR4 / USB 網卡', price: '$2,699' },
            ],
          },
          {
            key: 'chassis',
            label: '機殼 / 電源 / 散熱與風扇',
            amount: 'NT$ 18,716',
            pct: 24.9,
            colorClass: 'bg-[#7A7A72] text-paper',
            borderClass: 'border-[#7A7A72]',
            textAccent: 'text-muted',
            items: [
              { name: 'JONSBO X400 機殼', price: '$3,990' },
              { name: 'TUF GAMING 750G 電供', price: '$3,490' },
              { name: 'ARCTIC 280 水冷', price: '$3,290' },
              { name: 'ZA-360×2 + ZA-240', price: '$2,770' },
              { name: 'AP201 + DK353 機殼', price: '$2,789' },
              { name: 'PS120 / CR-1400 / 風扇', price: '$2,172' },
            ],
          },
        ],
      },

      weishi: {
        id: 'weishi',
        name: '微時',
        lineage: 'ARCHIVE 05 · 黑龍 > 龍時 > 微時',
        sub: '原：黑龍／龍時 / 七萬元高階主力機的低調美學與靜音進化誌',
        desc: '2024 年七月底重金打造的七萬元主力機「黑龍」。歷經水冷新品不良驚魂、Fractal Design Epoch 機殼換裝、黃燈除錯與風扇共鳴排查，最終結合貓頭鷹黑化風扇進化為極致靜音低調的「微時」。',
        spanLabel: '總跨度',
        spanVal: '2024/7 — 2026/3',
        spanSub: '跨年度旗艦主力機紀錄',
        costVal: 'NT$ 7,877',
        costSub: '1.0 機殼與風扇 $5,110 + 1.5 貓頭鷹 $2,767',
        shiftVal: 'MSI 100P → Fractal Design Epoch',
        shiftSub: '240 水冷 → PS120 改裝 NF-A12x25 雙風扇',
        notesIntro: '這是一台「原本效能就已經到頂，重心轉向美學、風道與靜音調校」的旗艦主力機。記錄了水冷新品不良的虛驚、高鎧甲記憶體的干涉危機，以及風扇共鳴異音的精準排查。',
        diffColOld: '2024 原始配置（黑龍）',
        diffColNew: '2026 微時完全體（v1.5）',
        versions: [
          {
            id: '0.0',
            shortLabel: '原始配置・黑龍',
            date: '2024 / 07',
            cost: 'NT$ 0（基準 / 原價約 7 萬）',
            bg: '2024 年七月底重金打造的高階電競與 AI 訓練主力機，預期比酷碼使用更長久，體驗相當滿意。',
            log: '取得主機不到一個月遇到 CPU 頻繁過熱，正值 Intel 13–14 代縮缸事件人心惶惶；最終確認為原配 MSI MAG CORELIQUID 280R V2 水泵不良，更換為 Xigmatek Frozr-O II 240 LCD 後徹底解決。',
            specs: [
              { key: 'CPU', val: 'Intel i7-14700F', status: 'base', price: '' },
              { key: '顯示卡', val: 'MSI RTX 4070 Ti SUPER 16G EXPERT', status: 'base', price: '' },
              { key: '主機板', val: 'MSI MAG B760M MORTAR WIFI II', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG LANCER BLADE RGB DDR5 6000 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', status: 'base', price: '' },
              { key: '儲存碟', val: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', status: 'base', price: '' },
              { key: '電供', val: 'MSI MPG A850G PCIE5', status: 'base', price: '' },
              { key: '散熱器', val: 'Xigmatek Frozr-O II 240 LCD', status: 'base', price: '' },
              { key: '機殼', val: 'MSI MPG VELOX 100P AIRFLOW', status: 'base', price: '' },
              { key: '風扇', val: '機殼預裝前 3 後 1', status: 'base', price: '' },
            ],
          },
          {
            id: '1.0',
            shortLabel: '龍時・Epoch 換裝',
            date: '2026/3/4 — 3/12',
            cost: 'NT$ 5,110',
            bg: '硬體效能無變動，純粹換換病發作，將機殼換成關注許久的 Fractal Design Epoch（中文意為時代），因此改名為「龍時」。',
            log: '搬家時遇水冷排撞到記憶體散熱鎧甲，緊急改裝酷龍汰換的 PS120 塔散；點亮時亮黃燈，重裝 CPU 與散熱器後解決。3/8 移除造成共鳴嗡嗡聲的頂部 TL-C12C；3/12 將塔散風扇改裝為 Momentum 12 並以 Fan Control 校準轉速。',
            specs: [
              { key: 'CPU', val: 'Intel i7-14700F', status: 'base', price: '' },
              { key: '顯示卡', val: 'MSI RTX 4070 Ti SUPER 16G EXPERT', status: 'base', price: '' },
              { key: '主機板', val: 'MSI MAG B760M MORTAR WIFI II', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG LANCER BLADE RGB DDR5 6000 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', status: 'base', price: '' },
              { key: '儲存碟', val: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', status: 'base', price: '' },
              { key: '電供', val: 'MSI MPG A850G PCIE5', status: 'base', price: '' },
              { key: '散熱器', val: 'Thermalright Phantom Spirit 120（流用）', status: 'upgraded', price: '' },
              { key: '機殼', val: 'Fractal Design Epoch', status: 'upgraded', price: '$3,590' },
              { key: '風扇', val: 'Momentum 12×3(前)、×1(後)、×2(加購) [$760×2]、TL-C12C×1(上)', status: 'upgraded', price: '$1,520' },
            ],
          },
          {
            id: '1.5',
            shortLabel: '微時・貓頭鷹黑化',
            date: '2026 / 03 / 25',
            cost: 'NT$ 2,767',
            bg: '為預防夏季室溫升高，購入兩顆全黑化貓頭鷹 Noctua NF-A12x25 PWM chromax.black.swap 改裝 PS120 塔散風扇，搭配 NA-SC1S 分接線，正式定名「微時」。',
            log: '汰換下來的 Momentum 12 移至機殼頂部協助排熱，形成「三進二出」風道。實測待機 28–32°C、遊戲 56–61°C，噪音表現與原先極度安靜的 Momentum 12 幾乎無差別，但全黑化質感與 Epoch 絕配。',
            specs: [
              { key: 'CPU', val: 'Intel i7-14700F', status: 'base', price: '' },
              { key: '顯示卡', val: 'MSI RTX 4070 Ti SUPER 16G EXPERT', status: 'base', price: '' },
              { key: '主機板', val: 'MSI MAG B760M MORTAR WIFI II', status: 'base', price: '' },
              { key: '記憶體', val: 'ADATA XPG LANCER BLADE RGB DDR5 6000 16GB×2', status: 'base', price: '' },
              { key: '系統碟', val: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', status: 'base', price: '' },
              { key: '儲存碟', val: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', status: 'base', price: '' },
              { key: '電供', val: 'MSI MPG A850G PCIE5', status: 'base', price: '' },
              { key: '散熱器', val: 'PS120 [改裝 NF-A12x25 chromax.black×2]', status: 'upgraded', price: '$2,450' },
              { key: '線材配件', val: 'Noctua NA-SC1S (2入) 分接線', status: 'added', price: '$317' },
              { key: '機殼', val: 'Fractal Design Epoch', status: 'base', price: '' },
              { key: '風扇', val: 'Momentum 12×3(前)、×1(後)、×1(上)', status: 'upgraded', price: '' },
            ],
          },
        ],
        episodes: [
          {
            code: 'EPISODE 01',
            title: '虛驚一場的縮缸疑雲（MSI 280R V2 水冷新品不良）',
            body: [
              '2024 年組裝黑龍不到一個月便出現 CPU 頻繁過熱，當時適逢 Intel 13–14 代縮缸事件，一度非常擔心自己中招。',
              '多方排查後才發現元凶是原配水冷 MSI MAG CORELIQUID 280R V2 水泵頭新品不良、無法導熱，更換為 Xigmatek Frozr-O II 240 LCD 後溫度立即恢復正常。',
            ],
          },
          {
            code: 'EPISODE 02',
            title: 'Epoch 搬家雙重危機（冷排撞記憶體與黃燈開機失敗）',
            body: [
              '移機進 Fractal Design Epoch 時，最後一步才發現 240 水冷排會與高度偏高的 XPG 記憶體散熱鎧甲相撞，情急下只能先換裝酷龍汰換的 PS120 塔散化解。',
              '首次開機竟亮起代表記憶體異常的黃燈無法點亮。交叉測試槽位後研判為搬移時 CPU 移位或散熱器壓力偏移導致記憶體控制器接觸不良，重裝 CPU 與散熱器後順利點亮。',
            ],
          },
          {
            code: 'EPISODE 03',
            title: '共鳴異音排查與貓頭鷹 NF-A12x25 實測心得',
            body: [
              '1.0 完工後出現微小的規律嗡嗡聲，測試確認是頂部利民 TL-C12C 與其他風扇產生共鳴所致，拆除後即恢復寧靜；以 Fan Control 校準後待機轉速約 350–780 rpm、遊戲 880–1200 rpm。',
              '1.5 版將塔散風扇進一步升級為全黑化貓頭鷹 NF-A12x25，並將 Momentum 12 移至頂部組成三進二出風道。實測溫度與噪音幾乎與更換前一致——不是貓頭鷹不夠強，而是 Epoch + Momentum 12 本身就已經非常安靜。',
            ],
          },
        ],
        diff: [
          { item: 'CPU', oldVal: 'Intel i7-14700F', newVal: 'Intel i7-14700F', note: '旗艦核心沿用，穩定服役', changed: false },
          { item: '顯示卡', oldVal: 'MSI RTX 4070 Ti SUPER 16G EXPERT', newVal: 'MSI RTX 4070 Ti SUPER 16G EXPERT', note: '高質感金屬外殼旗艦獨顯', changed: false },
          { item: '主機板', oldVal: 'MSI MAG B760M MORTAR WIFI II', newVal: 'MSI MAG B760M MORTAR WIFI II', note: '沿用高規 M-ATX 基底', changed: false },
          { item: '記憶體', oldVal: 'XPG LANCER BLADE RGB DDR5 6000 32G', newVal: 'XPG LANCER BLADE RGB DDR5 6000 32G', note: '高鎧甲設計，成為後續捨棄頂置水冷的契機', changed: false },
          { item: '系統碟', oldVal: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', newVal: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', note: '旗艦 Gen4 高速 SSD 沿用', changed: false },
          { item: '儲存碟', oldVal: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', newVal: 'KIOXIA Exceria Pro 1TB Gen4 M.2 SSD', note: '雙 1TB 高速配置', changed: false },
          { item: '電供', oldVal: 'MSI MPG A850G PCIE5', newVal: 'MSI MPG A850G PCIE5', note: '850W ATX3.0 充足供電餘裕', changed: false },
          { item: '散熱器', oldVal: 'Xigmatek Frozr-O II 240 LCD', newVal: 'PS120 [改裝 NF-A12x25×2]', note: '水冷改雙塔風冷配全黑化貓頭鷹扇，待機 28–32°C', changed: true },
          { item: '線材配件', oldVal: '無', newVal: 'Noctua NA-SC1S (2入) 分接線', note: '提升塔散雙風扇走線與安裝質感', changed: true },
          { item: '機殼', oldVal: 'MSI MPG VELOX 100P AIRFLOW', newVal: 'Fractal Design Epoch', note: '低調內斂北歐風格，極致靜音與風道表現', changed: true },
          { item: '風扇', oldVal: '機殼預裝前 3 後 1', newVal: 'Momentum 12×3(前)、×1(後)、×1(上)', note: '三進二出靜音風道，消除共鳴異音', changed: true },
        ],
        budgetTotal: 'NT$ 7,877',
        budgetFootnote: '* 註：原始組裝價格約 NT$ 70,000（未計入升級總額）；1.0 改裝使用之 PS120 塔散為「酷龍」汰換流用（$0）。',
        budgetCategories: [
          {
            key: 'chassis',
            label: '機殼升級',
            amount: 'NT$ 3,590',
            pct: 45.6,
            colorClass: 'bg-ink text-paper',
            borderClass: 'border-ink',
            textAccent: 'text-ink',
            items: [
              { name: 'Fractal Design Epoch 機殼', price: '$3,590' },
            ],
          },
          {
            key: 'cooling',
            label: '風扇 / 散熱與線材',
            amount: 'NT$ 4,287',
            pct: 54.4,
            colorClass: 'bg-accent text-white',
            borderClass: 'border-accent',
            textAccent: 'text-accent',
            items: [
              { name: 'NF-A12x25 chromax.black×2', price: '$2,450' },
              { name: 'Momentum 12cm 風扇×2', price: '$1,520' },
              { name: 'Noctua NA-SC1S 分接線', price: '$317' },
            ],
          },
        ],
      },
    };

    // 全域狀態
    let currentMachineKey = 'shibing';
    let currentVersionIndex = 0;
    let diffOnlyChanged = false;

    // DOM 參照
    const fleetTabs = document.querySelectorAll('.fleet-tab');
    const heroPanel = document.getElementById('hero-machine-panel');
    const timelineTabsEl = document.getElementById('timeline-tabs');
    const timelineFadeLeft = document.getElementById('timeline-fade-left');
    const timelineFadeRight = document.getElementById('timeline-fade-right');
    const timelinePanel = document.getElementById('timeline-panel');
    const specList = document.getElementById('spec-list');
    const specCount = document.getElementById('spec-count');
    const noteDate = document.getElementById('note-date');
    const noteCost = document.getElementById('note-cost');
    const noteTitle = document.getElementById('note-title');
    const noteBg = document.getElementById('note-bg');
    const noteLog = document.getElementById('note-log');
    const prevBtn = document.getElementById('prev-version-btn');
    const nextBtn = document.getElementById('next-version-btn');
    const versionIndicator = document.getElementById('version-indicator');
    const accordionContainer = document.getElementById('accordion-container');
    const diffTbody = document.getElementById('diff-tbody');
    const filterAllBtn = document.getElementById('filter-all');
    const filterChangedBtn = document.getElementById('filter-changed');
    const budgetBar = document.getElementById('budget-bar');
    const budgetCards = document.getElementById('budget-cards');
    const hoverLabel = document.getElementById('budget-hover-label');
    const hoverValue = document.getElementById('budget-hover-value');

    // 重新觸發淡入動畫
    function replayEnter(el) {
      el.classList.remove('panel-enter');
      void el.offsetWidth;
      el.classList.add('panel-enter');
    }

    // 動態更新時間軸左右漸層遮罩
    function updateTimelineFades() {
      const { scrollLeft, scrollWidth, clientWidth } = timelineTabsEl;
      const canScrollLeft = scrollLeft > 2;
      const canScrollRight = scrollLeft + clientWidth < scrollWidth - 2;
      timelineFadeLeft.style.opacity = canScrollLeft ? '1' : '0';
      timelineFadeRight.style.opacity = canScrollRight ? '1' : '0';
    }

    timelineTabsEl.addEventListener('scroll', updateTimelineFades, { passive: true });
    window.addEventListener('resize', updateTimelineFades);

    // 渲染主機所有區塊
    function renderMachine(machineKey) {
      currentMachineKey = machineKey;
      currentVersionIndex = 0;
      const m = FLEET_DATA[machineKey];

      // 更新頂部切換標籤樣式
      fleetTabs.forEach((btn) => {
        const active = btn.dataset.machine === machineKey;
        btn.setAttribute('aria-selected', active ? 'true' : 'false');
        btn.classList.toggle('bg-ink', active);
        btn.classList.toggle('text-paper', active);
        btn.classList.toggle('border-ink', active);
        btn.classList.toggle('border-line', !active);
        btn.classList.toggle('text-muted', !active);
        btn.classList.toggle('hover:text-ink', !active);
        btn.classList.toggle('hover:border-ink', !active);
      });

      // 更新 Hero
      document.getElementById('hero-lineage').textContent = m.lineage;
      document.getElementById('hero-name').textContent = m.name;
      document.getElementById('hero-sub').textContent = m.sub;
      document.getElementById('hero-desc').textContent = m.desc;
      document.getElementById('hero-span-label').textContent = m.spanLabel;
      document.getElementById('hero-span-val').textContent = m.spanVal;
      document.getElementById('hero-span-sub').textContent = m.spanSub;
      document.getElementById('hero-cost-val').textContent = m.costVal;
      document.getElementById('hero-cost-sub').textContent = m.costSub;
      document.getElementById('hero-shift-val').textContent = m.shiftVal;
      document.getElementById('hero-shift-sub').textContent = m.shiftSub;
      replayEnter(heroPanel);

      // 生成時間軸 Tab
      timelineTabsEl.innerHTML = m.versions
        .map(
          (v, idx) => `
          <button
            type="button"
            role="tab"
            aria-selected="${idx === 0 ? 'true' : 'false'}"
            data-version="${idx}"
            class="timeline-tab pb-3.5 text-left shrink-0 cursor-pointer focus:outline-none ${idx === 0 ? 'text-ink font-medium' : 'text-muted hover:text-ink'}"
          >
            <span class="font-mono text-[11px] block mb-0.5 tabular-nums ${idx === 0 ? 'text-accent' : ''}">v${v.id}</span>
            <span class="text-sm whitespace-nowrap">${v.shortLabel}</span>
          </button>
        `
        )
        .join('');

      timelineTabsEl.querySelectorAll('.timeline-tab').forEach((tab) => {
        tab.addEventListener('click', () => {
          renderVersion(parseInt(tab.dataset.version, 10));
        });
      });

      renderVersion(0);
      requestAnimationFrame(updateTimelineFades);

      // 渲染施工實錄 Accordion
      document.getElementById('notes-intro').textContent = m.notesIntro;
      accordionContainer.innerHTML = m.episodes
        .map(
          (ep, idx) => `
          <div class="accordion-item border-b border-line" data-open="${idx === 0 ? 'true' : 'false'}">
            <button type="button" class="accordion-trigger w-full py-5 flex items-start justify-between gap-4 text-left cursor-pointer group focus:outline-none">
              <div>
                <span class="font-mono text-[11px] ${idx === 0 ? 'text-accent' : 'text-muted'} tracking-wider block mb-1">${ep.code}</span>
                <span class="text-base sm:text-lg font-medium text-ink group-hover:text-accent transition-colors">${ep.title}</span>
              </div>
              <span class="accordion-icon font-mono text-xl text-muted leading-none mt-1 shrink-0">+</span>
            </button>
            <div class="accordion-content">
              <div class="accordion-inner">
                <div class="pb-6 pr-2 sm:pr-8 text-sm leading-[1.9] text-muted space-y-3">
                  ${ep.body.map((p) => `<p>${p}</p>`).join('')}
                </div>
              </div>
            </div>
          </div>
        `
        )
        .join('');

      accordionContainer.querySelectorAll('.accordion-trigger').forEach((btn) => {
        btn.addEventListener('click', () => {
          const item = btn.closest('.accordion-item');
          const isOpen = item.getAttribute('data-open') === 'true';
          item.setAttribute('data-open', isOpen ? 'false' : 'true');
        });
      });

      // 渲染對比表
      document.getElementById('diff-col-old').textContent = m.diffColOld;
      document.getElementById('diff-col-new').textContent = m.diffColNew;
      renderDiff();

      // 渲染預算結構
      renderBudget(m);
    }

    // 渲染單一版本時間軸內容
    function renderVersion(index) {
      currentVersionIndex = index;
      const m = FLEET_DATA[currentMachineKey];
      const data = m.versions[index];

      const tabs = timelineTabsEl.querySelectorAll('.timeline-tab');
      tabs.forEach((tab, i) => {
        const active = i === index;
        tab.setAttribute('aria-selected', active ? 'true' : 'false');
        tab.classList.toggle('text-ink', active);
        tab.classList.toggle('font-medium', active);
        tab.classList.toggle('text-muted', !active);
        const verSpan = tab.querySelector('span:first-child');
        verSpan.classList.toggle('text-accent', active);
        if (active) {
          tab.scrollIntoView({ behavior: 'smooth', inline: 'center', block: 'nearest' });
        }
      });

      setTimeout(updateTimelineFades, 320);

      replayEnter(timelinePanel);

      specCount.textContent = `${data.specs.length} 項`;
      specList.innerHTML = data.specs
        .map((s) => {
          const isChanged = s.status === 'upgraded' || s.status === 'added';
          const badgeText = s.status === 'upgraded' ? '↑ 升級' : s.status === 'added' ? '+ 新增' : '';
          const rowBorder = isChanged
            ? 'border-l-2 border-l-accent pl-3.5 bg-surface/60'
            : 'border-l-2 border-l-transparent pl-3.5';
          const textTone = isChanged ? 'text-ink font-medium' : 'text-muted';
          const priceHtml = s.price
            ? `<span class="font-mono text-[11px] tabular-nums ${isChanged ? 'text-accent' : 'text-muted'}">${s.price}</span>`
            : '';
          const badgeHtml = badgeText
            ? `<span class="font-mono text-[10px] tracking-wider px-1.5 py-0.5 border border-accent text-accent rounded-[1px]">${badgeText}</span>`
            : '';

          return `
            <div class="py-3 pr-2 grid grid-cols-1 sm:grid-cols-12 gap-1 sm:gap-3 items-baseline transition-colors ${rowBorder}">
              <span class="sm:col-span-3 font-mono text-[11px] uppercase tracking-wide text-muted">${s.key}</span>
              <div class="sm:col-span-9 flex flex-wrap items-baseline justify-between gap-2">
                <span class="font-mono text-[13px] leading-snug ${textTone}">${s.val}</span>
                <div class="flex items-center gap-2 shrink-0">
                  ${badgeHtml}
                  ${priceHtml}
                </div>
              </div>
            </div>
          `;
        })
        .join('');

      noteDate.textContent = data.date;
      noteCost.textContent = data.cost;
      noteTitle.textContent = `v${data.id} ${data.shortLabel}`;
      noteBg.textContent = data.bg;
      noteLog.textContent = data.log;

      versionIndicator.textContent = `0${index + 1} / 0${m.versions.length}`;
      prevBtn.disabled = index === 0;
      nextBtn.disabled = index === m.versions.length - 1;
    }

    // 渲染新舊對比表
    function renderDiff() {
      const m = FLEET_DATA[currentMachineKey];
      const rows = diffOnlyChanged ? m.diff.filter((d) => d.changed) : m.diff;
      diffTbody.innerHTML = rows
        .map((d) => {
          const highlight = d.changed ? 'text-ink font-medium' : 'text-muted';
          const dot = d.changed
            ? '<span class="inline-block w-1.5 h-1.5 bg-accent mr-2 align-middle"></span>'
            : '<span class="inline-block w-1.5 h-1.5 bg-line mr-2 align-middle"></span>';
          return `
            <tr class="hover:bg-surface/50 transition-colors">
              <td class="py-3.5 pr-4 font-mono text-xs text-ink whitespace-nowrap">${dot}${d.item}</td>
              <td class="py-3.5 px-4 font-mono text-xs text-muted">${d.oldVal}</td>
              <td class="py-3.5 px-4 font-mono text-xs ${highlight}">${d.newVal}</td>
              <td class="py-3.5 pl-4 text-xs text-muted leading-relaxed">${d.note}</td>
            </tr>
          `;
        })
        .join('');
    }

    // 渲染預算結構長條圖與細項
    function renderBudget(m) {
      document.getElementById('budget-total').textContent = m.budgetTotal;
      document.getElementById('budget-footnote').textContent = m.budgetFootnote;
      hoverLabel.textContent = '滑鼠移至下方色塊檢視各類別佔比';
      hoverValue.textContent = '100.0%';

      // 長條圖
      budgetBar.innerHTML = m.budgetCategories
        .filter((cat) => cat.pct > 0)
        .map(
          (cat, i, arr) => `
          <button
            type="button"
            data-cat="${cat.key}"
            style="width: ${cat.pct}%;"
            class="budget-seg h-full ${cat.colorClass} flex items-center justify-center font-mono text-[11px] font-medium tabular-nums cursor-pointer focus:outline-none ${i < arr.length - 1 ? 'border-r border-paper/40' : ''}"
            aria-label="${cat.label} ${cat.amount}"
          >
            <span class="hidden sm:inline">${cat.pct}%</span>
          </button>
        `
        )
        .join('');

      // 網格欄數依類別數自動調整
      budgetCards.className = `grid grid-cols-1 ${m.budgetCategories.length === 2 ? 'md:grid-cols-2' : 'md:grid-cols-3'} gap-6 md:gap-8`;
      budgetCards.innerHTML = m.budgetCategories
        .map(
          (cat) => `
          <div class="budget-card border-t-2 ${cat.borderClass} pt-4 transition-opacity duration-200" data-cat="${cat.key}">
            <div class="flex items-baseline justify-between mb-3">
              <h4 class="text-sm font-medium text-ink">${cat.label}</h4>
              <span class="font-mono text-xs ${cat.textAccent} tabular-nums font-medium">${cat.pct}%</span>
            </div>
            <p class="font-mono text-lg text-ink tabular-nums mb-4">${cat.amount}</p>
            <ul class="space-y-2 text-xs font-mono text-muted border-t border-line pt-3">
              ${cat.items
                .map(
                  (it) => `
                  <li class="flex justify-between gap-2">
                    <span>${it.name}</span>
                    <span class="text-ink tabular-nums shrink-0">${it.price}</span>
                  </li>
                `
                )
                .join('')}
            </ul>
          </div>
        `
        )
        .join('');

      const segs = budgetBar.querySelectorAll('.budget-seg');
      const cards = budgetCards.querySelectorAll('.budget-card');

      function highlight(key) {
        if (!key) {
          segs.forEach((el) => el.classList.remove('dimmed'));
          cards.forEach((el) => el.classList.remove('opacity-35'));
          hoverLabel.textContent = '滑鼠移至下方色塊檢視各類別佔比';
          hoverValue.textContent = '100.0%';
          return;
        }
        const target = m.budgetCategories.find((c) => c.key === key);
        segs.forEach((el) => el.classList.toggle('dimmed', el.dataset.cat !== key));
        cards.forEach((el) => el.classList.toggle('opacity-35', el.dataset.cat !== key));
        hoverLabel.textContent = `${target.label}（${target.items.map((i) => i.name).join(' + ')}）`;
        hoverValue.textContent = `${target.amount} · ${target.pct}%`;
      }

      segs.forEach((el) => {
        el.addEventListener('mouseenter', () => highlight(el.dataset.cat));
        el.addEventListener('focus', () => highlight(el.dataset.cat));
        el.addEventListener('mouseleave', () => highlight(null));
        el.addEventListener('blur', () => highlight(null));
      });
      cards.forEach((el) => {
        el.addEventListener('mouseenter', () => highlight(el.dataset.cat));
        el.addEventListener('mouseleave', () => highlight(null));
      });
    }

    // 綁定頂部主機切換
    fleetTabs.forEach((btn) => {
      btn.addEventListener('click', () => {
        if (btn.dataset.machine !== currentMachineKey) {
          renderMachine(btn.dataset.machine);
        }
      });
    });

    // 綁定時間軸前後按鈕與鍵盤左右鍵
    prevBtn.addEventListener('click', () => {
      if (currentVersionIndex > 0) renderVersion(currentVersionIndex - 1);
    });

    nextBtn.addEventListener('click', () => {
      const len = FLEET_DATA[currentMachineKey].versions.length;
      if (currentVersionIndex < len - 1) renderVersion(currentVersionIndex + 1);
    });

    document.addEventListener('keydown', (e) => {
      if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
      const len = FLEET_DATA[currentMachineKey].versions.length;
      if (e.key === 'ArrowRight' && currentVersionIndex < len - 1) {
        renderVersion(currentVersionIndex + 1);
      } else if (e.key === 'ArrowLeft' && currentVersionIndex > 0) {
        renderVersion(currentVersionIndex - 1);
      }
    });

    // 綁定對比表篩選
    function setDiffFilter(onlyChanged) {
      diffOnlyChanged = onlyChanged;
      if (onlyChanged) {
        filterChangedBtn.classList.add('bg-ink', 'text-paper');
        filterChangedBtn.classList.remove('text-muted', 'hover:text-ink');
        filterAllBtn.classList.remove('bg-ink', 'text-paper');
        filterAllBtn.classList.add('text-muted', 'hover:text-ink');
      } else {
        filterAllBtn.classList.add('bg-ink', 'text-paper');
        filterAllBtn.classList.remove('text-muted', 'hover:text-ink');
        filterChangedBtn.classList.remove('bg-ink', 'text-paper');
        filterChangedBtn.classList.add('text-muted', 'hover:text-ink');
      }
      renderDiff();
    }

    filterAllBtn.addEventListener('click', () => setDiffFilter(false));
    filterChangedBtn.addEventListener('click', () => setDiffFilter(true));

    // 初始化渲染 01 / 石並
    renderMachine('shibing');
  </script>
</body>
</html>
