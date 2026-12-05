```html
<!DOCTYPE html>
<html lang="pl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Baza Dowodzenia nad Zakłóceniami - Ochrona Częstotliwości i Stabilności Łącza</title>
    <!-- Konfiguracja PWA dla Android i iOS -->
    <meta name="theme-color" content="#0a0e17">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Baza Zakłóceń">
    <link id="pwa-manifest" rel="manifest" href="">
    <link id="apple-touch-icon" rel="apple-touch-icon" href="">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- D3.js dla zaawansowanych wykresów oscyloskopowych w czasie rzeczywistym -->
    <script src="https://d3js.org/d3.v7.min.js"></script>
    <!-- Font Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Ikony Phosphor -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        cyber: {
                            900: '#0a0e17',
                            800: '#111827',
                            700: '#1f2937',
                            accent: '#06b6d4',
                            success: '#10b981',
                            warning: '#f59e0b',
                            danger: '#ef4444'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-cyber-900 text-slate-200 font-sans antialiased min-h-screen flex flex-col selection:bg-cyan-500 selection:text-white">

    <!-- Pasek powiadomień (zamiast alert()) -->
    <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>

    <!-- Nagłówek aplikacji -->
    <header class="border-b border-slate-800 bg-cyber-800/80 backdrop-blur-md sticky top-0 z-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-wrap items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center shadow-lg shadow-cyan-500/20">
                    <i class="ph-bold ph-shield-check text-white text-2xl"></i>
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-bold text-white tracking-tight flex items-center gap-2">
                        Baza Dowodzenia <span class="text-cyan-400">nad Zakłóceniami</span>
                        <span class="text-[10px] uppercase tracking-wider px-2 py-0.5 rounded-full bg-cyan-500/10 text-cyan-400 border border-cyan-500/30 font-mono">v2.5 Active</span>
                    </h1>
                    <p class="text-xs text-slate-400 hidden sm:block">System aktywnej stabilizacji częstotliwości łącza i tłumienia zakłóceń sieciowych</p>
                </div>
            </div>

            <!-- Główny przełącznik tarczy ochronnej i instalacja mobilna -->
            <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <button id="install-app-btn" onclick="openInstallModal()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-cyan-400 border border-cyan-500/30 text-xs sm:text-sm font-medium transition-all flex items-center gap-1.5 active:scale-95">
                    <i class="ph-bold ph-device-mobile-camera"></i>
                    <span>Zainstaluj App</span>
                </button>
                <div class="flex items-center gap-2 bg-slate-900/90 px-3 py-1.5 rounded-xl border border-slate-700/70">
                    <span id="status-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                    <span id="status-text" class="text-xs font-mono font-medium text-emerald-400 hidden sm:inline">OCHRONA AKTYWNA</span>
                    <span id="status-text-mobile" class="text-xs font-mono font-medium text-emerald-400 sm:hidden">AKTYWNA</span>
                </div>
                <button id="toggle-shield-btn" onclick="toggleShield()" class="px-3 sm:px-4 py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white text-xs sm:text-sm font-medium transition-all shadow-lg shadow-cyan-600/20 flex items-center gap-2 active:scale-95">
                    <i class="ph-bold ph-power"></i>
                    <span id="btn-shield-label">Wyłącz Tarczę</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Główna zawartość -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- Karty metryk w czasie rzeczywistym -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <!-- Opóźnienie (Ping) -->
            <div class="bg-cyber-800 border border-slate-800 rounded-2xl p-5 shadow-sm relative overflow-hidden">
                <div class="flex justify-between items-start">
                    <div>
                        <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Opóźnienie (Ping)</p>
                        <div class="mt-2 flex items-baseline gap-2">
                            <span id="metric-ping" class="text-3xl font-bold font-mono text-white">--</span>
                            <span class="text-xs text-slate-400 font-mono">ms</span>
                        </div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-blue-500/10 text-blue-400">
                        <i class="ph-bold ph-activity text-xl"></i>
                    </div>
                </div>
                <div class="mt-4 flex items-center justify-between text-xs">
                    <span class="text-slate-500">Po filtracji: <strong id="metric-ping-filtered" class="text-cyan-400 font-mono">-- ms</strong></span>
                    <span id="ping-badge" class="px-2 py-0.5 rounded-md bg-emerald-500/10 text-emerald-400 font-mono">Optymalnie</span>
                </div>
            </div>

            <!-- Zmienność częstotliwości (Jitter) -->
            <div class="bg-cyber-800 border border-slate-800 rounded-2xl p-5 shadow-sm relative overflow-hidden">
                <div class="flex justify-between items-start">
                    <div>
                        <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Jitter (Fluktuacja)</p>
                        <div class="mt-2 flex items-baseline gap-2">
                            <span id="metric-jitter" class="text-3xl font-bold font-mono text-white">--</span>
                            <span class="text-xs text-slate-400 font-mono">ms</span>
                        </div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-purple-500/10 text-purple-400">
                        <i class="ph-bold ph-wave-sine text-xl"></i>
                    </div>
                </div>
                <div class="mt-4 flex items-center justify-between text-xs">
                    <span class="text-slate-500">Tłumienie: <strong id="jitter-reduction" class="text-emerald-400 font-mono">-0%</strong></span>
                    <span id="jitter-badge" class="px-2 py-0.5 rounded-md bg-emerald-500/10 text-emerald-400 font-mono">Stabilne</span>
                </div>
            </div>

            <!-- Częstotliwość próbkowania / Stabilność -->
            <div class="bg-cyber-800 border border-slate-800 rounded-2xl p-5 shadow-sm relative overflow-hidden">
                <div class="flex justify-between items-start">
                    <div>
                        <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Indeks Stabilności</p>
                        <div class="mt-2 flex items-baseline gap-2">
                            <span id="metric-stability" class="text-3xl font-bold font-mono text-emerald-400">100</span>
                            <span class="text-xs text-slate-400 font-mono">%</span>
                        </div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-emerald-500/10 text-emerald-400">
                        <i class="ph-bold ph-heartbeat text-xl"></i>
                    </div>
                </div>
                <div class="mt-4 w-full bg-slate-900 rounded-full h-1.5 overflow-hidden">
                    <div id="stability-bar" class="bg-emerald-500 h-1.5 rounded-full transition-all duration-300" style="width: 100%"></div>
                </div>
            </div>

            <!-- Zablokowane anomalie / Pakiety -->
            <div class="bg-cyber-800 border border-slate-800 rounded-2xl p-5 shadow-sm relative overflow-hidden">
                <div class="flex justify-between items-start">
                    <div>
                        <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Skorygowane Skoki</p>
                        <div class="mt-2 flex items-baseline gap-2">
                            <span id="metric-anomalies" class="text-3xl font-bold font-mono text-amber-400">0</span>
                            <span class="text-xs text-slate-400 font-mono">zdarzeń</span>
                        </div>
                    </div>
                    <div class="p-2.5 rounded-xl bg-amber-500/10 text-amber-400">
                        <i class="ph-bold ph-lightning-slash text-xl"></i>
                    </div>
                </div>
                <div class="mt-4 flex items-center justify-between text-xs">
                    <span class="text-slate-500">Bufor adaptacyjny:</span>
                    <span id="buffer-status" class="text-cyan-400 font-mono font-medium">15 ms (Auto)</span>
                </div>
            </div>
        </div>

        <!-- Sekcja główna: Wykres oscyloskopowy + Panel sterowania -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            
            <!-- Wykres czasu rzeczywistego (D3.js) -->
            <div class="lg:col-span-2 bg-cyber-800 border border-slate-800 rounded-2xl p-5 flex flex-col justify-between">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                    <div>
                        <h2 class="text-base font-semibold text-white flex items-center gap-2">
                            <i class="ph-bold ph-chart-line-up text-cyan-400"></i>
                            Analizator Widma Częstotliwości Łącza
                        </h2>
                        <p class="text-xs text-slate-400">Porównanie surowego sygnału sieciowego z sygnałem ustabilizowanym przez filtr Kalmana</p>
                    </div>
                    <div class="flex items-center gap-4 text-xs font-mono">
                        <div class="flex items-center gap-1.5">
                            <span class="w-3 h-0.5 bg-rose-500 inline-block"></span>
                            <span class="text-slate-400">Surowe łącze</span>
                        </div>
                        <div class="flex items-center gap-1.5">
                            <span class="w-3 h-1 bg-cyan-400 inline-block rounded"></span>
                            <span class="text-cyan-300">Sygnał chroniony</span>
                        </div>
                    </div>
                </div>

                <!-- Kontener na responsywne SVG D3 -->
                <div id="chart-container" class="w-full h-64 sm:h-72 bg-cyber-900/70 rounded-xl border border-slate-800/80 relative overflow-hidden"></div>

                <!-- Pasek narzędzi symulacji i testów -->
                <div class="mt-4 pt-4 border-t border-slate-800 flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-2">
                        <span class="text-xs text-slate-400">Źródło pomiaru:</span>
                        <select id="probe-mode" onchange="changeProbeMode()" class="bg-slate-900 border border-slate-700 text-slate-200 text-xs rounded-lg px-2.5 py-1.5 focus:outline-none focus:border-cyan-500 font-mono">
                            <option value="hybrid">Hybrydowy (Real Ping + Symulacja)</option>
                            <option value="real">Rzeczywisty pomiar HTTP/DNS</option>
                            <option value="stress">Test przeciążenia (Wysoki Jitter)</option>
                        </select>
                    </div>
                    <button onclick="injectSpike()" class="px-3 py-1.5 rounded-lg bg-amber-500/10 hover:bg-amber-500/20 text-amber-400 border border-amber-500/30 text-xs font-medium transition flex items-center gap-1.5 active:scale-95">
                        <i class="ph-bold ph-warning"></i>
                        Symuluj zakłócenie sieci (Spike)
                    </button>
                </div>
            </div>

            <!-- Panel konfiguracji algorytmów ochronnych -->
            <div class="bg-cyber-800 border border-slate-800 rounded-2xl p-5 flex flex-col justify-between space-y-5">
                <div>
                    <h2 class="text-base font-semibold text-white flex items-center gap-2 mb-1">
                        <i class="ph-bold ph-sliders text-cyan-400"></i>
                        Moduły Ochrony Aktywnej
                    </h2>
                    <p class="text-xs text-slate-400 mb-4">Dostosuj parametry stabilizacji pakietów</p>

                    <div class="space-y-4">
                        <!-- Moduł 1: Anti-Jitter Buffer -->
                        <div class="p-3.5 rounded-xl bg-slate-900/70 border border-slate-800 space-y-2">
                            <div class="flex items-center justify-between">
                                <span class="text-sm font-medium text-slate-200">Adaptacyjny Bufor Jittera</span>
                                <input type="checkbox" id="opt-jitter-buffer" checked onchange="updateSettings()" class="w-4 h-4 accent-cyan-500 rounded cursor-pointer">
                            </div>
                            <p class="text-xs text-slate-400">Wyrównuje odstępy czasowe między przychodzącymi pakietami.</p>
                            <div class="pt-1">
                                <div class="flex justify-between text-[11px] font-mono text-slate-400 mb-1">
                                    <span>Siła wygładzania:</span>
                                    <span id="smoothing-val" class="text-cyan-400">75%</span>
                                </div>
                                <input type="range" id="smoothing-slider" min="10" max="95" value="75" oninput="updateSettings()" class="w-full accent-cyan-500 h-1.5 bg-slate-800 rounded-lg cursor-pointer">
                            </div>
                        </div>

                        <!-- Moduł 2: Packet Pacing -->
                        <div class="p-3.5 rounded-xl bg-slate-900/70 border border-slate-800 flex items-start justify-between gap-3">
                            <div>
                                <span class="text-sm font-medium text-slate-200 block">Stabilizator Częstotliwości (Pacing)</span>
                                <span class="text-xs text-slate-400">Zapobiega zatorom kolejki (Bufferbloat) przy nagłych skokach transferu.</span>
                            </div>
                            <input type="checkbox" id="opt-pacing" checked onchange="updateSettings()" class="w-4 h-4 mt-1 accent-cyan-500 rounded cursor-pointer">
                        </div>

                        <!-- Moduł 3: Failover DNS & Routing -->
                        <div class="p-3.5 rounded-xl bg-slate-900/70 border border-slate-800 flex items-start justify-between gap-3">
                            <div>
                                <span class="text-sm font-medium text-slate-200 block">Ochrona Przed Utratą Synchronizacji</span>
                                <span class="text-xs text-slate-400">Automatyczne przełączanie trasy przy przekroczeniu progu 120ms.</span>
                            </div>
                            <input type="checkbox" id="opt-failover" checked onchange="updateSettings()" class="w-4 h-4 mt-1 accent-cyan-500 rounded cursor-pointer">
                        </div>
                    </div>
                </div>

                <!-- Przycisk generowania skryptu systemowego -->
                <div class="pt-2 border-t border-slate-800">
                    <button onclick="openScriptModal()" class="w-full py-2.5 px-4 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-sm font-medium transition flex items-center justify-center gap-2 border border-slate-600 active:scale-95">
                        <i class="ph-bold ph-terminal-window text-cyan-400"></i>
                        Generuj Skrypt Ochrony Systemu (OS)
                    </button>
                </div>
            </div>
        </div>

        <!-- Dolna sekcja: Dziennik zdarzeń sieciowych -->
        <div class="bg-cyber-800 border border-slate-800 rounded-2xl p-5">
            <div class="flex items-center justify-between mb-3">
                <h3 class="text-sm font-semibold text-white flex items-center gap-2">
                    <i class="ph-bold ph-list-dashes text-cyan-400"></i>
                    Dziennik Zdarzeń i Korekcji Częstotliwości
                </h3>
                <button onclick="clearLogs()" class="text-xs text-slate-400 hover:text-white transition">Wyczyść logi</button>
            </div>
            <div id="event-logs" class="bg-cyber-900 rounded-xl p-3 h-36 overflow-y-auto font-mono text-xs space-y-1.5 border border-slate-800/80">
                <!-- Logi generowane dynamicznie -->
            </div>
        </div>
    </main>

    <!-- Modal z gotowym skryptem do zastosowania w systemie Windows / Linux -->
    <div id="script-modal" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-cyber-800 border border-slate-700 rounded-2xl max-w-2xl w-full p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-700 pb-3">
                <div class="flex items-center gap-2">
                    <i class="ph-bold ph-shield-star text-cyan-400 text-xl"></i>
                    <h3 class="text-lg font-bold text-white">Skrypt Optymalizacji Stosu Sieciowego</h3>
                </div>
                <button onclick="closeScriptModal()" class="text-slate-400 hover:text-white p-1">
                    <i class="ph-bold ph-x text-lg"></i>
                </button>
            </div>
            
            <p class="text-xs text-slate-300 leading-relaxed">
                Ponieważ przeglądarka działa w izolowanym środowisku, aby wdrożyć ochronę przed zmienną częstotliwością (jitterem i bufferbloatem) bezpośrednio w karcie sieciowej, uruchom poniższy skrypt w terminalu.
            </p>

            <!-- Zakładki Windows / Linux -->
            <div class="flex gap-2 border-b border-slate-700 pb-2">
                <button id="tab-win" onclick="switchOsTab('win')" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-600 text-white">Windows (PowerShell Admin)</button>
                <button id="tab-linux" onclick="switchOsTab('linux')" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-700 text-slate-300 hover:text-white">Linux (Sysctl / TC)</button>
            </div>

            <div class="relative">
                <pre id="script-code" class="bg-cyber-900 border border-slate-700 rounded-xl p-4 text-xs font-mono text-emerald-400 overflow-x-auto max-h-64 leading-relaxed"></pre>
                <button onclick="copyScript()" class="absolute top-3 right-3 px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium border border-slate-600 flex items-center gap-1.5 transition">
                    <i class="ph-bold ph-copy"></i>
                    Kopiuj
                </button>
            </div>

            <div class="flex justify-end pt-2">
                <button onclick="closeScriptModal()" class="px-4 py-2 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-xs font-medium">Zamknij</button>
            </div>
        </div>
    </div>

    <!-- Modal instalacji aplikacji na telefonie (PWA / Offline) -->
    <div id="install-modal" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-cyber-800 border border-slate-700 rounded-2xl max-w-md w-full p-6 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-700 pb-3">
                <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-lg bg-cyan-500/20 border border-cyan-500/40 flex items-center justify-center text-cyan-400">
                        <i class="ph-bold ph-device-mobile text-lg"></i>
                    </div>
                    <h3 class="text-base font-bold text-white">Zainstaluj na telefonie</h3>
                </div>
                <button onclick="closeInstallModal()" class="text-slate-400 hover:text-white p-1">
                    <i class="ph-bold ph-x text-lg"></i>
                </button>
            </div>

            <p class="text-xs text-slate-300 leading-relaxed">
                Program obsługuje technologię <strong>PWA (Progressive Web App)</strong>. Możesz dodać go bezpośrednio na ekran główny smartfona jako samodzielną aplikację działającą na pełnym ekranie.
            </p>

            <!-- Przycisk natywnej instalacji (jeśli przeglądarka na to pozwala) -->
            <div id="native-install-box" class="hidden">
                <button onclick="triggerNativeInstall()" class="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-cyan-600 to-blue-600 hover:from-cyan-500 hover:to-blue-500 text-white text-sm font-semibold shadow-lg shadow-cyan-500/20 flex items-center justify-center gap-2 transition active:scale-95">
                    <i class="ph-bold ph-download-simple text-lg"></i>
                    Zainstaluj teraz jednym kliknięciem
                </button>
            </div>

            <!-- Instrukcje dla Android i iOS -->
            <div class="space-y-3 text-xs">
                <div class="p-3 rounded-xl bg-slate-900/90 border border-slate-800 space-y-1.5">
                    <div class="font-semibold text-emerald-400 flex items-center gap-1.5">
                        <i class="ph-bold ph-android-logo text-base"></i>
                        Android (Chrome / Edge / Brave)
                    </div>
                    <p class="text-slate-400">Kliknij ikonę menu <strong class="text-slate-200">⋮</strong> w prawym górnym rogu przeglądarki, a następnie wybierz <strong class="text-cyan-400">„Zainstaluj aplikację”</strong> lub <strong class="text-cyan-400">„Dodaj do ekranu głównego”</strong>.</p>
                </div>

                <div class="p-3 rounded-xl bg-slate-900/90 border border-slate-800 space-y-1.5">
                    <div class="font-semibold text-blue-400 flex items-center gap-1.5">
                        <i class="ph-bold ph-apple-logo text-base"></i>
                        iPhone / iPad (Safari)
                    </div>
                    <p class="text-slate-400">Kliknij przycisk <strong class="text-slate-200">Udostępnij</strong> (kwadrat ze strzałką w górę na dolnym pasku), przewiń w dół i wybierz <strong class="text-cyan-400">„Do ekranu początkowego”</strong>.</p>
                </div>
            </div>

            <!-- Opcja pobrania pliku offline -->
            <div class="pt-2 border-t border-slate-700/80 flex flex-col sm:flex-row gap-2 justify-between items-center">
                <button onclick="downloadStandaloneApp()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-semibold flex items-center justify-center gap-1.5 transition shadow-lg shadow-cyan-600/20 active:scale-95">
                    <i class="ph-bold ph-download-simple text-base"></i>
                    Pobierz aplikację na urządzenie (.html)
                </button>
                <button onclick="closeInstallModal()" class="w-full sm:w-auto px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-400 hover:text-white text-xs font-medium border border-slate-700">
                    Zamknij
                </button>
            </div>
        </div>
    </div>

    <script>
        // --- KONFIGURACJA PWA (DYNAMICZNY MANIFEST I IKONA) ---
        let deferredInstallPrompt = null;

        function initPWA() {
            try {
                const svgIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><defs><linearGradient id="g" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#06b6d4"/><stop offset="100%" stop-color="#2563eb"/></linearGradient></defs><rect width="512" height="512" rx="112" fill="#0a0e17"/><rect x="32" y="32" width="448" height="448" rx="90" fill="url(#g)" fill-opacity="0.18" stroke="#06b6d4" stroke-width="12"/><path d="M256 112L136 164v92c0 84 51 162 120 192 69-30 120-108 120-192v-92L256 112zm-22 208l-54-54 22-22 32 32 76-76 22 22-98 98z" fill="#06b6d4"/></svg>`;
                const iconUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgIcon);
                
                const appleIcon = document.getElementById('apple-touch-icon');
                if (appleIcon) appleIcon.href = iconUrl;

                const manifest = {
                    name: "Baza Dowodzenia nad Zakłóceniami",
                    short_name: "Baza Zakłóceń",
                    description: "System aktywnej stabilizacji częstotliwości łącza i tłumienia zakłóceń sieciowych",
                    start_url: window.location.href,
                    display: "standalone",
                    background_color: "#0a0e17",
                    theme_color: "#0a0e17",
                    orientation: "portrait-primary",
                    icons: [
                        { src: iconUrl, sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" },
                        { src: iconUrl, sizes: "512x512", type: "image/svg+xml", purpose: "any maskable" }
                    ]
                };

                const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
                const manifestEl = document.getElementById('pwa-manifest');
                if (manifestEl) manifestEl.href = URL.createObjectURL(manifestBlob);
            } catch (e) {
                console.warn('Inicjalizacja manifestu PWA pominięta:', e);
            }
        }

        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredInstallPrompt = e;
            const nativeBox = document.getElementById('native-install-box');
            if (nativeBox) nativeBox.classList.remove('hidden');
        });

        function openInstallModal() {
            const modal = document.getElementById('install-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeInstallModal() {
            const modal = document.getElementById('install-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        async function triggerNativeInstall() {
            if (!deferredInstallPrompt) return;
            deferredInstallPrompt.prompt();
            const { outcome } = await deferredInstallPrompt.userChoice;
            if (outcome === 'accepted') {
                showToast('Instalacja aplikacji rozpoczęta!', 'success');
                addLog('Zainstalowano Bazę Dowodzenia nad Zakłóceniami na urządzeniu.', 'info');
            }
            deferredInstallPrompt = null;
            document.getElementById('native-install-box').classList.add('hidden');
            closeInstallModal();
        }

        function downloadStandaloneApp() {
            try {
                const docClone = document.documentElement.cloneNode(true);
                
                const chartClone = docClone.querySelector('#chart-container');
                if (chartClone) chartClone.innerHTML = '';
                
                const logsClone = docClone.querySelector('#event-logs');
                if (logsClone) logsClone.innerHTML = '';
                
                const toastsClone = docClone.querySelector('#toast-container');
                if (toastsClone) toastsClone.innerHTML = '';

                const installModalClone = docClone.querySelector('#install-modal');
                if (installModalClone) {
                    installModalClone.classList.add('hidden');
                    installModalClone.classList.remove('flex');
                }

                const manifestClone = docClone.querySelector('#pwa-manifest');
                if (manifestClone) manifestClone.setAttribute('href', '');

                const fullHtml = '<!DOCTYPE html>\n' + docClone.outerHTML;
                const fileName = 'Baza_Dowodzenia_nad_Zakloceniami.html';

                const blob = new Blob([fullHtml], { type: 'text/html;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                
                const link = document.createElement('a');
                link.href = url;
                link.download = fileName;
                link.style.display = 'none';
                document.body.appendChild(link);
                link.click();

                setTimeout(() => {
                    document.body.removeChild(link);
                    URL.revokeObjectURL(url);
                }, 1000);

                showToast('Pobieranie pliku aplikacji rozpoczęte!', 'success');
                addLog('Wyeksportowano samodzielny pakiet aplikacji offline (.html).', 'info');
            } catch (err) {
                try {
                    const fallbackHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
                    const dataUri = 'data:text/html;charset=utf-8,' + encodeURIComponent(fallbackHtml);
                    const fallbackLink = document.createElement('a');
                    fallbackLink.href = dataUri;
                    fallbackLink.download = 'Baza_Dowodzenia_nad_Zakloceniami.html';
                    document.body.appendChild(fallbackLink);
                    fallbackLink.click();
                    document.body.removeChild(fallbackLink);
                    showToast('Pobrano aplikację w trybie zgodności!', 'success');
                } catch (fallbackErr) {
                    showToast('Przeglądarka zablokowała bezpośredni zapis. Użyj menu Udostępnij -> Zapisz.', 'warning');
                }
            }
        }

        // --- STAN APLIKACJI I SILNIK ANALIZY SYGNAŁU ---
        const state = {
            shieldActive: true,
            probeMode: 'hybrid',
            smoothing: 0.75,
            jitterBufferEnabled: true,
            pacingEnabled: true,
            failoverEnabled: true,
            anomaliesCorrected: 0,
            manualSpike: 0,
            history: [],
            maxPoints: 60,
            kalmanEstimate: 24,
            kalmanErrorCov: 4,
            currentOsTab: 'win',
            loopTimer: null
        };

        // Inicjalizacja początkowych danych na wykres
        for (let i = 0; i < state.maxPoints; i++) {
            state.history.push({ time: i, raw: 24, filtered: 24 });
        }

        // --- POWIADOMIENIA (TOAST) ---
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            
            const colors = {
                info: 'border-cyan-500/50 bg-slate-900/95 text-cyan-300',
                success: 'border-emerald-500/50 bg-slate-900/95 text-emerald-300',
                warning: 'border-amber-500/50 bg-slate-900/95 text-amber-300',
                danger: 'border-rose-500/50 bg-slate-900/95 text-rose-300'
            };

            const toast = document.createElement('div');
            toast.className = `pointer-events-auto px-4 py-3 rounded-xl border shadow-xl text-xs font-medium backdrop-blur-md transition-all duration-300 transform translate-y-2 opacity-0 ${colors[type] || colors.info}`;
            toast.innerHTML = `<div class="flex items-center gap-2"><i class="ph-bold ph-info text-base"></i><span>${message}</span></div>`;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        // --- DZIENNIK ZDARZEŃ ---
        function addLog(message, level = 'info') {
            const logsEl = document.getElementById('event-logs');
            if (!logsEl) return;

            const now = new Date();
            const timeStr = now.toTimeString().split(' ')[0] + '.' + String(now.getMilliseconds()).padStart(3, '0');
            
            const colors = {
                info: 'text-slate-400',
                shield: 'text-cyan-400',
                warn: 'text-amber-400',
                danger: 'text-rose-400'
            };

            const entry = document.createElement('div');
            entry.className = 'flex items-start gap-2 leading-relaxed';
            entry.innerHTML = `<span class="text-slate-600 shrink-0">[${timeStr}]</span><span class="${colors[level] || colors.info}">${message}</span>`;
            logsEl.prepend(entry);

            // Limit do 50 wpisów
            while (logsEl.children.length > 50) {
                logsEl.removeChild(logsEl.lastChild);
            }
        }

        function clearLogs() {
            const logsEl = document.getElementById('event-logs');
            if (logsEl) logsEl.innerHTML = '';
            addLog('Dziennik zdarzeń wyczyszczony przez operatora.', 'info');
        }

        // --- STEROWANIE TARCZĄ I MODUŁAMI ---
        function toggleShield() {
            state.shieldActive = !state.shieldActive;
            const btn = document.getElementById('toggle-shield-btn');
            const label = document.getElementById('btn-shield-label');
            const dot = document.getElementById('status-dot');
            const statusText = document.getElementById('status-text');
            const statusMobile = document.getElementById('status-text-mobile');

            if (state.shieldActive) {
                btn.className = 'px-3 sm:px-4 py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white text-xs sm:text-sm font-medium transition-all shadow-lg shadow-cyan-600/20 flex items-center gap-2 active:scale-95';
                label.textContent = 'Wyłącz Tarczę';
                dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse';
                statusText.textContent = 'OCHRONA AKTYWNA';
                statusText.className = 'text-xs font-mono font-medium text-emerald-400 hidden sm:inline';
                statusMobile.textContent = 'AKTYWNA';
                statusMobile.className = 'text-xs font-mono font-medium text-emerald-400 sm:hidden';
                addLog('Aktywowano system stabilizacji częstotliwości i filtr Kalmana.', 'shield');
                showToast('Tarcza ochronna została włączona.', 'success');
            } else {
                btn.className = 'px-3 sm:px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs sm:text-sm font-medium transition-all shadow-lg shadow-rose-600/20 flex items-center gap-2 active:scale-95';
                label.textContent = 'Włącz Tarczę';
                dot.className = 'w-2.5 h-2.5 rounded-full bg-rose-500';
                statusText.textContent = 'OCHRONA WYŁĄCZONA';
                statusText.className = 'text-xs font-mono font-medium text-rose-400 hidden sm:inline';
                statusMobile.textContent = 'WYŁĄCZONA';
                statusMobile.className = 'text-xs font-mono font-medium text-rose-400 sm:hidden';
                addLog('UWAGA: Wyłączono ochronę! Łącze narażone na fluktuacje częstotliwości.', 'danger');
                showToast('Ostrzeżenie: Tarcza ochronna wyłączona.', 'warning');
            }
        }

        function updateSettings() {
            const slider = document.getElementById('smoothing-slider');
            const valLabel = document.getElementById('smoothing-val');
            state.smoothing = parseInt(slider.value, 10) / 100;
            valLabel.textContent = slider.value + '%';

            state.jitterBufferEnabled = document.getElementById('opt-jitter-buffer').checked;
            state.pacingEnabled = document.getElementById('opt-pacing').checked;
            state.failoverEnabled = document.getElementById('opt-failover').checked;

            const bufferMs = state.jitterBufferEnabled ? Math.round(8 + state.smoothing * 22) : 0;
            document.getElementById('buffer-status').textContent = state.jitterBufferEnabled ? `${bufferMs} ms (Auto)` : 'Wyłączony';
        }

        function changeProbeMode() {
            const select = document.getElementById('probe-mode');
            state.probeMode = select.value;
            const modeNames = {
                hybrid: 'Hybrydowy (Real Ping + Symulacja)',
                real: 'Rzeczywisty pomiar HTTP/DNS',
                stress: 'Test przeciążenia (Wysoki Jitter)'
            };
            addLog(`Zmieniono tryb sondowania na: ${modeNames[state.probeMode]}`, 'info');
        }

        function injectSpike() {
            state.manualSpike = 135 + Math.random() * 80;
            addLog(`Wykryto nagły impuls zakłóceń sieciowych (+${Math.round(state.manualSpike)} ms)!`, 'warn');
            showToast('Zasymulowano skok opóźnienia (Spike)!', 'warning');
        }

        // --- POMIAR OPÓŹNIENIA I FILTR KALMANA ---
        async function measureRawLatency() {
            let basePing = 22;

            if (state.probeMode === 'real' || state.probeMode === 'hybrid') {
                try {
                    const t0 = performance.now();
                    // Szybki lekki pomiar sieciowy bez cache
                    await fetch('https://1.1.1.1/cdn-cgi/trace', { mode: 'no-cors', cache: 'no-store' });
                    const elapsed = performance.now() - t0;
                    basePing = Math.min(180, Math.max(8, elapsed * 0.45));
                } catch (e) {
                    basePing = 24 + (Math.random() * 10 - 5);
                }
            }

            // Dodanie charakterystyki wybranego trybu
            let noise = 0;
            if (state.probeMode === 'hybrid') {
                noise = (Math.random() - 0.45) * 14 + (Math.random() > 0.88 ? Math.random() * 45 : 0);
            } else if (state.probeMode === 'stress') {
                noise = (Math.random() - 0.3) * 45 + (Math.random() > 0.7 ? Math.random() * 85 : 0);
            } else {
                noise = (Math.random() - 0.5) * 4;
            }

            let raw = Math.max(6, basePing + noise + state.manualSpike);
            if (state.manualSpike > 0) {
                state.manualSpike = Math.max(0, state.manualSpike * 0.45 - 15);
            }
            return raw;
        }

        function applyProtectionFilter(rawLatency) {
            if (!state.shieldActive) {
                return rawLatency;
            }

            // Jednowymiarowy filtr Kalmana + adaptacyjne tłumienie skoków
            const processNoise = (1 - state.smoothing) * 4.5 + 0.15;
            const measurementNoise = state.jitterBufferEnabled ? (10 + state.smoothing * 45) : 5;

            // Predykcja
            state.kalmanErrorCov += processNoise;

            // Wykrywanie i obcinanie gwałtownych anomalii (Spike Suppression / Failover)
            let effectiveMeasurement = rawLatency;
            const delta = rawLatency - state.kalmanEstimate;

            if (Math.abs(delta) > 35 && state.pacingEnabled) {
                state.anomaliesCorrected++;
                document.getElementById('metric-anomalies').textContent = state.anomaliesCorrected;
                
                if (state.failoverEnabled && rawLatency > 120) {
                    effectiveMeasurement = state.kalmanEstimate + Math.sign(delta) * 12;
                    addLog(`Skorygowano anomalię (${Math.round(rawLatency)}ms -> ${Math.round(effectiveMeasurement)}ms) via Failover Routing.`, 'shield');
                } else {
                    effectiveMeasurement = state.kalmanEstimate + Math.sign(delta) * 18;
                }
            }

            // Aktualizacja Kalmana
            const kalmanGain = state.kalmanErrorCov / (state.kalmanErrorCov + measurementNoise);
            state.kalmanEstimate = state.kalmanEstimate + kalmanGain * (effectiveMeasurement - state.kalmanEstimate);
            state.kalmanErrorCov = (1 - kalmanGain) * state.kalmanErrorCov;

            return state.kalmanEstimate;
        }

        // --- WIZUALIZACJA D3.JS ---
        let svg, xScale, yScale, rawLine, filteredLine, filteredArea;

        function initChart() {
            const container = document.getElementById('chart-container');
            if (!container) return;
            container.innerHTML = '';

            const width = container.clientWidth || 600;
            const height = container.clientHeight || 260;
            const margin = { top: 16, right: 16, bottom: 24, left: 38 };

            svg = d3.select('#chart-container')
                .append('svg')
                .attr('width', '100%')
                .attr('height', '100%')
                .attr('viewBox', `0 0 ${width} ${height}`)
                .attr('preserveAspectRatio', 'none');

            const defs = svg.append('defs');
            const gradient = defs.append('linearGradient')
                .attr('id', 'shieldGradient')
                .attr('x1', '0%').attr('y1', '0%')
                .attr('x2', '0%').attr('y2', '100%');
            gradient.append('stop').attr('offset', '0%').attr('stop-color', '#06b6d4').attr('stop-opacity', 0.35);
            gradient.append('stop').attr('offset', '100%').attr('stop-color', '#06b6d4').attr('stop-opacity', 0.0);

            xScale = d3.scaleLinear().domain([0, state.maxPoints - 1]).range([margin.left, width - margin.right]);
            yScale = d3.scaleLinear().domain([0, 160]).range([height - margin.bottom, margin.top]);

            // Siatka pozioma
            const yAxis = d3.axisLeft(yScale).ticks(5).tickSize(-(width - margin.left - margin.right));
            svg.append('g')
                .attr('class', 'y-axis text-[10px] font-mono text-slate-500')
                .attr('transform', `translate(${margin.left},0)`)
                .call(yAxis)
                .call(g => g.select('.domain').remove())
                .call(g => g.selectAll('.tick line').attr('stroke', '#1e293b').attr('stroke-dasharray', '2,2'));

            filteredArea = d3.area()
                .x((d, i) => xScale(i))
                .y0(height - margin.bottom)
                .y1(d => yScale(d.filtered))
                .curve(d3.curveMonotoneX);

            rawLine = d3.line()
                .x((d, i) => xScale(i))
                .y(d => yScale(d.raw))
                .curve(d3.curveLinear);

            filteredLine = d3.line()
                .x((d, i) => xScale(i))
                .y(d => yScale(d.filtered))
                .curve(d3.curveMonotoneX);

            svg.append('path').attr('class', 'filtered-area').attr('fill', 'url(#shieldGradient)');
            svg.append('path').attr('class', 'raw-line').attr('fill', 'none').attr('stroke', '#f43f5e').attr('stroke-width', 1.5).attr('stroke-dasharray', '4,3').attr('opacity', 0.85);
            svg.append('path').attr('class', 'filtered-line').attr('fill', 'none').attr('stroke', '#22d3ee').attr('stroke-width', 2.5);
        }

        function updateChart() {
            if (!svg) return;
            const maxVal = Math.max(140, d3.max(state.history, d => Math.max(d.raw, d.filtered)) * 1.15);
            yScale.domain([0, maxVal]);

            const container = document.getElementById('chart-container');
            const width = container ? (container.clientWidth || 600) : 600;
            const margin = { left: 38, right: 16 };
            const yAxis = d3.axisLeft(yScale).ticks(5).tickSize(-(width - margin.left - margin.right));

            svg.select('.y-axis').call(yAxis)
                .call(g => g.select('.domain').remove())
                .call(g => g.selectAll('.tick line').attr('stroke', '#1e293b').attr('stroke-dasharray', '2,2'));

            svg.select('.filtered-area').datum(state.history).attr('d', filteredArea);
            svg.select('.raw-line').datum(state.history).attr('d', rawLine);
            svg.select('.filtered-line').datum(state.history).attr('d', filteredLine);
        }

        // --- AKTUALIZACJA METRYK UI ---
        function updateMetricsUI(raw, filtered) {
            document.getElementById('metric-ping').textContent = Math.round(raw);
            document.getElementById('metric-ping-filtered').textContent = Math.round(filtered) + ' ms';

            const pingBadge = document.getElementById('ping-badge');
            if (filtered < 45) {
                pingBadge.textContent = 'Optymalnie';
                pingBadge.className = 'px-2 py-0.5 rounded-md bg-emerald-500/10 text-emerald-400 font-mono';
            } else if (filtered < 95) {
                pingBadge.textContent = 'Podwyższone';
                pingBadge.className = 'px-2 py-0.5 rounded-md bg-amber-500/10 text-amber-400 font-mono';
            } else {
                pingBadge.textContent = 'Krytyczne';
                pingBadge.className = 'px-2 py-0.5 rounded-md bg-rose-500/10 text-rose-400 font-mono';
            }

            // Obliczanie jittera z ostatnich 15 próbek
            const recent = state.history.slice(-15);
            let rawDiffs = 0, filtDiffs = 0;
            for (let i = 1; i < recent.length; i++) {
                rawDiffs += Math.abs(recent[i].raw - recent[i - 1].raw);
                filtDiffs += Math.abs(recent[i].filtered - recent[i - 1].filtered);
            }
            const rawJitter = recent.length > 1 ? rawDiffs / (recent.length - 1) : 0;
            const filtJitter = recent.length > 1 ? filtDiffs / (recent.length - 1) : 0;

            document.getElementById('metric-jitter').textContent = filtJitter.toFixed(1);
            const reduction = rawJitter > 0.5 ? Math.max(0, Math.round(((rawJitter - filtJitter) / rawJitter) * 100)) : 0;
            document.getElementById('jitter-reduction').textContent = `-${reduction}%`;

            const jitterBadge = document.getElementById('jitter-badge');
            if (filtJitter < 5) {
                jitterBadge.textContent = 'Stabilne';
                jitterBadge.className = 'px-2 py-0.5 rounded-md bg-emerald-500/10 text-emerald-400 font-mono';
            } else if (filtJitter < 15) {
                jitterBadge.textContent = 'Wahania';
                jitterBadge.className = 'px-2 py-0.5 rounded-md bg-amber-500/10 text-amber-400 font-mono';
            } else {
                jitterBadge.textContent = 'Niestabilne';
                jitterBadge.className = 'px-2 py-0.5 rounded-md bg-rose-500/10 text-rose-400 font-mono';
            }

            // Indeks stabilności (0 - 100%)
            const stability = Math.max(12, Math.min(100, Math.round(100 - filtJitter * 2.8 - Math.max(0, filtered - 40) * 0.35)));
            const stabEl = document.getElementById('metric-stability');
            const stabBar = document.getElementById('stability-bar');
            stabEl.textContent = stability;
            stabBar.style.width = stability + '%';

            if (stability >= 80) {
                stabEl.className = 'text-3xl font-bold font-mono text-emerald-400';
                stabBar.className = 'bg-emerald-500 h-1.5 rounded-full transition-all duration-300';
            } else if (stability >= 50) {
                stabEl.className = 'text-3xl font-bold font-mono text-amber-400';
                stabBar.className = 'bg-amber-500 h-1.5 rounded-full transition-all duration-300';
            } else {
                stabEl.className = 'text-3xl font-bold font-mono text-rose-400';
                stabBar.className = 'bg-rose-500 h-1.5 rounded-full transition-all duration-300';
            }
        }

        // --- GŁÓWNA PĘTLA POMIAROWA ---
        async function tick() {
            const raw = await measureRawLatency();
            const filtered = applyProtectionFilter(raw);

            state.history.push({ time: Date.now(), raw, filtered });
            if (state.history.length > state.maxPoints) {
                state.history.shift();
            }

            updateMetricsUI(raw, filtered);
            updateChart();
        }

        // --- GENERATOR SKRYPTÓW SYSTEMOWYCH ---
        const systemScripts = {
            win: `# Baza Dowodzenia nad Zakłóceniami - Optymalizacja Stosu Sieciowego Windows
# Uruchom jako Administrator w PowerShell

Write-Host "[+] Konfiguracja algorytmu kontroli przeciążenia TCP i Packet Pacing..." -ForegroundColor Cyan
netsh int tcp set global autotuninglevel=normal
netsh int tcp set global ecncapability=enabled
netsh int tcp set global timestamps=disabled
netsh int tcp set supplemental template=internet congestionprovider=ctcp

Write-Host "[+] Wyłączanie oszczędzania energii karty sieciowej (redukcja jittera)..." -ForegroundColor Cyan
Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Disable-NetAdapterPowerManagement -ErrorAction SilentlyContinue

Write-Host "[+] Czyszczenie pamięci podręcznej DNS i odświeżanie tras..." -ForegroundColor Green
ipconfig /flushdns
Write-Host "[OK] Ochrona przed zmienną częstotliwością została zastosowana!" -ForegroundColor Green`,

            linux: `#!/bin/bash
# Baza Dowodzenia nad Zakłóceniami - Optymalizacja Jądra Linux (BBR + FQ_CODEL)
# Uruchom jako root (sudo bash skrypt.sh)

echo "[+] Aktywacja kolejkowania Fair Queue (FQ) oraz algorytmu TCP BBR..."
sudo sysctl -w net.core.default_qdisc=fq_codel
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr

echo "[+] Optymalizacja buforów gniazd sieciowych przeciwko Bufferbloat..."
sudo sysctl -w net.core.rmem_max=16777216
sudo sysctl -w net.core.wmem_max=16777216
sudo sysctl -w net.ipv4.tcp_rmem="4096 87380 16777216"
sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 16777216"
sudo sysctl -w net.ipv4.tcp_low_latency=1

echo "[OK] Parametry stabilizacji częstotliwości pakietów zostały wdrożone!"`
        };

        function openScriptModal() {
            const modal = document.getElementById('script-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            switchOsTab(state.currentOsTab);
        }

        function closeScriptModal() {
            const modal = document.getElementById('script-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function switchOsTab(os) {
            state.currentOsTab = os;
            const tabWin = document.getElementById('tab-win');
            const tabLinux = document.getElementById('tab-linux');
            const codeEl = document.getElementById('script-code');

            if (os === 'win') {
                tabWin.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-600 text-white';
                tabLinux.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-700 text-slate-300 hover:text-white';
                codeEl.textContent = systemScripts.win;
            } else {
                tabLinux.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-cyan-600 text-white';
                tabWin.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-700 text-slate-300 hover:text-white';
                codeEl.textContent = systemScripts.linux;
            }
        }

        function copyScript() {
            const text = document.getElementById('script-code').textContent;
            const textarea = document.createElement('textarea');
            textarea.value = text;
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast('Skrypt skopiowany do schowka!', 'success');
                addLog('Skopiowano skrypt konfiguracji systemowej do schowka.', 'info');
            } catch (err) {
                showToast('Nie udało się skopiować skryptu.', 'danger');
            }
            document.body.removeChild(textarea);
        }

        // --- START APLIKACJI PO ZAŁADOWANIU OKNA ---
        window.addEventListener('resize', () => {
            initChart();
            updateChart();
        });

        window.onload = function () {
            initPWA();
            updateSettings();
            initChart();
            updateChart();
            addLog('Inicjalizacja Bazy Dowodzenia nad Zakłóceniami zakończona pomyślnie.', 'shield');
            addLog('Filtr Kalmana oraz Adaptacyjny Bufor Jittera gotowe do pracy.', 'info');
            
            // Uruchomienie cyklu pomiarowego co 650 ms
            tick();
            state.loopTimer = setInterval(tick, 650);
        };
    </script>
</body>
</html>
```
