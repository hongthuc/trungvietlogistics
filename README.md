<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH TRUNG VIỆT LOGISTICS | Vận Tải Bắc Nam &amp; Logistics Đà Nẵng</title>
    <meta name="description" content="CÔNG TY TNHH TRUNG VIỆT LOGISTICS (trungvietlogistics.com) - Chuyên vận tải Bắc Nam, vận chuyển hàng hóa, hàng siêu trường siêu trọng, container, xe tải chở hàng, chuyển nhà &amp; chuyển kho xưởng trọn gói tại Đà Nẵng và toàn quốc. Hotline: 0905.332.444.">
    <meta name="keywords" content="Trung Việt Logistics, vận tải Bắc Nam, vận chuyển hàng hóa Đà Nẵng, hàng siêu trường siêu trọng, vận chuyển container, xe tải chở hàng, chuyển nhà trọn gói, chuyển kho xưởng trọn gói">
    <link rel="canonical" href="https://trungvietlogistics.com/">

    <!-- Favicon & Open Graph Thumbnail chia sẻ link trang web (sử dụng Logo công ty) -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://trungvietlogistics.com/">
    <meta property="og:site_name" content="CÔNG TY TNHH TRUNG VIỆT LOGISTICS">
    <meta property="og:title" content="CÔNG TY TNHH TRUNG VIỆT LOGISTICS | Vận Tải Bắc Nam Chuyên Nghiệp">
    <meta property="og:description" content="Địa chỉ: 771 Ngô Quyền, Phường An Hải, TP Đà Nẵng. Hotline: 0905.332.444. Chuyên vận tải Bắc Nam, container, siêu trường siêu trọng, chuyển nhà &amp; kho xưởng trọn gói.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp=w800">
    <meta property="og:image:alt" content="Logo Công ty TNHH Trung Việt Logistics">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH TRUNG VIỆT LOGISTICS">
    <meta name="twitter:description" content="Vận tải Bắc Nam, Container, Siêu trường siêu trọng, Chuyển nhà &amp; Kho xưởng trọn gói. Hotline: 0905.332.444.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp=w800">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc chủ đạo đồng bộ nhận diện thương hiệu Trung Việt Logistics -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            navy: '#0B3B78',      /* Xanh navy đậm logo Logistics */
                            navyDark: '#072752',  /* Xanh navy sẫm dùng cho nền banner & footer */
                            blue: '#1254A8',      /* Xanh dương nổi bật */
                            red: '#D62828',       /* Đỏ nhấn thương hiệu */
                            redDark: '#B01E1E',   /* Đỏ hover */
                            gold: '#F59E0B',      /* Vàng ánh kim nổi bật trên nền tối */
                            light: '#F4F6FA',     /* Nền xám xanh dịu chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Đảm bảo toàn trang tuyệt đối không tràn viền ngang hay lệch sang phải */
        html, body {
            max-width: 100%;
            overflow-x: hidden;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            background-color: #FFFFFF;
            color: #1E293B;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        /* Khung chuẩn 98% chiều ngang trên máy tính, 100% gọn gàng trên điện thoại */
        .tvl-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 1024px) {
            .tvl-container {
                width: 98%;
                max-width: 98vw;
                padding-left: 16px;
                padding-right: 16px;
            }
        }

        /* Tỷ lệ khung Banner: Điện thoại 300x250 px, Máy tính 1920x1000 px */
        .tvl-banner-viewport {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #072752;
        }

        @media (min-width: 768px) {
            .tvl-banner-viewport {
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Hiệu ứng trượt banner sang phải mượt mà */
        .tvl-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            will-change: transform;
        }

        /* Dropdown menu mượt trên máy tính */
        .desktop-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s ease;
        }
        .desktop-dropdown-parent:hover .desktop-dropdown-menu,
        .desktop-dropdown-parent:focus-within .desktop-dropdown-menu,
        .desktop-dropdown-parent.open .desktop-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Tiêu đề chuyên mục chuẩn Flatsome UX Builder */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E2E8F0;
            padding-bottom: 8px;
            margin-bottom: 18px;
        }
        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            margin-bottom: -10px;
            padding-bottom: 8px;
            border-bottom: 2px solid #D62828;
        }

        /* Hiệu ứng sóng nhẹ cho nút Hotline nổi */
        @keyframes tvlPulse {
            0% { box-shadow: 0 0 0 0 rgba(214, 40, 40, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(214, 40, 40, 0); }
            100% { box-shadow: 0 0 0 0 rgba(214, 40, 40, 0); }
        }
        .pulse-hotline {
            animation: tvlPulse 2s infinite;
        }
    </style>
</head>
<body id="trang-chu" class="antialiased bg-white text-slate-800">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG GỌN GÀNG, KHÔNG NÚT GỌI NGAY) ==================== -->
    <header class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
        <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm (+ Nút menu trên điện thoại) -->
        <div class="w-full bg-white">
            <div class="tvl-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">
                <!-- Logo công ty chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0" aria-label="Trang chủ Công ty TNHH Trung Việt Logistics">
                    <img
                        src="https://lh3.googleusercontent.com/d/1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp=w400"
                        data-drive-id="1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp"
                        alt="Logo Công ty TNHH Trung Việt Logistics"
                        class="h-9 sm:h-11 md:h-12 w-auto max-w-[140px] sm:max-w-[180px] object-contain rounded"
                        onerror="handleDriveImageError(this, 'LOGO TRUNG VIET', '0B3B78', 'FFFFFF')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[13px] md:text-[15px] font-extrabold tracking-tight text-brand-navy uppercase">TRUNG VIỆT LOGISTICS</span>
                        <span class="text-[10px] md:text-[11px] font-medium text-slate-500">trungvietlogistics.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm đặt cùng hàng trên với Logo -->
                <div class="flex-1 max-w-xl relative">
                    <form id="headerSearchForm" class="flex items-center w-full rounded-lg border border-slate-300 bg-slate-50 focus-within:border-brand-navy focus-within:bg-white overflow-hidden transition">
                        <input
                            type="text"
                            id="searchInput"
                            placeholder="Tìm dịch vụ vận tải, container, chuyển kho..."
                            aria-label="Tìm kiếm dịch vụ"
                            autocomplete="off"
                            class="w-full bg-transparent px-3 py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
                        >
                        <button
                            type="submit"
                            aria-label="Tìm kiếm"
                            class="px-3 sm:px-4 py-2 bg-brand-navy hover:bg-brand-navyDark text-white transition flex items-center justify-center shrink-0"
                        >
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                            </svg>
                        </button>
                    </form>
                    <!-- Hộp gợi ý kết quả tìm kiếm nhanh -->
                    <div id="searchResultsBox" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-72 overflow-y-auto divide-y divide-slate-100"></div>
                </div>

                <!-- Nút mở danh mục trên điện thoại -->
                <button
                    type="button"
                    id="mobileMenuToggle"
                    aria-label="Mở danh mục trang web"
                    aria-expanded="false"
                    class="lg:hidden flex items-center gap-1.5 px-2.5 py-2 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white transition shrink-0"
                >
                    <svg id="mobileMenuIconOpen" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                    <svg id="mobileMenuIconClose" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                    <span class="text-[11px] font-semibold uppercase hidden xs:inline">Menu</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục máy tính (viết liền 1 hàng, chữ nhỏ gọn không xuống dòng, có nút dropdown) -->
        <nav class="hidden lg:block w-full bg-brand-navy text-white border-t border-brand-navyDark" aria-label="Danh mục chính máy tính">
            <div class="tvl-container">
                <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-2 py-0">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="inline-flex items-center whitespace-nowrap px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide text-white hover:bg-brand-red transition rounded-sm">
                            TRANG CHỦ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="inline-flex items-center whitespace-nowrap px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide text-white hover:bg-brand-red transition rounded-sm">
                            GIỚI THIỆU
                        </a>
                    </li>
                    <!-- Mục DỊCH VỤ có nút Dropdown trên máy tính -->
                    <li class="relative shrink-0 desktop-dropdown-parent" id="desktopServiceDropdown">
                        <div class="inline-flex items-center">
                            <a href="#dich-vu" class="inline-flex items-center whitespace-nowrap pl-3 xl:pl-4 pr-1.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide text-white hover:bg-brand-red transition rounded-l-sm">
                                DỊCH VỤ
                            </a>
                            <button
                                type="button"
                                id="desktopDropdownBtn"
                                aria-label="Mở danh sách dịch vụ"
                                class="inline-flex items-center justify-center px-2 py-2.5 text-white hover:bg-brand-red transition rounded-r-sm focus:outline-none"
                            >
                                <svg class="w-3.5 h-3.5 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                                </svg>
                            </button>
                        </div>
                        <!-- Danh sách 7 dịch vụ trong dropdown -->
                        <ul class="desktop-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
                            <li><a href="#dich-vu" onclick="openServiceModal(0)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Dịch vụ Vận tải Bắc Nam</a></li>
                            <li><a href="#dich-vu" onclick="openServiceModal(1)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Dịch vụ vận chuyển hàng hoá</a></li>
                            <li><a href="#dich-vu" onclick="openServiceModal(2)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
                            <li><a href="#dich-vu" onclick="openServiceModal(3)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Dịch vụ xe tải chở hàng</a></li>
                            <li><a href="#dich-vu" onclick="openServiceModal(4)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Vận chuyển container</a></li>
                            <li><a href="#dich-vu" onclick="openServiceModal(5)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Dịch vụ chuyển nhà trọn gói</a></li>
                            <li><a href="#dich-vu" onclick="openServiceModal(6)" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition">Dịch vụ chuyển kho xưởng trọn gói</a></li>
                        </ul>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="inline-flex items-center whitespace-nowrap px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide text-white hover:bg-brand-red transition rounded-sm">
                            BẢNG GIÁ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="inline-flex items-center whitespace-nowrap px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide text-white hover:bg-brand-red transition rounded-sm">
                            TIN TỨC
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="inline-flex items-center whitespace-nowrap px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide text-white hover:bg-brand-red transition rounded-sm">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- DANH MỤC GỌN TRÊN ĐIỆN THOẠI (Có nút dropdown cho DỊCH VỤ) -->
        <nav id="mobileMenuPanel" class="hidden lg:hidden w-full bg-brand-navy text-white border-t border-blue-900/60" aria-label="Danh mục chính điện thoại">
            <ul class="tvl-container py-2 divide-y divide-blue-900/50 text-[13px] font-semibold uppercase">
                <li>
                    <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 px-2 hover:bg-brand-navyDark rounded transition">TRANG CHỦ</a>
                </li>
                <li>
                    <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 px-2 hover:bg-brand-navyDark rounded transition">GIỚI THIỆU</a>
                </li>
                <li>
                    <div class="flex items-center justify-between">
                        <a href="#dich-vu" onclick="closeMobileMenu()" class="flex-1 py-2.5 px-2 hover:bg-brand-navyDark rounded transition">DỊCH VỤ</a>
                        <button
                            type="button"
                            id="mobileServiceDropdownBtn"
                            aria-label="Mở danh mục dịch vụ con"
                            class="p-2.5 text-white hover:bg-brand-navyDark rounded transition"
                        >
                            <svg id="mobileServiceChevron" class="w-4 h-4 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </button>
                    </div>
                    <!-- Danh sách dịch vụ con xổ xuống trên điện thoại -->
                    <ul id="mobileServiceSubmenu" class="hidden bg-brand-navyDark/90 rounded-lg mb-2 py-1 pl-3 pr-2 space-y-0.5 text-[12px] font-medium normal-case text-blue-100">
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(0)" class="block py-2 px-2 hover:text-white rounded">• Dịch vụ Vận tải Bắc Nam</a></li>
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(1)" class="block py-2 px-2 hover:text-white rounded">• Dịch vụ vận chuyển hàng hoá</a></li>
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(2)" class="block py-2 px-2 hover:text-white rounded">• Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(3)" class="block py-2 px-2 hover:text-white rounded">• Dịch vụ xe tải chở hàng</a></li>
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(4)" class="block py-2 px-2 hover:text-white rounded">• Vận chuyển container</a></li>
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(5)" class="block py-2 px-2 hover:text-white rounded">• Dịch vụ chuyển nhà trọn gói</a></li>
                        <li><a href="#dich-vu" onclick="closeMobileMenu(); openServiceModal(6)" class="block py-2 px-2 hover:text-white rounded">• Dịch vụ chuyển kho xưởng trọn gói</a></li>
                    </ul>
                </li>
                <li>
                    <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2.5 px-2 hover:bg-brand-navyDark rounded transition">BẢNG GIÁ</a>
                </li>
                <li>
                    <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 px-2 hover:bg-brand-navyDark rounded transition">TIN TỨC</a>
                </li>
                <li>
                    <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 px-2 hover:bg-brand-navyDark rounded transition">LIÊN HỆ</a>
                </li>
            </ul>
        </nav>
    </header>

    <!-- ==================== BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
    <section class="w-full bg-slate-100 py-2 md:py-3" aria-label="Banner quảng bá Trung Việt Logistics">
        <div class="tvl-container">
            <div id="heroSlider" class="tvl-banner-viewport rounded-xl shadow-md select-none">

                <!-- SLIDE 1: Vận tải Bắc Nam & Logistics chuyên nghiệp -->
                <div class="tvl-slide" data-slide-index="0" style="transform: translateX(0%); z-index: 2;">
                    <!-- Ảnh nền thực tế dịch vụ nằm trọn trong banner -->
                    <img
                        src="https://lh3.googleusercontent.com/d/152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj=w1600"
                        data-drive-id="152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                        alt="Vận tải Bắc Nam Trung Việt Logistics"
                        class="absolute inset-0 w-full h-full object-cover object-center"
                        onerror="handleDriveImageError(this, 'TRUNG VIET LOGISTICS', '072752', 'FFFFFF')"
                    >
                    <!-- Lớp phủ màu nền đậm giúp đọc cực rõ chữ trên mọi màn hình -->
                    <div class="absolute inset-0 bg-gradient-to-r from-[#051C3D]/92 via-[#072752]/82 to-[#0B3B78]/72"></div>

                    <!-- Khung nội dung chữ + hình minh họa cách xa viền banner, đảm bảo không mất chữ -->
                    <div class="relative z-10 w-full h-full flex items-center justify-between px-9 py-5 sm:px-14 md:px-20 lg:px-28 xl:px-32 gap-6">
                        <div class="w-full md:w-7/12 text-left space-y-1.5 sm:space-y-3 md:space-y-5">
                            <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-amber-400">
                                CÔNG TY TNHH TRUNG VIỆT LOGISTICS
                            </p>
                            <h1 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white drop-shadow">
                                Vận Tải Bắc Nam &amp; Vận Chuyển Hàng Hóa Toàn Quốc
                            </h1>
                            <p class="text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg text-slate-100 max-w-2xl">
                                Đội xe tải đa tải trọng, xe container xuất bến hằng ngày từ Đà Nẵng đi Hà Nội, TP.HCM và 63 tỉnh thành. An toàn tuyệt đối – đúng tiến độ.
                            </p>
                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#bao-gia" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm lg:text-base font-bold shadow-lg transition">
                                    Nhận Báo Giá Ngay
                                </a>
                                <a href="#dich-vu" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg border border-white/75 bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-xs md:text-sm lg:text-base font-semibold transition">
                                    Xem Dịch Vụ
                                </a>
                            </div>
                        </div>

                        <!-- Khung ảnh nổi bật đặt gọn trong banner trên máy tính -->
                        <div class="hidden md:flex w-5/12 justify-end items-center">
                            <div class="w-full max-w-md lg:max-w-lg rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-brand-navyDark aspect-[16/10]">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp=w1000"
                                    data-drive-id="1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp"
                                    alt="Đội xe vận chuyển container Trung Việt Logistics"
                                    class="w-full h-full object-cover"
                                    onerror="handleDriveImageError(this, 'VAN CHUYEN CONTAINER', '0B3B78', 'FFFFFF')"
                                >
                            </div>
                        </div>
                    </div>
                </div>

                <!-- SLIDE 2: Hàng siêu trường siêu trọng, Chuyển kho xưởng & Chuyển nhà trọn gói -->
                <div class="tvl-slide" data-slide-index="1" style="transform: translateX(-100%); z-index: 1;">
                    <!-- Ảnh nền thực tế dịch vụ nằm trọn trong banner -->
                    <img
                        src="https://lh3.googleusercontent.com/d/1odnJrdEFVinkJyw3Ew5NU4B0F-TlLTJG=w1600"
                        data-drive-id="1odnJrdEFVinkJyw3Ew5NU4B0F-TlLTJG"
                        alt="Vận chuyển hàng siêu trường siêu trọng Trung Việt Logistics"
                        class="absolute inset-0 w-full h-full object-cover object-center"
                        onerror="handleDriveImageError(this, 'SIEU TRUONG SIEU TRONG', '072752', 'FFFFFF')"
                    >
                    <!-- Lớp phủ màu nền đậm giúp đọc cực rõ chữ -->
                    <div class="absolute inset-0 bg-gradient-to-r from-[#0A1E3D]/94 via-[#0B2C5E]/85 to-[#123A73]/75"></div>

                    <!-- Khung nội dung chữ + hình minh họa cách xa viền banner -->
                    <div class="relative z-10 w-full h-full flex items-center justify-between px-9 py-5 sm:px-14 md:px-20 lg:px-28 xl:px-32 gap-6">
                        <div class="w-full md:w-7/12 text-left space-y-1.5 sm:space-y-3 md:space-y-5">
                            <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-amber-400">
                                GIẢI PHÁP LOGISTICS TRỌN GÓI TẠI ĐÀ NẴNG
                            </p>
                            <h2 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white drop-shadow">
                                Siêu Trường Siêu Trọng – Chuyển Kho Xưởng &amp; Chuyển Nhà
                            </h2>
                            <p class="text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg text-slate-100 max-w-2xl">
                                Chuyên vận chuyển máy móc công trình quá khổ quá tải, container và di dời nhà xưởng chuyên nghiệp. Tư vấn khảo sát tận nơi – Hotline 0905.332.444.
                            </p>
                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#bang-gia" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm lg:text-base font-bold shadow-lg transition">
                                    Xem Bảng Giá Cước
                                </a>
                                <a href="#lien-he" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg border border-white/75 bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-xs md:text-sm lg:text-base font-semibold transition">
                                    Liên Hệ Tư Vấn
                                </a>
                            </div>
                        </div>

                        <!-- Khung ảnh nổi bật đặt gọn trong banner trên máy tính -->
                        <div class="hidden md:flex w-5/12 justify-end items-center">
                            <div class="w-full max-w-md lg:max-w-lg rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-brand-navyDark aspect-[16/10]">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1c2rBcjvbaSavpVXHNUyqTm-wIvCgWFH7=w1000"
                                    data-drive-id="1c2rBcjvbaSavpVXHNUyqTm-wIvCgWFH7"
                                    alt="Dịch vụ chuyển kho xưởng trọn gói Trung Việt Logistics"
                                    class="w-full h-full object-cover"
                                    onerror="handleDriveImageError(this, 'CHUYEN KHO XUONG', '0B3B78', 'FFFFFF')"
                                >
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng banner nhỏ gọn sát mép ngoài vùng chữ -->
                <button
                    type="button"
                    id="bannerPrevBtn"
                    aria-label="Banner trước"
                    class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/45 hover:bg-brand-red text-white flex items-center justify-center transition"
                >
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                    </svg>
                </button>
                <button
                    type="button"
                    id="bannerNextBtn"
                    aria-label="Banner tiếp theo"
                    class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/45 hover:bg-brand-red text-white flex items-center justify-center transition"
                >
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                    </svg>
                </button>

                <!-- Dấu chấm chỉ báo slide -->
                <div class="absolute bottom-2 sm:bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="banner-dot w-5 h-1.5 sm:w-7 sm:h-2 rounded-full bg-brand-red transition-all" data-dot="0" aria-label="Xem banner 1"></button>
                    <button type="button" class="banner-dot w-2 h-1.5 sm:w-2.5 sm:h-2 rounded-full bg-white/60 hover:bg-white transition-all" data-dot="1" aria-label="Xem banner 2"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== GIỚI THIỆU NGẮN GỌN CHUẨN UX BUILDER FLATSOME ==================== -->
    <section id="gioi-thieu" class="py-7 md:py-10 bg-white">
        <div class="tvl-container">
            <div class="flatsome-section-title">
                <h2 class="text-[14px] sm:text-[16px] md:text-[18px] font-bold uppercase text-brand-navy tracking-wide">
                    GIỚI THIỆU CÔNG TY TNHH TRUNG VIỆT LOGISTICS
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-8 items-center">
                <div class="lg:col-span-7 space-y-3 text-[13px] sm:text-[14px] md:text-[15px] leading-relaxed text-slate-700">
                    <p>
                        <strong class="text-brand-navy">CÔNG TY TNHH TRUNG VIỆT LOGISTICS</strong> (trụ sở tại <strong>771 Ngô Quyền, Phường An Hải, Thành phố Đà Nẵng</strong>) là đơn vị chuyên nghiệp trong lĩnh vực vận tải đường bộ Bắc – Trung – Nam, vận chuyển container, hàng siêu trường siêu trọng và dịch vụ chuyển nhà, chuyển kho xưởng trọn gói.
                    </p>
                    <p>
                        Với nhiều năm kinh nghiệm hoạt động cùng hệ thống văn phòng đại diện tại Đà Nẵng và khu vực miền Trung, chúng tôi sở hữu đội xe tải đa dạng tải trọng (từ 1 tấn đến 30 tấn), xe đầu kéo container và moóc lùn chuyên dụng, đáp ứng linh hoạt mọi nhu cầu vận chuyển hàng lẻ, hàng ghép và bao nguyên chuyến cho doanh nghiệp lẫn khách hàng cá nhân.
                    </p>

                    <!-- 4 chỉ số năng lực gọn gàng chuẩn Flatsome Icon Box -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                        <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
                            <div class="text-base sm:text-lg font-extrabold text-brand-navy">63 Tỉnh</div>
                            <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Mạng lưới phủ khắp</div>
                        </div>
                        <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
                            <div class="text-base sm:text-lg font-extrabold text-brand-red">24/7</div>
                            <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Điều vận &amp; hỗ trợ</div>
                        </div>
                        <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
                            <div class="text-base sm:text-lg font-extrabold text-brand-navy">100%</div>
                            <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Cam kết an toàn hàng</div>
                        </div>
                        <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
                            <div class="text-base sm:text-lg font-extrabold text-brand-red">Trọn Gói</div>
                            <div class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hợp đồng &amp; hóa đơn VAT</div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-5">
                    <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm bg-slate-50 aspect-[16/10]">
                        <img
                            src="https://lh3.googleusercontent.com/d/1a9I5XCAquVb547LIrDsR6XMX4p57MUsq=w1000"
                            data-drive-id="1a9I5XCAquVb547LIrDsR6XMX4p57MUsq"
                            alt="Hoạt động vận chuyển hàng hóa Công ty TNHH Trung Việt Logistics"
                            class="w-full h-full object-cover"
                            onerror="handleDriveImageError(this, 'TRUNG VIET LOGISTICS DA NANG', '0B3B78', 'FFFFFF')"
                        >
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== DANH MỤC DỊCH VỤ (2 CỘT TRÊN MOBILE, CHỮ NHỎ CHUẨN FLATSOME, KHÔNG NHÃN DÁN) ==================== -->
    <section id="dich-vu" class="py-7 md:py-10 bg-brand-light border-y border-slate-200/80">
        <div class="tvl-container">
            <div class="flatsome-section-title">
                <h2 class="text-[14px] sm:text-[16px] md:text-[18px] font-bold uppercase text-brand-navy tracking-wide">
                    DỊCH VỤ VẬN TẢI &amp; LOGISTICS
                </h2>
                <a href="#bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand-red hover:underline whitespace-nowrap">
                    Yêu cầu báo giá &rarr;
                </a>
            </div>

            <!-- Lưới sản phẩm/dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
            <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4 md:gap-5">
                <!-- Nội dung 7 dịch vụ được render đồng bộ từ dữ liệu JavaScript để hỗ trợ tìm kiếm & xem chi tiết -->
            </div>
        </div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME ==================== -->
    <section id="bang-gia" class="py-7 md:py-10 bg-white">
        <div class="tvl-container">
            <div class="flatsome-section-title">
                <h2 class="text-[14px] sm:text-[16px] md:text-[18px] font-bold uppercase text-brand-navy tracking-wide">
                    BẢNG GIÁ VẬN CHUYỂN THAM KHẢO
                </h2>
                <a href="#bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand-navy hover:text-brand-red whitespace-nowrap">
                    Báo giá chi tiết &rarr;
                </a>
            </div>

            <div class="rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse min-w-[600px]">
                        <thead>
                            <tr class="bg-brand-navy text-white text-[12px] sm:text-[13px] uppercase">
                                <th class="py-3 px-4 font-semibold">Loại hình / Tuyến vận chuyển</th>
                                <th class="py-3 px-4 font-semibold">Đơn vị tính</th>
                                <th class="py-3 px-4 font-semibold">Thời gian dự kiến</th>
                                <th class="py-3 px-4 font-semibold">Cước tham khảo</th>
                                <th class="py-3 px-4 font-semibold text-center">Đăng ký</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-[12px] sm:text-[13px] text-slate-700 bg-white">
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Vận tải Bắc Nam (Đà Nẵng &harr; Hà Nội / TP.HCM)</td>
                                <td class="py-3 px-4">Kg / Khối (m³)</td>
                                <td class="py-3 px-4">1 – 2 ngày</td>
                                <td class="py-3 px-4 font-bold text-brand-red">Từ 1.200đ/kg</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Dịch vụ Vận tải Bắc Nam')" class="px-3 py-1 rounded bg-brand-navy hover:bg-brand-red text-white text-[11px] font-semibold transition">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Dịch vụ xe tải chở hàng nguyên chuyến (1T – 15T)</td>
                                <td class="py-3 px-4">Chuyến / Km</td>
                                <td class="py-3 px-4">Giao thẳng theo yêu cầu</td>
                                <td class="py-3 px-4 font-bold text-brand-red">Liên hệ 0905.332.444</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Dịch vụ xe tải chở hàng')" class="px-3 py-1 rounded bg-brand-navy hover:bg-brand-red text-white text-[11px] font-semibold transition">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Vận chuyển Container 20ft / 40ft nội địa &amp; cảng</td>
                                <td class="py-3 px-4">Container</td>
                                <td class="py-3 px-4">1 – 3 ngày</td>
                                <td class="py-3 px-4 font-bold text-brand-red">Theo tuyến &amp; tải trọng</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Vận chuyển container')" class="px-3 py-1 rounded bg-brand-navy hover:bg-brand-red text-white text-[11px] font-semibold transition">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Vận chuyển hàng siêu trường, siêu trọng (Moóc lùn)</td>
                                <td class="py-3 px-4">Dự án / Kiện</td>
                                <td class="py-3 px-4">Theo phương án khảo sát</td>
                                <td class="py-3 px-4 font-bold text-brand-red">Khảo sát miễn phí</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Dịch vụ Vận chuyển hàng siêu trường, siêu trọng')" class="px-3 py-1 rounded bg-brand-navy hover:bg-brand-red text-white text-[11px] font-semibold transition">Báo giá</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 transition">
                                <td class="py-3 px-4 font-semibold text-brand-navy">Chuyển nhà trọn gói &amp; Chuyển kho xưởng trọn gói</td>
                                <td class="py-3 px-4">Gói trọn bộ</td>
                                <td class="py-3 px-4">Trong ngày / Theo tiến độ</td>
                                <td class="py-3 px-4 font-bold text-brand-red">Báo giá trọn gói</td>
                                <td class="py-3 px-4 text-center">
                                    <button type="button" onclick="selectQuoteService('Dịch vụ chuyển kho xưởng trọn gói')" class="px-3 py-1 rounded bg-brand-navy hover:bg-brand-red text-white text-[11px] font-semibold transition">Báo giá</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <p class="mt-2.5 text-[11px] sm:text-xs text-slate-500 italic">
                * Lưu ý: Giá cước thực tế phụ thuộc vào loại hàng hóa, khối lượng, kích thước và địa điểm giao nhận. Liên hệ trực tiếp <strong>0905.332.444</strong> để nhận chiết khấu tốt nhất cho khách hàng gửi hàng thường xuyên.
            </p>
        </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="py-7 md:py-10 bg-brand-light border-y border-slate-200/80">
        <div class="tvl-container">
            <div class="flatsome-section-title">
                <h2 class="text-[14px] sm:text-[16px] md:text-[18px] font-bold uppercase text-brand-navy tracking-wide">
                    TIN TỨC &amp; BÀI VIẾT VẬN TẢI
                </h2>
            </div>

            <!-- 2 cột trên điện thoại, 4 cột trên máy tính -->
            <div id="newsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 md:gap-5">
                <!-- 4 bài viết sử dụng đúng 4 ảnh Google Drive từ yêu cầu -->
            </div>
        </div>
    </section>

    <!-- ==================== FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia" class="py-7 md:py-10 bg-white">
        <div class="tvl-container">
            <div class="flatsome-section-title">
                <h2 class="text-[14px] sm:text-[16px] md:text-[18px] font-bold uppercase text-brand-navy tracking-wide">
                    YÊU CẦU TƯ VẤN &amp; BÁO GIÁ VẬN CHUYỂN
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-7 items-stretch">
                <!-- Cột trái: Quy trình làm việc ngắn gọn -->
                <div class="lg:col-span-5 rounded-xl bg-brand-navy text-white p-5 sm:p-6 flex flex-col justify-between shadow-sm">
                    <div class="space-y-4">
                        <h3 class="text-base sm:text-lg font-bold uppercase tracking-wide text-amber-400">
                            Cam Kết Từ Trung Việt Logistics
                        </h3>
                        <p class="text-[13px] sm:text-sm text-blue-100 leading-relaxed">
                            Quý khách chỉ cần để lại thông tin tuyến đường và loại hàng hóa, đội ngũ điều vận của Trung Việt Logistics sẽ phản hồi báo giá chi tiết và tối ưu chi phí nhất trong vòng 15 phút.
                        </p>
                        <ul class="space-y-3 text-[13px] sm:text-sm text-white">
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-brand-red text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
                                <span>Tiếp nhận thông tin hàng hóa &amp; khảo sát miễn phí tận nơi.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-brand-red text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
                                <span>Báo giá cước minh bạch, không phát sinh chi phí ẩn.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-brand-red text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
                                <span>Ký hợp đồng vận chuyển, đóng gói bốc xếp chuyên nghiệp.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="w-5 h-5 rounded-full bg-brand-red text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">4</span>
                                <span>Theo dõi lộ trình 24/7, giao hàng tận tay &amp; xuất hóa đơn VAT.</span>
                            </li>
                        </ul>
                    </div>
                    <div class="mt-6 pt-4 border-t border-white/20 text-[13px] space-y-1">
                        <div class="text-blue-200">Hỗ trợ báo giá trực tiếp 24/7:</div>
                        <a href="tel:0905332444" class="text-xl font-extrabold text-amber-400 hover:text-white transition">
                            0905.332.444
                        </a>
                    </div>
                </div>

                <!-- Cột phải: Form gửi yêu cầu báo giá -->
                <div class="lg:col-span-7 rounded-xl border border-slate-200 bg-brand-light p-5 sm:p-6 shadow-sm">
                    <form id="quoteForm" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên / Công ty *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên hoặc tên công ty" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 bg-white text-[13px] focus:border-brand-navy focus:outline-none">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905 332 444" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 bg-white text-[13px] focus:border-brand-navy focus:outline-none">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                                <select id="qService" required class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 bg-white text-[13px] focus:border-brand-navy focus:outline-none">
                                    <option value="Dịch vụ Vận tải Bắc Nam">Dịch vụ Vận tải Bắc Nam</option>
                                    <option value="Dịch vụ vận chuyển hàng hoá">Dịch vụ vận chuyển hàng hoá</option>
                                    <option value="Dịch vụ Vận chuyển hàng siêu trường, siêu trọng">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</option>
                                    <option value="Dịch vụ xe tải chở hàng">Dịch vụ xe tải chở hàng</option>
                                    <option value="Vận chuyển container">Vận chuyển container</option>
                                    <option value="Dịch vụ chuyển nhà trọn gói">Dịch vụ chuyển nhà trọn gói</option>
                                    <option value="Dịch vụ chuyển kho xưởng trọn gói">Dịch vụ chuyển kho xưởng trọn gói</option>
                                </select>
                            </div>
                            <div>
                                <label for="qRoute" class="block text-xs font-semibold text-slate-700 mb-1">Tuyến vận chuyển (Điểm đi &rarr; Điểm đến)</label>
                                <input id="qRoute" type="text" placeholder="Ví dụ: Đà Nẵng đi TP.HCM" class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 bg-white text-[13px] focus:border-brand-navy focus:outline-none">
                            </div>
                        </div>

                        <div>
                            <label for="qDetails" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả hàng hóa (Trọng lượng, kích thước, thời gian dự kiến)</label>
                            <textarea id="qDetails" rows="3" placeholder="Nhập thông tin chi tiết hàng hóa để nhận báo giá chính xác nhất..." class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 bg-white text-[13px] focus:border-brand-navy focus:outline-none"></textarea>
                        </div>

                        <!-- Thông báo phản hồi form (không dùng alert) -->
                        <div id="quoteFeedback" class="hidden p-3 rounded-lg text-[13px] font-medium"></div>

                        <div class="flex flex-wrap items-center justify-between gap-3">
                            <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[13px] sm:text-sm font-bold uppercase tracking-wide shadow transition">
                                Gửi Yêu Cầu Báo Giá
                            </button>
                            <span class="text-[11px] sm:text-xs text-slate-500">Hoặc gọi nhanh: <a href="tel:0905332444" class="font-bold text-brand-navy">0905.332.444</a></span>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ ==================== -->
    <section id="lien-he" class="py-7 md:py-10 bg-brand-light border-t border-slate-200">
        <div class="tvl-container">
            <div class="flatsome-section-title">
                <h2 class="text-[14px] sm:text-[16px] md:text-[18px] font-bold uppercase text-brand-navy tracking-wide">
                    BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE FACEBOOK
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6">
                <!-- Cột 1: Bản đồ Google Maps 771 Ngô Quyền, Phường An Hải, Đà Nẵng -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 bg-brand-navy text-white flex flex-wrap items-center justify-between gap-2">
                        <div class="text-[13px] font-bold uppercase">Bản Đồ Google Map — Trụ Sở Đà Nẵng</div>
                        <a
                            href="https://www.google.com/maps/search/?api=1&query=771+Ng%C3%B4+Quy%E1%BB%81n,+Ph%C6%B0%E1%BB%9Dng+An+H%E1%BA%A3i,+%C4%90%C3%A0+N%E1%BA%B5ng"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="text-[11px] sm:text-xs bg-white/15 hover:bg-brand-red px-2.5 py-1 rounded text-white transition"
                        >
                            Mở trên Google Maps &rarr;
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
                        <iframe
                            title="Bản đồ Công ty TNHH Trung Việt Logistics - 771 Ngô Quyền, Phường An Hải, Thành phố Đà Nẵng"
                            src="https://maps.google.com/maps?q=771%20Ng%C3%B4%20Quy%E1%BB%81n,%20Ph%C6%B0%E1%BB%9Dng%20An%20H%E1%BA%A3i,%20Th%C3%A0nh%20ph%E1%BB%91%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                    <div class="p-3.5 text-[12px] sm:text-[13px] text-slate-700 bg-slate-50 border-t border-slate-200">
                        <strong>Địa chỉ:</strong> 771 Ngô Quyền, Phường An Hải, Thành phố Đà Nẵng &nbsp;|&nbsp; <strong>Hotline:</strong> <a href="tel:0905332444" class="font-bold text-brand-red">0905.332.444</a>
                    </div>
                </div>

                <!-- Cột 2: Fanpage Facebook chính thức của Công ty -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between gap-2">
                        <div class="text-[13px] font-bold uppercase flex items-center gap-2">
                            <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.77-3.89 1.09 0 2.23.2 2.23.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
                            <span>Fanpage Facebook Chính Thức</span>
                        </div>
                        <a
                            href="https://www.facebook.com/profile.php?id=100064692860546&locale=vi_VN"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="text-[11px] sm:text-xs bg-white/20 hover:bg-white/30 px-2.5 py-1 rounded text-white transition"
                        >
                            Theo dõi Page
                        </a>
                    </div>

                    <!-- Khung nhúng Facebook Page Plugin + Thẻ thông tin Fanpage đồng bộ -->
                    <div class="p-3.5 flex-1 flex flex-col justify-between gap-3">
                        <!-- Thẻ nhận diện Fanpage luôn hiển thị rõ ràng kể cả khi trình duyệt chặn cookie Facebook -->
                        <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200">
                            <img
                                src="https://lh3.googleusercontent.com/d/1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp=w200"
                                data-drive-id="1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp"
                                alt="Avatar Fanpage Trung Việt Logistics"
                                class="w-12 h-12 rounded-lg object-contain bg-white border border-slate-200 p-1 shrink-0"
                                onerror="handleDriveImageError(this, 'TVL', '0B3B78', 'FFFFFF')"
                            >
                            <div class="min-w-0 flex-1">
                                <div class="text-[13px] font-bold text-brand-navy leading-snug">CÔNG TY TNHH TRUNG VIỆT LOGISTICS</div>
                                <div class="text-[11px] text-slate-500 mt-0.5">Vận tải Bắc Nam • Container • Siêu trường siêu trọng</div>
                            </div>
                        </div>

                        <!-- Nhúng trực tiếp Fanpage Facebook -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50 min-h-[215px]">
                            <iframe
                                title="Fanpage Facebook Công ty TNHH Trung Việt Logistics"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100064692860546&tabs=timeline&width=500&height=230&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="100%"
                                height="230"
                                style="border:none; overflow:hidden;"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                loading="lazy"
                            ></iframe>
                        </div>

                        <a
                            href="https://www.facebook.com/profile.php?id=100064692860546&locale=vi_VN"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="w-full inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-[#1877F2] hover:bg-[#1464CC] text-white text-[13px] font-semibold transition"
                        >
                            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.77-3.89 1.09 0 2.23.2 2.23.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
                            <span>Truy cập Fanpage Trung Việt Logistics</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== FOOTER CHUYÊN NGHIỆP CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-navyDark text-slate-200 pt-8 pb-20 md:pb-8">
        <div class="tvl-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-6 pb-7 border-b border-white/15">
                <!-- Cột thông tin doanh nghiệp -->
                <div class="lg:col-span-5 space-y-3">
                    <div class="flex items-center gap-3">
                        <img
                            src="https://lh3.googleusercontent.com/d/1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp=w300"
                            data-drive-id="1RbYjz_XrmdPE5KOH9QNA9wpeJUraMRdp"
                            alt="Logo Công ty TNHH Trung Việt Logistics"
                            class="h-10 w-auto bg-white p-1 rounded object-contain"
                            onerror="handleDriveImageError(this, 'TRUNG VIET', '0B3B78', 'FFFFFF')"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white uppercase">CÔNG TY TNHH TRUNG VIỆT LOGISTICS</div>
                            <div class="text-xs text-amber-400">trungvietlogistics.com</div>
                        </div>
                    </div>
                    <ul class="space-y-1.5 text-[12px] sm:text-[13px] text-slate-300 leading-relaxed">
                        <li><strong>Địa chỉ:</strong> 771 Ngô Quyền, Phường An Hải, Thành phố Đà Nẵng</li>
                        <li><strong>Hotline / Zalo:</strong> <a href="tel:0905332444" class="text-amber-400 font-bold hover:underline">0905.332.444</a></li>
                        <li><strong>Website:</strong> <a href="https://trungvietlogistics.com" class="hover:text-white underline">trungvietlogistics.com</a></li>
                        <li><strong>Fanpage:</strong> <a href="https://www.facebook.com/profile.php?id=100064692860546&locale=vi_VN" target="_blank" rel="noopener noreferrer" class="hover:text-white underline">Công ty TNHH Trung Việt Logistics</a></li>
                    </ul>
                </div>

                <!-- Cột dịch vụ chính -->
                <div class="lg:col-span-4 space-y-2.5">
                    <h3 class="text-[13px] font-bold uppercase text-white tracking-wide border-b border-white/15 pb-1.5">Dịch Vụ Chính</h3>
                    <ul class="space-y-1.5 text-[12px] sm:text-[13px] text-slate-300">
                        <li><a href="#dich-vu" onclick="openServiceModal(0)" class="hover:text-amber-400 transition">• Dịch vụ Vận tải Bắc Nam</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModal(1)" class="hover:text-amber-400 transition">• Dịch vụ vận chuyển hàng hoá</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModal(2)" class="hover:text-amber-400 transition">• Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModal(3)" class="hover:text-amber-400 transition">• Dịch vụ xe tải chở hàng</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModal(4)" class="hover:text-amber-400 transition">• Vận chuyển container</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModal(5)" class="hover:text-amber-400 transition">• Dịch vụ chuyển nhà trọn gói</a></li>
                        <li><a href="#dich-vu" onclick="openServiceModal(6)" class="hover:text-amber-400 transition">• Dịch vụ chuyển kho xưởng trọn gói</a></li>
                    </ul>
                </div>

                <!-- Cột liên kết nhanh -->
                <div class="lg:col-span-3 space-y-2.5">
                    <h3 class="text-[13px] font-bold uppercase text-white tracking-wide border-b border-white/15 pb-1.5">Liên Kết Nhanh</h3>
                    <ul class="space-y-1.5 text-[12px] sm:text-[13px] text-slate-300">
                        <li><a href="#trang-chu" class="hover:text-amber-400 transition">• Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">• Giới thiệu công ty</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-400 transition">• Bảng giá vận chuyển</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition">• Tin tức &amp; kinh nghiệm</a></li>
                        <li><a href="#bao-gia" class="hover:text-amber-400 transition">• Gửi yêu cầu báo giá</a></li>
                        <li><a href="#lien-he" class="hover:text-amber-400 transition">• Bản đồ &amp; Liên hệ</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400">
                <div>&copy; <span id="currentYear">2027</span> CÔNG TY TNHH TRUNG VIỆT LOGISTICS (trungvietlogistics.com). All rights reserved.</div>
                <div>Địa chỉ: 771 Ngô Quyền, Phường An Hải, TP Đà Nẵng</div>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE ==================== -->
    <!-- Hiển thị dạng cột nổi góc phải trên máy tính & máy tính bảng -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-50 flex-col items-end gap-2.5" aria-label="Nút liên hệ nhanh máy tính">
        <!-- Nút Zalo -->
        <a
            href="https://zalo.me/0905332444"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex items-center gap-2 pl-3.5 pr-2 py-2 rounded-full bg-[#0068FF] hover:bg-[#0055D4] text-white shadow-lg transition"
            aria-label="Chat Zalo Trung Việt Logistics"
        >
            <span class="text-xs font-bold tracking-wide">Chat Zalo</span>
            <span class="w-8 h-8 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a
            href="https://www.facebook.com/profile.php?id=100064692860546&locale=vi_VN"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex items-center gap-2 pl-3.5 pr-2 py-2 rounded-full bg-[#1877F2] hover:bg-[#1261C9] text-white shadow-lg transition"
            aria-label="Fanpage Facebook Trung Việt Logistics"
        >
            <span class="text-xs font-bold tracking-wide">Facebook</span>
            <span class="w-8 h-8 rounded-full bg-white text-[#1877F2] flex items-center justify-center">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.77-3.89 1.09 0 2.23.2 2.23.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a
            href="tel:0905332444"
            class="pulse-hotline flex items-center gap-2 pl-4 pr-2 py-2 rounded-full bg-brand-red hover:bg-brand-redDark text-white shadow-xl transition"
            aria-label="Gọi Hotline 0905.332.444"
        >
            <span class="text-xs font-extrabold tracking-wide">0905.332.444</span>
            <span class="w-8 h-8 rounded-full bg-white text-brand-red flex items-center justify-center">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24 11.36 11.36 0 003.58.57 1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1 11.36 11.36 0 00.57 3.58 1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            </span>
        </a>
    </div>

    <!-- Thanh liên hệ nổi bật dưới đáy màn hình tối ưu riêng cho điện thoại (không che nội dung, dễ bấm) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-1.5 grid grid-cols-3 gap-1.5" aria-label="Thanh liên hệ nhanh điện thoại">
        <a
            href="https://zalo.me/0905332444"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-1.5 py-2 px-2 rounded-lg bg-[#0068FF] text-white text-[12px] font-bold active:scale-95 transition"
        >
            <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] text-[9px] font-extrabold flex items-center justify-center">Zalo</span>
            <span>Zalo</span>
        </a>
        <a
            href="https://www.facebook.com/profile.php?id=100064692860546&locale=vi_VN"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-1.5 py-2 px-2 rounded-lg bg-[#1877F2] text-white text-[12px] font-bold active:scale-95 transition"
        >
            <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.77-3.89 1.09 0 2.23.2 2.23.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
            <span>Facebook</span>
        </a>
        <a
            href="tel:0905332444"
            class="flex items-center justify-center gap-1.5 py-2 px-2 rounded-lg bg-brand-red text-white text-[12px] font-bold active:scale-95 transition"
        >
            <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24 11.36 11.36 0 003.58.57 1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1 11.36 11.36 0 00.57 3.58 1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            <span>Hotline</span>
        </a>
    </div>

    <!-- ==================== MODAL XEM CHI TIẾT DỊCH VỤ & BÀI VIẾT ==================== -->
    <div id="detailModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
        <div class="bg-white w-full max-w-2xl rounded-xl shadow-2xl overflow-hidden max-h-[90vh] flex flex-col">
            <div class="flex items-center justify-between px-4 sm:px-5 py-3 bg-brand-navy text-white">
                <h3 id="modalTitle" class="text-sm sm:text-base font-bold pr-4">Chi tiết</h3>
                <button type="button" onclick="closeDetailModal()" aria-label="Đóng cửa sổ" class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center transition shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
            <div class="p-4 sm:p-5 overflow-y-auto space-y-4">
                <div class="rounded-lg overflow-hidden border border-slate-200 bg-slate-50 aspect-[16/10]">
                    <img id="modalImage" src="" alt="" class="w-full h-full object-cover">
                </div>
                <div id="modalBody" class="text-[13px] sm:text-sm text-slate-700 leading-relaxed space-y-2.5"></div>
            </div>
            <div class="px-4 sm:px-5 py-3 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
                <a href="tel:0905332444" class="inline-flex items-center gap-1.5 text-[13px] font-bold text-brand-red hover:underline">
                    Hotline tư vấn: 0905.332.444
                </a>
                <div class="flex items-center gap-2">
                    <button type="button" id="modalQuoteBtn" class="px-4 py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-[13px] font-semibold transition">
                        Nhận báo giá dịch vụ này
                    </button>
                    <button type="button" onclick="closeDetailModal()" class="px-3.5 py-2 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs sm:text-[13px] font-semibold transition">
                        Đóng
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ TƯƠNG TÁC ==================== -->
    <script>
        // Hàm dự phòng ảnh Google Drive: thử lần lượt lh3 -> drive thumbnail -> ảnh placeholder chuẩn
        function handleDriveImageError(imgEl, labelText, bgHex, txtHex) {
            try {
                const attempt = parseInt(imgEl.getAttribute('data-fallback-step') || '0', 10);
                const driveId = imgEl.getAttribute('data-drive-id');
                if (attempt === 0 && driveId) {
                    imgEl.setAttribute('data-fallback-step', '1');
                    imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
                } else if (attempt === 1) {
                    imgEl.setAttribute('data-fallback-step', '2');
                    imgEl.src = 'https://placehold.co/800x500/' + (bgHex || '0B3B78') + '/' + (txtHex || 'FFFFFF') + '?text=' + encodeURIComponent(labelText || 'TRUNG VIET LOGISTICS');
                }
            } catch (e) {
                // Giữ nguyên trạng thái an toàn nếu có lỗi phát sinh
            }
        }

        // Dữ liệu 7 Dịch vụ chính kèm chính xác mã ảnh Google Drive từ yêu cầu
        const servicesData = [
            {
                id: 0,
                title: 'Dịch vụ Vận tải Bắc Nam',
                driveId: '152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj',
                shortDesc: 'Vận chuyển hàng lẻ, hàng ghép và nguyên chuyến xuyên suốt tuyến Đà Nẵng – Hà Nội – TP.HCM.',
                details: [
                    'Lịch xe chạy cố định hằng ngày trên trục quốc lộ Bắc – Trung – Nam, đáp ứng tiến độ giao nhận nhanh chóng và ổn định.',
                    'Nhận vận chuyển đa dạng mặt hàng: hàng công nghiệp, vật liệu xây dựng, máy móc, hàng tiêu dùng, nông sản và hàng phân phối đại lý.',
                    'Hỗ trợ giao nhận tận nơi (Door to Door), bốc xếp tại kho bãi Đà Nẵng, Hà Nội, TP.HCM cùng đầy đủ chứng từ hóa đơn VAT.'
                ]
            },
            {
                id: 1,
                title: 'Dịch vụ vận chuyển hàng hoá',
                driveId: '1a9I5XCAquVb547LIrDsR6XMX4p57MUsq',
                shortDesc: 'Giao nhận hàng hóa an toàn nội tỉnh Đà Nẵng, khu vực miền Trung và toàn quốc.',
                details: [
                    'Nhận vận chuyển từ kiện hàng nhỏ lẻ đến các lô hàng dự án số lượng lớn với quy trình kiểm đếm chặt chẽ.',
                    'Hàng hóa được phân loại, chèn lót, gia cố cẩn thận trên xe thùng kín và xe mui bạt chống thấm mưa nắng.',
                    'Cam kết bồi thường 100% giá trị hàng hóa theo hợp đồng nếu xảy ra hư hỏng hoặc thất thoát trong quá trình vận chuyển.'
                ]
            },
            {
                id: 2,
                title: 'Dịch vụ Vận chuyển hàng siêu trường, siêu trọng',
                driveId: '1odnJrdEFVinkJyw3Ew5NU4B0F-TlLTJG',
                shortDesc: 'Chuyên chở thiết bị quá khổ, quá tải, máy móc công trình bằng rơ-moóc lùn chuyên dụng.',
                details: [
                    'Sở hữu dàn xe đầu kéo công suất lớn, moóc lùn, moóc sàn chuyên chở bồn công nghiệp, máy xúc, máy đào, kết cấu thép, trạm biến áp.',
                    'Thực hiện khảo sát tuyến đường, lập phương án chằng buộc kỹ thuật và xin giấy phép lưu hành đặc biệt đúng quy định pháp luật.',
                    'Đội ngũ lái xe và kỹ thuật viên dày dặn kinh nghiệm đảm bảo an toàn tuyệt đối cho các công trình trọng điểm.'
                ]
            },
            {
                id: 3,
                title: 'Dịch vụ xe tải chở hàng',
                driveId: '1kefuO2zkgpTuD0GblMeMJygZB127IMA9',
                shortDesc: 'Cho thuê xe tải chở hàng từ 1 tấn, 2.5 tấn, 5 tấn đến 15 tấn linh hoạt theo chuyến.',
                details: [
                    'Đội xe tải đời mới đa kích thước thùng (thùng kín, thùng bạt, xe cẩu tự hành) luôn sẵn sàng điều động nhanh tại Đà Nẵng.',
                    'Phù hợp cho khách hàng cần thuê xe nguyên chuyến giao hàng siêu thị, khu công nghiệp, công trình hoặc chuyển phát nhanh liên tỉnh.',
                    'Cước phí cạnh tranh, tính giá minh bạch theo km hoặc trọn chuyến, có hợp đồng dài hạn ưu đãi cho doanh nghiệp.'
                ]
            },
            {
                id: 4,
                title: 'Vận chuyển container',
                driveId: '1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp',
                shortDesc: 'Kéo container 20ft, 40ft từ cảng Tiên Sa Đà Nẵng và vận chuyển container đường bộ Bắc Nam.',
                details: [
                    'Chuyên kéo container hàng xuất nhập khẩu tại cảng Tiên Sa (Đà Nẵng), cảng Chu Lai, cảng Quy Nhơn đi các khu công nghiệp.',
                    'Vận chuyển container khô, container lạnh Bắc – Trung – Nam giúp bảo vệ hàng hóa tối ưu và tiết kiệm chi phí trên mỗi tấn hàng.',
                    'Hỗ trợ đóng rút hàng, nâng hạ container và phối hợp linh hoạt lịch trình giao nhận tại kho khách hàng.'
                ]
            },
            {
                id: 5,
                title: 'Dịch vụ chuyển nhà trọn gói',
                driveId: '1TcbFoZZpGEPdi00neyy4SLBFirHGIaPx',
                shortDesc: 'Tháo lắp nội thất, đóng gói đồ đạc cẩn thận và vận chuyển nhà trọn gói tại Đà Nẵng & đi tỉnh.',
                details: [
                    'Cung cấp đầy đủ vật tư đóng gói: thùng carton 5 lớp, màng PE, xốp nổ chống sốc, băng keo chuyên dụng.',
                    'Nhân viên kỹ thuật hỗ trợ tháo lắp điều hòa, giường tủ, bàn ghế, thiết bị điện tử và sắp xếp lại gọn gàng tại nhà mới.',
                    'Báo giá trọn gói 1 lần sau khi khảo sát, cam kết không phát sinh chi phí phụ và đảm bảo an toàn tài sản gia đình.'
                ]
            },
            {
                id: 6,
                title: 'Dịch vụ chuyển kho xưởng trọn gói',
                driveId: '1c2rBcjvbaSavpVXHNUyqTm-wIvCgWFH7',
                shortDesc: 'Di dời dây chuyền máy móc, kệ kho, hàng tồn kho nhà xưởng nhanh chóng, đúng tiến độ.',
                details: [
                    'Lập kế hoạch di dời chi tiết theo từng khu vực giúp doanh nghiệp giảm tối đa thời gian gián đoạn sản xuất.',
                    'Kết hợp đầy đủ phương tiện hỗ trợ: xe nâng, xe cẩu tự hành, xe tải tải trọng lớn và đội ngũ công nhân tháo dỡ chuyên nghiệp.',
                    'Đảm bảo an toàn lao động, nghiệm thu bàn giao rõ ràng từng hạng mục thiết bị và xuất đầy đủ hóa đơn tài chính.'
                ]
            }
        ];

        // Dữ liệu 4 bài viết Tin tức kèm chính xác 4 mã ảnh Google Drive từ yêu cầu
        const newsData = [
            {
                id: 0,
                title: 'Cập nhật lịch trình và cước vận tải hàng hóa Bắc Nam từ Đà Nẵng',
                date: '15/12/2026',
                driveId: '1GIp7kdWI8m7_pEpz_Z-9tkNKOEA-L4Zr',
                excerpt: 'Trung Việt Logistics duy trì lịch xe chạy cố định mỗi ngày tuyến Đà Nẵng – Hà Nội – TP.HCM giúp khách hàng tối ưu thời gian và chi phí.',
                content: [
                    'Nhu cầu luân chuyển hàng hóa giữa Đà Nẵng với hai đầu cầu kinh tế Hà Nội và TP.HCM ngày càng tăng cao. Để đảm bảo tiến độ giao nhận liên tục, Công ty TNHH Trung Việt Logistics bố trí nhiều khung giờ xuất bến mỗi ngày cho cả hàng ghép và hàng bao nguyên xe.',
                    'Khách hàng gửi hàng số lượng lớn hoặc ký hợp đồng vận chuyển định kỳ sẽ được áp dụng chính sách chiết khấu cước hấp dẫn, hỗ trợ lưu kho ngắn hạn và bốc xếp miễn phí tại bãi xe Đà Nẵng.',
                    'Để nhận báo giá chính xác theo trọng lượng và quy cách đóng gói, quý khách vui lòng liên hệ trực tiếp Hotline 0905.332.444.'
                ]
            },
            {
                id: 1,
                title: 'Quy trình vận chuyển hàng siêu trường, siêu trọng an toàn đúng quy định',
                date: '08/12/2026',
                driveId: '1Cam_LnbPrGHyBcraIeHdJVhOUYr5bPE3',
                excerpt: 'Những yêu cầu kỹ thuật quan trọng về khảo sát tuyến đường, chọn rơ-moóc lùn và giấy phép lưu hành khi chở thiết bị quá khổ quá tải.',
                content: [
                    'Vận chuyển hàng siêu trường, siêu trọng đòi hỏi đơn vị thực hiện phải có năng lực phương tiện chuyên dụng cùng đội ngũ kỹ thuật giàu kinh nghiệm thực địa.',
                    'Trước mỗi chuyến hàng, Trung Việt Logistics đều tiến hành đo đạc kích thước thực tế, kiểm tra tải trọng cầu đường, chiều cao tĩnh không và lập phương án chằng buộc chắc chắn trên moóc lùn.',
                    'Việc tuân thủ nghiêm ngặt quy định về xe dẫn đường, cảnh báo an toàn và giấy phép lưu hành giúp mọi lô hàng máy móc công trình đến nơi an toàn, đúng tiến độ thi công.'
                ]
            },
            {
                id: 2,
                title: 'Giải pháp chuyển kho xưởng trọn gói không gián đoạn sản xuất cho doanh nghiệp',
                date: '26/11/2026',
                driveId: '1sF5m0HRc_ViwrlhQJl_P3DjMtk_3rUS9',
                excerpt: 'Cách lập kế hoạch phân loại máy móc, sử dụng xe nâng – xe cẩu đồng bộ để di dời nhà xưởng nhanh chóng tại khu vực miền Trung.',
                content: [
                    'Di dời kho bãi hoặc nhà xưởng sản xuất là công việc phức tạp liên quan đến nhiều máy móc nặng, hệ thống giá kệ và hàng tồn kho giá trị lớn.',
                    'Trung Việt Logistics cung cấp giải pháp trọn gói từ khâu khảo sát mặt bằng, đánh số thứ tự từng thiết bị, tháo lắp dây chuyền đến vận chuyển bằng xe tải, xe container và xe cẩu chuyên dụng.',
                    'Nhờ quy trình phối hợp nhịp nhàng, doanh nghiệp có thể nhanh chóng ổn định sản xuất tại địa điểm mới với chi phí được kiểm soát rõ ràng ngay từ đầu.'
                ]
            },
            {
                id: 3,
                title: 'Kinh nghiệm đóng gói và chọn xe tải chở hàng liên tỉnh tiết kiệm nhất',
                date: '14/11/2026',
                driveId: '1yVINs1BNg7dOgWZHmMinW35y8wIBbfo3',
                excerpt: 'Hướng dẫn cách đóng kiện pallet, bảo vệ hàng dễ vỡ và lựa chọn giữa hàng ghép hay bao nguyên xe phù hợp với từng đơn hàng.',
                content: [
                    'Đóng gói đúng tiêu chuẩn là yếu tố then chốt giúp hàng hóa hạn chế tối đa va đập trong suốt hành trình vận chuyển đường dài Bắc Nam.',
                    'Đối với hàng nặng gọn nên đóng kiện gỗ hoặc đặt trên pallet để thuận tiện xe nâng bốc xếp; với hàng dễ vỡ cần chèn xốp nổ, bọc màng PE nhiều lớp và dán ký hiệu nhận diện rõ ràng.',
                    'Nếu hàng chiếm trên 70% thể tích thùng xe hoặc cần giao gấp đúng giờ, phương án thuê xe tải nguyên chuyến sẽ tiết kiệm thời gian và đảm bảo an toàn cao nhất.'
                ]
            }
        ];

        // Render danh sách 7 dịch vụ chuẩn Flatsome (không nhãn dán, tên chữ nhỏ đầy đủ không bị cắt)
        function renderServices() {
            const container = document.getElementById('servicesGrid');
            if (!container) return;

            container.innerHTML = servicesData.map(function (item) {
                const imgUrl = 'https://lh3.googleusercontent.com/d/' + item.driveId + '=w800';
                return `
                    <article class="bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition overflow-hidden flex flex-col">
                        <button type="button" onclick="openServiceModal(${item.id})" class="block w-full text-left focus:outline-none group">
                            <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                                <img
                                    src="${imgUrl}"
                                    data-drive-id="${item.driveId}"
                                    alt="${item.title}"
                                    loading="lazy"
                                    class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                                    onerror="handleDriveImageError(this, '${item.title.replace(/'/g, '')}', '0B3B78', 'FFFFFF')"
                                >
                            </div>
                        </button>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                            <div>
                                <!-- Tên dịch vụ chữ nhỏ chuẩn theme Flatsome, hiển thị trọn vẹn không cắt chữ hay tràn viền -->
                                <h3 class="text-[12px] sm:text-[13px] md:text-[14px] font-semibold leading-snug text-slate-800 break-words">
                                    <button type="button" onclick="openServiceModal(${item.id})" class="text-left hover:text-brand-red transition">
                                        ${item.title}
                                    </button>
                                </h3>
                                <p class="hidden sm:block mt-1.5 text-[12px] text-slate-500 leading-relaxed">
                                    ${item.shortDesc}
                                </p>
                            </div>
                            <div class="pt-1.5 border-t border-slate-100 flex items-center justify-between gap-1">
                                <button type="button" onclick="openServiceModal(${item.id})" class="text-[11px] sm:text-[12px] font-semibold text-brand-navy hover:text-brand-red transition">
                                    Chi tiết
                                </button>
                                <button type="button" onclick="selectQuoteService('${item.title.replace(/'/g, "\\'")}')" class="px-2 py-1 sm:px-2.5 rounded bg-brand-red/10 hover:bg-brand-red text-brand-red hover:text-white text-[10px] sm:text-[11px] font-bold transition whitespace-nowrap">
                                    Báo giá
                                </button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        // Render 4 bài viết Tin tức trang chủ
        function renderNews() {
            const container = document.getElementById('newsGrid');
            if (!container) return;

            container.innerHTML = newsData.map(function (post) {
                const imgUrl = 'https://lh3.googleusercontent.com/d/' + post.driveId + '=w800';
                return `
                    <article class="bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition overflow-hidden flex flex-col">
                        <button type="button" onclick="openNewsModal(${post.id})" class="block w-full text-left focus:outline-none group">
                            <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                                <img
                                    src="${imgUrl}"
                                    data-drive-id="${post.driveId}"
                                    alt="${post.title}"
                                    loading="lazy"
                                    class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                                    onerror="handleDriveImageError(this, 'TIN TUC TRUNG VIET', '072752', 'FFFFFF')"
                                >
                            </div>
                        </button>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                            <div>
                                <div class="text-[10px] sm:text-[11px] text-slate-400 font-medium mb-1">${post.date}</div>
                                <h3 class="text-[12px] sm:text-[13px] font-semibold leading-snug text-slate-800 break-words">
                                    <button type="button" onclick="openNewsModal(${post.id})" class="text-left hover:text-brand-red transition">
                                        ${post.title}
                                    </button>
                                </h3>
                                <p class="hidden sm:block mt-1.5 text-[12px] text-slate-500 leading-relaxed">
                                    ${post.excerpt}
                                </p>
                            </div>
                            <div class="pt-1.5 border-t border-slate-100">
                                <button type="button" onclick="openNewsModal(${post.id})" class="text-[11px] sm:text-[12px] font-semibold text-brand-navy hover:text-brand-red transition">
                                    Xem bài viết &rarr;
                                </button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        // ==================== BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY ====================
        let currentSlide = 0;
        let isAnimatingSlide = false;
        let bannerInterval = null;
        const slideElements = Array.from(document.querySelectorAll('#heroSlider .tvl-slide'));
        const dotElements = Array.from(document.querySelectorAll('#heroSlider .banner-dot'));

        function updateBannerDots(activeIdx) {
            dotElements.forEach(function (dot, idx) {
                if (idx === activeIdx) {
                    dot.classList.remove('w-2', 'sm:w-2.5', 'bg-white/60');
                    dot.classList.add('w-5', 'sm:w-7', 'bg-brand-red');
                } else {
                    dot.classList.remove('w-5', 'sm:w-7', 'bg-brand-red');
                    dot.classList.add('w-2', 'sm:w-2.5', 'bg-white/60');
                }
            });
        }

        // Trượt banner theo hướng: direction = 'right' (trượt sang phải: cũ đi sang +100%, mới từ -100% trượt vào 0%)
        function goToSlide(targetIdx, direction) {
            if (isAnimatingSlide || targetIdx === currentSlide || slideElements.length < 2) return;
            isAnimatingSlide = true;

            const currentEl = slideElements[currentSlide];
            const nextEl = slideElements[targetIdx];
            const dir = direction || 'right';

            // Chuẩn bị vị trí bắt đầu không có transition
            nextEl.style.transition = 'none';
            nextEl.style.zIndex = '3';
            currentEl.style.zIndex = '2';

            if (dir === 'right') {
                nextEl.style.transform = 'translateX(-100%)';
            } else {
                nextEl.style.transform = 'translateX(100%)';
            }

            // Ép trình duyệt cập nhật layout trước khi chạy hiệu ứng trượt
            void nextEl.offsetWidth;

            currentEl.style.transition = 'transform 650ms cubic-bezier(0.4, 0, 0.2, 1)';
            nextEl.style.transition = 'transform 650ms cubic-bezier(0.4, 0, 0.2, 1)';

            if (dir === 'right') {
                currentEl.style.transform = 'translateX(100%)';
            } else {
                currentEl.style.transform = 'translateX(-100%)';
            }
            nextEl.style.transform = 'translateX(0%)';

            currentSlide = targetIdx;
            updateBannerDots(currentSlide);

            setTimeout(function () {
                currentEl.style.transition = 'none';
                currentEl.style.zIndex = '1';
                nextEl.style.zIndex = '2';
                isAnimatingSlide = false;
            }, 680);
        }

        function startBannerAutoSlide() {
            stopBannerAutoSlide();
            bannerInterval = setInterval(function () {
                const nextIdx = (currentSlide + 1) % slideElements.length;
                // Tự động trượt sang phải đúng chu kỳ 3 giây (3000ms)
                goToSlide(nextIdx, 'right');
            }, 3000);
        }

        function stopBannerAutoSlide() {
            if (bannerInterval) {
                clearInterval(bannerInterval);
                bannerInterval = null;
            }
        }

        // Sự kiện nút chuyển banner & vuốt cảm ứng trên điện thoại
        document.getElementById('bannerNextBtn').addEventListener('click', function () {
            const nextIdx = (currentSlide + 1) % slideElements.length;
            goToSlide(nextIdx, 'right');
            startBannerAutoSlide();
        });

        document.getElementById('bannerPrevBtn').addEventListener('click', function () {
            const prevIdx = (currentSlide - 1 + slideElements.length) % slideElements.length;
            goToSlide(prevIdx, 'left');
            startBannerAutoSlide();
        });

        dotElements.forEach(function (dot) {
            dot.addEventListener('click', function () {
                const idx = parseInt(dot.getAttribute('data-dot'), 10);
                goToSlide(idx, 'right');
                startBannerAutoSlide();
            });
        });

        const heroSliderEl = document.getElementById('heroSlider');
        let touchStartX = 0;
        heroSliderEl.addEventListener('touchstart', function (e) {
            touchStartX = e.changedTouches[0].clientX;
            stopBannerAutoSlide();
        }, { passive: true });

        heroSliderEl.addEventListener('touchend', function (e) {
            const diffX = e.changedTouches[0].clientX - touchStartX;
            if (Math.abs(diffX) > 40) {
                if (diffX > 0) {
                    goToSlide((currentSlide + 1) % slideElements.length, 'right');
                } else {
                    goToSlide((currentSlide - 1 + slideElements.length) % slideElements.length, 'left');
                }
            }
            startBannerAutoSlide();
        }, { passive: true });

        // ==================== MENU ĐIỆN THOẠI & DROPDOWN MÁY TÍNH ====================
        const mobileMenuToggle = document.getElementById('mobileMenuToggle');
        const mobileMenuPanel = document.getElementById('mobileMenuPanel');
        const mobileMenuIconOpen = document.getElementById('mobileMenuIconOpen');
        const mobileMenuIconClose = document.getElementById('mobileMenuIconClose');

        function closeMobileMenu() {
            mobileMenuPanel.classList.add('hidden');
            mobileMenuIconOpen.classList.remove('hidden');
            mobileMenuIconClose.classList.add('hidden');
            mobileMenuToggle.setAttribute('aria-expanded', 'false');
        }

        mobileMenuToggle.addEventListener('click', function () {
            const isHidden = mobileMenuPanel.classList.contains('hidden');
            if (isHidden) {
                mobileMenuPanel.classList.remove('hidden');
                mobileMenuIconOpen.classList.add('hidden');
                mobileMenuIconClose.classList.remove('hidden');
                mobileMenuToggle.setAttribute('aria-expanded', 'true');
            } else {
                closeMobileMenu();
            }
        });

        // Dropdown dịch vụ trên điện thoại
        const mobileServiceDropdownBtn = document.getElementById('mobileServiceDropdownBtn');
        const mobileServiceSubmenu = document.getElementById('mobileServiceSubmenu');
        const mobileServiceChevron = document.getElementById('mobileServiceChevron');

        mobileServiceDropdownBtn.addEventListener('click', function () {
            mobileServiceSubmenu.classList.toggle('hidden');
            mobileServiceChevron.classList.toggle('rotate-180');
        });

        // Nút click Dropdown dịch vụ trên máy tính (hỗ trợ cả hover và click)
        const desktopServiceDropdown = document.getElementById('desktopServiceDropdown');
        const desktopDropdownBtn = document.getElementById('desktopDropdownBtn');
        desktopDropdownBtn.addEventListener('click', function (e) {
            e.preventDefault();
            e.stopPropagation();
            desktopServiceDropdown.classList.toggle('open');
        });
        document.addEventListener('click', function (e) {
            if (!desktopServiceDropdown.contains(e.target)) {
                desktopServiceDropdown.classList.remove('open');
            }
        });

        // ==================== TÌM KIẾM NHANH DỊCH VỤ & BÀI VIẾT ====================
        const searchInput = document.getElementById('searchInput');
        const searchResultsBox = document.getElementById('searchResultsBox');
        const headerSearchForm = document.getElementById('headerSearchForm');

        function normalizeVietnamese(str) {
            return (str || '')
                .toLowerCase()
                .normalize('NFD')
                .replace(/[\u0300-\u036f]/g, '')
                .replace(/đ/g, 'd');
        }

        function performQuickSearch(keyword) {
            const cleanKey = normalizeVietnamese(keyword.trim());
            if (!cleanKey) {
                searchResultsBox.classList.add('hidden');
                searchResultsBox.innerHTML = '';
                return;
            }

            const matchedServices = servicesData.filter(function (s) {
                return normalizeVietnamese(s.title + ' ' + s.shortDesc).includes(cleanKey);
            });
            const matchedNews = newsData.filter(function (n) {
                return normalizeVietnamese(n.title + ' ' + n.excerpt).includes(cleanKey);
            });

            if (matchedServices.length === 0 && matchedNews.length === 0) {
                searchResultsBox.innerHTML = '<div class="p-3 text-xs text-slate-500">Không tìm thấy dịch vụ hoặc bài viết phù hợp. Vui lòng gọi <strong>0905.332.444</strong> để được tư vấn.</div>';
                searchResultsBox.classList.remove('hidden');
                return;
            }

            let html = '';
            matchedServices.forEach(function (s) {
                html += `<button type="button" onclick="openServiceModal(${s.id}); hideSearchBox();" class="w-full text-left px-3.5 py-2.5 hover:bg-brand-light flex items-center justify-between gap-2 transition">
                    <span class="text-xs sm:text-[13px] font-semibold text-brand-navy">${s.title}</span>
                    <span class="text-[10px] text-brand-red font-semibold shrink-0">Dịch vụ</span>
                </button>`;
            });
            matchedNews.forEach(function (n) {
                html += `<button type="button" onclick="openNewsModal(${n.id}); hideSearchBox();" class="w-full text-left px-3.5 py-2.5 hover:bg-brand-light flex items-center justify-between gap-2 transition">
                    <span class="text-xs sm:text-[13px] font-medium text-slate-700">${n.title}</span>
                    <span class="text-[10px] text-slate-500 shrink-0">Tin tức</span>
                </button>`;
            });

            searchResultsBox.innerHTML = html;
            searchResultsBox.classList.remove('hidden');
        }

        function hideSearchBox() {
            searchResultsBox.classList.add('hidden');
        }

        searchInput.addEventListener('input', function () {
            performQuickSearch(searchInput.value);
        });

        headerSearchForm.addEventListener('submit', function (e) {
            e.preventDefault();
            performQuickSearch(searchInput.value);
        });

        document.addEventListener('click', function (e) {
            if (!headerSearchForm.contains(e.target) && !searchResultsBox.contains(e.target)) {
                hideSearchBox();
            }
        });

        // ==================== MODAL XEM CHI TIẾT & CHỌN DỊCH VỤ BÁO GIÁ ====================
        const detailModal = document.getElementById('detailModal');
        const modalTitle = document.getElementById('modalTitle');
        const modalImage = document.getElementById('modalImage');
        const modalBody = document.getElementById('modalBody');
        const modalQuoteBtn = document.getElementById('modalQuoteBtn');

        function openServiceModal(id) {
            const service = servicesData.find(function (s) { return s.id === id; });
            if (!service) return;

            modalTitle.textContent = service.title;
            modalImage.removeAttribute('data-fallback-step');
            modalImage.setAttribute('data-drive-id', service.driveId);
            modalImage.src = 'https://lh3.googleusercontent.com/d/' + service.driveId + '=w1000';
            modalImage.alt = service.title;
            modalImage.onerror = function () {
                handleDriveImageError(modalImage, service.title, '0B3B78', 'FFFFFF');
            };

            modalBody.innerHTML = `
                <p class="font-semibold text-brand-navy">${service.shortDesc}</p>
                <ul class="list-disc pl-5 space-y-1.5">
                    ${service.details.map(function (d) { return '<li>' + d + '</li>'; }).join('')}
                </ul>
            `;

            modalQuoteBtn.classList.remove('hidden');
            modalQuoteBtn.onclick = function () {
                closeDetailModal();
                selectQuoteService(service.title);
            };

            detailModal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function openNewsModal(id) {
            const post = newsData.find(function (p) { return p.id === id; });
            if (!post) return;

            modalTitle.textContent = post.title;
            modalImage.removeAttribute('data-fallback-step');
            modalImage.setAttribute('data-drive-id', post.driveId);
            modalImage.src = 'https://lh3.googleusercontent.com/d/' + post.driveId + '=w1000';
            modalImage.alt = post.title;
            modalImage.onerror = function () {
                handleDriveImageError(modalImage, 'TIN TUC TRUNG VIET', '072752', 'FFFFFF');
            };

            modalBody.innerHTML = `
                <div class="text-xs text-slate-400">Đăng ngày: ${post.date} — CÔNG TY TNHH TRUNG VIỆT LOGISTICS</div>
                ${post.content.map(function (p) { return '<p>' + p + '</p>'; }).join('')}
            `;

            modalQuoteBtn.classList.remove('hidden');
            modalQuoteBtn.onclick = function () {
                closeDetailModal();
                selectQuoteService('Dịch vụ Vận tải Bắc Nam');
            };

            detailModal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeDetailModal() {
            detailModal.classList.add('hidden');
            document.body.style.overflow = '';
        }

        detailModal.addEventListener('click', function (e) {
            if (e.target === detailModal) {
                closeDetailModal();
            }
        });

        document.addEventListener('keydown', function (e) {
            if (e.key === 'Escape' && !detailModal.classList.contains('hidden')) {
                closeDetailModal();
            }
        });

        // Tự động chọn dịch vụ vào form báo giá và cuộn mượt xuống form
        function selectQuoteService(serviceName) {
            const selectEl = document.getElementById('qService');
            if (selectEl) {
                for (let i = 0; i < selectEl.options.length; i++) {
                    if (selectEl.options[i].value === serviceName) {
                        selectEl.selectedIndex = i;
                        break;
                    }
                }
            }
            const quoteSection = document.getElementById('bao-gia');
            if (quoteSection) {
                quoteSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
            setTimeout(function () {
                const nameInput = document.getElementById('qName');
                if (nameInput) nameInput.focus();
            }, 500);
        }

        // ==================== XỬ LÝ FORM YÊU CẦU BÁO GIÁ (KHÔNG DÙNG ALERT) ====================
        const quoteForm = document.getElementById('quoteForm');
        const quoteFeedback = document.getElementById('quoteFeedback');

        quoteForm.addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;
            const route = document.getElementById('qRoute').value.trim();

            if (!name || !phone) {
                quoteFeedback.className = 'p-3 rounded-lg text-[13px] font-medium bg-red-50 border border-red-200 text-red-700';
                quoteFeedback.textContent = 'Vui lòng nhập đầy đủ Họ tên và Số điện thoại để nhân viên liên hệ báo giá.';
                quoteFeedback.classList.remove('hidden');
                return;
            }

            quoteFeedback.className = 'p-3.5 rounded-lg text-[13px] font-medium bg-emerald-50 border border-emerald-200 text-emerald-800';
            quoteFeedback.innerHTML = 'Cảm ơn <strong>' + name.replace(/</g, '&lt;') + '</strong>! Yêu cầu báo giá <strong>' + service + '</strong>' + (route ? ' (tuyến ' + route.replace(/</g, '&lt;') + ')' : '') + ' đã được ghi nhận. Bộ phận điều vận Trung Việt Logistics sẽ gọi lại số <strong>' + phone.replace(/</g, '&lt;') + '</strong> trong vòng 15 phút.';
            quoteFeedback.classList.remove('hidden');

            quoteForm.reset();
        });

        // ==================== KHỞI TẠO KHI TẢI XONG TRANG ====================
        window.addEventListener('load', function () {
            renderServices();
            renderNews();
            startBannerAutoSlide();
            const yearEl = document.getElementById('currentYear');
            if (yearEl) {
                yearEl.textContent = new Date().getFullYear();
            }
        });
    </script>
</body>
</html>
