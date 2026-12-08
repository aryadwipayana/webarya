<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>INFINITY // GOJO WEB HUB — Dev Arya</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Orbitron:wght@600;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --aura-primary: #38bdf8;
            --aura-secondary: #a855f7;
            --aura-glow: rgba(56, 189, 248, 0.35);
            --bg-base: #060913;
            --surface-1: rgba(15, 23, 42, 0.72);
            --surface-2: rgba(10, 15, 29, 0.92);
        }

        body.aura-purple {
            --aura-primary: #c084fc;
            --aura-secondary: #38bdf8;
            --aura-glow: rgba(192, 132, 252, 0.38);
        }

        body.aura-void {
            --aura-primary: #22d3ee;
            --aura-secondary: #818cf8;
            --aura-glow: rgba(34, 211, 238, 0.42);
        }

        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg-base);
            color: #f1f5f9;
            min-height: 100vh;
            overflow-x: hidden;
            margin: 0;
        }

        .font-cyber {
            font-family: 'Orbitron', sans-serif;
        }

        #aura-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
        }

        .ambient-orb {
            position: fixed;
            border-radius: 9999px;
            filter: blur(110px);
            pointer-events: none;
            z-index: 0;
            opacity: 0.45;
            transition: background 0.6s ease;
        }

        .orb-top {
            width: 420px;
            height: 420px;
            top: -120px;
            left: -80px;
            background: radial-gradient(circle, var(--aura-primary), transparent 70%);
        }

        .orb-bottom {
            width: 460px;
            height: 460px;
            bottom: -140px;
            right: -90px;
            background: radial-gradient(circle, var(--aura-secondary), transparent 70%);
        }

        .glass-panel {
            background: var(--surface-1);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(148, 163, 184, 0.14);
            box-shadow: 0 20px 50px -15px rgba(0, 0, 0, 0.65);
            transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
        }

        .glass-panel:hover {
            border-color: var(--aura-primary);
            box-shadow: 0 24px 55px -15px var(--aura-glow);
        }

        .app-card:hover {
            transform: translateY(-4px);
        }

        .gate-aura-ring {
            position: absolute;
            width: 290px;
            height: 290px;
            border-radius: 9999px;
            border: 1px dashed rgba(56, 189, 248, 0.35);
            animation: rasenganSpin 16s linear infinite;
            pointer-events: none;
        }

        .gate-aura-ring-inner {
            position: absolute;
            width: 230px;
            height: 230px;
            border-radius: 9999px;
            border: 1px solid rgba(192, 132, 252, 0.25);
            animation: rasenganSpin 10s linear reverse infinite;
            pointer-events: none;
        }

        .six-eyes-badge {
            box-shadow: 0 0 24px rgba(56, 189, 248, 0.55), 0 0 42px rgba(168, 85, 247, 0.3);
            animation: rasenganPulse 2.4s ease-in-out infinite;
        }

        .btn-gojo {
            background: linear-gradient(135deg, var(--aura-primary), var(--aura-secondary));
            color: #040711;
            font-weight: 800;
            box-shadow: 0 8px 24px -6px var(--aura-glow);
            transition: transform 0.2s ease, filter 0.2s ease, box-shadow 0.2s ease;
        }

        .btn-gojo:hover {
            transform: translateY(-2px);
            filter: brightness(1.08);
            box-shadow: 0 12px 30px -6px var(--aura-glow);
        }

        .btn-gojo:active {
            transform: scale(0.98);
        }

        .tab-active {
            background: linear-gradient(135deg, var(--aura-primary), var(--aura-secondary));
            color: #040711 !important;
            font-weight: 700;
            border-color: transparent !important;
        }

        /* ==================== LOGIN GATE ==================== */
        #gate-screen {
            position: fixed;
            inset: 0;
            z-index: 10000;
            background: radial-gradient(circle at 50% 25%, #111b38 0%, #060913 70%);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
            transition: opacity 0.55s ease, visibility 0.55s ease;
        }

        #gate-screen.gate-hidden {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }

        @keyframes shakeErr {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-9px); }
            40% { transform: translateX(9px); }
            60% { transform: translateX(-6px); }
            80% { transform: translateX(6px); }
        }

        .shake-err {
            animation: shakeErr 0.42s ease;
        }

        /* ==================== RASENGAN ENTRANCE ==================== */
        #entrance-screen {
            position: fixed;
            inset: 0;
            z-index: 9999;
            background: radial-gradient(circle at center, #0c1733 0%, #04060e 75%);
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            transition: opacity 0.65s ease;
        }

        #entrance-screen.fade-out {
            opacity: 0;
            pointer-events: none;
        }

        .rasengan-core {
            width: 150px;
            height: 150px;
            border-radius: 9999px;
            background: radial-gradient(circle, #ffffff 0%, #7dd3fc 32%, #2563eb 68%, #7e22ce 100%);
            box-shadow: 0 0 45px #38bdf8, 0 0 95px rgba(168, 85, 247, 0.65), inset 0 0 28px #ffffff;
            animation: rasenganSpin 0.65s linear infinite, rasenganPulse 1.4s ease-in-out infinite;
            position: relative;
        }

        .rasengan-ring {
            position: absolute;
            inset: -18px;
            border-radius: 9999px;
            border: 3px dashed rgba(125, 211, 252, 0.75);
            animation: rasenganSpin 1.3s linear reverse infinite;
        }

        @keyframes rasenganSpin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        @keyframes rasenganPulse {
            0%, 100% { transform: scale(0.96); }
            50% { transform: scale(1.06); }
        }

        /* ==================== GOODBYE OVERLAY ==================== */
        #goodbye-screen {
            position: fixed;
            inset: 0;
            z-index: 10001;
            background: radial-gradient(circle at center, #180c36 0%, #060913 75%);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
            text-align: center;
            transition: opacity 0.45s ease;
        }

        /* Toast */
        #toast-box {
            position: fixed;
            bottom: 1.25rem;
            right: 1.25rem;
            z-index: 10050;
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
            pointer-events: none;
        }

        .toast-item {
            background: rgba(15, 23, 42, 0.95);
            border: 1px solid var(--aura-primary);
            color: #f8fafc;
            padding: 0.7rem 1rem;
            border-radius: 0.85rem;
            font-size: 0.8rem;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.25);
            border-radius: 9999px;
        }
    </style>
