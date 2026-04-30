<!DOCTYPE html>
<html lang="id" data-bs-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HOS-IS | Comprehensive System Report</title>
    
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        :root {
            --primary-bg: #0f172a;
            --secondary-bg: #1e293b;
            --accent-blue: #3b82f6;
            --accent-green: #10b981;
            --accent-orange: #f59e0b;
            --accent-red: #ef4444;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: var(--primary-bg);
            color: var(--text-main);
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        /* Navbar */
        .navbar-custom {
            background-color: rgba(15, 23, 42, 0.95) !important;
            backdrop-filter: blur(15px);
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        /* Hero / Header */
        .hero {
            padding: 150px 0 100px;
            background: radial-gradient(circle at 10% 20%, rgba(59, 130, 246, 0.15) 0%, transparent 50%),
                        radial-gradient(circle at 90% 80%, rgba(16, 185, 129, 0.1) 0%, transparent 50%);
            position: relative;
        }

        .system-logo {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #1e293b, #0f172a);
            border: 2px solid rgba(255,255,255,0.1);
            border-radius: 20px;
            font-size: 2.5rem;
            color: var(--accent-blue);
            box-shadow: 0 15px 30px rgba(0,0,0,0.5);
            margin-bottom: 20px;
        }

        /* Mockup CSS (Mobile & Web Support) */
        .mockup-container {
            display: flex;
            align-items: flex-end;
            justify-content: center;
            gap: 20px;
            margin-top: 50px;
            flex-wrap: wrap;
        }

        .web-mockup {
            width: 500px;
            height: 320px;
            background: var(--secondary-bg);
            border-radius: 12px 12px 0 0;
            border: 4px solid #334155;
            border-bottom: none;
            position: relative;
            box-shadow: 0 20px 40px rgba(0,0,0,0.6);
            overflow: hidden;
        }
        .web-mockup::before {
            content: '•••';
            position: absolute;
            top: 5px; left: 15px;
            color: #64748b;
            font-size: 1.5rem;
            letter-spacing: 2px;
            line-height: 0.5;
        }
        .web-mockup-inner {
            margin-top: 25px;
            height: 100%;
            background: #0f172a;
            border-top: 1px solid #334155;
            display: flex;
        }

        .mobile-mockup {
            width: 160px;
            height: 320px;
            background: var(--primary-bg);
            border-radius: 24px;
            border: 6px solid #475569;
            position: relative;
            box-shadow: -10px 10px 30px rgba(0,0,0,0.5);
            overflow: hidden;
            z-index: 2;
        }
        .mobile-mockup::before {
            content: '';
            position: absolute;
            top: 0; left: 50%;
            transform: translateX(-50%);
            width: 60px; height: 15px;
            background: #475569;
            border-radius: 0 0 10px 10px;
        }
        .mobile-content { padding: 30px 10px 10px; }

        @media (max-width: 768px) {
            .web-mockup { width: 100%; height: 250px; }
            .mobile-mockup { display: none; } /* Hide on small screens to save space */
        }

        /* Section Cards */
        .feature-card {
            background: var(--secondary-bg);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 16px;
            padding: 25px;
            height: 100%;
            transition: 0.3s;
        }
        .feature-card:hover {
            transform: translateY(-5px);
            border-color: rgba(59, 130, 246, 0.4);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }
        .feature-icon {
            width: 50px; height: 50px;
            border-radius: 12px;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.5rem; margin-bottom: 20px;
        }

        /* Tab Customization */
        .nav-pills .nav-link {
            color: var(--text-muted);
            border-radius: 50px;
            padding: 12px 30px;
            font-weight: 600;
            border: 1px solid transparent;
            margin: 0 5px 10px;
        }
        .nav-pills .nav-link.active {
            background-color: var(--accent-blue);
            color: white;
            box-shadow: 0 4px 15px rgba(59, 130, 246, 0.4);
        }

        /* Accordion Customization */
        .accordion-item {
            background-color: var(--secondary-bg);
            border: 1px solid rgba(255,255,255,0.05);
            margin-bottom: 10px;
            border-radius: 12px !important;
            overflow: hidden;
        }
        .accordion-button {
            background-color: var(--secondary-bg);
            color: var(--text-main);
            font-weight: 600;
            padding: 20px;
            box-shadow: none !important;
        }
        .accordion-button:not(.collapsed) {
            background-color: rgba(59, 130, 246, 0.1);
            color: #60a5fa;
        }
        .accordion-button::after { filter: invert(1); }
        .accordion-body {
            color: var(--text-muted);
            line-height: 1.7;
        }
        
        .list-check li {
            position: relative;
            padding-left: 30px;
            margin-bottom: 12px;
        }
        .list-check li::before {
            content: '\f058';
            font-family: 'Font Awesome 6 Free';
            font-weight: 900;
            position: absolute;
            left: 0; top: 2px;
            color: var(--accent-green);
        }

        .badge-system { font-size: 0.75rem; letter-spacing: 1px; }

        /* Browser Mockup UI (Untuk Representasi Antarmuka) */
        .browser-window { background: #1e293b; border-radius: 12px; border: 1px solid #334155; overflow: hidden; box-shadow: 0 15px 30px rgba(0,0,0,0.5); transition: transform 0.3s ease; }
        .browser-window:hover { transform: translateY(-8px); border-color: #3b82f6; }
        .browser-header { background: #0f172a; padding: 12px 15px; display: flex; gap: 8px; align-items: center; border-bottom: 1px solid #334155; }
        .browser-dot { width: 12px; height: 12px; border-radius: 50%; }
        .dot-red { background: #ef4444; }
        .dot-yellow { background: #f59e0b; }
        .dot-green { background: #10b981; }
        .browser-body { padding: 20px; min-height: 280px; display: flex; flex-direction: column; gap: 12px; }
        
        /* Click & Sound Effect */
        .click-effect { transition: transform 0.1s ease-in-out !important; }
        .click-effect:active { transform: scale(0.95) !important; }

        /* Modern Logo Styling */
        @keyframes floatLogo {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
            100% { transform: translateY(0px); }
        }
        .modern-logo-nav {
            height: 26px; /* Diperkecil dari sebelumnya */
            transition: all 0.3s ease;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.3));
        }
        .modern-logo-nav:hover {
            transform: scale(1.08) rotate(-3deg);
            filter: drop-shadow(0 4px 12px rgba(59, 130, 246, 0.6));
        }
        .modern-logo-hero {
            max-width: 160px; /* Diperkecil agar lebih elegan */
            animation: floatLogo 4s ease-in-out infinite; /* Animasi melayang halus */
            filter: drop-shadow(0 10px 25px rgba(59, 130, 246, 0.35)); /* Efek cahaya kebiruan */
            transition: all 0.3s ease;
        }
        .modern-logo-hero:hover {
            transform: scale(1.05);
            filter: drop-shadow(0 15px 35px rgba(16, 185, 129, 0.45)); /* Berubah cahaya kehijauan saat di-hover */
            animation-play-state: paused;
        }
    </style>
</head>
<body data-bs-spy="scroll" data-bs-target="#navbar" tabindex="0">

    <!-- Audio Effect -->
    <audio id="sound-click" src="https://assets.mixkit.co/active_storage/sfx/2568/2568-preview.mp3" preload="auto"></audio>

    <!-- Navigation -->
    <nav id="navbar" class="navbar navbar-expand-lg navbar-dark navbar-custom fixed-top">
        <div class="container">
            <a class="navbar-brand fw-bold d-flex align-items-center" href="#">
                <img src="https://i.imgur.com/fZGUZvW.png" alt="HOSFIT Logo" class="me-3 modern-logo-nav click-effect">
                HOS-IS REPORT
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto fw-medium">
                    <li class="nav-item"><a class="nav-link" href="#overview">Overview</a></li>
                    <li class="nav-item"><a class="nav-link" href="#gudang">Sistem Gudang</a></li>
                    <li class="nav-item"><a class="nav-link" href="#keuangan">Sistem Keuangan</a></li>
                    <li class="nav-item"><a class="nav-link" href="#owner">Dashboard Owner</a></li>
                    <li class="nav-item"><a class="nav-link" href="#tech">Teknologi</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="overview" class="hero text-center">
        <div class="container">
            <div class="mb-4">
                <img src="https://i.imgur.com/eJ5G3qx.png" alt="HOS-IS Logo" class="img-fluid modern-logo-hero click-effect">
            </div>
            <span class="badge bg-primary bg-opacity-25 text-primary border border-primary px-3 py-2 rounded-pill mb-3 badge-system click-effect">HOS INTEGRATED SYSTEM (v8.4)</span>
            
            <h1 class="display-4 fw-extrabold mb-4">
                Dokumentasi & Spesifikasi Lengkap <br>
                <span class="text-primary">Ekosistem Digital HOSFIT</span>
            </h1>
            <p class="lead text-muted mx-auto mb-5" style="max-width: 800px;">
                Laporan komprehensif ini merinci seluruh fungsi sistem dari hulu ke hilir. Mencakup <strong>Sistem Gudang (WMS)</strong>, <strong>Sistem Keuangan (Finance Pro)</strong>, dan <strong>Executive Dashboard (Owner)</strong> yang saling tersinkronisasi secara real-time.
            </p>

            <!-- Multi-Device Mockup -->
            <div class="mockup-container">
                <img src="https://i.imgur.com/xz6ka6i.png" alt="HOS-IS System Mockup" class="img-fluid click-effect rounded-4" style="max-width: 100%; height: auto; filter: drop-shadow(0 20px 50px rgba(0,0,0,0.8)); border: 1px solid rgba(255,255,255,0.1);">
            </div>
            <p class="text-muted mt-4 small"><i class="fa-solid fa-mobile-screen-button me-2"></i> 100% Dukungan Multi-Device (Desktop, Tablet, Mobile)</p>
        </div>
    </section>

    <!-- Modul Breakdown Section -->
    <section class="py-5">
        <div class="container">
            <h2 class="fw-bold text-center mb-5 border-bottom border-secondary pb-3 d-inline-block mx-auto">Bedah Fitur Sistem Tersinkronisasi</h2>
            
            <ul class="nav nav-pills justify-content-center mb-5" id="pills-tab" role="tablist">
                <li class="nav-item" role="presentation">
                    <button class="nav-link active" data-bs-toggle="pill" data-bs-target="#gudang" type="button"><i class="fa-solid fa-boxes-stacked me-2"></i> Sistem Gudang (Logistik)</button>
                </li>
                <li class="nav-item" role="presentation">
                    <button class="nav-link" data-bs-toggle="pill" data-bs-target="#keuangan" type="button"><i class="fa-solid fa-file-invoice-dollar me-2"></i> Sistem Keuangan (Akuntansi)</button>
                </li>
                <li class="nav-item" role="presentation">
                    <button class="nav-link" data-bs-toggle="pill" data-bs-target="#owner" type="button"><i class="fa-solid fa-chart-pie me-2"></i> Dashboard Owner (Eksekutif)</button>
                </li>
            </ul>

            <div class="tab-content" id="pills-tabContent">
                
                <!-- ==================== SISTEM GUDANG ==================== -->
                <div class="tab-pane fade show active" id="gudang" role="tabpanel">
                    <div class="text-center mb-4">
                        <h3 class="fw-bold text-primary">HOS-IS Gudang v6.8</h3>
                        <p class="text-muted">Pusat kontrol logistik, inventaris, dan inisiasi penjualan.</p>
                    </div>

                    <div class="accordion" id="accGudang">
                        <!-- Transaksi Penjualan -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#g1">
                                    <i class="fa-solid fa-cash-register me-2 text-primary"></i> 1. Transaksi Kasir & Sales (Order Management)
                                </button>
                            </h2>
                            <div id="g1" class="accordion-collapse collapse show" data-bs-parent="#accGudang">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Input Order Sales/Admin:</strong> Mendukung input pesanan dari berbagai *Channel* (Offline, WA, Shopee, Tokopedia, Tiktok, Lazada).</li>
                                        <li><strong>Proteksi Resi Ganda:</strong> Sistem secara otomatis menolak input jika Nomor Resi sudah terdaftar atau sedang dalam antrean (*Pending*).</li>
                                        <li><strong>Double-Click Protection:</strong> Menggunakan <code>LockService</code> pada *backend* untuk mencegah admin/sales mengirim data ganda saat koneksi lambat.</li>
                                        <li><strong>Penyesuaian Harga & Diskon (HPP Terlacak):</strong> Harga jual dan diskon dapat diedit langsung. Sistem otomatis memotong harga pokok (HPP) sesuai master data.</li>
                                        <li><strong>Cetak Dokumen:</strong> Fitur pembuatan Invoice dan Surat Jalan instan berformat A4 (terintegrasi *auto-print* tanpa blank page). Tersedia format toko berbeda (Hosfit, Bintang Medis, Aneal, dll).</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <!-- QC Outbound -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#g2">
                                    <i class="fa-solid fa-clipboard-check me-2 text-primary"></i> 2. Modul QC Outbound & Pengiriman
                                </button>
                            </h2>
                            <div id="g2" class="accordion-collapse collapse" data-bs-parent="#accGudang">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Tracking 3 Fase:</strong> Memisahkan pesanan menjadi: <em>Antrean Order (Menunggu Admin)</em>, <em>Belum Terkirim (Menunggu QC)</em>, dan <em>Sudah Terkirim</em>.</li>
                                        <li><strong>Barcode Scanner Support:</strong> Fitur pencarian resi instan menggunakan scanner *barcode* atau ketik manual.</li>
                                        <li><strong>Validasi Checklist:</strong> Tim Gudang harus mencentang "Sudah di QC", "Sudah Packing", dan "Sudah Terkirim" beserta penginputan Nama Kurir penjemput.</li>
                                        <li><strong>Salin Berita Acara ke WhatsApp:</strong> Satu kali klik untuk menyalin *Manifest Packing* (berisi rincian resi, toko, daftar barang, status QC, dan kurir) untuk dilaporkan ke grup WA.</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <!-- Stok & Retur -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#g3">
                                    <i class="fa-solid fa-boxes-stacked me-2 text-primary"></i> 3. Manajemen Stok, Mutasi & Retur
                                </button>
                            </h2>
                            <div id="g3" class="accordion-collapse collapse" data-bs-parent="#accGudang">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Kartu Stok (Riwayat Pergerakan Barang):</strong> Modul interaktif (Accordion UI) untuk memantau detail historis "Data Masuk" (PO, Opname Gain) dan "Data Keluar" (Penjualan, Opname Loss) secara terpisah per <em>Item ID</em>.</li>
                                        <li><strong>Stock Opname Terintegrasi:</strong> Menyesuaikan stok sistem vs stok fisik. Otomatis menghasilkan Jurnal Keuangan Penyesuaian (Gain/Loss) di modul Keuangan.</li>
                                        <li><strong>Manajemen Retur Fleksibel:</strong> Memungkinkan retur *Parsial* maupun *Full*. Terdapat opsi kondisi barang: "Layak Jual" (Masuk ke stok utama) atau "Rijek" (Masuk kantong barang rusak/afkir).</li>
                                        <li><strong>Retur Komponen Paket Bundling:</strong> Kemampuan canggih untuk memecah SKU tipe "Paket" dan meretur hanya sebagian komponen isinya (berdasarkan master <em>DATA_PAKET</em>).</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <!-- Pembelian & Reminder -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#g4">
                                    <i class="fa-solid fa-bell me-2 text-primary"></i> 4. Pembelian (PO), Notifikasi & Rekon Marketplace
                                </button>
                            </h2>
                            <div id="g4" class="accordion-collapse collapse" data-bs-parent="#accGudang">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Modul OTW & Penerimaan Parsial:</strong> Melacak barang vendor yang masih *OTW*. Barang yang datang bisa diinput secara parsial hingga statusnya berubah jadi *LENGKAP*.</li>
                                        <li><strong>Rekonsiliasi Marketplace:</strong> Fitur *Paste* data Excel dari Shopee/Tokopedia/Tiktok (Resi, Dana Cair, Tanggal) untuk mencocokkan dana cair secara masif (*bulk*).</li>
                                        <li><strong>Modern Notification System:</strong> Tombol <em>Floating Bell</em> di pojok layar dengan fitur <em>Pulse Animation</em> dan Suara (Audio Alert) jika ada pesan sistem dari Manajemen.</li>
                                        <li><strong>Marketplace Reminder:</strong> Deteksi pesanan *Online* yang sudah berumur lebih dari 7 Hari (Rawan Retur Sepihak). Dilengkapi *Audio Alert* untuk memperingatkan Sales agar mem-<em>follow up</em> pembeli.</li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ==================== SISTEM KEUANGAN ==================== -->
                <div class="tab-pane fade" id="keuangan" role="tabpanel">
                    <div class="text-center mb-4">
                        <h3 class="fw-bold text-success">HOS-Finance Pro v8.4</h3>
                        <p class="text-muted">Pusat Akuntansi terotomatisasi. Jantung pelaporan arus kas, laba rugi, dan audit.</p>
                    </div>

                    <div class="accordion" id="accFinance">
                        <!-- Validasi & Penjualan -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#f1">
                                    <i class="fa-solid fa-check-double me-2 text-success"></i> 1. Gerbang Validasi Penjualan (Anti-Double)
                                </button>
                            </h2>
                            <div id="f1" class="accordion-collapse collapse show" data-bs-parent="#accFinance">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Tarik Data Gudang Cerdas:</strong> Menarik data penjualan dari Gudang (terfilter periode & toko).</li>
                                        <li><strong>Kalkulasi Omzet Net:</strong> Sistem secara otomatis menghitung *Net Omzet* dengan mengurangi "Diskon Baris" dan "Diskon Global (Voucher)" untuk mencegah <em>Double-Count</em> omzet di Jurnal.</li>
                                        <li><strong>Waiting Room Validasi:</strong> Data tidak langsung masuk Jurnal, tapi ditahan di "Gerbang Validasi" agar tim Finance bisa *cross-check* kesesuaian omzet & HPP sebelum memposting resmi.</li>
                                        <li><strong>Auto-Cleanup Batal:</strong> Jika ada transaksi yang dibatalkan atau di-retur oleh Gudang di kemudian hari, sistem Finance dapat mendeteksi ID-nya dan menghapusnya dari Jurnal Umum secara bersih.</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <!-- Manajemen Piutang & Pencairan -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#f2">
                                    <i class="fa-solid fa-hand-holding-dollar me-2 text-success"></i> 2. Piutang & Pencairan (Settlement)
                                </button>
                            </h2>
                            <div id="f2" class="accordion-collapse collapse" data-bs-parent="#accFinance">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Penerimaan DP Awal:</strong> Membaca *Temp Order* gudang yang belum divalidasi, memungkinkan Finance mencatat Uang Muka (DP) lebih awal ke Kas Bank & Piutang.</li>
                                        <li><strong>Single Settlement:</strong> Pencairan dana per Nomor Resi. Dilengkapi formulir penambahan PPN 11% (Faktur Pajak) dan penyesuaian selisih dana (Beban Admin Marketplace / Kelebihan transfer).</li>
                                        <li><strong>Batch Settlement (Kolektif):</strong> Fitur canggih untuk mencairkan *Puluhan Resi* sekaligus dengan sekali klik (Sangat berguna untuk pencairan <em>Batch</em> Tiktok/Shopee). Proporsi pencairan dibagikan secara akurat ke setiap resi di sistem gudang.</li>
                                        <li><strong>Sync Kartu Piutang:</strong> Memperbarui rekapitulasi histori setiap resi di *Spreadsheet* (Lunas, Parsial, atau Belum Lunas).</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <!-- Pembelian & Hutang -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#f3">
                                    <i class="fa-solid fa-file-invoice-dollar me-2 text-success"></i> 3. Hutang PO, Aset, & Smart Alert
                                </button>
                            </h2>
                            <div id="f3" class="accordion-collapse collapse" data-bs-parent="#accFinance">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Manajemen Hutang Vendor:</strong> Rincian hutang PO, perhitungan total hutang sisa, dan pelunasan bertahap (cicilan).</li>
                                        <li><strong>Smart Audio Alert (Hutang):</strong> Sistem akan membunyikan *suara alarm* dan memunculkan pop-up jika terdapat hutang yang "Jatuh Tempo Hari Ini" atau "Lewat Jatuh Tempo".</li>
                                        <li><strong>Aset Tetap (Penyusutan):</strong> Pendaftaran Aset Inventaris (Mobil, Laptop, Mesin) dengan otomatisasi perhitungan *Beban Penyusutan Bulanan* (Garis lurus) dan pencatatan akumulasi depresiasi ke Jurnal.</li>
                                    </ul>
                                </div>
                            </div>
                        </div>

                        <!-- Audit & Rekon Bank -->
                        <div class="accordion-item">
                            <h2 class="accordion-header">
                                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#f4">
                                    <i class="fa-solid fa-scale-balanced me-2 text-success"></i> 4. Audit Jurnal, Rekon Bank, & Laporan
                                </button>
                            </h2>
                            <div id="f4" class="accordion-collapse collapse" data-bs-parent="#accFinance">
                                <div class="accordion-body">
                                    <ul class="list-unstyled list-check">
                                        <li><strong>Rekonsiliasi Bank Otomatis:</strong> Fitur AI mini yang membandingkan ribuan baris Mutasi Rekening Koran BCA (Excel) dengan Jurnal Sistem. Menemukan selisih (Misal: Ada di bank tapi lupa dicatat di sistem).</li>
                                        <li><strong>Coloring & Duplicate Detection:</strong> Mewarnai Jurnal secara otomatis berdasarkan jenis (Sales, Beli, Aset, Opname) dan memberikan *Highlight Merah Soft* jika mendeteksi ada transaksi yang 100% ganda (Human Error).</li>
                                        <li><strong>Buku Besar (Ledger):</strong> Audit pergerakan per kode Akun COA lengkap dengan status *Checked* (Telah diaudit).</li>
                                        <li><strong>Auto Laporan (Live):</strong> Laporan Laba Rugi Berjalan (Net Profit) dan Neraca (Balance Sheet / Total Aset & Pasiva) yang selalu *Up to Date* mengikuti pergerakan jurnal.</li>
                                        <li><strong>Auto-Backup Google Drive:</strong> Pembuatan salinan Database Gudang & Finance ke Google Drive secara otomatis (Scheduler Jam 01:00 Dini hari).</li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ==================== DASHBOARD OWNER ==================== -->
                <div class="tab-pane fade" id="owner" role="tabpanel">
                    <div class="text-center mb-4">
                        <h3 class="fw-bold text-warning">HOS Executive Dashboard v7.3</h3>
                        <p class="text-muted">Bilah pantauan tingkat tinggi (Top Management) dengan logika presisi tinggi.</p>
                    </div>

                    <div class="row g-4 justify-content-center">
                        <div class="col-md-6">
                            <div class="feature-card">
                                <div class="feature-icon bg-warning bg-opacity-25 text-warning"><i class="fa-solid fa-chart-line"></i></div>
                                <h5 class="fw-bold">Sinkronisasi Omzet & Margin 100% Presisi</h5>
                                <p class="text-muted small mb-0">Pada versi sebelumnya, sering terjadi selisih antara laporan Finance dan pandangan Owner. Di v7.3, Dashboard mengadopsi logika parsial <em>Omzet Net</em> milik Gudang (Mengurangi diskon baris dan global), sehingga grafik performa Laba/Rugi yang dilihat Owner 100% sama dengan catatan validasi Jurnal Akuntansi.</p>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="feature-card">
                                <div class="feature-icon bg-warning bg-opacity-25 text-warning"><i class="fa-solid fa-money-bill-transfer"></i></div>
                                <h5 class="fw-bold">Smart Piutang Global Sync</h5>
                                <p class="text-muted small mb-0">Dashboard Owner tidak lagi hanya menebak sisa tagihan. Modul ini secara *real-time* menarik data "Dana Cair" langsung dari database <code>KARTU_PIUTANG</code> milik tim Finance berdasarkan *ID Transaksi*. Menjamin Executive melihat nilai Piutang yang 100% Akurat tanpa <em>miss</em> / <em>double count</em> pencairan parsial.</p>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="feature-card">
                                <div class="feature-icon bg-warning bg-opacity-25 text-warning"><i class="fa-solid fa-file-excel"></i></div>
                                <h5 class="fw-bold">Excel Export Logic (SheetJS)</h5>
                                <p class="text-muted small mb-0">Karena kebutuhan <em>Top Level Management</em> untuk diolah di <em>Meeting</em>, Dashboard dilengkapi Library <code>SheetJS</code>. Owner dapat mengklik satu tombol untuk mengunduh seluruh Laporan Audit Penjualan, Tren Bulanan, dan Kuartal ke dalam format `.xlsx` (Excel) secara instan tanpa perlu repot copy-paste dari aplikasi web.</p>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="feature-card">
                                <div class="feature-icon bg-warning bg-opacity-25 text-warning"><i class="fa-solid fa-truck-fast"></i></div>
                                <h5 class="fw-bold">Valuasi Aset Menunggu (OTW)</h5>
                                <p class="text-muted small mb-0">Owner dapat memantau uang perusahaan yang sedang "Berhenti di jalan". Sistem mendeteksi Purchase Order (PO) yang sudah lunas namun belum masuk Gudang, dan menampilkannya sebagai "Valuasi Barang OTW", memberikan gambaran utuh kekuatan aset perusahaan.</p>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- UI Representation (Iconic Layouts) Section -->
    <section class="py-5 bg-black border-top border-secondary border-opacity-25">
        <div class="container">
            <h3 class="fw-bold text-center mb-5">Representasi Antarmuka Sistem</h3>
            <div class="row g-4">
                
                <!-- Sistem Gudang UI Mockup -->
                <div class="col-md-4">
                    <div class="browser-window">
                        <div class="browser-header">
                            <div class="browser-dot dot-red"></div>
                            <div class="browser-dot dot-yellow"></div>
                            <div class="browser-dot dot-green"></div>
                            <span class="ms-2 text-muted small fw-bold"><i class="fa-solid fa-boxes-stacked me-1 text-primary"></i> HOS Gudang</span>
                        </div>
                        <div class="browser-body">
                            <div class="d-flex gap-2 mb-2">
                                <div class="bg-primary bg-opacity-25 rounded p-2 flex-fill text-center border border-primary"><small class="text-primary fw-bold">Stock In</small></div>
                                <div class="bg-danger bg-opacity-25 rounded p-2 flex-fill text-center border border-danger"><small class="text-danger fw-bold">Order Out</small></div>
                            </div>
                            <div class="bg-dark rounded p-3 border border-secondary border-opacity-50 flex-fill">
                                <div class="d-flex justify-content-between border-bottom border-secondary pb-2 mb-3">
                                    <small class="text-muted fw-bold">Item Terjual</small><small class="text-muted fw-bold">Qty</small>
                                </div>
                                <div class="d-flex justify-content-between align-items-center mb-2"><small>Alat Cek Darah</small><span class="badge bg-success rounded-pill">150</span></div>
                                <div class="d-flex justify-content-between align-items-center mb-2"><small>Termometer</small><span class="badge bg-warning text-dark rounded-pill">12</span></div>
                                <div class="d-flex justify-content-between align-items-center"><small>Stetoskop</small><span class="badge bg-danger rounded-pill">2</span></div>
                            </div>
                            <button class="btn btn-sm btn-primary w-100 mt-auto fw-bold click-effect py-2"><i class="fa-solid fa-print me-1"></i> Cetak Packing List</button>
                        </div>
                    </div>
                </div>

                <!-- Sistem Keuangan UI Mockup -->
                <div class="col-md-4">
                    <div class="browser-window">
                        <div class="browser-header">
                            <div class="browser-dot dot-red"></div>
                            <div class="browser-dot dot-yellow"></div>
                            <div class="browser-dot dot-green"></div>
                            <span class="ms-2 text-muted small fw-bold"><i class="fa-solid fa-file-invoice-dollar me-1 text-success"></i> Finance Pro</span>
                        </div>
                        <div class="browser-body">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <small class="fw-bold text-success fs-6">Jurnal Umum</small>
                                <span class="badge bg-success bg-opacity-25 text-success border border-success"><i class="fa-solid fa-scale-balanced me-1"></i> Balanced</span>
                            </div>
                            <div class="bg-dark rounded p-3 border border-secondary border-opacity-50 flex-fill">
                                <div class="d-flex justify-content-between border-bottom border-secondary pb-2 mb-3">
                                    <small class="text-muted fw-bold">Akun COA</small><small class="text-muted fw-bold">Mutasi Dana</small>
                                </div>
                                <div class="d-flex justify-content-between align-items-center mb-2"><small class="text-light">Kas BCA</small><small class="text-success fw-bold font-monospace">Rp 1.5M</small></div>
                                <div class="d-flex justify-content-between align-items-center mb-2"><small class="text-light">Piutang</small><small class="text-success fw-bold font-monospace">Rp 500Jt</small></div>
                                <div class="d-flex justify-content-between align-items-center"><small class="text-light">Pendapatan</small><small class="text-danger fw-bold font-monospace">Rp 2.0M</small></div>
                            </div>
                            <button class="btn btn-sm btn-success w-100 mt-auto fw-bold click-effect py-2"><i class="fa-solid fa-check-double me-1"></i> Validasi Penjualan</button>
                        </div>
                    </div>
                </div>

                <!-- Dashboard Owner UI Mockup -->
                <div class="col-md-4">
                    <div class="browser-window">
                        <div class="browser-header">
                            <div class="browser-dot dot-red"></div>
                            <div class="browser-dot dot-yellow"></div>
                            <div class="browser-dot dot-green"></div>
                            <span class="ms-2 text-muted small fw-bold"><i class="fa-solid fa-chart-pie me-1 text-warning"></i> Executive Dashboard</span>
                        </div>
                        <div class="browser-body">
                            <div class="row g-2 mb-3">
                                <div class="col-6"><div class="bg-primary bg-opacity-25 rounded p-3 text-center border border-primary"><small class="text-primary d-block fw-bold mb-1">Omzet Net</small><strong class="text-white fs-5 font-monospace">2.5M</strong></div></div>
                                <div class="col-6"><div class="bg-danger bg-opacity-25 rounded p-3 text-center border border-danger"><small class="text-danger d-block fw-bold mb-1">HPP Total</small><strong class="text-white fs-5 font-monospace">1.2M</strong></div></div>
                            </div>
                            <div class="bg-success bg-opacity-25 rounded p-3 text-center border border-success flex-fill d-flex flex-column justify-content-center">
                                <small class="text-success fw-bold d-block mb-1">GROSS PROFIT</small>
                                <h3 class="text-white m-0 fw-bold font-monospace">Rp 1.3M</h3>
                            </div>
                            <button class="btn btn-sm btn-warning w-100 mt-auto fw-bold text-dark click-effect py-2"><i class="fa-solid fa-file-excel me-1"></i> Export Laporan (.xlsx)</button>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Status Implementasi Section -->
    <section class="py-5 text-center" style="background: linear-gradient(135deg, #047857, #10b981);">
        <div class="container py-4">
            <i class="fa-solid fa-circle-check fa-4x mb-4 text-white shadow-sm bg-success rounded-circle" style="border: 4px solid #fff;"></i>
            <h2 class="fw-extrabold text-white mb-3">Sistem Siap Digunakan Secara Penuh</h2>
            <p class="lead text-white mx-auto" style="max-width: 900px; font-weight: 500; opacity: 0.9;">
                Ekosistem <strong>HOS Integrated System (HOS-IS v8.4)</strong> telah berhasil melewati serangkaian tahapan pengujian ketat (*User Acceptance Test*) dan verifikasi sinkronisasi data antar divisi. Seluruh fungsionalitas dari pencatatan logistik gudang, otomatisasi validasi akuntansi keuangan, hingga rekapitulasi data pimpinan dipastikan beroperasi secara stabil, presisi, dan aman. Sistem ini siap diimplementasikan untuk mendongkrak skalabilitas dan efisiensi operasional PT. HOSFIT ALKESINDO.
            </p>
            <button class="btn btn-light btn-lg mt-4 fw-bold text-success rounded-pill px-5 py-3 click-effect shadow-lg">
                <i class="fa-solid fa-rocket me-2"></i> Launch Executive System
            </button>
        </div>
    </section>

    <!-- Teknologi Section -->
    <section id="tech" class="py-5 bg-dark">
        <div class="container text-center">
            <h2 class="fw-bold mb-5">Teknologi & Infrastruktur</h2>
            <div class="d-flex justify-content-center flex-wrap gap-4">
                <div class="text-center">
                    <i class="fa-brands fa-js fa-3x text-warning mb-2"></i>
                    <p class="small fw-bold">Vanilla JS<br>ES6</p>
                </div>
                <div class="text-center">
                    <i class="fa-brands fa-bootstrap fa-3x text-primary mb-2"></i>
                    <p class="small fw-bold">Bootstrap 5<br>Responsive UI</p>
                </div>
                <div class="text-center">
                    <i class="fa-solid fa-database fa-3x text-success mb-2"></i>
                    <p class="small fw-bold">Google Apps Script<br>Cloud DB</p>
                </div>
                <div class="text-center">
                    <i class="fa-solid fa-chart-line fa-3x text-danger mb-2"></i>
                    <p class="small fw-bold">Chart.js<br>Data Viz</p>
                </div>
                <div class="text-center">
                    <i class="fa-solid fa-lock fa-3x text-info mb-2"></i>
                    <p class="small fw-bold">LockService<br>Anti-Double Click</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black py-4 border-top border-secondary border-opacity-25 text-center">
        <div class="container">
            <h5 class="text-primary fw-bold mb-1"><i class="fa-solid fa-shield-halved"></i> HOS-IT DIVISION</h5>
            <p class="text-muted small mb-0">HOS Integrated System (Gudang, Keuangan, Executive) v8.4 &copy; 2026. All rights reserved.</p>
        </div>
    </footer>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

    <!-- Script Interaktif (Efek Suara & Klik) -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const clickSound = document.getElementById('sound-click');
            
            // Ambil semua elemen interaktif
            const interactives = document.querySelectorAll('.btn, .nav-link, .accordion-button');
            interactives.forEach(el => {
                // Tambahkan class click-effect jika belum ada
                if(!el.classList.contains('click-effect')) {
                    el.classList.add('click-effect');
                }
                
                // Mainkan suara saat diklik
                el.addEventListener('click', () => {
                    if (clickSound) {
                        clickSound.currentTime = 0;
                        // Gunakan catch untuk mencegah error jika browser memblokir autoplay sebelum user berinteraksi
                        clickSound.play().catch(err => console.log('Menunggu interaksi pengguna untuk memutar audio.'));
                    }
                });
            });
        });
    </script>

</body>
</html>
