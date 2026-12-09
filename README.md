# index.html
İngils dili luget interaktiv oyun
<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LinguaAZ — Duolingo Tərzində İngilis Söz Oyunu</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    html, body { margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      background-color: #f7f9fc;
      color: #3c3c3c;
      -webkit-tap-highlight-color: transparent;
      line-height: 1.5;
    }
    button, input, select { font-family: inherit; }
    button { cursor: pointer; border: none; background: transparent; padding: 0; }
    h1, h2, h3, p, ul { margin: 0; }
    ul { list-style: none; padding: 0; }

    /* Layout & Spacing Utilities (Self-Contained, Zero CDN) */
    .min-h-screen { min-height: 100vh; }
    .min-h-\[75vh\] { min-height: 75vh; }
    .flex { display: flex; }
    .inline-block { display: inline-block; }
    .grid { display: grid; }
    .hidden { display: none !important; }
    .flex-col { flex-direction: column; }
    .flex-wrap { flex-wrap: wrap; }
    .flex-1 { flex: 1 1 0%; }
    .shrink-0 { flex-shrink: 0; }
    .items-center { align-items: center; }
    .items-start { align-items: flex-start; }
    .justify-between { justify-content: space-between; }
    .justify-center { justify-content: center; }
    .justify-end { justify-content: flex-end; }
    .self-start { align-self: flex-start; }
    .grid-cols-1 { grid-template-columns: repeat(1, minmax(0, 1fr)); }
    .grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .col-span-full { grid-column: 1 / -1; }

    .gap-1\.5 { gap: 0.375rem; }
    .gap-2 { gap: 0.5rem; }
    .gap-2\.5 { gap: 0.625rem; }
    .gap-3 { gap: 0.75rem; }
    .gap-4 { gap: 1rem; }
    .space-y-1\.5 > * + * { margin-top: 0.375rem; }
    .space-y-2\.5 > * + * { margin-top: 0.625rem; }
    .space-y-3 > * + * { margin-top: 0.75rem; }
    .space-y-4 > * + * { margin-top: 1rem; }
    .space-y-6 > * + * { margin-top: 1.5rem; }

    .sticky { position: sticky; }
    .top-0 { top: 0; }
    .z-30 { z-index: 30; }
    .overflow-hidden { overflow: hidden; }
    .cursor-pointer { cursor: pointer; }

    .w-full { width: 100%; }
    .w-6 { width: 1.5rem; }
    .w-7 { width: 1.75rem; }
    .w-10 { width: 2.5rem; }
    .w-12 { width: 3rem; }
    .w-16 { width: 4rem; }
    .h-4 { height: 1rem; }
    .h-6 { height: 1.5rem; }
    .h-7 { height: 1.75rem; }
    .h-10 { height: 2.5rem; }
    .h-12 { height: 3rem; }
    .h-16 { height: 4rem; }
    .h-full { height: 100%; }
    .max-w-3xl { max-width: 48rem; }
    .max-w-xl { max-width: 36rem; }
    .max-w-md { max-width: 28rem; }
    .mx-auto { margin-left: auto; margin-right: auto; }

    .p-2 { padding: 0.5rem; }
    .p-2\.5 { padding: 0.625rem; }
    .p-4 { padding: 1rem; }
    .p-5 { padding: 1.25rem; }
    .px-1 { padding-left: 0.25rem; padding-right: 0.25rem; }
    .px-2 { padding-left: 0.5rem; padding-right: 0.5rem; }
    .px-2\.5 { padding-left: 0.625rem; padding-right: 0.625rem; }
    .px-3 { padding-left: 0.75rem; padding-right: 0.75rem; }
    .px-4 { padding-left: 1rem; padding-right: 1rem; }
    .px-5 { padding-left: 1.25rem; padding-right: 1.25rem; }
    .px-7 { padding-left: 1.75rem; padding-right: 1.75rem; }
    .px-8 { padding-left: 2rem; padding-right: 2rem; }
    .py-0\.5 { padding-top: 0.125rem; padding-bottom: 0.125rem; }
    .py-1 { padding-top: 0.25rem; padding-bottom: 0.25rem; }
    .py-1\.5 { padding-top: 0.375rem; padding-bottom: 0.375rem; }
    .py-2 { padding-top: 0.5rem; padding-bottom: 0.5rem; }
    .py-2\.5 { padding-top: 0.625rem; padding-bottom: 0.625rem; }
    .py-3 { padding-top: 0.75rem; padding-bottom: 0.75rem; }
    .py-3\.5 { padding-top: 0.875rem; padding-bottom: 0.875rem; }
    .py-6 { padding-top: 1.5rem; padding-bottom: 1.5rem; }
    .py-8 { padding-top: 2rem; padding-bottom: 2rem; }
    .pt-4 { padding-top: 1rem; }

    .mt-0\.5 { margin-top: 0.125rem; }
    .mt-1 { margin-top: 0.25rem; }
    .mt-1\.5 { margin-top: 0.375rem; }
    .mt-2 { margin-top: 0.5rem; }
    .mt-6 { margin-top: 1.5rem; }
    .mb-1\.5 { margin-bottom: 0.375rem; }
    .mb-2 { margin-bottom: 0.5rem; }
    .mb-4 { margin-bottom: 1rem; }
    .mb-5 { margin-bottom: 1.25rem; }
    .mb-6 { margin-bottom: 1.5rem; }

    .rounded-md { border-radius: 0.375rem; }
    .rounded-lg { border-radius: 0.5rem; }
    .rounded-xl { border-radius: 0.75rem; }
    .rounded-2xl { border-radius: 1rem; }
    .rounded-full { border-radius: 9999px; }

    .border-2 { border: 2px solid transparent; }
    .border-t-2 { border-top: 2px solid transparent; }
    .border-b-2 { border-bottom: 2px solid transparent; }
    .border-slate-200 { border-color: #e2e8f0; }
    .border-slate-300 { border-color: #cbd5e1; }
    .border-amber-300 { border-color: #fcd34d; }
    .border-rose-200 { border-color: #fecdd3; }
    .border-rose-300 { border-color: #fda4af; }
    .border-\[\#1e3a8a\] { border-color: #1e3a8a; }
    .border-\[\#84d8ff\] { border-color: #84d8ff; }

    .bg-white { background-color: #ffffff; }
    .bg-white\/20 { background-color: rgba(255, 255, 255, 0.2); }
    .bg-slate-100 { background-color: #f1f5f9; }
    .bg-slate-200 { background-color: #e2e8f0; }
    .bg-rose-50 { background-color: #fff1f2; }
    .bg-\[\#1e3a8a\] { background-color: #1e3a8a; }
    .bg-\[\#dbeafe\] { background-color: #dbeafe; }
    .bg-\[\#ddf4ff\] { background-color: #ddf4ff; }
    .bg-\[\#ffdfe0\] { background-color: #ffdfe0; }
    .bg-gradient-to-r { background-image: linear-gradient(to right, #1e3a8a, #172554); }

    .text-white { color: #ffffff; }
    .text-white\/90 { color: rgba(255, 255, 255, 0.9); }
    .text-slate-400 { color: #94a3b8; }
    .text-slate-500 { color: #64748b; }
    .text-slate-600 { color: #475569; }
    .text-slate-700 { color: #334155; }
    .text-slate-800 { color: #1e293b; }
    .text-amber-500 { color: #f59e0b; }
    .text-amber-600 { color: #d97706; }
    .text-rose-500 { color: #f43f5e; }
    .text-\[\#1e3a8a\] { color: #1e3a8a; }
    .text-\[\#172554\] { color: #172554; }
    .text-\[\#1899d6\] { color: #1899d6; }
    .text-\[\#1cb0f6\] { color: #1cb0f6; }
    .text-\[\#ea2b2b\] { color: #ea2b2b; }

    .text-xs { font-size: 0.75rem; line-height: 1rem; }
    .text-sm { font-size: 0.875rem; line-height: 1.25rem; }
    .text-base { font-size: 1rem; line-height: 1.5rem; }
    .text-lg { font-size: 1.125rem; line-height: 1.75rem; }
    .text-xl { font-size: 1.25rem; line-height: 1.75rem; }
    .text-2xl { font-size: 1.5rem; line-height: 2rem; }
    .text-3xl { font-size: 1.875rem; line-height: 2.25rem; }
    .text-4xl { font-size: 2.25rem; line-height: 2.5rem; }
    .text-6xl { font-size: 3.75rem; line-height: 1; }

    .font-semibold { font-weight: 600; }
    .font-bold { font-weight: 700; }
    .font-extrabold { font-weight: 800; }
    .font-black { font-weight: 900; }
    .uppercase { text-transform: uppercase; }
    .tracking-tight { letter-spacing: -0.025em; }
    .tracking-wide { letter-spacing: 0.025em; }
    .tracking-wider { letter-spacing: 0.05em; }
    .tracking-widest { letter-spacing: 0.1em; }
    .leading-none { line-height: 1; }
    .leading-snug { line-height: 1.375; }
    .text-left { text-align: left; }
    .text-center { text-align: center; }

    .shadow-\[0_3px_0_\#172554\] { box-shadow: 0 3px 0 #172554; }
    .shadow-\[0_4px_0_\#fcd34d\] { box-shadow: 0 4px 0 #fcd34d; }
    .shadow-\[0_4px_0_\#fda4af\] { box-shadow: 0 4px 0 #fda4af; }
    .shadow-\[0_5px_0_\#0f172a\] { box-shadow: 0 5px 0 #0f172a; }

    .transition { transition: all 0.15s ease; }
    .transition-all { transition: all 0.3s ease; }
    .duration-300 { transition-duration: 300ms; }

    .hover\:bg-slate-100:hover { background-color: #f1f5f9; }
    .hover\:bg-\[\#ddf4ff\]:hover { background-color: #ddf4ff; }
    .hover\:border-slate-300:hover { border-color: #cbd5e1; }
    .hover\:text-slate-600:hover { color: #475569; }
    .hover\:text-\[\#1899d6\]:hover { color: #1899d6; }
    .hover\:underline:hover { text-decoration: underline; }
    .focus\:border-\[\#1cb0f6\]:focus { border-color: #1cb0f6; }
    .focus\:outline-none:focus { outline: none; }
    .disabled\:opacity-40:disabled { opacity: 0.4; }
    .disabled\:cursor-not-allowed:disabled { cursor: not-allowed; }

    @media (min-width: 640px) {
      .sm\:block { display: block; }
      .sm\:flex { display: flex; }
      .sm\:flex-row { flex-direction: row; }
      .sm\:items-center { align-items: center; }
      .sm\:grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .sm\:gap-5 { gap: 1.25rem; }
      .sm\:w-auto { width: auto; }
      .sm\:text-base { font-size: 1rem; line-height: 1.5rem; }
      .sm\:text-2xl { font-size: 1.5rem; line-height: 2rem; }
      .sm\:text-3xl { font-size: 1.875rem; line-height: 2.25rem; }
    }
    .duo-btn {
      transition: transform 0.08s ease, box-shadow 0.08s ease, background-color 0.15s ease;
    }
    .duo-btn:active:not(:disabled) {
      transform: translateY(3px);
      box-shadow: none !important;
    }
    .duo-green {
      background-color: #1e3a8a;
      color: #ffffff;
      box-shadow: 0 4px 0 #172554;
    }
    .duo-green:hover:not(:disabled) { background-color: #1e40af; }
    .duo-blue {
      background-color: #1cb0f6;
      color: #ffffff;
      box-shadow: 0 4px 0 #1899d6;
    }
    .duo-blue:hover:not(:disabled) { background-color: #29b9ff; }
    .duo-red {
      background-color: #ff4b4b;
      color: #ffffff;
      box-shadow: 0 4px 0 #ea2b2b;
    }
    .duo-outline {
      background-color: #ffffff;
      color: #3c3c3c;
      border: 2px solid #e5e5e5;
      box-shadow: 0 3px 0 #e5e5e5;
    }
    .duo-outline:hover:not(:disabled) {
      background-color: #f7f7f7;
      border-color: #d4d4d4;
    }
    .duo-outline.selected {
      background-color: #ddf4ff;
      border-color: #84d8ff;
      color: #1899d6;
      box-shadow: 0 3px 0 #84d8ff;
    }
    .duo-outline.correct-card {
      background-color: #dbeafe;
      border-color: #1e3a8a;
      color: #172554;
      box-shadow: 0 3px 0 #1e3a8a;
    }
    .duo-outline.wrong-card {
      background-color: #ffdfe0;
      border-color: #ff4b4b;
      color: #ea2b2b;
      box-shadow: 0 3px 0 #ff4b4b;
    }
    .duo-outline.matched-card {
      background-color: #eff6ff;
      border-color: #bfdbfe;
      color: #93c5fd;
      box-shadow: none;
      opacity: 0.55;
      pointer-events: none;
    }
    @keyframes popIn {
      0% { transform: scale(0.92); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    .pop-in { animation: popIn 0.22s ease-out forwards; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Navigation / Stats Bar -->
  <header class="bg-white border-b-2 border-slate-200 sticky top-0 z-30">
    <div class="max-w-3xl mx-auto px-4 h-16 flex items-center justify-between gap-3">
      <div class="flex items-center gap-2.5 cursor-pointer" id="logo-home-btn" title="Ana səhifəyə qayıt">
        <div class="w-10 h-10 rounded-xl bg-[#1e3a8a] flex items-center justify-center shadow-[0_3px_0_#172554]">
          <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 2C7.58 2 4 5.58 4 10c0 2.9 1.54 5.43 3.85 6.84L7 21l3.6-1.8c.45.08.92.13 1.4.13 4.42 0 8-3.58 8-8s-3.58-8-8-8zm-3 8.5a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zm6 0a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zm-3 4.5c-1.5 0-2.7-.7-3.3-1.7h6.6c-.6 1-1.8 1.7-3.3 1.7z"/>
          </svg>
        </div>
        <div class="hidden sm:block">
          <div class="font-black text-lg tracking-tight text-[#1e3a8a] leading-none">LinguaAZ</div>
          <div class="text-xs font-bold text-slate-400">Grade XI • Unit 6</div>
        </div>
      </div>

      <div class="flex items-center gap-3 sm:gap-5">
        <div class="flex items-center gap-1.5 font-extrabold text-amber-500" title="Seriya">
          <span class="text-lg">🔥</span>
          <span id="stat-streak">0</span>
        </div>
        <button id="btn-sound-toggle" class="p-2 rounded-xl border-2 border-slate-200 hover:bg-slate-100 text-slate-600 font-bold text-sm" title="Səsi aç/bağla">
          🔊
        </button>
        <button id="btn-vocab-nav" class="px-3 py-1.5 rounded-xl border-2 border-slate-200 hover:bg-slate-100 font-extrabold text-sm text-slate-600">
          📖 Sözlük
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content Area -->
  <main class="flex-1 max-w-3xl w-full mx-auto px-4 py-6">

    <!-- VIEW 1: HOME / UNIT PATH -->
    <section id="view-home" class="space-y-6">
      <div class="bg-gradient-to-r from-[#1e3a8a] to-[#172554] rounded-2xl p-5 text-white shadow-[0_5px_0_#0f172a] flex items-center justify-between gap-4">
        <div>
          <span class="inline-block bg-white/20 text-white text-xs font-extrabold px-2.5 py-1 rounded-full uppercase tracking-wider mb-1.5">59 Söz • İnteraktiv Təlim</span>
          <h1 class="text-xl sm:text-2xl font-black leading-snug">Sözlərin Tərcüməsi və İngiliscə Yazılışı</h1>
          <p class="text-white/90 text-sm font-semibold mt-1">Bölmə seçin, sözləri tərcümə edin və ingiliscə yazın!</p>
        </div>
        <div class="hidden sm:flex w-16 h-16 rounded-2xl bg-white/20 items-center justify-center text-4xl shrink-0">
          🦉
        </div>
      </div>

      <!-- Mode Filter -->
      <div class="bg-white rounded-2xl border-2 border-slate-200 p-4 flex flex-wrap items-center justify-between gap-3">
        <div class="text-sm font-extrabold text-slate-600">Oyun rejimi:</div>
        <div class="flex flex-wrap gap-2" id="mode-selector">
          <button data-mode="mixed" class="mode-btn px-3 py-1.5 rounded-xl text-sm font-extrabold bg-[#ddf4ff] text-[#1899d6] border-2 border-[#84d8ff]">🎯 Qarışıq</button>
          <button data-mode="translate" class="mode-btn px-3 py-1.5 rounded-xl text-sm font-extrabold bg-white text-slate-600 border-2 border-slate-200">🔤 Tərcümə</button>
          <button data-mode="spelling" class="mode-btn px-3 py-1.5 rounded-xl text-sm font-extrabold bg-white text-slate-600 border-2 border-slate-200">✍️ Yazılış</button>
          <button data-mode="match" class="mode-btn px-3 py-1.5 rounded-xl text-sm font-extrabold bg-white text-slate-600 border-2 border-slate-200">🧩 Cütləşdir</button>
        </div>
      </div>

      <!-- Units Grid -->
      <div id="units-container" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <!-- Populated by JS -->
      </div>

      <!-- All Words Boss Challenge -->
      <div class="bg-white rounded-2xl border-2 border-amber-300 p-5 flex flex-col sm:flex-row items-center justify-between gap-4 shadow-[0_4px_0_#fcd34d]">
        <div>
          <div class="text-xs font-black uppercase tracking-wider text-amber-600">Böyük Sınaq</div>
          <h2 class="text-lg font-black text-slate-800">Bütün 59 Söz — Tam Marafon</h2>
          <p class="text-sm font-semibold text-slate-500">Hər iki səhifədəki bütün 59 sözün hamısı bir yerdə.</p>
        </div>
        <button id="btn-start-all" class="duo-btn duo-blue px-5 py-3 rounded-xl font-black text-sm uppercase tracking-wide shrink-0 w-full sm:w-auto">
          Marafona Başla
        </button>
      </div>

      <!-- Unknown / Missed Words Section -->
      <div class="bg-white rounded-2xl border-2 border-rose-300 p-5 flex flex-col sm:flex-row items-center justify-between gap-4 shadow-[0_4px_0_#fda4af]">
        <div>
          <div class="text-xs font-black uppercase tracking-wider text-rose-500">Fərdi Təkrar</div>
          <h2 class="text-lg font-black text-slate-800">Bilmədiklərim (<span id="unknown-count">0</span> söz)</h2>
          <p id="unknown-desc" class="text-sm font-semibold text-slate-500">Səhv etdiyiniz sözlər burada toplanır ki, onları ayrıca məşq edəsiniz.</p>
        </div>
        <div class="flex flex-col sm:flex-row gap-2 w-full sm:w-auto shrink-0">
          <button id="btn-clear-unknown" class="hidden duo-btn duo-outline px-4 py-3 rounded-xl font-black text-xs uppercase tracking-wide">
            Təmizlə
          </button>
          <button id="btn-start-unknown" disabled class="duo-btn duo-red px-5 py-3 rounded-xl font-black text-sm uppercase tracking-wide disabled:opacity-40 disabled:cursor-not-allowed">
            Bilmədiklərimi Soruş
          </button>
        </div>
      </div>
    </section>

    <!-- VIEW 2: GAMEPLAY -->
    <section id="view-game" class="hidden flex-col min-h-[75vh] justify-between">
      <!-- Top Progress & Hearts -->
      <div class="flex items-center gap-4 mb-6">
        <button id="btn-quit-game" class="text-slate-400 hover:text-slate-600 font-black text-2xl leading-none px-1" title="Çıx">✕</button>
        <div class="flex-1 h-4 bg-slate-200 rounded-full overflow-hidden">
          <div id="game-progress-bar" class="h-full bg-[#1e3a8a] rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>

      </div>

      <!-- Question Stage -->
      <div id="question-stage" class="flex-1 flex flex-col justify-center max-w-xl w-full mx-auto py-2 pop-in">
        <!-- Dynamic question content -->
      </div>

      <!-- Bottom Action / Feedback Bar -->
      <div id="game-footer" class="mt-6 pt-4 border-t-2 border-slate-200">
        <div id="footer-check-row" class="flex justify-end">
          <button id="btn-check-answer" disabled class="duo-btn duo-green w-full sm:w-auto px-8 py-3.5 rounded-xl font-black uppercase tracking-wider disabled:opacity-40 disabled:cursor-not-allowed">
            Yoxla
          </button>
        </div>
        <div id="footer-feedback-row" class="hidden rounded-2xl p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
          <div>
            <div id="feedback-title" class="font-black text-lg"></div>
            <div id="feedback-detail" class="text-sm font-bold mt-0.5"></div>
          </div>
          <button id="btn-next-question" class="duo-btn w-full sm:w-auto px-7 py-3 rounded-xl font-black uppercase tracking-wider shrink-0">
            Davam et
          </button>
        </div>
      </div>
    </section>

    <!-- VIEW 3: LESSON COMPLETE / GAME OVER -->
    <section id="view-summary" class="hidden max-w-md mx-auto text-center py-8 space-y-6 pop-in">
      <div id="summary-emoji" class="text-6xl">🏆</div>
      <div>
        <h2 id="summary-title" class="text-2xl font-black text-slate-800">Dərs Tamamlandı!</h2>
        <p id="summary-subtitle" class="text-slate-500 font-bold mt-1">Əla nəticə göstərdiniz!</p>
      </div>
      <div class="grid grid-cols-2 gap-4">
        <div class="bg-white border-2 border-[#1e3a8a] rounded-2xl p-4">
          <div class="text-xs font-black uppercase text-[#1e3a8a]">Düzgün Cavablar</div>
          <div id="summary-score" class="text-3xl font-black text-[#1e3a8a] mt-1">0 / 0</div>
        </div>
        <div class="bg-white border-2 border-[#1e3a8a] rounded-2xl p-4">
          <div class="text-xs font-black uppercase text-[#1e3a8a]">Dəqiqlik</div>
          <div id="summary-acc" class="text-3xl font-black text-[#1e3a8a] mt-1">0%</div>
        </div>
      </div>
      <div id="summary-mistakes-box" class="hidden bg-rose-50 border-2 border-rose-200 rounded-2xl p-4 text-left">
        <div class="text-xs font-black uppercase text-rose-500 mb-2">Təkrar edilməli sözlər</div>
        <ul id="summary-mistakes-list" class="space-y-1.5 text-sm font-bold text-slate-700"></ul>
      </div>
      <div class="flex flex-col gap-3">
        <button id="btn-summary-mistakes" class="hidden duo-btn duo-red w-full py-3.5 rounded-xl font-black uppercase">Səhv Etdiklərimi Ayrı Soruş</button>
        <div class="flex flex-col sm:flex-row gap-3">
          <button id="btn-summary-home" class="duo-btn duo-outline flex-1 py-3.5 rounded-xl font-black uppercase">Ana Səhifə</button>
          <button id="btn-summary-retry" class="duo-btn duo-green flex-1 py-3.5 rounded-xl font-black uppercase">Yenidən Oyna</button>
        </div>
      </div>
    </section>

    <!-- VIEW 4: VOCABULARY / FLASHCARDS -->
    <section id="view-vocab" class="hidden space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-2xl font-black text-slate-800">Sözlük (59 Söz)</h2>
          <p class="text-sm font-bold text-slate-500">Tələffüzü dinləmək üçün 🔊 düyməsinə toxunun.</p>
        </div>
        <button id="btn-vocab-back" class="duo-btn duo-outline px-4 py-2 rounded-xl font-extrabold text-sm self-start">
          ← Oyuna Qayıt
        </button>
      </div>

      <div class="flex flex-col sm:flex-row gap-3">
        <input id="vocab-search" type="text" placeholder="Söz və ya tərcümə axtar..." class="flex-1 px-4 py-2.5 rounded-xl border-2 border-slate-200 focus:border-[#1cb0f6] focus:outline-none font-bold bg-white" />
        <select id="vocab-unit-filter" class="px-4 py-2.5 rounded-xl border-2 border-slate-200 focus:border-[#1cb0f6] focus:outline-none font-bold bg-white">
          <option value="all">Bütün bölmələr (59)</option>
          <option value="1">Bölmə 1: İnkişaf və Cəmiyyət</option>
          <option value="2">Bölmə 2: İcazə və Bacarıqlar</option>
          <option value="3">Bölmə 3: Media və Rəqəmsal Dünya</option>
          <option value="4">Bölmə 4: Xəbərlər və Keyfiyyət</option>
        </select>
      </div>

      <div id="vocab-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <!-- Populated by JS -->
      </div>
    </section>

  </main>

  <script>
    (function () {
      // ==========================================
      // 1. ALL 59 WORDS FROM UPLOADED IMAGES
      // ==========================================
      const WORDS = [
        // Unit 1 (Page 339 part 1)
        { id: 1, unit: 1, en: "advancement", pos: "n", ipa: "/ədˈvɑːnsmənt/", def: "development, progress or improvement", az: "yüksəlmə, yüksəliş" },
        { id: 2, unit: 1, en: "advocate", pos: "v", ipa: "/ˈædvəkeɪt/", def: "to publicly support or recommend a particular cause or policy", az: "dəstəkləmək, tərəfdar olmaq" },
        { id: 3, unit: 1, en: "celebrate", pos: "v", ipa: "/ˈseləbreɪt/", def: "to praise somebody / something", az: "bayram etmək" },
        { id: 4, unit: 1, en: "controversial", pos: "adj", ipa: "/ˌkɒntrəˈvɜːʃl/", def: "causing disagreement or discussion", az: "mübahisəli, ziddiyyətli" },
        { id: 5, unit: 1, en: "destructive", pos: "adj", ipa: "/dɪˈstrʌktɪv/", def: "causing damage or harm", az: "dağıdıcı, məhvedici" },
        { id: 6, unit: 1, en: "equip with", pos: "phr.v", ipa: "/ɪˈkwɪp wɪð/", def: "to provide someone or something with the necessary tools or skills", az: "təmin etmək, təchiz etmək" },
        { id: 7, unit: 1, en: "lawlessness", pos: "n", ipa: "/ˈlɔːləsnəs/", def: "the state of being without rules, order or control", az: "qanunsuzluq" },
        { id: 8, unit: 1, en: "pursuit", pos: "n", ipa: "/pəˈsjuːt/", def: "the act of following or chasing smb. or smth.", az: "təqib" },
        { id: 9, unit: 1, en: "rapid", pos: "adj", ipa: "/ˈræpɪd/", def: "happening quickly or in a short time", az: "sürətli, tez, cəld" },
        { id: 10, unit: 1, en: "scale", pos: "n", ipa: "/skeɪl/", def: "the size or level of something", az: "miqyas, ölçü" },
        { id: 11, unit: 1, en: "dedication", pos: "n", ipa: "/ˌdedɪˈkeɪʃn/", def: "the quality of being committed to a particular task or purpose", az: "fədakarlıq, sadiqlik" },
        { id: 12, unit: 1, en: "expect", pos: "v", ipa: "/ɪkˈspekt/", def: "to think or believe that something will happen or someone will arrive", az: "gözləmək, ümid etmək" },
        { id: 13, unit: 1, en: "expectation", pos: "n", ipa: "/ˌekspekˈteɪʃn/", def: "the belief or hope that something will happen in the future", az: "gözlənti, ümid" },
        { id: 14, unit: 1, en: "flexible", pos: "adj", ipa: "/ˈfleksəbl/", def: "able to change, adapt or bend easily without breaking", az: "əyilən, elastik; dəyişkən" },
        { id: 15, unit: 1, en: "generation", pos: "n", ipa: "/ˌdʒenəˈreɪʃn/", def: "all the people who were born at about the same time", az: "nəsil" },

        // Unit 2 (Page 339 part 2)
        { id: 16, unit: 2, en: "generational", pos: "adj", ipa: "/ˌdʒenəˈreɪʃənl/", def: "relating to a particular generation", az: "nəsil, nəsilə aid" },
        { id: 17, unit: 2, en: "permissive", pos: "adj", ipa: "/pəˈmɪsɪv/", def: "allowing someone to do what they want without criticising or punishing them", az: "liberal; xoşxasiyyət; icazə verən" },
        { id: 18, unit: 2, en: "permit", pos: "v", ipa: "/pəˈmɪt/", def: "to allow someone to do something", az: "icazə vermək" },
        { id: 19, unit: 2, en: "permitted", pos: "adj", ipa: "/pəˈmɪtɪd/", def: "having been granted permission or authorisation to do something", az: "icazəli" },
        { id: 20, unit: 2, en: "stimulation", pos: "n", ipa: "/ˌstɪmjəˈleɪʃn/", def: "the action of encouraging something to start or develop further", az: "həvəsləndirmə" },
        { id: 21, unit: 2, en: "crack", pos: "n", ipa: "/kræk/", def: "a line on the surface of something where it has broken", az: "çat, yarıq" },
        { id: 22, unit: 2, en: "enthusiast", pos: "n", ipa: "/ɪnˈθjuːziæst/", def: "a person who is very interested in and enthusiastic about a subject", az: "həvəskar, entuziast" },
        { id: 23, unit: 2, en: "obstacle", pos: "n", ipa: "/ˈɒbstəkl/", def: "something that makes it difficult to achieve something else", az: "maneə, əngəl" },
        { id: 24, unit: 2, en: "pavement", pos: "n", ipa: "/ˈpeɪvmənt/", def: "the hard surface of a road, street, or sidewalk", az: "səki, yol kənarı" },
        { id: 25, unit: 2, en: "possess", pos: "v", ipa: "/pəˈzes/", def: "to have or own something", az: "sahib olmaq" },
        { id: 26, unit: 2, en: "prodigy", pos: "n", ipa: "/ˈprɒdɪdʒi/", def: "a young person with exceptional talent or ability", az: "qeyri-adi qabiliyyəti olan adam" },
        { id: 27, unit: 2, en: "realistic", pos: "adj", ipa: "/ˌrɪəˈlɪstɪk/", def: "representing things in a way that is accurate and true to life", az: "real, həqiqətə uyğun" },
        { id: 28, unit: 2, en: "sidewalk", pos: "n", ipa: "/ˈsaɪdwɔːk/", def: "a flat part at the side of a road for people to walk on", az: "səki, yol kənarı" },
        { id: 29, unit: 2, en: "sweat", pos: "n", ipa: "/swet/", def: "hard work", az: "tər" },
        { id: 30, unit: 2, en: "wash away", pos: "phr.v", ipa: "/wɒʃ əˈweɪ/", def: "to remove or carry something away", az: "yuyub aparmaq" },

        // Unit 3 (Page 340 part 1 - IN THE NEWS)
        { id: 31, unit: 3, en: "addiction", pos: "n", ipa: "/əˈdɪkʃn/", def: "the condition of being unable to stop using or doing smth. harmful", az: "aludəçilik, düşkünlük" },
        { id: 32, unit: 3, en: "bombard with", pos: "phr.v", ipa: "/bɒmˈbɑːd wɪð/", def: "to attack somebody by giving them too much information", az: "sual atəşinə tutmaq" },
        { id: 33, unit: 3, en: "constantly", pos: "adv", ipa: "/ˈkɒnstəntli/", def: "all the time; repeatedly", az: "daima" },
        { id: 34, unit: 3, en: "consume", pos: "v", ipa: "/kənˈsjuːm/", def: "watch or read forms of media or take in information from them", az: "istehlak etmək, istifadə etmək" },
        { id: 35, unit: 3, en: "current", pos: "adj", ipa: "/ˈkʌrənt/", def: "happening or existing now", az: "cari, hazırkı" },
        { id: 36, unit: 3, en: "engage", pos: "v", ipa: "/ɪnˈɡeɪdʒ/", def: "to actively participate or become involved in something", az: "məşğul olmaq" },
        { id: 37, unit: 3, en: "engaging", pos: "adj", ipa: "/ɪnˈɡeɪdʒɪŋ/", def: "pleasant and attracting your interest", az: "cazibədar, cəlbedici" },
        { id: 38, unit: 3, en: "intake", pos: "n", ipa: "/ˈɪnteɪk/", def: "the amount or quantity of something being received", az: "qəbul" },
        { id: 39, unit: 3, en: "keep an eye on", pos: "phr", ipa: "/kiːp ən aɪ ɒn/", def: "watch something carefully to make sure they are safe", az: "gözü üstündə olmaq, baxmaq" },
        { id: 40, unit: 3, en: "potential", pos: "adj", ipa: "/pəʊˈtenʃl/", def: "the ability or possibility for something to happen or develop", az: "imkan, bacarıq; potensial" },
        { id: 41, unit: 3, en: "up-to-date", pos: "adj", ipa: "/ˌʌp tə ˈdeɪt/", def: "having or including the most recent information", az: "yenilənmiş, müasir" },
        { id: 42, unit: 3, en: "dependency", pos: "n", ipa: "/dɪˈpendənsi/", def: "a need for something or someone in order to function normally", az: "asılılıq" },
        { id: 43, unit: 3, en: "desire", pos: "n", ipa: "/dɪˈzaɪə/", def: "a strong feeling of wanting or wishing for something", az: "arzu, istək" },
        { id: 44, unit: 3, en: "digital", pos: "adj", ipa: "/ˈdɪdʒɪtl/", def: "relating to or involving technology, especially computer technology", az: "rəqəmsal" },
        { id: 45, unit: 3, en: "dramatic", pos: "adj", ipa: "/drəˈmætɪk/", def: "exciting, impressive, or emotional in a way intended to have strong effect", az: "dramatik, təsirli" },

        // Unit 4 (Page 340 part 2)
        { id: 46, unit: 4, en: "enrich", pos: "v", ipa: "/ɪnˈrɪtʃ/", def: "to improve the quality or value of something", az: "zənginləşdirmək" },
        { id: 47, unit: 4, en: "in an effort to", pos: "phr", ipa: "/ɪn ən ˈefət tə/", def: "in order to achieve or accomplish something", az: "...maq² üçün, ...məqsədi ilə" },
        { id: 48, unit: 4, en: "manner", pos: "n", ipa: "/ˈmænə/", def: "a particular way of doing smth. or behaving", az: "tərz, davranış" },
        { id: 49, unit: 4, en: "media figure", pos: "n", ipa: "/ˈmiːdiə ˈfɪɡə/", def: "a person who is well-known or respected in the world of media", az: "media nümayəndəsi" },
        { id: 50, unit: 4, en: "newsfeed", pos: "n", ipa: "/ˈnjuːzfiːd/", def: "a constant stream of news or information delivered to a user's device", az: "xəbər lenti" },
        { id: 51, unit: 4, en: "podcast", pos: "n", ipa: "/ˈpɒdkɑːst/", def: "a digital audio file that can be downloaded and listened to", az: "podkast" },
        { id: 52, unit: 4, en: "recovery", pos: "n", ipa: "/rɪˈkʌvəri/", def: "the process of returning to a normal or healthy state", az: "sağalma" },
        { id: 53, unit: 4, en: "repeatedly", pos: "adv", ipa: "/rɪˈpiːtɪdli/", def: "occurring or done many times, often in a repetitive way", az: "dəfələrlə, təkrar-təkrar" },
        { id: 54, unit: 4, en: "socialise", pos: "v", ipa: "/ˈsəʊʃəlaɪz/", def: "to spend time with others for social purposes", az: "sosiallaşmaq, söhbət etmək" },
        { id: 55, unit: 4, en: "accurate", pos: "adj", ipa: "/ˈækjərət/", def: "correct or exact in every detail; free from error or mistake", az: "dəqiq, səhvsiz" },
        { id: 56, unit: 4, en: "anticipate", pos: "v", ipa: "/ænˈtɪsɪpeɪt/", def: "to think ahead or predict something likely to happen", az: "təxmin etmək, əvvəlcədən görmək" },
        { id: 57, unit: 4, en: "defective", pos: "adj", ipa: "/dɪˈfektɪv/", def: "not working properly or having a fault or flaw", az: "qüsurlu, xarab" },
        { id: 58, unit: 4, en: "deliver", pos: "v", ipa: "/dɪˈlɪvə/", def: "to bring something to a particular destination", az: "çatdırmaq, paylamaq" },
        { id: 59, unit: 4, en: "guarantee", pos: "v", ipa: "/ˌɡærənˈtiː/", def: "to promise to do something; to promise something will happen", az: "zəmanət vermək" }
      ];

      const UNITS = [
        { id: 1, title: "Bölmə 1: İnkişaf və Cəmiyyət", desc: "advancement, advocate, flexible, generation...", color: "#1e3a8a", shadow: "#172554", icon: "🚀" },
        { id: 2, title: "Bölmə 2: İcazə və Bacarıqlar", desc: "permit, enthusiast, obstacle, prodigy...", color: "#1cb0f6", shadow: "#1899d6", icon: "🌟" },
        { id: 3, title: "Bölmə 3: Media və Rəqəmsal Dünya", desc: "addiction, consume, engaging, up-to-date...", color: "#ce82ff", shadow: "#a568cc", icon: "📱" },
        { id: 4, title: "Bölmə 4: Xəbərlər və Keyfiyyət", desc: "enrich, newsfeed, accurate, guarantee...", color: "#ff9600", shadow: "#cc7800", icon: "📰" }
      ];

      // ==========================================
      // 2. PERSISTENCE & AUDIO
      // ==========================================
      let state = {
        xp: 0,
        streak: 0,
        completedUnits: [],
        unknownIds: [],
        soundOn: true,
        selectedMode: "mixed"
      };

      try {
        const saved = localStorage.getItem("lingua_az_u6_state");
        if (saved) {
          const parsed = JSON.parse(saved);
          state.xp = Number(parsed.xp) || 0;
          state.streak = Number(parsed.streak) || 0;
          state.completedUnits = Array.isArray(parsed.completedUnits) ? parsed.completedUnits : [];
          state.unknownIds = Array.isArray(parsed.unknownIds) ? parsed.unknownIds : [];
          if (typeof parsed.soundOn === "boolean") state.soundOn = parsed.soundOn;
        }
      } catch (e) {}

      function saveState() {
        try {
          localStorage.setItem("lingua_az_u6_state", JSON.stringify({
            xp: state.xp,
            streak: state.streak,
            completedUnits: state.completedUnits,
            unknownIds: state.unknownIds,
            soundOn: state.soundOn
          }));
        } catch (e) {}
      }

      function markUnknown(word) {
        if (!word) return;
        if (!state.unknownIds.includes(word.id)) {
          state.unknownIds.push(word.id);
          saveState();
        }
        if (!game.mistakes.some(m => m.id === word.id)) {
          game.mistakes.push(word);
        }
      }

      function markKnownIfReview(word) {
        if (!word || game.unitId !== "unknown") return;
        const idx = state.unknownIds.indexOf(word.id);
        if (idx !== -1) {
          state.unknownIds.splice(idx, 1);
          saveState();
        }
      }

      let audioCtx = null;
      function playTone(type) {
        if (!state.soundOn) return;
        try {
          if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          if (audioCtx.state === "suspended") audioCtx.resume();
          const now = audioCtx.currentTime;
          if (type === "correct") {
            [523.25, 659.25, 783.99].forEach((freq, i) => {
              const osc = audioCtx.createOscillator();
              const gain = audioCtx.createGain();
              osc.type = "sine";
              osc.frequency.setValueAtTime(freq, now + i * 0.06);
              gain.gain.setValueAtTime(0.14, now + i * 0.06);
              gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.06 + 0.18);
              osc.connect(gain);
              gain.connect(audioCtx.destination);
              osc.start(now + i * 0.06);
              osc.stop(now + i * 0.06 + 0.19);
            });
          } else if (type === "wrong") {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "triangle";
            osc.frequency.setValueAtTime(220, now);
            osc.frequency.linearRampToValueAtTime(160, now + 0.22);
            gain.gain.setValueAtTime(0.18, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.26);
          } else if (type === "win") {
            [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
              const osc = audioCtx.createOscillator();
              const gain = audioCtx.createGain();
              osc.type = "triangle";
              osc.frequency.setValueAtTime(freq, now + i * 0.09);
              gain.gain.setValueAtTime(0.16, now + i * 0.09);
              gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.09 + 0.28);
              osc.connect(gain);
              gain.connect(audioCtx.destination);
              osc.start(now + i * 0.09);
              osc.stop(now + i * 0.09 + 0.3);
            });
          }
        } catch (e) {}
      }

      function speakEnglish(text) {
        try {
          if ("speechSynthesis" in window) {
            window.speechSynthesis.cancel();
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = "en-US";
            utter.rate = 0.92;
            window.speechSynthesis.speak(utter);
          }
        } catch (e) {}
      }

      // ==========================================
      // 3. DOM REFERENCES & NAVIGATION
      // ==========================================
      const viewHome = document.getElementById("view-home");
      const viewGame = document.getElementById("view-game");
      const viewSummary = document.getElementById("view-summary");
      const viewVocab = document.getElementById("view-vocab");

      const statStreak = document.getElementById("stat-streak");
      const btnSoundToggle = document.getElementById("btn-sound-toggle");

      function updateHeaderStats() {
        statStreak.textContent = String(state.streak);
        btnSoundToggle.textContent = state.soundOn ? "🔊" : "🔇";
      }

      function showView(name) {
        [viewHome, viewGame, viewSummary, viewVocab].forEach(v => v.classList.add("hidden"));
        viewGame.classList.remove("flex");
        if (name === "home") {
          viewHome.classList.remove("hidden");
          renderHome();
        } else if (name === "game") {
          viewGame.classList.remove("hidden");
          viewGame.classList.add("flex");
        } else if (name === "summary") {
          viewSummary.classList.remove("hidden");
        } else if (name === "vocab") {
          viewVocab.classList.remove("hidden");
          renderVocabList();
        }
      }

      // ==========================================
      // 4. HOME VIEW RENDERING
      // ==========================================
      function renderHome() {
        updateHeaderStats();
        const container = document.getElementById("units-container");
        container.innerHTML = "";
        UNITS.forEach(u => {
          const count = WORDS.filter(w => w.unit === u.id).length;
          const done = state.completedUnits.includes(u.id);
          const card = document.createElement("div");
          card.className = "bg-white rounded-2xl border-2 border-slate-200 p-5 flex flex-col justify-between gap-4 hover:border-slate-300 transition";
          card.innerHTML = `
            <div class="flex items-start justify-between gap-3">
              <div>
                <div class="flex items-center gap-2">
                  <span class="text-2xl">${u.icon}</span>
                  ${done ? '<span class="bg-[#dbeafe] text-[#172554] text-xs font-black px-2 py-0.5 rounded-full">✓ Tamamlanıb</span>' : ''}
                </div>
                <h3 class="text-lg font-black text-slate-800 mt-1.5">${u.title}</h3>
                <p class="text-xs font-bold text-slate-400 mt-1">${count} söz • ${u.desc}</p>
              </div>
            </div>
            <button data-unit="${u.id}" class="start-unit-btn duo-btn w-full py-3 rounded-xl font-black text-white uppercase tracking-wide text-sm" style="background-color:${u.color}; box-shadow: 0 4px 0 ${u.shadow};">
              ${done ? 'Təkrar Et' : 'Başla'}
            </button>
          `;
          container.appendChild(card);
        });

        container.querySelectorAll(".start-unit-btn").forEach(btn => {
          btn.addEventListener("click", () => {
            startLesson(Number(btn.dataset.unit));
          });
        });

        const uCount = state.unknownIds.length;
        document.getElementById("unknown-count").textContent = String(uCount);
        const btnStartUnknown = document.getElementById("btn-start-unknown");
        const btnClearUnknown = document.getElementById("btn-clear-unknown");
        const uDesc = document.getElementById("unknown-desc");
        btnStartUnknown.disabled = uCount === 0;
        if (uCount > 0) {
          btnClearUnknown.classList.remove("hidden");
          uDesc.textContent = `${uCount} səhv etdiyiniz söz var. Onları ayrıca təkrar edib siyahıdan çıxarın!`;
        } else {
          btnClearUnknown.classList.add("hidden");
          uDesc.textContent = "Hələ səhv etdiyiniz söz yoxdur. Səhv etdikləriniz burada toplanacaq.";
        }
      }

      document.getElementById("mode-selector").addEventListener("click", (e) => {
        const btn = e.target.closest(".mode-btn");
        if (!btn) return;
        state.selectedMode = btn.dataset.mode;
        document.querySelectorAll(".mode-btn").forEach(b => {
          b.className = "mode-btn px-3 py-1.5 rounded-xl text-sm font-extrabold bg-white text-slate-600 border-2 border-slate-200";
        });
        btn.className = "mode-btn px-3 py-1.5 rounded-xl text-sm font-extrabold bg-[#ddf4ff] text-[#1899d6] border-2 border-[#84d8ff]";
      });

      // ==========================================
      // 5. GAMEPLAY ENGINE
      // ==========================================
      let game = {
        unitId: null,
        questions: [],
        index: 0,
        hearts: 5,
        correctCount: 0,
        sessionXp: 0,
        mistakes: [],
        currentAnswer: null,
        checked: false,
        matchState: { leftSelected: null, rightSelected: null, matchedCount: 0, totalPairs: 0, pairs: [] }
      };

      function shuffle(arr) {
        const a = arr.slice();
        for (let i = a.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [a[i], a[j]] = [a[j], a[i]];
        }
        return a;
      }

      function buildQuestions(unitId, customWords) {
        let pool;
        if (Array.isArray(customWords)) {
          pool = customWords;
        } else if (unitId === "all") {
          pool = WORDS;
        } else if (unitId === "unknown") {
          pool = WORDS.filter(w => state.unknownIds.includes(w.id));
        } else {
          pool = WORDS.filter(w => w.unit === unitId);
        }
        const targetCount = (unitId === "all" || unitId === "unknown" || Array.isArray(customWords)) ? pool.length : 8;
        const chosen = shuffle(pool).slice(0, Math.min(targetCount, pool.length));
        const mode = state.selectedMode;

        const qs = [];
        chosen.forEach((word, idx) => {
          let qType;
          if (mode === "translate") {
            qType = idx % 2 === 0 ? "mc_en_az" : "mc_az_en";
          } else if (mode === "spelling") {
            qType = "type_en";
          } else if (mode === "match") {
            qType = "match";
          } else {
            const cycle = ["mc_en_az", "type_en", "mc_az_en", "match"];
            qType = cycle[idx % cycle.length];
          }

          if (qType === "match" && pool.length >= 4) {
            const pairWords = shuffle(pool).slice(0, 4);
            qs.push({ type: "match", pairs: pairWords, word: pairWords[0] });
          } else if (qType === "match") {
            qs.push({ type: "type_en", word });
          } else if (qType === "mc_en_az" || qType === "mc_az_en") {
            const distractors = shuffle(WORDS.filter(w => w.id !== word.id)).slice(0, 3);
            const options = shuffle([word, ...distractors]);
            qs.push({ type: qType, word, options });
          } else {
            qs.push({ type: "type_en", word });
          }
        });
        return qs;
      }

      function startLesson(unitId, customWords) {
        const built = buildQuestions(unitId, customWords);
        if (built.length === 0) {
          showView("home");
          return;
        }
        game = {
          unitId,
          questions: built,
          index: 0,
          hearts: 5,
          correctCount: 0,
          sessionXp: 0,
          mistakes: [],
          currentAnswer: null,
          checked: false,
          matchState: { leftSelected: null, rightSelected: null, matchedCount: 0, totalPairs: 0, pairs: [] }
        };
        showView("game");
        renderQuestion();
      }

      function renderQuestion() {
        const q = game.questions[game.index];
        const stage = document.getElementById("question-stage");
        const progressBar = document.getElementById("game-progress-bar");
        const checkBtn = document.getElementById("btn-check-answer");
        const checkRow = document.getElementById("footer-check-row");
        const feedbackRow = document.getElementById("footer-feedback-row");

        game.currentAnswer = null;
        game.checked = false;

        progressBar.style.width = `${Math.round((game.index / game.questions.length) * 100)}%`;
        checkRow.classList.remove("hidden");
        feedbackRow.classList.add("hidden");
        checkBtn.disabled = true;

        stage.innerHTML = "";

        if (q.type === "mc_en_az") {
          stage.innerHTML = `
            <div class="text-xs font-black uppercase tracking-wider text-slate-400 mb-2">Düzgün tərcüməni seçin</div>
            <div class="bg-white border-2 border-slate-200 rounded-2xl p-5 mb-5 flex items-center justify-between gap-3">
              <div>
                <div class="text-2xl sm:text-3xl font-black text-slate-800">${q.word.en}</div>
                <div class="text-sm font-bold text-slate-400 mt-1">${q.word.pos ? `(${q.word.pos}) ` : ''}${q.word.ipa}</div>
              </div>
              <button type="button" id="btn-speak-q" class="duo-btn duo-blue w-12 h-12 rounded-xl flex items-center justify-center text-xl shrink-0" title="Dinlə">🔊</button>
            </div>
            <div class="grid grid-cols-1 gap-3" id="mc-options"></div>
          `;
          document.getElementById("btn-speak-q").addEventListener("click", () => speakEnglish(q.word.en));
          const optBox = document.getElementById("mc-options");
          q.options.forEach((opt, i) => {
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className = "duo-btn duo-outline w-full text-left px-4 py-3.5 rounded-xl font-extrabold text-base flex items-center gap-3";
            btn.dataset.val = String(opt.id);
            btn.innerHTML = `<span class="w-7 h-7 rounded-lg border-2 border-slate-200 flex items-center justify-center text-xs font-black text-slate-400 shrink-0">${i + 1}</span><span>${opt.az}</span>`;
            btn.addEventListener("click", () => {
              if (game.checked) return;
              optBox.querySelectorAll("button").forEach(b => b.classList.remove("selected"));
              btn.classList.add("selected");
              game.currentAnswer = opt.id;
              checkBtn.disabled = false;
            });
            optBox.appendChild(btn);
          });
        } else if (q.type === "mc_az_en") {
          stage.innerHTML = `
            <div class="text-xs font-black uppercase tracking-wider text-slate-400 mb-2">İngilis dilində qarşılığını seçin</div>
            <div class="bg-white border-2 border-slate-200 rounded-2xl p-5 mb-5">
              <div class="text-xl sm:text-2xl font-black text-slate-800">${q.word.az}</div>
              <div class="text-xs font-bold text-slate-400 mt-1">${q.word.pos ? `Nitq hissəsi: ${q.word.pos}` : ''}</div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3" id="mc-options"></div>
          `;
          const optBox = document.getElementById("mc-options");
          q.options.forEach((opt, i) => {
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className = "duo-btn duo-outline w-full text-left px-4 py-3.5 rounded-xl font-extrabold text-base flex items-center gap-3";
            btn.dataset.val = String(opt.id);
            btn.innerHTML = `<span class="w-7 h-7 rounded-lg border-2 border-slate-200 flex items-center justify-center text-xs font-black text-slate-400 shrink-0">${i + 1}</span><span>${opt.en}</span>`;
            btn.addEventListener("click", () => {
              if (game.checked) return;
              optBox.querySelectorAll("button").forEach(b => b.classList.remove("selected"));
              btn.classList.add("selected");
              game.currentAnswer = opt.id;
              checkBtn.disabled = false;
              speakEnglish(opt.en);
            });
            optBox.appendChild(btn);
          });
        } else if (q.type === "type_en") {
          const masked = q.word.en.split(" ").map(w => w[0] + "_".repeat(Math.max(0, w.length - 1))).join(" ");
          stage.innerHTML = `
            <div class="text-xs font-black uppercase tracking-wider text-slate-400 mb-2">İngilis dilində yazılışını yazın</div>
            <div class="bg-white border-2 border-slate-200 rounded-2xl p-5 mb-4">
              <div class="text-xl sm:text-2xl font-black text-slate-800">${q.word.az}</div>
              <div class="text-sm font-bold text-slate-400 mt-1.5">${q.word.pos ? `(${q.word.pos}) • ` : ''}${q.word.def}</div>
            </div>
            <div class="space-y-3">
              <input id="spelling-input" type="text" autocomplete="off" autocorrect="off" autocapitalize="none" spellcheck="false" placeholder="İngiliscə sözü bura yazın..." class="w-full px-4 py-3.5 rounded-xl border-2 border-slate-300 focus:border-[#1cb0f6] focus:outline-none text-lg font-extrabold bg-white" />
              <div class="flex items-center justify-between">
                <button type="button" id="btn-hint" class="text-sm font-extrabold text-[#1cb0f6] hover:underline">💡 İpucu göstər</button>
                <span id="hint-text" class="text-sm font-black tracking-widest text-slate-400"></span>
              </div>
            </div>
          `;
          const inp = document.getElementById("spelling-input");
          inp.focus();
          inp.addEventListener("input", () => {
            game.currentAnswer = inp.value;
            checkBtn.disabled = inp.value.trim().length === 0;
          });
          inp.addEventListener("keydown", (e) => {
            if (e.key === "Enter" && !checkBtn.disabled && !game.checked) {
              checkAnswer();
            }
          });
          document.getElementById("btn-hint").addEventListener("click", () => {
            document.getElementById("hint-text").textContent = `${masked} (${q.word.ipa})`;
          });
        } else if (q.type === "match") {
          checkRow.classList.add("hidden");
          const leftWords = shuffle(q.pairs);
          const rightWords = shuffle(q.pairs);
          game.matchState = {
            leftSelected: null,
            rightSelected: null,
            matchedCount: 0,
            totalPairs: q.pairs.length,
            pairs: q.pairs
          };

          stage.innerHTML = `
            <div class="text-xs font-black uppercase tracking-wider text-slate-400 mb-2">Sözləri tərcümələri ilə cütləşdirin</div>
            <div class="grid grid-cols-2 gap-3 mt-2" id="match-grid">
              <div class="space-y-2.5" id="match-left"></div>
              <div class="space-y-2.5" id="match-right"></div>
            </div>
          `;

          const leftCol = document.getElementById("match-left");
          const rightCol = document.getElementById("match-right");

          leftWords.forEach(w => {
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className = "duo-btn duo-outline w-full px-3 py-3 rounded-xl font-extrabold text-sm sm:text-base text-center";
            btn.dataset.id = String(w.id);
            btn.textContent = w.en;
            btn.addEventListener("click", () => handleMatchClick("left", w.id, btn));
            leftCol.appendChild(btn);
          });

          rightWords.forEach(w => {
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className = "duo-btn duo-outline w-full px-3 py-3 rounded-xl font-extrabold text-sm sm:text-base text-center";
            btn.dataset.id = String(w.id);
            btn.textContent = w.az;
            btn.addEventListener("click", () => handleMatchClick("right", w.id, btn));
            rightCol.appendChild(btn);
          });
        }
      }

      function handleMatchClick(side, id, btn) {
        if (game.checked) return;
        const ms = game.matchState;
        if (side === "left") {
          document.querySelectorAll("#match-left button").forEach(b => b.classList.remove("selected"));
          btn.classList.add("selected");
          ms.leftSelected = { id, btn };
          const w = WORDS.find(x => x.id === id);
          if (w) speakEnglish(w.en);
        } else {
          document.querySelectorAll("#match-right button").forEach(b => b.classList.remove("selected"));
          btn.classList.add("selected");
          ms.rightSelected = { id, btn };
        }

        if (ms.leftSelected && ms.rightSelected) {
          const l = ms.leftSelected;
          const r = ms.rightSelected;
          ms.leftSelected = null;
          ms.rightSelected = null;

          if (l.id === r.id) {
            playTone("correct");
            const wMatched = WORDS.find(x => x.id === l.id);
            markKnownIfReview(wMatched);
            l.btn.classList.remove("selected");
            r.btn.classList.remove("selected");
            l.btn.classList.add("matched-card");
            r.btn.classList.add("matched-card");
            ms.matchedCount += 1;
            if (ms.matchedCount === ms.totalPairs) {
              game.checked = true;
              game.correctCount += 1;
              game.sessionXp += 15;
              showFeedback(true, "Bütün cütlər tapıldı!", "Əla, davam edin!");
            }
          } else {
            playTone("wrong");
            const wLeft = WORDS.find(x => x.id === l.id);
            markUnknown(wLeft);
            l.btn.classList.remove("selected");
            r.btn.classList.remove("selected");
            l.btn.classList.add("wrong-card");
            r.btn.classList.add("wrong-card");
            setTimeout(() => {
              l.btn.classList.remove("wrong-card");
              r.btn.classList.remove("wrong-card");
            }, 450);
          }
        }
      }

      function normalizeSpelling(s) {
        return s.trim().toLowerCase().replace(/\s+/g, " ");
      }

      function checkAnswer() {
        if (game.checked) return;
        const q = game.questions[game.index];
        game.checked = true;
        let isCorrect = false;

        if (q.type === "mc_en_az" || q.type === "mc_az_en") {
          isCorrect = Number(game.currentAnswer) === q.word.id;
          const optBox = document.getElementById("mc-options");
          optBox.querySelectorAll("button").forEach(b => {
            const val = Number(b.dataset.val);
            if (val === q.word.id) b.classList.add("correct-card");
            else if (val === Number(game.currentAnswer) && !isCorrect) b.classList.add("wrong-card");
          });
          if (q.type === "mc_en_az") speakEnglish(q.word.en);
        } else if (q.type === "type_en") {
          const inp = document.getElementById("spelling-input");
          inp.disabled = true;
          isCorrect = normalizeSpelling(game.currentAnswer || "") === normalizeSpelling(q.word.en);
          inp.classList.add(isCorrect ? "border-[#1e3a8a]" : "border-[#ff4b4b]", isCorrect ? "bg-[#dbeafe]" : "bg-[#ffdfe0]");
          speakEnglish(q.word.en);
        }

        if (isCorrect) {
          playTone("correct");
          game.correctCount += 1;
          game.sessionXp += 10;
          markKnownIfReview(q.word);
          showFeedback(true, "Əla! Düzgündür!", `${q.word.en} — ${q.word.az}`);
        } else {
          playTone("wrong");
          markUnknown(q.word);
          showFeedback(false, "Səhvdir!", `Düzgün cavab: ${q.word.en} — ${q.word.az}`);
        }
      }

      function showFeedback(isSuccess, title, detail) {
        const checkRow = document.getElementById("footer-check-row");
        const feedbackRow = document.getElementById("footer-feedback-row");
        const titleEl = document.getElementById("feedback-title");
        const detailEl = document.getElementById("feedback-detail");
        const nextBtn = document.getElementById("btn-next-question");

        checkRow.classList.add("hidden");
        feedbackRow.classList.remove("hidden");
        feedbackRow.className = `rounded-2xl p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 ${isSuccess ? 'bg-[#dbeafe] text-[#172554]' : 'bg-[#ffdfe0] text-[#ea2b2b]'}`;
        titleEl.textContent = title;
        detailEl.textContent = detail;
        nextBtn.className = `duo-btn w-full sm:w-auto px-7 py-3 rounded-xl font-black uppercase tracking-wider shrink-0 ${isSuccess ? 'duo-green' : 'duo-red'}`;
        nextBtn.textContent = game.index + 1 >= game.questions.length ? "Bitir" : "Davam et";
      }

      function nextQuestion() {
        game.index += 1;
        if (game.index >= game.questions.length) {
          finishLesson(true);
        } else {
          renderQuestion();
        }
      }

      function finishLesson(completed) {
        const total = game.questions.length;
        const acc = total > 0 ? Math.round((game.correctCount / total) * 100) : 0;
        if (completed) {
          playTone("win");
          state.xp += game.sessionXp;
          state.streak += 1;
          if (typeof game.unitId === "number" && !state.completedUnits.includes(game.unitId)) {
            state.completedUnits.push(game.unitId);
          }
          saveState();
        }
        updateHeaderStats();

        document.getElementById("summary-emoji").textContent = completed ? "🏆" : "💔";
        document.getElementById("summary-title").textContent = completed ? "Dərs Tamamlandı!" : "Ürəklər Bitdi!";
        document.getElementById("summary-subtitle").textContent = completed ? "Sözləri əla mənimsədiniz!" : "Təkrar cəhd edərək bütün sözləri öyrənin.";
        document.getElementById("summary-score").textContent = `${game.correctCount} / ${total}`;
        document.getElementById("summary-acc").textContent = `${acc}%`;

        const mBox = document.getElementById("summary-mistakes-box");
        const mList = document.getElementById("summary-mistakes-list");
        mList.innerHTML = "";
        const btnSummaryMistakes = document.getElementById("btn-summary-mistakes");
        if (game.mistakes.length > 0) {
          mBox.classList.remove("hidden");
          btnSummaryMistakes.classList.remove("hidden");
          btnSummaryMistakes.textContent = `Səhv Etdiklərimi Ayrı Soruş (${game.mistakes.length} söz)`;
          game.mistakes.forEach(w => {
            const li = document.createElement("li");
            li.textContent = `• ${w.en} (${w.ipa}) — ${w.az}`;
            mList.appendChild(li);
          });
        } else {
          mBox.classList.add("hidden");
          btnSummaryMistakes.classList.add("hidden");
        }

        showView("summary");
      }

      // ==========================================
      // 6. VOCABULARY LIST VIEW
      // ==========================================
      function renderVocabList() {
        const query = document.getElementById("vocab-search").value.trim().toLowerCase();
        const unitFilter = document.getElementById("vocab-unit-filter").value;
        const listEl = document.getElementById("vocab-list");
        listEl.innerHTML = "";

        const filtered = WORDS.filter(w => {
          const matchUnit = unitFilter === "all" || w.unit === Number(unitFilter);
          const matchQuery = !query || w.en.toLowerCase().includes(query) || w.az.toLowerCase().includes(query);
          return matchUnit && matchQuery;
        });

        if (filtered.length === 0) {
          listEl.innerHTML = `<div class="col-span-full text-center py-8 font-bold text-slate-400">Uyğun söz tapılmadı.</div>`;
          return;
        }

        filtered.forEach(w => {
          const card = document.createElement("div");
          card.className = "bg-white border-2 border-slate-200 rounded-2xl p-4 flex items-start justify-between gap-3";
          card.innerHTML = `
            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <span class="font-black text-lg text-slate-800">${w.en}</span>
                ${w.pos ? `<span class="text-xs font-extrabold bg-slate-100 text-slate-500 px-2 py-0.5 rounded-md">${w.pos}</span>` : ''}
              </div>
              <div class="text-xs font-bold text-slate-400 mt-0.5">${w.ipa}</div>
              <div class="text-sm font-black text-[#1899d6] mt-2">${w.az}</div>
              <div class="text-xs font-semibold text-slate-500 mt-1">${w.def}</div>
            </div>
            <button type="button" class="speak-vocab-btn p-2.5 rounded-xl bg-slate-100 hover:bg-[#ddf4ff] text-slate-600 hover:text-[#1899d6] shrink-0" title="Dinlə">🔊</button>
          `;
          card.querySelector(".speak-vocab-btn").addEventListener("click", () => speakEnglish(w.en));
          listEl.appendChild(card);
        });
      }

      // ==========================================
      // 7. EVENT LISTENERS & INIT
      // ==========================================
      document.getElementById("logo-home-btn").addEventListener("click", () => showView("home"));
      document.getElementById("btn-vocab-nav").addEventListener("click", () => showView("vocab"));
      document.getElementById("btn-vocab-back").addEventListener("click", () => showView("home"));
      document.getElementById("btn-start-all").addEventListener("click", () => startLesson("all"));
      document.getElementById("btn-start-unknown").addEventListener("click", () => startLesson("unknown"));
      document.getElementById("btn-clear-unknown").addEventListener("click", () => {
        state.unknownIds = [];
        saveState();
        renderHome();
      });
      document.getElementById("btn-summary-mistakes").addEventListener("click", () => {
        const missed = game.mistakes.slice();
        startLesson("unknown", missed);
      });
      document.getElementById("btn-quit-game").addEventListener("click", () => showView("home"));
      document.getElementById("btn-check-answer").addEventListener("click", checkAnswer);
      document.getElementById("btn-next-question").addEventListener("click", nextQuestion);
      document.getElementById("btn-summary-home").addEventListener("click", () => showView("home"));
      document.getElementById("btn-summary-retry").addEventListener("click", () => startLesson(game.unitId));
      document.getElementById("vocab-search").addEventListener("input", renderVocabList);
      document.getElementById("vocab-unit-filter").addEventListener("change", renderVocabList);

      btnSoundToggle.addEventListener("click", () => {
        state.soundOn = !state.soundOn;
        saveState();
        updateHeaderStats();
      });

      // Initialize app
      showView("home");
    })();
  </script>
</body>
</html>
