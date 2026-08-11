<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KirimPasti - Bandingkan Ongkir, Pilih yang Terbaik</title>
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#FFFDF0',
                            100: '#FFFAF0',
                            200: '#FFE8B3',
                            300: '#FFD375',
                            400: '#FFB833', 
                            500: '#FF9800', // Warm Orange-Yellow Primary
                            600: '#F57C00',
                            700: '#E65100',
                            800: '#BF360C',
                            900: '#8C2300',
                        },
                        darkText: '#1E1B18',
                        successGreen: '#2E7D32',
                        bgWarm: '#FFFBF2'
                    },
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #ffffff;
            color: #1E1B18;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #FFB300;
            border-radius: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #F57C00;
        }
        .glow-effect-orange {
            box-shadow: 0 12px 35px -8px rgba(255, 120, 0, 0.28);
        }
        /* Custom Gradient Utilities */
        .bg-grad-yellow-orange {
            background: linear-gradient(135deg, #FFC107 0%, #FF7A00 100%);
        }
        .bg-grad-orange-yellow {
            background: linear-gradient(135deg, #FF6B00 0%, #FFB800 100%);
        }
        .bg-grad-btn {
            background: linear-gradient(135deg, #FFC107 0%, #FF5722 100%);
            transition: all 0.3s ease;
        }
        .bg-grad-btn:hover {
            background: linear-gradient(135deg, #FFB300 0%, #E64A19 100%);
            box-shadow: 0 10px 25px -5px rgba(255, 87, 34, 0.4);
        }
        .text-grad-orange {
            background: linear-gradient(135deg, #FF9100 0%, #FF3D00 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    </style>
</head>
<body class="bg-white text-darkText min-h-screen flex flex-col justify-between antialiased">

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-orange-100 transition-all shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                
                <!-- Logo -->
                <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('search')">
                    <div class="w-11 h-11 bg-grad-yellow-orange rounded-2xl flex items-center justify-center text-white shadow-md font-black text-xl transform hover:rotate-6 transition-transform">
                        <i class="fa-solid fa-box-archive"></i>
                    </div>
                    <div>
                        <span class="text-2xl font-black tracking-tight text-darkText">Kirim<span class="text-grad-orange">Pasti</span></span>
                        <span class="block text-[10px] font-bold text-orange-600 tracking-wider uppercase -mt-1">Ekspedisi Smart</span>
                    </div>
                </div>

                <!-- Navigation Links -->
                <nav class="hidden md:flex items-center gap-1 bg-orange-50/80 p-1.5 rounded-full border border-orange-200/60">
                    <button onclick="switchTab('search')" id="nav-search" class="px-5 py-2 rounded-full text-sm font-bold transition-all bg-grad-yellow-orange text-white shadow-sm">
                        <i class="fa-solid fa-calculator mr-2"></i>Cek Ongkir
                    </button>
                    <button onclick="switchTab('compare')" id="nav-compare" class="px-5 py-2 rounded-full text-sm font-semibold text-gray-700 hover:text-darkText hover:bg-orange-100/60 transition-all">
                        <i class="fa-solid fa-code-compare mr-2"></i>Perbandingan
                    </button>
                    <button onclick="switchTab('track')" id="nav-track" class="px-5 py-2 rounded-full text-sm font-semibold text-gray-700 hover:text-darkText hover:bg-orange-100/60 transition-all">
                        <i class="fa-solid fa-magnifying-glass-location mr-2"></i>Lacak Resi
                    </button>
                    <button onclick="switchTab('history')" id="nav-history" class="px-5 py-2 rounded-full text-sm font-semibold text-gray-700 hover:text-darkText hover:bg-orange-100/60 transition-all">
                        <i class="fa-solid fa-clock-rotate-left mr-2"></i>Riwayat
                    </button>
                </nav>

                <!-- Action Button -->
                <div class="hidden sm:flex items-center gap-3">
                    <button onclick="openHelpModal()" class="px-4 py-2 border border-orange-300 hover:bg-orange-50 text-darkText font-semibold text-sm rounded-xl transition-all flex items-center gap-2">
                        <i class="fa-regular fa-circle-question text-orange-600"></i> Bantuan
                    </button>
                </div>

                <!-- Mobile Menu Button -->
                <div class="md:hidden">
                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="p-2.5 rounded-xl bg-orange-100 text-darkText hover:bg-orange-200">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Navigation Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-b border-orange-100 px-4 pt-2 pb-4 space-y-2">
            <button onclick="switchTab('search'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-bold bg-grad-yellow-orange text-white flex items-center gap-3">
                <i class="fa-solid fa-calculator"></i> Cek Ongkir
            </button>
            <button onclick="switchTab('compare'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-semibold hover:bg-orange-50 text-gray-700 flex items-center gap-3">
                <i class="fa-solid fa-code-compare text-orange-600"></i> Perbandingan Harga
            </button>
            <button onclick="switchTab('track'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-semibold hover:bg-orange-50 text-gray-700 flex items-center gap-3">
                <i class="fa-solid fa-magnifying-glass-location text-orange-600"></i> Lacak Resi
            </button>
            <button onclick="switchTab('history'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-xl font-semibold hover:bg-orange-50 text-gray-700 flex items-center gap-3">
                <i class="fa-solid fa-clock-rotate-left text-orange-600"></i> Riwayat Pencarian
            </button>
        </div>
    </header>

    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

        <!-- TAB 1: CEK ONGKIR MAIN VIEW -->
        <div id="tab-search" class="space-y-10">
            
            <!-- Hero Section -->
            <section class="text-center max-w-3xl mx-auto pt-4 space-y-4">
                <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-gradient-to-r from-amber-100 to-orange-100 border border-orange-300 text-orange-950 text-xs font-extrabold uppercase tracking-wider shadow-sm">
                    <span class="w-2.5 h-2.5 rounded-full bg-orange-600 animate-pulse"></span> Aggregator Ekspedisi #1 Indonesia
                </div>
                <h1 class="text-3xl sm:text-5xl font-extrabold text-darkText leading-tight tracking-tight">
                    Kirim Barang Lebih Mudah, <br class="hidden sm:inline"><span class="text-grad-orange">Ongkir Lebih Hemat!</span>
                </h1>
                <p class="text-base sm:text-lg text-gray-600 font-normal leading-relaxed max-w-2xl mx-auto">
                    Bandingkan ongkir dari berbagai ekspedisi dan temukan pilihan pengiriman terbaik hanya dalam beberapa klik.
                </p>
            </section>

            <!-- Search Form Card -->
            <section class="bg-white rounded-3xl p-6 sm:p-8 shadow-xl border border-orange-100 glow-effect-orange relative overflow-hidden">
                <div class="absolute top-0 right-0 w-40 h-40 bg-gradient-to-br from-amber-300/40 to-orange-400/30 rounded-full blur-3xl -mr-10 -mt-10 pointer-events-none"></div>
                <div class="absolute bottom-0 left-0 w-32 h-32 bg-gradient-to-tr from-yellow-300/30 to-amber-400/20 rounded-full blur-2xl -ml-10 -mb-10 pointer-events-none"></div>
                
                <form id="shipping-form" onsubmit="calculateShipping(event)" class="space-y-6 relative z-10">
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
                        
                        <!-- Dari mana (Asal) -->
                        <div class="space-y-2">
                            <label class="block text-sm font-bold text-gray-800 flex items-center gap-2">
                                <i class="fa-solid fa-location-dot text-orange-500"></i> Dari mana? (Asal)
                            </label>
                            <div class="space-y-2">
                                <!-- Select Provinsi Asal -->
                                <div class="relative">
                                    <select id="origin-prov" onchange="onOriginProvChange()" required class="w-full bg-orange-50/50 border border-orange-200 rounded-2xl px-4 py-3 text-xs font-semibold text-gray-800 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-none transition-all appearance-none cursor-pointer">
                                        <option value="" disabled selected>1. Pilih Provinsi Asal...</option>
                                    </select>
                                    <div class="absolute inset-y-0 right-0 flex items-center px-4 pointer-events-none text-gray-500">
                                        <i class="fa-solid fa-chevron-down text-xs"></i>
                                    </div>
                                </div>
                                <!-- Select Kota/Kab Asal -->
                                <div class="relative">
                                    <select id="origin-city" disabled required class="w-full bg-orange-50/30 border border-orange-200 rounded-2xl px-4 py-3 text-xs font-semibold text-gray-800 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-none transition-all appearance-none cursor-pointer disabled:bg-gray-100 disabled:text-gray-400">
                                        <option value="" disabled selected>2. Pilih Kota / Kabupaten...</option>
                                    </select>
                                    <div class="absolute inset-y-0 right-0 flex items-center px-4 pointer-events-none text-gray-500">
                                        <i class="fa-solid fa-chevron-down text-xs"></i>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Ke mana (Tujuan) -->
                        <div class="space-y-2">
                            <label class="block text-sm font-bold text-gray-800 flex items-center gap-2">
                                <i class="fa-solid fa-map-pin text-orange-600"></i> Ke mana? (Tujuan)
                            </label>
                            <div class="space-y-2">
                                <!-- Select Provinsi Tujuan -->
                                <div class="relative">
                                    <select id="dest-prov" onchange="onDestProvChange()" required class="w-full bg-orange-50/50 border border-orange-200 rounded-2xl px-4 py-3 text-xs font-semibold text-gray-800 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-none transition-all appearance-none cursor-pointer">
                                        <option value="" disabled selected>1. Pilih Provinsi Tujuan...</option>
                                    </select>
                                    <div class="absolute inset-y-0 right-0 flex items-center px-4 pointer-events-none text-gray-500">
                                        <i class="fa-solid fa-chevron-down text-xs"></i>
                                    </div>
                                </div>
                                <!-- Select Kota/Kab Tujuan -->
                                <div class="relative">
                                    <select id="dest-city" disabled required class="w-full bg-orange-50/30 border border-orange-200 rounded-2xl px-4 py-3 text-xs font-semibold text-gray-800 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-none transition-all appearance-none cursor-pointer disabled:bg-gray-100 disabled:text-gray-400">
                                        <option value="" disabled selected>2. Pilih Kota / Kabupaten...</option>
                                    </select>
                                    <div class="absolute inset-y-0 right-0 flex items-center px-4 pointer-events-none text-gray-500">
                                        <i class="fa-solid fa-chevron-down text-xs"></i>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Berat barang -->
                        <div class="space-y-2">
                            <label class="block text-sm font-bold text-gray-800 flex items-center gap-2">
                                <i class="fa-solid fa-weight-hanging text-orange-500"></i> Berat barang
                            </label>
                            <div class="relative">
                                <input type="number" id="weight" min="1" step="0.1" value="1" required placeholder="1" class="w-full bg-orange-50/40 border border-orange-200 rounded-2xl pl-4 pr-12 py-3 text-sm font-semibold text-gray-800 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-none transition-all">
                                <div class="absolute inset-y-0 right-0 flex items-center pr-4 pointer-events-none text-gray-500 font-bold text-sm">
                                    Kg
                                </div>
                            </div>
                        </div>

                        <!-- Pilih layanan -->
                        <div class="space-y-2">
                            <label class="block text-sm font-bold text-gray-800 flex items-center gap-2">
                                <i class="fa-solid fa-sliders text-orange-500"></i> Pilih layanan
                            </label>
                            <div class="relative">
                                <select id="service-type" class="w-full bg-orange-50/40 border border-orange-200 rounded-2xl px-4 py-3.5 text-sm font-semibold text-gray-800 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 outline-none transition-all appearance-none cursor-pointer">
                                    <option value="ALL">Semua Jenis Layanan</option>
                                    <option value="REG">Reguler (Standard)</option>
                                    <option value="EXP">Ekspres / Instant (1-2 Hari)</option>
                                    <option value="ECO">Hemat / Cargo (Ekonomis)</option>
                                </select>
                                <div class="absolute inset-y-0 right-0 flex items-center px-4 pointer-events-none text-gray-500">
                                    <i class="fa-solid fa-chevron-down text-xs"></i>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Additional Collapsible Options (Dimensi & Asuransi) -->
                    <div id="advanced-options" class="pt-2 border-t border-dashed border-orange-200 hidden">
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-2">
                            <div>
                                <label class="text-xs font-semibold text-gray-600">Dimensi P x L x T (cm)</label>
                                <div class="flex gap-2 mt-1">
                                    <input type="number" id="dim-p" placeholder="P" value="20" min="1" class="w-full text-xs p-2.5 bg-gray-50 border border-orange-200 rounded-xl">
                                    <input type="number" id="dim-l" placeholder="L" value="15" min="1" class="w-full text-xs p-2.5 bg-gray-50 border border-orange-200 rounded-xl">
                                    <input type="number" id="dim-t" placeholder="T" value="10" min="1" class="w-full text-xs p-2.5 bg-gray-50 border border-orange-200 rounded-xl">
                                </div>
                            </div>
                            <div>
                                <label class="text-xs font-semibold text-gray-600">Estimasi Nilai Barang (Rp)</label>
                                <input type="number" id="item-value" placeholder="Contoh: 150000" class="w-full text-xs p-2.5 mt-1 bg-gray-50 border border-orange-200 rounded-xl">
                            </div>
                            <div class="flex items-end pb-1">
                                <label class="inline-flex items-center gap-2 cursor-pointer text-xs font-semibold text-gray-700">
                                    <input type="checkbox" id="use-insurance" class="w-4 h-4 rounded text-orange-500 focus:ring-orange-500 border-orange-300">
                                    <span>Gunakan Asuransi Pengiriman</span>
                                </label>
                            </div>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row items-center justify-between gap-4 pt-2">
                        <button type="button" onclick="toggleAdvancedOptions()" class="text-xs font-semibold text-orange-800 hover:text-orange-950 flex items-center gap-1.5 underline decoration-orange-300">
                            <i class="fa-solid fa-sliders text-orange-600"></i> <span id="toggle-opt-text">Tampilkan Opsi Dimensi & Asuransi</span>
                        </button>

                        <button type="submit" class="w-full sm:w-auto px-9 py-4 bg-grad-btn text-white font-extrabold text-base rounded-2xl shadow-xl transition-all transform hover:-translate-y-0.5 active:translate-y-0 flex items-center justify-center gap-3">
                            <i class="fa-solid fa-magnifying-glass text-lg"></i> 🔍 Cek Ongkir Sekarang
                        </button>
                    </div>

                </form>
            </section>

            <!-- SEARCH RESULTS SECTION -->
            <section id="results-section" class="hidden space-y-8 scroll-mt-24">
                
                <!-- Title & Context -->
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-orange-200 pb-5">
                    <div>
                        <div class="flex items-center gap-2 text-sm font-bold text-orange-800 mb-1">
                            <span id="res-route-text">Jakarta ➔ Surabaya</span> • <span id="res-weight-text">1 Kg</span>
                        </div>
                        <h2 class="text-2xl sm:text-3xl font-extrabold text-darkText tracking-tight">Pilihan Pengiriman Terbaik</h2>
                        <p class="text-sm text-gray-600 mt-1">Kami menemukan beberapa pilihan ekspedisi berdasarkan rute dan berat barang Anda.</p>
                    </div>

                    <!-- Sort Controls -->
                    <div class="flex items-center gap-2 bg-white px-3 py-2 rounded-2xl border border-orange-200 shadow-sm">
                        <span class="text-xs font-bold text-gray-500 uppercase">Urutkan:</span>
                        <select id="sort-filter" onchange="applySortingAndFilter()" class="text-xs font-bold text-darkText bg-transparent border-none outline-none cursor-pointer">
                            <option value="cheapest">Harga Termurah</option>
                            <option value="fastest">Pengiriman Tercepat</option>
                            <option value="rating">Rating Tertinggi</option>
                        </select>
                    </div>
                </div>

                <!-- TOP RECOMMENDATION CARDS (Highlight Showcase) -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-5" id="highlights-container">
                    <!-- Dynamic Highlight Cards Inject Here -->
                </div>

                <!-- ALL COURIER OPTIONS LIST -->
                <div class="space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="text-lg font-bold text-darkText flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-orange-500"></i> Semua Layanan Ekspedisi Tersedia
                        </h3>
                        <span id="results-count" class="text-xs font-extrabold bg-orange-100 text-orange-950 px-3 py-1 rounded-full">0 Layanan</span>
                    </div>

                    <!-- Cards Container -->
                    <div id="courier-list" class="space-y-4">
                        <!-- Dynamic List Items Inject Here -->
                    </div>
                </div>

            </section>

            <!-- FEATURES GRID SECTION -->
            <section class="py-10 border-t border-orange-200/60">
                <div class="text-center max-w-2xl mx-auto mb-10">
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-darkText">Kenapa Menggunakan KirimPasti?</h2>
                    <p class="text-sm text-gray-600 mt-2">Platform cerdas yang mempermudah proses kirim barang dengan transparansi biaya tanpa kompromi.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="bg-white p-6 rounded-2xl border border-orange-100 shadow-sm hover:shadow-md transition-all">
                        <div class="w-12 h-12 bg-gradient-to-br from-amber-100 to-orange-100 rounded-xl flex items-center justify-center text-orange-800 text-xl font-bold mb-4">
                            📦
                        </div>
                        <h3 class="font-bold text-base text-darkText mb-2">Cek Ongkir Berbagai Ekspedisi</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Akses data tarif pengiriman terlengkap dari puluhan layanan ekspedisi terpercaya di seluruh wilayah Indonesia.</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-orange-100 shadow-sm hover:shadow-md transition-all">
                        <div class="w-12 h-12 bg-gradient-to-br from-amber-100 to-orange-100 rounded-xl flex items-center justify-center text-orange-800 text-xl font-bold mb-4">
                            💰
                        </div>
                        <h3 class="font-bold text-base text-darkText mb-2">Otomatis Menemukan Ongkir Termurah</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Sistem pintar secara otomatis membandingkan dan memberi rekomendasi biaya terhemat untuk menghemat pengeluaran Anda.</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-orange-100 shadow-sm hover:shadow-md transition-all">
                        <div class="w-12 h-12 bg-gradient-to-br from-amber-100 to-orange-100 rounded-xl flex items-center justify-center text-orange-800 text-xl font-bold mb-4">
                            ⚡
                        </div>
                        <h3 class="font-bold text-base text-darkText mb-2">Pilihan Pengiriman Tercepat</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Butuh barang sampai cepat? Temukan opsi layanan same-day atau next-day dengan kepastian estimasi waktu.</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-orange-100 shadow-sm hover:shadow-md transition-all">
                        <div class="w-12 h-12 bg-gradient-to-br from-amber-100 to-orange-100 rounded-xl flex items-center justify-center text-orange-800 text-xl font-bold mb-4">
                            📍
                        </div>
                        <h3 class="font-bold text-base text-darkText mb-2">Cek Tarif Berdasarkan Asal & Tujuan</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Dukungan rute antar kota hingga pelosok kecamatan dengan perhitungan akurat realtime.</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-orange-100 shadow-sm hover:shadow-md transition-all">
                        <div class="w-12 h-12 bg-gradient-to-br from-amber-100 to-orange-100 rounded-xl flex items-center justify-center text-orange-800 text-xl font-bold mb-4">
                            ⚖️
                        </div>
                        <h3 class="font-bold text-base text-darkText mb-2">Perhitungan Berdasarkan Berat Barang</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Dukungan kalkulasi kilograsim serta volume metrik untuk memastikan tidak ada biaya tersembunyi.</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-orange-100 shadow-sm hover:shadow-md transition-all">
                        <div class="w-12 h-12 bg-gradient-to-br from-amber-100 to-orange-100 rounded-xl flex items-center justify-center text-orange-800 text-xl font-bold mb-4">
                            📊
                        </div>
                        <h3 class="font-bold text-base text-darkText mb-2">Perbandingan Harga Antar Ekspedisi</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Fitur tabel komparasi detail untuk membandingkan asuransi, estimasi hari, dan bonus fasilitas pick-up.</p>
                    </div>
                </div>
            </section>

        </div>

        <!-- TAB 2: COMPARISON MATRIX VIEW -->
        <div id="tab-compare" class="hidden space-y-6">
            <div class="bg-white p-6 sm:p-8 rounded-3xl border border-orange-100 shadow-md">
                <div class="mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-2xl font-extrabold text-darkText">Matriks Perbandingan Ekspedisi</h2>
                        <p class="text-sm text-gray-600 mt-1">Bandingkan seluruh parameter layanan pengiriman secara berdampingan.</p>
                    </div>
                    <button onclick="switchTab('search')" class="px-5 py-2.5 bg-grad-btn text-white font-bold text-xs rounded-xl shadow-sm">
                        <i class="fa-solid fa-arrow-left mr-1"></i> Ubah Parameter Pencarian
                    </button>
                </div>

                <div class="overflow-x-auto custom-scrollbar">
                    <table class="w-full text-left border-collapse min-w-[700px]">
                        <thead>
                            <tr class="border-b border-orange-200 bg-orange-50/60 text-xs font-bold text-darkText uppercase">
                                <th class="p-4 rounded-tl-xl">Ekspedisi & Layanan</th>
                                <th class="p-4">Kategori</th>
                                <th class="p-4">Estimasi Sampai</th>
                                <th class="p-4">Tarif (1 Kg)</th>
                                <th class="p-4">Layanan Pick Up</th>
                                <th class="p-4">Garansi / Rating</th>
                                <th class="p-4 text-center rounded-tr-xl">Aksi</th>
                            </tr>
                        </thead>
                        <tbody id="comparison-table-body" class="divide-y divide-orange-100 text-sm">
                            <!-- Dynamic Content Populated via JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- TAB 3: TRACK PACKAGE VIEW -->
        <div id="tab-track" class="hidden max-w-3xl mx-auto space-y-6">
            <div class="bg-white p-6 sm:p-8 rounded-3xl border border-orange-100 shadow-md text-center space-y-4">
                <div class="w-14 h-14 bg-gradient-to-tr from-amber-100 to-orange-100 text-orange-700 rounded-2xl flex items-center justify-center text-2xl mx-auto font-bold">
                    <i class="fa-solid fa-truck-fast"></i>
                </div>
                <h2 class="text-2xl font-extrabold text-darkText">Lacak Status Pengiriman (Cek Resi)</h2>
                <p class="text-sm text-gray-600 max-w-md mx-auto">Masukkan nomor resi pengiriman KirimPasti Anda untuk melihat posisi paket secara real-time.</p>

                <div class="flex gap-2 max-w-lg mx-auto pt-2">
                    <input type="text" id="track-input" placeholder="Contoh: KPST-8849201" class="flex-grow bg-orange-50/40 border border-orange-200 rounded-2xl px-4 py-3 text-sm font-semibold focus:ring-2 focus:ring-orange-500 outline-none">
                    <button onclick="trackPackage()" class="px-6 py-3 bg-grad-btn text-white font-extrabold text-sm rounded-2xl shadow-md transition-all">
                        Lacak Paket
                    </button>
                </div>
            </div>

            <!-- Track Result Timeline Card -->
            <div id="track-result" class="hidden bg-white p-6 sm:p-8 rounded-3xl border border-orange-100 shadow-md space-y-6">
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-orange-100 pb-4">
                    <div>
                        <span class="text-xs font-bold text-orange-800 bg-orange-100 px-3 py-1 rounded-full uppercase" id="track-courier-tag">JNE REG</span>
                        <h3 class="text-lg font-bold text-darkText mt-2" id="track-resi-num">No. Resi: KPST-8849201</h3>
                    </div>
                    <div class="text-right">
                        <span class="text-xs font-semibold text-gray-500 block">Status Pengiriman:</span>
                        <span class="text-sm font-extrabold text-successGreen bg-green-50 px-3 py-1 rounded-full border border-green-200 inline-block mt-1" id="track-status-text">Dalam Perjalanan</span>
                    </div>
                </div>

                <!-- Timeline Visualizer -->
                <div class="relative pl-6 space-y-6 border-l-2 border-orange-400 ml-2" id="timeline-container">
                    <!-- Dynamic Timeline Steps -->
                </div>
            </div>
        </div>

        <!-- TAB 4: HISTORY VIEW -->
        <div id="tab-history" class="hidden space-y-6">
            <div class="bg-white p-6 sm:p-8 rounded-3xl border border-orange-100 shadow-md">
                <div class="flex items-center justify-between mb-6">
                    <div>
                        <h2 class="text-2xl font-extrabold text-darkText">Riwayat Pengecekan & Pengiriman</h2>
                        <p class="text-sm text-gray-600 mt-1">Daftar pencarian ongkir dan booking pengiriman terakhir Anda.</p>
                    </div>
                    <button onclick="clearHistory()" class="text-xs font-bold text-red-600 hover:text-red-700 bg-red-50 px-3 py-2 rounded-xl border border-red-200">
                        <i class="fa-solid fa-trash mr-1"></i> Hapus Riwayat
                    </button>
                </div>

                <div id="history-list" class="space-y-3">
                    <!-- Dynamic History Items -->
                </div>
            </div>
        </div>

    </main>

    <!-- BOOKING SIMULATION MODAL -->
    <div id="booking-modal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full max-h-[90vh] overflow-y-auto custom-scrollbar shadow-2xl border border-orange-200 p-6 sm:p-8 relative">
            <button onclick="closeBookingModal()" class="absolute top-5 right-5 text-gray-400 hover:text-gray-600 text-lg w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>

            <div class="space-y-6">
                <div>
                    <span class="text-xs font-extrabold text-orange-900 bg-orange-100 px-3 py-1 rounded-full uppercase">Formulir Pengiriman</span>
                    <h3 class="text-2xl font-extrabold text-darkText mt-2">Detail Pemesanan KirimPasti</h3>
                </div>

                <!-- Selected Courier Brief -->
                <div class="bg-orange-50/80 p-4 rounded-2xl border border-orange-200 flex items-center justify-between">
                    <div>
                        <div class="font-extrabold text-base text-darkText" id="book-courier-name">JNE REG</div>
                        <div class="text-xs text-gray-600" id="book-eta">Estimasi 2-4 Hari</div>
                    </div>
                    <div class="text-right">
                        <div class="text-xs text-gray-500">Total Ongkir</div>
                        <div class="font-extrabold text-lg text-orange-700" id="book-price">Rp15.000</div>
                    </div>
                </div>

                <!-- Sender & Receiver Form -->
                <form onsubmit="confirmBooking(event)" class="space-y-4">
                    <div>
                        <h4 class="text-xs font-bold text-gray-500 uppercase tracking-wider mb-2">Informasi Pengirim</h4>
                        <div class="grid grid-cols-2 gap-3">
                            <input type="text" required placeholder="Nama Pengirim" class="text-xs p-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                            <input type="tel" required placeholder="No. WhatsApp" class="text-xs p-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                        </div>
                    </div>

                    <div>
                        <h4 class="text-xs font-bold text-gray-500 uppercase tracking-wider mb-2">Informasi Penerima</h4>
                        <div class="grid grid-cols-2 gap-3 mb-2">
                            <input type="text" required placeholder="Nama Penerima" class="text-xs p-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                            <input type="tel" required placeholder="No. WhatsApp" class="text-xs p-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                        </div>
                        <textarea required placeholder="Alamat Lengkap Penerima (Jalan, RT/RW, No. Rumah)" rows="2" class="w-full text-xs p-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none"></textarea>
                    </div>

                    <div>
                        <h4 class="text-xs font-bold text-gray-500 uppercase tracking-wider mb-2">Metode Pembayaran</h4>
                        <select class="w-full text-xs p-3 bg-orange-50/80 border border-orange-200 rounded-xl font-semibold text-gray-800 outline-none">
                            <option>QRIS Instant (Semua Bank & E-Wallet)</option>
                            <option>Virtual Account Mandiri / BCA / BRI</option>
                            <option>Bayar di Tempat (COD)</option>
                        </select>
                    </div>

                    <button type="submit" class="w-full py-4 bg-grad-btn text-white font-extrabold text-base rounded-2xl shadow-lg transition-all mt-4">
                        <i class="fa-solid fa-check-circle mr-2"></i> Konfirmasi & Bayar Sekarang
                    </button>
                </form>
            </div>
        </div>
    </div>

    <!-- BOOKING SUCCESS / RESI MODAL -->
    <div id="receipt-modal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full shadow-2xl border border-orange-200 p-6 text-center space-y-5">
            <div class="w-16 h-16 bg-green-100 text-successGreen rounded-full flex items-center justify-center text-3xl mx-auto font-bold">
                <i class="fa-solid fa-circle-check"></i>
            </div>
            <div>
                <h3 class="text-2xl font-extrabold text-darkText">Pengiriman Berhasil Dibuat!</h3>
                <p class="text-xs text-gray-600 mt-1">Kurir akan melakukan penjemputan paket sesuai dengan jadwal.</p>
            </div>

            <div class="bg-orange-50/80 p-4 rounded-2xl border border-dashed border-orange-300 space-y-2">
                <span class="text-xs font-bold text-gray-500 block">NOMOR RESI OTOMATIS:</span>
                <span id="generated-resi" class="text-2xl font-black text-orange-700 tracking-wider">KPST-2026-9812</span>
                <button onclick="copyResi()" class="block mx-auto text-xs font-bold text-orange-600 hover:underline">
                    <i class="fa-solid fa-copy mr-1"></i> Salin Resi
                </button>
            </div>

            <div class="flex gap-3">
                <button onclick="closeReceiptModal(); switchTab('track')" class="w-full py-3 bg-grad-btn text-white font-bold text-xs rounded-xl shadow-sm">
                    Lacak Paket Ini
                </button>
                <button onclick="closeReceiptModal()" class="w-full py-3 bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold text-xs rounded-xl">
                    Selesai
                </button>
            </div>
        </div>
    </div>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-orange-100 mt-16 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                
                <div class="space-y-3">
                    <div class="flex items-center gap-2">
                        <div class="w-8 h-8 bg-grad-yellow-orange rounded-xl flex items-center justify-center text-white font-black text-sm">
                            <i class="fa-solid fa-box-archive"></i>
                        </div>
                        <span class="text-xl font-extrabold text-darkText">Kirim<span class="text-grad-orange">Pasti</span></span>
                    </div>
                    <p class="text-xs text-gray-600 leading-relaxed">
                        KirimPasti adalah platform pengiriman barang yang membantu pengguna membandingkan ongkos kirim dari berbagai ekspedisi dalam satu tempat. Temukan pilihan pengiriman dengan harga terbaik, estimasi waktu yang jelas, dan layanan yang sesuai dengan kebutuhan Anda.
                    </p>
                </div>

                <div>
                    <h4 class="text-xs font-extrabold text-darkText uppercase tracking-wider mb-3">Ekspedisi Partner</h4>
                    <ul class="text-xs text-gray-600 space-y-2">
                        <li>JNE Express</li>
                        <li>SiCepat Ekspres</li>
                        <li>J&T Express</li>
                        <li>Pos Indonesia</li>
                        <li>Anteraja & Lion Parcel</li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-xs font-extrabold text-darkText uppercase tracking-wider mb-3">Fitur Utama</h4>
                    <ul class="text-xs text-gray-600 space-y-2">
                        <li>Cek Ongkir Realtime</li>
                        <li>Rekomendasi Termurah & Tercepat</li>
                        <li>Pelacak Resi Terpadu</li>
                        <li>Matriks Perbandingan Layanan</li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-xs font-extrabold text-darkText uppercase tracking-wider mb-3">Layanan Pelanggan</h4>
                    <p class="text-xs text-gray-600 mb-3">Butuh bantuan seputar ongkos kirim dan pengiriman paket?</p>
                    <div class="flex items-center gap-2 text-xs font-bold text-orange-800">
                        <i class="fa-brands fa-whatsapp text-lg text-green-600"></i> CS KirimPasti: +62 812-3456-7890
                    </div>
                </div>

            </div>

            <div class="border-t border-orange-100 mt-8 pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500">
                <p>&copy; 2026 KirimPasti. Hak Cipta Dilindungi Undang-Undang.</p>
                <div class="flex gap-4 mt-2 sm:mt-0">
                    <a href="#" class="hover:text-orange-700">Syarat & Ketentuan</a>
                    <a href="#" class="hover:text-orange-700">Kebijakan Privasi</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // PROVINCE & CITY LOCATION MATRIX DATA
        const LOCATION_DATA = {
            'DKI': { name: 'DKI Jakarta', zone: 1, cities: [
                { code: 'JKT_PST', name: 'Jakarta Pusat' },
                { code: 'JKT_SLT', name: 'Jakarta Selatan' },
                { code: 'JKT_BRT', name: 'Jakarta Barat' },
                { code: 'JKT_TIM', name: 'Jakarta Timur' },
                { code: 'JKT_UTR', name: 'Jakarta Utara' }
            ]},
            'JABAR': { name: 'Jawa Barat', zone: 1, cities: [
                { code: 'BDG', name: 'Kota Bandung' },
                { code: 'BGR', name: 'Kota Bogor' },
                { code: 'DPK', name: 'Kota Depok' },
                { code: 'BKS', name: 'Kota Bekasi' },
                { code: 'CIM', name: 'Kota Cimahi' },
                { code: 'CRB', name: 'Kota Cirebon' },
                { code: 'TSM', name: 'Kota Tasikmalaya' },
                { code: 'SKB', name: 'Kota Sukabumi' },
                { code: 'KRG', name: 'Kab. Karawang' },
                { code: 'CJR', name: 'Kab. Cianjur' },
                { code: 'GRT', name: 'Kab. Garut' }
            ]},
            'BANTEN': { name: 'Banten', zone: 1, cities: [
                { code: 'TNG', name: 'Kota Tangerang' },
                { code: 'TNG_SLT', name: 'Kota Tangerang Selatan' },
                { code: 'SRG', name: 'Kota Serang' },
                { code: 'CLG', name: 'Kota Cilegon' },
                { code: 'LBK', name: 'Kab. Lebak' },
                { code: 'PDG_BTN', name: 'Kab. Pandeglang' }
            ]},
            'JATENG': { name: 'Jawa Tengah', zone: 2, cities: [
                { code: 'SMR', name: 'Kota Semarang' },
                { code: 'SLO', name: 'Kota Surakarta (Solo)' },
                { code: 'MGL', name: 'Kota Magelang' },
                { code: 'PKL', name: 'Kota Pekalongan' },
                { code: 'TGL', name: 'Kota Tegal' },
                { code: 'PWT', name: 'Kab. Banyumas (Purwokerto)' },
                { code: 'KDS', name: 'Kab. Kudus' },
                { code: 'CLP', name: 'Kab. Cilacap' }
            ]},
            'DIY': { name: 'DI Yogyakarta', zone: 2, cities: [
                { code: 'YOG', name: 'Kota Yogyakarta' },
                { code: 'SLM', name: 'Kab. Sleman' },
                { code: 'BTL', name: 'Kab. Bantul' },
                { code: 'GKN', name: 'Kab. Gunungkidul' },
                { code: 'KLP', name: 'Kab. Kulon Progo' }
            ]},
            'JATIM': { name: 'Jawa Timur', zone: 2, cities: [
                { code: 'SBY', name: 'Kota Surabaya' },
                { code: 'MLG', name: 'Kota Malang' },
                { code: 'KDR', name: 'Kota Kediri' },
                { code: 'MND', name: 'Kota Madiun' },
                { code: 'JMB_JTM', name: 'Kab. Jember' },
                { code: 'BWG', name: 'Kab. Banyuwangi' },
                { code: 'SDA', name: 'Kab. Sidoarjo' },
                { code: 'GRS', name: 'Kab. Gresik' }
            ]},
            'BALI': { name: 'Bali', zone: 2, cities: [
                { code: 'DPS', name: 'Kota Denpasar' },
                { code: 'BDG_BALI', name: 'Kab. Badung (Kuta)' },
                { code: 'GYN', name: 'Kab. Gianyar (Ubud)' },
                { code: 'SNG_BALI', name: 'Kab. Buleleng' },
                { code: 'TAB', name: 'Kab. Tabanan' }
            ]},
            'ACEH': { name: 'Aceh', zone: 3, cities: [
                { code: 'BNA', name: 'Kota Banda Aceh' },
                { code: 'LSW', name: 'Kota Lhokseumawe' },
                { code: 'LANG', name: 'Kota Langsa' },
                { code: 'MEU', name: 'Kab. Aceh Barat' }
            ]},
            'SUMUT': { name: 'Sumatera Utara', zone: 3, cities: [
                { code: 'MDN', name: 'Kota Medan' },
                { code: 'TMS', name: 'Kota Pematangsiantar' },
                { code: 'SBG', name: 'Kota Sibolga' },
                { code: 'DS', name: 'Kab. Deli Serdang' }
            ]},
            'SUMBAR': { name: 'Sumatera Barat', zone: 3, cities: [
                { code: 'PDG', name: 'Kota Padang' },
                { code: 'PYK', name: 'Kota Payakumbuh' },
                { code: 'BKT', name: 'Kota Bukittinggi' }
            ]},
            'RIAU': { name: 'Riau', zone: 3, cities: [
                { code: 'PKU', name: 'Kota Pekanbaru' },
                { code: 'DUM', name: 'Kota Dumai' },
                { code: 'KPR', name: 'Kab. Kampar' }
            ]},
            'KEPRI': { name: 'Kepulauan Riau', zone: 3, cities: [
                { code: 'BTM', name: 'Kota Batam' },
                { code: 'TPI', name: 'Kota Tanjungpinang' }
            ]},
            'SUMSEL': { name: 'Sumatera Selatan', zone: 3, cities: [
                { code: 'PLB', name: 'Kota Palembang' },
                { code: 'PRM', name: 'Kota Prabumulih' },
                { code: 'LLG', name: 'Kota Lubuklinggau' }
            ]},
            'LAMPUNG': { name: 'Lampung', zone: 3, cities: [
                { code: 'TKG', name: 'Kota Bandar Lampung' },
                { code: 'METRO', name: 'Kota Metro' }
            ]},
            'KALBAR': { name: 'Kalimantan Barat', zone: 3, cities: [
                { code: 'PTK', name: 'Kota Pontianak' },
                { code: 'SKW', name: 'Kota Singkawang' }
            ]},
            'KALSEL': { name: 'Kalimantan Selatan', zone: 3, cities: [
                { code: 'BJM', name: 'Kota Banjarmasin' },
                { code: 'BJB', name: 'Kota Banjarbaru' }
            ]},
            'KALTIM': { name: 'Kalimantan Timur', zone: 3, cities: [
                { code: 'BPN', name: 'Kota Balikpapan' },
                { code: 'SMD', name: 'Kota Samarinda' },
                { code: 'BTG', name: 'Kota Bontang' }
            ]},
            'SULSEL': { name: 'Sulawesi Selatan', zone: 4, cities: [
                { code: 'MKS', name: 'Kota Makassar' },
                { code: 'PARE', name: 'Kota Parepare' },
                { code: 'PLP', name: 'Kota Palopo' }
            ]},
            'SULUT': { name: 'Sulawesi Utara', zone: 4, cities: [
                { code: 'MDC', name: 'Kota Manado' },
                { code: 'BIT', name: 'Kota Bitung' }
            ]},
            'NTB': { name: 'Nusa Tenggara Barat', zone: 4, cities: [
                { code: 'MTR', name: 'Kota Mataram' },
                { code: 'BMU', name: 'Kota Bima' }
            ]},
            'NTT': { name: 'Nusa Tenggara Timur', zone: 4, cities: [
                { code: 'KPG', name: 'Kota Kupang' },
                { code: 'LBN', name: 'Kab. Manggarai Barat (Labuan Bajo)' }
            ]},
            'MALUKU': { name: 'Maluku & Maluku Utara', zone: 5, cities: [
                { code: 'AMB', name: 'Kota Ambon' },
                { code: 'TTE', name: 'Kota Ternate' }
            ]},
            'PAPUA': { name: 'Papua & Papua Barat', zone: 5, cities: [
                { code: 'DJJ', name: 'Kota Jayapura' },
                { code: 'SOQ', name: 'Kota Sorong' },
                { code: 'MKW', name: 'Kab. Manokwari' },
                { code: 'MRK', name: 'Kab. Merauke' },
                { code: 'TIM', name: 'Kab. Mimika (Timika)' }
            ]}
        };

        // COURIER SERVICES DATABASE TEMPLATE
        const COURIERS_TEMPLATE = [
            {
                code: 'jne-reg',
                brand: 'JNE',
                service: 'JNE REG',
                type: 'REG',
                basePrice: 15000,
                etaMin: 2,
                etaMax: 4,
                rating: 4.8,
                pickup: true,
                badge: 'RECOMMENDED',
                logoBg: 'bg-blue-600',
                desc: 'Layanan reguler terhandal ke seluruh pelosok Nusantara.'
            },
            {
                code: 'sicepat-best',
                brand: 'SiCepat',
                service: 'SiCepat BEST',
                type: 'EXP',
                basePrice: 22000,
                etaMin: 1,
                etaMax: 2,
                rating: 4.9,
                pickup: true,
                badge: 'FASTEST',
                logoBg: 'bg-red-600',
                desc: 'Besok Sampai Tujuan (BEST) dengan garansi waktu cepat.'
            },
            {
                code: 'jnt-eco',
                brand: 'J&T',
                service: 'J&T ECO',
                type: 'ECO',
                basePrice: 12000,
                etaMin: 3,
                etaMax: 5,
                rating: 4.7,
                pickup: false,
                badge: 'BEST_VALUE',
                logoBg: 'bg-red-500',
                desc: 'Pengiriman ekonomis tanpa menguras kantong.'
            },
            {
                code: 'jnt-ez',
                brand: 'J&T',
                service: 'J&T EZ',
                type: 'REG',
                basePrice: 16000,
                etaMin: 2,
                etaMax: 3,
                rating: 4.8,
                pickup: true,
                badge: null,
                logoBg: 'bg-red-500',
                desc: 'Layanan pengiriman standar super responsif.'
            },
            {
                code: 'sicepat-reg',
                brand: 'SiCepat',
                service: 'SiCepat HALU',
                type: 'REG',
                basePrice: 14000,
                etaMin: 2,
                etaMax: 4,
                rating: 4.7,
                pickup: true,
                badge: null,
                logoBg: 'bg-red-600',
                desc: 'Harga Luar Biasa Murah khusus e-commerce.'
            },
            {
                code: 'pos-nextday',
                brand: 'Pos Indonesia',
                service: 'Pos Nextday',
                type: 'EXP',
                basePrice: 24000,
                etaMin: 1,
                etaMax: 2,
                rating: 4.6,
                pickup: true,
                badge: null,
                logoBg: 'bg-orange-600',
                desc: 'Layanan kilat khusus pos sampai esok hari.'
            },
            {
                code: 'anteraja-reg',
                brand: 'Anteraja',
                service: 'Anteraja Reguler',
                type: 'REG',
                basePrice: 13500,
                etaMin: 2,
                etaMax: 4,
                rating: 4.7,
                pickup: true,
                badge: null,
                logoBg: 'bg-pink-600',
                desc: 'Pengiriman terpercaya dengan Satria Anteraja.'
            },
            {
                code: 'lion-pack',
                brand: 'Lion Parcel',
                service: 'Lion REGPACK',
                type: 'REG',
                basePrice: 14500,
                etaMin: 2,
                etaMax: 3,
                rating: 4.6,
                pickup: true,
                badge: null,
                logoBg: 'bg-red-700',
                desc: 'Armada pesawat sendiri menjamin kepastian kirim.'
            },
            {
                code: 'ninja-std',
                brand: 'Ninja Xpress',
                service: 'Ninja Standard',
                type: 'REG',
                basePrice: 14000,
                etaMin: 2,
                etaMax: 4,
                rating: 4.5,
                pickup: true,
                badge: null,
                logoBg: 'bg-zinc-800',
                desc: 'Pelayanan pesan antar modern berteknologi tinggi.'
            }
        ];

        // GLOBAL APP STATE
        let currentCalculatedResults = [];
        let currentSelectedBooking = null;
        let searchHistory = JSON.parse(localStorage.getItem('kp_history') || '[]');

        // INITIALIZATION
        window.addEventListener('DOMContentLoaded', () => {
            initLocationDropdowns();
            renderHistory();
        });

        function initLocationDropdowns() {
            const originProvSelect = document.getElementById('origin-prov');
            const destProvSelect = document.getElementById('dest-prov');

            let provOptions = '<option value="" disabled selected>1. Pilih Provinsi Asal...</option>';
            let destProvOptions = '<option value="" disabled selected>1. Pilih Provinsi Tujuan...</option>';

            Object.keys(LOCATION_DATA).forEach(key => {
                const prov = LOCATION_DATA[key];
                provOptions += `<option value="${key}">${prov.name}</option>`;
                destProvOptions += `<option value="${key}">${prov.name}</option>`;
            });

            originProvSelect.innerHTML = provOptions;
            destProvSelect.innerHTML = destProvOptions;
        }

        function onOriginProvChange() {
            const provKey = document.getElementById('origin-prov').value;
            const citySelect = document.getElementById('origin-city');

            if (!provKey || !LOCATION_DATA[provKey]) return;

            const cities = LOCATION_DATA[provKey].cities;
            let options = '<option value="" disabled selected>2. Pilih Kota / Kabupaten...</option>';
            cities.forEach(c => {
                options += `<option value="${c.code}">${c.name}</option>`;
            });

            citySelect.innerHTML = options;
            citySelect.disabled = false;
        }

        function onDestProvChange() {
            const provKey = document.getElementById('dest-prov').value;
            const citySelect = document.getElementById('dest-city');

            if (!provKey || !LOCATION_DATA[provKey]) return;

            const cities = LOCATION_DATA[provKey].cities;
            let options = '<option value="" disabled selected>2. Pilih Kota / Kabupaten...</option>';
            cities.forEach(c => {
                options += `<option value="${c.code}">${c.name}</option>`;
            });

            citySelect.innerHTML = options;
            citySelect.disabled = false;
        }

        // CALCULATE SHIPPING LOGIC
        function calculateShipping(e) {
            e.preventDefault();

            const originProvKey = document.getElementById('origin-prov').value;
            const originCityCode = document.getElementById('origin-city').value;
            const destProvKey = document.getElementById('dest-prov').value;
            const destCityCode = document.getElementById('dest-city').value;

            const weightVal = parseFloat(document.getElementById('weight').value) || 1;
            const serviceType = document.getElementById('service-type').value;

            if (!originProvKey || !originCityCode || !destProvKey || !destCityCode) {
                alert('Silakan pilih Provinsi dan Kota/Kabupaten asal serta tujuan terlebih dahulu!');
                return;
            }

            if (originCityCode === destCityCode) {
                alert('Kota/Kabupaten Asal dan Tujuan tidak boleh sama!');
                return;
            }

            const originProv = LOCATION_DATA[originProvKey];
            const originCity = originProv.cities.find(c => c.code === originCityCode);

            const destProv = LOCATION_DATA[destProvKey];
            const destCity = destProv.cities.find(c => c.code === destCityCode);

            // Calculate multiplier distance factor based on zone difference
            const zoneDiff = Math.abs(originProv.zone - destProv.zone);
            const distanceMultiplier = 1 + (zoneDiff * 0.45);

            // Calculate volumetric weight
            const p = parseFloat(document.getElementById('dim-p').value) || 0;
            const l = parseFloat(document.getElementById('dim-l').value) || 0;
            const t = parseFloat(document.getElementById('dim-t').value) || 0;
            const volWeight = (p * l * t) / 6000;
            const finalChargeableWeight = Math.max(weightVal, volWeight);

            // Insurance fee if checked
            const useInsurance = document.getElementById('use-insurance').checked;
            const itemVal = parseFloat(document.getElementById('item-value').value) || 0;
            const insuranceFee = useInsurance ? Math.max(2000, itemVal * 0.002) : 0;

            // Generate Results
            let results = COURIERS_TEMPLATE.map(courier => {
                let calculatedPrice = Math.round((courier.basePrice * distanceMultiplier * finalChargeableWeight) + insuranceFee);
                // Round to nearest 500 IDR
                calculatedPrice = Math.ceil(calculatedPrice / 500) * 500;

                return {
                    ...courier,
                    price: calculatedPrice,
                    weightUsed: finalChargeableWeight.toFixed(1)
                };
            });

            // Filter service type if specified
            if (serviceType !== 'ALL') {
                results = results.filter(r => r.type === serviceType);
            }

            // Identify special badges
            const minPrice = Math.min(...results.map(r => r.price));
            const minEta = Math.min(...results.map(r => r.etaMin));

            results.forEach(r => {
                if (r.price === minPrice) {
                    r.isCheapest = true;
                }
                if (r.etaMin === minEta) {
                    r.isFastest = true;
                }
            });

            currentCalculatedResults = results;

            // Update Header info
            document.getElementById('res-route-text').innerText = `${originCity.name} (${originProv.name}) ➔ ${destCity.name} (${destProv.name})`;
            document.getElementById('res-weight-text').innerText = `${finalChargeableWeight.toFixed(1)} Kg`;

            // Display Results
            document.getElementById('results-section').classList.remove('hidden');
            renderResults();
            renderComparisonTable();

            // Save to history
            saveToHistory(`${originCity.name}, ${originProv.name}`, `${destCity.name}, ${destProv.name}`, finalChargeableWeight.toFixed(1), results.length);

            // Scroll down
            document.getElementById('results-section').scrollIntoView({ behavior: 'smooth' });
        }

        // RENDER RESULTS & CARDS
        function renderResults() {
            const container = document.getElementById('courier-list');
            const highlightsContainer = document.getElementById('highlights-container');
            const sortVal = document.getElementById('sort-filter').value;

            let data = [...currentCalculatedResults];

            // Sort
            if (sortVal === 'cheapest') {
                data.sort((a, b) => a.price - b.price);
            } else if (sortVal === 'fastest') {
                data.sort((a, b) => a.etaMin - b.etaMin);
            } else if (sortVal === 'rating') {
                data.sort((a, b) => b.rating - a.rating);
            }

            // 1. RENDER HIGHLIGHT CARDS (Cheapest, Fastest, Best Value)
            const cheapestItem = [...data].sort((a, b) => a.price - b.price)[0];
            const fastestItem = [...data].sort((a, b) => a.etaMin - b.etaMin)[0];
            const bestValueItem = data.find(d => d.badge === 'BEST_VALUE') || data[1] || data[0];

            highlightsContainer.innerHTML = `
                <!-- ⭐ Rekomendasi Termurah -->
                <div class="bg-gradient-to-br from-amber-400 via-orange-400 to-orange-500 p-0.5 rounded-3xl shadow-lg relative transform hover:-translate-y-1 transition-transform">
                    <div class="bg-white p-5 rounded-[22px] h-full flex flex-col justify-between space-y-4">
                        <div>
                            <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-orange-100 text-orange-950 text-xs font-extrabold uppercase mb-3">
                                ⭐ Rekomendasi Termurah
                            </div>
                            <h4 class="text-xl font-extrabold text-darkText">${cheapestItem.service}</h4>
                            <p class="text-xs text-gray-500 mt-1">Estimasi ${cheapestItem.etaMin}–${cheapestItem.etaMax} Hari</p>
                        </div>
                        <div>
                            <div class="text-2xl font-black text-orange-700">Rp${cheapestItem.price.toLocaleString('id-ID')}</div>
                            <button onclick="openBooking('${cheapestItem.code}')" class="w-full mt-3 py-3 bg-grad-btn text-white font-extrabold text-xs rounded-xl shadow-md transition-all">
                                Pilih Pengiriman
                            </button>
                        </div>
                    </div>
                </div>

                <!-- ⚡ Pengiriman Tercepat -->
                <div class="bg-gradient-to-br from-yellow-400 via-amber-500 to-orange-600 p-0.5 rounded-3xl shadow-lg relative transform hover:-translate-y-1 transition-transform">
                    <div class="bg-white p-5 rounded-[22px] h-full flex flex-col justify-between space-y-4">
                        <div>
                            <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-orange-100 text-orange-950 text-xs font-extrabold uppercase mb-3">
                                ⚡ Pengiriman Tercepat
                            </div>
                            <h4 class="text-xl font-extrabold text-darkText">${fastestItem.service}</h4>
                            <p class="text-xs text-gray-500 mt-1">Estimasi ${fastestItem.etaMin}–${fastestItem.etaMax} Hari</p>
                        </div>
                        <div>
                            <div class="text-2xl font-black text-orange-700">Rp${fastestItem.price.toLocaleString('id-ID')}</div>
                            <button onclick="openBooking('${fastestItem.code}')" class="w-full mt-3 py-3 bg-grad-btn text-white font-extrabold text-xs rounded-xl shadow-md transition-all">
                                Pilih Pengiriman
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 💰 Harga Terbaik -->
                <div class="bg-gradient-to-br from-amber-300 via-orange-400 to-amber-500 p-0.5 rounded-3xl shadow-lg relative transform hover:-translate-y-1 transition-transform">
                    <div class="bg-white p-5 rounded-[22px] h-full flex flex-col justify-between space-y-4">
                        <div>
                            <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-orange-100 text-orange-950 text-xs font-extrabold uppercase mb-3">
                                💰 Harga Terbaik
                            </div>
                            <h4 class="text-xl font-extrabold text-darkText">${bestValueItem.service}</h4>
                            <p class="text-xs text-gray-500 mt-1">Estimasi ${bestValueItem.etaMin}–${bestValueItem.etaMax} Hari</p>
                        </div>
                        <div>
                            <div class="text-2xl font-black text-orange-700">Rp${bestValueItem.price.toLocaleString('id-ID')}</div>
                            <button onclick="openBooking('${bestValueItem.code}')" class="w-full mt-3 py-3 bg-grad-btn text-white font-extrabold text-xs rounded-xl shadow-md transition-all">
                                Pilih Pengiriman
                            </button>
                        </div>
                    </div>
                </div>
            `;

            // 2. RENDER FULL LIST OF CARDS
            document.getElementById('results-count').innerText = `${data.length} Layanan`;
            container.innerHTML = data.map(item => {
                return `
                    <div class="bg-white rounded-2xl p-5 border border-orange-100 hover:border-orange-300 shadow-sm hover:shadow-md transition-all flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 rounded-2xl ${item.logoBg} text-white font-extrabold flex items-center justify-center text-sm shadow-md flex-shrink-0">
                                ${item.brand.substring(0, 3)}
                            </div>
                            <div>
                                <div class="flex items-center gap-2">
                                    <h4 class="font-extrabold text-base text-darkText">${item.service}</h4>
                                    ${item.isCheapest ? '<span class="text-[10px] font-bold bg-green-100 text-green-800 px-2 py-0.5 rounded-full">Termurah</span>' : ''}
                                    ${item.isFastest ? '<span class="text-[10px] font-bold bg-orange-100 text-orange-900 px-2 py-0.5 rounded-full">Tercepat</span>' : ''}
                                </div>
                                <p class="text-xs text-gray-500 mt-0.5">${item.desc}</p>
                                <div class="flex items-center gap-3 text-xs text-gray-600 mt-2">
                                    <span><i class="fa-regular fa-clock text-orange-600 mr-1"></i> ${item.etaMin}–${item.etaMax} Hari</span>
                                    <span><i class="fa-solid fa-star text-amber-500 mr-1"></i> ${item.rating}</span>
                                    ${item.pickup ? '<span class="text-green-700 font-semibold"><i class="fa-solid fa-truck-ramp-box mr-1"></i> Pick Up Gratis</span>' : ''}
                                </div>
                            </div>
                        </div>

                        <div class="w-full sm:w-auto flex sm:flex-col items-center sm:items-end justify-between border-t sm:border-t-0 border-orange-100 pt-3 sm:pt-0">
                            <div class="text-left sm:text-right">
                                <span class="text-xs text-gray-400 block">Total Ongkir</span>
                                <span class="text-xl font-extrabold text-darkText">Rp${item.price.toLocaleString('id-ID')}</span>
                            </div>
                            <button onclick="openBooking('${item.code}')" class="mt-2 px-6 py-2.5 bg-grad-btn text-white font-extrabold text-xs rounded-xl shadow-sm transition-all">
                                Pilih Pengiriman
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function applySortingAndFilter() {
            if (currentCalculatedResults.length > 0) {
                renderResults();
            }
        }

        // RENDER COMPARISON TABLE
        function renderComparisonTable() {
            const tbody = document.getElementById('comparison-table-body');
            if (currentCalculatedResults.length === 0) {
                tbody.innerHTML = `<tr><td colspan="7" class="p-8 text-center text-gray-500">Silakan lakukan pengecekan ongkir terlebih dahulu.</td></tr>`;
                return;
            }

            tbody.innerHTML = currentCalculatedResults.map(item => `
                <tr class="hover:bg-orange-50/40 transition-colors">
                    <td class="p-4 font-extrabold text-darkText flex items-center gap-3">
                        <div class="w-8 h-8 rounded-xl ${item.logoBg} text-white font-black text-xs flex items-center justify-center">
                            ${item.brand.substring(0, 3)}
                        </div>
                        ${item.service}
                    </td>
                    <td class="p-4"><span class="px-2.5 py-1 bg-orange-100 text-orange-950 rounded-lg text-xs font-bold">${item.type}</span></td>
                    <td class="p-4 font-semibold text-gray-700">${item.etaMin} - ${item.etaMax} Hari</td>
                    <td class="p-4 font-extrabold text-orange-700">Rp${item.price.toLocaleString('id-ID')}</td>
                    <td class="p-4">${item.pickup ? '<span class="text-green-700 font-bold"><i class="fa-solid fa-check mr-1"></i> Tersedia</span>' : '<span class="text-gray-400">Drop Off Only</span>'}</td>
                    <td class="p-4 font-bold text-gray-700"><i class="fa-solid fa-star text-amber-500 mr-1"></i> ${item.rating}</td>
                    <td class="p-4 text-center">
                        <button onclick="openBooking('${item.code}')" class="px-4 py-2 bg-grad-btn text-white font-extrabold text-xs rounded-xl">
                            Pilih
                        </button>
                    </td>
                </tr>
            `).join('');
        }

        // BOOKING MODAL LOGIC
        function openBooking(courierCode) {
            const item = currentCalculatedResults.find(c => c.code === courierCode);
            if (!item) return;

            currentSelectedBooking = item;
            document.getElementById('book-courier-name').innerText = item.service;
            document.getElementById('book-eta').innerText = `Estimasi ${item.etaMin}-${item.etaMax} Hari`;
            document.getElementById('book-price').innerText = `Rp${item.price.toLocaleString('id-ID')}`;

            document.getElementById('booking-modal').classList.remove('hidden');
        }

        function closeBookingModal() {
            document.getElementById('booking-modal').classList.add('hidden');
        }

        function confirmBooking(e) {
            e.preventDefault();
            closeBookingModal();

            // Generate Random Resi
            const resiNum = `KPST-${Math.floor(100000 + Math.random() * 900000)}`;
            document.getElementById('generated-resi').innerText = resiNum;
            document.getElementById('receipt-modal').classList.remove('hidden');
        }

        function closeReceiptModal() {
            document.getElementById('receipt-modal').classList.add('hidden');
        }

        function copyResi() {
            const resi = document.getElementById('generated-resi').innerText;
            navigator.clipboard.writeText(resi);
            alert(`Nomor Resi ${resi} berhasil disalin!`);
        }

        // TRACKING LOGIC
        function trackPackage() {
            const inputVal = document.getElementById('track-input').value.trim();
            if (!inputVal) {
                alert('Silakan masukkan nomor resi!');
                return;
            }

            const resultCard = document.getElementById('track-result');
            resultCard.classList.remove('hidden');

            document.getElementById('track-resi-num').innerText = `No. Resi: ${inputVal.toUpperCase()}`;
            
            const timeline = document.getElementById('timeline-container');
            timeline.innerHTML = `
                <div class="relative">
                    <div class="absolute -left-[31px] top-1 w-4 h-4 rounded-full bg-orange-500 ring-4 ring-orange-100"></div>
                    <div class="text-xs font-bold text-orange-800">11 Aug 2026 - 10:30 WIB</div>
                    <div class="text-sm font-extrabold text-darkText mt-0.5">Paket Dalam Perjalanan (In Transit)</div>
                    <p class="text-xs text-gray-500 mt-0.5">Paket keluar dari Hub Sorting Jakarta Transit Center menuju Kota Tujuan.</p>
                </div>

                <div class="relative">
                    <div class="absolute -left-[31px] top-1 w-4 h-4 rounded-full bg-gray-300"></div>
                    <div class="text-xs font-bold text-gray-400">11 Aug 2026 - 08:15 WIB</div>
                    <div class="text-sm font-bold text-gray-700 mt-0.5">Paket Diterima di Hub Jakarta</div>
                    <p class="text-xs text-gray-500 mt-0.5">Paket telah tiba di Drop Point KirimPasti Jakarta Barat.</p>
                </div>

                <div class="relative">
                    <div class="absolute -left-[31px] top-1 w-4 h-4 rounded-full bg-gray-300"></div>
                    <div class="text-xs font-bold text-gray-400">10 Aug 2026 - 19:00 WIB</div>
                    <div class="text-sm font-bold text-gray-700 mt-0.5">Pick Up Berhasil</div>
                    <p class="text-xs text-gray-500 mt-0.5">Kurir berhasil mengambil paket dari lokasi Pengirim.</p>
                </div>
            `;
        }

        // HISTORY LOGIC
        function saveToHistory(from, to, weight, count) {
            const item = {
                id: Date.now(),
                from,
                to,
                weight,
                count,
                date: new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit' })
            };
            searchHistory.unshift(item);
            if (searchHistory.length > 10) searchHistory.pop();
            localStorage.setItem('kp_history', JSON.stringify(searchHistory));
            renderHistory();
        }

        function renderHistory() {
            const container = document.getElementById('history-list');
            if (searchHistory.length === 0) {
                container.innerHTML = `<div class="p-8 text-center text-xs text-gray-500">Belum ada riwayat pengecekan ongkir.</div>`;
                return;
            }

            container.innerHTML = searchHistory.map(item => `
                <div class="p-4 bg-orange-50/40 rounded-2xl border border-orange-100 flex items-center justify-between">
                    <div>
                        <div class="font-extrabold text-sm text-darkText">${item.from} ➔ ${item.to}</div>
                        <div class="text-xs text-gray-500 mt-0.5">Berat: ${item.weight} Kg • ${item.count} Layanan ditemukan</div>
                    </div>
                    <span class="text-[11px] font-bold text-orange-800 bg-orange-100 px-3 py-1 rounded-full">${item.date}</span>
                </div>
            `).join('');
        }

        function clearHistory() {
            searchHistory = [];
            localStorage.removeItem('kp_history');
            renderHistory();
        }

        function openHelpModal() {
            alert('Layanan Customer Service KirimPasti aktif 24/7. Hubungi kami via WhatsApp: +62 812-3456-7890');
        }
    </script>
</body>
</html>
