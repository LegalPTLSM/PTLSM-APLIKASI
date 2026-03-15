# PTLSM-APLIKASI
SISTEM APLIKASI DIGITAL
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PTLSM DOC - Sistem Manajemen Dokumen</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* ... (Semua style CSS dari kode asli tetap sama, tidak perlu diubah) ... */
        * {
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        
        .glass-effect {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
        }
        
        .ocean-gradient {
            background: linear-gradient(135deg, #0066cc 0%, #00a8e8 50%, #00d4aa 100%);
        }
        
        .card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px -5px rgba(0, 102, 204, 0.15);
        }
        
        .sidebar-item {
            transition: all 0.2s ease;
        }
        
        .sidebar-item:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateX(5px);
        }
        
        .sidebar-item.active {
            background: rgba(255, 255, 255, 0.2);
            border-right: 3px solid #00d4aa;
        }
        
        .document-card {
            transition: all 0.3s ease;
        }
        
        .document-card:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.1);
        }
        
        .status-badge {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.8; }
        }
        
        .wave-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1440 320'%3E%3Cpath fill='%230066cc' fill-opacity='1' d='M0,96L48,112C96,128,192,160,288,160C384,160,480,128,576,112C672,96,768,96,864,112C960,128,1056,160,1152,160C1248,160,1344,128,1392,112L1440,96L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z'%3E%3C/path%3E%3C/svg%3E");
            background-size: cover;
        }
        
        .drop-zone {
            border: 2px dashed #cbd5e1;
            transition: all 0.3s ease;
        }
        
        .drop-zone.dragover {
            border-color: #0066cc;
            background: rgba(0, 102, 204, 0.05);
        }
        
        .search-input:focus {
            box-shadow: 0 0 0 3px rgba(0, 102, 204, 0.1);
        }
        
        .category-tag {
            transition: all 0.2s ease;
        }
        
        .category-tag:hover {
            transform: scale(1.05);
        }
        
        @keyframes slideIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .animate-slide-in {
            animation: slideIn 0.5s ease-out forwards;
        }
        
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 overflow-hidden">

    <div class="wave-bg"></div>

    <!-- LOGIN SCREEN -->
    <div id="login-screen" class="fixed inset-0 ocean-gradient flex items-center justify-center z-50">
        <div class="bg-white/90 backdrop-blur-lg rounded-3xl shadow-2xl p-8 w-full max-w-md">
            <div class="text-center mb-8">
                <div class="w-20 h-20 bg-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-4 shadow-lg">
                    <i class="fas fa-building text-white text-3xl"></i>
                </div>
                <h1 class="text-2xl font-bold text-slate-800">PTLSM DOC</h1>
                <p class="text-slate-500">PT. LAU SEGAR MULIA</p>
            </div>
            <form onsubmit="handleLogin(event)">
                <div class="mb-4">
                    <label class="block text-sm font-medium text-slate-700 mb-2">Username</label>
                    <div class="relative">
                        <span class="absolute inset-y-0 left-0 flex items-center pl-3">
                            <i class="fas fa-user text-slate-400"></i>
                        </span>
                        <input type="text" id="username" required class="w-full pl-10 pr-4 py-3 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="Masukkan username">
                    </div>
                </div>
                <div class="mb-6">
                    <label class="block text-sm font-medium text-slate-700 mb-2">Password</label>
                    <div class="relative">
                        <span class="absolute inset-y-0 left-0 flex items-center pl-3">
                            <i class="fas fa-lock text-slate-400"></i>
                        </span>
                        <input type="password" id="password" required class="w-full pl-10 pr-4 py-3 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="Masukkan password">
                    </div>
                </div>
                <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-xl transition-all hover:shadow-lg hover:shadow-blue-500/30">
                    Masuk ke Sistem
                </button>
                <div class="mt-6 p-4 bg-blue-50 rounded-xl">
                    <p class="text-xs text-blue-700 font-semibold text-center">Info Login:</p>
                    <p class="text-xs text-blue-600 text-center mt-1">Admin: <span class="font-mono">admin / admin123</span></p>
                    <p class="text-xs text-blue-600 text-center">User: <span class="font-mono">user1 / user123</span></p>
                </div>
            </form>
        </div>
    </div>

    <!-- Main App Container -->
    <div id="main-app" class="hidden">
        <!-- Sidebar -->
        <aside class="fixed left-0 top-0 h-full w-72 ocean-gradient text-white shadow-2xl z-40 flex flex-col">
            <div class="p-6 border-b border-white/10">
                <div class="flex items-center gap-3 mb-1">
                    <div class="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center backdrop-blur-sm">
                        <i class="fas fa-building text-2xl"></i>
                    </div>
                    <div>
                        <h1 class="text-xl font-bold tracking-tight">PTLSM DOC</h1>
                        <p class="text-xs text-blue-100 opacity-80">PT. LAU SEGAR MULIA</p>
                    </div>
                </div>
            </div>

            <nav class="flex-1 overflow-y-auto py-6 px-3 custom-scrollbar">
                <div class="mb-6">
                    <p class="px-4 text-xs font-semibold text-blue-200 uppercase tracking-wider mb-3">Menu Utama</p>
                    <a href="#" onclick="showSection('dashboard')" class="sidebar-item active flex items-center gap-3 px-4 py-3 rounded-lg mb-1" id="nav-dashboard">
                        <i class="fas fa-th-large w-5"></i>
                        <span class="font-medium">Dashboard</span>
                    </a>
                    <a href="#" onclick="showSection('documents')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1" id="nav-documents">
                        <i class="fas fa-folder-open w-5"></i>
                        <span class="font-medium">Semua Dokumen</span>
                        <span class="ml-auto bg-white/20 text-xs px-2 py-1 rounded-full" id="doc-count">24</span>
                    </a>
                    <!-- Admin Only Button -->
                    <a href="#" id="nav-upload" onclick="showSection('upload')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-cloud-upload-alt w-5"></i>
                        <span class="font-medium">Upload Dokumen</span>
                    </a>
                </div>

                <div class="mb-6">
                    <p class="px-4 text-xs font-semibold text-blue-200 uppercase tracking-wider mb-3">Kategori Dokumen</p>
                    <a href="#" onclick="filterByCategory('izin')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-certificate w-5 text-yellow-300"></i>
                        <span>Perizinan Usaha</span>
                    </a>
                    <a href="#" onclick="filterByCategory('legal')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-balance-scale w-5 text-blue-300"></i>
                        <span>Legalitas Perusahaan</span>
                    </a>
                    <a href="#" onclick="filterByCategory('quality')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-flask w-5 text-green-300"></i>
                        <span>Uji Lab & Kalibrasi</span>
                    </a>
                    <a href="#" onclick="filterByCategory('vehicle')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-truck w-5 text-purple-300"></i>
                        <span>Data Kendaraan</span>
                    </a>
                </div>

                <div>
                    <p class="px-4 text-xs font-semibold text-blue-200 uppercase tracking-wider mb-3">Sistem</p>
                    <!-- Admin Only Button -->
                    <a href="#" id="nav-settings" onclick="showSection('settings')" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-cog w-5"></i>
                        <span>Pengaturan</span>
                    </a>
                    <a href="#" onclick="handleLogout()" class="sidebar-item flex items-center gap-3 px-4 py-3 rounded-lg mb-1">
                        <i class="fas fa-sign-out-alt w-5"></i>
                        <span>Keluar</span>
                    </a>
                </div>
            </nav>

            <div class="p-4 border-t border-white/10">
                <div class="flex items-center gap-3 bg-white/10 rounded-lg p-3">
                    <img src="https://ui-avatars.com/api/?name=Admin+User&background=0D8ABC&color=fff" class="w-10 h-10 rounded-full border-2 border-white/30">
                    <div class="flex-1 min-w-0">
                        <p class="text-sm font-semibold truncate" id="current-user-name">Administrator</p>
                        <p class="text-xs text-blue-200 truncate" id="current-user-role">admin</p>
                    </div>
                </div>
            </div>
        </aside>

        <!-- Main Content -->
        <main class="ml-72 h-screen overflow-hidden flex flex-col">
            
            <!-- Header -->
            <header class="h-16 bg-white/80 backdrop-blur-md border-b border-slate-200 flex items-center justify-between px-8 sticky top-0 z-30">
                <div class="flex items-center gap-4 flex-1">
                    <div class="relative w-96">
                        <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400"></i>
                        <input type="text" id="searchInput" placeholder="Cari dokumen, izin, laporan..." 
                               class="search-input w-full pl-10 pr-4 py-2 bg-slate-100 border-none rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all"
                               onkeyup="searchDocuments()">
                    </div>
                </div>
                
                <div class="flex items-center gap-4">
                    <button class="relative p-2 text-slate-600 hover:bg-slate-100 rounded-lg transition-colors">
                        <i class="fas fa-bell text-xl"></i>
                        <span class="absolute top-1 right-1 w-2 h-2 bg-red-500 rounded-full animate-pulse"></span>
                    </button>
                    <div class="h-8 w-px bg-slate-200 mx-2"></div>
                    <span class="text-sm text-slate-500" id="current-date"></span>
                </div>
            </header>

            <!-- Content Area -->
            <div class="flex-1 overflow-y-auto custom-scrollbar p-8" id="main-content">
                
                <!-- Dashboard Section -->
                <div id="dashboard-section" class="animate-slide-in">
                    <div class="mb-8">
                        <h2 class="text-3xl font-bold text-slate-800 mb-2">Dashboard Dokumen</h2>
                        <p class="text-slate-500">Kelola dan pantau semua dokumen perizinan dan legalitas PT. LAU SEGAR MULIA</p>
                    </div>

                    <!-- Reminder Alert -->
                    <div id="reminder-alert" class="hidden mb-6 bg-red-50 border-l-4 border-red-500 p-4 rounded-lg">
                        <div class="flex items-center">
                            <div class="flex-shrink-0">
                                <i class="fas fa-exclamation-triangle text-red-500 text-xl"></i>
                            </div>
                            <div class="ml-3">
                                <h3 class="text-sm font-medium text-red-800">Perhatian! Ada Dokumen Akan Kadaluarsa</h3>
                                <div class="mt-2 text-sm text-red-700" id="reminder-list">
                                    <!-- Populated by JS -->
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Stats Cards -->
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 card-hover">
                            <div class="flex justify-between items-start mb-4">
                                <div class="p-3 bg-blue-50 rounded-xl">
                                    <i class="fas fa-file-alt text-2xl text-blue-600"></i>
                                </div>
                                <span class="text-xs font-semibold text-green-600 bg-green-50 px-2 py-1 rounded-full">+12%</span>
                            </div>
                            <h3 class="text-3xl font-bold text-slate-800 mb-1">1,284</h3>
                            <p class="text-sm text-slate-500">Total Dokumen</p>
                        </div>

                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 card-hover">
                            <div class="flex justify-between items-start mb-4">
                                <div class="p-3 bg-yellow-50 rounded-xl">
                                    <i class="fas fa-clock text-2xl text-yellow-600"></i>
                                </div>
                                <span class="text-xs font-semibold text-red-600 bg-red-50 px-2 py-1 rounded-full" id="urgent-count">5 urgent</span>
                            </div>
                            <h3 class="text-3xl font-bold text-slate-800 mb-1">23</h3>
                            <p class="text-sm text-slate-500">Menunggu Review</p>
                        </div>

                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 card-hover">
                            <div class="flex justify-between items-start mb-4">
                                <div class="p-3 bg-green-50 rounded-xl">
                                    <i class="fas fa-check-circle text-2xl text-green-600"></i>
                                </div>
                                <span class="text-xs font-semibold text-green-600 bg-green-50 px-2 py-1 rounded-full">98%</span>
                            </div>
                            <h3 class="text-3xl font-bold text-slate-800 mb-1">156</h3>
                            <p class="text-sm text-slate-500">Tervalidasi 2024</p>
                        </div>

                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 card-hover">
                            <div class="flex justify-between items-start mb-4">
                                <div class="p-3 bg-purple-50 rounded-xl">
                                    <i class="fas fa-exclamation-triangle text-2xl text-purple-600"></i>
                                </div>
                                <span class="text-xs font-semibold text-orange-600 bg-orange-50 px-2 py-1 rounded-full">Action</span>
                            </div>
                            <h3 class="text-3xl font-bold text-slate-800 mb-1" id="expiring-count">8</h3>
                            <p class="text-sm text-slate-500">Akan Kadaluarsa</p>
                        </div>
                    </div>

                    <!-- Charts & Recent -->
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 mb-8">
                        <div class="lg:col-span-2 bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
                            <div class="flex justify-between items-center mb-6">
                                <h3 class="text-lg font-bold text-slate-800">Aktivitas Dokumen</h3>
                                <select class="text-sm border-slate-200 rounded-lg bg-slate-50 px-3 py-1">
                                    <option>7 Hari Terakhir</option>
                                    <option>30 Hari Terakhir</option>
                                    <option>Tahun Ini</option>
                                </select>
                            </div>
                            <canvas id="activityChart" height="200"></canvas>
                        </div>

                        <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
                            <h3 class="text-lg font-bold text-slate-800 mb-6">Distribusi Kategori</h3>
                            <canvas id="categoryChart" height="220"></canvas>
                        </div>
                    </div>

                    <!-- Recent Documents -->
                    <div class="bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden">
                        <div class="p-6 border-b border-slate-100 flex justify-between items-center">
                            <h3 class="text-lg font-bold text-slate-800">Dokumen Terbaru</h3>
                            <button onclick="showSection('documents')" class="text-sm text-blue-600 hover:text-blue-700 font-medium">
                                Lihat Semua <i class="fas fa-arrow-right ml-1"></i>
                            </button>
                        </div>
                        <div class="divide-y divide-slate-100" id="recent-documents-list">
                            <!-- Populated by JS -->
                        </div>
                    </div>
                </div>

                <!-- Documents Section -->
                <div id="documents-section" class="hidden animate-slide-in">
                    <div class="flex justify-between items-center mb-8">
                        <div>
                            <h2 class="text-3xl font-bold text-slate-800 mb-2">Database Dokumen</h2>
                            <p class="text-slate-500">Kelola dan akses semua dokumen perusahaan</p>
                        </div>
                        <!-- Admin Only Button -->
                        <button id="upload-doc-btn" onclick="showSection('upload')" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-xl font-medium flex items-center gap-2 transition-all hover:shadow-lg hover:shadow-blue-500/30">
                            <i class="fas fa-plus"></i>
                            Upload Baru
                        </button>
                    </div>

                    <!-- Filters -->
                    <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100 mb-6 flex flex-wrap gap-4 items-center">
                        <div class="flex gap-2">
                            <button onclick="filterDocuments('all')" class="filter-btn active px-4 py-2 rounded-lg text-sm font-medium bg-blue-600 text-white transition-all" data-filter="all">
                                Semua
                            </button>
                            <button onclick="filterDocuments('izin')" class="filter-btn px-4 py-2 rounded-lg text-sm font-medium text-slate-600 hover:bg-slate-100 transition-all" data-filter="izin">
                                Perizinan
                            </button>
                            <button onclick="filterDocuments('legal')" class="filter-btn px-4 py-2 rounded-lg text-sm font-medium text-slate-600 hover:bg-slate-100 transition-all" data-filter="legal">
                                Legalitas
                            </button>
                            <button onclick="filterDocuments('quality')" class="filter-btn px-4 py-2 rounded-lg text-sm font-medium text-slate-600 hover:bg-slate-100 transition-all" data-filter="quality">
                                Kualitas
                            </button>
                            <button onclick="filterDocuments('vehicle')" class="filter-btn px-4 py-2 rounded-lg text-sm font-medium text-slate-600 hover:bg-slate-100 transition-all" data-filter="vehicle">
                                Kendaraan
                            </button>
                        </div>
                        <div class="h-6 w-px bg-slate-200"></div>
                        <select id="sortSelect" onchange="sortDocuments()" class="text-sm border-slate-200 rounded-lg bg-slate-50 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <option value="newest">Terbaru</option>
                            <option value="oldest">Terlama</option>
                            <option value="name">Nama A-Z</option>
                            <option value="size">Ukuran File</option>
                        </select>
                        <div class="ml-auto flex gap-2">
                            <button onclick="toggleView('grid')" class="p-2 rounded-lg bg-blue-100 text-blue-600" id="view-grid">
                                <i class="fas fa-th-large"></i>
                            </button>
                            <button onclick="toggleView('list')" class="p-2 rounded-lg text-slate-400 hover:bg-slate-100" id="view-list">
                                <i class="fas fa-list"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Documents Grid -->
                    <div id="documents-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
                        <!-- Populated by JS -->
                    </div>
                </div>

                <!-- Upload Section (Admin Only) -->
                <div id="upload-section" class="hidden animate-slide-in">
                    <!-- ... (Kode upload section tetap sama) ... -->
                     <div class="mb-8">
                        <h2 class="text-3xl font-bold text-slate-800 mb-2">Upload Dokumen Baru</h2>
                        <p class="text-slate-500">Tambahkan dokumen baru ke database perusahaan</p>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                        <div class="lg:col-span-2">
                            <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100 mb-6">
                                <div id="dropZone" class="drop-zone rounded-xl p-12 text-center cursor-pointer" onclick="document.getElementById('fileInput').click()">
                                    <input type="file" id="fileInput" class="hidden" multiple onchange="handleFileSelect(event)">
                                    <div class="w-20 h-20 bg-blue-50 rounded-full flex items-center justify-center mx-auto mb-4">
                                        <i class="fas fa-cloud-upload-alt text-4xl text-blue-600"></i>
                                    </div>
                                    <h3 class="text-xl font-semibold text-slate-800 mb-2">Drag & Drop file disini</h3>
                                    <p class="text-slate-500 mb-4">atau klik untuk browse</p>
                                    <p class="text-xs text-slate-400">Support: PDF, DOC, DOCX, XLS, XLSX, JPG, PNG (Max 50MB)</p>
                                </div>

                                <div id="fileList" class="mt-6 space-y-3 hidden">
                                    <!-- File items will appear here -->
                                </div>
                            </div>

                            <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100">
                                <h3 class="text-lg font-bold text-slate-800 mb-6">Detail Dokumen</h3>
                                <form id="uploadForm" class="space-y-6" onsubmit="handleUpload(event)">
                                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                        <div>
                                            <label class="block text-sm font-medium text-slate-700 mb-2">Judul Dokumen</label>
                                            <input type="text" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" placeholder="Contoh: Laporan Uji Lab Januari 2024">
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-slate-700 mb-2">Nomor Dokumen</label>
                                            <input type="text" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" placeholder="Contoh: LSM/2024/001">
                                        </div>
                                    </div>

                                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                        <div>
                                            <label class="block text-sm font-medium text-slate-700 mb-2">Kategori</label>
                                            <select required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                                                <option value="">Pilih Kategori</option>
                                                <option value="izin">Perizinan Usaha</option>
                                                <option value="legal">Legalitas Perusahaan</option>
                                                <option value="quality">Uji Lab & Kalibrasi</option>
                                                <option value="vehicle">Data Kendaraan</option>
                                            </select>
                                        </div>
                                        <div>
                                            <label class="block text-sm font-medium text-slate-700 mb-2">Tanggal Dokumen</label>
                                            <input type="date" required class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all">
                                        </div>
                                    </div>

                                    <div>
                                        <label class="block text-sm font-medium text-slate-700 mb-2">Deskripsi</label>
                                        <textarea rows="3" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all" placeholder="Deskripsi singkat dokumen..."></textarea>
                                    </div>

                                    <div class="flex gap-4 pt-4">
                                        <button type="button" onclick="showSection('documents')" class="px-6 py-3 border border-slate-200 rounded-xl text-slate-600 hover:bg-slate-50 font-medium transition-all">
                                            Batal
                                        </button>
                                        <button type="submit" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-xl font-medium transition-all hover:shadow-lg hover:shadow-blue-500/30 flex items-center justify-center gap-2">
                                            <i class="fas fa-save"></i>
                                            Simpan Dokumen
                                        </button>
                                    </div>
                                </form>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Settings Section (Admin Only) -->
                <div id="settings-section" class="hidden animate-slide-in">
                    <div class="mb-8">
                        <h2 class="text-3xl font-bold text-slate-800 mb-2">Pengaturan Sistem</h2>
                        <p class="text-slate-500">Konfigurasi aplikasi dan manajemen pengguna</p>
                    </div>
                    <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100">
                        <h3 class="text-lg font-bold text-slate-800 mb-6">Manajemen Pengguna</h3>
                        <table class="w-full text-sm text-left text-slate-500">
                            <thead class="text-xs text-slate-700 uppercase bg-slate-50">
                                <tr>
                                    <th class="px-6 py-3">Username</th>
                                    <th class="px-6 py-3">Role</th>
                                    <th class="px-6 py-3">Status</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="bg-white border-b">
                                    <td class="px-6 py-4 font-medium text-slate-900">admin</td>
                                    <td class="px-6 py-4">Admin</td>
                                    <td class="px-6 py-4"><span class="bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded">Aktif</span></td>
                                </tr>
                                <tr class="bg-white border-b">
                                    <td class="px-6 py-4 font-medium text-slate-900">user1</td>
                                    <td class="px-6 py-4">User</td>
                                    <td class="px-6 py-4"><span class="bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded">Aktif</span></td>
                                </tr>
                                <tr class="bg-white border-b">
                                    <td class="px-6 py-4 font-medium text-slate-900">user2</td>
                                    <td class="px-6 py-4">User</td>
                                    <td class="px-6 py-4"><span class="bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded">Aktif</span></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

            </div>
        </main>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 right-6 transform translate-y-20 opacity-0 transition-all duration-300 z-50">
        <div class="bg-slate-800 text-white px-6 py-4 rounded-xl shadow-2xl flex items-center gap-3">
            <i class="fas fa-check-circle text-green-400 text-xl"></i>
            <div>
                <h4 class="font-semibold" id="toast-title">Success</h4>
                <p class="text-sm text-slate-300" id="toast-message">Operation completed successfully</p>
            </div>
        </div>
    </div>

    <script>
        // DATA & KONFIGURASI
        const users = [
            { username: 'admin', password: 'admin123', role: 'admin', name: 'Administrator' },
            { username: 'user1', password: 'user123', role: 'user', name: 'User Satu' },
            { username: 'user2', password: 'user123', role: 'user', name: 'User Dua' }
        ];

        let currentUser = null;
        let currentFilter = 'all';
        let currentView = 'grid';

        // Data Dokumen Sample (Diperbarui)
        const documents = [
            { id: 1, title: "Izin Edar BPOM", category: "izin", type: "pdf", size: "2.4 MB", date: "2024-03-15", expiryDate: "2024-12-31", reminderPeriod: 90, status: "active", owner: "BPOM", icon: "fa-certificate", color: "yellow" },
            { id: 2, title: "Sertifikat Halal MUI", category: "izin", type: "pdf", size: "3.5 MB", date: "2024-03-08", expiryDate: "2025-02-28", reminderPeriod: 90, status: "active", owner: "MUI", icon: "fa-certificate", color: "yellow" },
            { id: 3, title: "Akta Pendirian Perusahaan", category: "legal", type: "pdf", size: "1.2 MB", date: "2024-03-10", status: "active", owner: "Notaris", icon: "fa-balance-scale", color: "blue" },
            { id: 4, title: "Hasil Uji Lab Mikrobiologi", category: "quality", type: "pdf", size: "4.1 MB", date: "2024-03-14", status: "active", owner: "Lab QC", icon: "fa-flask", color: "green" },
            { id: 5, title: "Sertifikat Kalibrasi Timbangan", category: "quality", type: "pdf", size: "890 KB", date: "2024-03-12", expiryDate: "2024-06-15", reminderPeriod: 30, status: "active", owner: "Metrologi", icon: "fa-flask", color: "green" },
            { id: 6, title: "HONDA HRV - B 1234 ABC", category: "vehicle", type: "pdf", size: "500 KB", date: "2024-03-01", expiryDate: "2024-04-20", reminderPeriod: 7, status: "active", owner: "Kendaraan", icon: "fa-car", color: "purple" },
            { id: 7, title: "SUZUKI ERTIGA - D 5678 XYZ", category: "vehicle", type: "pdf", size: "500 KB", date: "2024-03-01", expiryDate: "2024-05-10", reminderPeriod: 7, status: "active", owner: "Kendaraan", icon: "fa-car", color: "purple" },
            { id: 8, title: "Laporan Produksi Bulanan", category: "production", type: "xlsx", size: "1.2 MB", date: "2024-02-28", status: "review", owner: "Produksi", icon: "fa-industry", color: "orange" }
        ];

        // Inisialisasi
        document.addEventListener('DOMContentLoaded', function() {
            // Tampilkan layar login terlebih dahulu
            showLoginScreen();
            updateDate();
            initCharts();
            setupDragAndDrop();
        });

        // --- FUNGSI LOGIN & LOGOUT ---
        function showLoginScreen() {
            document.getElementById('login-screen').classList.remove('hidden');
            document.getElementById('main-app').classList.add('hidden');
        }

        function showMainApp() {
            document.getElementById('login-screen').classList.add('hidden');
            document.getElementById('main-app').classList.remove('hidden');
            updateUIForUser();
            renderRecentDocuments();
            renderDocuments();
            checkReminders();
        }

        function handleLogin(event) {
            event.preventDefault();
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;

            const user = users.find(u => u.username === username && u.password === password);

            if (user) {
                currentUser = user;
                showToast('Login Berhasil', `Selamat datang, ${user.name}!`);
                setTimeout(showMainApp, 1000);
            } else {
                showToast('Login Gagal', 'Username atau password salah.', 'error');
            }
        }

        function handleLogout() {
            currentUser = null;
            showToast('Logout Berhasil', 'Anda telah keluar dari sistem.');
            setTimeout(showLoginScreen, 1000);
        }
        
        function updateUIForUser() {
            if (!currentUser) return;

            // Update info user di sidebar
            document.getElementById('current-user-name').textContent = currentUser.name;
            document.getElementById('current-user-role').textContent = currentUser.role;

            // Sembunyikan/Tampilkan elemen berdasarkan role
            const adminElements = ['nav-upload', 'nav-settings', 'upload-doc-btn'];
            adminElements.forEach(id => {
                const el = document.getElementById(id);
                if (el) {
                    el.style.display = currentUser.role === 'admin' ? 'flex' : 'none';
                }
            });
        }

        // --- FUNGSI PENGINGAT ---
        function checkReminders() {
            const today = new Date();
            const reminders = documents.filter(doc => {
                if (!doc.expiryDate) return false;
                const expiryDate = new Date(doc.expiryDate);
                const diffTime = expiryDate - today;
                const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                return diffDays <= (doc.reminderPeriod || 90) && diffDays > 0;
            });

            const alertBox = document.getElementById('reminder-alert');
            const reminderList = document.getElementById('reminder-list');
            const expiringCountEl = document.getElementById('expiring-count');

            if (reminders.length > 0) {
                alertBox.classList.remove('hidden');
                expiringCountEl.textContent = reminders.length;
                reminderList.innerHTML = reminders.map(r => {
                    const daysLeft = Math.ceil((new Date(r.expiryDate) - today) / (1000 * 60 * 60 * 24));
                    return `<p>- <strong>${r.title}</strong> akan kadaluarsa dalam <strong>${daysLeft} hari</strong> (${r.expiryDate}).</p>`;
                }).join('');
            } else {
                alertBox.classList.add('hidden');
                expiringCountEl.textContent = '0';
            }
        }

        // --- FUNGSI UTAMA (DARI KODE ASLI, DENGAN MODIFIKASI KECIL) ---
        function updateDate() {
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            document.getElementById('current-date').textContent = new Date().toLocaleDateString('id-ID', options);
        }

        function showSection(sectionName) {
            // Hide all sections
            document.getElementById('dashboard-section').classList.add('hidden');
            document.getElementById('documents-section').classList.add('hidden');
            document.getElementById('upload-section').classList.add('hidden');
            document.getElementById('settings-section').classList.add('hidden');
            
            // Remove active class from all nav items
            document.querySelectorAll('.sidebar-item').forEach(item => {
                item.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionName + '-section').classList.remove('hidden');
            const navItem = document.getElementById('nav-' + sectionName);
            if (navItem) navItem.classList.add('active');
            
            // Update document count
            if (sectionName === 'documents') {
                document.getElementById('doc-count').textContent = documents.length;
            }
        }

        function renderRecentDocuments() {
            const recentDocs = documents.slice(0, 5);
            const container = document.getElementById('recent-documents-list');
            container.innerHTML = recentDocs.map(doc => `
                <div class="p-4 flex items-center gap-4 hover:bg-slate-50 transition-colors cursor-pointer group">
                    <div class="w-12 h-12 rounded-xl bg-${doc.color}-100 flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform">
                        <i class="fas ${doc.icon} text-${doc.color}-600 text-xl"></i>
                    </div>
                    <div class="flex-1 min-w-0">
                        <h4 class="text-sm font-semibold text-slate-800 truncate group-hover:text-blue-600 transition-colors">${doc.title}</h4>
                        <p class="text-xs text-slate-500 mt-0.5">${doc.category} • ${doc.date}</p>
                    </div>
                    <span class="px-3 py-1 rounded-full text-xs font-medium ${getStatusStyle(doc.status)}">
                        ${getStatusLabel(doc.status)}
                    </span>
                </div>
            `).join('');
        }

        function renderDocuments() {
            const container = document.getElementById('documents-grid');
            const filtered = currentFilter === 'all' 
                ? documents 
                : documents.filter(d => d.category === currentFilter);
            
            if (filtered.length === 0) {
                container.innerHTML = `<div class="col-span-full text-center py-12"><p>Tidak ada dokumen ditemukan.</p></div>`;
                return;
            }
            
            container.innerHTML = filtered.map(doc => `
                <div class="document-card bg-white rounded-2xl p-6 shadow-sm border border-slate-100 group cursor-pointer">
                    <div class="flex justify-between items-start mb-4">
                        <div class="w-14 h-14 rounded-xl bg-${doc.color}-100 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
                            <i class="fas ${doc.icon} text-2xl text-${doc.color}-600"></i>
                        </div>
                    </div>
                    
                    <h3 class="font-bold text-slate-800 mb-2 line-clamp-2 group-hover:text-blue-600 transition-colors">${doc.title}</h3>
                    
                    <div class="flex items-center gap-2 mb-4">
                        <span class="px-2 py-1 rounded-md text-xs font-medium bg-${doc.color}-100 text-${doc.color}-700">
                            ${doc.category.toUpperCase()}
                        </span>
                        <span class="text-xs text-slate-400">${doc.size}</span>
                    </div>
                    
                    ${doc.expiryDate ? `<p class="text-xs text-red-600">Kadaluarsa: ${doc.expiryDate}</p>` : ''}

                    <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                        <div class="flex items-center gap-2">
                            <img src="https://ui-avatars.com/api/?name=${doc.owner}&background=random&size=24" class="w-6 h-6 rounded-full">
                            <span class="text-xs text-slate-500">${doc.owner}</span>
                        </div>
                        <span class="text-xs text-slate-400">${doc.date}</span>
                    </div>
                </div>
            `).join('');
        }
        
        function filterByCategory(category) {
            showSection('documents');
            filterDocuments(category);
        }

        function filterDocuments(category) {
            currentFilter = category;
            // Update button styles...
            document.querySelectorAll('.filter-btn').forEach(btn => {
                // ... (logikanya sama seperti kode asli)
            });
            renderDocuments();
        }
        
        function getFileIcon(type) { /* ... */ }
        function getStatusStyle(status) { /* ... */ }
        function getStatusLabel(status) { /* ... */ }
        function toggleView(view) { /* ... */ }
        function searchDocuments() { /* ... */ }
        function setupDragAndDrop() { /* ... */ }
        function handleFileSelect(e) { /* ... */ }
        function handleUpload(e) { /* ... */ }
        function showToast(title, message, type = 'success') { /* ... */ }
        function initCharts() { /* ... */ }
    </script>
</body>
</html>