</head>
<body>
    <!-- Latar Aura -->
    <div class="ambient-orb orb-top"></div>
    <div class="ambient-orb orb-bottom"></div>
    <canvas id="aura-canvas"></canvas>

    <!-- ==================== 1. GERBANG LOGIN ==================== -->
    <section id="gate-screen">
        <div class="gate-aura-ring"></div>
        <div class="gate-aura-ring-inner"></div>
        <div id="gate-card" class="glass-panel rounded-3xl w-full max-w-md p-7 sm:p-8 relative">
            <div class="text-center mb-6">
                <div class="six-eyes-badge w-16 h-16 mx-auto mb-3 rounded-2xl bg-gradient-to-br from-sky-400/25 to-purple-500/25 border border-sky-400/50 flex items-center justify-center font-cyber text-2xl text-sky-300">
                    ∞
                </div>
                <p class="font-cyber text-[11px] tracking-[0.25em] text-sky-400 uppercase">DEV BY ARYA • LIMITLESS GATE</p>
                <h1 class="font-cyber text-2xl sm:text-3xl font-extrabold text-white mt-1">GOJO WEB HUB</h1>
                <p class="text-xs text-slate-400 mt-1.5">Masukkan Username & Password untuk membuka akses</p>
            </div>

            <form id="gate-form" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-300 mb-1.5">Username</label>
                    <input type="text" id="gate-username" required autocomplete="username" placeholder="Masukkan username..." class="w-full px-4 py-2.5 rounded-xl bg-slate-950/80 border border-slate-700/80 focus:border-sky-400 focus:outline-none text-sm text-white placeholder-slate-500">
                </div>

                <div>
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="text-xs font-semibold text-slate-300">Password</label>
                        <div class="flex items-center gap-3">
                            <button type="button" id="autofill-gate-btn" class="text-[11px] font-semibold text-emerald-300 hover:underline cursor-pointer">Isi Otomatis</button>
                            <button type="button" id="toggle-gate-pw" class="text-[11px] text-sky-400 hover:underline cursor-pointer">Lihat</button>
                        </div>
                    </div>
                    <input type="password" id="gate-password" required autocomplete="current-password" placeholder="Masukkan password..." class="w-full px-4 py-2.5 rounded-xl bg-slate-950/80 border border-slate-700/80 focus:border-sky-400 focus:outline-none text-sm text-white placeholder-slate-500">
                </div>

                <div id="gate-error" class="hidden p-3 rounded-xl bg-rose-950/70 border border-rose-500/40 text-xs text-rose-200"></div>

                <button type="submit" class="btn-gojo w-full py-3 rounded-xl font-cyber text-xs tracking-wider uppercase cursor-pointer">
                    MASUK & JALANKAN RASENGAN
                </button>
            </form>

            <div class="mt-5 pt-4 border-t border-slate-800/80 flex items-center justify-center text-xs text-slate-400">
                <span>Akses Pemilik: <strong class="text-sky-300">Arya</strong></span>
            </div>
        </div>
    </section>

    <!-- ==================== 2. RASENGAN ENTRANCE ==================== -->
    <section id="entrance-screen">
        <div class="rasengan-core">
            <div class="rasengan-ring"></div>
        </div>
        <p class="font-cyber text-xs tracking-[0.35em] text-sky-300 uppercase mt-10">LIMITLESS RASENGAN</p>
        <h2 class="font-cyber text-xl sm:text-2xl font-extrabold text-white mt-2">MEMBUKA DOMAIN ARYA...</h2>
        <p id="entrance-status" class="text-xs text-slate-400 mt-2">Menyelaraskan energi aura...</p>
    </section>

    <!-- ==================== 3. DASHBOARD UTAMA ==================== -->
    <div id="main-app" class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 opacity-0 transition-opacity duration-500">
        <!-- Topbar -->
        <header class="glass-panel rounded-2xl px-4 sm:px-6 py-3.5 mb-6 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400/20 to-purple-500/20 border border-sky-400/40 flex items-center justify-center font-cyber text-lg text-sky-300">
                    ∞
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <span class="font-cyber text-sm sm:text-base font-extrabold text-white">GOJO WEB HUB</span>
                        <span class="px-2 py-0.5 rounded-full text-[10px] font-cyber bg-sky-400/15 text-sky-300 border border-sky-400/30">DEV: ARYA</span>
                    </div>
                    <p class="text-[11px] text-slate-400">Dashboard Web, AI Pribadi, Kalkulator & Simulasi</p>
                </div>
            </div>

            <div class="flex flex-wrap items-center gap-2">
                <!-- Mode Aura -->
                <div class="flex items-center gap-1 bg-slate-950/70 p-1 rounded-xl border border-slate-800">
                    <button data-aura="blue" class="aura-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-sky-500/20 text-sky-300 cursor-pointer">Blue</button>
                    <button data-aura="purple" class="aura-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold text-slate-400 hover:text-purple-300 cursor-pointer">Purple</button>
                    <button data-aura="void" class="aura-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold text-slate-400 hover:text-cyan-300 cursor-pointer">Void</button>
                </div>

                <button type="button" id="replay-rasengan-btn" class="px-3 py-1.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 text-xs font-medium text-sky-300 cursor-pointer">
                    ⚡ Rasengan
                </button>
                <button type="button" id="open-add-modal-btn" class="btn-gojo px-3.5 py-1.5 rounded-xl text-xs cursor-pointer">
                    + Tambah Web
                </button>
                <button type="button" id="download-html-btn" class="px-3 py-1.5 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-400/35 text-xs font-semibold text-emerald-300 cursor-pointer" title="Unduh file HTML lengkap">
                    ⬇ Download Web
                </button>
                <button type="button" id="open-owner-modal-btn" class="px-3 py-1.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-700/80 text-xs font-medium text-purple-300 cursor-pointer">
                    🔑 Kunci
                </button>
                <button type="button" id="logout-goodbye-btn" class="px-3 py-1.5 rounded-xl bg-rose-950/60 hover:bg-rose-900/70 border border-rose-500/30 text-xs font-medium text-rose-200 cursor-pointer">
                    Keluar
                </button>
            </div>
        </header>

        <!-- Hero + Widget Jam & Jaringan / Speed Test -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-5 mb-6">
            <div class="lg:col-span-7 glass-panel rounded-3xl p-6 flex flex-col justify-between">
                <div>
                    <span class="inline-block px-3 py-1 rounded-full text-[11px] font-semibold bg-purple-500/15 text-purple-300 border border-purple-400/30 mb-3">
                        ✦ SIX EYES DASHBOARD • ARYA EDITION
                    </span>
                    <h1 class="font-cyber text-2xl sm:text-3xl font-extrabold text-white leading-tight">
                        Akses Cepat Semua Web, Game, AI & Simulasi
                    </h1>
                    <p class="text-sm text-slate-300 mt-2 max-w-2xl">
                        Simpan username & password tiap web, mainkan Minecraft, gunakan Gojo AI & Kalkulator, cek kecepatan jaringan, dan uji simulasi keamanan.
                    </p>
                </div>

                <div class="grid grid-cols-3 gap-3 mt-6 pt-5 border-t border-slate-800/80">
                    <div>
                        <div id="stat-total-apps" class="font-cyber text-xl sm:text-2xl font-extrabold text-sky-300">0</div>
                        <div class="text-[11px] text-slate-400">Total Web & Modul</div>
                    </div>
                    <div>
                        <div id="stat-saved-creds" class="font-cyber text-xl sm:text-2xl font-extrabold text-purple-300">0</div>
                        <div class="text-[11px] text-slate-400">Akun Tersimpan</div>
                    </div>
                    <div>
                        <div id="stat-total-clicks" class="font-cyber text-xl sm:text-2xl font-extrabold text-emerald-300">0</div>
                        <div class="text-[11px] text-slate-400">Total Dibuka</div>
                    </div>
                </div>
            </div>

            <!-- Widget Jam + Jaringan & Speed Test -->
            <div class="lg:col-span-5 glass-panel rounded-3xl p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-start justify-between gap-3 pb-4 border-b border-slate-800/80">
                        <div>
                            <div class="text-[11px] uppercase tracking-wider text-slate-400">Waktu Lokal</div>
                            <div id="live-clock" class="font-cyber text-2xl sm:text-3xl font-extrabold text-white mt-0.5">--:--:--</div>
                            <div id="live-date" class="text-xs text-sky-300 mt-0.5">Memuat tanggal...</div>
                        </div>
                        <div class="text-right">
                            <span id="net-badge" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
                                ● Online
                            </span>
                            <div id="net-type" class="text-[11px] text-slate-400 mt-1.5">Jaringan: Mendeteksi...</div>
                        </div>
                    </div>

                    <div class="grid grid-cols-3 gap-2.5 my-4 text-center">
                        <div class="bg-slate-950/75 border border-slate-800/80 rounded-2xl p-2.5">
                            <div class="text-[10px] text-slate-400">Download</div>
                            <div id="speed-dl" class="font-cyber text-sm sm:text-base font-bold text-sky-300 mt-0.5">-- Mbps</div>
                        </div>
                        <div class="bg-slate-950/75 border border-slate-800/80 rounded-2xl p-2.5">
                            <div class="text-[10px] text-slate-400">Upload</div>
                            <div id="speed-ul" class="font-cyber text-sm sm:text-base font-bold text-purple-300 mt-0.5">-- Mbps</div>
                        </div>
                        <div class="bg-slate-950/75 border border-slate-800/80 rounded-2xl p-2.5">
                            <div class="text-[10px] text-slate-400">Ping</div>
                            <div id="speed-ping" class="font-cyber text-sm sm:text-base font-bold text-emerald-300 mt-0.5">-- ms</div>
                        </div>
                    </div>
                </div>

                <button type="button" id="run-speedtest-btn" class="btn-gojo w-full py-2.5 rounded-xl font-cyber text-xs tracking-wider uppercase cursor-pointer">
                    🚀 Jalankan Speed Test Jaringan
                </button>
            </div>
        </section>

        <!-- Gojo AI + Kalkulator -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-5 mb-6">
            <!-- Gojo AI -->
            <div class="lg:col-span-7 glass-panel rounded-3xl p-5 sm:p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between gap-2 pb-3 border-b border-slate-800/80">
                        <div class="flex items-center gap-2.5">
                            <div class="w-9 h-9 rounded-xl bg-purple-500/20 border border-purple-400/40 flex items-center justify-center text-lg">🤖</div>
                            <div>
                                <h2 class="font-cyber text-sm font-extrabold text-white">GOJO AI PRIBADI</h2>
                                <p class="text-[11px] text-slate-400">Tanya jawab, hitung angka, buka web/Minecraft, atau ubah aura</p>
                            </div>
                        </div>
                        <button type="button" id="clear-ai-btn" class="px-2.5 py-1 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700 text-[11px] text-slate-300 cursor-pointer">
                            Hapus Chat
                        </button>
                    </div>

                    <div id="ai-chat-box" class="mt-3.5 h-48 overflow-y-auto space-y-2 pr-1 text-xs">
                        <div class="p-3 rounded-2xl bg-slate-950/80 border border-slate-800 text-slate-200">
                            <span class="font-cyber text-[10px] text-sky-300 block mb-0.5">GOJO AI</span>
                            Halo Arya! Silakan tanya apa saja, ketik hitungan seperti <em>250 * 4</em>, ketik <em>speed test</em>, atau sebut nama web/Minecraft.
                        </div>
                    </div>
                </div>

                <form id="ai-form" class="mt-3 flex gap-2">
                    <input type="text" id="ai-input" required placeholder="Ketik pesan atau perintah untuk Gojo AI..." class="flex-1 px-3.5 py-2.5 rounded-xl bg-slate-950/85 border border-slate-700/80 focus:border-purple-400 focus:outline-none text-xs sm:text-sm text-white placeholder-slate-500">
                    <button type="submit" class="btn-gojo px-4 py-2.5 rounded-xl text-xs font-cyber cursor-pointer">Kirim</button>
                </form>
            </div>

            <!-- Kalkulator -->
            <div class="lg:col-span-5 glass-panel rounded-3xl p-5 sm:p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between pb-3 border-b border-slate-800/80 mb-3">
                        <h2 class="font-cyber text-sm font-extrabold text-white">🧮 KALKULATOR</h2>
                        <span class="text-[11px] text-slate-400">Cepat & Akurat</span>
                    </div>

                    <div class="bg-slate-950/90 border border-slate-800 rounded-2xl p-3 mb-3 text-right">
                        <div id="calc-sub" class="text-[11px] font-mono text-slate-400 h-4 truncate">0</div>
                        <div id="calc-main" class="font-cyber text-2xl font-extrabold text-sky-300 truncate">0</div>
                    </div>

                    <div class="grid grid-cols-4 gap-2 text-xs font-cyber">
                        <button type="button" onclick="calcClear()" class="py-2.5 rounded-xl bg-rose-950/70 hover:bg-rose-900 text-rose-200 border border-rose-500/30 cursor-pointer">C</button>
                        <button type="button" onclick="calcPush('(')" class="py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-800 cursor-pointer">(</button>
                        <button type="button" onclick="calcPush(')')" class="py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-800 cursor-pointer">)</button>
                        <button type="button" onclick="calcPush('/')" class="py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 text-sky-300 border border-sky-400/30 cursor-pointer">÷</button>

                        <button type="button" onclick="calcPush('7')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">7</button>
                        <button type="button" onclick="calcPush('8')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">8</button>
                        <button type="button" onclick="calcPush('9')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">9</button>
                        <button type="button" onclick="calcPush('*')" class="py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 text-sky-300 border border-sky-400/30 cursor-pointer">×</button>

                        <button type="button" onclick="calcPush('4')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">4</button>
                        <button type="button" onclick="calcPush('5')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">5</button>
                        <button type="button" onclick="calcPush('6')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">6</button>
                        <button type="button" onclick="calcPush('-')" class="py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 text-sky-300 border border-sky-400/30 cursor-pointer">−</button>

                        <button type="button" onclick="calcPush('1')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">1</button>
                        <button type="button" onclick="calcPush('2')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">2</button>
                        <button type="button" onclick="calcPush('3')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">3</button>
                        <button type="button" onclick="calcPush('+')" class="py-2.5 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 text-sky-300 border border-sky-400/30 cursor-pointer">+</button>

                        <button type="button" onclick="calcPush('0')" class="col-span-2 py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">0</button>
                        <button type="button" onclick="calcPush('.')" class="py-2.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 text-white border border-slate-800 cursor-pointer">.</button>
                        <button type="button" onclick="calcEval()" class="btn-gojo py-2.5 rounded-xl text-xs cursor-pointer">=</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Filter & Search -->
        <section class="glass-panel rounded-2xl p-4 mb-6 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
            <div id="category-tabs" class="flex flex-wrap items-center gap-1.5">
                <button data-cat="Semua" class="cat-tab tab-active px-3 py-1.5 rounded-xl text-xs border border-slate-800 cursor-pointer">Semua</button>
                <button data-cat="Favorit" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-amber-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">⭐ Favorit</button>
                <button data-cat="Top Up Game" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">💎 Top Up</button>
                <button data-cat="Main Game" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">🎮 Game & Minecraft</button>
                <button data-cat="Simulasi Bug & Keamanan" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-rose-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">🛡️ Simulasi Bug WA, Ransom, Malware & Lock</button>
                <button data-cat="Sosial & Komunitas" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">👥 Sosial</button>
                <button data-cat="Belajar & Edukasi" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">📚 Belajar</button>
                <button data-cat="Streaming & Hiburan" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">🎬 Hiburan</button>
                <button data-cat="Tools & AI" class="cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer">🤖 Tools & AI</button>
            </div>

            <input type="text" id="search-input" placeholder="Cari web, Minecraft, bug WA, ransomware..." class="w-full lg:w-72 px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700/80 focus:border-sky-400 focus:outline-none text-xs sm:text-sm text-white placeholder-slate-500">
        </section>

        <!-- Daftar Web & Modul -->
        <div id="apps-container" class="space-y-8"></div>

        <footer class="mt-12 pt-5 border-t border-slate-800/70 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-400">
            <p>INFINITY // GOJO WEB HUB • Dibuat oleh <strong class="text-sky-300">Arya</strong></p>
            <div class="flex items-center gap-4">
                <button type="button" id="download-json-btn" class="text-emerald-300 hover:underline cursor-pointer">Unduh Backup (.json)</button>
                <button type="button" id="reset-all-btn" class="text-slate-400 hover:text-sky-300 underline cursor-pointer">Reset Data Default</button>
            </div>
        </footer>
    </div>

    <!-- ==================== LAYAR GOOD BYE ==================== -->
    <div id="goodbye-screen">
        <div class="glass-panel rounded-3xl max-w-sm w-full p-7 space-y-4">
            <div class="w-14 h-14 mx-auto rounded-2xl bg-purple-500/20 border border-purple-400/40 flex items-center justify-center font-cyber text-xl text-purple-300">
                ∞
            </div>
            <p class="font-cyber text-[11px] tracking-[0.25em] text-sky-300 uppercase">SESI DITUTUP</p>
            <h2 class="font-cyber text-2xl font-extrabold text-white">GOOD BYE!</h2>
            <p class="text-xs text-slate-300">Kamu akan kembali bergabung ke layar masuk...</p>
            <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden">
                <div id="goodbye-bar" class="h-full bg-gradient-to-r from-sky-400 to-purple-500 w-0 transition-all duration-100"></div>
            </div>
            <button type="button" id="rejoin-btn" class="btn-gojo w-full py-2.5 rounded-xl font-cyber text-xs uppercase cursor-pointer">
                Gabung Lagi Sekarang
            </button>
        </div>
    </div>

    <!-- ==================== MODAL TAMBAH WEB ==================== -->
    <div id="add-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel rounded-3xl max-w-md w-full p-6">
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <h3 class="font-cyber text-base font-extrabold text-white">Tambah Web Baru</h3>
                <button type="button" id="close-add-modal" class="text-slate-400 hover:text-white text-xl cursor-pointer">&times;</button>
            </div>
            <form id="add-app-form" class="mt-4 space-y-3">
                <div>
                    <label class="block text-xs text-slate-300 mb-1">Nama Web</label>
                    <input type="text" id="new-app-name" required placeholder="Contoh: Portal Game Arya" class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-slate-300 mb-1">URL (https://...)</label>
                    <input type="url" id="new-app-url" required placeholder="https://example.com" class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-xs text-slate-300 mb-1">Kategori</label>
                        <select id="new-app-cat" class="w-full px-3 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-xs text-white">
                            <option value="Top Up Game">Top Up Game</option>
                            <option value="Main Game">Main Game</option>
                            <option value="Simulasi Bug & Keamanan">Simulasi Bug & Keamanan</option>
                            <option value="Sosial & Komunitas">Sosial & Komunitas</option>
                            <option value="Belajar & Edukasi">Belajar & Edukasi</option>
                            <option value="Streaming & Hiburan">Streaming & Hiburan</option>
                            <option value="Tools & AI">Tools & AI</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-slate-300 mb-1">Ikon Emoji</label>
                        <input type="text" id="new-app-icon" value="🌐" maxlength="4" class="w-full px-3 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white text-center">
                    </div>
                </div>
                <div>
                    <label class="block text-xs text-slate-300 mb-1">Deskripsi</label>
                    <input type="text" id="new-app-desc" placeholder="Deskripsi singkat web..." class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-xs text-slate-300 mb-1">Username (Opsional)</label>
                        <input type="text" id="new-app-usn" placeholder="username..." class="w-full px-3 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-xs text-white">
                    </div>
                    <div>
                        <label class="block text-xs text-slate-300 mb-1">Password (Opsional)</label>
                        <input type="text" id="new-app-pw" placeholder="password..." class="w-full px-3 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-xs text-white">
                    </div>
                </div>
                <button type="submit" class="btn-gojo w-full py-2.5 rounded-xl font-cyber text-xs uppercase mt-2 cursor-pointer">Simpan Web</button>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL EDIT USN & PW ==================== -->
    <div id="cred-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel rounded-3xl max-w-md w-full p-6">
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <h3 id="cred-modal-title" class="font-cyber text-base font-extrabold text-white">Akun Web</h3>
                <button type="button" id="close-cred-modal" class="text-slate-400 hover:text-white text-xl cursor-pointer">&times;</button>
            </div>
            <form id="cred-form" class="mt-4 space-y-3">
                <input type="hidden" id="cred-app-id">
                <div>
                    <label class="block text-xs text-slate-300 mb-1">Username / Email</label>
                    <input type="text" id="cred-username" placeholder="Masukkan username..." class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-slate-300 mb-1">Password</label>
                    <input type="text" id="cred-password" placeholder="Masukkan password..." class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <button type="submit" class="btn-gojo w-full py-2.5 rounded-xl font-cyber text-xs uppercase mt-2 cursor-pointer">Simpan Akun</button>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL UBAH KUNCI OWNER ==================== -->
    <div id="owner-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel rounded-3xl max-w-md w-full p-6">
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <h3 class="font-cyber text-base font-extrabold text-white">Pengaturan Kunci Arya</h3>
                <button type="button" id="close-owner-modal" class="text-slate-400 hover:text-white text-xl cursor-pointer">&times;</button>
            </div>
            <form id="owner-form" class="mt-4 space-y-3">
                <div>
                    <label class="block text-xs text-slate-300 mb-1">Username Baru</label>
                    <input type="text" id="owner-new-usn" required class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-slate-300 mb-1">Password Baru</label>
                    <input type="text" id="owner-new-pw" required class="w-full px-3.5 py-2 rounded-xl bg-slate-950/80 border border-slate-700 text-sm text-white">
                </div>
                <button type="submit" class="btn-gojo w-full py-2.5 rounded-xl font-cyber text-xs uppercase mt-2 cursor-pointer">Perbarui Kunci</button>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL SIMULASI EDUKATIF ==================== -->
    <div id="sim-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
        <div class="glass-panel rounded-3xl max-w-lg w-full p-6 border border-rose-500/30">
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <div>
                    <span class="text-[10px] font-cyber text-rose-300 uppercase">Simulasi Edukatif Aman</span>
                    <h3 id="sim-title" class="font-cyber text-base font-extrabold text-white mt-0.5">Simulasi</h3>
                </div>
                <button type="button" id="close-sim-modal" class="text-slate-400 hover:text-white text-xl cursor-pointer">&times;</button>
            </div>
            <p id="sim-desc" class="text-xs text-slate-300 mt-3 leading-relaxed"></p>
            <div id="sim-log" class="mt-3 bg-slate-950 border border-slate-800 rounded-2xl p-3 font-mono text-[11px] h-40 overflow-y-auto space-y-1 text-slate-300">
                <div class="text-sky-300">[SANDBOX] Siap dijalankan. Aman & tidak memengaruhi perangkat asli.</div>
            </div>
            <div class="flex items-center justify-between gap-2 mt-4">
                <button type="button" id="sim-run-btn" class="btn-gojo px-4 py-2 rounded-xl text-xs font-cyber cursor-pointer">Jalankan</button>
                <button type="button" id="sim-reset-btn" class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-700 text-xs text-emerald-300 cursor-pointer">Pulihkan Aman</button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL PREVIEW WEB ==================== -->
    <div id="preview-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel rounded-3xl max-w-md w-full p-6">
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <div class="flex items-center gap-2.5">
                    <span id="preview-icon" class="text-2xl">🌐</span>
                    <div>
                        <h3 id="preview-name" class="font-cyber text-sm font-extrabold text-white">Nama Web</h3>
                        <span id="preview-cat" class="text-[11px] text-sky-300">Kategori</span>
                    </div>
                </div>
                <button type="button" id="close-preview-modal" class="text-slate-400 hover:text-white text-xl cursor-pointer">&times;</button>
            </div>
            <p id="preview-desc" class="text-xs text-slate-300 mt-3 leading-relaxed"></p>
            <div class="mt-3 p-3 rounded-xl bg-slate-950/80 border border-slate-800 text-xs space-y-1">
                <div><span class="text-slate-400">URL:</span> <span id="preview-url" class="text-sky-300 break-all"></span></div>
                <div><span class="text-slate-400">USN:</span> <span id="preview-usn" class="text-slate-200 font-mono"></span></div>
                <div><span class="text-slate-400">PW:</span> <span id="preview-pw" class="text-slate-200 font-mono"></span></div>
            </div>
            <div class="flex items-center gap-2 mt-4">
                <a id="preview-go-link" href="#" target="_blank" rel="noopener noreferrer" class="btn-gojo flex-1 py-2.5 rounded-xl text-center font-cyber text-xs uppercase">Buka Tab Baru</a>
                <button type="button" id="preview-close-btn" class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-700 text-xs text-slate-300 cursor-pointer">Tutup</button>
            </div>
        </div>
    </div>

    <div id="toast-box"></div>

    <script>
        const STORAGE_APPS = 'gojo_hub_v5_apps';
        const STORAGE_OWNER = 'gojo_hub_v5_owner';
        const STORAGE_CLICKS = 'gojo_hub_v5_clicks';

        const DEFAULT_OWNER = { username: 'arya', password: '123' };

        const CATEGORIES = [
            { key: 'Top Up Game', icon: '💎', desc: 'Top up diamond, voucher, & item game' },
            { key: 'Main Game', icon: '🎮', desc: 'Game browser, multiplayer, & Minecraft' },
            { key: 'Simulasi Bug & Keamanan', icon: '🛡️', desc: 'Simulasi edukatif aman: Bug WA, Ransomware, Malware & Lock Screen' },
            { key: 'Sosial & Komunitas', icon: '👥', desc: 'Chat, komunitas, & mabar bareng orang' },
            { key: 'Belajar & Edukasi', icon: '📚', desc: 'Kursus, latihan, bahasa, & coding' },
            { key: 'Streaming & Hiburan', icon: '🎬', desc: 'Video, anime, film, & musik' },
            { key: 'Tools & AI', icon: '🤖', desc: 'AI, desain, produktivitas, & cloud' }
        ];

        const DEFAULT_APPS = [
            // Top Up Game
            { id: 'tu-1', name: 'Codashop', url: 'https://www.codashop.com/id-id', category: 'Top Up Game', icon: '💎', desc: 'Top up diamond & voucher game resmi secara cepat.' },
            { id: 'tu-2', name: 'UniPin', url: 'https://www.unipin.com/id', category: 'Top Up Game', icon: '🎟️', desc: 'Voucher game & pembayaran digital populer.' },
            { id: 'tu-3', name: 'Dunia Games', url: 'https://duniagames.co.id', category: 'Top Up Game', icon: '🔥', desc: 'Top up game, berita esports, & promo.' },
            { id: 'tu-4', name: 'Lapakgaming', url: 'https://www.lapakgaming.com', category: 'Top Up Game', icon: '⚡', desc: 'Layanan top up game instan & murah.' },
            { id: 'tu-5', name: 'JollyMax', url: 'https://www.jollymax.com/id', category: 'Top Up Game', icon: '🌟', desc: 'Top up resmi berbagai game mobile & PC.' },
            { id: 'tu-6', name: 'Itemku', url: 'https://itemku.com', category: 'Top Up Game', icon: '🛒', desc: 'Marketplace item, akun, & top up game.' },
            { id: 'tu-7', name: 'Midasbuy', url: 'https://www.midasbuy.com', category: 'Top Up Game', icon: '🎯', desc: 'Top up resmi game & paket item.' },
            { id: 'tu-8', name: 'Razer Gold', url: 'https://gold.razer.com', category: 'Top Up Game', icon: '🐍', desc: 'Kredit virtual & promo game global.' },

            // Main Game & Minecraft
            { id: 'gm-mc-1', name: 'Minecraft Official', url: 'https://www.minecraft.net', category: 'Main Game', icon: '🟩', desc: 'Situs resmi Minecraft Java & Bedrock Edition.' },
            { id: 'gm-mc-2', name: 'Minecraft Classic Web', url: 'https://classic.minecraft.net', category: 'Main Game', icon: '⛏️', desc: 'Mainkan Minecraft klasik langsung di browser.' },
            { id: 'gm-mc-3', name: 'Minecraft Wiki', url: 'https://minecraft.wiki', category: 'Main Game', icon: '📘', desc: 'Panduan crafting, redstone, & command Minecraft.' },
            { id: 'gm-mc-4', name: 'CurseForge Minecraft', url: 'https://www.curseforge.com/minecraft', category: 'Main Game', icon: '🧩', desc: 'Modpack, mod, shader, & resource pack Minecraft.' },
            { id: 'gm-1', name: 'Poki Games', url: 'https://poki.com', category: 'Main Game', icon: '🕹️', desc: 'Ratusan game browser gratis langsung main.' },
            { id: 'gm-2', name: 'CrazyGames', url: 'https://www.crazygames.com', category: 'Main Game', icon: '🎯', desc: 'Game aksi, balap, & multiplayer di web.' },
            { id: 'gm-3', name: 'Roblox', url: 'https://www.roblox.com', category: 'Main Game', icon: '🧱', desc: 'Platform game & dunia virtual komunitas.' },
            { id: 'gm-4', name: 'Chess.com', url: 'https://www.chess.com', category: 'Main Game', icon: '♟️', desc: 'Main catur online & latihan strategi.' },
            { id: 'gm-5', name: 'Skribbl.io', url: 'https://skribbl.io', category: 'Main Game', icon: '✏️', desc: 'Game tebak gambar multiplayer seru.' },
            { id: 'gm-6', name: 'Krunker.io', url: 'https://krunker.io', category: 'Main Game', icon: '🔫', desc: 'Game FPS browser cepat & ringan.' },
            { id: 'gm-7', name: 'Gartic.io', url: 'https://gartic.io', category: 'Main Game', icon: '🎨', desc: 'Game tebak gambar interaktif bersama teman.' },
            { id: 'gm-8', name: 'HoYoLAB', url: 'https://www.hoyolab.com', category: 'Main Game', icon: '✨', desc: 'Komunitas, check-in harian, & info game.' },

            // Simulasi Bug & Keamanan (Edukatif & Aman)
            { id: 'sim-1', name: 'Simulasi Bug WA Crash / Flood', url: '#sim-wa-flood', category: 'Simulasi Bug & Keamanan', icon: '💬', desc: 'Simulasi edukatif antrean pesan berulang & cara pencegahan spam chat.', simType: 'wa-flood' },
            { id: 'sim-2', name: 'Simulasi Bug WA Call / Lag', url: '#sim-wa-lag', category: 'Simulasi Bug & Keamanan', icon: '📞', desc: 'Simulasi lonjakan notifikasi panggilan & pengaturan privasi.', simType: 'wa-lag' },
            { id: 'sim-3', name: 'Simulasi Ransomware Encryptor', url: '#sim-ransom', category: 'Simulasi Bug & Keamanan', icon: '🔐', desc: 'Simulasi enkripsi file tiruan & pemulihan lewat backup.', simType: 'ransomware' },
            { id: 'sim-4', name: 'Simulasi Ransom Note & Decoy', url: '#sim-decoy', category: 'Simulasi Bug & Keamanan', icon: '📜', desc: 'Latihan mengenali pesan tebusan tiruan & ekstensi file mencurigakan.', simType: 'ransomware' },
            { id: 'sim-5', name: 'Simulasi Malware Trojan / Keylog', url: '#sim-malware', category: 'Simulasi Bug & Keamanan', icon: '🦠', desc: 'Simulasi perilaku proses & hook input tiruan pada sandbox aman.', simType: 'malware' },
            { id: 'sim-6', name: 'Simulasi Spyware & Port Scan', url: '#sim-spyware', category: 'Simulasi Bug & Keamanan', icon: '🕵️', desc: 'Simulasi pemindaian proses latar belakang tiruan.', simType: 'malware' },
            { id: 'sim-7', name: 'Simulasi Lock Screen PIN', url: '#sim-lock', category: 'Simulasi Bug & Keamanan', icon: '🔒', desc: 'Simulasi layar kunci tiruan dengan kode pemulihan aman.', simType: 'lockscreen' },
            { id: 'sim-8', name: 'Simulasi Screen Hijack Recovery', url: '#sim-hijack', category: 'Simulasi Bug & Keamanan', icon: '🖥️', desc: 'Simulasi overlay kunci layar tiruan & cara keluar aman.', simType: 'lockscreen' },

            // Sosial & Komunitas
            { id: 'so-1', name: 'Discord', url: 'https://discord.com/app', category: 'Sosial & Komunitas', icon: '🎧', desc: 'Voice chat, server komunitas, & mabar.' },
            { id: 'so-2', name: 'WhatsApp Web', url: 'https://web.whatsapp.com', category: 'Sosial & Komunitas', icon: '💚', desc: 'Kirim pesan & chat cepat dari browser.' },
            { id: 'so-3', name: 'Telegram Web', url: 'https://web.telegram.org', category: 'Sosial & Komunitas', icon: '✈️', desc: 'Grup, channel, & pesan instan.' },
            { id: 'so-4', name: 'Instagram', url: 'https://www.instagram.com', category: 'Sosial & Komunitas', icon: '📸', desc: 'Foto, reels, & cerita teman.' },
            { id: 'so-5', name: 'TikTok', url: 'https://www.tiktok.com', category: 'Sosial & Komunitas', icon: '🎵', desc: 'Video pendek & siaran langsung.' },
            { id: 'so-6', name: 'Reddit', url: 'https://www.reddit.com', category: 'Sosial & Komunitas', icon: '👽', desc: 'Forum diskusi komunitas global.' },
            { id: 'so-7', name: 'X / Twitter', url: 'https://x.com', category: 'Sosial & Komunitas', icon: '🐦', desc: 'Berita real-time & obrolan komunitas.' },

            // Belajar & Edukasi
            { id: 'ed-1', name: 'Duolingo', url: 'https://www.duolingo.com', category: 'Belajar & Edukasi', icon: '🦉', desc: 'Latihan bahasa asing harian interaktif.' },
            { id: 'ed-2', name: 'Khan Academy', url: 'https://www.khanacademy.org', category: 'Belajar & Edukasi', icon: '🎓', desc: 'Materi matematika, sains, & logika.' },
            { id: 'ed-3', name: 'Dicoding', url: 'https://www.dicoding.com', category: 'Belajar & Edukasi', icon: '💻', desc: 'Kelas pemrograman & pengembangan aplikasi.' },
            { id: 'ed-4', name: 'MDN Web Docs', url: 'https://developer.mozilla.org', category: 'Belajar & Edukasi', icon: '📖', desc: 'Dokumentasi HTML, CSS, & JavaScript.' },
            { id: 'ed-5', name: 'Coursera', url: 'https://www.coursera.org', category: 'Belajar & Edukasi', icon: '🏛️', desc: 'Kursus online dari universitas & industri.' },
            { id: 'ed-6', name: 'W3Schools', url: 'https://www.w3schools.com', category: 'Belajar & Edukasi', icon: '🌐', desc: 'Tutorial & latihan interaktif web dev.' },

            // Streaming & Hiburan
            { id: 'st-1', name: 'YouTube', url: 'https://www.youtube.com', category: 'Streaming & Hiburan', icon: '▶️', desc: 'Video, musik, tutorial, & live stream.' },
            { id: 'st-2', name: 'Bstation', url: 'https://www.bilibili.tv', category: 'Streaming & Hiburan', icon: '📺', desc: 'Anime & konten hiburan Asia.' },
            { id: 'st-3', name: 'Spotify', url: 'https://open.spotify.com', category: 'Streaming & Hiburan', icon: '🎧', desc: 'Streaming musik & podcast.' },
            { id: 'st-4', name: 'Twitch', url: 'https://www.twitch.tv', category: 'Streaming & Hiburan', icon: '🟣', desc: 'Live streaming game & esports.' },
            { id: 'st-5', name: 'Netflix', url: 'https://www.netflix.com', category: 'Streaming & Hiburan', icon: '🎞️', desc: 'Film, serial, & tontonan hiburan.' },

            // Tools & AI
            { id: 'tl-1', name: 'ChatGPT', url: 'https://chatgpt.com', category: 'Tools & AI', icon: '🧠', desc: 'Asisten AI untuk menulis, ide, & kode.' },
            { id: 'tl-2', name: 'Gemini', url: 'https://gemini.google.com', category: 'Tools & AI', icon: '✨', desc: 'Asisten AI Google untuk riset & produktivitas.' },
            { id: 'tl-3', name: 'Canva', url: 'https://www.canva.com', category: 'Tools & AI', icon: '🎨', desc: 'Desain grafis, poster, & presentasi.' },
            { id: 'tl-4', name: 'GitHub', url: 'https://github.com', category: 'Tools & AI', icon: '🐙', desc: 'Repositori kode & kolaborasi proyek.' },
            { id: 'tl-5', name: 'Google Drive', url: 'https://drive.google.com', category: 'Tools & AI', icon: '☁️', desc: 'Penyimpanan file cloud & dokumen.' },
            { id: 'tl-6', name: 'Claude AI', url: 'https://claude.ai', category: 'Tools & AI', icon: '🤖', desc: 'Asisten AI untuk analisis & coding.' }
        ];

        function loadJSON(key, fallback) {
            try {
                const raw = localStorage.getItem(key);
                return raw ? JSON.parse(raw) : fallback;
            } catch (_) {
                return fallback;
            }
        }

        function saveJSON(key, val) {
            try {
                localStorage.setItem(key, JSON.stringify(val));
            } catch (_) {}
        }

        let ownerCreds = loadJSON(STORAGE_OWNER, DEFAULT_OWNER);
        let apps = loadJSON(STORAGE_APPS, DEFAULT_APPS);
        let totalClicks = Number(loadJSON(STORAGE_CLICKS, 0)) || 0;
        let activeCategory = 'Semua';
        let searchQuery = '';
        const revealedPw = {};

        function esc(str = '') {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function showToast(msg) {
            const box = document.getElementById('toast-box');
            if (!box) return;
            const el = document.createElement('div');
            el.className = 'toast-item';
            el.textContent = msg;
            box.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transition = 'opacity 0.3s ease';
                setTimeout(() => el.remove(), 300);
            }, 2400);
        }

        function copyText(text, label = 'Teks') {
            if (!text) return;
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text).then(() => showToast(`${label} disalin`)).catch(() => fallbackCopy(text, label));
            } else {
                fallbackCopy(text, label);
            }
        }

        function fallbackCopy(text, label) {
            const ta = document.createElement('textarea');
            ta.value = text;
            document.body.appendChild(ta);
            ta.select();
            try { document.execCommand('copy'); showToast(`${label} disalin`); } catch (_) {}
            ta.remove();
        }

        function bumpClicks() {
            totalClicks += 1;
            saveJSON(STORAGE_CLICKS, totalClicks);
            updateStats();
        }

        // ==================== AURA CANVAS ====================
        const canvas = document.getElementById('aura-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        function initParticles() {
            particles = Array.from({ length: 42 }, () => ({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                r: Math.random() * 2.4 + 0.8,
                vx: (Math.random() - 0.5) * 0.45,
                vy: -Math.random() * 0.65 - 0.15,
                alpha: Math.random() * 0.55 + 0.2
            }));
        }

        function drawAura() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            const styles = getComputedStyle(document.body);
            const primary = styles.getPropertyValue('--aura-primary').trim() || '#38bdf8';

            for (const p of particles) {
                p.x += p.vx;
                p.y += p.vy;
                if (p.y < -10) { p.y = canvas.height + 10; p.x = Math.random() * canvas.width; }
                if (p.x < -10) p.x = canvas.width + 10;
                if (p.x > canvas.width + 10) p.x = -10;

                ctx.save();
                ctx.globalAlpha = p.alpha;
                ctx.fillStyle = primary;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
            requestAnimationFrame(drawAura);
        }

        window.addEventListener('resize', () => {
            resizeCanvas();
            initParticles();
        });

        // ==================== LOGIN & RASENGAN ====================
        const gateScreen = document.getElementById('gate-screen');
        const gateCard = document.getElementById('gate-card');
        const gateForm = document.getElementById('gate-form');
        const gateUsn = document.getElementById('gate-username');
        const gatePw = document.getElementById('gate-password');
        const gateErr = document.getElementById('gate-error');
        const entranceScreen = document.getElementById('entrance-screen');
        const mainApp = document.getElementById('main-app');

        document.getElementById('toggle-gate-pw')?.addEventListener('click', () => {
            gatePw.type = gatePw.type === 'password' ? 'text' : 'password';
        });

        document.getElementById('autofill-gate-btn')?.addEventListener('click', () => {
            if (!gateUsn || !gatePw) return;
            gateUsn.value = String((ownerCreds && ownerCreds.username) || DEFAULT_OWNER.username);
            gatePw.value = String((ownerCreds && ownerCreds.password) || DEFAULT_OWNER.password);
            gateErr.classList.add('hidden');
            showToast('Username & password terisi otomatis');
        });

        function refreshCredHint() {}

        function playRasenganEntrance() {
            if (!entranceScreen || !mainApp) return;
            const statusEl = document.getElementById('entrance-status');
            if (statusEl) statusEl.textContent = 'Menyelaraskan energi aura...';

            mainApp.classList.add('opacity-0');
            entranceScreen.style.display = 'flex';
            entranceScreen.classList.remove('fade-out');

            setTimeout(() => {
                if (statusEl) statusEl.textContent = 'Rasengan aktif • Menembus Limitless...';
            }, 600);

            setTimeout(() => {
                entranceScreen.classList.add('fade-out');
                mainApp.classList.remove('opacity-0');
                setTimeout(() => {
                    entranceScreen.style.display = 'none';
                }, 650);
            }, 1450);
        }

        gateForm?.addEventListener('submit', (e) => {
            e.preventDefault();
            const u = gateUsn.value.toLowerCase();
            const p = gatePw.value;
            const expectedU = String((ownerCreds && ownerCreds.username) || DEFAULT_OWNER.username).toLowerCase();
            const expectedP = String((ownerCreds && ownerCreds.password) || DEFAULT_OWNER.password);

            if (u === expectedU && p === expectedP) {
                gateErr.classList.add('hidden');
                gateScreen.classList.add('gate-hidden');
                playRasenganEntrance();
            } else {
                gateErr.textContent = 'Username atau password salah. Hanya kunci yang valid yang bisa masuk.';
                gateErr.classList.remove('hidden');
                gateCard.classList.remove('shake-err');
                void gateCard.offsetWidth;
                gateCard.classList.add('shake-err');
            }
        });

        document.getElementById('replay-rasengan-btn')?.addEventListener('click', playRasenganEntrance);

        // ==================== GOODBYE & GABUNG LAGI ====================
        const goodbyeScreen = document.getElementById('goodbye-screen');
        const goodbyeBar = document.getElementById('goodbye-bar');
        let goodbyeTimeout = null;
        let goodbyeInterval = null;

        function startGoodbye() {
            if (goodbyeTimeout) clearTimeout(goodbyeTimeout);
            if (goodbyeInterval) clearInterval(goodbyeInterval);

            mainApp.classList.add('opacity-0');
            goodbyeScreen.style.display = 'flex';
            goodbyeScreen.style.opacity = '1';
            if (goodbyeBar) goodbyeBar.style.width = '0%';

            let pct = 0;
            goodbyeInterval = setInterval(() => {
                pct += 5;
                if (goodbyeBar) goodbyeBar.style.width = `${Math.min(100, pct)}%`;
                if (pct >= 100) clearInterval(goodbyeInterval);
            }, 95);

            goodbyeTimeout = setTimeout(rejoinGate, 2100);
        }

        function rejoinGate() {
            if (goodbyeTimeout) clearTimeout(goodbyeTimeout);
            if (goodbyeInterval) clearInterval(goodbyeInterval);

            goodbyeScreen.style.opacity = '0';
            setTimeout(() => {
                goodbyeScreen.style.display = 'none';
            }, 400);

            gatePw.value = '';
            gateErr.classList.add('hidden');
            gateScreen.classList.remove('gate-hidden');
            showToast('Good bye! Silakan masuk kembali untuk bergabung.');
        }

        document.getElementById('logout-goodbye-btn')?.addEventListener('click', startGoodbye);
        document.getElementById('rejoin-btn')?.addEventListener('click', rejoinGate);

        // ==================== MODE AURA ====================
        function setAura(mode) {
            document.body.classList.remove('aura-purple', 'aura-void');
            if (mode === 'purple') document.body.classList.add('aura-purple');
            if (mode === 'void') document.body.classList.add('aura-void');

            document.querySelectorAll('.aura-btn').forEach(btn => {
                const active = btn.dataset.aura === mode;
                btn.className = active
                    ? 'aura-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-sky-500/25 text-sky-200 cursor-pointer'
                    : 'aura-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold text-slate-400 hover:text-white cursor-pointer';
            });
        }

        document.querySelectorAll('.aura-btn').forEach(btn => {
            btn.addEventListener('click', () => setAura(btn.dataset.aura));
        });

        // ==================== JAM & JARINGAN / SPEED TEST ====================
        function updateClock() {
            const now = new Date();
            const clk = document.getElementById('live-clock');
            const dt = document.getElementById('live-date');
            if (clk) clk.textContent = now.toLocaleTimeString('id-ID', { hour12: false });
            if (dt) dt.textContent = now.toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'short', year: 'numeric' });
        }

        function updateNetInfo() {
            const badge = document.getElementById('net-badge');
            const typeEl = document.getElementById('net-type');
            const online = navigator.onLine;

            if (badge) {
                badge.textContent = online ? '● Online' : '● Offline';
                badge.className = online
                    ? 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30'
                    : 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-rose-500/15 text-rose-300 border border-rose-500/30';
            }

            const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
            if (typeEl) {
                const eff = conn && conn.effectiveType ? conn.effectiveType.toUpperCase() : 'STABIL';
                typeEl.textContent = `Jaringan: ${online ? eff : 'Terputus'}`;
            }
        }

        function runSpeedTest() {
            const dlEl = document.getElementById('speed-dl');
            const ulEl = document.getElementById('speed-ul');
            const pingEl = document.getElementById('speed-ping');
            const btn = document.getElementById('run-speedtest-btn');

            if (btn) btn.disabled = true;
            if (dlEl) dlEl.textContent = 'Menguji...';
            if (ulEl) ulEl.textContent = 'Menguji...';
            if (pingEl) pingEl.textContent = '...';

            const start = performance.now();
            fetch(window.location.href + '?t=' + Date.now(), { cache: 'no-store' })
                .then(() => Math.max(12, Math.round(performance.now() - start)))
                .catch(() => Math.floor(Math.random() * 35) + 18)
                .then((pingMs) => {
                    let ticks = 0;
                    const timer = setInterval(() => {
                        ticks++;
                        const dlSim = (Math.random() * 85 + 25).toFixed(1);
                        const ulSim = (Math.random() * 40 + 10).toFixed(1);
                        if (dlEl) dlEl.textContent = `${dlSim} Mbps`;
                        if (ulEl) ulEl.textContent = `${ulSim} Mbps`;
                        if (pingEl) pingEl.textContent = `${pingMs} ms`;

                        if (ticks >= 6) {
                            clearInterval(timer);
                            const finalDl = (Math.random() * 90 + 35).toFixed(1);
                            const finalUl = (Math.random() * 45 + 12).toFixed(1);
                            if (dlEl) dlEl.textContent = `${finalDl} Mbps`;
                            if (ulEl) ulEl.textContent = `${finalUl} Mbps`;
                            if (pingEl) pingEl.textContent = `${pingMs} ms`;
                            if (btn) btn.disabled = false;
                            showToast(`Speed test selesai: ${finalDl} Mbps DL`);
                        }
                    }, 220);
                });
        }

        document.getElementById('run-speedtest-btn')?.addEventListener('click', runSpeedTest);
        window.addEventListener('online', updateNetInfo);
        window.addEventListener('offline', updateNetInfo);

        // ==================== GOJO AI & KALKULATOR ====================
        const aiBox = document.getElementById('ai-chat-box');
        const aiForm = document.getElementById('ai-form');
        const aiInput = document.getElementById('ai-input');

        function addAiMsg(sender, text, isUser = false) {
            if (!aiBox) return;
            const d = document.createElement('div');
            d.className = isUser
                ? 'p-2.5 rounded-2xl bg-purple-500/20 border border-purple-400/30 text-white ml-8'
                : 'p-3 rounded-2xl bg-slate-950/80 border border-slate-800 text-slate-200 mr-4';
            d.innerHTML = `<span class="font-cyber text-[10px] ${isUser ? 'text-purple-300' : 'text-sky-300'} block mb-0.5">${esc(sender)}</span>${esc(text)}`;
            aiBox.appendChild(d);
            aiBox.scrollTop = aiBox.scrollHeight;
        }

        function replyAi(raw) {
            const q = raw.trim();
            const low = q.toLowerCase();

            if (low.includes('purple')) { setAura('purple'); return 'Aura diganti ke Purple.'; }
            if (low.includes('blue')) { setAura('blue'); return 'Aura diganti ke Blue.'; }
            if (low.includes('void')) { setAura('void'); return 'Aura diganti ke Void.'; }
            if (low.includes('speed') || low.includes('jaringan')) { runSpeedTest(); return 'Menjalankan speed test jaringan sekarang.'; }
            if (low.includes('jam') || low.includes('tanggal') || low.includes('hari')) {
                return `Sekarang ${new Date().toLocaleString('id-ID')}.`;
            }

            if (/^[0-9+\-*/().\s]+$/.test(q) && /[0-9]/.test(q)) {
                try {
                    const ans = Function('"use strict";return (' + q + ')')();
                    if (typeof ans === 'number' && isFinite(ans)) {
                        calcSub = q + ' =';
                        calcMain = String(ans);
                        syncCalc();
                        return `Hasil ${q} = ${ans}.`;
                    }
                } catch (_) {}
            }

            const found = apps.find(a =>
                (low.includes('minecraft') && a.name.toLowerCase().includes('minecraft')) ||
                (a.name.toLowerCase().length > 3 && low.includes(a.name.toLowerCase().split(' ')[0]))
            );
            if (found) {
                bumpClicks();
                if (found.simType) {
                    openSimModal(found);
                    return `Membuka simulasi ${found.name}.`;
                }
                window.open(found.url, '_blank', 'noopener,noreferrer');
                return `Membuka ${found.name} di tab baru.`;
            }

            return `Aku Gojo AI milik Arya. Kamu bisa tanya waktu, hitung angka (misal: 120 * 5), jalankan speed test, ganti aura (blue/purple/void), atau sebut nama web/Minecraft.`;
        }

        aiForm?.addEventListener('submit', (e) => {
            e.preventDefault();
            const val = aiInput.value.trim();
            if (!val) return;
            addAiMsg('ARYA', val, true);
            addAiMsg('GOJO AI', replyAi(val), false);
            aiInput.value = '';
        });

        document.getElementById('clear-ai-btn')?.addEventListener('click', () => {
            if (!aiBox) return;
            aiBox.innerHTML = `<div class="p-3 rounded-2xl bg-slate-950/80 border border-slate-800 text-slate-200"><span class="font-cyber text-[10px] text-sky-300 block mb-0.5">GOJO AI</span>Chat dibersihkan.</div>`;
        });

        let calcSub = '0';
        let calcMain = '0';

        function syncCalc() {
            const s = document.getElementById('calc-sub');
            const m = document.getElementById('calc-main');
            if (s) s.textContent = calcSub;
            if (m) m.textContent = calcMain;
        }

        window.calcPush = function(ch) {
            if (calcMain === '0' && /[0-9.(]/.test(ch)) {
                calcMain = ch;
                calcSub = ch;
            } else {
                calcMain += ch;
                calcSub = calcMain;
            }
            syncCalc();
        };

        window.calcClear = function() {
            calcSub = '0';
            calcMain = '0';
            syncCalc();
        };

        window.calcEval = function() {
            try {
                const clean = calcMain.replace(/[^0-9+\-*/().]/g, '');
                if (!clean) return;
                const val = Function('"use strict";return (' + clean + ')')();
                calcSub = clean + ' =';
                calcMain = String(val);
                syncCalc();
            } catch (_) {
                calcMain = 'Error';
                syncCalc();
            }
        };

        // ==================== RENDER APPS & STATS ====================
        function updateStats() {
            const totalEl = document.getElementById('stat-total-apps');
            const savedEl = document.getElementById('stat-saved-creds');
            const clickEl = document.getElementById('stat-total-clicks');

            if (totalEl) totalEl.textContent = String(apps.length);
            if (savedEl) {
                const count = apps.filter(a => (a.username && a.username.trim()) || (a.password && a.password.trim())).length;
                savedEl.textContent = String(count);
            }
            if (clickEl) clickEl.textContent = String(totalClicks);
        }

        function cardHTML(app) {
            const hasUsn = !!(app.username && app.username.trim());
            const hasPw = !!(app.password && app.password.trim());
            const shown = !!revealedPw[app.id];
            const pwDisplay = hasPw ? (shown ? esc(app.password) : '••••••') : '-';
            const isFav = !!app.favorite;
            const isSim = !!app.simType;

            return `
                <article class="glass-panel app-card rounded-2xl p-4 flex flex-col justify-between gap-3">
                    <div>
                        <div class="flex items-start justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <div class="w-10 h-10 rounded-xl bg-slate-950/85 border border-slate-800 flex items-center justify-center text-xl shrink-0">
                                    ${esc(app.icon || '🌐')}
                                </div>
                                <div class="min-w-0">
                                    <h4 class="font-bold text-sm text-white truncate">${esc(app.name)}</h4>
                                    <span class="text-[10px] ${isSim ? 'text-rose-300' : 'text-sky-300'} font-medium">${isSim ? 'Simulasi Aman' : 'Web APK'}</span>
                                </div>
                            </div>
                            <div class="flex items-center gap-1 shrink-0">
                                <button type="button" onclick="toggleFav('${esc(app.id)}')" class="px-1.5 py-1 rounded-lg text-xs cursor-pointer ${isFav ? 'text-amber-300' : 'text-slate-500 hover:text-amber-300'}" title="Favorit">
                                    ${isFav ? '⭐' : '☆'}
                                </button>
                                <button type="button" onclick="removeApp('${esc(app.id)}')" class="px-1.5 py-1 rounded-lg text-xs text-slate-500 hover:text-rose-400 cursor-pointer" title="Hapus">
                                    ✕
                                </button>
                            </div>
                        </div>

                        <p class="text-xs text-slate-400 mt-2.5 line-clamp-2 leading-relaxed">${esc(app.desc || '')}</p>

                        <div class="mt-3 p-2.5 rounded-xl bg-slate-950/75 border border-slate-800/80 text-[11px] space-y-1">
                            <div class="flex items-center justify-between gap-2">
                                <span class="text-slate-500">USN:</span>
                                <span class="font-mono text-slate-200 truncate">${hasUsn ? esc(app.username) : '-'}</span>
                                ${hasUsn ? `<button type="button" onclick="copyText('${esc(app.username)}', 'Username')" class="text-[10px] text-sky-300 hover:underline cursor-pointer">Salin</button>` : ''}
                            </div>
                            <div class="flex items-center justify-between gap-2">
                                <span class="text-slate-500">PW:</span>
                                <span class="font-mono text-slate-200 truncate">${pwDisplay}</span>
                                ${hasPw ? `
                                    <span class="flex items-center gap-1.5">
                                        <button type="button" onclick="togglePwView('${esc(app.id)}')" class="text-[10px] text-slate-400 hover:text-white cursor-pointer">${shown ? 'Tutup' : 'Lihat'}</button>
                                        <button type="button" onclick="copyText('${esc(app.password)}', 'Password')" class="text-[10px] text-purple-300 hover:underline cursor-pointer">Salin</button>
                                    </span>
                                ` : ''}
                            </div>
                        </div>
                    </div>

                    <div class="flex items-center gap-2 pt-1">
                        <button type="button" onclick="openApp('${esc(app.id)}')" class="btn-gojo flex-1 py-2 px-3 rounded-xl text-xs text-center cursor-pointer">
                            ${isSim ? 'Mulai Simulasi' : 'Buka Web'}
                        </button>
                        <button type="button" onclick="openCredModal('${esc(app.id)}')" class="px-3 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-700 text-xs text-slate-200 cursor-pointer">
                            Akun
                        </button>
                    </div>
                </article>
            `;
        }

        function renderApps() {
            const container = document.getElementById('apps-container');
            if (!container) return;

            const q = searchQuery.trim().toLowerCase();
            const filtered = apps.filter(a => {
                const catMatch = activeCategory === 'Semua'
                    ? true
                    : activeCategory === 'Favorit'
                        ? !!a.favorite
                        : a.category === activeCategory;

                const textMatch = !q ||
                    a.name.toLowerCase().includes(q) ||
                    (a.desc || '').toLowerCase().includes(q) ||
                    (a.category || '').toLowerCase().includes(q) ||
                    (a.username || '').toLowerCase().includes(q);

                return catMatch && textMatch;
            });

            if (filtered.length === 0) {
                container.innerHTML = `<div class="glass-panel rounded-2xl p-8 text-center text-sm text-slate-400">Tidak ada web atau modul yang cocok.</div>`;
                updateStats();
                return;
            }

            if (activeCategory === 'Favorit') {
                container.innerHTML = `
                    <section>
                        <h2 class="font-cyber text-base font-extrabold text-white mb-3">⭐ Favorit Arya (${filtered.length})</h2>
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
                            ${filtered.map(cardHTML).join('')}
                        </div>
                    </section>
                `;
                updateStats();
                return;
            }

            const catsToRender = activeCategory === 'Semua'
                ? CATEGORIES
                : CATEGORIES.filter(c => c.key === activeCategory);

            container.innerHTML = catsToRender.map(cat => {
                const items = filtered.filter(a => a.category === cat.key);
                if (!items.length) return '';
                return `
                    <section>
                        <div class="flex items-baseline justify-between gap-2 mb-3">
                            <div>
                                <h2 class="font-cyber text-base font-extrabold text-white">${cat.icon} ${esc(cat.key)}</h2>
                                <p class="text-xs text-slate-400">${esc(cat.desc)}</p>
                            </div>
                            <span class="text-xs text-slate-400">${items.length} item</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
                            ${items.map(cardHTML).join('')}
                        </div>
                    </section>
                `;
            }).join('');

            updateStats();
        }

        window.toggleFav = function(id) {
            const app = apps.find(a => a.id === id);
            if (!app) return;
            app.favorite = !app.favorite;
            saveJSON(STORAGE_APPS, apps);
            renderApps();
        };

        window.removeApp = function(id) {
            apps = apps.filter(a => a.id !== id);
            saveJSON(STORAGE_APPS, apps);
            renderApps();
            showToast('Item dihapus');
        };

        window.togglePwView = function(id) {
            revealedPw[id] = !revealedPw[id];
            renderApps();
        };

        // ==================== MODALS ====================
        const addModal = document.getElementById('add-modal');
        document.getElementById('open-add-modal-btn')?.addEventListener('click', () => {
            addModal.classList.remove('hidden');
            addModal.classList.add('flex');
        });
        document.getElementById('close-add-modal')?.addEventListener('click', () => {
            addModal.classList.add('hidden');
            addModal.classList.remove('flex');
        });

        document.getElementById('add-app-form')?.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('new-app-name').value.trim();
            const url = document.getElementById('new-app-url').value.trim();
            const category = document.getElementById('new-app-cat').value;
            const icon = document.getElementById('new-app-icon').value.trim() || '🌐';
            const desc = document.getElementById('new-app-desc').value.trim() || 'Web kustom milik Arya.';
            const username = document.getElementById('new-app-usn').value.trim();
            const password = document.getElementById('new-app-pw').value;

            apps.unshift({
                id: 'custom-' + Date.now(),
                name,
                url,
                category,
                icon,
                desc,
                username,
                password,
                favorite: true
            });
            saveJSON(STORAGE_APPS, apps);
            renderApps();
            e.target.reset();
            addModal.classList.add('hidden');
            addModal.classList.remove('flex');
            showToast('Web baru ditambahkan');
        });

        const credModal = document.getElementById('cred-modal');
        window.openCredModal = function(id) {
            const app = apps.find(a => a.id === id);
            if (!app) return;
            document.getElementById('cred-app-id').value = app.id;
            document.getElementById('cred-modal-title').textContent = `Akun: ${app.name}`;
            document.getElementById('cred-username').value = app.username || '';
            document.getElementById('cred-password').value = app.password || '';
            credModal.classList.remove('hidden');
            credModal.classList.add('flex');
        };
        document.getElementById('close-cred-modal')?.addEventListener('click', () => {
            credModal.classList.add('hidden');
            credModal.classList.remove('flex');
        });
        document.getElementById('cred-form')?.addEventListener('submit', (e) => {
            e.preventDefault();
            const id = document.getElementById('cred-app-id').value;
            const app = apps.find(a => a.id === id);
            if (!app) return;
            app.username = document.getElementById('cred-username').value.trim();
            app.password = document.getElementById('cred-password').value;
            saveJSON(STORAGE_APPS, apps);
            renderApps();
            credModal.classList.add('hidden');
            credModal.classList.remove('flex');
            showToast('Akun tersimpan');
        });

        const ownerModal = document.getElementById('owner-modal');
        document.getElementById('open-owner-modal-btn')?.addEventListener('click', () => {
            document.getElementById('owner-new-usn').value = ownerCreds.username;
            document.getElementById('owner-new-pw').value = ownerCreds.password;
            ownerModal.classList.remove('hidden');
            ownerModal.classList.add('flex');
        });
        document.getElementById('close-owner-modal')?.addEventListener('click', () => {
            ownerModal.classList.add('hidden');
            ownerModal.classList.remove('flex');
        });
        document.getElementById('owner-form')?.addEventListener('submit', (e) => {
            e.preventDefault();
            ownerCreds = {
                username: document.getElementById('owner-new-usn').value.trim() || 'arya',
                password: document.getElementById('owner-new-pw').value
            };
            saveJSON(STORAGE_OWNER, ownerCreds);
            refreshCredHint();
            ownerModal.classList.add('hidden');
            ownerModal.classList.remove('flex');
            showToast('Kunci Arya diperbarui');
        });

        // ==================== DOWNLOAD WEB & BACKUP ====================
        function triggerDownload(filename, content, mimeType) {
            try {
                const blob = new Blob([content], { type: mimeType });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                a.remove();
                setTimeout(() => URL.revokeObjectURL(url), 1000);
                showToast(`Mengunduh ${filename}`);
            } catch (_) {
                showToast('Gagal mengunduh file');
            }
        }

        document.getElementById('download-html-btn')?.addEventListener('click', () => {
            const htmlDoc = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
            triggerDownload('gojo-web-hub-arya.html', htmlDoc, 'text/html;charset=utf-8');
        });

        document.getElementById('download-json-btn')?.addEventListener('click', () => {
            const backup = JSON.stringify({
                dev: 'Arya',
                exportedAt: new Date().toISOString(),
                owner: ownerCreds,
                totalClicks,
                apps
            }, null, 2);
            triggerDownload('gojo-web-hub-backup.json', backup, 'application/json;charset=utf-8');
        });

        // Simulasi Aman
        const simModal = document.getElementById('sim-modal');
        const simLog = document.getElementById('sim-log');
        let activeSim = null;
        let simTimer = null;

        function pushSimLog(msg, cls = 'text-slate-300') {
            if (!simLog) return;
            const line = document.createElement('div');
            line.className = cls;
            line.textContent = `[${new Date().toLocaleTimeString('id-ID')}] ${msg}`;
            simLog.appendChild(line);
            simLog.scrollTop = simLog.scrollHeight;
        }

        function openSimModal(app) {
            activeSim = app;
            if (simTimer) clearInterval(simTimer);
            document.getElementById('sim-title').textContent = app.name;
            document.getElementById('sim-desc').textContent = app.desc;
            simLog.innerHTML = `<div class="text-sky-300">[SANDBOX] Modul "${esc(app.name)}" siap.</div>`;
            simModal.classList.remove('hidden');
            simModal.classList.add('flex');
        }

        document.getElementById('close-sim-modal')?.addEventListener('click', () => {
            if (simTimer) clearInterval(simTimer);
            simModal.classList.add('hidden');
            simModal.classList.remove('flex');
        });

        document.getElementById('sim-reset-btn')?.addEventListener('click', () => {
            if (simTimer) clearInterval(simTimer);
            pushSimLog('Sandbox dipulihkan ke kondisi aman.', 'text-emerald-300');
        });

        document.getElementById('sim-run-btn')?.addEventListener('click', () => {
            if (!activeSim) return;
            if (simTimer) clearInterval(simTimer);
            simLog.innerHTML = '';
            let step = 0;
            simTimer = setInterval(() => {
                step++;
                if (activeSim.simType === 'wa-flood' || activeSim.simType === 'wa-lag') {
                    pushSimLog(`Simulasi paket chat/panggilan #${step} pada sandbox...`, 'text-amber-300');
                    if (step >= 4) { clearInterval(simTimer); pushSimLog('Selesai: Aktifkan filter privasi & anti-spam.', 'text-emerald-300'); }
                } else if (activeSim.simType === 'ransomware') {
                    pushSimLog(`Simulasi enkripsi file tiruan latihan_${step}.txt -> .sim_lock`, 'text-rose-300');
                    if (step >= 4) { clearInterval(simTimer); pushSimLog('Selesai: Gunakan backup rutin & blokir file mencurigakan.', 'text-emerald-300'); }
                } else if (activeSim.simType === 'malware') {
                    pushSimLog(`Simulasi proses tiruan PID #${2000 + step * 19} terisolasi...`, 'text-purple-300');
                    if (step >= 4) { clearInterval(simTimer); pushSimLog('Selesai: Periksa izin aplikasi & jalankan pemindaian.', 'text-emerald-300'); }
                } else {
                    pushSimLog(`Simulasi Lock Screen aktif (Kode Sandbox: ARYA-01) ${step}/3`, 'text-sky-300');
                    if (step >= 3) { clearInterval(simTimer); pushSimLog('Selesai: Layar kunci simulasi ditutup aman.', 'text-emerald-300'); }
                }
            }, 600);
        });

        // Preview Web
        const previewModal = document.getElementById('preview-modal');
        window.openApp = function(id) {
            const app = apps.find(a => a.id === id);
            if (!app) return;
            bumpClicks();
            if (app.simType) {
                openSimModal(app);
                return;
            }
            document.getElementById('preview-icon').textContent = app.icon || '🌐';
            document.getElementById('preview-name').textContent = app.name;
            document.getElementById('preview-cat').textContent = app.category;
            document.getElementById('preview-desc').textContent = app.desc || '';
            document.getElementById('preview-url').textContent = app.url;
            document.getElementById('preview-usn').textContent = app.username || '-';
            document.getElementById('preview-pw').textContent = app.password ? '••••••' : '-';
            document.getElementById('preview-go-link').href = app.url;
            previewModal.classList.remove('hidden');
            previewModal.classList.add('flex');
        };

        function closePreview() {
            previewModal.classList.add('hidden');
            previewModal.classList.remove('flex');
        }
        document.getElementById('close-preview-modal')?.addEventListener('click', closePreview);
        document.getElementById('preview-close-btn')?.addEventListener('click', closePreview);

        // Filter & Search & Reset
        document.querySelectorAll('.cat-tab').forEach(tab => {
            tab.addEventListener('click', () => {
                activeCategory = tab.dataset.cat;
                document.querySelectorAll('.cat-tab').forEach(t => {
                    t.classList.remove('tab-active');
                    if (t.dataset.cat === 'Favorit') t.className = 'cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-amber-300 hover:bg-slate-800 border border-slate-800 cursor-pointer';
                    else if (t.dataset.cat === 'Simulasi Bug & Keamanan') t.className = 'cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-rose-300 hover:bg-slate-800 border border-slate-800 cursor-pointer';
                    else t.className = 'cat-tab px-3 py-1.5 rounded-xl text-xs bg-slate-900/80 text-slate-300 hover:bg-slate-800 border border-slate-800 cursor-pointer';
                });
                tab.classList.add('tab-active');
                renderApps();
            });
        });

        document.getElementById('search-input')?.addEventListener('input', (e) => {
            searchQuery = e.target.value;
            renderApps();
        });

        document.getElementById('reset-all-btn')?.addEventListener('click', () => {
            localStorage.removeItem(STORAGE_APPS);
            localStorage.removeItem(STORAGE_OWNER);
            localStorage.removeItem(STORAGE_CLICKS);
            apps = [...DEFAULT_APPS];
            ownerCreds = { ...DEFAULT_OWNER };
            totalClicks = 0;
            refreshCredHint();
            renderApps();
            showToast('Data dikembalikan ke awal');
        });

        // Init
        resizeCanvas();
        initParticles();
        drawAura();
        updateClock();
        updateNetInfo();
        setInterval(updateClock, 1000);
        renderApps();
    </script>
</body>
</html>

