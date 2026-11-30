<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>日商簿記3級 完全網羅マスター辞典＆体系ガイド</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans JP & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Noto+Sans+JP:wght@400;500;600;700&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Inter"', '"Noto Sans JP"', 'sans-serif'],
          }
        }
      }
    }
  </script>
  <style>
    /* スクロールバー調整とカードフリップアニメーション */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .perspective-1000 { perspective: 1000px; }
    .transform-style-3d { transform-style: preserve-3d; }
    .backface-hidden { backface-visibility: hidden; }
    .rotate-y-180 { transform: rotateY(180deg); }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in { animation: fadeIn 0.22s ease-out forwards; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans min-h-screen flex flex-col">

  <!-- ================= ヘッダー ＆ 学習進捗バー ================= -->
  <header class="bg-slate-900 text-white sticky top-0 z-40 shadow-lg border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-3 pb-2">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
        <!-- タイトルロゴ -->
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-500 to-indigo-600 flex items-center justify-center shadow-md shrink-0">
              <i class="fa-solid fa-book-open-reader text-lg text-white"></i>
            </div>
            <div>
              <div class="flex items-center gap-2">
                <span class="text-xs font-bold tracking-wider uppercase bg-blue-500/20 text-blue-300 border border-blue-400/30 px-2 py-0.5 rounded-full">独学合格対応</span>
                <span class="text-xs text-slate-400 hidden sm:inline">全112項目完全収録</span>
              </div>
              <h1 class="text-lg sm:text-xl font-bold tracking-tight text-white">日商簿記3級 完全網羅マスター</h1>
            </div>
          </div>
          <!-- モバイル用進捗数値 -->
          <div class="md:hidden text-right">
            <span id="mobileProgressText" class="text-xs font-bold text-blue-300">習得 0 / 112</span>
          </div>
        </div>

        <!-- 学習進捗バー（PC・タブレット・スマホ共通） -->
        <div class="bg-slate-800/90 border border-slate-700 rounded-xl px-4 py-2 flex items-center gap-4 min-w-[260px] md:w-96">
          <div class="flex-1">
            <div class="flex justify-between items-center text-xs mb-1">
              <span class="text-slate-300 font-medium flex items-center gap-1.5">
                <i class="fa-solid fa-circle-check text-emerald-400"></i> 学習習得率
              </span>
              <span id="progressStats" class="font-bold text-white">0 / 112 項目 (0%)</span>
            </div>
            <div class="w-full h-2 bg-slate-700 rounded-full overflow-hidden">
              <div id="progressBar" class="h-full bg-gradient-to-r from-blue-500 to-emerald-400 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>
          <button id="resetProgressBtn" title="進捗リセット" class="text-xs text-slate-400 hover:text-rose-400 transition p-1.5 rounded-lg hover:bg-slate-700/60">
            <i class="fa-solid fa-rotate-left"></i>
          </button>
        </div>
      </div>

      <!-- メインナビゲーションタブ -->
      <nav class="flex gap-1 sm:gap-2 overflow-x-auto no-scrollbar mt-3 pt-1" role="tablist">
        <button onclick="switchMainTab('dict')" id="tab-dict" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 text-sm font-bold rounded-t-xl transition whitespace-nowrap bg-slate-50 text-slate-900 shadow-sm">
          <i class="fa-solid fa-magnifying-glass text-blue-600"></i>
          <span>1. 用語・勘定科目大辞典</span>
          <span id="dictCountBadge" class="text-xs px-2 py-0.5 rounded-full bg-blue-100 text-blue-700">112</span>
        </button>
        <button onclick="switchMainTab('map')" id="tab-map" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold rounded-t-xl transition whitespace-nowrap text-slate-300 hover:text-white hover:bg-slate-800/70">
          <i class="fa-solid fa-table-columns text-emerald-400"></i>
          <span>2. B/S・P/L ポジションマップ</span>
        </button>
        <button onclick="switchMainTab('guide')" id="tab-guide" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold rounded-t-xl transition whitespace-nowrap text-slate-300 hover:text-white hover:bg-slate-800/70">
          <i class="fa-solid fa-diagram-project text-amber-400"></i>
          <span>3. 重要概念・決算整理まとめ</span>
        </button>
        <button onclick="switchMainTab('quiz')" id="tab-quiz" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold rounded-t-xl transition whitespace-nowrap text-slate-300 hover:text-white hover:bg-slate-800/70">
          <i class="fa-solid fa-bolt text-purple-400"></i>
          <span>4. 単語カード＆4択クイズ</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- ================= メインコンテンツ領域 ================= -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- ==========================================================
         VIEW 1: 用語・勘定科目大辞典
         ========================================================== -->
    <section id="view-dict" class="space-y-5 animate-fade-in">
      <!-- 5要素ホームポジション早見バー -->
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
          <div class="flex items-center gap-2">
            <span class="bg-slate-900 text-white text-xs font-bold px-2.5 py-1 rounded-lg">鉄則</span>
            <p class="text-xs sm:text-sm font-medium text-slate-700">
              迷ったら<strong class="text-slate-900">「5要素のホームポジション」</strong>を確認！増えたら定位置、減ったら逆側に書きます。
            </p>
          </div>
          <div class="flex flex-wrap gap-1.5 text-xs font-semibold">
            <span class="px-2.5 py-1 rounded-lg bg-blue-50 text-blue-700 border border-blue-200">資産：借方（左）</span>
            <span class="px-2.5 py-1 rounded-lg bg-teal-50 text-teal-700 border border-teal-200">評価勘定：貸方（右）</span>
            <span class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 border border-rose-200">負債：貸方（右）</span>
            <span class="px-2.5 py-1 rounded-lg bg-purple-50 text-purple-700 border border-purple-200">純資産：貸方（右）</span>
            <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 border border-emerald-200">収益：貸方（右）</span>
            <span class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 border border-amber-200">費用：借方（左）</span>
          </div>
        </div>
      </div>

      <!-- 検索・フィルターコントロールパネル -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200 space-y-4">
        <!-- 検索入力バー -->
        <div class="flex flex-col sm:flex-row gap-3">
          <div class="relative flex-1">
            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"></i>
            <input
              type="text"
              id="searchInput"
              placeholder="用語名・ふりがな・キーワードで検索（例：うりかけ、減価償却、未払、手形、し・くり・くり・し）"
              class="w-full pl-10 pr-10 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:bg-white transition"
            >
            <button id="clearSearchBtn" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 p-1">
              <i class="fa-solid fa-circle-xmark"></i>
            </button>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <button onclick="resetAllFilters()" class="px-3.5 py-2.5 text-xs font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-xl transition flex items-center gap-1.5">
              <i class="fa-solid fa-filter-circle-xmark"></i> 条件クリア
            </button>
          </div>
        </div>

        <!-- 分類フィルター -->
        <div>
          <div class="text-xs font-bold text-slate-500 mb-2 flex items-center gap-1.5">
            <i class="fa-solid fa-layer-group text-slate-400"></i> 分類・ステータスで絞り込み
          </div>
          <div id="categoryFilterContainer" class="flex flex-wrap gap-1.5">
            <!-- JSで動的生成 -->
          </div>
        </div>

        <!-- 分野タグフィルター -->
        <div>
          <div class="text-xs font-bold text-slate-500 mb-2 flex items-center gap-1.5">
            <i class="fa-solid fa-tags text-slate-400"></i> 出題分野タグで絞り込み
          </div>
          <div id="topicFilterContainer" class="flex flex-wrap gap-1.5">
            <!-- JSで動的生成 -->
          </div>
        </div>
      </div>

      <!-- 検索結果件数バー -->
      <div class="flex items-center justify-between px-1">
        <p id="resultSummaryText" class="text-sm font-semibold text-slate-600">全 112 件を表示中</p>
        <p class="text-xs text-slate-500 hidden sm:block">カードをクリックすると「日常の例え・定番仕訳・ひっかけ注意点」の詳細が開きます</p>
      </div>

      <!-- 用語カードグリッド -->
      <div id="dictionaryGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- JSで動的生成 -->
      </div>
    </section>

    <!-- ==========================================================
         VIEW 2: B/S・P/L ポジションマップ（図解ビュー）
         ========================================================== -->
    <section id="view-map" class="hidden space-y-6 animate-fade-in">
      <!-- 解説＆表示切替ヘッダー -->
      <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-200">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
          <div>
            <h2 class="text-lg sm:text-xl font-bold text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-table-columns text-blue-600"></i>
              貸借対照表（B/S）・損益計算書（P/L）ポジションマップ
            </h2>
            <p class="text-sm text-slate-600 mt-1">
              すべての勘定科目が最終的な決算書の「右側・左側」のどこに載るかを俯瞰できます。<strong>各科目バッジをクリック</strong>すると詳細解説と仕訳例が開きます。
            </p>
          </div>
          <!-- 仕訳科目名 vs 決算書表示名 トグル -->
          <div class="bg-slate-100 p-1.5 rounded-xl flex items-center gap-1 self-start shrink-0 border border-slate-200">
            <button id="mapModeJournalBtn" onclick="setMapDisplayMode('journal')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-sm">
              仕訳の勘定科目名
            </button>
            <button id="mapModeReportBtn" onclick="setMapDisplayMode('report')" class="px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900">
              決算書の表示名で比較 <span class="ml-1 px-1.5 py-0.5 text-[10px] bg-amber-100 text-amber-800 rounded-full">重要</span>
            </button>
          </div>
        </div>
        <!-- モード別補足バナー -->
        <div id="mapReportNotice" class="hidden mt-4 p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-xs sm:text-sm text-amber-900 flex items-start gap-2.5">
          <i class="fa-solid fa-triangle-exclamation text-amber-600 mt-0.5 shrink-0"></i>
          <div>
            <strong>第3問（決算書作成問題）の超重要ルール：</strong>
            期中の仕訳で使う勘定科目と、最終的なB/S・P/Lに書く表示名が異なる項目があります（黄色ハイライト箇所）。下の比較一覧表もあわせて確認しましょう！
          </div>
        </div>
      </div>

      <!-- B/S と P/L の2カラム箱図 -->
      <div class="grid grid-cols-1 xl:grid-cols-2 gap-6">
        <!-- 貸借対照表（B/S）箱図 -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden flex flex-col">
          <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
            <div>
              <span class="text-xs font-bold text-blue-300 uppercase tracking-wider">Balance Sheet (B/S)</span>
              <h3 class="text-base sm:text-lg font-bold">貸借対照表（決算日時点の財政状態）</h3>
            </div>
            <span class="text-xs bg-slate-800 border border-slate-700 px-2.5 py-1 rounded-lg text-slate-300">左合計 ＝ 右合計</span>
          </div>

          <div class="p-4 sm:p-5 flex-1 grid grid-cols-1 sm:grid-cols-2 gap-3 bg-slate-50/60">
            <!-- 左側：資産の部（＋評価勘定の控除） -->
            <div class="bg-blue-50/70 border-2 border-blue-200 rounded-xl p-3.5 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between border-b border-blue-200 pb-2 mb-3">
                  <span class="font-bold text-blue-900 text-sm flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-blue-600"></span> 資産の部
                  </span>
                  <span class="text-[11px] font-bold bg-blue-600 text-white px-2 py-0.5 rounded">借方（左）＋</span>
                </div>
                <div id="bsAssetsContainer" class="space-y-3">
                  <!-- JSで資産グループ＋評価勘定控除表示を描画 -->
                </div>
              </div>
              <div class="mt-4 pt-2.5 border-t border-blue-200 text-xs text-blue-800 font-medium flex justify-between">
                <span>集まるもの：現金・権利・財産</span>
                <span>評価勘定は△控除</span>
              </div>
            </div>

            <!-- 右側：負債の部（上） ＋ 純資産の部（下） -->
            <div class="flex flex-col gap-3">
              <!-- 負債の部 -->
              <div class="bg-rose-50/70 border-2 border-rose-200 rounded-xl p-3.5 flex-1">
                <div class="flex items-center justify-between border-b border-rose-200 pb-2 mb-3">
                  <span class="font-bold text-rose-900 text-sm flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-rose-600"></span> 負債の部
                  </span>
                  <span class="text-[11px] font-bold bg-rose-600 text-white px-2 py-0.5 rounded">貸方（右）＋</span>
                </div>
                <div id="bsLiabilitiesContainer" class="space-y-3">
                  <!-- JSで負債グループを描画 -->
                </div>
              </div>

              <!-- 純資産の部 -->
              <div class="bg-purple-50/70 border-2 border-purple-200 rounded-xl p-3.5">
                <div class="flex items-center justify-between border-b border-purple-200 pb-2 mb-3">
                  <span class="font-bold text-purple-900 text-sm flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-purple-600"></span> 純資産の部（資本）
                  </span>
                  <span class="text-[11px] font-bold bg-purple-600 text-white px-2 py-0.5 rounded">貸方（右）＋</span>
                </div>
                <div id="bsEquityContainer" class="flex flex-wrap gap-1.5">
                  <!-- JSで純資産グループを描画 -->
                </div>
                <p class="mt-2.5 text-[11px] text-purple-800 bg-purple-100/80 rounded-lg px-2.5 py-1.5">
                  <i class="fa-solid fa-link mr-1"></i>P/Lで計算された<strong>「当期純利益」</strong>は、決算で<strong>繰越利益剰余金</strong>に加算されてB/Sとつながります！
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- 損益計算書（P/L）箱図 -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden flex flex-col">
          <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
            <div>
              <span class="text-xs font-bold text-emerald-300 uppercase tracking-wider">Profit & Loss Statement (P/L)</span>
              <h3 class="text-base sm:text-lg font-bold">損益計算書（1年間の経営成績）</h3>
            </div>
            <span class="text-xs bg-slate-800 border border-slate-700 px-2.5 py-1 rounded-lg text-slate-300">収益 − 費用 ＝ 利益</span>
          </div>

          <div class="p-4 sm:p-5 flex-1 grid grid-cols-1 sm:grid-cols-2 gap-3 bg-slate-50/60">
            <!-- 左側：費用の部 ＋ 当期純利益 -->
            <div class="flex flex-col gap-3">
              <div class="bg-amber-50/70 border-2 border-amber-200 rounded-xl p-3.5 flex-1">
                <div class="flex items-center justify-between border-b border-amber-200 pb-2 mb-3">
                  <span class="font-bold text-amber-900 text-sm flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span> 費用の部
                  </span>
                  <span class="text-[11px] font-bold bg-amber-600 text-white px-2 py-0.5 rounded">借方（左）＋</span>
                </div>
                <div id="plExpensesContainer" class="space-y-3">
                  <!-- JSで費用グループを描画 -->
                </div>
              </div>

              <!-- 差額：当期純利益 -->
              <div class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white rounded-xl p-3.5 shadow-sm">
                <div class="flex items-center justify-between">
                  <span class="font-bold text-sm flex items-center gap-1.5">
                    <i class="fa-solid fa-crown text-amber-300"></i> 当期純利益（黒字の差額）
                  </span>
                  <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded">収益 ＞ 費用のとき</span>
                </div>
                <p class="text-xs text-indigo-100 mt-1">
                  収益合計のほうが大きい場合、左右を一致させるため左下に「当期純利益」が入り、純資産を増やします（※赤字＝当期純損失なら右下に入ります）。
                </p>
              </div>
            </div>

            <!-- 右側：収益の部 -->
            <div class="bg-emerald-50/70 border-2 border-emerald-200 rounded-xl p-3.5 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between border-b border-emerald-200 pb-2 mb-3">
                  <span class="font-bold text-emerald-900 text-sm flex items-center gap-1.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span> 収益の部
                  </span>
                  <span class="text-[11px] font-bold bg-emerald-600 text-white px-2 py-0.5 rounded">貸方（右）＋</span>
                </div>
                <div id="plRevenuesContainer" class="space-y-3">
                  <!-- JSで収益グループを描画 -->
                </div>
              </div>
              <div class="mt-4 pt-2.5 border-t border-emerald-200 text-xs text-emerald-800 font-medium">
                毎年決算が終わるとP/L項目はリセット（残高ゼロに締切）され、翌期はまた0円から集計します。
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 仕訳の勘定科目名 vs 決算書（B/S・P/L）の表示名 完全対照表 -->
      <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-200">
        <h3 class="text-base sm:text-lg font-bold text-slate-900 mb-3 flex items-center gap-2">
          <i class="fa-solid fa-right-left text-amber-500"></i>
          テスト頻出！「仕訳上の勘定科目」と「決算書（B/S・P/L）の表示名」の違い一覧
        </h3>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                <th class="py-2.5 px-3 font-bold">掲載先</th>
                <th class="py-2.5 px-3 font-bold">期中・決算整理仕訳で使う勘定科目</th>
                <th class="py-2.5 px-3 font-bold">B/S・P/Lに書く正式表示名</th>
                <th class="py-2.5 px-3 font-bold">試験での注意点・理由</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 font-bold text-xs">B/S 資産</span></td>
                <td class="py-2.5 px-3 font-medium">現金、小口現金、当座預金、普通預金、定期預金</td>
                <td class="py-2.5 px-3 font-bold text-blue-700">現金及び預金（または現金預金）</td>
                <td class="py-2.5 px-3 text-slate-600">手元の現金と銀行預金はすべて合算して1行で表示します（当座預金が貸方残高＝当座借越のときは負債へ！）。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 font-bold text-xs">B/S 資産</span></td>
                <td class="py-2.5 px-3 font-medium">繰越商品</td>
                <td class="py-2.5 px-3 font-bold text-blue-700">商品</td>
                <td class="py-2.5 px-3 text-slate-600">期末に残っている商品の在庫は、外部向け決算書では「商品」と表示します。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 font-bold text-xs">B/S 資産</span></td>
                <td class="py-2.5 px-3 font-medium">前払家賃、前払保険料、前払利息 など</td>
                <td class="py-2.5 px-3 font-bold text-blue-700">前払費用</td>
                <td class="py-2.5 px-3 text-slate-600">費用の繰り延べ項目はすべて合算して「前払費用」にまとめます（※商品手付金の「前払金」とは混ぜない！）。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 font-bold text-xs">B/S 資産</span></td>
                <td class="py-2.5 px-3 font-medium">未収利息、未収家賃、未収手数料 など</td>
                <td class="py-2.5 px-3 font-bold text-blue-700">未収収益</td>
                <td class="py-2.5 px-3 text-slate-600">収益の見越し項目は「未収収益」にまとめます（※備品売却などの「未収入金」とは混ぜない！）。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-bold text-xs">B/S 負債</span></td>
                <td class="py-2.5 px-3 font-medium">未払利息、未払家賃、未払給料 など</td>
                <td class="py-2.5 px-3 font-bold text-rose-700">未払費用</td>
                <td class="py-2.5 px-3 text-slate-600">費用の見越し項目は「未払費用」にまとめます（※備品購入などの「未払金」とは混ぜない！）。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-bold text-xs">B/S 負債</span></td>
                <td class="py-2.5 px-3 font-medium">前受家賃、前受利息、前受地代 など</td>
                <td class="py-2.5 px-3 font-bold text-rose-700">前受収益</td>
                <td class="py-2.5 px-3 text-slate-600">収益の繰り延べ項目は「前受収益」にまとめます（※商品手付金の「前受金」とは混ぜない！）。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-amber-100 text-amber-800 font-bold text-xs">P/L 費用</span></td>
                <td class="py-2.5 px-3 font-medium">仕入（決算整理後の借方残高）</td>
                <td class="py-2.5 px-3 font-bold text-amber-700">売上原価</td>
                <td class="py-2.5 px-3 text-slate-600">「し・くり・くり・し」の決算整理を行った後の仕入勘定の残高は、P/Lでは「売上原価」として記載します。</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-800 font-bold text-xs">P/L 収益</span></td>
                <td class="py-2.5 px-3 font-medium">売上</td>
                <td class="py-2.5 px-3 font-bold text-emerald-700">売上高</td>
                <td class="py-2.5 px-3 text-slate-600">P/L上では1年間の売上の合計額という意味で「売上高」と表記します。</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==========================================================
         VIEW 3: 重要概念・決算整理まとめ（体系ガイド）
         ========================================================== -->
    <section id="view-guide" class="hidden space-y-6 animate-fade-in">
      <!-- クイックジャンプナビ -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200">
        <h2 class="text-lg sm:text-xl font-bold text-slate-900 mb-2 flex items-center gap-2">
          <i class="fa-solid fa-compass text-amber-500"></i>
          日商簿記3級 7大重要テーマ体系ガイド
        </h2>
        <p class="text-sm text-slate-600 mb-3">
          単語の暗記だけでは解けない「簿記一巡の仕組み」「決算整理仕訳の4本柱」「税金・帳簿・伝票」を、理由と図解で体系的に整理しています。
        </p>
        <div class="flex flex-wrap gap-2 text-xs font-bold">
          <a href="#guide-sec-1" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">① 5要素と簿記一巡</a>
          <a href="#guide-sec-2" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">② 三分法と売上原価・有高帳</a>
          <a href="#guide-sec-3" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">③ 減価償却と固定資産売却</a>
          <a href="#guide-sec-4" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">④ 貸倒引当金と貸倒処理</a>
          <a href="#guide-sec-5" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">⑤ 経過勘定4パターン</a>
          <a href="#guide-sec-6" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">⑥ 消費税・法人税等</a>
          <a href="#guide-sec-7" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">⑦ 補助簿・3伝票制・証ひょう</a>
        </div>
      </div>

      <!-- ① 簿記の5要素と簿記一巡の流れ -->
      <article id="guide-sec-1" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-blue-600 text-white font-bold flex items-center justify-center shrink-0">1</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">簿記の5要素・借方貸方の鉄則 ＆ 簿記一巡の流れ</h3>
            <p class="text-xs text-slate-500">第1問〜第3問すべての土台になる最重要ルール</p>
          </div>
        </div>

        <!-- 簿記一巡ステップ図 -->
        <div class="bg-slate-50 rounded-xl p-4 border border-slate-200">
          <p class="text-xs font-bold text-slate-600 mb-3 uppercase tracking-wider">1年間のゴールまでの7ステップ（簿記一巡の手続き）</p>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-7 gap-2 text-xs">
            <div class="bg-white p-3 rounded-xl border border-slate-200 shadow-sm">
              <div class="font-bold text-blue-600 mb-1">STEP 1：取引発生</div>
              <p class="text-slate-600">証ひょう（請求書・領収書等）をもとに金額が動いた事実を確認。</p>
            </div>
            <div class="bg-white p-3 rounded-xl border border-slate-200 shadow-sm">
              <div class="font-bold text-blue-600 mb-1">STEP 2：仕訳帳</div>
              <p class="text-slate-600">取引を日付順に借方（左）・貸方（右）に分けて記録（主要簿①）。</p>
            </div>
            <div class="bg-white p-3 rounded-xl border border-slate-200 shadow-sm">
              <div class="font-bold text-blue-600 mb-1">STEP 3：総勘定元帳</div>
              <p class="text-slate-600">仕訳帳から勘定科目ごとの集計部屋へ<strong>転記</strong>（主要簿②）。</p>
            </div>
            <div class="bg-white p-3 rounded-xl border border-slate-200 shadow-sm">
              <div class="font-bold text-indigo-600 mb-1">STEP 4：試算表</div>
              <p class="text-slate-600">転記ミスがないか「借方合計＝貸方合計」で検算チェック。</p>
            </div>
            <div class="bg-amber-50 p-3 rounded-xl border border-amber-200 shadow-sm">
              <div class="font-bold text-amber-700 mb-1">STEP 5：決算整理</div>
              <p class="text-slate-700">在庫・減価償却・引当金・前払未払など期末のズレを修正！</p>
            </div>
            <div class="bg-emerald-50 p-3 rounded-xl border border-emerald-200 shadow-sm">
              <div class="font-bold text-emerald-700 mb-1">STEP 6：B/S・P/L作成</div>
              <p class="text-slate-700">1年間の経営成績（P/L）と期末の財政状態（B/S）を完成させる。</p>
            </div>
            <div class="bg-purple-50 p-3 rounded-xl border border-purple-200 shadow-sm">
              <div class="font-bold text-purple-700 mb-1">STEP 7：帳簿締切・翌期首</div>
              <p class="text-slate-700">収益・費用を損益勘定へ集めてゼロにし、翌期首に<strong>再振替仕訳</strong>を行う。</p>
            </div>
          </div>
        </div>
      </article>

      <!-- ② 商品売買（三分法）と売上原価の算定（「し・くり・くり・し」）・商品有高帳 -->
      <article id="guide-sec-2" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-amber-500 text-white font-bold flex items-center justify-center shrink-0">2</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">商品売買（三分法）と売上原価算定（「し・くり・くり・し」）・商品有高帳</h3>
            <p class="text-xs text-slate-500">「今年売れた商品の原価」だけをP/Lの費用にする仕組み</p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <div class="bg-amber-50/60 border border-amber-200 rounded-xl p-4 space-y-2.5">
            <h4 class="font-bold text-sm text-amber-900">なぜ決算で「し・くり・くり・し」をするのか？</h4>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
              期中は商品を仕入れるたびに全額「仕入（費用）」として記録しています。しかし決算では<strong>「実際に今年売れた商品の原価（＝売上原価）」</strong>に直す必要があります。<br>
              <strong>売上原価 ＝ ①期首在庫 ＋ ②当期仕入高 − ③期末在庫</strong>
            </p>
            <div class="bg-white rounded-lg p-3 border border-amber-200 text-xs space-y-2">
              <div class="flex justify-between font-bold text-slate-800 border-b pb-1">
                <span>1行目：（借）仕入 ××× ／（貸）繰越商品 ×××</span>
                <span class="text-amber-700">期首在庫を仕入に足す</span>
              </div>
              <p class="text-slate-600">前期から残っていた期首在庫は「今年売れたはず」なので、資産（繰越商品）から抜いて今年の「仕入」に合流させます。</p>
              <div class="flex justify-between font-bold text-slate-800 border-b pb-1 pt-1">
                <span>2行目：（借）繰越商品 △△△ ／（貸）仕入 △△△</span>
                <span class="text-blue-700">期末在庫を仕入から引く</span>
              </div>
              <p class="text-slate-600">今年売れ残った期末在庫はまだ売れていないため、今年の「仕入」から差し引き、来期へ繰り越す資産（繰越商品）にします。</p>
            </div>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-2.5">
            <h4 class="font-bold text-sm text-slate-900">商品有高帳（しょうひんありだかちょう）の2つの単価計算</h4>
            <p class="text-xs text-slate-600">同じ商品でも仕入れる日によって単価が違うとき、払出単価（売れた分の原価）をどう計算するかが第2問で頻出です。</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
              <div class="bg-white p-3 rounded-lg border border-slate-200">
                <div class="font-bold text-blue-700 mb-1">① 先入先出法（さきいれさきだしほう）</div>
                <p class="text-slate-600"><strong>「先に仕入れた古い在庫から順番に売れていく」</strong>とみなす方法。コンビニのおにぎりを手前（古い順）から売るイメージ。単価が違う在庫は中括弧｛ ｝で分けて書きます。</p>
              </div>
              <div class="bg-white p-3 rounded-lg border border-slate-200">
                <div class="font-bold text-emerald-700 mb-1">② 移動平均法（いどうへいきんほう）</div>
                <p class="text-slate-600"><strong>「異なる単価で仕入れるたびに、その都度平均単価をやり直す」</strong>方法。ガソリンタンクの中で古い油と新しい油が混ざるイメージ。（残高金額＋受入金額）÷合計数量で平均を出します。</p>
              </div>
            </div>
            <p class="text-[11px] text-rose-700 font-medium bg-rose-50 px-2.5 py-1.5 rounded-lg border border-rose-200">
              ※ひっかけ注意：商品有高帳はすべて<strong>「原価（仕入値）」</strong>で記入します！問題文の「売価（売値）」を絶対に書き込まないこと！
            </p>
          </div>
        </div>
      </article>

      <!-- ③ 減価償却と固定資産の売却 -->
      <article id="guide-sec-3" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-teal-600 text-white font-bold flex items-center justify-center shrink-0">3</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">減価償却（定額法・間接法・月割計算）と固定資産の売却</h3>
            <p class="text-xs text-slate-500">1年以上使う財産（建物・備品・車両）のコスト配分と手放すときの処理 ※土地は価値が減らないため減価償却しない！</p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 text-xs sm:text-sm">
          <div class="bg-teal-50/60 border border-teal-200 rounded-xl p-4 space-y-2">
            <h4 class="font-bold text-teal-900">減価償却の計算式と3つの鉄則</h4>
            <div class="bg-white p-3 rounded-lg border border-teal-200 font-bold text-center text-slate-800">
              1年分の減価償却費 ＝（取得原価 − 残存価額）÷ 耐用年数
            </div>
            <ul class="space-y-1.5 text-xs text-slate-700 list-disc pl-4">
              <li><strong>付随費用は取得原価に含める：</strong>仲介手数料・設置工事費・運送費などは本体価格に足して「取得原価」にする。</li>
              <li><strong>期中取得は必ず月割計算：</strong>期の途中で買ったら「× 使った月数 ÷ 12ヶ月」を絶対に忘れない。</li>
              <li><strong>間接法の仕訳：</strong>（借）減価償却費［費用＋］ ／ （貸）〇〇減価償却累計額［資産のマイナス＋］</li>
            </ul>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-2">
            <h4 class="font-bold text-slate-900">固定資産を途中で売ったときの4ステップ手順</h4>
            <ol class="space-y-1.5 text-xs text-slate-700 list-decimal pl-4">
              <li>期首から売却日までの<strong>当期分の減価償却費（月割）</strong>を先に計上するか確認。</li>
              <li>貸方（右）に<strong>元の取得原価</strong>（例：備品 300,000）を書いて資産を消す。</li>
              <li>借方（左）に今まで貯まった<strong>減価償却累計額</strong>を書いてセットで消す＋<strong>受け取る代金</strong>（現金や未収入金）を書く。</li>
              <li>最後に左右の差額を計算！今ある価値（帳簿価額）より高く売れれば貸方に<strong>「固定資産売却益（収益）」</strong>、安くしか売れなければ借方に<strong>「固定資産売却損（費用）」</strong>を書く。</li>
            </ol>
          </div>
        </div>
      </article>

      <!-- ④ 貸倒引当金（差額補充法）と貸倒れ処理 -->
      <article id="guide-sec-4" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-rose-600 text-white font-bold flex items-center justify-center shrink-0">4</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">貸倒引当金（差額補充法）と「いつ発生した債権か」で変わる貸倒処理</h3>
            <p class="text-xs text-slate-500">売掛金・受取手形・電子記録債権が回収不能になるリスクへの備え</p>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
          <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-1.5">
            <div class="font-bold text-slate-900 text-sm">① 決算での設定（差額補充法）</div>
            <p class="text-slate-600">「期末残高 × 設定率」で目標額を出し、<strong>すでに残っている貸倒引当金との不足分（差額）だけ</strong>を追加計上します。</p>
            <div class="bg-white p-2 rounded border text-[11px] font-mono">
              （借）貸倒引当金繰入 ×××<br>　／（貸）貸倒引当金 ×××
            </div>
          </div>
          <div class="bg-rose-50/70 p-3.5 rounded-xl border border-rose-200 space-y-1.5">
            <div class="font-bold text-rose-900 text-sm">② 【前期以前】の売掛金が倒産！</div>
            <p class="text-slate-700">前期の決算ですでに引当金（バリア）を用意してあるため、<strong>まず「貸倒引当金」を取り崩し</strong>、足りない分だけ「貸倒損失」にします。</p>
            <div class="bg-white p-2 rounded border border-rose-200 text-[11px] font-mono">
              （借）貸倒引当金 3,000<br>（借）貸倒損失　 7,000<br>　／（貸）売掛金 10,000
            </div>
          </div>
          <div class="bg-amber-50/70 p-3.5 rounded-xl border border-amber-200 space-y-1.5">
            <div class="font-bold text-amber-900 text-sm">③ 【当期発生】の売掛金が倒産！</div>
            <p class="text-slate-700">今年売ったばかりの分にはまだ引当金を設定していないため、引当金が残っていても使わず<strong>全額「貸倒損失（費用）」</strong>で処理します！</p>
            <div class="bg-white p-2 rounded border border-amber-200 text-[11px] font-mono">
              （借）貸倒損失 10,000<br>　／（貸）売掛金 10,000<br>※前期に貸し倒れた分が奇跡的に回収できたら<strong>「償却債権取立益（収益）」</strong>！
            </div>
          </div>
        </div>
      </article>

      <!-- ⑤ 経過勘定4パターン比較表 -->
      <article id="guide-sec-5" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-indigo-600 text-white font-bold flex items-center justify-center shrink-0">5</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">経過勘定4パターン（費用・収益の繰り延べと見越し ＆ 再振替仕訳）</h3>
            <p class="text-xs text-slate-500">「現金の動き」ではなく「当期の期間に対応する分」にそろえる決算整理</p>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                <th class="py-2.5 px-3 font-bold">パターン</th>
                <th class="py-2.5 px-3 font-bold">やりたい調整（月割の対象）</th>
                <th class="py-2.5 px-3 font-bold">決算整理仕訳（期末）</th>
                <th class="py-2.5 px-3 font-bold">登場する経過勘定の分類</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr>
                <td class="py-2.5 px-3 font-bold text-blue-800">① 費用の前払い（繰延）</td>
                <td class="py-2.5 px-3">払いすぎた<strong>「次期分」</strong>を今年の費用から減らす</td>
                <td class="py-2.5 px-3 font-mono text-xs">（借）<strong>前払保険料</strong> ／（貸）支払保険料</td>
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 font-bold text-xs">資産（サービスを受ける権利）</span></td>
              </tr>
              <tr>
                <td class="py-2.5 px-3 font-bold text-rose-800">② 収益の前受け（繰延）</td>
                <td class="py-2.5 px-3">もらいすぎた<strong>「次期分」</strong>を今年の収益から減らす</td>
                <td class="py-2.5 px-3 font-mono text-xs">（借）受取家賃 ／（貸）<strong>前受家賃</strong></td>
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-bold text-xs">負債（サービスを提供する義務）</span></td>
              </tr>
              <tr>
                <td class="py-2.5 px-3 font-bold text-rose-800">③ 費用の未払い（見越）</td>
                <td class="py-2.5 px-3">まだ払っていない<strong>「当期分」</strong>を今年の費用に足す</td>
                <td class="py-2.5 px-3 font-mono text-xs">（借）支払利息 ／（貸）<strong>未払利息</strong></td>
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-bold text-xs">負債（後で支払う義務）</span></td>
              </tr>
              <tr>
                <td class="py-2.5 px-3 font-bold text-blue-800">④ 収益の未収（見越）</td>
                <td class="py-2.5 px-3">まだ受け取っていない<strong>「当期分」</strong>を今年の収益に足す</td>
                <td class="py-2.5 px-3 font-mono text-xs">（借）<strong>未収利息</strong> ／（貸）受取利息</td>
                <td class="py-2.5 px-3"><span class="px-2 py-0.5 rounded bg-blue-100 text-blue-800 font-bold text-xs">資産（後で受け取る権利）</span></td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-xs text-slate-600 bg-slate-50 p-3 rounded-xl border border-slate-200">
          <strong>翌期首（4月1日）の再振替仕訳：</strong>4パターンすべて、決算の翌日に<strong>「借方と貸方をそのまま逆にした仕訳」</strong>を行い、経過勘定をゼロに戻してから新しい1年をスタートします。
        </p>
      </article>

      <!-- ⑥ 税金処理（消費税・法人税等・租税公課） -->
      <article id="guide-sec-6" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-purple-600 text-white font-bold flex items-center justify-center shrink-0">6</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">3つの税金処理の違い（消費税・法人税等・租税公課）</h3>
            <p class="text-xs text-slate-500">どの税金がどの勘定科目になるかをスッキリ整理</p>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
          <div class="bg-blue-50/50 p-4 rounded-xl border border-blue-200 space-y-2">
            <h4 class="font-bold text-blue-900 text-sm">① 消費税（税抜方式）</h4>
            <p class="text-slate-700">会社は消費者から預かった消費税と、仕入時に払った消費税の差額を納めます（会社の収益・費用にはなりません）。</p>
            <ul class="space-y-1 text-slate-700">
              <li>・仕入時：<strong>仮払消費税</strong>（資産）</li>
              <li>・売上時：<strong>仮受消費税</strong>（負債）</li>
              <li>・決算相殺：預かった方が多ければ差額を<strong>未払消費税</strong>（負債）、払った方が多ければ<strong>未収還付消費税</strong>（資産）へ！</li>
            </ul>
          </div>
          <div class="bg-purple-50/50 p-4 rounded-xl border border-purple-200 space-y-2">
            <h4 class="font-bold text-purple-900 text-sm">② 法人税・住民税・事業税</h4>
            <p class="text-slate-700">会社の「1年間の利益」に対してかかる税金です。</p>
            <ul class="space-y-1 text-slate-700">
              <li>・中間納付時：<strong>仮払法人税等</strong>（資産）</li>
              <li>・決算確定時：年税額を<strong>法人税、住民税及び事業税</strong>（費用）に計上し、中間納付分を引いた残りを<strong>未払法人税等</strong>（負債）にする。</li>
            </ul>
          </div>
          <div class="bg-amber-50/50 p-4 rounded-xl border border-amber-200 space-y-2">
            <h4 class="font-bold text-amber-900 text-sm">③ 租税公課（そぜいこうか）</h4>
            <p class="text-slate-700">利益に関係なく事業を行う上でかかる税金で、買った・払った時点でそのまま<strong>費用</strong>にします。</p>
            <ul class="space-y-1 text-slate-700">
              <li>・<strong>収入印紙</strong>（領収書や契約書に貼る印紙）</li>
              <li>・<strong>固定資産税</strong>（土地や建物にかかる税金）</li>
              <li>・<strong>自動車税</strong>（営業車にかかる税金）</li>
            </ul>
          </div>
        </div>
      </article>

      <!-- ⑦ 補助簿・3伝票制・証ひょう -->
      <article id="guide-sec-7" class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center gap-2.5 border-b border-slate-100 pb-3">
          <span class="w-8 h-8 rounded-lg bg-slate-700 text-white font-bold flex items-center justify-center shrink-0">7</span>
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900">補助簿の選択（第2問対策）・3伝票制・証ひょう</h3>
            <p class="text-xs text-slate-500">取引ごとに「どの補助簿に記入されるか」と伝票起票ルール</p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 text-xs">
          <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-2">
            <h4 class="font-bold text-slate-900 text-sm">主要簿と補助簿の全体構成</h4>
            <ul class="space-y-1.5 text-slate-700">
              <li><strong>【主要簿（必須の2冊）】</strong>：<strong>仕訳帳</strong>、<strong>総勘定元帳</strong></li>
              <li><strong>【補助記入帳（取引明細）】</strong>：現金出納帳、小口現金出納帳、当座預金出納帳、仕入帳、売上帳、受取手形記入帳、支払手形記入帳</li>
              <li><strong>【補助元帳（内訳管理）】</strong>：売掛金元帳（得意先元帳）、買掛金元帳（仕入先元帳）、商品有高帳、固定資産台帳</li>
            </ul>
            <p class="text-[11px] text-blue-800 bg-blue-50 p-2 rounded border border-blue-200">
              <strong>例：掛けで商品を売り上げたとき記入する補助簿は？</strong><br>
              →「売上帳」「売掛金元帳」「商品有高帳」の3つ！（現金は動いていないので現金出納帳には書きません）
            </p>
          </div>

          <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-2">
            <h4 class="font-bold text-slate-900 text-sm">3伝票制の起票ルール（仕訳帳の代わりに使う紙）</h4>
            <ul class="space-y-1.5 text-slate-700">
              <li><span class="font-bold text-rose-600">入金伝票</span>：<strong>「（借方）現金」</strong>が確定している伝票。相手科目だけを書く。</li>
              <li><span class="font-bold text-blue-600">出金伝票</span>：<strong>「（貸方）現金」</strong>が確定している伝票。相手科目だけを書く。</li>
              <li><span class="font-bold text-slate-800">振替伝票</span>：現金以外のすべての取引を書く伝票（借方・貸方の両方を書く）。</li>
            </ul>
            <div class="bg-white p-2.5 rounded-lg border border-slate-200 text-slate-700">
              <strong>一部現金取引（例：商品10,000円を売り、うち3,000円は現金、残りは掛け）：</strong><br>
              ①<strong>取引を分解する方法</strong>：入金伝票（売上 3,000）＋ 振替伝票（売掛金 7,000／売上 7,000）<br>
              ②<strong>いったん全額掛けとみなす方法</strong>：振替伝票（売掛金 10,000／売上 10,000）＋ 入金伝票（売掛金 3,000）
            </div>
          </div>
        </div>
      </article>
    </section>

    <!-- ==========================================================
         VIEW 4: フラッシュカード ＆ 4択スピード確認クイズ
         ========================================================== -->
    <section id="view-quiz" class="hidden space-y-6 animate-fade-in">
      <!-- サブモード切替バー -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h2 class="text-lg sm:text-xl font-bold text-slate-900 flex items-center gap-2">
            <i class="fa-solid fa-bolt text-purple-600"></i>
            アウトプット実戦トレーニング
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-0.5">インプットした知識を単語カードめくりと本試験形式4択テストで即定着させましょう。</p>
        </div>
        <div class="bg-slate-100 p-1.5 rounded-xl flex items-center gap-1 self-start border border-slate-200 shrink-0">
          <button id="subTabFlashBtn" onclick="switchQuizSubMode('flashcard')" class="px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-sm">
            <i class="fa-solid fa-clone mr-1 text-blue-600"></i> 単語カードめくり
          </button>
          <button id="subTabMcqBtn" onclick="switchQuizSubMode('mcq')" class="px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900">
            <i class="fa-solid fa-list-check mr-1 text-purple-600"></i> 4択スピードテスト（10問）
          </button>
        </div>
      </div>

      <!-- モードA：フラッシュカード（単語カードめくり） -->
      <div id="flashcardPanel" class="space-y-5">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <span class="text-xs font-bold text-slate-600">出題対象：</span>
            <select id="flashDeckSelect" onchange="initFlashcards()" class="text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg px-3 py-1.5 font-semibold focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="all">全112項目（すべて）</option>
              <option value="unmastered">未習得の項目のみ</option>
              <option value="bookmarked">ブックマークした重要項目</option>
              <option value="accounts">勘定科目のみ（B/S・P/L項目）</option>
              <option value="concepts">基本概念・決算・帳簿用語のみ</option>
            </select>
            <button onclick="shuffleFlashcards()" class="px-3 py-1.5 text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg transition flex items-center gap-1.5">
              <i class="fa-solid fa-shuffle"></i> シャッフル
            </button>
          </div>
          <span id="flashCounterText" class="text-xs sm:text-sm font-bold text-slate-700">1 / 112</span>
        </div>

        <!-- フリップカード本体 -->
        <div id="flashcardEmptyState" class="hidden bg-white rounded-2xl p-10 text-center border border-slate-200 shadow-sm">
          <i class="fa-solid fa-trophy text-4xl text-amber-400 mb-3"></i>
          <p class="font-bold text-slate-800">該当するカードがありません！</p>
          <p class="text-xs text-slate-500 mt-1">出題対象プルダウンを「全112項目」に切り替えて学習を続けましょう。</p>
        </div>

        <div id="flashcardStage" class="max-w-2xl mx-auto space-y-4">
          <div onclick="flipCurrentCard()" class="perspective-1000 cursor-pointer select-none">
            <div id="flashcardInner" class="relative w-full min-h-[320px] sm:min-h-[340px] transition-transform duration-500 transform-style-3d">
              <!-- 表面 -->
              <div class="absolute inset-0 backface-hidden bg-white rounded-3xl shadow-md border-2 border-slate-200 p-6 sm:p-8 flex flex-col items-center justify-center text-center">
                <span id="fcFrontTopic" class="text-xs font-bold px-3 py-1 rounded-full bg-slate-100 text-slate-600 mb-4">分野</span>
                <p id="fcFrontReading" class="text-xs sm:text-sm text-slate-400 font-medium mb-1">ふりがな</p>
                <h3 id="fcFrontTitle" class="text-2xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-6">用語名</h3>
                <p class="text-xs text-slate-500 bg-slate-50 px-4 py-2 rounded-full border border-slate-200">
                  <i class="fa-regular fa-hand-pointer mr-1 text-blue-500"></i> クリックして「分類・ホームポジション・意味・仕訳」を確認
                </p>
              </div>

              <!-- 裏面 -->
              <div class="absolute inset-0 backface-hidden rotate-y-180 bg-slate-900 text-white rounded-3xl shadow-md border-2 border-slate-700 p-6 sm:p-7 flex flex-col justify-between overflow-y-auto">
                <div class="space-y-3">
                  <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-700 pb-2.5">
                    <div class="flex items-center gap-2">
                      <span id="fcBackCatBadge" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-blue-500 text-white">資産</span>
                      <span id="fcBackHomeBadge" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-slate-800 text-blue-300 border border-slate-700">増えたら：借方（左）</span>
                    </div>
                    <span id="fcBackTitleSmall" class="text-sm font-bold text-slate-300">用語名</span>
                  </div>
                  <div>
                    <div class="text-[11px] text-slate-400 font-bold mb-0.5">一言でいうと</div>
                    <p id="fcBackShort" class="text-sm sm:text-base font-bold text-white leading-snug"></p>
                  </div>
                  <div>
                    <div class="text-[11px] text-slate-400 font-bold mb-0.5">定番仕訳・ポイント</div>
                    <div id="fcBackJournal" class="text-xs bg-slate-800/90 border border-slate-700 rounded-xl p-3 font-mono text-emerald-300"></div>
                  </div>
                  <div>
                    <div class="text-[11px] text-amber-300 font-bold mb-0.5"><i class="fa-solid fa-triangle-exclamation mr-1"></i>混同・ひっかけ注意</div>
                    <p id="fcBackTrap" class="text-xs text-slate-300 leading-relaxed"></p>
                  </div>
                </div>
                <div class="pt-3 text-center text-[11px] text-slate-400">クリックで表面に戻る</div>
              </div>
            </div>
          </div>

          <!-- フラッシュカード操作ボタン -->
          <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
            <button onclick="moveFlashcard(-1)" class="px-4 py-2.5 rounded-xl bg-white border border-slate-300 hover:bg-slate-50 text-sm font-bold text-slate-700 transition">
              <i class="fa-solid fa-arrow-left mr-1"></i> 前へ
            </button>
            <div class="flex items-center gap-2">
              <button id="fcMasterBtn" onclick="toggleCurrentFlashcardMaster()" class="px-4 py-2.5 rounded-xl text-sm font-bold transition border">
                習得済みにする
              </button>
              <button onclick="openCurrentFlashcardDetail()" class="px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-xs sm:text-sm font-semibold text-slate-700 transition">
                詳細を開く
              </button>
            </div>
            <button onclick="moveFlashcard(1)" class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-sm font-bold text-white shadow-sm transition">
              次へ <i class="fa-solid fa-arrow-right ml-1"></i>
            </button>
          </div>
        </div>
      </div>

      <!-- モードB：混同しやすい勘定科目・仕訳4択スピードテスト -->
      <div id="mcqPanel" class="hidden max-w-3xl mx-auto space-y-5">
        <div id="mcqActiveBox" class="bg-white rounded-2xl p-5 sm:p-7 shadow-sm border border-slate-200 space-y-5">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <div class="flex items-center gap-2">
              <span id="mcqStepBadge" class="px-3 py-1 rounded-full bg-purple-100 text-purple-800 text-xs font-bold">第 1 / 10 問</span>
              <span id="mcqCategoryTag" class="text-xs font-semibold text-slate-500">ひっかけ仕訳・科目判定</span>
            </div>
            <span id="mcqScoreLive" class="text-xs sm:text-sm font-bold text-emerald-700">正解数：0</span>
          </div>

          <h3 id="mcqQuestionText" class="text-base sm:text-lg font-bold text-slate-900 leading-relaxed">
            問題文がここに表示されます
          </h3>

          <div id="mcqOptionsContainer" class="grid grid-cols-1 gap-2.5">
            <!-- JSで4択ボタンを生成 -->
          </div>

          <!-- 解説ボックス -->
          <div id="mcqFeedbackBox" class="hidden rounded-xl p-4 border space-y-2">
            <div id="mcqFeedbackTitle" class="font-bold text-sm"></div>
            <p id="mcqFeedbackText" class="text-xs sm:text-sm text-slate-700 leading-relaxed"></p>
            <div class="pt-2 flex justify-end">
              <button onclick="nextMcqQuestion()" id="mcqNextBtn" class="px-5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-bold transition">
                次の問題へ <i class="fa-solid fa-chevron-right ml-1"></i>
              </button>
            </div>
          </div>
        </div>

        <!-- 10問終了時の結果画面 -->
        <div id="mcqResultBox" class="hidden bg-white rounded-2xl p-7 text-center shadow-sm border border-slate-200 space-y-4">
          <div class="w-16 h-16 rounded-2xl bg-purple-100 text-purple-600 flex items-center justify-center mx-auto text-3xl">
            <i class="fa-solid fa-award"></i>
          </div>
          <h3 class="text-xl sm:text-2xl font-bold text-slate-900">10問スピードテスト結果</h3>
          <p id="mcqFinalScoreText" class="text-3xl sm:text-4xl font-extrabold text-blue-600">8 / 10 点</p>
          <p id="mcqFinalComment" class="text-sm text-slate-600 max-w-md mx-auto"></p>
          <div class="pt-2">
            <button onclick="startNewMcqQuiz()" class="px-6 py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm shadow-sm transition">
              <i class="fa-solid fa-rotate-right mr-1.5"></i> 新しいランダム10問に挑戦する
            </button>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ================= 用語詳細モーダル ================= -->
  <div id="termModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-slate-900/65 backdrop-blur-xs">
    <div onclick="event.stopPropagation()" class="bg-white w-full max-w-2xl max-h-[90vh] rounded-3xl shadow-2xl border border-slate-200 overflow-hidden flex flex-col animate-fade-in">
      <!-- モーダルヘッダー -->
      <div id="modalHeaderBar" class="px-5 sm:px-6 py-4 border-b border-slate-200 flex items-start justify-between gap-4 bg-slate-50">
        <div>
          <div class="flex flex-wrap items-center gap-2 mb-1.5">
            <span id="modalCatBadge" class="text-xs font-bold px-2.5 py-0.5 rounded-full">分類</span>
            <span id="modalHomeBadge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-white border border-slate-300 text-slate-700">ホームポジション</span>
            <span id="modalTopicBadge" class="text-xs font-medium px-2.5 py-0.5 rounded-full bg-slate-200/70 text-slate-600">分野</span>
          </div>
          <p id="modalReading" class="text-xs text-slate-500 font-medium">ふりがな</p>
          <h2 id="modalTitle" class="text-xl sm:text-2xl font-bold text-slate-900">用語名</h2>
        </div>
        <button onclick="closeTermModal()" class="w-9 h-9 rounded-full bg-white border border-slate-200 hover:bg-slate-100 text-slate-500 flex items-center justify-center shrink-0 transition">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <!-- モーダル本文 -->
      <div class="p-5 sm:p-6 overflow-y-auto space-y-5 flex-1">
        <!-- 一言でいうと -->
        <div class="bg-blue-50/60 border border-blue-200/80 rounded-2xl p-4">
          <div class="text-xs font-bold text-blue-700 mb-1 flex items-center gap-1.5">
            <i class="fa-solid fa-lightbulb"></i> 一言でいうと
          </div>
          <p id="modalShortDef" class="text-sm sm:text-base font-bold text-slate-900 leading-relaxed"></p>
        </div>

        <!-- 日常の例え・なぜそうなるか -->
        <div>
          <h4 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-1.5 flex items-center gap-1.5">
            <i class="fa-solid fa-comments text-emerald-600"></i> 日常の例え・なぜそうなるのか（理由）
          </h4>
          <p id="modalAnalogy" class="text-sm text-slate-700 leading-relaxed bg-slate-50 rounded-xl p-3.5 border border-slate-200"></p>
        </div>

        <!-- 定番の仕訳例 / 実務・試験での使われ方 -->
        <div>
          <h4 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-1.5 flex items-center gap-1.5">
            <i class="fa-solid fa-pen-to-square text-indigo-600"></i> 定番の仕訳例・具体例
          </h4>
          <div class="border border-slate-200 rounded-xl overflow-hidden">
            <div id="modalExDesc" class="bg-slate-100 px-3.5 py-2 text-xs font-semibold text-slate-700 border-b border-slate-200"></div>
            <div class="grid grid-cols-2 divide-x divide-slate-200 bg-white text-xs sm:text-sm">
              <div class="p-3">
                <div class="text-[11px] font-bold text-slate-400 mb-1">借方（左）</div>
                <div id="modalDebit" class="font-bold text-slate-900"></div>
              </div>
              <div class="p-3">
                <div class="text-[11px] font-bold text-slate-400 mb-1">貸方（右）</div>
                <div id="modalCredit" class="font-bold text-slate-900"></div>
              </div>
            </div>
            <div id="modalExNote" class="bg-indigo-50/60 px-3.5 py-2 text-xs text-indigo-900 border-t border-slate-200 font-medium"></div>
          </div>
        </div>

        <!-- 混同注意・試験のひっかけポイント -->
        <div class="bg-amber-50/80 border border-amber-200 rounded-2xl p-4">
          <div class="text-xs font-bold text-amber-800 mb-1 flex items-center gap-1.5">
            <i class="fa-solid fa-triangle-exclamation text-amber-600"></i> 混同しやすい用語との違い・試験のひっかけポイント
          </div>
          <p id="modalTrap" class="text-xs sm:text-sm text-amber-950 leading-relaxed"></p>
        </div>
      </div>

      <!-- モーダルフッター（習得チェック＆ブックマーク） -->
      <div class="px-5 sm:px-6 py-3.5 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <button id="modalMasterBtn" onclick="toggleModalTermMaster()" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border">
            <i class="fa-solid fa-check"></i> 習得済み
          </button>
          <button id="modalBookmarkBtn" onclick="toggleModalTermBookmark()" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border">
            <i class="fa-solid fa-bookmark"></i> ブックマーク
          </button>
        </div>
        <button onclick="closeTermModal()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold transition">
          閉じる
        </button>
      </div>
    </div>
  </div>

  <!-- ================= リセット確認用カスタムモーダル（alert/confirm不使用） ================= -->
  <div id="resetConfirmModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200 space-y-4 animate-fade-in">
      <div class="flex items-center gap-3 text-rose-600">
        <i class="fa-solid fa-triangle-exclamation text-xl"></i>
        <h3 class="font-bold text-base text-slate-900">学習記録のリセット確認</h3>
      </div>
      <p class="text-sm text-slate-600">「習得済みチェック」と「ブックマーク」の記録をすべて初期状態に戻しますか？</p>
      <div class="flex justify-end gap-2 pt-2">
        <button onclick="closeResetModal()" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">キャンセル</button>
        <button onclick="confirmResetProgress()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold">リセットする</button>
      </div>
    </div>
  </div>

  <!-- フッター -->
  <footer class="bg-white border-t border-slate-200 mt-10 py-6 text-center text-xs text-slate-500">
    <div class="max-w-7xl mx-auto px-4">
      日商簿記3級 完全網羅マスターサイト — 全112項目（資産・負債・純資産・収益・費用・評価勘定・基本概念）対応 ｜ 学習進捗はお使いのブラウザに自動保存されます
    </div>
  </footer>

  <!-- ================= JavaScript データ＆アプリケーションロジック ================= -->
  <script>
    // 分類ごとのカラーテーマ定義
    const CATEGORY_META = {
      '資産': {
        badge: 'bg-blue-100 text-blue-800 border border-blue-200',
        cardBorder: 'hover:border-blue-400',
        topStrip: 'bg-blue-500',
        home: '増えたら：借方（左）'
      },
      '評価勘定': {
        badge: 'bg-teal-100 text-teal-800 border border-teal-200',
        cardBorder: 'hover:border-teal-400',
        topStrip: 'bg-teal-500',
        home: '増えたら：貸方（右）［資産のマイナス］'
      },
      '負債': {
        badge: 'bg-rose-100 text-rose-800 border border-rose-200',
        cardBorder: 'hover:border-rose-400',
        topStrip: 'bg-rose-500',
        home: '増えたら：貸方（右）'
      },
      '純資産': {
        badge: 'bg-purple-100 text-purple-800 border border-purple-200',
        cardBorder: 'hover:border-purple-400',
        topStrip: 'bg-purple-500',
        home: '増えたら：貸方（右）'
      },
      '収益': {
        badge: 'bg-emerald-100 text-emerald-800 border border-emerald-200',
        cardBorder: 'hover:border-emerald-400',
        topStrip: 'bg-emerald-500',
        home: '増えたら：貸方（右）'
      },
      '費用': {
        badge: 'bg-amber-100 text-amber-800 border border-amber-200',
        cardBorder: 'hover:border-amber-400',
        topStrip: 'bg-amber-500',
        home: '増えたら：借方（左）'
      },
      '基本概念': {
        badge: 'bg-slate-200 text-slate-800 border border-slate-300',
        cardBorder: 'hover:border-slate-400',
        topStrip: 'bg-slate-600',
        home: '概念・帳簿・決算手続'
      }
    };

    // 全112項目の完全網羅データベース
    // 配列形式: [id, 用語名, ふりがな, 分類, 分野タグ, 一言定義, 日常の例え・理由, 例題文, 借方, 貸方, 5要素メモ, 混同・試験ひっかけ注意点, BS/PLグループ, 決算書表示名]
    const RAW_TERMS = [
      // ==================== 資産（28項目） ====================
      ['a01','現金','げんきん','資産','現金・預金','紙幣・硬貨だけでなく、すぐ換金できる小切手なども含むお金。','財布の中の千円札や硬貨に加え、銀行に持っていけばすぐ現金に換えられる「他人振出の小切手」なども簿記では現金として扱います。','商品5,000円を売り上げ、相手が振り出した小切手で受け取った。','現金 5,000','売上 5,000','資産（左）＋ ／ 収益（右）＋','【超頻出ひっかけ】他人が振り出した小切手・送金小切手・郵便為替証書（通貨代用証券）を受け取ったときは「当座預金」ではなく「現金」！※自分が振り出した小切手は「当座預金」の減少。','流動資産（現預金）','現金及び預金'],
      ['a02','小口現金','こぐちげんきん','資産','現金・預金','交通費や切手代など少額の支払いのために現場担当者に預けた現金。','毎回経理部の金庫を開けるのは大変なので、総務などの係に「今月分の小遣い財布（例：3万円）」を渡して日々精算させる仕組みです。','定額資金前渡法により、小口現金係へ小切手を振り出して20,000円を前渡しした。','小口現金 20,000','当座預金 20,000','資産（左）＋ ／ 資産（右）−','小口現金係が電車代を払った時点では仕訳せず、週末・月末に「支払報告」を受けたときにまとめて費用計上します（直後に補給する場合は貸方が直接「当座預金」になる点にも注意）。','流動資産（現預金）','現金及び預金'],
      ['a03','当座預金','とうざよきん','資産','現金・預金','小切手や手形の決済専用の、利息がつかないビジネス用銀行口座。','現金を持ち歩かずに「小切手」という紙1枚で安全に代金を支払うための商売専用口座です。','買掛金30,000円の支払いのため、小切手を振り出して渡した。','買掛金 30,000','当座預金 30,000','負債（左）− ／ 資産（右）−','【ひっかけ】「当店振出の小切手」を渡したら当座預金の減少、過去に当店が振り出した小切手が巡り巡って戻ってきたら「当座預金の増加」になります。残高を超えて引き出したマイナス分は決算で「当座借越（負債）」へ！','流動資産（現預金）','現金及び預金'],
      ['a04','普通預金','ふつうよきん','資産','現金・預金','出し入れが自由で、少しだけ利息もつく一般的な銀行口座。','私たちが普段給料の受け取りや光熱費の引き落としに使っている銀行口座とまったく同じものです。','売掛金50,000円が普通預金口座に振り込まれた。','普通預金 50,000','売掛金 50,000','資産（左）＋ ／ 資産（右）−','複数の銀行（A銀行・B銀行）に口座がある問題では「普通預金A銀行」のように銀行名まで区別する指示がないか確認しましょう。B/Sでは「現金及び預金」に合算します。','流動資産（現預金）','現金及び預金'],
      ['a05','定期預金','ていきよきん','資産','現金・預金','満期日まで原則引き出せない代わりに金利が高めの銀行預金。','「1年間使わないから預けておこう」と期間を決めて預ける貯金用の口座です。','普通預金から100,000円を期間1年の定期預金に預け替えた。','定期預金 100,000','普通預金 100,000','資産（左）＋ ／ 資産（右）−','満期が1年以内の定期預金はB/S上で現金・普通預金と合算して「現金及び預金」に表示します。','流動資産（現預金）','現金及び預金'],
      ['a06','受取手形','うけとりてがた','資産','手形・電子債権','約束の期日にお金を受け取れる「手形」という強い証書による権利。','単なる口約束のツケ（売掛金）よりも厳しいルールがある「○月○日に絶対払います」という紙の証書をもらった状態です。','商品80,000円を売り上げ、代金として相手が振り出した約束手形を受け取った。','受取手形 80,000','売上 80,000','資産（左）＋ ／ 収益（右）＋','手形と小切手の違いに注意！小切手はすぐ換金できるので「現金」、約束手形は期日まで待つので「受取手形」です。また貸倒引当金の計算対象に含まれます。','流動資産（売上債権）','受取手形'],
      ['a07','電子記録債権','でんしきろくさいけん','資産','手形・電子債権','紙の手形の代わりにネット上の記録機関に登録した代金受取の権利。','紙の手形は紛失リスクや印紙代がかかるため、銀行などのコンピューター上で安全にデータ化した現代版の受取手形です。','売掛金60,000円について、取引先から電子記録債権の発生記録の通知を受けた。','電子記録債権 60,000','売掛金 60,000','資産（左）＋ ／ 資産（右）−','払う側なら「電子記録債務（負債）」、もらう側なら「電子記録債権（資産）」です。売掛金や受取手形と同じく貸倒引当金の対象になります。','流動資産（売上債権）','電子記録債権'],
      ['a08','売掛金','うりかけきん','資産','債権・債務','本業の商品を売ったあと、まだ受け取っていない代金をもらう権利。','行きつけのお店で「ツケ（月末まとめ払い）」で売ったときの、「来月代金をもらえる権利」のことです。','商品40,000円を売り上げ、代金は掛けとした。','売掛金 40,000','売上 40,000','資産（左）＋ ／ 収益（右）＋','【最頻出の区別】売り物の「商品」を後払いで売ったら「売掛金」、使わなくなったパソコンや土地など「商品以外」を後払いで売ったら「未収入金」を使います！','流動資産（売上債権）','売掛金'],
      ['a09','クレジット売掛金','くれじっとうりかけきん','資産','債権・債務','クレジットカード払いで商品を売ったとき、カード会社へ請求する権利。','お客さんがカードで買い物したとき、お店が信販会社（カード会社）から後日代金を受け取る権利です。','商品10,000円をクレジット払いで販売した（信販会社への手数料は販売代金の3％）。','クレジット売掛金 9,700 / 支払手数料 300','売上 10,000','資産（左）＋・費用（左）＋ ／ 収益（右）＋','販売時に手数料を差し引いた金額（9,700円）で「クレジット売掛金」を計上し、手数料分は「支払手数料（費用）」にします。','流動資産（売上債権）','クレジット売掛金'],
      ['a10','未収入金','みしゅうにゅうきん','資産','債権・債務','本業の商品以外のもの（備品・車両・土地など）を売った後払い代金。','お店の売り物ではない「古くなった営業車」などを譲って、代金を来月もらう約束をしたときの権利です。','不要になった土地（帳簿価額200,000円）を200,000円で売却し、代金は月末に受け取ることにした。','未収入金 200,000','土地 200,000','資産（左）＋ ／ 資産（右）−','「売掛金（商品の後払い）」および「未収収益（利息や家賃など継続契約の見越し）」との3つの違いを必ず区別しましょう！','流動資産（その他）','未収入金'],
      ['a11','前払金','まえばらいきん','資産','債権・債務','商品を仕入れる前に、予約として先に払った手付金・内金。','人気商品を確実に仕入れるために先に払った「予約の内金」で、「あとで商品を引き渡してもらう権利」なので資産になります。','商品50,000円を注文し、手付金として10,000円を現金で支払った。','前払金 10,000','現金 10,000','資産（左）＋ ／ 資産（右）−','【混同注意】商品の手付金は「前払金」、家賃や保険料など継続サービスの来期分繰延べは「前払費用（前払家賃など）」です。商品が実際に届いたら前払金を貸方に書いて消します。','流動資産（その他）','前払金'],
      ['a12','立替金','たてかえきん','資産','債権・債務','取引先や従業員が本来負担すべきお金を一時的に代わりに払った債権。','友達と割り勘のご飯代をレジでいったん自分がまとめて払い、「あとで返してもらう権利」を持っている状態です。','商品を仕入れ、仕入先負担の引取運賃2,000円を当店が現金で立て替えて支払った。','立替金 2,000','現金 2,000','資産（左）＋ ／ 資産（右）−','【ひっかけ】運賃が「当店負担」なら取得原価（仕入や売上時の発送費）に含めますが、「相手（先方）負担」を立て替えたときは「立替金」または買掛金・売掛金との増減で処理します（問題の指示に従う）。','流動資産（その他）','立替金'],
      ['a13','仮払金','かりばらいきん','資産','債権・債務','使い道や金額がまだ確定していないうちに概算で渡したお金。','出張に行く社員に「とりあえず交通費や宿泊代として5万円持って行って、帰ってきたら領収書で精算してね」と渡した状態です。','出張する従業員に旅費の概算額30,000円を現金で渡した。','仮払金 30,000','現金 30,000','資産（左）＋ ／ 資産（右）−','出張から戻って金額が確定したら、必ず「仮払金」を貸方（右）に書いて消し、実際の「旅費交通費」等に振り替えます。決算書には原則残しません。','流動資産（その他）','仮払金'],
      ['a14','手形貸付金','てがたかしつけきん','資産','手形・電子債権','借用証書の代わりに「約束手形」を受け取って相手にお金を貸す権利。','ただお金を貸すよりも確実に返してもらうため、相手から手形を預かってお金を貸し付けた状態です。','取引先に100,000円を貸し付け、約束手形を受け取って普通預金から振り込んだ。','手形貸付金 100,000','普通預金 100,000','資産（左）＋ ／ 資産（右）−','商品売買の手形なら「受取手形」ですが、お金の貸し借りで手形を受け取ったときは必ず「手形貸付金」を使って区別します！','流動資産（その他）','手形貸付金'],
      ['a15','貸付金','かしつけきん','資産','債権・債務','借用証書を受け取って取引先や従業員にお金を貸し付けた返済請求権。','後で元本を返してもらえる権利なのでプラスの財産（資産）になります。','取引先に借用証書を受け取って50,000円を現金で貸し付けた。','貸付金 50,000','現金 50,000','資産（左）＋ ／ 資産（右）−','返済時に一緒に受け取るお礼の利息は「貸付金」ではなく「受取利息（収益）」として別建てで処理します。','流動資産（その他）','貸付金'],
      ['a16','未収収益（未収利息・未収家賃）','みしゅうしゅうえき','資産','決算整理','当期にすでに発生している継続サービス収益のうち、まだ受け取っていない分。','お金を貸していて「今年分の利息はもう発生しているけれど、振り込まれるのは来年」というときの受け取る権利です。','決算につき、貸付金の当期分の利息2,000円を未収計上（見越し）する。','未収利息 2,000','受取利息 2,000','資産（左）＋ ／ 収益（右）＋','仕訳では「未収利息」「未収家賃」を使い、B/Sに載せるときは「未収収益」にまとめます。備品売却の後払いである「未収入金」と混同しないこと！翌期首には再振替仕訳（逆仕訳）を行います。','流動資産（経過勘定）','未収収益'],
      ['a17','前払費用（前払保険料・前払家賃）','まえばらいひよう','資産','決算整理','先に支払った継続サービス代のうち、来期以降に対応する分。','1年分の保険料やサブスク代をまとめ払いしたとき、年を越したあとも「追加料金なしでサービスを受け続けられる権利」です。','決算につき、支払済みの保険料のうち次期分4,000円を繰り延べる。','前払保険料 4,000','支払保険料 4,000','資産（左）＋ ／ 費用（右）−','仕訳では「前払保険料」「前払家賃」を使い、B/Sでは「前払費用」と表示します。商品手付金の「前払金」と区別し、翌期首には逆仕訳で費用に戻します。','流動資産（経過勘定）','前払費用'],
      ['a18','繰越商品','くりこししょうひん','資産','商品売買','倉庫やお店に残っている「売り物の商品在庫」を表す勘定科目。','まだお客さんに売れておらず、お店に財産として残っている商品の在庫のことです。','決算において、期末商品棚卸高35,000円を計上する（し・くり・くり・しの2行目）。','繰越商品 35,000','仕入 35,000','資産（左）＋ ／ 費用（右）−','三分法では期中の仕入・売上のたびに繰越商品は動かさず、決算整理（「し・くり・くり・し」）のときだけ動かします。B/S上の表示名は「商品」になります！','流動資産（棚卸資産）','商品'],
      ['a19','貯蔵品','ちょぞうひん','資産','決算整理','決算日にまだ使わずに手元に残っている収入印紙や郵便切手などの在庫。','今年買った切手や印紙は最初全額「通信費」「租税公課」にしますが、年末に引き出しに余っていた分は来年も使える財産（貯蔵品）に戻します。','決算において、未使用の郵便切手1,200円と収入印紙800円を貯蔵品に振り替える。','貯蔵品 2,000','通信費 1,200 / 租税公課 800','資産（左）＋ ／ 費用（右）−','使った分ではなく「期末に未使用で残っている分」を費用から差し引いて「貯蔵品（資産）」に計上するのがポイントです。','流動資産（棚卸資産）','貯蔵品'],
      ['a20','消耗品','しょうもうひん','資産','決算整理','コピー用紙や文房具など、期末に未使用で残っている事務用消耗品の在庫。','まとめ買いしたコピー用紙のうち、年末にまだ未開封で残っている箱を「来期使える財産」として計上したものです。','決算につき、期中に消耗品費で処理していた文房具の未消費分3,000円を資産に計上する。','消耗品 3,000','消耗品費 3,000','資産（左）＋ ／ 費用（右）−','購入時に「消耗品（資産）」で処理する方法（使った分を決算で消耗品費にする）と、購入時に「消耗品費（費用）」で処理する方法（残った分を決算で消耗品にする）の2パターンがあるため、残高試算表の科目を必ず確認！','流動資産（棚卸資産）','消耗品'],
      ['a21','建物','たてもの','資産','固定資産','店舗・事務所・倉庫など、営業のために長期間使用する建物。','お店やオフィスそのものの建物で、何十年にもわたって商売に使う大きなプラス財産です。','店舗用の建物を1,000,000円で購入し、仲介手数料50,000円とともに小切手を振り出して支払った。','建物 1,050,000','当座預金 1,050,000','資産（左）＋ ／ 資産（右）−','不動産会社への仲介手数料や登記費用などの「付随費用」は、支払手数料にせず「建物」の取得原価に含めます！決算では減価償却を行います。','有形固定資産','建物'],
      ['a22','備品','びひん','資産','固定資産','パソコン、机、エアコン、陳列棚など1年以上使う比較的高価な器具。','オフィスや店舗に備え付けて何年も繰り返し使うパソコンや業務用エアコンなどの財産です。','業務用パソコン200,000円を購入し、取付設定費10,000円とともに月末払いとした。','備品 210,000','未払金 210,000','資産（左）＋ ／ 負債（右）＋','【超頻出】売り物ではない備品を後払いで買ったら「買掛金」ではなく「未払金」！また設置費などの付随費用も備品に含めます。','有形固定資産','備品'],
      ['a23','車両運搬具','しゃりょううんぱんぐ','資産','固定資産','営業車・配送トラック・バイクなど事業で使う乗り物。','商品の配達や営業まわりに使う社用車のことです。','営業用の乗用車800,000円を購入し、代金は来月支払うこととした。','車両運搬具 800,000','未払金 800,000','資産（左）＋ ／ 負債（右）＋','勘定科目は「車両」と省略されることもあります（問題の語群に合わせる）。購入時にかかる自動車取得関係の付随費用は含めますが、毎年かかる自動車税は「租税公課（費用）」です。','有形固定資産','車両運搬具'],
      ['a24','土地','とち','資産','固定資産','店舗や事務所、駐車場などの敷地として所有する土地。','建物と違って何年経っても古くなってすり減ることがない、永久に残る不動産です。','駐車場用の土地500,000円を購入し、整地費用30,000円とともに普通預金から支払った。','土地 530,000','普通預金 530,000','資産（左）＋ ／ 資産（右）−','【絶対暗記】土地は時間が経っても価値が減らないため、固定資産の中で唯一「減価償却を絶対にしない」資産です！仲介手数料や整地費用は取得原価に含めます。','有形固定資産','土地'],
      ['a25','差入保証金','さしいれほしょうきん','資産','固定資産','店舗やオフィスを借りるときに大家さんに預ける敷金・保証金。','賃貸マンションを借りるときの「敷金」と同じで、退去するときに返してもらえるお金なので費用ではなく「資産」になります。','事務所を賃借し、敷金200,000円と当月分の家賃80,000円を現金で支払った。','差入保証金 200,000 / 支払家賃 80,000','現金 280,000','資産（左）＋・費用（左）＋ ／ 資産（右）−','返してもらえる敷金・保証金は「差入保証金（資産）」、返ってこない礼金や毎月の家賃は費用として区別します。','投資その他の資産','差入保証金'],
      ['a26','仮払消費税','かりばらいしょうひぜい','資産','純資産・税金','商品仕入や経費支払いの際に、本体代金と一緒に支払った消費税分。','確定申告（決算）のときに「すでにこれだけ消費税を払いましたよ」と差し引いてもらう権利なので資産の位置に置きます。','商品11,000円（税込・消費税率10％）を仕入れ、代金は掛けとした（税抜方式）。','仕入 10,000 / 仮払消費税 1,000','買掛金 11,000','費用（左）＋・資産（左）＋ ／ 負債（右）＋','税込金額（11,000円）が与えられたら「÷1.1」で本体価格（10,000円）を出す計算に慣れましょう！決算で「仮受消費税」と相殺してゼロにします。','流動資産（決算相殺）','（決算で相殺消去）'],
      ['a27','未収還付消費税','みしゅうかんぷしょうひぜい','資産','純資産・税金','決算で仮払消費税の方が仮受消費税より多かったとき、税務署から返してもらう権利。','大きな設備投資などをした年に「預かった消費税より払った消費税の方が多かった」場合、あとで国から還付されるお金です。','決算につき消費税を精算する（仮受消費税30,000円、仮払消費税45,000円）。','仮受消費税 30,000 / 未収還付消費税 15,000','仮払消費税 45,000','負債（左）−・資産（左）＋ ／ 資産（右）−','通常は仮受消費税の方が多くなり「未払消費税（負債）」になりますが、仮払の方が多いレアケースでは「未収還付消費税（資産）」になります。','流動資産（その他）','未収還付消費税'],
      ['a28','仮払法人税等','かりばらいほうじんぜいとう','資産','純資産・税金','期の途中（半年経過時点）で仮払いした法人税等の中間納付額。','1年間の利益が確定する前に「とりあえず半年分を前払い」した税金で、決算時に年税額から差し引いてもらえる権利です。','法人税等の中間申告を行い、40,000円を現金で納付した。','仮払法人税等 40,000','現金 40,000','資産（左）＋ ／ 資産（右）−','中間納付時はまだ費用にせず「仮払法人税等（資産）」にしておき、決算で年税額が確定したときに貸方に書いて消去します。','流動資産（決算相殺）','（決算で相殺消去）'],

      // ==================== 資産のマイナス［評価勘定］（2項目） ====================
      ['v01','貸倒引当金','かしだおれひきあてきん','評価勘定','決算整理','売掛金や受取手形が将来回収不能になるリスクに備える「資産のマイナス箱」。','「100万円の売掛金があるけど、経験上2％（2万円）くらいは踏み倒されるかも…」と、B/S上で売掛金から差し引いて見せる調整役です。','決算において、売掛金残高200,000円に対し2％の貸倒引当金を計上する（残高なし）。','貸倒引当金繰入 4,000','貸倒引当金 4,000','費用（左）＋ ／ 資産のマイナス（右）＋','【超重要】貸方に書くので負債と勘違いしやすいですが「資産のマイナス（評価勘定）」です！B/Sでは左側の売掛金等の下に「△4,000」と引き算で表示します。','資産の控除項目','貸倒引当金（△控除）'],
      ['v02','減価償却累計額','げんかしょうきゃくるいけいがく','評価勘定','決算整理','建物・備品・車両を買ってから今まで価値が減った分を貯めておくマイナス箱。','30万円で買ったパソコンの値段を直接書き換えず、「元の値段30万円 − 今まで古くなった累計12万円 ＝ 今の価値18万円」と両方わかるようにする工夫（間接法）です。','決算につき、備品（取得原価300,000円、耐用年数5年、残存価額ゼロ）の減価償却を行う。','減価償却費 60,000','備品減価償却累計額 60,000','費用（左）＋ ／ 資産のマイナス（右）＋','建物・備品・車両ごとに「建物減価償却累計額」のように分けて管理します。固定資産を売却したときは、この累計額も忘れずに借方に書いて消去します！','資産の控除項目','減価償却累計額（△控除）'],

      // ==================== 負債（17項目） ====================
      ['l01','支払手形','しはらいてがた','負債','手形・電子債権','商品の仕入代金として約束手形を振り出したときの、期日に支払う義務。','「○月○日に必ずこの金額をお支払いします」という約束手形を相手に渡した、重い支払義務です。','商品70,000円を仕入れ、代金として約束手形を振り出して渡した。','仕入 70,000','支払手形 70,000','費用（左）＋ ／ 負債（右）＋','期日が来て当座預金から決済されたら、（借）支払手形 ／（貸）当座預金 として義務を消します。お金を借りるために手形を渡したときは「手形借入金」です！','流動負債（仕入債務）','支払手形'],
      ['l02','電子記録債務','でんしきろくさいむ','負債','手形・電子債権','紙の支払手形の代わりに、ネット上の記録機関で発生させた代金支払の義務。','紙の手形を発行する手間や印紙税をなくし、銀行のシステム上で期日に自動引き落としされるデータ版の支払手形です。','買掛金50,000円の支払いのため、取引先へ電子記録債務の発生記録を行った。','買掛金 50,000','電子記録債務 50,000','負債（左）− ／ 負債（右）＋','「買掛金」という負債が減り、「電子記録債務」という別の負債に振り替わる仕訳がよく出題されます。','流動負債（仕入債務）','電子記録債務'],
      ['l03','買掛金','かいかけきん','負債','債権・債務','本業の商品を仕入れたあと、まだ払っていない代金を支払う義務。','仕入先から「ツケ（月末締め・翌月払い）」で商品を仕入れたときの、後で払わなければいけないツケのことです。','商品30,000円を仕入れ、代金は掛けとした。','仕入 30,000','買掛金 30,000','費用（左）＋ ／ 負債（右）＋','【最頻出の区別】売り物にする「商品」の後払いは「買掛金」、お店で使うパソコン・車・文房具など「商品以外」の後払いは「未払金」です！','流動負債（仕入債務）','買掛金'],
      ['l04','未払金','みばらいきん','負債','債権・債務','本業の商品以外のもの（備品・車両・消耗品など）を買った後払い代金。','業務用のエアコンやパソコンを買って「代金は来月払います」としたときの支払義務です。','事務用の机50,000円を購入し、代金は翌月末に支払うこととした。','備品 50,000','未払金 50,000','資産（左）＋ ／ 負債（右）＋','「買掛金（商品の後払い）」および「未払費用（利息や家賃など継続契約の見越し）」との3つの違いは第1問・第3問ともに超頻出です！','流動負債（その他）','未払金'],
      ['l05','前受金','まえうけきん','負債','債権・債務','商品を渡す前に、お客さんから予約として先に受け取った手付金・内金。','現金をもらって嬉しいように見えますが、まだ商品を渡していないので「あとで商品を確実に引き渡す義務」という負債になります！','商品60,000円の注文を受け、手付金として15,000円を現金で受け取った。','現金 15,000','前受金 15,000','資産（左）＋ ／ 負債（右）＋','お金を受け取った時点ではまだ「売上」にしてはいけません！後日実際に商品を引き渡したときに（借）前受金 15,000 と書いて売上へ振り替えます。','流動負債（その他）','前受金'],
      ['l06','預り金（所得税・社会保険料預り金）','あずかりきん','負債','債権・債務','給料から天引きした税金や社会保険料など、本人に代わって後で納めるお金。','会社が給料を払うとき、社員本人が払うべき所得税や社会保険料をいったん預かっておき、翌月税務署や年金事務所へ納める義務です。','給料200,000円から所得税10,000円と社会保険料25,000円を差し引き、手取額を普通預金から振り込んだ。','給料 200,000','所得税預り金 10,000 / 社会保険料預り金 25,000 / 普通預金 165,000','費用（左）＋ ／ 負債（右）＋・資産（右）−','【超頻出】給料の費用計上額は手取り（165,000円）ではなく総額（200,000円）！また翌月社会保険料を納付する際、会社負担分は「法定福利費（費用）」になります。','流動負債（その他）','預り金'],
      ['l07','仮受金','かりうけきん','負債','債権・債務','普通預金などに振り込まれたが、誰から何の入金かまだ不明なお金。','通帳に「30,000円」と入金されているけれど理由がわからない間、勝手な収益にせず「原因調査中の預かり状態」にしておく科目です。','出張中の営業員から普通預金に40,000円の振込があったが、内容は不明である。','普通預金 40,000','仮受金 40,000','資産（左）＋ ／ 負債（右）＋','後日「売掛金の回収だった」と判明したら、（借）仮受金 40,000 ／（貸）売掛金 40,000 と仕訳して仮受金を消します。','流動負債（その他）','仮受金'],
      ['l08','当座借越','とうざかりこし','負債','現金・預金','当座預金の残高を超えて小切手を振り出したときの、銀行からの自動借入分。','あらかじめ銀行と契約しておくと、口座残高が10万円しかなくても15万円の小切手を切れ、不足の5万円を銀行が自動で立て替えてくれる（＝借金になる）仕組みです。','決算において、当座預金勘定の貸方残高（マイナス残高）15,000円を負債に振り替える。','当座預金 15,000','当座借越 15,000','資産のマイナス解消（左） ／ 負債（右）＋','期中は「当座預金」1つだけで処理し、決算で当座預金が貸方残高（マイナス）になっていたら、B/Sの資産にマイナスは載せられないため負債の「当座借越（または借入金）」へ振り替えます！','流動負債（その他）','当座借越（または短期借入金）'],
      ['l09','手形借入金','てがたかりいれきん','負債','手形・電子債権','銀行などからお金を借りるとき、借用証書の代わりに約束手形を渡した借金。','お金を借りる際に、返済を強く約束するために手形を振り出して借り入れた義務です。','銀行から約束手形を振り出して300,000円を借り入れ、利息5,000円を差し引かれた手取額が当座預金に入金された。','当座預金 295,000 / 支払利息 5,000','手形借入金 300,000','資産（左）＋・費用（左）＋ ／ 負債（右）＋','商品仕入の手形なら「支払手形」、お金を借りる手形なら「手形借入金」です！','流動負債（その他）','手形借入金'],
      ['l10','借入金','かりいれきん','負債','債権・債務','銀行や取引先から借用証書を入れて借りたお金を返済する義務。','住宅ローンやビジネスローンと同じ、元本を返さなければならない借金です。','銀行から借用証書により500,000円を借り入れ、普通預金口座に入金された。','普通預金 500,000','借入金 500,000','資産（左）＋ ／ 負債（右）＋','返済時には元本分だけ「借入金」を減らし、一緒に払う利息分は「支払利息（費用）」として別建てにします。','流動負債・固定負債','借入金'],
      ['l11','受取商品券','うけとりしょうひんけん','負債','商品売買','他社（信販会社や百貨店協会など）が発行した商品券で商品を売った…ではなく注意！（※解説参照）','【超重要！】簿記3級の「受取商品券」は負債ではなく実は「資産」です！※本辞典では負債と混同する受験生が最も多い要注意項目として特別警告付きで収録しています。','商品3,000円を売り上げ、代金として他店発行の商品券を受け取った。','受取商品券 3,000','売上 3,000','資産（左）＋ ／ 収益（右）＋','【超特大ひっかけ！】名前に「商品券」とつきますが、他社発行の商品券を受け取ったので「後で発行元から現金に換えてもらえる権利＝資産（借方＋）」です！（※自社発行の商品券は3級範囲外の「商品券（負債）」）。絶対に負債と間違えないでください！','流動資産（※要注意：資産！）','受取商品券（資産）'],
      ['l12','未払費用（未払利息・未払家賃・未払給料）','みばらいひよう','負債','決算整理','当期にすでに使った継続サービス代のうち、まだ支払っていない当期分。','後払い制の電気代や借入金の利息で、「今年すでに使った分の料金は発生しているけれど、支払日は来期になる」という義務です。','決算につき、借入金の当期分の利息3,000円が未払いのため見越計上する。','支払利息 3,000','未払利息 3,000','費用（左）＋ ／ 負債（右）＋','仕訳では「未払利息」「未払家賃」「未払給料」を使い、B/Sでは「未払費用」にまとめます。1回きりの備品購入などの後払いである「未払金」と必ず区別しましょう！','流動負債（経過勘定）','未払費用'],
      ['l13','前受収益（前受家賃・前受利息）','まえうけしゅうえき','負債','決算整理','先に受け取った継続サービス収益のうち、来期以降に対応する分。','大家さんとして向こう1年分の家賃を先にもらったとき、来期分については「これから部屋を貸し続けなければならない義務」があるため負債になります。','決算につき、受取済みの家賃のうち次期分10,000円を繰り延べる。','受取家賃 10,000','前受家賃 10,000','収益（左）− ／ 負債（右）＋','仕訳では「前受家賃」「前受利息」を使い、B/Sでは「前受収益」と表示します。商品手付金の「前受金」と混同しないよう注意！','流動負債（経過勘定）','前受収益'],
      ['l14','仮受消費税','かりうけしょうひぜい','負債','純資産・税金','商品を売り上げた際に、お客さんから預かった消費税分。','お客さんが払った消費税はお店の儲けではなく、決算後に税務署へ納めるために一時的に預かっているお金なので負債になります。','商品22,000円（税込・消費税率10％）を売り上げ、代金は掛けとした（税抜方式）。','売掛金 22,000','売上 20,000 / 仮受消費税 2,000','資産（左）＋ ／ 収益（右）＋・負債（右）＋','売上には本体価格（20,000円）だけを計上します。決算で「仮払消費税」と相殺します。','流動負債（決算相殺）','（決算で相殺消去）'],
      ['l15','未払消費税','みばらいしょうひぜい','負債','純資産・税金','決算で仮受消費税から仮払消費税を引いた残りの、税務署へ納めるべき確定消費税額。','「お客さんから預かった消費税10万円 − 仕入で払った消費税6万円 ＝ 差引4万円を来月税務署に払わなきゃ」という確定した納付義務です。','決算につき消費税を精算する（仮受消費税100,000円、仮払消費税60,000円）。','仮受消費税 100,000','仮払消費税 60,000 / 未払消費税 40,000','負債（左）− ／ 資産（右）−・負債（右）＋','翌期に実際に税務署へ現金で納付したら、（借）未払消費税 40,000 ／（貸）現金 40,000 で消去します。','流動負債（その他）','未払消費税'],
      ['l16','未払法人税等','みばらいほうじんぜいとう','負債','純資産・税金','決算で確定した法人税等の年税額から、中間納付分を引いた残りの納付義務。','1年間の利益に対する税金が10万円と決まり、半年前に4万円仮払いしていた場合、残り6万円をこれから納める義務です。','決算で法人税等が100,000円と確定した。中間納付時の仮払法人税等40,000円を差し引いて計上する。','法人税、住民税及び事業税 100,000','仮払法人税等 40,000 / 未払法人税等 60,000','費用（左）＋ ／ 資産（右）−・負債（右）＋','税金の確定自体は決算日ですが、実際に税務署へ納めるのは決算から2ヶ月以内なので、決算日時点では「未払法人税等」になります。','流動負債（その他）','未払法人税等'],
      ['l17','未払配当金','みばらいはいとうきん','負債','純資産・税金','株主総会で株主への配当が決まったあと、まだ実際に支払っていない配当金。','「株主に合計5万円の配当金を配ります！」と正式決定した瞬間から、支払うまでは株主に対する負債になります。','株主総会において、繰越利益剰余金から株主配当金50,000円（利益準備金積立5,000円）を処分することが決定した。','繰越利益剰余金 55,000','未払配当金 50,000 / 利益準備金 5,000','純資産（左）− ／ 負債（右）＋・純資産（右）＋','株主総会の「決議日」には現金ではなく必ず「未払配当金」を計上し、後日実際に支払ったときに未払配当金を減らします！','流動負債（その他）','未払配当金'],

      // ==================== 純資産（3項目） ====================
      ['e01','資本金','しほんきん','純資産','純資産・税金','株主（出資者）が会社を作るときや増資のときに出資した、返済不要の元手。','借金（負債）と違って誰にも返す必要がない、会社のビジネスの土台となる自分のお金です。','株式会社を設立し、株式を発行して払込金1,000,000円が当座預金に入金された。','当座預金 1,000,000','資本金 1,000,000','資産（左）＋ ／ 純資産（右）＋','株式会社の簿記（3級の標準）では出資金を「資本金」と呼びます。定位置はB/Sの右下（貸方）です。','純資産','資本金'],
      ['e02','利益準備金','りえきじゅんびきん','純資産','純資産・税金','会社法という法律のルールで、配当を出すときに会社内に積み立てておく貯金。','儲けを全部株主に配ってしまうと会社の体力がなくなるため、「配当のついでに少し会社にも貯金として残しなさい」と決められた積立金です。','株主総会で繰越利益剰余金より配当金100,000円と利益準備金10,000円の計上を決議した。','繰越利益剰余金 110,000','未払配当金 100,000 / 利益準備金 10,000','純資産（左）− ／ 負債（右）＋・純資産（右）＋','「繰越利益剰余金」という純資産が減り、「利益準備金」という制限付きの純資産に箱が移るイメージです。','純資産','利益準備金'],
      ['e03','繰越利益剰余金','くりこしりえきじょうよきん','純資産','純資産・税金','会社が創業してから今まで稼いだ利益の蓄積（社内貯金）。','毎年決算で出た「当期純利益」がどんどん貯まっていく貯金箱で、ここから株主への配当などを出します。','決算の帳簿締切において、損益勘定で計算された当期純利益120,000円を振り替える。','損益 120,000','繰越利益剰余金 120,000','損益締切（左） ／ 純資産（右）＋','【超重要】黒字（当期純利益）なら繰越利益剰余金が増えるので貸方（右）へ、赤字（当期純損失）なら減るので借方（左）へ書きます！第3問で決算整理前の繰越利益剰余金に当期純利益を足し忘れないこと！','純資産','繰越利益剰余金'],

      // ==================== 収益（11項目） ====================
      ['r01','売上','うりあげ','収益','商品売買','本業の商品を販売して得た収入（会社のメインの儲けの原因）。','八百屋さんなら野菜を売った代金、本屋さんなら本を売った代金のことです。','商品25,000円を売り上げ、代金は現金で受け取った。','現金 25,000','売上 25,000','資産（左）＋ ／ 収益（右）＋','不良品などで商品が返品（売上戻り）されたり値引きしたときは、逆側の借方（左）に「売上」を書いて収益を減らします。P/Lでの表示名は「売上高」です。','売上高','売上高'],
      ['r02','受取利息','うけとりりそく','収益','経費・収益','銀行預金についた利息や、他社にお金を貸して受け取った利息。','普通預金や貸付金に対して増えたお礼の利息分です。','貸付金の利息3,000円が普通預金口座に振り込まれた。','普通預金 3,000','受取利息 3,000','資産（左）＋ ／ 収益（右）＋','決算整理では未収利息（見越し）や前受利息（繰り延べ）の調整相手としてよく登場します。','営業外収益','受取利息'],
      ['r03','受取手数料','うけとりてすうりょう','収益','経費・収益','他社の商品の仲介やサービスの手続きを代行して受け取った手数料。','不動産の仲介やチケットの取次販売などをして「紹介料・手数料」をもらったときの収益です。','取引先の販売仲介を行い、手数料8,000円を現金で受け取った。','現金 8,000','受取手数料 8,000','資産（左）＋ ／ 収益（右）＋','払う手数料なら「支払手数料（費用）」、もらう手数料なら「受取手数料（収益）」です。','営業外収益','受取手数料'],
      ['r04','受取家賃','うけとりやちん','収益','経費・収益','所有している建物や部屋を他人に貸して受け取った家賃収入。','自社ビルの空きフロアを他の会社に貸して毎月もらう家賃のことです。','所有建物の家賃60,000円が当座預金に振り込まれた。','当座預金 60,000','受取家賃 60,000','資産（左）＋ ／ 収益（右）＋','建物を貸した収入は「受取家賃」、土地を貸した収入は「受取地代」と使い分けます。','営業外収益','受取家賃'],
      ['r05','受取地代','うけとりちだい','収益','経費・収益','所有している土地や駐車場を他人に貸して受け取った地代収入。','空いている土地を月極駐車場などとして貸し出し、借り主から受け取る使用料です。','所有する土地の地代40,000円を現金で受け取った。','現金 40,000','受取地代 40,000','資産（左）＋ ／ 収益（右）＋','問題文で「土地の賃貸料」とあったら「受取地代」、「建物の賃貸料」とあったら「受取家賃」を選びましょう。','営業外収益','受取地代'],
      ['r06','受取配当金','うけとりはいとうきん','収益','経費・収益','他社の株式を持っていて、その会社から受け取った配当金。','株の配当金領収証が届いたときの儲けです。','所有する他社株式の配当金領収証12,000円を受け取った。','現金 12,000','受取配当金 12,000','資産（左）＋ ／ 収益（右）＋','【ひっかけ】「配当金領収証」は銀行ですぐ現金化できる通貨代用証券なので、借方は「現金」になります！','営業外収益','受取配当金'],
      ['r07','有価証券利息','ゆうかしょうけんりそく','収益','経費・収益','国債や社債（公社債）の利札（クーポン）の期日が来て得られる利息。','国や会社の債券を持っていて、半年ごとに切り取って銀行に持っていくとすぐ換金できる利札の利息です。','所有する国債の利札（期日到来分）1,500円を受け取った。','現金 1,500','有価証券利息 1,500','資産（左）＋ ／ 収益（右）＋','期日が到来した公社債の「利札」も通貨代用証券なので借方は「現金」になり、貸方は「受取利息」ではなく「有価証券利息」を使います（3級では通貨代用証券の論点で出題）。','営業外収益','有価証券利息'],
      ['r08','固定資産売却益','こていしさんばいきゃくえき','収益','固定資産','建物・備品・車両・土地などを、その時点の帳簿価額より高く売れたときの利益。','帳簿上の価値が10万円になっている中古営業車が、人気車種で15万円で売れたときの「差額5万円のラッキーな儲け」です。','備品（取得原価200,000円、減価償却累計額150,000円）を70,000円で売却し、代金は月末に受け取る。','備品減価償却累計額 150,000 / 未収入金 70,000','備品 200,000 / 固定資産売却益 20,000','資産マイナス消去・資産＋ ／ 資産−・収益＋','売上（70,000円全額）にせず、帳簿価額（200,000−150,000＝50,000円）との「差額20,000円だけ」を固定資産売却益にします！','特別利益','固定資産売却益'],
      ['r09','償却債権取立益','しょうきゃくさいけんとりたてえき','収益','決算整理','前期以前に貸し倒れとして処理済みだった売掛金などを、当期に回収できたときの収益。','去年のうちに「もう返ってこない」と諦めて帳簿から消していた取引先が、立ち直って今年お金を払ってくれたときの臨時収入です。','前期に貸倒処理していた売掛金15,000円を、本日現金で回収した。','現金 15,000','償却債権取立益 15,000','資産（左）＋ ／ 収益（右）＋','すでに売掛金は前期に消えているため、貸方を「売掛金」や「貸倒損失の取り消し」にせず、必ず「償却債権取立益」を使います！','特別利益','償却債権取立益'],
      ['r10','現金過不足','げんきんかぶそく','収益','現金・預金','帳簿上の現金残高と金庫の実際の現金有高がズレたときに一時的に使う仮勘定。','レジ締めをしたら「帳簿より1,000円多い（または足りない）！」というとき、原因がわかるまでいったん実際の現金有高に帳簿を合わせる調整科目です。','実際有高が帳簿残高より2,000円多かったため現金過不足で処理していたが、決算になっても原因不明のため雑益とする。','現金過不足 2,000','雑益 2,000','仮勘定消去（左） ／ 収益（右）＋','【超重要】まず「帳簿を実際有高に合わせる」のが鉄則！実際の方が多いときは（借）現金／（貸）現金過不足、決算で原因不明なら「雑益（収益）」。逆に実際の方が少ないときは決算で「雑損（費用）」にします。','仮勘定（決算で雑益・雑損へ）','（決算で雑益または雑損）'],
      ['r11','雑益','ざつえき','収益','決算整理','現金の過剰分が決算まで原因不明だったときなどに使う、少額なその他の収益。','どうしても理由がわからなかったレジの余り金などを、決算で最終的に片付けるための収益科目です。','決算において、現金過不足の貸方残高（原因不明の過剰分）1,500円を雑益に振り替える。','現金過不足 1,500','雑益 1,500','仮勘定消去（左） ／ 収益（右）＋','「雑収入」という勘定科目名で指定される場合もあるため、必ず問題の選択肢を確認してください。','営業外収益','雑益（雑収入）'],

      // ==================== 費用（22項目） ====================
      ['x01','仕入','しいれ','費用','商品売買','販売目的の本業の商品を外部から買い入れたときの原価コスト。','お客さんに売るための商品を問屋さんから仕入れた代金です。','商品60,000円を仕入れ、引取運賃2,000円（当店負担）とともに現金で支払った。','仕入 62,000','現金 62,000','費用（左）＋ ／ 資産（右）−','【ひっかけ】仕入時に当店が負担した引取運賃（付随費用）は「発送費」にせず、「仕入」の金額に含めます！返品・値引き時は貸方に「仕入」を書いて減らします。','売上原価','売上原価'],
      ['x02','給料','きゅうりょう','費用','経費・収益','従業員に労働の対価として支払う給与や賞与。','アルバイトや正社員に毎月支払うお給料のことです。','従業員への給料300,000円から所得税15,000円を差し引き、残額を普通預金から振り込んだ。','給料 300,000','所得税預り金 15,000 / 普通預金 285,000','費用（左）＋ ／ 負債（右）＋・資産（右）−','従業員が給料日より前に前借りした場合は「従業員立替金（または立替金）」で処理し、給料日に差し引きます。','販売費及び一般管理費','給料'],
      ['x03','法定福利費','ほうていふくりひ','費用','経費・収益','健康保険・厚生年金・雇用保険など、法律で定められた社会保険料の「会社負担分」。','社会保険料は「社員と会社が半分ずつ（労使折半）」負担します。そのうち会社が負担してあげるコストが法定福利費です。','従業員から預かっていた社会保険料25,000円と、会社負担分25,000円の合計50,000円を現金で納付した。','社会保険料預り金 25,000 / 法定福利費 25,000','現金 50,000','負債（左）−・費用（左）＋ ／ 資産（右）−','社員負担分は「社会保険料預り金（負債の減少）」、会社負担分は「法定福利費（費用の発生）」と綺麗に半分ずつ分かれる定番仕訳です！','販売費及び一般管理費','法定福利費'],
      ['x04','広告宣伝費','こうこくせんでんひ','費用','経費・収益','チラシ、Web広告、CM、販促ティッシュなど商品やお店を宣伝するための費用。','お客さんを集めるために出したネット広告や新聞折込チラシの代金です。','新商品のチラシ作成・配布代金18,000円を現金で支払った。','広告宣伝費 18,000','現金 18,000','費用（左）＋ ／ 資産（右）−','採用広告やPRイベントなどの費用も原則これに含まれます。','販売費及び一般管理費','広告宣伝費'],
      ['x05','発送費','はっそうひ','費用','商品売買','商品を「売り上げたとき」に、お客さんへ届けるために当店が負担した送料・宅配便代。','ネット通販で「送料無料（お店負担）」でお客さんに商品を送ったときの宅急便代です。','商品40,000円を掛けで売り上げ、当店負担の発送運賃1,500円を現金で支払った。','売掛金 40,000 / 発送費 1,500','売上 40,000 / 現金 1,500','資産（左）＋・費用（左）＋ ／ 収益（右）＋・資産（右）−','【超頻出】「仕入時」の当店負担運賃は「仕入」に含め、「売上時」の当店負担運賃は「発送費」にします！また売上時に相手（得意先）負担の運賃を立て替えたら「立替金（または売掛金に含める）」です！','販売費及び一般管理費','発送費'],
      ['x06','旅費交通費','りょひこうつうひ','費用','経費・収益','電車・バス・タクシー代や、出張時の新幹線代・宿泊費。','営業まわりや出張で移動・宿泊するために使った交通費・ホテル代です。','出張から戻った従業員と精算し、旅費の実費28,000円と概算仮払額30,000円の差額2,000円を現金で受け取った。','旅費交通費 28,000 / 現金 2,000','仮払金 30,000','費用（左）＋・資産（左）＋ ／ 資産（右）−','ICカード（Suica等）へのチャージ時は、実務・試験の指示によりチャージ時に「旅費交通費」とするケースが多いので問題文に従いましょう。','販売費及び一般管理費','旅費交通費'],
      ['x07','通信費','つうしんひ','費用','経費・収益','電話代、インターネット回線代、郵便切手・はがき代など情報連絡にかかる費用。','会社のスマホ代、Wi-Fi代、請求書を送るための郵便切手代のことです。','郵便局で切手4,000円分と収入印紙2,000円分を購入し、現金で支払った。','通信費 4,000 / 租税公課 2,000','現金 6,000','費用（左）＋・費用（左）＋ ／ 資産（右）−','【定番セット】郵便局で一緒に買っても、郵便切手・はがきは「通信費」、収入印紙は税金なので「租税公課」と必ず分けて仕訳します！','販売費及び一般管理費','通信費'],
      ['x08','水道光熱費','すいどうこうねつひ','費用','経費・収益','店舗や事務所の電気代、ガス代、水道代の合計コスト。','お店の照明やエアコンの電気代、水道代などのインフラ費用です。','今月分の電気代12,000円と水道代4,000円が普通預金口座から引き落とされた。','水道光熱費 16,000','普通預金 16,000','費用（左）＋ ／ 資産（右）−','電話代やネット代は「通信費」であり、水道光熱費には含めません。','販売費及び一般管理費','水道光熱費'],
      ['x09','消耗品費','しょうもうひんひ','費用','経費・収益','コピー用紙、ボールペン、伝票、電球など少額・短期間で使い切る事務用品のコスト。','1年以上使う高額なパソコンは「備品（資産）」ですが、すぐ使い切るノートやペンは「消耗品費（費用）」にします。','コピー用紙や文房具5,000円を購入し、現金で支払った（購入時費用処理）。','消耗品費 5,000','現金 5,000','費用（左）＋ ／ 資産（右）−','決算で未使用分が残っていたら「消耗品（資産）」へ振り替えます。','販売費及び一般管理費','消耗品費'],
      ['x10','租税公課','そぜいこうか','費用','純資産・税金','収入印紙、固定資産税、自動車税など、利益とは無関係に事業にかかる税金・公的負担金。','領収書に貼る収入印紙や、会社の土地・建物にかかる固定資産税などの経費にできる税金です。','固定資産税の納税通知書を受け取り、第1期分25,000円を現金で納付した。','租税公課 25,000','現金 25,000','費用（左）＋ ／ 資産（右）−','会社の利益にかかる税金は「法人税、住民税及び事業税」であり、租税公課には含めません！','販売費及び一般管理費','租税公課'],
      ['x11','支払家賃','しはらいやちん','費用','経費・収益','店舗や事務所の建物を借りて毎月大家さんに支払う家賃。','賃貸オフィスの毎月の部屋代コストです。','今月分の店舗家賃90,000円が普通預金から引き落とされた。','支払家賃 90,000','普通預金 90,000','費用（左）＋ ／ 資産（右）−','決算整理では「前払家賃」や「未払家賃」の計算で頻出します。','販売費及び一般管理費','支払家賃'],
      ['x12','支払地代','しはらいちだい','費用','経費・収益','駐車場や資材置き場などの土地を借りて支払う使用料。','月極駐車場や店舗敷地を借りているときの土地代です。','駐車場の地代30,000円を現金で支払った。','支払地代 30,000','現金 30,000','費用（左）＋ ／ 資産（右）−','建物を借りたら「支払家賃」、土地を借りたら「支払地代」です。','販売費及び一般管理費','支払地代'],
      ['x13','支払保険料','しはらいほけんりょう','費用','経費・収益','店舗の火災保険や営業車の自動車保険などの損害保険料。','火事や事故に備えて保険会社に払う掛け捨ての保険代です。','向こう1年分の火災保険料24,000円を普通預金から支払った。','支払保険料 24,000','普通預金 24,000','費用（左）＋ ／ 資産（右）−','社会保険料の会社負担分は「法定福利費」であり、支払保険料（火災保険や自動車保険）とは別なので注意！','販売費及び一般管理費','支払保険料'],
      ['x14','支払手数料','しはらいてすうりょう','費用','経費・収益','銀行の振込手数料や、クレジットカード決済の加盟店手数料などのコスト。','ATMやネットバンキングで他社へ送金したときにかかる振込手数料などです。','買掛金50,000円を振込手数料500円（当店負担）とともに普通預金から振り込んだ。','買掛金 50,000 / 支払手数料 500','普通預金 50,500','負債（左）−・費用（左）＋ ／ 資産（右）−','【ひっかけ】もし振込手数料が「先方（相手）負担」なら、支払手数料は計上せず（借）買掛金 50,000 ／（貸）普通預金 49,500（差引振込）となります！※建物・土地購入時の仲介手数料は固定資産の取得原価に含めます。','販売費及び一般管理費','支払手数料'],
      ['x15','修繕費','しゅうぜんひ','費用','固定資産','壊れた建物やエアコン、営業車などを元の状態に修理・メンテナンスするための費用。','割れた窓ガラスを直したり、営業車の定期点検・修理をしたときの代金です。','店舗のガラス割れ修理代15,000円を現金で支払った。','修繕費 15,000','現金 15,000','費用（左）＋ ／ 資産（右）−','【応用ポイント】単なる原状回復（元の状態に戻す修理）は「修繕費（費用）」ですが、建物の価値を高めたり寿命を延ばす改良工事（資本的支出）は「建物（資産）」を増やします！','販売費及び一般管理費','修繕費'],
      ['x16','減価償却費','げんかしょうきゃくひ','費用','決算整理','建物・備品・車両などの固定資産が、当期1年間で価値減少した分のコスト。','今年お金が出ていかなくても、「パソコンや車を1年分使い古したコスト」としてP/Lに計上する費用です。','決算につき、車両運搬具（取得原価600,000円、耐用年数6年、残存価額ゼロ、当期10月1日取得）の減価償却を行う。','減価償却費 50,000','車両減価償却累計額 50,000','費用（左）＋ ／ 資産のマイナス（右）＋','年の途中（10月1日〜3月31日の6ヶ月）で取得した場合は、100,000円×6/12＝50,000円と必ず月割計算します！','販売費及び一般管理費','減価償却費'],
      ['x17','貸倒引当金繰入','かしだおれひきあてきんくりいれ','費用','決算整理','決算で将来の貸し倒れリスクに備えて貸倒引当金を増やすときに計上する見積費用。','まだ実際に倒産していなくても、「今年の売掛金のうちこれくらいは将来回収できないかも」と今年のうちに計上しておくコストです。','売掛金期末残高300,000円に2％の貸倒引当金を設定する（決算整理前の貸倒引当金残高は1,500円）。','貸倒引当金繰入 4,500','貸倒引当金 4,500','費用（左）＋ ／ 資産のマイナス（右）＋','差額補充法により、目標額6,000円 − 既存残高1,500円 ＝ 不足分4,500円だけを計上します！','販売費及び一般管理費','貸倒引当金繰入'],
      ['x18','貸倒損失','かしだおれそんしつ','費用','決算整理','取引先が実際に倒産して売掛金などが回収不能になったときの確定損失（引当金超過分または当期発生分）。','本当に相手が倒産してしまい、用意していたバリア（貸倒引当金）でも守りきれなかったダメージ分です。','当期に発生した売掛金20,000円が、得意先の倒産により回収不能となった（貸倒引当金残高5,000円あり）。','貸倒損失 20,000','売掛金 20,000','費用（左）＋ ／ 資産（右）−','【最重要ひっかけ】「当期発生」の売掛金が貸し倒れたときは、貸倒引当金が残っていても使わずに全額「貸倒損失」にします！「前期発生」なら貸倒引当金を先に使います。','販売費及び一般管理費','貸倒損失'],
      ['x19','支払利息','しはらいりそく','費用','経費・収益','借入金や手形借入金に対して銀行などへ支払う利息コスト。','お金を借りたレンタル料にあたる利息です。','借入金100,000円を返済期日に利息2,000円とともに普通預金から支払った。','借入金 100,000 / 支払利息 2,000','普通預金 102,000','負債（左）−・費用（左）＋ ／ 資産（右）−','元本の返済（借入金の減少）と利息の支払い（支払利息の発生）を合算せず別々に書きます。','営業外費用','支払利息'],
      ['x20','固定資産売却損','こていしさんばいきゃくそん','費用','固定資産','建物・備品・車両・土地などを、その時点の帳簿価額より安くしか売れなかったときの損失。','帳簿上の価値が12万円残っているパソコンを中古買取に出したら、8万円にしかならず4万円損したときの差額です。','備品（取得原価300,000円、減価償却累計額180,000円）を80,000円で売却し、代金は月末に受け取る（期首売却）。','備品減価償却累計額 180,000 / 未収入金 80,000 / 固定資産売却損 40,000','備品 300,000','資産マイナス消去・資産＋・費用＋ ／ 資産−','期中や期末に売却した場合は、まず当期首から売却月までの「減価償却費（月割）」を計上するのも忘れないようにしましょう！','特別損失','固定資産売却損'],
      ['x21','法人税、住民税及び事業税（法人税等）','ほうじんぜいじゅうみんぜいおよびじぎょうぜい','費用','純資産・税金','会社の1年間のもうけ（利益）に対して課される3つの税金の総称。','個人の所得税にあたる「会社の利益にかかる税金」で、P/Lの一番最後で税引前当期純利益から差し引かれます。','決算で当期の法人税等が80,000円と確定した（仮払法人税等30,000円あり）。','法人税、住民税及び事業税 80,000','仮払法人税等 30,000 / 未払法人税等 50,000','費用（左）＋ ／ 資産（右）−・負債（右）＋','長い名前ですが正式名称です（問題によっては「法人税等」と略記されます）。租税公課と絶対に混ぜないこと！','法人税等','法人税、住民税及び事業税'],
      ['x22','雑損','ざつそん','費用','決算整理','現金の不足分が決算まで原因不明だったときや盗難時などに使う少額な損失。','レジのお金が1,000円足りず、決算日まで調べてもどうして消えたかわからなかったときの処理科目です。','決算において、現金過不足の借方残高（原因不明の不足分）1,000円を雑損に振り替える。','雑損 1,000','現金過不足 1,000','費用（左）＋ ／ 仮勘定消去（右）','期中に現金不足を見つけた時点で決算が近ければ、現金過不足を経由せず直接「雑損」で処理する問題もあります。','営業外費用','雑損（雑損失）'],

      // ==================== 基本概念・決算・帳簿用語（29項目） ====================
      ['c01','仕訳','しわけ','基本概念','基本原理','会社の取引を5要素のルールに従って「借方（左）」と「貸方（右）」に分けて記録すること。','家計簿は1行に「食費 1,000円」とだけ書きますが、複式簿記では「食費が1,000円発生した（原因）」と同時に「財布の現金が1,000円減った（結果）」の二面性を左右セットで記録します。','基本ルール：1回の仕訳において「借方の合計金額」と「貸方の合計金額」は必ず1円単位まで一致する（貸借平均の原理）。','（例）備品 50,000','（例）現金 50,000','左合計 50,000 ＝ 右合計 50,000','仕訳の対象にならない「簿記上の取引ではないもの」（例：商品の注文をしただけ、建物の賃貸借契約を結んだだけ、従業員を雇う約束をしただけ＝まだ財産が増減していない場合）は「仕訳なし」になります！','主要簿（仕訳帳）','仕訳帳'],
      ['c02','勘定科目','かんじょうかもく','基本概念','基本原理','仕訳や決算書で使う、お金や取引内容につける共通の「分類ラベル名」。','「ノート代」「ボールペン代」「コピー用紙代」とバラバラに書くと集計が大変なので、みんなに伝わる「消耗品費」という共通の引き出しラベルに統一する仕組みです。','試験では勝手にオリジナルの名前を作らず、必ず問題に与えられた「勘定科目群」から一字一句正確に選ぶ。','消耗品費 1,000','現金 1,000','指定された科目名を使用','「車両」か「車両運搬具」か、「減価償却累計額」か「備品減価償却累計額」かなど、問題の選択肢にある表記をそのまま使うのが鉄則です。','基本概念','勘定科目'],
      ['c03','総勘定元帳','そうかんじょうもとちょう','基本概念','帳簿・伝票・証ひょう','すべての勘定科目ごとにページ（T字の集計箱）を作り、増減と残高を集計する主要簿。','仕訳帳が「日記順のメモ」なのに対し、総勘定元帳は「現金の部屋」「売上の部屋」のように科目別に分けた集計ファイルです。','仕訳帳と総勘定元帳の2冊を合わせて「主要簿」と呼ぶ。','（現金勘定の借方）入金合計','（現金勘定の貸方）出金合計','各勘定の現在残高がひと目でわかる','総勘定元帳の「相手勘定科目」欄には、複数ある場合に「諸口（しょくち）」と書きます（第2問の勘定記入問題で頻出！）。','主要簿','総勘定元帳'],
      ['c04','転記','てんき','基本概念','帳簿・伝票・証ひょう','仕訳帳に書いた内容を、総勘定元帳の各勘定科目の部屋へ書き写す作業。','日記帳（仕訳帳）に書いた記録を見ながら、「現金ページ」と「売上ページ」の両方に金額を写し取る作業です。','（借）現金 10,000 ／（貸）売上 10,000 を転記するとき：現金勘定の借方に10,000（相手科目名「売上」）と書く。','現金勘定の左側に金額記入','相手科目欄には「売上」と記入','自分の部屋の位置（借・貸）は変えず、ラベルには相手の名前を書く','【転記ミス注意】現金勘定の借方に書くとき、文字欄には「現金」ではなく相手の「売上」を書きます（「誰のおかげで現金が増えたか」を残すため）。','手続き','転記'],
      ['c05','試算表（合計・残高・合計残高）','しさんひょう','基本概念','帳簿・伝票・証ひょう','総勘定元帳への転記が正しく行われたかを検算するために作る集計一覧表。','月末や決算前に「全部の科目の左合計と右合計がピタッと一致しているか」を確かめる健康診断シートです。','3種類：合計試算表（左右の総額を並べる）、残高試算表（差引残高だけを並べる）、合計残高試算表（両方並べる）。','借方合計金額','貸方合計金額','必ず左右の縦計が一致する','仮に左右が一致していても、「仕訳そのものを丸ごと書き忘れた」「借方と貸方の科目を逆にした」ミスは試算表だけでは発見できない点に注意。','集計表（T/B）','試算表'],
      ['c06','精算表','せいさんひょう','基本概念','決算整理','決算整理前の試算表から、決算整理仕訳を経てP/LとB/Sを作るまでを1枚にまとめた8桁の作業表。','バラバラに書類を作るとミスしやすいので、左から右へ横算していくだけでP/LとB/Sが完成する便利な下書きワークシートです。','構成列：①決算整理前残高試算表 → ②修正記入（決算整理仕訳） → ③損益計算書（P/L） → ④貸借対照表（B/S）。','資産・費用は借方列へ展開','負債・純資産・収益・評価勘定は貸方列へ展開','P/L列とB/S列の差額（当期純利益）は必ず一致する','第3問の精算表では、修正記入欄に書いた項目を「P/L列」と「B/S列」のどちらに運ぶかを5要素で冷静に判断すれば部分点が面白いように取れます！','決算ワークシート','精算表'],
      ['c07','貸借対照表（B/S）','たいしゃくたいしょうひょう','基本概念','基本原理','決算日（期末の一時点）において、会社にどんな資産・負債・純資産がいくらあるかを示す報告書。','会社の「決算日当日の財産スナップ写真」です。右側でお金をどう集めたか（借金＝負債、元手＝純資産）、左側で何に姿を変えているか（資産）を表します。','等式：資産 ＝ 負債 ＋ 純資産（貸借対照表等式）。','左側：資産の部（＋評価勘定は△控除）','右側：負債の部 ＋ 純資産の部','ストック（一時点の残高）を表す','B/Sの項目（資産・負債・純資産）は決算で消えず、そのまま翌期へ「次期繰越」として引き継がれます。','財務諸表','貸借対照表'],
      ['c08','損益計算書（P/L）','そんえきけいさんしょ','基本概念','基本原理','会計期間（1年間）にどれだけ収益を上げ、どれだけ費用を使い、いくら利益が出たかを示す報告書。','会社の「1年間のムービー（成績表）」です。1月1日〜12月31日（または4月1日〜翌3月31日）の1年間の頑張りをまとめます。','等式：収益 − 費用 ＝ 当期純利益（マイナスなら当期純損失）。','左側：費用の部（＋黒字なら当期純利益）','右側：収益の部','フロー（1年間の発生累計）を表す','P/Lの項目（収益・費用）は1年間の集計が終わると帳簿締切ですべて残高ゼロにリセットされ、翌期へは当期純利益（繰越利益剰余金）としてだけ引き継がれます。','財務諸表','損益計算書'],
      ['c09','損益勘定','そんえきかんじょう','基本概念','決算整理','決算で帳簿を締め切るとき、すべての収益と費用を集めて当期純利益を計算するためだけに設ける集計用勘定。','決算の最後に行う「収益・費用の大掃除ボックス」です。ここに全収益・全費用を集め、残った利益を繰越利益剰余金へバトンタッチします。','①収益をゼロにして損益へ：（借）売上 ／（貸）損益　②費用をゼロにして損益へ：（借）損益 ／（貸）仕入・給料等。','（黒字の締切）損益 ×××','繰越利益剰余金 ×××','損益勘定自体も最後にゼロになって閉じる','第2問で「損益勘定の記入」や「決算振替仕訳」が出たときは、損益勘定の右側が収益、左側が費用（P/Lとまったく同じ配置！）と覚えれば一瞬で解けます！','決算振替勘定','損益'],
      ['c10','決算整理仕訳','けっさんせいりしわけ','基本概念','決算整理','年に1回の決算時に、帳簿の数字を実際の状態や正しい期間損益に合わせて修正する仕訳。','普段の記帳だけでは反映されていない「期末の在庫」「1年分の価値減少（減価償却）」「前払・未払のズレ」などをまとめて正しく直す総仕上げ作業です。','3級の主な決算整理：現金過不足の整理、売上原価算定、貸倒引当金、減価償却、経過勘定、消耗品・貯蔵品、消費税・法人税等。','（例）減価償却費 60,000','（例）備品減価償却累計額 60,000','第3問の配点の中心','問題文の「決算整理事項」を1つずつ仕訳に起こし、決算整理前残高試算表の金額に足し引きしていくのが第3問必勝の王道手順です。','決算手続き','決算整理仕訳'],
      ['c11','再振替仕訳','さいふりかえしわけ','基本概念','決算整理','翌期首（期首初日）に、前期末の決算整理で行った経過勘定などの仕訳を「左右逆」に戻す仕訳。','決算で一時的に作った「前払保険料」や「未払利息」などを、新しい年度が始まった初日に通常の費用・収益勘定へ戻して計算しやすくするリセット処理です。','前期末に（借）未払利息 2,000／（貸）支払利息 2,000…ではなく（借）支払利息 2,000／（貸）未払利息 2,000 としていた場合の翌期首仕訳。','未払利息 2,000','支払利息 2,000','前期末の決算整理仕訳と完全に左右逆！','再振替仕訳をしておくことで、期中に実際に利息6,000円を払ったときに何も考えず（借）支払利息 6,000／（貸）現金 6,000 と仕訳するだけで、自動的に当期分の4,000円だけが残る仕組みになっています。','期首手続き','再振替仕訳'],
      ['c12','三分法','さんぶんぽう','基本概念','商品売買','商品売買を「仕入（費用）」「売上（収益）」「繰越商品（資産）」の3つの勘定に分けて記帳する方法。','売れるたびに1個ずつ原価と利益を計算するのは大変なので、期中は「買ったら仕入、売ったら売上」とシンプルに記録し、決算でまとめて在庫調整する方法です。','日商簿記3級の商品売買は原則すべてこの「三分法」で出題される。','（決算1行目）仕入［期首在庫］ / （2行目）繰越商品［期末在庫］','（1行目）繰越商品［期首在庫］ / （2行目）仕入［期末在庫］','語呂合わせ「し・くり・くり・し」','第3問で「売上原価は『仕入』の行で計算する」か「『売上原価』の行で計算する」か指定がある場合がありますが、考え方は同じ（期首＋当期仕入−期末）です。','記帳方法','三分法'],
      ['c13','取得原価（付随費用）','しゅとくげんか・ふずいひよう','基本概念','固定資産','商品や固定資産を購入した本体価格に、使える状態にするための送料・手数料・設置費を足した合計額。','ネット通販で「本体10,000円＋送料800円」で買い物したとき、実質10,800円かかったと考えるのと同じルールです。','仕入時の引取運賃、建物・土地購入時の仲介手数料、備品の取付工事費などはすべて本体勘定に含める。','備品 210,000（本体20万＋工事1万）','未払金 210,000','付随費用を別科目（支払手数料等）にしない！','【例外に注意】固定資産を買ったときの「自動車税」「固定資産税」「収入印紙」などの税金は、付随費用に含めず「租税公課（費用）」にする指示が多いので問題文をよく読みましょう。','評価基準','取得原価'],
      ['c14','帳簿価額','ちょうぼかがく','基本概念','固定資産','固定資産の「取得原価」から、それまでに貯まった「減価償却累計額」を差し引いた現在の正味の価値。','「新品で50万円で買った営業車が、3年使って30万円分古くなったので、今現在の帳簿上の価値は20万円ですよ」という実質価値です。','式：帳簿価額 ＝ 取得原価 − 減価償却累計額（直接法なら勘定残高そのもの）。','売却額 ＞ 帳簿価額 なら売却益','売却額 ＜ 帳簿価額 なら売却損','固定資産売却の損得判定の基準値','B/Sでは取得原価の下に減価償却累計額をマイナス表示し、その差額として帳簿価額を表示します。','評価概念','帳簿価額'],
      ['c15','定額法','ていがくほう','基本概念','決算整理','固定資産の価値が、耐用年数のあいだ毎年まったく同じ金額（定額）ずつ減るとみなす計算方法。','50万円で5年使える車なら「毎年きっちり10万円ずつ価値が減る」と均等に割り算する一番シンプルな方法です。','式：1年分の減価償却費 ＝（取得原価 − 残存価額）÷ 耐用年数。','減価償却費（毎年同額）','減価償却累計額（毎年同額ずつ増加）','簿記3級の減価償却はすべて定額法！','残存価額が「ゼロ」なのか「取得原価の10％」なのかは問題文の指示を必ず確認します（近年の試験はほぼ残存価額ゼロです）。','計算方法','定額法'],
      ['c16','間接法','かんせつほう','基本概念','決算整理','固定資産の勘定は買った値段のまま残し、「減価償却累計額」を使って間接的に価値を減らす記帳法。','元の値段を直接削ってしまうと「いくらで買った財産か」が消えてしまうため、別枠のマイナス集計箱を使う方法です。','簿記3級の有形固定資産の減価償却は原則この「間接法」で行う。','減価償却費 ×××','〇〇減価償却累計額 ×××','固定資産本体の金額は売却するまで動かない','売却するときは「元の取得原価（貸方）」と「今まで貯まった減価償却累計額（借方）」の両方をセットで帳簿から消去します。','記帳方法','間接法'],
      ['c17','月割計算','つきわりけいさん','基本概念','決算整理','年の途中で固定資産を買ったり契約したとき、1年分の金額に「該当月数 ÷ 12ヶ月」を掛けて按分する計算。','10月に引っ越してきたのに1年分の町内会費を取られたら不公平なのと同じで、実際に使った月数分だけを今年の金額にします。','会計期間4/1〜3/31で、11月1日に取得した場合：11・12・1・2・3月の「5ヶ月分（×5/12）」を計算。','年額 × 経過月数 ÷ 12','端数が出ないよう月数を指折り確認','減価償却・経過勘定・利息計算で必須','【数え間違い防止のコツ】「10月1日〜3月31日」を「3−10」と暗算せず、必ず指を折って「10, 11, 12, 1, 2, 3」と6ヶ月数えましょう！月末取得（例：10月31日取得）のひっかけにも注意！','計算ルール','月割計算'],
      ['c18','差額補充法','さがくほじゅうほう','基本概念','決算整理','貸倒引当金を設定する際、期末の目標額と現在の引当金残高との「差額」だけを追加計上する方法。','災害用の備蓄水を「常に10本キープする」と決めたとき、去年の残りが3本あれば今年は7本だけ買い足せばいい、という考え方です。','目標額10,000円、決算整理前の貸倒引当金残高3,000円のとき → 追加繰入額は7,000円。','貸倒引当金繰入 7,000','貸倒引当金 7,000','B/Sには目標額の10,000円が載る（P/Lは7,000円）','【超重要】P/Lの「貸倒引当金繰入」には今年足した差額（7,000円）が載り、B/Sの「貸倒引当金」には合計の目標額（10,000円）が載ります！ここを逆にしないこと！','計算方法','差額補充法'],
      ['c19','繰り延べ','くりのべ','基本概念','決算整理','当期に支払った費用や受け取った収益のうち、来期以降の分を当期から差し引いて次期へ回す処理。','「来年の分まで先払い（先もらい）しちゃったから、今年の成績表からは抜いて来年に回そう」という調整です。','登場科目：前払費用（前払保険料・前払家賃＝資産）、前受収益（前受家賃・前受利息＝負債）。','（費用の繰延）前払〇〇 ／ 支払〇〇','（収益の繰延）受取〇〇 ／ 前受〇〇','決算日より後（来期分）の月数を数える！','繰り延べは「すでに払った・もらった金額から、来期分を引き算する」処理です。','決算概念','繰り延べ'],
      ['c20','見越し','みこし','基本概念','決算整理','まだお金を払ったり受け取っていないが、当期にすでに発生している費用・収益を前倒しで当期に計上する処理。','「引き落としは来月だけど、今年使った電気代や利息だから今年の成績表にしっかり載せよう」という調整です。','登場科目：未払費用（未払利息・未払家賃＝負債）、未収収益（未収利息・未収家賃＝資産）。','（費用の見越）支払〇〇 ／ 未払〇〇','（収益の見越）未収〇〇 ／ 受取〇〇','契約日から決算日まで（当期分）の月数を数える！','見越しは「まだ帳簿に載っていない当期分を、足し算する」処理です。','決算概念','見越し'],
      ['c21','通貨代用証券','つうかだいようしょうけん','基本概念','現金・預金','銀行や郵便局に持っていけば、すぐに現金と引き換えられる証書（簿記上すべて「現金」として扱うもの）。','紙切れに見えますが、銀行窓口に出せばその場で現金になるため「実質現金と同じ」とみなされるチケット類です。','代表例4つ：①他人振出の小切手、②送金小切手、③郵便為替証書、④期日の到来した公社債の利札・配当金領収証。','現金 ×××','売上・受取配当金・有価証券利息 など','受け取ったらすべて「現金」の増加！','【ひっかけ判別】「切手」「収入印紙」「他店商品券」「約束手形」は銀行ですぐ現金にはならないため通貨代用証券ではありません（それぞれ通信費・租税公課・受取商品券・受取手形）！','現金範囲','現金'],
      ['c22','定額資金前渡法（インプレスト・システム）','ていがくしきんまえわたしほう','基本概念','現金・預金','一定額の小口現金を前渡しし、一定期間ごとに使った分と同額を補給して常に定額を保つ管理方法。','毎週月曜の朝に小口財布の中身が必ず「30,000円ぴったり」に戻るように、先週使った分（例：8,400円）だけを補充するスッキリした仕組みです。','週末に交通費3,000円・通信費2,000円の報告を受け、ただちに小切手を振り出して補給した。','旅費交通費 3,000 / 通信費 2,000','当座預金 5,000（※小口現金は相殺可）','報告と補給が同時なら貸方は直接「当座預金」','「報告を受けたが補給は翌週にする」場合は貸方が「小口現金」になり、「報告と同時に補給した」場合は貸方が補給元の「当座預金（または普通預金）」になります！','資金管理法','定額資金前渡法'],
      ['c23','先入先出法','さきいれさきだしほう','基本概念','商品売買','商品有高帳で、先に仕入れた古い商品から順番に払い出される（売れていく）と仮定して単価を計算する方法。','スーパーの商品棚で、賞味期限の古い手前の牛乳から順番に売れていくイメージです。','100円×10個と120円×10個があるときに15個売れたら →「100円×10個 ＋ 120円×5個 ＝ 売上原価1,600円」と計算。','残高欄には新しい120円×5個が残る','単価が異なる在庫は行を分けて中括弧でくくる','物価上昇時は期末在庫が高めの新しい単価になる','お客さんから返品（売上戻り）があった場合は、払出欄のマイナスまたは受入欄で「売ったときの原価」を戻します。','棚卸評価法','先入先出法'],
      ['c24','移動平均法','いどうへいきんほう','基本概念','商品売買','商品有高帳で、単価の違う商品を仕入れるたびに残高と合算して平均単価を計算し直す方法。','タンクの中に1リットル100円の油と120円の油を注ぎ足したら、混ざって平均110円になるイメージです。','平均単価 ＝（直前の残高金額 ＋ 今回の受入金額）÷（直前の残高数量 ＋ 今回の受入数量）。','払出単価は直近の平均単価を使う','新しく別の単価で仕入れるまで平均単価は変わらない','売れたとき（払出時）には平均単価は変わらない！','仕入値引きや仕入戻しがあったときは残高金額・数量が変わるため平均単価を再計算しますが、普通に売れただけでは単価はそのままです。','棚卸評価法','移動平均法'],
      ['c25','主要簿と補助簿','しゅようぼとほじょぼ','基本概念','帳簿・伝票・証ひょう','すべての取引を記録する必須の「主要簿（2冊）」と、特定項目の内訳を詳しく記録する「補助簿」の総称。','主要簿が「公式の全体記録」、補助簿は「得意先別のツケ一覧」や「商品の在庫ノート」のようなサポート役の詳細ノートです。','主要簿：仕訳帳・総勘定元帳 ／ 補助簿：補助記入帳（出納帳・仕入帳・売上帳・手形記入帳）＋ 補助元帳（売掛金元帳・買掛金元帳・商品有高帳・固定資産台帳）。','1つの取引で複数の補助簿が同時に動く','第2問の「補助簿の選択問題」で頻出','掛け仕入なら「仕入帳・買掛金元帳・商品有高帳」','たとえば「買掛金を現金で支払った」場合、記入する補助簿は「現金出納帳」と「買掛金元帳」の2つです（商品は動いていないので仕入帳には書きません！）。','帳簿体系','主要簿・補助簿'],
      ['c26','商品有高帳','しょうひんありだかちょう','基本概念','帳簿・伝票・証ひょう','商品の種類ごとに「受入（仕入）・払出（売上）・残高」の数量・単価・金額をすべて原価で記録する補助元帳。','倉庫に今その商品が何個あり、1個いくらの原価なのかをリアルタイムで追いかける在庫管理ノートです。','摘要欄に「仕入」「売上」「前月繰越」「次月繰越」を書き、すべて仕入原価ベースで記入する。','売上原価 ＝ 払出欄の純額合計','期末商品棚卸高 ＝ 次月繰越の金額','絶対に売価（売値）を書かない！','帳簿を締め切るときは、次月繰越（赤字記入されることも）を受入高に合わせて払出欄に書き、合計線を引きます。','補助元帳','商品有高帳'],
      ['c27','固定資産台帳','こていしさんだいちょう','基本概念','帳簿・伝票・証ひょう','建物・備品・車両などの固定資産を1つずつ個別に管理し、取得日・取得原価・耐用年数・減価償却累計額などを記録する補助元帳。','「営業車A号はいついくらで買って、あと何年使えて、今いくらの価値か」が1台ごとに一目でわかるカルテです。','第2問や第3問の資料として「固定資産台帳の抜粋」が与えられ、そこから当期の減価償却費を計算する問題が頻出！','取得年月日・取得原価・耐用年数を確認','期中取得なら取得月から月割計算','すでに帳簿価額が0円（備忘価額）の資産は償却しない','台帳データの「取得年月日」を見て、前期以前に買ったもの（12ヶ月分償却）か、当期中に買ったもの（月割償却）かを最初に見分けましょう！','補助元帳','固定資産台帳'],
      ['c28','3伝票制（入金・出金・振替伝票）','さんでんぴょうせい','基本概念','帳簿・伝票・証ひょう','仕訳帳の代わりに「入金伝票」「出金伝票」「振替伝票」の3種類の伝票に取引を記入する方法。','大きな会社では1冊の仕訳帳をみんなで奪い合うわけにいかないため、レジ係や営業係がそれぞれ手元の伝票用紙に仕訳を書いて集める方法です。','入金伝票＝借方が現金、出金伝票＝貸方が現金、振替伝票＝それ以外の取引。','入金伝票に「売掛金 5,000」と書かれていたら','仕訳は（借）現金 5,000 ／（貸）売掛金 5,000','入金・出金伝票には「現金の相手科目」が書いてある！','【定番ミス防止】入金伝票に「売上 10,000」と書いてあるのを見て借方に売上を書かないこと！「入金＝（借）現金が隠れている」ので相手科目の売上は貸方です！','伝票会計','3伝票制'],
      ['c29','証ひょう（請求書・領収書・納品書）','しょうひょう','基本概念','帳簿・伝票・証ひょう','取引が実際に行われたことを証明する書類（レシート・領収書・請求書・納品書・小切手控えなど）。','本試験の第1問や第2問でも、文章ではなく「実際の領収書や請求書のイラスト」を見て仕訳を起こす実務形式の問題が出題されます！','最注目ポイントは「宛名（〇〇御中・〇〇様）」と「発行元」のどちらが自分の会社（当社）かを見抜くこと！','「当社御中」の請求書を受け取った → 当社が買った側（仕入・未払など）','「当社が発行した領収書の控え」 → 当社がお金を受け取った側','主語（当社は売った側か買った側か）を最初に確認！','「〇〇様（当社名） 領収書」なら当社がお金を払った証拠、「〇〇様（相手名） 領収書（控）」なら当社がお金を受け取った証拠です。ここさえ見落とさなければ証ひょう問題は得点源になります！','実務書類','証ひょう']
    ];

    // オブジェクト形式へ変換
    const TERMS = RAW_TERMS.map(([id, name, reading, category, topic, shortDef, analogy, exDesc, debit, credit, exNote, trap, mapGroup, reportName]) => ({
      id, name, reading, category, topic, shortDef, analogy, exDesc, debit, credit, exNote, trap, mapGroup, reportName
    }));

    // 4択クイズ用の厳選実践問題プール（混同しやすいひっかけ論点網羅）
    const QUIZ_POOL = [
      {
        cat: '債権・債務の使い分け',
        q: '営業用のパソコン200,000円を購入し、代金は翌月末に支払うこととした。借方の「備品 200,000」に対する貸方の勘定科目として正しいものはどれ？',
        options: ['買掛金', '未払金', '未払費用', '前受金'],
        ans: 1,
        exp: '売り物である「商品」の後払いは『買掛金』ですが、パソコンや車両など「商品以外のもの」を購入した後払いは『未払金』を使います（継続契約の見越しである未払費用とも区別！）。'
      },
      {
        cat: '現金・通貨代用証券',
        q: '商品50,000円を売り上げ、代金として「得意先（他人）が振り出した小切手」を受け取った。借方の勘定科目として正しいものはどれ？',
        options: ['現金', '当座預金', '受取手形', '売掛金'],
        ans: 0,
        exp: '他人が振り出した小切手は銀行ですぐ現金化できる「通貨代用証券」なので、簿記上は『現金』の増加として処理します！（※当店が振り出した小切手なら当座預金）。'
      },
      {
        cat: '商品券の分類ひっかけ',
        q: '商品10,000円を売り上げ、代金として信販会社（他店）発行の商品券を受け取ったときに使う「受取商品券」の5要素分類とホームポジションはどれ？',
        options: ['負債・貸方（右）', '資産・借方（左）', '収益・貸方（右）', '純資産・貸方（右）'],
        ans: 1,
        exp: '超頻出ひっかけ！「受取商品券」は後日発行元から現金に換えてもらえる権利なので『資産（借方＋）』です！負債ではありません。'
      },
      {
        cat: '付随費用と発送費の区別',
        q: '商品を仕入れた際の「当店負担の引取運賃」と、商品を売り上げた際の「当店負担の発送運賃」の処理の組み合わせとして正しいものはどれ？',
        options: ['仕入時：発送費 ／ 売上時：発送費', '仕入時：仕入に含める ／ 売上時：売上から引く', '仕入時：仕入に含める ／ 売上時：発送費', '仕入時：立替金 ／ 売上時：立替金'],
        ans: 2,
        exp: '仕入時の当店負担運賃（付随費用）は取得原価である『仕入』に含め、売上時の当店負担運賃は販売費である『発送費』として計上します。'
      },
      {
        cat: '通信費と租税公課',
        q: '郵便局で郵便切手3,000円分と収入印紙2,000円分を購入し、現金で支払った（購入時費用処理）。正しい借方の仕訳はどれ？',
        options: ['通信費 5,000', '消耗品費 3,000 ／ 租税公課 2,000', '通信費 3,000 ／ 租税公課 2,000', '貯蔵品 5,000'],
        ans: 2,
        exp: '郵便切手やハガキは『通信費』、契約書や領収書に貼る収入印紙は税金なので『租税公課』で処理します（決算で未使用分が残っていれば貯蔵品へ振り替えます）。'
      },
      {
        cat: '貸倒処理（当期発生vs前期発生）',
        q: '得意先が倒産し、「当期に発生した売掛金30,000円」が回収不能となった。なお、貸倒引当金の残高が10,000円ある。借方の仕訳として正しいものはどれ？',
        options: ['貸倒引当金 10,000 ／ 貸倒損失 20,000', '貸倒損失 30,000', '貸倒引当金繰入 30,000', '雑損 30,000'],
        ans: 1,
        exp: '「当期発生」の売掛金にはまだ引当金を設定していないため、引当金残高があっても取り崩さず、全額『貸倒損失 30,000』で処理します！（前期発生分なら引当金を先に使います）。'
      },
      {
        cat: '固定資産と減価償却',
        q: '次の有形固定資産のうち、決算において「減価償却を絶対に行わないもの」はどれ？',
        options: ['建物', '備品', '車両運搬具', '土地'],
        ans: 3,
        exp: '『土地』は時間が経過しても物理的に劣化して価値が減ることがないため、減価償却は行いません。'
      },
      {
        cat: '減価償却（期中取得の月割計算）',
        q: '会計期間が4月1日〜翌3月31日の会社が、当期の10月1日に備品（取得原価240,000円、耐用年数4年、残存価額ゼロ、定額法）を購入した。当期の減価償却費はいくら？',
        options: ['60,000円', '30,000円', '25,000円', '35,000円'],
        ans: 1,
        exp: '1年分は 240,000 ÷ 4年 ＝ 60,000円。10月1日〜3月31日は6ヶ月間（10,11,12,1,2,3月）なので、60,000 × 6ヶ月/12ヶ月 ＝ 30,000円となります。'
      },
      {
        cat: '経過勘定（費用の繰り延べ）',
        q: '決算（3月31日）において、12月1日に向こう1年分として支払った保険料12,000円（全額支払保険料で処理済み）について決算整理を行う。正しい仕訳はどれ？',
        options: ['（借）前払保険料 4,000 ／（貸）支払保険料 4,000', '（借）前払保険料 8,000 ／（貸）支払保険料 8,000', '（借）支払保険料 8,000 ／（貸）未払保険料 8,000', '（借）未払保険料 4,000 ／（貸）支払保険料 4,000'],
        ans: 1,
        exp: '12月〜3月の4ヶ月は当期分、翌4月〜11月の「8ヶ月分（8,000円）」が次期分です。払いすぎている次期分8,000円を支払保険料から減らし（貸方）、『前払保険料（資産）』として借方に計上します。'
      },
      {
        cat: '給料と社会保険料の納付',
        q: '従業員の給料から預かっていた社会保険料20,000円と、会社負担分の社会保険料20,000円の合計40,000円を現金で納付した。会社負担分に使う勘定科目はどれ？',
        options: ['支払保険料', '給料', '法定福利費', '租税公課'],
        ans: 2,
        exp: '健康保険・厚生年金・雇用保険などの社会保険料の会社負担分は『法定福利費（費用）』で処理します（火災保険等の支払保険料と混同しないこと！）。'
      },
      {
        cat: '売上原価の算定（三分法）',
        q: '期首商品棚卸高20,000円、当期純仕入高150,000円、期末商品棚卸高30,000円のとき、損益計算書（P/L）に計上される「売上原価」はいくら？',
        options: ['140,000円', '160,000円', '150,000円', '200,000円'],
        ans: 0,
        exp: '売上原価 ＝ 期首在庫（20,000）＋ 当期仕入（150,000）− 期末在庫（30,000）＝ 140,000円です（「し・くり・くり・し」の結果と同じ金額になります）。'
      },
      {
        cat: '消費税と法人税の整理',
        q: '決算において、仮受消費税が80,000円、仮払消費税が50,000円であった。精算仕訳で差額30,000円に使う勘定科目と分類はどれ？',
        options: ['租税公課（費用）', '未払消費税（負債）', '未収還付消費税（資産）', '未払法人税等（負債）'],
        ans: 1,
        exp: '預かった消費税（80,000）の方が払った消費税（50,000）より30,000円多いため、後日税務署へ納付する義務として『未払消費税（負債）』を貸方に計上します。'
      },
      {
        cat: '3伝票制の読み取り',
        q: '3伝票制を採用している会社で、「入金伝票」の科目欄に『売掛金 15,000』と記入されていた。この伝票が表す仕訳として正しいものはどれ？',
        options: ['（借）売掛金 15,000 ／（貸）現金 15,000', '（借）現金 15,000 ／（貸）売掛金 15,000', '（借）売掛金 15,000 ／（貸）売上 15,000', '（借）当座預金 15,000 ／（貸）売掛金 15,000'],
        ans: 1,
        exp: '入金伝票は「（借方）現金」が最初から固定されている伝票です。伝票に書かれている科目（売掛金）は相手側の『貸方』になります！'
      },
      {
        cat: '決算書（B/S）の正式表示名',
        q: '決算整理後の残高試算表にある「繰越商品」「前払家賃」「未払利息」が、貸借対照表（B/S）に記載されるときの正式な表示名の組み合わせとして正しいものはどれ？',
        options: ['繰越商品 ／ 前払金 ／ 未払金', '商品 ／ 前払費用 ／ 未払費用', '売上原価 ／ 前払費用 ／ 未払金', '商品 ／ 前払家賃 ／ 未払利息'],
        ans: 1,
        exp: 'B/S上では、繰越商品→『商品』、前払家賃や前払保険料→『前払費用』、未払利息や未払家賃→『未払費用』という表示名にまとめて記載します。'
      },
      {
        cat: '償却債権取立益',
        q: '前期に得意先の倒産により貸倒処理していた売掛金12,000円が、当期になって現金で回収できた。貸方に計上する勘定科目はどれ？',
        options: ['売掛金', '貸倒引当金', '雑益', '償却債権取立益'],
        ans: 3,
        exp: '前期以前に償却（貸倒処理）済みの債権を当期に回収した場合は、収益の『償却債権取立益』で処理します。'
      }
    ];

    // ================= 状態管理（localStorage連携） =================
    const STORAGE_KEY_MASTERED = 'boki3_mastered_v1';
    const STORAGE_KEY_BOOKMARKS = 'boki3_bookmarks_v1';

    let masteredSet = new Set(JSON.parse(localStorage.getItem(STORAGE_KEY_MASTERED) || '[]'));
    let bookmarkSet = new Set(JSON.parse(localStorage.getItem(STORAGE_KEY_BOOKMARKS) || '[]'));

    let currentCategoryFilter = 'すべて';
    let currentTopicFilter = 'すべて';
    let currentSearchQuery = '';
    let activeModalTermId = null;
    let currentMapMode = 'journal'; // 'journal' | 'report'

    // フラッシュカード状態
    let flashDeck = [];
    let flashIndex = 0;
    let isFlashFlipped = false;

    // 4択クイズ状態
    let activeMcqQuestions = [];
    let mcqIndex = 0;
    let mcqScore = 0;
    let mcqAnswered = false;

    const CATEGORIES = ['すべて', '資産', '評価勘定', '負債', '純資産', '収益', '費用', '基本概念', '未習得のみ', 'ブックマーク'];
    const TOPICS = ['すべて', '基本原理', '現金・預金', '商品売買', '手形・電子債権', '債権・債務', '固定資産', '決算整理', '純資産・税金', '経費・収益', '帳簿・伝票・証ひょう'];

    function saveStorage() {
      localStorage.setItem(STORAGE_KEY_MASTERED, JSON.stringify([...masteredSet]));
      localStorage.setItem(STORAGE_KEY_BOOKMARKS, JSON.stringify([...bookmarkSet]));
      updateProgressUI();
    }

    function updateProgressUI() {
      const total = TERMS.length;
      const done = masteredSet.size;
      const pct = Math.round((done / total) * 100);
      document.getElementById('progressStats').textContent = `${done} / ${total} 項目 (${pct}%)`;
      document.getElementById('mobileProgressText').textContent = `習得 ${done} / ${total}`;
      document.getElementById('progressBar').style.width = `${pct}%`;
    }

    // ================= タブ切り替え =================
    function switchMainTab(tabName) {
      ['dict', 'map', 'guide', 'quiz'].forEach(t => {
        const view = document.getElementById(`view-${t}`);
        const btn = document.getElementById(`tab-${t}`);
        if (t === tabName) {
          view.classList.remove('hidden');
          btn.className = 'main-tab-btn flex items-center gap-2 px-4 py-2.5 text-sm font-bold rounded-t-xl transition whitespace-nowrap bg-slate-50 text-slate-900 shadow-sm';
        } else {
          view.classList.add('hidden');
          btn.className = 'main-tab-btn flex items-center gap-2 px-4 py-2.5 text-sm font-semibold rounded-t-xl transition whitespace-nowrap text-slate-300 hover:text-white hover:bg-slate-800/70';
        }
      });
      if (tabName === 'map') renderMap();
      if (tabName === 'quiz') {
        initFlashcards();
        if (activeMcqQuestions.length === 0) startNewMcqQuiz();
      }
    }

    // ================= VIEW 1: 辞典フィルター＆描画 =================
    function renderFilters() {
      const catContainer = document.getElementById('categoryFilterContainer');
      catContainer.innerHTML = CATEGORIES.map(cat => {
        const isActive = currentCategoryFilter === cat;
        let label = cat === '評価勘定' ? '資産のマイナス（評価勘定）' : (cat === '基本概念' ? '基本概念・帳簿・手続' : cat);
        const activeCls = 'bg-slate-900 text-white border-slate-900 shadow-xs';
        const idleCls = 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-slate-100';
        return `<button onclick="setCategoryFilter('${cat}')" class="px-3 py-1.5 rounded-xl text-xs font-bold border transition ${isActive ? activeCls : idleCls}">${label}</button>`;
      }).join('');

      const topicContainer = document.getElementById('topicFilterContainer');
      topicContainer.innerHTML = TOPICS.map(tp => {
        const isActive = currentTopicFilter === tp;
        const activeCls = 'bg-blue-600 text-white border-blue-600 shadow-xs';
        const idleCls = 'bg-white text-slate-600 border-slate-200 hover:bg-blue-50 hover:text-blue-700';
        return `<button onclick="setTopicFilter('${tp}')" class="px-3 py-1 rounded-lg text-xs font-semibold border transition ${isActive ? activeCls : idleCls}">${tp}</button>`;
      }).join('');
    }

    function setCategoryFilter(cat) {
      currentCategoryFilter = cat;
      renderFilters();
      renderDictionary();
    }

    function setTopicFilter(tp) {
      currentTopicFilter = tp;
      renderFilters();
      renderDictionary();
    }

    function resetAllFilters() {
      currentCategoryFilter = 'すべて';
      currentTopicFilter = 'すべて';
      currentSearchQuery = '';
      document.getElementById('searchInput').value = '';
      document.getElementById('clearSearchBtn').classList.add('hidden');
      renderFilters();
      renderDictionary();
    }

    function getFilteredTerms() {
      const q = currentSearchQuery.trim().toLowerCase();
      return TERMS.filter(item => {
        // 分類フィルター（※受取商品券 l11 はプロンプト構成および注意喚起のため負債・資産どちらのフィルタでもヒットさせる親切設計）
        if (currentCategoryFilter === '未習得のみ' && masteredSet.has(item.id)) return false;
        if (currentCategoryFilter === 'ブックマーク' && !bookmarkSet.has(item.id)) return false;
        if (!['すべて', '未習得のみ', 'ブックマーク'].includes(currentCategoryFilter)) {
          if (item.id === 'l11' && (currentCategoryFilter === '資産' || currentCategoryFilter === '負債')) {
            // 受取商品券は資産・負債の両方の検索で迷える初学者を救済表示
          } else if (item.category !== currentCategoryFilter) {
            return false;
          }
        }
        // 分野フィルター
        if (currentTopicFilter !== 'すべて' && item.topic !== currentTopicFilter) return false;

        // キーワード検索
        if (q) {
          const hay = `${item.name} ${item.reading} ${item.shortDef} ${item.analogy} ${item.trap} ${item.reportName} ${item.topic}`.toLowerCase();
          if (!hay.includes(q)) return false;
        }
        return true;
      });
    }

    function renderDictionary() {
      const list = getFilteredTerms();
      document.getElementById('resultSummaryText').textContent = `該当 ${list.length} 件を表示中（全 ${TERMS.length} 項目）`;
      document.getElementById('dictCountBadge').textContent = list.length;

      const grid = document.getElementById('dictionaryGrid');
      if (list.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white rounded-2xl p-10 text-center border border-slate-200">
            <i class="fa-solid fa-magnifying-glass text-3xl text-slate-300 mb-2"></i>
            <p class="font-bold text-slate-700">条件に一致する用語が見つかりませんでした</p>
            <p class="text-xs text-slate-500 mt-1">別のキーワードやひらがなで試すか、「条件クリア」を押してください。</p>
          </div>`;
        return;
      }

      grid.innerHTML = list.map(item => {
        const effectiveCat = item.id === 'l11' ? '資産' : item.category;
        const meta = CATEGORY_META[effectiveCat] || CATEGORY_META['基本概念'];
        const isMastered = masteredSet.has(item.id);
        const isBookmarked = bookmarkSet.has(item.id);

        return `
          <div onclick="openTermModal('${item.id}')" class="group bg-white rounded-2xl border border-slate-200 ${meta.cardBorder} shadow-xs hover:shadow-md transition cursor-pointer overflow-hidden flex flex-col justify-between">
            <div>
              <div class="h-1.5 w-full ${meta.topStrip}"></div>
              <div class="p-4 sm:p-5 space-y-2.5">
                <div class="flex items-center justify-between gap-2">
                  <div class="flex flex-wrap items-center gap-1.5">
                    <span class="text-[11px] font-bold px-2 py-0.5 rounded-md ${meta.badge}">${effectiveCat}${item.id === 'l11' ? '（※負債と混同注意）' : ''}</span>
                    <span class="text-[11px] font-semibold text-slate-500 bg-slate-100 px-2 py-0.5 rounded-md">${meta.home}</span>
                  </div>
                  <div class="flex items-center gap-1 shrink-0" onclick="event.stopPropagation()">
                    <button onclick="quickToggleBookmark('${item.id}')" title="ブックマーク" class="w-7 h-7 rounded-lg flex items-center justify-center transition ${isBookmarked ? 'bg-amber-100 text-amber-600' : 'text-slate-300 hover:bg-slate-100 hover:text-slate-500'}">
                      <i class="fa-solid fa-bookmark text-xs"></i>
                    </button>
                    <button onclick="quickToggleMaster('${item.id}')" title="習得済みチェック" class="w-7 h-7 rounded-lg flex items-center justify-center transition ${isMastered ? 'bg-emerald-100 text-emerald-600' : 'text-slate-300 hover:bg-slate-100 hover:text-slate-500'}">
                      <i class="fa-solid fa-circle-check text-sm"></i>
                    </button>
                  </div>
                </div>

                <div>
                  <p class="text-[11px] text-slate-400 font-medium">${item.reading}</p>
                  <h3 class="text-base sm:text-lg font-bold text-slate-900 group-hover:text-blue-700 transition">${item.name}</h3>
                </div>

                <p class="text-xs sm:text-sm text-slate-700 font-medium leading-relaxed">${item.shortDef}</p>
              </div>
            </div>

            <div class="px-4 sm:px-5 py-2.5 bg-slate-50/80 border-t border-slate-100 flex items-center justify-between text-[11px] text-slate-500">
              <span><i class="fa-solid fa-tag mr-1 text-slate-400"></i>${item.topic}</span>
              <span class="font-semibold text-blue-600 group-hover:translate-x-0.5 transition">仕訳例・注意点を見る <i class="fa-solid fa-chevron-right text-[10px]"></i></span>
            </div>
          </div>`;
      }).join('');
    }

    function quickToggleMaster(id) {
      if (masteredSet.has(id)) masteredSet.delete(id);
      else masteredSet.add(id);
      saveStorage();
      renderDictionary();
    }

    function quickToggleBookmark(id) {
      if (bookmarkSet.has(id)) bookmarkSet.delete(id);
      else bookmarkSet.add(id);
      saveStorage();
      renderDictionary();
    }

    // ================= モーダル開閉 =================
    function openTermModal(id) {
      const item = TERMS.find(t => t.id === id);
      if (!item) return;
      activeModalTermId = id;
      const effectiveCat = item.id === 'l11' ? '資産' : item.category;
      const meta = CATEGORY_META[effectiveCat] || CATEGORY_META['基本概念'];

      const catBadge = document.getElementById('modalCatBadge');
      catBadge.className = `text-xs font-bold px-2.5 py-0.5 rounded-full ${meta.badge}`;
      catBadge.textContent = effectiveCat === '評価勘定' ? '資産のマイナス（評価勘定）' : effectiveCat;

      document.getElementById('modalHomeBadge').textContent = meta.home;
      document.getElementById('modalTopicBadge').textContent = item.topic;
      document.getElementById('modalReading').textContent = item.reading;
      document.getElementById('modalTitle').textContent = item.name;
      document.getElementById('modalShortDef').textContent = item.shortDef;
      document.getElementById('modalAnalogy').textContent = item.analogy;
      document.getElementById('modalExDesc').textContent = `【例】${item.exDesc}`;
      document.getElementById('modalDebit').innerHTML = item.debit.split(' / ').join('<br>');
      document.getElementById('modalCredit').innerHTML = item.credit.split(' / ').join('<br>');
      document.getElementById('modalExNote').innerHTML = `<i class="fa-solid fa-arrows-left-right mr-1.5"></i>動きのポイント：${item.exNote}`;
      document.getElementById('modalTrap').textContent = item.trap;

      syncModalFooterButtons();

      const modal = document.getElementById('termModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function syncModalFooterButtons() {
      if (!activeModalTermId) return;
      const isMastered = masteredSet.has(activeModalTermId);
      const isBookmarked = bookmarkSet.has(activeModalTermId);

      const mBtn = document.getElementById('modalMasterBtn');
      mBtn.className = isMastered
        ? 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border bg-emerald-600 text-white border-emerald-600'
        : 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border bg-white text-slate-700 border-slate-300 hover:bg-slate-100';
      mBtn.innerHTML = `<i class="fa-solid fa-circle-check"></i> ${isMastered ? '習得済み（解除）' : '習得済みにする'}`;

      const bBtn = document.getElementById('modalBookmarkBtn');
      bBtn.className = isBookmarked
        ? 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border bg-amber-500 text-white border-amber-500'
        : 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border bg-white text-slate-700 border-slate-300 hover:bg-slate-100';
      bBtn.innerHTML = `<i class="fa-solid fa-bookmark"></i> ${isBookmarked ? 'ブックマーク中' : '重要ブックマーク'}`;
    }

    function toggleModalTermMaster() {
      if (!activeModalTermId) return;
      quickToggleMaster(activeModalTermId);
      syncModalFooterButtons();
      syncFlashcardMasterBtn();
    }

    function toggleModalTermBookmark() {
      if (!activeModalTermId) return;
      quickToggleBookmark(activeModalTermId);
      syncModalFooterButtons();
    }

    function closeTermModal() {
      const modal = document.getElementById('termModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      activeModalTermId = null;
    }

    document.getElementById('termModal').addEventListener('click', closeTermModal);

    // ================= VIEW 2: B/S・P/L ポジションマップ描画 =================
    function setMapDisplayMode(mode) {
      currentMapMode = mode;
      const jBtn = document.getElementById('mapModeJournalBtn');
      const rBtn = document.getElementById('mapModeReportBtn');
      const notice = document.getElementById('mapReportNotice');
      if (mode === 'journal') {
        jBtn.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-sm';
        rBtn.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900';
        notice.classList.add('hidden');
      } else {
        rBtn.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-sm';
        jBtn.className = 'px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900';
        notice.classList.remove('hidden');
      }
      renderMap();
    }

    function createMapChip(item, baseCls) {
      const isRenamed = currentMapMode === 'report' && item.reportName !== item.name && !item.reportName.startsWith('（');
      const label = isRenamed ? `${item.reportName}（←${item.name.split('（')[0]}）` : item.name.split('（')[0];
      const highlightCls = isRenamed ? 'ring-2 ring-amber-400 bg-amber-50 text-amber-950 font-bold' : baseCls;
      return `<button onclick="openTermModal('${item.id}')" class="px-2.5 py-1 rounded-lg text-xs border transition shadow-2xs hover:scale-[1.03] text-left ${highlightCls}">${label}</button>`;
    }

    function renderMap() {
      // 1. B/S 資産 ＋ 評価勘定
      const assetGroups = [
        { title: '現金・預金', filter: t => t.mapGroup === '流動資産（現預金）' },
        { title: '売上債権（＋貸倒引当金の控除）', filter: t => t.mapGroup === '流動資産（売上債権）', contraId: 'v01' },
        { title: '商品・棚卸資産・その他流動資産', filter: t => ['流動資産（棚卸資産）', '流動資産（経過勘定）', '流動資産（その他）', '流動資産（※要注意：資産！）', '流動資産（決算相殺）'].includes(t.mapGroup) },
        { title: '有形固定資産・投資等（＋減価償却累計額の控除）', filter: t => ['有形固定資産', '投資その他の資産'].includes(t.mapGroup), contraId: 'v02' }
      ];

      document.getElementById('bsAssetsContainer').innerHTML = assetGroups.map(g => {
        const items = TERMS.filter(g.filter);
        const chips = items.map(it => createMapChip(it, 'bg-white border-blue-200 text-blue-900 hover:bg-blue-100 font-medium')).join('');
        let contraHtml = '';
        if (g.contraId) {
          const cItem = TERMS.find(t => t.id === g.contraId);
          contraHtml = `
            <div class="mt-1.5 pt-1.5 border-t border-dashed border-teal-300 flex items-center gap-1.5">
              <span class="text-[10px] font-bold text-teal-800">控除：</span>
              <button onclick="openTermModal('${cItem.id}')" class="px-2.5 py-0.5 rounded-md text-xs bg-teal-100 hover:bg-teal-200 text-teal-900 border border-teal-300 font-bold transition">
                △ ${cItem.name}（評価勘定）
              </button>
            </div>`;
        }
        return `
          <div class="bg-white/70 rounded-lg p-2.5 border border-blue-100">
            <div class="text-[11px] font-bold text-blue-700 mb-1.5">${g.title}</div>
            <div class="flex flex-wrap gap-1.5">${chips}</div>
            ${contraHtml}
          </div>`;
      }).join('');

      // 2. B/S 負債（※l11 受取商品券は資産側配置済みのため除外）
      const liabGroups = [
        { title: '仕入債務', filter: t => t.category === '負債' && t.mapGroup === '流動負債（仕入債務）' },
        { title: '借入金・その他負債・経過勘定・未払税金', filter: t => t.category === '負債' && t.id !== 'l11' && t.mapGroup !== '流動負債（仕入債務）' }
      ];
      document.getElementById('bsLiabilitiesContainer').innerHTML = liabGroups.map(g => {
        const items = TERMS.filter(g.filter);
        const chips = items.map(it => createMapChip(it, 'bg-white border-rose-200 text-rose-900 hover:bg-rose-100 font-medium')).join('');
        return `
          <div class="bg-white/70 rounded-lg p-2.5 border border-rose-100">
            <div class="text-[11px] font-bold text-rose-700 mb-1.5">${g.title}</div>
            <div class="flex flex-wrap gap-1.5">${chips}</div>
          </div>`;
      }).join('');

      // 3. B/S 純資産
      const eqItems = TERMS.filter(t => t.category === '純資産');
      document.getElementById('bsEquityContainer').innerHTML = eqItems.map(it =>
        createMapChip(it, 'bg-white border-purple-200 text-purple-900 hover:bg-purple-100 font-bold')
      ).join('');

      // 4. P/L 費用
      const expGroups = [
        { title: '売上原価', filter: t => t.category === '費用' && t.mapGroup === '売上原価' },
        { title: '販売費及び一般管理費（営業コスト・決算償却・引当）', filter: t => t.category === '費用' && t.mapGroup === '販売費及び一般管理費' },
        { title: '営業外費用・特別損失・法人税等', filter: t => t.category === '費用' && ['営業外費用', '特別損失', '法人税等'].includes(t.mapGroup) }
      ];
      document.getElementById('plExpensesContainer').innerHTML = expGroups.map(g => {
        const items = TERMS.filter(g.filter);
        const chips = items.map(it => createMapChip(it, 'bg-white border-amber-200 text-amber-950 hover:bg-amber-100 font-medium')).join('');
        return `
          <div class="bg-white/70 rounded-lg p-2.5 border border-amber-100">
            <div class="text-[11px] font-bold text-amber-800 mb-1.5">${g.title}</div>
            <div class="flex flex-wrap gap-1.5">${chips}</div>
          </div>`;
      }).join('');

      // 5. P/L 収益
      const revGroups = [
        { title: '売上高（本業の収益）', filter: t => t.category === '収益' && t.mapGroup === '売上高' },
        { title: '営業外収益（利息・家賃・手数料・雑益など）', filter: t => t.category === '収益' && (t.mapGroup === '営業外収益' || t.id === 'r10') },
        { title: '特別利益（固定資産売却益・償却債権取立益）', filter: t => t.category === '収益' && t.mapGroup === '特別利益' }
      ];
      document.getElementById('plRevenuesContainer').innerHTML = revGroups.map(g => {
        const items = TERMS.filter(g.filter);
        const chips = items.map(it => createMapChip(it, 'bg-white border-emerald-200 text-emerald-950 hover:bg-emerald-100 font-medium')).join('');
        return `
          <div class="bg-white/70 rounded-lg p-2.5 border border-emerald-100">
            <div class="text-[11px] font-bold text-emerald-800 mb-1.5">${g.title}</div>
            <div class="flex flex-wrap gap-1.5">${chips}</div>
          </div>`;
      }).join('');
    }

    // ================= VIEW 4: フラッシュカード＆4択スピードテスト =================
    function switchQuizSubMode(mode) {
      const fBtn = document.getElementById('subTabFlashBtn');
      const mBtn = document.getElementById('subTabMcqBtn');
      const fPanel = document.getElementById('flashcardPanel');
      const mPanel = document.getElementById('mcqPanel');
      if (mode === 'flashcard') {
        fPanel.classList.remove('hidden');
        mPanel.classList.add('hidden');
        fBtn.className = 'px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-sm';
        mBtn.className = 'px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900';
        initFlashcards();
      } else {
        fPanel.classList.add('hidden');
        mPanel.classList.remove('hidden');
        mBtn.className = 'px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-sm';
        fBtn.className = 'px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-slate-900';
        if (activeMcqQuestions.length === 0) startNewMcqQuiz();
      }
    }

    function initFlashcards() {
      const mode = document.getElementById('flashDeckSelect').value;
      flashDeck = TERMS.filter(t => {
        if (mode === 'unmastered') return !masteredSet.has(t.id);
        if (mode === 'bookmarked') return bookmarkSet.has(t.id);
        if (mode === 'accounts') return t.category !== '基本概念';
        if (mode === 'concepts') return t.category === '基本概念';
        return true;
      });
      flashIndex = 0;
      isFlashFlipped = false;
      renderCurrentFlashcard();
    }

    function shuffleFlashcards() {
      for (let i = flashDeck.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [flashDeck[i], flashDeck[j]] = [flashDeck[j], flashDeck[i]];
      }
      flashIndex = 0;
      isFlashFlipped = false;
      renderCurrentFlashcard();
    }

    function renderCurrentFlashcard() {
      const empty = document.getElementById('flashcardEmptyState');
      const stage = document.getElementById('flashcardStage');
      if (flashDeck.length === 0) {
        empty.classList.remove('hidden');
        stage.classList.add('hidden');
        document.getElementById('flashCounterText').textContent = '0 / 0';
        return;
      }
      empty.classList.add('hidden');
      stage.classList.remove('hidden');

      const item = flashDeck[flashIndex];
      const effectiveCat = item.id === 'l11' ? '資産' : item.category;
      const meta = CATEGORY_META[effectiveCat] || CATEGORY_META['基本概念'];

      const inner = document.getElementById('flashcardInner');
      if (isFlashFlipped) inner.classList.add('rotate-y-180');
      else inner.classList.remove('rotate-y-180');

      document.getElementById('flashCounterText').textContent = `${flashIndex + 1} / ${flashDeck.length}`;
      document.getElementById('fcFrontTopic').textContent = item.topic;
      document.getElementById('fcFrontReading').textContent = item.reading;
      document.getElementById('fcFrontTitle').textContent = item.name;

      document.getElementById('fcBackCatBadge').textContent = effectiveCat;
      document.getElementById('fcBackHomeBadge').textContent = meta.home;
      document.getElementById('fcBackTitleSmall').textContent = item.name;
      document.getElementById('fcBackShort').textContent = item.shortDef;
      document.getElementById('fcBackJournal').textContent = `（借）${item.debit} ／ （貸）${item.credit}`;
      document.getElementById('fcBackTrap').textContent = item.trap;

      syncFlashcardMasterBtn();
    }

    function syncFlashcardMasterBtn() {
      if (flashDeck.length === 0) return;
      const item = flashDeck[flashIndex];
      const isMastered = masteredSet.has(item.id);
      const btn = document.getElementById('fcMasterBtn');
      btn.className = isMastered
        ? 'px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition border bg-emerald-600 text-white border-emerald-600'
        : 'px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition border bg-white text-slate-700 border-slate-300 hover:bg-emerald-50 hover:text-emerald-700';
      btn.innerHTML = `<i class="fa-solid fa-check mr-1"></i>${isMastered ? '習得済み' : '覚えた！習得済みにする'}`;
    }

    function flipCurrentCard() {
      isFlashFlipped = !isFlashFlipped;
      const inner = document.getElementById('flashcardInner');
      inner.classList.toggle('rotate-y-180', isFlashFlipped);
    }

    function moveFlashcard(delta) {
      if (flashDeck.length === 0) return;
      flashIndex = (flashIndex + delta + flashDeck.length) % flashDeck.length;
      isFlashFlipped = false;
      renderCurrentFlashcard();
    }

    function toggleCurrentFlashcardMaster() {
      if (flashDeck.length === 0) return;
      const item = flashDeck[flashIndex];
      quickToggleMaster(item.id);
      syncFlashcardMasterBtn();
    }

    function openCurrentFlashcardDetail() {
      if (flashDeck.length === 0) return;
      openTermModal(flashDeck[flashIndex].id);
    }

    // 4択クイズロジック
    function startNewMcqQuiz() {
      const shuffled = [...QUIZ_POOL].sort(() => Math.random() - 0.5);
      activeMcqQuestions = shuffled.slice(0, 10);
      mcqIndex = 0;
      mcqScore = 0;
      document.getElementById('mcqResultBox').classList.add('hidden');
      document.getElementById('mcqActiveBox').classList.remove('hidden');
      renderMcqQuestion();
    }

    function renderMcqQuestion() {
      mcqAnswered = false;
      const qObj = activeMcqQuestions[mcqIndex];
      document.getElementById('mcqStepBadge').textContent = `第 ${mcqIndex + 1} / ${activeMcqQuestions.length} 問`;
      document.getElementById('mcqCategoryTag').textContent = qObj.cat;
      document.getElementById('mcqScoreLive').textContent = `正解数：${mcqScore}`;
      document.getElementById('mcqQuestionText').textContent = qObj.q;
      document.getElementById('mcqFeedbackBox').classList.add('hidden');

      const optContainer = document.getElementById('mcqOptionsContainer');
      optContainer.innerHTML = qObj.options.map((opt, idx) => `
        <button onclick="answerMcq(${idx})" id="mcqOpt-${idx}" class="w-full text-left px-4 py-3.5 rounded-xl border-2 border-slate-200 hover:border-blue-400 hover:bg-blue-50/40 font-semibold text-sm text-slate-800 transition flex items-center gap-3">
          <span class="w-7 h-7 rounded-lg bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center shrink-0">${idx + 1}</span>
          <span>${opt}</span>
        </button>
      `).join('');
    }

    function answerMcq(selectedIdx) {
      if (mcqAnswered) return;
      mcqAnswered = true;
      const qObj = activeMcqQuestions[mcqIndex];
      const isCorrect = selectedIdx === qObj.ans;
      if (isCorrect) mcqScore++;

      document.getElementById('mcqScoreLive').textContent = `正解数：${mcqScore}`;

      qObj.options.forEach((_, idx) => {
        const btn = document.getElementById(`mcqOpt-${idx}`);
        if (idx === qObj.ans) {
          btn.className = 'w-full text-left px-4 py-3.5 rounded-xl border-2 border-emerald-500 bg-emerald-50 font-bold text-sm text-emerald-950 flex items-center gap-3';
        } else if (idx === selectedIdx) {
          btn.className = 'w-full text-left px-4 py-3.5 rounded-xl border-2 border-rose-400 bg-rose-50 font-semibold text-sm text-rose-900 flex items-center gap-3';
        } else {
          btn.className = 'w-full text-left px-4 py-3.5 rounded-xl border border-slate-200 bg-slate-50 text-sm text-slate-400 flex items-center gap-3 opacity-70';
        }
      });

      const fb = document.getElementById('mcqFeedbackBox');
      const fbTitle = document.getElementById('mcqFeedbackTitle');
      fb.classList.remove('hidden');
      if (isCorrect) {
        fb.className = 'rounded-xl p-4 border border-emerald-200 bg-emerald-50/70 space-y-2 animate-fade-in';
        fbTitle.className = 'font-bold text-sm text-emerald-800';
        fbTitle.innerHTML = '<i class="fa-solid fa-circle-check mr-1.5"></i>正解です！素晴らしい！';
      } else {
        fb.className = 'rounded-xl p-4 border border-rose-200 bg-rose-50/70 space-y-2 animate-fade-in';
        fbTitle.className = 'font-bold text-sm text-rose-800';
        fbTitle.innerHTML = `<i class="fa-solid fa-circle-xmark mr-1.5"></i>惜しい！正解は「${qObj.options[qObj.ans]}」です`;
      }
      document.getElementById('mcqFeedbackText').textContent = qObj.exp;
      document.getElementById('mcqNextBtn').innerHTML = mcqIndex === activeMcqQuestions.length - 1
        ? '結果発表を見る <i class="fa-solid fa-flag-checkered ml-1"></i>'
        : '次の問題へ <i class="fa-solid fa-chevron-right ml-1"></i>';
    }

    function nextMcqQuestion() {
      mcqIndex++;
      if (mcqIndex >= activeMcqQuestions.length) {
        document.getElementById('mcqActiveBox').classList.add('hidden');
        const resBox = document.getElementById('mcqResultBox');
        resBox.classList.remove('hidden');
        document.getElementById('mcqFinalScoreText').textContent = `${mcqScore} / ${activeMcqQuestions.length} 問正解`;
        let msg = '';
        if (mcqScore === 10) msg = '満点合格レベルです！ひっかけ論点も完璧に整理できています。自信を持って本試験問題に進みましょう！';
        else if (mcqScore >= 7) msg = '合格圏内の安定感です！間違えた問題の解説と大辞典の「混同注意ポイント」を見直せばさらに盤石になります。';
        else msg = '伸びしろたっぷりです！「重要概念・決算整理まとめ」と「大辞典」で理由を確認してからもう一度挑戦してみましょう。';
        document.getElementById('mcqFinalComment').textContent = msg;
      } else {
        renderMcqQuestion();
      }
    }

    // ================= 進捗リセットモーダル制御 =================
    document.getElementById('resetProgressBtn').addEventListener('click', () => {
      const m = document.getElementById('resetConfirmModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    });

    function closeResetModal() {
      const m = document.getElementById('resetConfirmModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    function confirmResetProgress() {
      masteredSet.clear();
      bookmarkSet.clear();
      saveStorage();
      renderDictionary();
      initFlashcards();
      closeResetModal();
    }

    // ================= 検索バーイベント＆初期化 =================
    window.onload = function () {
      const searchEl = document.getElementById('searchInput');
      const clearBtn = document.getElementById('clearSearchBtn');

      searchEl.addEventListener('input', (e) => {
        currentSearchQuery = e.target.value;
        clearBtn.classList.toggle('hidden', currentSearchQuery.length === 0);
        renderDictionary();
      });

      clearBtn.addEventListener('click', () => {
        currentSearchQuery = '';
        searchEl.value = '';
        clearBtn.classList.add('hidden');
        renderDictionary();
      });

      // Escキーでモーダルを閉じる
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          closeTermModal();
          closeResetModal();
        }
      });

      updateProgressUI();
      renderFilters();
      renderDictionary();
    };
  </script>
</body>
</html>
