<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH | hungthinh.com</title>
  <meta name="description" content="CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH - Chuyên thiết kế thi công bảng hiệu quảng cáo, chữ nổi Inox Mica, hộp đèn LED, mặt dựng Alu tại Đà Nẵng. Hotline: 0766.665.139" />

  <!-- Ảnh Thumbnail & Favicon là Logo công ty khi chia sẻ link trang web -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF=w400" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://hungthinh.com/" />
  <meta property="og:title" content="CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH" />
  <meta property="og:description" content="Thiết kế & Thi công bảng hiệu quảng cáo, chữ nổi, hộp đèn, mặt dựng Alu chuyên nghiệp tại Đà Nẵng - Hotline: 0766.665.139" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF=w1200" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF=w1200" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Font: Inter (Chuẩn hiện đại, sắc nét cho Flatsome) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <style>
    /* =====================================================================
       FLATSOME DESIGN TOKENS & GLOBAL LAYOUT (Màu đồng bộ theo thương hiệu)
       ===================================================================== */
    :root {
      --brand-primary: #c62828;     /* Đỏ thương hiệu quảng cáo nổi bật */
      --brand-primary-dark: #9b1c1c;
      --brand-secondary: #0f2c59;   /* Xanh Navy đậm sang trọng */
      --brand-accent: #e09f1f;      /* Vàng ánh kim điểm nhấn */
      --flatsome-sale: #d26e4b;     /* Màu cam-đỏ chuẩn badge giảm giá Flatsome */
      --text-main: #222222;
      --text-muted: #666666;
      --bg-light: #f7f8fa;
      --border-color: #ececec;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden; /* Đảm bảo tuyệt đối không tràn viền, không lệch phải */
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .ht-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .ht-container {
        width: 98%;
        max-width: 98%;
        padding-left: 14px;
        padding-right: 14px;
      }
    }

    /* =====================================================================
       NAVIGATION MENU CHUẨN FLATSOME (1 hàng gọn gàng, không xuống dòng chữ)
       ===================================================================== */
    .ht-nav-link {
      white-space: nowrap; /* Không bao giờ xuống dòng bên trong tên danh mục */
      flex-shrink: 0;
      transition: color 0.2s ease, background-color 0.2s ease;
    }

    /* Dropdown Menu mượt mà trên máy tính */
    .ht-dropdown:hover .ht-dropdown-menu,
    .ht-dropdown:focus-within .ht-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .ht-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* =====================================================================
       BANNER SLIDER TỶ LỆ CHUẨN:
       - Điện thoại: 300 × 250 px (Tỷ lệ 6:5)
       - Máy tính: 1920 × 1000 px (Tỷ lệ 48:25)
       ===================================================================== */
    .ht-banner-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250; /* Tỷ lệ chuẩn 300x250 trên điện thoại */
      overflow: hidden;
      border-radius: 10px;
      background-color: #0b1e3b;
    }

    @media (min-width: 768px) {
      .ht-banner-stage {
        aspect-ratio: 1920 / 1000; /* Tỷ lệ chuẩn 1920x1000 trên máy tính */
        border-radius: 12px;
      }
    }

    .ht-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out;
    }

    .ht-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* =====================================================================
       FLATSOME SECTION TITLE & PRODUCT CARD
       ===================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid var(--border-color);
      margin-bottom: 18px;
      position: relative;
    }

    .flatsome-section-title h2 {
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-secondary);
      padding-bottom: 8px;
      margin-bottom: -2px;
      border-bottom: 2px solid var(--brand-primary);
      letter-spacing: 0.01em;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 17px;
      }
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-card {
      background: #ffffff;
      border: 1px solid #eeeeee;
      border-radius: 8px;
      overflow: hidden;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .flatsome-card:hover {
      box-shadow: 0 8px 22px rgba(15, 44, 89, 0.1);
      border-color: #dcdcdc;
      transform: translateY(-2px);
    }

    .flatsome-card-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      overflow: hidden;
      background-color: #f3f4f6;
    }

    .flatsome-card-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.45s ease;
    }

    .flatsome-card:hover .flatsome-card-img-wrap img {
      transform: scale(1.05);
    }

    /* Badge % giảm giá chuẩn Flatsome ở góc trái bên trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: var(--brand-primary);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      min-width: 40px;
      height: 40px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
      line-height: 1;
    }

    @media (max-width: 640px) {
      .flatsome-sale-badge {
        min-width: 34px;
        height: 34px;
        font-size: 10px;
        top: 6px;
        left: 6px;
      }
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không cắt chữ */
    .flatsome-product-title {
      font-size: 13px;
      line-height: 1.4;
      font-weight: 500;
      color: #222222;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 768px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    /* Thanh cuộn ẩn cho thanh lọc nhanh trên điện thoại */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline/Zalo/Facebook nổi bật */
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(198, 40, 40, 0.55); }
      70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(198, 40, 40, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(198, 40, 40, 0); }
    }
    .pulse-hotline {
      animation: pulseRing 2s infinite;
    }
  </style>
</head>
<body class="bg-white text-[#222222]">

  <!-- =======================================================================
       HEADER CHUẨN FLATSOME (2 HÀNG):
       - Hàng trên: Logo (gọn nhỏ), Thanh tìm kiếm, Giỏ hàng (KHÔNG có nút gọi ngay)
       - Hàng dưới: Danh mục 1 hàng gọn gàng trên máy tính, menu trượt trên di động
       ======================================================================= -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- Hàng trên Header -->
    <div class="border-b border-gray-100">
      <div class="ht-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          type="button"
          id="mobile-menu-open"
          aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-[#0f2c59] hover:bg-gray-50 flex-shrink-0"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo công ty (chỉnh gọn nhỏ lại) -->
        <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 group" title="CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH">
          <img
            src="https://lh3.googleusercontent.com/d/1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF=w400"
            alt="Logo Quảng Cáo Hưng Thịnh"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[140px] sm:max-w-[170px] object-contain rounded"
            onerror="handleDriveError(this, '1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF', 'HUNG THINH')"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[13px] md:text-[14px] font-extrabold text-[#0f2c59] tracking-tight group-hover:text-[#c62828] transition-colors">HƯNG THỊNH</span>
            <span class="text-[10px] text-gray-500 font-medium">Mỹ Thuật &amp; Quảng Cáo</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm / dịch vụ (nằm ở hàng trên) -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
          <div class="relative flex items-center w-full">
            <input
              type="text"
              id="header-search-input"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn, Alu..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-[#c62828] focus:bg-white transition-colors"
              oninput="handleLiveSearch(this.value)"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full bg-[#c62828] hover:bg-[#9b1c1c] text-white flex items-center justify-center transition-colors"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Giỏ hàng chuẩn Flatsome (nằm ở hàng trên, không để nút gọi ngay tránh tràn viền) -->
        <button
          type="button"
          id="open-cart-btn"
          onclick="toggleCartDrawer(true)"
          class="inline-flex items-center gap-2 px-3 py-2 rounded-full border border-gray-200 hover:border-[#c62828] hover:text-[#c62828] text-[#0f2c59] transition-colors flex-shrink-0"
          aria-label="Xem giỏ hàng"
        >
          <span class="hidden md:inline text-xs font-semibold uppercase">Giỏ hàng</span>
          <span class="relative inline-flex items-center justify-center">
            <i class="fa-solid fa-bag-shopping text-base sm:text-lg"></i>
            <span
              id="cart-count-badge"
              class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-[#c62828] text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </span>
        </button>
      </div>
    </div>

    <!-- Hàng dưới Header: Danh mục chính trên máy tính (1 hàng gọn gàng, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-[#0f2c59] text-white w-full" aria-label="Danh mục chính">
      <div class="ht-container">
        <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="ht-nav-link inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              TRANG CHỦ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="ht-nav-link inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Mega Dropdown: DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="relative ht-dropdown">
            <a href="#dich-vu" class="ht-nav-link inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              DỊCH VỤ / LOẠI BẢNG HIỆU
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <!-- Mega Menu 5 cột chuẩn Flatsome -->
            <div class="ht-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full w-[920px] xl:w-[1060px] max-w-[94vw] bg-white text-gray-800 shadow-2xl rounded-b-xl border border-gray-200 p-5 z-50">
              <div class="grid grid-cols-5 gap-4 text-left">
                <div>
                  <a href="#cat-chu-noi" class="block text-xs font-bold uppercase text-[#c62828] pb-1.5 mb-2 border-b border-gray-200 hover:underline">Bảng hiệu chữ nổi</a>
                  <ul class="space-y-1.5 text-[12px] text-gray-600">
                    <li><a href="#cat-chu-noi" class="hover:text-[#c62828] block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-[#c62828] block">Chữ nổi Inox (vàng gương, xước, đồng)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-[#c62828] block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-[#c62828] block">Chữ nổi Alu</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-hop-den" class="block text-xs font-bold uppercase text-[#c62828] pb-1.5 mb-2 border-b border-gray-200 hover:underline">Bảng hiệu hộp đèn</a>
                  <ul class="space-y-1.5 text-[12px] text-gray-600">
                    <li><a href="#cat-hop-den" class="hover:text-[#c62828] block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-[#c62828] block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-[#c62828] block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-[#c62828] block">Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-den-led" class="block text-xs font-bold uppercase text-[#c62828] pb-1.5 mb-2 border-b border-gray-200 hover:underline">Bảng hiệu LED &amp; Điện tử</a>
                  <ul class="space-y-1.5 text-[12px] text-gray-600">
                    <li><a href="#cat-den-led" class="hover:text-[#c62828] block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#cat-den-led" class="hover:text-[#c62828] block">Đèn LED Neon Sign (nghệ thuật)</a></li>
                    <li><a href="#cat-den-led" class="hover:text-[#c62828] block">Màn hình LED quảng cáo</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-mat-dung" class="block text-xs font-bold uppercase text-[#c62828] pb-1.5 mb-2 border-b border-gray-200 hover:underline">Mặt dựng &amp; Nội ngoại thất</a>
                  <ul class="space-y-1.5 text-[12px] text-gray-600">
                    <li><a href="#cat-mat-dung" class="hover:text-[#c62828] block">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-[#c62828] block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-[#c62828] block">Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-nganh-nghe" class="block text-xs font-bold uppercase text-[#c62828] pb-1.5 mb-2 border-b border-gray-200 hover:underline">Dịch vụ theo ngành nghề</a>
                  <ul class="space-y-1.5 text-[12px] text-gray-600">
                    <li><a href="#cat-nganh-nghe" class="hover:text-[#c62828] block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-[#c62828] block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-[#c62828] block">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-[#c62828] block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown: DỰ ÁN ĐÃ LÀM -->
          <li class="relative ht-dropdown">
            <a href="#du-an" class="ht-nav-link inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              DỰ ÁN ĐÃ LÀM
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="ht-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 shadow-xl rounded-b-xl border border-gray-200 py-2 z-50">
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-gray-50 hover:text-[#c62828]">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-gray-50 hover:text-[#c62828]">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-gray-50 hover:text-[#c62828]">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-gray-50 hover:text-[#c62828]">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="ht-nav-link inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              BẢNG GIÁ
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="ht-nav-link inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="ht-nav-link inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:text-[#facc15]">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục rút gọn vuốt ngang trên điện thoại (đẹp, gọn, không tràn viền) -->
    <div class="lg:hidden bg-[#0f2c59] text-white w-full">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2">
        <a href="#trang-chu" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Trang chủ</a>
        <a href="#gioi-thieu" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Giới thiệu</a>
        <a href="#dich-vu" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Dịch vụ</a>
        <a href="#du-an" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Dự án</a>
        <a href="#bang-gia" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Bảng giá</a>
        <a href="#tin-tuc" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Tin tức</a>
        <a href="#lien-he" class="ht-nav-link px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-[#c62828]">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- =======================================================================
       MENU DI ĐỘNG DẠNG SLIDE-OUT CHUẨN FLATSOME
       ======================================================================= -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleMobileDrawer(false)"></div>
  <aside
    id="mobile-drawer"
    class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-[#0f2c59] text-white">
      <span class="font-bold text-sm uppercase tracking-wide">Danh Mục Website</span>
      <button type="button" onclick="toggleMobileDrawer(false)" class="w-8 h-8 rounded-full hover:bg-white/10 flex items-center justify-center" aria-label="Đóng menu">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="toggleMobileDrawer(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0f2c59] hover:bg-gray-100">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="toggleMobileDrawer(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0f2c59] hover:bg-gray-100">GIỚI THIỆU</a>

      <!-- Accordion Dịch Vụ -->
      <div class="border border-gray-100 rounded-lg overflow-hidden">
        <button type="button" onclick="toggleSubMenu('mob-sub-dv')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-[#c62828] bg-gray-50">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <i class="fa-solid fa-chevron-down text-xs"></i>
        </button>
        <div id="mob-sub-dv" class="px-3 py-2 space-y-1.5 text-xs text-gray-700 bg-white">
          <a href="#cat-chu-noi" onclick="toggleMobileDrawer(false)" class="block py-1.5 border-b border-gray-100 font-medium">1. Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" onclick="toggleMobileDrawer(false)" class="block py-1.5 border-b border-gray-100 font-medium">2. Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" onclick="toggleMobileDrawer(false)" class="block py-1.5 border-b border-gray-100 font-medium">3. Bảng hiệu đèn LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" onclick="toggleMobileDrawer(false)" class="block py-1.5 border-b border-gray-100 font-medium">4. Mặt dựng &amp; Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" onclick="toggleMobileDrawer(false)" class="block py-1.5 font-medium">5. Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <a href="#du-an" onclick="toggleMobileDrawer(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0f2c59] hover:bg-gray-100">DỰ ÁN ĐÃ LÀM</a>
      <a href="#bang-gia" onclick="toggleMobileDrawer(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0f2c59] hover:bg-gray-100">BẢNG GIÁ</a>
      <a href="#tin-tuc" onclick="toggleMobileDrawer(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0f2c59] hover:bg-gray-100">TIN TỨC</a>
      <a href="#lien-he" onclick="toggleMobileDrawer(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0f2c59] hover:bg-gray-100">LIÊN HỆ</a>
    </div>
    <div class="p-3 border-t border-gray-200 bg-gray-50 text-xs text-gray-600 space-y-1">
      <div class="font-bold text-[#0f2c59]">QUẢNG CÁO HƯNG THỊNH</div>
      <div><i class="fa-solid fa-phone text-[#c62828] mr-1"></i> 0766.665.139</div>
      <div><i class="fa-solid fa-location-dot text-[#c62828] mr-1"></i> 28 Khánh An 8, Hòa Khánh, Đà Nẵng</div>
    </div>
  </aside>

  <!-- =======================================================================
       MAIN CONTENT (UX BUILDER FLATSOME CLEAN SECTION STRUCTURE)
       ======================================================================= -->
  <main id="trang-chu" class="w-full">

    <!-- =====================================================================
         SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY CHUYÊN NGHIỆP
         - Máy tính: 1920 × 1000 px | Điện thoại: 300 × 250 px
         - Chữ nổi bật, cách xa viền banner, không thiếu chữ trên mọi thiết bị
         ===================================================================== -->
    <section class="pt-3 pb-4 md:pt-4 md:pb-6">
      <div class="ht-container">
        <div
          id="hero-banner-slider"
          class="ht-banner-stage shadow-md"
          ontouchstart="handleBannerTouchStart(event)"
          ontouchend="handleBannerTouchEnd(event)"
        >
          <!-- BANNER 1 -->
          <div class="ht-slide active">
            <!-- Nền ảnh thực tế công trình + phủ gradient tối làm nổi bật chữ -->
            <img
              src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w1600"
              alt="Thi công bảng hiệu quảng cáo mặt dựng Alu Hưng Thịnh"
              class="absolute inset-0 w-full h-full object-cover object-center"
              onerror="handleDriveError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'QUANG CAO HUNG THINH')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#0b1f3f]/92 via-[#0f2c59]/80 to-[#0f2c59]/45"></div>

            <!-- Vùng an toàn chữ cách xa viền banner trên cả điện thoại và máy tính -->
            <div class="relative z-10 h-full w-full flex items-center px-8 py-6 sm:px-12 sm:py-8 md:px-20 md:py-14 lg:px-28">
              <div class="w-full max-w-2xl text-white">
                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-[#facc15] mb-1.5 md:mb-3">
                  CÔNG TY TNHH THIẾT KẾ MỸ THUẬT &amp; QUẢNG CÁO HƯNG THỊNH
                </p>
                <h1 class="text-[17px] leading-[1.28] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold uppercase tracking-tight drop-shadow mb-2 md:mb-4">
                  THIẾT KẾ &amp; THI CÔNG<br />BẢNG HIỆU QUẢNG CÁO TRỌN GÓI
                </h1>
                <p class="text-[11px] leading-[1.45] sm:text-sm md:text-base lg:text-lg text-gray-100 mb-3.5 md:mb-6 max-w-xl">
                  Chuyên ốp mặt dựng Alu, chữ nổi Inox – Mica, hộp đèn LED, biển hiệu công ty &amp; showroom giá xưởng tại Đà Nẵng.
                </p>
                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                  <a
                    href="#bao-gia-form"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-[#c62828] hover:bg-[#a61d1d] text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase shadow-lg transition-colors"
                  >
                    Nhận báo giá ngay
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a
                    href="#dich-vu"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase transition-colors"
                  >
                    Xem sản phẩm
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="ht-slide">
            <!-- Nền ảnh thực tế chữ nổi / Neon Sign + phủ gradient tối sang trọng -->
            <img
              src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
              alt="Gia công chữ nổi Mica Inox LED Neon Sign Hưng Thịnh"
              class="absolute inset-0 w-full h-full object-cover object-center"
              onerror="handleDriveError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'CHU NOI INOX MICA')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#2c0b0e]/92 via-[#0f2c59]/82 to-[#0f2c59]/45"></div>

            <!-- Vùng an toàn chữ cách xa viền banner trên cả điện thoại và máy tính -->
            <div class="relative z-10 h-full w-full flex items-center px-8 py-6 sm:px-12 sm:py-8 md:px-20 md:py-14 lg:px-28">
              <div class="w-full max-w-2xl text-white">
                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-[#facc15] mb-1.5 md:mb-3">
                  XƯỞNG GIA CÔNG CNC – LASER HIỆN ĐẠI TẠI ĐÀ NẴNG
                </p>
                <h2 class="text-[17px] leading-[1.28] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold uppercase tracking-tight drop-shadow mb-2 md:mb-4">
                  CHỮ NỔI INOX – MICA<br />HỘP ĐÈN &amp; LED NEON SIGN
                </h2>
                <p class="text-[11px] leading-[1.45] sm:text-sm md:text-base lg:text-lg text-gray-100 mb-3.5 md:mb-6 max-w-xl">
                  Khảo sát tận nơi, thiết kế phối cảnh 3D sắc nét, bảo hành dài hạn – Cam kết đúng tiến độ &amp; tối ưu chi phí.
                </p>
                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                  <a
                    href="#du-an"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-[#c62828] hover:bg-[#a61d1d] text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase shadow-lg transition-colors"
                  >
                    Xem dự án đã làm
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a
                    href="#bang-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase transition-colors"
                  >
                    Bảng giá tham khảo
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển trái / phải gọn gàng sát mép, không che chữ -->
          <button
            type="button"
            onclick="changeSlide(-1)"
            aria-label="Banner trước"
            class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-[#c62828] text-white flex items-center justify-center transition-colors"
          >
            <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
          </button>
          <button
            type="button"
            onclick="changeSlide(1)"
            aria-label="Banner tiếp theo"
            class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-[#c62828] text-white flex items-center justify-center transition-colors"
          >
            <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
          </button>

          <!-- Chấm tròn điều hướng banner -->
          <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" class="ht-dot w-6 h-1.5 md:w-8 md:h-2 rounded-full bg-white transition-all" aria-label="Slide 1"></button>
            <button type="button" onclick="goToSlide(1)" class="ht-dot w-2.5 h-1.5 md:w-3 md:h-2 rounded-full bg-white/50 transition-all" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         THANH KẾT QUẢ TÌM KIẾM NHANH (Chỉ hiện khi người dùng nhập từ khóa)
         ===================================================================== -->
    <section id="search-results-section" class="hidden py-5 bg-gray-50 border-y border-gray-200">
      <div class="ht-container">
        <div class="flex items-center justify-between mb-4">
          <h2 id="search-results-title" class="text-sm md:text-base font-bold text-[#0f2c59] uppercase">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-[#c62828] hover:underline">
            <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
          </button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-4 gap-3 md:gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 2: DANH MỤC SẢN PHẨM & DỊCH VỤ (CHUẨN FLATSOME UX BUILDER)
         - Chia thành 2 cột trên điện thoại, 4 cột trên máy tính
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không thiếu chữ
         - Giá & giảm giá chuẩn Flatsome, % giảm giá ở góc trái bên trên
         ===================================================================== -->
    <section id="dich-vu" class="py-6 md:py-8">
      <div class="ht-container space-y-9 md:space-y-11">

        <!-- Thanh lối tắt danh mục trang chủ nhỏ gọn -->
        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2 pb-1">
          <a href="#cat-chu-noi" class="px-3 py-1.5 rounded-full bg-gray-100 hover:bg-[#c62828] hover:text-white text-[11px] sm:text-xs font-semibold text-[#0f2c59] transition-colors">Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="px-3 py-1.5 rounded-full bg-gray-100 hover:bg-[#c62828] hover:text-white text-[11px] sm:text-xs font-semibold text-[#0f2c59] transition-colors">Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" class="px-3 py-1.5 rounded-full bg-gray-100 hover:bg-[#c62828] hover:text-white text-[11px] sm:text-xs font-semibold text-[#0f2c59] transition-colors">LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" class="px-3 py-1.5 rounded-full bg-gray-100 hover:bg-[#c62828] hover:text-white text-[11px] sm:text-xs font-semibold text-[#0f2c59] transition-colors">Mặt dựng &amp; Nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="px-3 py-1.5 rounded-full bg-gray-100 hover:bg-[#c62828] hover:text-white text-[11px] sm:text-xs font-semibold text-[#0f2c59] transition-colors">Dịch vụ theo ngành nghề</a>
          <a href="#du-an" class="px-3 py-1.5 rounded-full bg-gray-100 hover:bg-[#c62828] hover:text-white text-[11px] sm:text-xs font-semibold text-[#0f2c59] transition-colors">Dự án đã làm</a>
        </div>

        <!-- 2.1 BẢNG HIỆU CHỮ NỔI -->
        <div id="cat-chu-noi" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Bảng hiệu chữ nổi</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-[#c62828] whitespace-nowrap">
              Tư vấn mẫu <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4"></div>
        </div>

        <!-- 2.2 BẢNG HIỆU HỘP ĐÈN -->
        <div id="cat-hop-den" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Bảng hiệu hộp đèn</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-[#c62828] whitespace-nowrap">
              Tư vấn mẫu <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4"></div>
        </div>

        <!-- 2.3 BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
        <div id="cat-den-led" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Bảng hiệu đèn LED &amp; Điện tử</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-[#c62828] whitespace-nowrap">
              Tư vấn mẫu <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-den-led" class="grid grid-cols-2 md:grid-cols-3 gap-3 md:gap-4"></div>
        </div>

        <!-- 2.4 MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
        <div id="cat-mat-dung" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Mặt dựng &amp; Trang trí nội ngoại thất</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-[#c62828] whitespace-nowrap">
              Tư vấn mẫu <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 gap-3 md:gap-4"></div>
        </div>

        <!-- 2.5 DỊCH VỤ THEO NGÀNH NGHỀ -->
        <div id="cat-nganh-nghe" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Dịch vụ theo ngành nghề</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-[#c62828] whitespace-nowrap">
              Tư vấn mẫu <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4"></div>
        </div>

      </div>
    </section>

    <!-- =====================================================================
         SECTION 3: DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH THỰC TẾ)
         ===================================================================== -->
    <section id="du-an" class="py-8 md:py-10 bg-[#f7f8fa] border-y border-gray-200 scroll-mt-24">
      <div class="ht-container">
        <div class="flatsome-section-title">
          <h2>Dự án đã làm</h2>
          <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-gray-500 hover:text-[#c62828] whitespace-nowrap">
            Đặt lịch khảo sát <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 4: GIỚI THIỆU CÔNG TY (BỐ CỤC 2 CỘT ĐƠN GIẢN DỄ DỰNG UXBUILDER)
         ===================================================================== -->
    <section id="gioi-thieu" class="py-8 md:py-12 scroll-mt-24">
      <div class="ht-container">
        <div class="flatsome-section-title">
          <h2>Giới thiệu về Hưng Thịnh</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3.5">
            <h3 class="text-base sm:text-lg md:text-xl font-extrabold text-[#0f2c59] leading-snug">
              CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH
            </h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
              Hoạt động từ năm 2016 tại Đà Nẵng (MST: <strong>3301592235</strong>), Hưng Thịnh là đơn vị chuyên thiết kế mỹ thuật và thi công bảng hiệu quảng cáo trọn gói uy tín tại khu vực miền Trung. Chúng tôi trực tiếp gia công tại xưởng với máy cắt CNC, Laser fiber, máy uốn chân chữ tự động, giúp sản phẩm đạt độ sắc nét cao và mức giá cạnh tranh nhất.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
              <div class="p-3.5 rounded-lg bg-[#f7f8fa] border border-gray-200">
                <div class="font-bold text-xs sm:text-sm text-[#0f2c59] mb-1">
                  <i class="fa-solid fa-compass-drafting text-[#c62828] mr-1.5"></i>Khảo sát &amp; Thiết kế 3D
                </div>
                <p class="text-xs text-gray-600">Đo đạc thực tế tận nơi, lên phối cảnh bảng hiệu rõ ràng trước khi thi công.</p>
              </div>
              <div class="p-3.5 rounded-lg bg-[#f7f8fa] border border-gray-200">
                <div class="font-bold text-xs sm:text-sm text-[#0f2c59] mb-1">
                  <i class="fa-solid fa-industry text-[#c62828] mr-1.5"></i>Sản xuất trực tiếp tại xưởng
                </div>
                <p class="text-xs text-gray-600">Không qua trung gian, chủ động tiến độ, vật tư chính hãng Alu, Mica, Inox 304.</p>
              </div>
              <div class="p-3.5 rounded-lg bg-[#f7f8fa] border border-gray-200">
                <div class="font-bold text-xs sm:text-sm text-[#0f2c59] mb-1">
                  <i class="fa-solid fa-shield-halved text-[#c62828] mr-1.5"></i>Bảo hành dài hạn
                </div>
                <p class="text-xs text-gray-600">Cam kết bảo hành hệ thống đèn LED, kết cấu mặt dựng từ 12 – 36 tháng.</p>
              </div>
              <div class="p-3.5 rounded-lg bg-[#f7f8fa] border border-gray-200">
                <div class="font-bold text-xs sm:text-sm text-[#0f2c59] mb-1">
                  <i class="fa-solid fa-clock text-[#c62828] mr-1.5"></i>Thi công nhanh đúng hẹn
                </div>
                <p class="text-xs text-gray-600">Đội ngũ kỹ thuật tay nghề cao, đảm bảo an toàn và đúng ngày khai trương.</p>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm bg-gray-100 aspect-[4/3]">
              <img
                src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w1000"
                alt="Công trình thi công Quảng Cáo Hưng Thịnh Đà Nẵng"
                class="w-full h-full object-cover"
                onerror="handleDriveError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'QUANG CAO HUNG THINH')"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 5: BẢNG GIÁ THAM KHẢO (GỌN GÀNG, DỄ XEM TRÊN ĐIỆN THOẠI)
         ===================================================================== -->
    <section id="bang-gia" class="py-8 md:py-10 bg-[#f7f8fa] border-y border-gray-200 scroll-mt-24">
      <div class="ht-container">
        <div class="flatsome-section-title">
          <h2>Bảng giá thi công tham khảo</h2>
          <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-[#c62828] hover:underline whitespace-nowrap">
            Yêu cầu báo giá chi tiết
          </a>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse min-w-[540px]">
              <thead>
                <tr class="bg-[#0f2c59] text-white text-xs sm:text-sm">
                  <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                  <th class="py-3 px-4 font-semibold">Quy cách vật liệu cơ bản</th>
                  <th class="py-3 px-4 font-semibold text-right">Đơn giá tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-gray-100 text-xs sm:text-sm text-gray-700">
                <tr class="hover:bg-gray-50">
                  <td class="py-3 px-4 font-semibold text-[#0f2c59]">Ốp mặt dựng Alu ngoài trời</td>
                  <td class="py-3 px-4">Tấm Alu PVDF 3mm/0.21, khung sắt mạ kẽm 25×25, đi keo silicon</td>
                  <td class="py-3 px-4 text-right font-bold text-[#c62828] whitespace-nowrap">580.000đ – 850.000đ / m²</td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3 px-4 font-semibold text-[#0f2c59]">Chữ nổi Mica / Inox 304</td>
                  <td class="py-3 px-4">Mica Đài Loan 2–3mm hoặc Inox 304 vàng gương/trắng xước, LED Hàn Quốc</td>
                  <td class="py-3 px-4 text-right font-bold text-[#c62828] whitespace-nowrap">1.150.000đ – 3.200.000đ / m²</td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3 px-4 font-semibold text-[#0f2c59]">Hộp đèn Hiflex / Bạt 3M</td>
                  <td class="py-3 px-4">Khung sắt vuông 20–25, bạt xuyên sáng in UV, đèn LED tuýp/module</td>
                  <td class="py-3 px-4 text-right font-bold text-[#c62828] whitespace-nowrap">520.000đ – 1.450.000đ / m²</td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3 px-4 font-semibold text-[#0f2c59]">Hộp đèn Mica hút nổi 40×60cm</td>
                  <td class="py-3 px-4">Khung nhôm định hình, 2 mặt mica hút nổi dán decal in UV, LED sáng đều</td>
                  <td class="py-3 px-4 text-right font-bold text-[#c62828] whitespace-nowrap">850.000đ – 1.250.000đ / bộ</td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3 px-4 font-semibold text-[#0f2c59]">Biển LED ma trận / Neon Sign</td>
                  <td class="py-3 px-4">Module P10/P5 ngoài trời hoặc dây LED Neon Silicon dẻo 12V bền màu</td>
                  <td class="py-3 px-4 text-right font-bold text-[#c62828] whitespace-nowrap">Liên hệ theo kích thước</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-2.5 bg-gray-50 border-t border-gray-100 text-[11px] sm:text-xs text-gray-500">
            * Đơn giá thay đổi theo kích thước thực tế, vị trí lắp đặt và yêu cầu kỹ thuật. Liên hệ <strong>0766.665.139</strong> để nhận báo giá trọn gói tốt nhất.
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 6: DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ (CHUẨN FLATSOME BLOG)
         ===================================================================== -->
    <section id="tin-tuc" class="py-8 md:py-10 scroll-mt-24">
      <div class="ht-container">
        <div class="flatsome-section-title">
          <h2>Tin tức &amp; Kiến thức quảng cáo</h2>
          <span class="text-[11px] sm:text-xs text-gray-500">Kinh nghiệm chọn bảng hiệu</span>
        </div>

        <div id="blog-posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ + GOOGLE MAP + FANPAGE
         ===================================================================== -->
    <section id="bao-gia-form" class="py-8 md:py-12 bg-[#f7f8fa] border-t border-gray-200 scroll-mt-24">
      <div class="ht-container space-y-8">

        <!-- 7.1 Form Yêu Cầu & Báo Giá Trực Tiếp Ngoài Trang Chủ -->
        <div class="bg-white rounded-xl border border-gray-200 shadow-sm p-5 md:p-7">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
            <div class="lg:col-span-5 space-y-3">
              <h2 class="text-lg md:text-xl font-extrabold text-[#0f2c59] uppercase">
                Gửi Yêu Cầu &amp; Nhận Báo Giá Miễn Phí
              </h2>
              <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                Để lại thông tin loại bảng hiệu, kích thước dự kiến hoặc nhu cầu trang trí cửa hàng. Kỹ thuật viên <strong>Quảng Cáo Hưng Thịnh</strong> sẽ liên hệ tư vấn và báo giá nhanh trong vòng 15 phút.
              </p>
              <div class="pt-2 space-y-2 text-xs sm:text-sm text-gray-700">
                <div class="flex items-start gap-2.5">
                  <i class="fa-solid fa-location-dot text-[#c62828] mt-1"></i>
                  <span><strong>Địa chỉ:</strong> 28 đường Khánh An 8, Phường Hòa Khánh, TP Đà Nẵng</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <i class="fa-solid fa-phone-volume text-[#c62828]"></i>
                  <span><strong>Hotline / Zalo:</strong> <a href="tel:0766665139" class="font-bold text-[#c62828] hover:underline">0766.665.139</a></span>
                </div>
                <div class="flex items-center gap-2.5">
                  <i class="fa-solid fa-globe text-[#c62828]"></i>
                  <span><strong>Website:</strong> hungthinh.com</span>
                </div>
              </div>
            </div>

            <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                <input
                  id="q-name"
                  type="text"
                  required
                  placeholder="Nhập họ tên của bạn"
                  class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#c62828]"
                />
              </div>
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                <input
                  id="q-phone"
                  type="tel"
                  required
                  placeholder="Ví dụ: 0766.665.139"
                  class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#c62828]"
                />
              </div>
              <div>
                <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                <select
                  id="q-service"
                  class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-[#c62828]"
                >
                  <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                  <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)</option>
                  <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử (Ma trận / Neon Sign / Màn hình LED)</option>
                  <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC / Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất (CNC / Tranh 3D)</option>
                  <option value="Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)">Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)</option>
                </select>
              </div>
              <div>
                <label for="q-size" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                <input
                  id="q-size"
                  type="text"
                  placeholder="VD: Ngang 4m x Cao 1.2m"
                  class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#c62828]"
                />
              </div>
              <div class="sm:col-span-2">
                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea
                  id="q-note"
                  rows="3"
                  placeholder="Mô tả địa điểm lắp đặt, màu sắc mong muốn hoặc thời gian cần hoàn thiện..."
                  class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#c62828]"
                ></textarea>
              </div>
              <div class="sm:col-span-2 flex flex-wrap items-center justify-between gap-3 pt-1">
                <span class="text-[11px] text-gray-500">Thông tin của quý khách được bảo mật tuyệt đối.</span>
                <button
                  type="submit"
                  class="px-6 py-2.5 rounded-lg bg-[#c62828] hover:bg-[#9b1c1c] text-white text-xs sm:text-sm font-bold uppercase shadow transition-colors"
                >
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                </button>
              </div>
            </form>
          </div>
        </div>

        <!-- 7.2 Bản đồ Google Map & Fanpage Facebook hiển thị ngay ngoài trang chủ -->
        <div id="lien-he" class="grid grid-cols-1 lg:grid-cols-12 gap-6 scroll-mt-24">

          <!-- Cột Trái: Google Map trực quan địa chỉ 28 đường Khánh An 8, Phường Hòa Khánh, TP Đà Nẵng -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between bg-white">
              <h3 class="text-sm font-bold uppercase text-[#0f2c59] flex items-center gap-2">
                <i class="fa-solid fa-map-location-dot text-[#c62828]"></i>
                Bản đồ chỉ đường Google Maps
              </h3>
              <a
                href="https://www.google.com/maps/search/?api=1&query=28+%C4%91%C6%B0%E1%BB%9Dng+Kh%C3%A1nh+An+8,+Ph%C6%B0%E1%BB%9Dng+H%C3%B2a+Kh%C3%A1nh,+TP+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#c62828] hover:underline whitespace-nowrap"
              >
                Mở bản đồ lớn <i class="fa-solid fa-arrow-up-right-from-square ml-0.5 text-[10px]"></i>
              </a>
            </div>
            <div class="w-full h-[310px] sm:h-[340px] bg-gray-100">
              <iframe
                title="Bản đồ Công ty TNHH Thiết Kế Mỹ Thuật và Quảng Cáo Hưng Thịnh"
                src="https://maps.google.com/maps?q=28%20%C4%91%C6%B0%E1%BB%9Dng%20Kh%C3%A1nh%20An%208,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
            <div class="px-4 py-2.5 bg-gray-50 text-xs text-gray-600 border-t border-gray-100">
              <strong>Trụ sở &amp; Xưởng:</strong> 28 đường Khánh An 8, Phường Hòa Khánh, TP Đà Nẵng
            </div>
          </div>

          <!-- Cột Phải: Fanpage Facebook hiển thị ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
              <h3 class="text-sm font-bold uppercase text-[#0f2c59] flex items-center gap-2">
                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                Fanpage Facebook chính thức
              </h3>
              <span class="text-[11px] text-gray-500">Cập nhật công trình</span>
            </div>

            <!-- Khung Fanpage chuẩn giao diện Facebook Page Plugin (luôn hiển thị sắc nét không bị chặn) -->
            <div class="p-4 flex-1 flex flex-col justify-between bg-[#f0f2f5]/60">
              <div class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm">
                <!-- Ảnh bìa Fanpage -->
                <div class="relative h-32 bg-[#0f2c59]">
                  <img
                    src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w800"
                    alt="Ảnh bìa Fanpage Quảng Cáo Hưng Thịnh"
                    class="w-full h-full object-cover opacity-80"
                    onerror="handleDriveError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'FANPAGE HUNG THINH')"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>

                  <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-2.5">
                    <div class="w-14 h-14 rounded-lg bg-white p-1 shadow-md border border-gray-200 flex-shrink-0 flex items-center justify-center">
                      <img
                        src="https://lh3.googleusercontent.com/d/1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF=w300"
                        alt="Avatar Fanpage Hưng Thịnh"
                        class="max-w-full max-h-full object-contain"
                        onerror="handleDriveError(this, '1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF', 'HT')"
                      />
                    </div>
                    <div class="text-white min-w-0">
                      <div class="text-sm font-bold leading-tight truncate">Quảng Cáo Hưng Thịnh - Đà Nẵng</div>
                      <div class="text-[11px] text-gray-200">Thiết kế Mỹ thuật &amp; Bảng hiệu Quảng cáo</div>
                    </div>
                  </div>
                </div>

                <!-- Thanh nút Thích trang & Nhắn tin -->
                <div class="px-3 py-2.5 bg-gray-50 border-b border-gray-200 flex items-center justify-between gap-2">
                  <a
                    href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Thi%E1%BA%BFt%20k%E1%BA%BF%20M%E1%BB%B9%20thu%E1%BA%ADt%20v%C3%A0%20Qu%E1%BA%A3ng%20c%C3%A1o%20H%C6%B0ng%20Th%E1%BB%8Bnh"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded bg-[#1877F2] hover:bg-[#1465d1] text-white text-xs font-semibold transition-colors"
                  >
                    <i class="fa-solid fa-thumbs-up text-[11px]"></i> Theo dõi Trang
                  </a>
                  <a
                    href="https://zalo.me/0766665139"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded bg-white hover:bg-gray-100 border border-gray-300 text-gray-700 text-xs font-semibold transition-colors"
                  >
                    <i class="fa-brands fa-facebook-messenger text-[#1877F2]"></i> Nhắn tin tư vấn
                  </a>
                </div>

                <!-- Bài đăng nổi bật gần đây trên Fanpage -->
                <div class="p-3 space-y-2.5 text-xs text-gray-700">
                  <p class="leading-relaxed">
                    <strong>Quảng Cáo Hưng Thịnh</strong> vừa bàn giao hạng mục bảng hiệu mặt dựng Alu &amp; chữ nổi Mica LED sáng chân tại Hòa Khánh, Đà Nẵng. Cảm ơn Quý khách hàng đã tin tưởng!
                  </p>
                  <div class="grid grid-cols-3 gap-1.5">
                    <img
                      src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w300"
                      alt="Công trình 1"
                      class="w-full aspect-square object-cover rounded"
                      onerror="handleDriveError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'DU AN 1')"
                    />
                    <img
                      src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6=w300"
                      alt="Công trình 2"
                      class="w-full aspect-square object-cover rounded"
                      onerror="handleDriveError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'DU AN 2')"
                    />
                    <img
                      src="https://lh3.googleusercontent.com/d/1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e=w300"
                      alt="Công trình 3"
                      class="w-full aspect-square object-cover rounded"
                      onerror="handleDriveError(this, '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e', 'DU AN 3')"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- =======================================================================
       FOOTER CHUẨN FLATSOME (4 CỘT GỌN GÀNG, CHUYÊN NGHIỆP)
       ======================================================================= -->
  <footer class="bg-[#0b1f3f] text-gray-300 pt-10 pb-20 lg:pb-8">
    <div class="ht-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="inline-flex items-center gap-2.5 bg-white px-3 py-1.5 rounded-lg">
            <img
              src="https://lh3.googleusercontent.com/d/1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF=w300"
              alt="Logo Hưng Thịnh Footer"
              class="h-8 w-auto object-contain"
              onerror="handleDriveError(this, '1rGxQ6QAkcHrVUboOeoowMHbe-0QaC1aF', 'HUNG THINH')"
            />
            <span class="text-xs font-extrabold text-[#0f2c59]">HƯNG THỊNH</span>
          </div>
          <h4 class="text-xs font-bold text-white uppercase leading-relaxed">
            CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH
          </h4>
          <ul class="space-y-1.5 text-xs">
            <li><i class="fa-solid fa-location-dot text-[#facc15] w-4"></i> 28 đường Khánh An 8, Phường Hòa Khánh, TP Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-[#facc15] w-4"></i> Hotline / Zalo: <a href="tel:0766665139" class="text-white font-semibold hover:text-[#facc15]">0766.665.139</a></li>
            <li><i class="fa-solid fa-globe text-[#facc15] w-4"></i> Website: <span class="text-white">hungthinh.com</span></li>
            <li><i class="fa-solid fa-file-invoice text-[#facc15] w-4"></i> MST: 3301592235</li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wide pb-2 mb-3 border-b border-white/15">Dịch vụ bảng hiệu</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-chu-noi" class="hover:text-[#facc15] transition-colors">Bảng hiệu chữ nổi Mica, Inox, Alu, Tôn</a></li>
            <li><a href="#cat-hop-den" class="hover:text-[#facc15] transition-colors">Hộp đèn Hiflex, Mica hút nổi, LED vẫy</a></li>
            <li><a href="#cat-den-led" class="hover:text-[#facc15] transition-colors">Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-[#facc15] transition-colors">Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-[#facc15] transition-colors">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wide pb-2 mb-3 border-b border-white/15">Liên kết nhanh</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-[#facc15] transition-colors">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-[#facc15] transition-colors">Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-[#facc15] transition-colors">Bảng giá thi công tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-[#facc15] transition-colors">Tin tức &amp; Tư vấn bảng hiệu</a></li>
            <li><a href="#bao-gia-form" class="hover:text-[#facc15] transition-colors">Gửi yêu cầu báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Giờ làm việc & Cam kết -->
        <div>
          <h4 class="text-xs font-bold text-white uppercase tracking-wide pb-2 mb-3 border-b border-white/15">Thời gian làm việc</h4>
          <ul class="space-y-2 text-xs mb-4">
            <li>Thứ 2 – Thứ 7: 07:30 – 17:30</li>
            <li>Hỗ trợ tư vấn Zalo/Hotline: 24/7</li>
            <li>Khảo sát tận nơi khu vực TP. Đà Nẵng &amp; lân cận</li>
          </ul>
          <div class="flex items-center gap-2">
            <a href="https://zalo.me/0766665139" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded bg-[#0068FF] hover:opacity-90 text-white text-xs font-bold">Zalo</a>
            <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Thi%E1%BA%BFt%20k%E1%BA%BF%20M%E1%BB%B9%20thu%E1%BA%ADt%20v%C3%A0%20Qu%E1%BA%A3ng%20c%C3%A1o%20H%C6%B0ng%20Th%E1%BB%8Bnh" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded bg-[#1877F2] hover:opacity-90 text-white text-xs font-bold">Facebook</a>
            <a href="tel:0766665139" class="px-3 py-1.5 rounded bg-[#c62828] hover:opacity-90 text-white text-xs font-bold">Gọi ngay</a>
          </div>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
        <div>© 2026 CÔNG TY TNHH THIẾT KẾ MỸ THUẬT VÀ QUẢNG CÁO HƯNG THỊNH (hungthinh.com).</div>
        <div>28 đường Khánh An 8, Phường Hòa Khánh, TP Đà Nẵng.</div>
      </div>
    </div>
  </footer>

  <!-- =======================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       - Máy tính: Nổi gọn bên góc phải dưới
       - Điện thoại: Thanh liên hệ cố định dưới đáy màn hình, dễ bấm, không tràn viền
       ======================================================================= -->
  <!-- Phiên bản Máy tính (lg trở lên) -->
  <div class="hidden lg:flex fixed right-4 bottom-6 z-40 flex-col gap-2.5 items-end">
    <a
      href="https://zalo.me/0766665139"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055d4] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
      title="Chat Zalo 0766.665.139"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center">Zalo</span>
      <span class="text-xs font-bold">Chat Zalo</span>
    </a>
    <a
      href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Thi%E1%BA%BFt%20k%E1%BA%BF%20M%E1%BB%B9%20thu%E1%BA%ADt%20v%C3%A0%20Qu%E1%BA%A3ng%20c%C3%A1o%20H%C6%B0ng%20Th%E1%BB%8Bnh"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center gap-2 bg-[#1877F2] hover:bg-[#1262cb] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
      title="Fanpage Facebook Hưng Thịnh"
    >
      <i class="fa-brands fa-facebook-f w-6 h-6 rounded-full bg-white text-[#1877F2] text-xs flex items-center justify-center"></i>
      <span class="text-xs font-bold">Facebook</span>
    </a>
    <a
      href="tel:0766665139"
      class="pulse-hotline flex items-center gap-2 bg-[#c62828] hover:bg-[#9b1c1c] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
      title="Gọi Hotline 0766.665.139"
    >
      <i class="fa-solid fa-phone w-6 h-6 rounded-full bg-white text-[#c62828] text-xs flex items-center justify-center"></i>
      <span class="text-xs font-bold">0766.665.139</span>
    </a>
  </div>

  <!-- Phiên bản Điện thoại & Tablet (Cố định gọn ở cạnh dưới, 3 nút bằng nhau, không che nội dung) -->
  <div class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-2 grid grid-cols-3 gap-2">
    <a
      href="https://zalo.me/0766665139"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold shadow-sm"
    >
      <span class="px-1 py-0.5 rounded bg-white text-[#0068FF] text-[9px] font-extrabold leading-none">Zalo</span>
      <span>Zalo</span>
    </a>
    <a
      href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Thi%E1%BA%BFt%20k%E1%BA%BF%20M%E1%BB%B9%20thu%E1%BA%ADt%20v%C3%A0%20Qu%E1%BA%A3ng%20c%C3%A1o%20H%C6%B0ng%20Th%E1%BB%8Bnh"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#1877F2] text-white text-xs font-bold shadow-sm"
    >
      <i class="fa-brands fa-facebook-f text-xs"></i>
      <span>Facebook</span>
    </a>
    <a
      href="tel:0766665139"
      class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#c62828] text-white text-xs font-bold shadow-sm"
    >
      <i class="fa-solid fa-phone text-xs"></i>
      <span>Hotline</span>
    </a>
  </div>

  <!-- =======================================================================
       GIỎ HÀNG SLIDE-OUT CHUẨN FLATSOME
       ======================================================================= -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
  <aside
    id="cart-drawer"
    class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200 bg-[#0f2c59] text-white">
      <h3 class="font-bold text-sm uppercase tracking-wide">Giỏ hàng dự toán</h3>
      <button type="button" onclick="toggleCartDrawer(false)" class="w-8 h-8 rounded-full hover:bg-white/10 flex items-center justify-center" aria-label="Đóng giỏ hàng">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Sản phẩm trong giỏ sẽ được render tự động -->
    </div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-600">Tạm tính:</span>
        <span id="cart-total-price" class="text-base font-extrabold text-[#c62828]">0₫</span>
      </div>
      <button
        type="button"
        onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-lg bg-[#c62828] hover:bg-[#9b1c1c] text-white text-xs sm:text-sm font-bold uppercase transition-colors"
      >
        Gửi đơn yêu cầu báo giá
      </button>
    </div>
  </aside>

  <!-- =======================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT
       ======================================================================= -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60" onclick="closeDetailModal(event)">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 sticky top-0 bg-white z-10">
        <h3 id="modal-header-title" class="text-sm font-bold uppercase text-[#0f2c59] pr-4">Chi tiết sản phẩm</h3>
        <button type="button" onclick="closeDetailModal()" class="w-8 h-8 rounded-full hover:bg-gray-100 flex items-center justify-center text-gray-500" aria-label="Đóng">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <div id="modal-body-content" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- Thông báo Toast (Thay thế hoàn toàn alert/confirm) -->
  <div
    id="toast-box"
    class="fixed top-20 right-4 z-[60] max-w-[90vw] sm:max-w-sm bg-[#0f2c59] text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-[#facc15] transform translate-x-[120%] transition-transform duration-300"
  >
    <span id="toast-message"></span>
  </div>

  <!-- =======================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM CHUẨN GOOGLE DRIVE, BANNER 3S, GIỎ HÀNG
       ======================================================================= -->
  <script>
    /**
     * Hàm xử lý lỗi ảnh Google Drive với chuỗi dự phòng tự động:
     * 1. Mặc định dùng lh3.googleusercontent.com/d/{id}=w800
     * 2. Dự phòng 1: drive.google.com/thumbnail?id={id}&sz=w800
     * 3. Dự phòng 2: placeholder gọn đẹp
     */
    function handleDriveError(imgEl, driveId, labelText) {
      const stage = parseInt(imgEl.getAttribute('data-fallback-stage') || '0', 10);
      if (stage === 0) {
        imgEl.setAttribute('data-fallback-stage', '1');
        imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w800';
      } else if (stage === 1) {
        imgEl.setAttribute('data-fallback-stage', '2');
        const safeLabel = encodeURIComponent(labelText || 'QUANG CAO HUNG THINH');
        imgEl.src = 'https://placehold.co/600x600/f3f4f6/0f2c59?text=' + safeLabel;
      }
    }

    function getDriveImg(driveId, width) {
      return 'https://lh3.googleusercontent.com/d/' + driveId + '=w' + (width || 800);
    }

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + '₫';
    }

    // =========================================================================
    // DỮ LIỆU ĐẦY ĐỦ 18 SẢN PHẨM DỊCH VỤ & 4 DỰ ÁN ĐÃ LÀM (ĐÚNG TÊN & ẢNH DRIVE)
    // =========================================================================
    const PRODUCTS_DATA = [
      // 1. Bảng hiệu chữ nổi
      {
        id: 'cn-1',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 2200000,
        price: 1850000,
        unit: '/ m²',
        desc: 'Chữ nổi mặt mica vàng Đài Loan cao cấp kết hợp viền inox 304 vàng gương uốn nổi sắc nét, tùy chọn gắn LED Hàn Quốc hắt sáng mặt nổi bật cả ngày lẫn đêm.'
      },
      {
        id: 'cn-2',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3600000,
        price: 2950000,
        unit: '/ m²',
        desc: 'Gia công cắt laser fiber chuẩn xác trên chất liệu Inox 304 vàng đồng chống gỉ tuyệt đối, sang trọng, bền đẹp vượt thời gian cho công ty, khách sạn, showroom.'
      },
      {
        id: 'cn-3',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 1750000,
        price: 1450000,
        unit: '/ m²',
        desc: 'Chữ nổi tôn kẽm dày 1.0 – 1.2mm hàn chắc chắn, phủ sơn tĩnh điện chuẩn màu nhận diện thương hiệu. Lý tưởng cho bộ chữ khổ lớn trên nóc tòa nhà, nhà xưởng.'
      },
      {
        id: 'cn-4',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1400000,
        price: 1150000,
        unit: '/ m²',
        desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, bền thời tiết, đa dạng màu sắc (gương vàng, bạc, đỏ, xanh), tối ưu chi phí cho cửa hàng và văn phòng.'
      },

      // 2. Bảng hiệu hộp đèn
      {
        id: 'hd-1',
        group: 'hop-den',
        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 750000,
        price: 620000,
        unit: '/ m²',
        desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex xuyên sáng in kỹ thuật số sắc nét (hoặc nâng cấp bạt 3M in UV cao cấp), chiếu sáng LED tiết kiệm điện.'
      },
      {
        id: 'hd-2',
        group: 'hop-den',
        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1250000,
        price: 980000,
        unit: '/ bộ',
        desc: 'Hộp đèn hút nổi mica 2 mặt kích thước 40cm × 60cm, khung nhôm định hình sơn tĩnh điện chống nước, in UV trực tiếp hoặc dán decal sắc nét, ánh sáng đều đẹp.'
      },
      {
        id: 'hd-3',
        group: 'hop-den',
        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1650000,
        price: 1350000,
        unit: '/ bộ',
        desc: 'Tranh điện hộp đèn siêu mỏng nắp hít/nắp bật dễ dàng thay đổi hình ảnh menu, poster quảng cáo. Độ dày chỉ 1.5 – 2.5cm, sang trọng cho quán trà sữa, spa, thang máy.'
      },
      {
        id: 'hd-4',
        group: 'hop-den',
        subCategory: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1950000,
        price: 1590000,
        unit: '/ bộ',
        desc: 'Biển LED vẫy 2 mặt chạy hiệu ứng nhấp nháy thu hút khách đi đường từ xa, bóng LED ruồi siêu sáng chống nước IP65, tiết kiệm điện năng.'
      },

      // 3. Bảng hiệu đèn LED & Điện tử
      {
        id: 'led-1',
        group: 'den-led',
        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 4800000,
        price: 3950000,
        unit: '/ m²',
        desc: 'Bảng LED ma trận P10/P5 một màu hoặc full color hiển thị chữ chạy, khuyến mãi sinh động. Dễ dàng thay đổi nội dung trực tiếp qua Wifi trên điện thoại.'
      },
      {
        id: 'led-2',
        group: 'den-led',
        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1800000,
        price: 1450000,
        unit: '/ bộ',
        desc: 'Uốn chữ & logo nghệ thuật bằng dây LED Neon Silicon dẻo 12V an toàn, không tỏa nhiệt, nền mica trong cắt CNC tinh tế. Cực kỳ ấn tượng cho quán cafe, bar, studio.'
      },
      {
        id: 'led-3',
        group: 'den-led',
        subCategory: 'Màn hình LED quảng cáo',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 14500000,
        price: 12500000,
        unit: '/ m²',
        desc: 'Lắp đặt màn hình LED quảng cáo trong nhà và ngoài trời (P2.5, P3, P4, P5) độ sáng cao, trình chiếu video sắc nét phục vụ showroom, hội trường và mặt tiền lớn.'
      },

      // 4. Mặt dựng & Trang trí nội ngoại thất
      {
        id: 'md-1',
        group: 'mat-dung',
        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
        name: 'Thi công tấm Alu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 780000,
        price: 650000,
        unit: '/ m²',
        desc: 'Thi công ốp mặt dựng tấm hợp kim nhôm Alu Alcorest/Trieuchen trên hệ khung sắt hộp mạ kẽm gia cố vững chắc, chống thấm, tạo diện mạo hiện đại cho mặt tiền.'
      },
      {
        id: 'md-2',
        group: 'mat-dung',
        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1350000,
        price: 1090000,
        unit: '/ m²',
        desc: 'Cắt khắc hoa văn vách ngăn CNC trên gỗ MDF, nhựa PVC Pima, tấm Alu sắc sảo theo yêu cầu trang trí spa, nhà hàng, phòng khách và văn phòng.'
      },
      {
        id: 'md-3',
        group: 'mat-dung',
        subCategory: 'Tranh dán tường, decal kính văn phòng',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 380000,
        price: 290000,
        unit: '/ m²',
        desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ cắt logo kính văn phòng sắc nét, chống ẩm mốc, bền màu trên 5 năm.'
      },

      // 5. Dịch vụ theo ngành nghề
      {
        id: 'nn-1',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 9500000,
        price: 7900000,
        unit: '/ gói',
        desc: 'Thiết kế & thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện sang trọng với mặt dựng Alu/lam sóng kết hợp chữ nổi Inox vàng gương hắt LED ấm tinh tế.'
      },
      {
        id: 'nn-2',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 6800000,
        price: 5600000,
        unit: '/ gói',
        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại hoặc cổ điển kết hợp chữ nổi sáng đèn, hộp đèn vẫy tròn và đèn Neon trang trí.'
      },
      {
        id: 'nn-3',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 8200000,
        price: 6900000,
        unit: '/ gói',
        desc: 'Trọn gói bảng hiệu mặt tiền Shop thời trang, Showroom nổi bật thương hiệu, bố cục tinh gọn, thu hút ánh nhìn ngay từ xa.'
      },
      {
        id: 'nn-4',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 1200000,
        price: 950000,
        unit: '/ bộ',
        desc: 'Làm bảng tên công ty Mica, Inox ăn mòn, bảng phòng ban, backdrop lễ tân và biển quảng cáo nhà xưởng chuẩn nhận diện chuyên nghiệp.'
      },

      // 6. DỰ ÁN ĐÃ LÀM (4 công trình thực tế)
      {
        id: 'da-1',
        group: 'du-an',
        subCategory: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        oldPrice: 12500000,
        price: 10800000,
        unit: '/ công trình',
        desc: 'Dự án thi công trọn gói bảng hiệu mặt tiền, ốp mặt dựng Alu và bộ chữ nổi sáng đèn cho Quán sữa chua cô Tây tại Đà Nẵng.'
      },
      {
        id: 'da-2',
        group: 'du-an',
        subCategory: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        oldPrice: 8900000,
        price: 7500000,
        unit: '/ công trình',
        desc: 'Hạng mục hộp đèn quảng cáo và hệ thống biển LED nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc, sắc nét chuẩn màu thương hiệu.'
      },
      {
        id: 'da-3',
        group: 'du-an',
        subCategory: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        oldPrice: 9800000,
        price: 8200000,
        unit: '/ công trình',
        desc: 'Thiết kế và lắp đặt Backdrop quầy lễ tân văn phòng sang trọng với vách nền trang trí hiện đại cùng logo chữ nổi phát sáng đẳng cấp.'
      },
      {
        id: 'da-4',
        group: 'du-an',
        subCategory: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        oldPrice: 5400000,
        price: 4500000,
        unit: '/ công trình',
        desc: 'Gia công hoàn thiện bộ chữ nổi nghệ thuật kết hợp ánh sáng LED trang trí không gian kinh doanh ấn tượng, độ hoàn thiện tinh xảo.'
      }
    ];

    // =========================================================================
    // DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
    // =========================================================================
    const BLOG_POSTS = [
      {
        id: 'post-1',
        title: 'Nên chọn chữ nổi Inox 304 hay chữ nổi Mica khi làm bảng hiệu ngoài trời?',
        date: '18/12/2026',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        excerpt: 'So sánh chi tiết độ bền, tính thẩm mỹ và chi phí giữa chữ nổi Inox 304 và Mica Đài Loan giúp chủ shop chọn đúng chất liệu.',
        content: 'Khi thi công bảng hiệu tại khu vực có khí hậu nắng gió như Đà Nẵng, chữ nổi Inox 304 có ưu thế vượt trội về khả năng chống oxy hóa và vẻ đẹp sang trọng. Trong khi đó, chữ nổi Mica có ưu điểm đa dạng màu sắc, xuyên sáng tốt vào ban đêm và chi phí tối ưu hơn. Giải pháp được ưa chuộng nhất hiện nay là kết hợp mặt Mica kết hợp viền Inox 304 vàng gương để đạt cả độ bền lẫn khả năng chiếu sáng nổi bật.'
      },
      {
        id: 'post-2',
        title: 'Kinh nghiệm ốp mặt dựng Alu mặt tiền bền đẹp trên 10 năm',
        date: '12/12/2026',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Những lưu ý quan trọng về độ dày nhôm PVDF ngoài trời, kết cấu khung sắt mạ kẽm và kỹ thuật đi keo silicon chống thấm.',
        content: 'Để mặt dựng Alu không bị bong tróc hay phai màu sau vài mùa mưa bão miền Trung, chủ đầu tư nên lựa chọn tấm Alu ngoài trời lớp phủ PVDF có độ dày nhôm tối thiểu 0.21mm. Hệ khung sắt hộp mạ kẽm cần được hàn chắc chắn, xử lý sơn chống gỉ mối hàn và phay gấp cạnh chuẩn kỹ thuật.'
      },
      {
        id: 'post-3',
        title: 'Top 4 mẫu hộp đèn hút nổi & LED vẫy giúp quán Cafe tăng gấp đôi khách vãng lai',
        date: '05/12/2026',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        excerpt: 'Cách bố trí hộp đèn mica hút nổi vuông góc tầm nhìn người đi đường để tạo điểm nhấn thu hút ngay từ khoảng cách 50m.',
        content: 'Hộp đèn mica hút nổi kích thước 40x60cm hoặc tròn đường kính 60cm treo vuông góc với mặt tiền là công cụ dẫn hướng khách hàng cực kỳ hiệu quả vào buổi tối. Kết hợp cùng hệ thống đèn LED siêu sáng tiết kiệm điện giúp quán Cafe, Trà sữa hay Spa luôn nổi bật trên tuyến phố đông đúc.'
      },
      {
        id: 'post-4',
        title: 'Xu hướng thiết kế Backdrop quầy lễ tân văn phòng hiện đại năm 2026',
        date: '26/11/2026',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        excerpt: 'Biến khu vực lễ tân thành điểm nhấn thương hiệu chuyên nghiệp với vách lam sóng, CNC và logo chữ nổi hắt LED chân.',
        content: 'Backdrop quầy lễ tân là bộ mặt đầu tiên đón tiếp đối tác và khách hàng. Xu hướng thiết kế hiện đại ưu tiên sự tinh giản, sử dụng nền vách giả đá hoặc lam sóng gỗ kết hợp logo chữ nổi Inox/Mica phát sáng nhẹ nhàng, tạo cảm giác tin cậy và đẳng cấp cho doanh nghiệp.'
      }
    ];

    // =========================================================================
    // RENDER CARD SẢN PHẨM CHUẨN FLATSOME
    // =========================================================================
    function createFlatsomeCardHTML(item) {
      const discountPercent = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
      return `
        <article class="flatsome-card group">
          <div class="flatsome-card-img-wrap cursor-pointer" onclick="openProductModal('${item.id}')">
            <span class="flatsome-sale-badge">-${discountPercent}%</span>
            <img
              src="${getDriveImg(item.driveId, 700)}"
              alt="${item.name}"
              loading="lazy"
              onerror="handleDriveError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <div class="text-[10px] uppercase tracking-wide text-gray-400 font-medium mb-0.5 leading-snug">
                ${item.subCategory}
              </div>
              <h3
                class="flatsome-product-title hover:text-[#c62828] cursor-pointer transition-colors mb-1.5"
                onclick="openProductModal('${item.id}')"
              >
                ${item.name}
              </h3>
            </div>
            <div class="pt-1.5 border-t border-gray-100 mt-auto">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                <span class="text-[11px] sm:text-[12px] text-gray-400 line-through font-normal">${formatVND(item.oldPrice)}</span>
                <span class="text-[13px] sm:text-[14px] font-bold text-[#111111]">${formatVND(item.price)}</span>
              </div>
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded bg-[#0f2c59] hover:bg-[#c62828] text-white text-[11px] font-semibold transition-colors text-center"
                >
                  + Thêm giỏ
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${item.id}')"
                  class="py-1.5 px-2.5 rounded border border-gray-200 hover:border-[#0f2c59] text-gray-600 hover:text-[#0f2c59] text-[11px] font-medium transition-colors"
                  title="Xem chi tiết"
                >
                  Xem
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderAllCategories() {
      const mapping = {
        'chu-noi': 'grid-chu-noi',
        'hop-den': 'grid-hop-den',
        'den-led': 'grid-den-led',
        'mat-dung': 'grid-mat-dung',
        'nganh-nghe': 'grid-nganh-nghe',
        'du-an': 'grid-du-an'
      };

      Object.keys(mapping).forEach(function (groupKey) {
        const container = document.getElementById(mapping[groupKey]);
        if (!container) return;
        const items = PRODUCTS_DATA.filter(function (p) { return p.group === groupKey; });
        container.innerHTML = items.map(createFlatsomeCardHTML).join('');
      });
    }

    function renderBlogPosts() {
      const container = document.getElementById('blog-posts-grid');
      if (!container) return;
      container.innerHTML = BLOG_POSTS.map(function (post) {
        return `
          <article class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md transition-shadow flex flex-col cursor-pointer" onclick="openBlogModal('${post.id}')">
            <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
              <img
                src="${getDriveImg(post.driveId, 600)}"
                alt="${post.title}"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                onerror="handleDriveError(this, '${post.driveId}', 'TIN TUC HUNG THINH')"
              />
            </div>
            <div class="p-3.5 flex flex-col flex-1">
              <div class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
              <h3 class="text-[13.5px] font-bold text-[#0f2c59] hover:text-[#c62828] leading-snug mb-1.5 transition-colors">
                ${post.title}
              </h3>
              <p class="text-xs text-gray-600 leading-relaxed flex-1 mb-2.5">
                ${post.excerpt}
              </p>
              <span class="text-xs font-semibold text-[#c62828] inline-flex items-center gap-1">
                Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
              </span>
            </div>
          </article>
        `;
      }).join('');
    }

    // =========================================================================
    // BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG ĐIỆN THOẠI
    // =========================================================================
    let currentSlideIdx = 0;
    let bannerTimer = null;
    let touchStartX = 0;

    function updateBannerDisplay() {
      const slides = document.querySelectorAll('#hero-banner-slider .ht-slide');
      const dots = document.querySelectorAll('#hero-banner-slider .ht-dot');
      slides.forEach(function (slide, idx) {
        slide.classList.toggle('active', idx === currentSlideIdx);
      });
      dots.forEach(function (dot, idx) {
        if (idx === currentSlideIdx) {
          dot.classList.add('bg-white', 'w-6', 'md:w-8');
          dot.classList.remove('bg-white/50', 'w-2.5', 'md:w-3');
        } else {
          dot.classList.remove('bg-white', 'w-6', 'md:w-8');
          dot.classList.add('bg-white/50', 'w-2.5', 'md:w-3');
        }
      });
    }

    function changeSlide(step) {
      const slides = document.querySelectorAll('#hero-banner-slider .ht-slide');
      currentSlideIdx = (currentSlideIdx + step + slides.length) % slides.length;
      updateBannerDisplay();
      resetBannerAutoSlide();
    }

    function goToSlide(idx) {
      currentSlideIdx = idx;
      updateBannerDisplay();
      resetBannerAutoSlide();
    }

    function resetBannerAutoSlide() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(function () {
        const slides = document.querySelectorAll('#hero-banner-slider .ht-slide');
        currentSlideIdx = (currentSlideIdx + 1) % slides.length;
        updateBannerDisplay();
      }, 3000); // Tự động trượt đúng 3 giây
    }

    function handleBannerTouchStart(e) {
      if (e.touches && e.touches.length > 0) {
        touchStartX = e.touches[0].clientX;
      }
    }

    function handleBannerTouchEnd(e) {
      if (e.changedTouches && e.changedTouches.length > 0) {
        const diff = touchStartX - e.changedTouches[0].clientX;
        if (Math.abs(diff) > 40) {
          changeSlide(diff > 0 ? 1 : -1);
        }
      }
    }

    // =========================================================================
    // TÌM KIẾM SẢN PHẨM TRỰC TIẾP
    // =========================================================================
    function handleLiveSearch(keyword) {
      const clean = (keyword || '').trim().toLowerCase();
      const section = document.getElementById('search-results-section');
      const grid = document.getElementById('search-results-grid');
      const title = document.getElementById('search-results-title');

      if (!clean) {
        section.classList.add('hidden');
        return;
      }

      const matches = PRODUCTS_DATA.filter(function (p) {
        return p.name.toLowerCase().includes(clean) || p.subCategory.toLowerCase().includes(clean);
      });

      section.classList.remove('hidden');
      title.textContent = 'Tìm thấy ' + matches.length + ' kết quả cho "' + keyword.trim() + '"';
      if (matches.length === 0) {
        grid.innerHTML = '<div class="col-span-full text-center py-6 text-sm text-gray-500">Không tìm thấy mẫu bảng hiệu phù hợp. Vui lòng thử từ khóa khác như: Mica, Inox, Alu, Hộp đèn, LED...</div>';
      } else {
        grid.innerHTML = matches.map(createFlatsomeCardHTML).join('');
      }
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('header-search-input');
      handleLiveSearch(input.value);
      const section = document.getElementById('search-results-section');
      if (!section.classList.contains('hidden')) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function clearSearch() {
      document.getElementById('header-search-input').value = '';
      document.getElementById('search-results-section').classList.add('hidden');
    }

    // =========================================================================
    // GIỎ HÀNG DỰ TOÁN CHUẨN FLATSOME
    // =========================================================================
    let cartItems = [];

    function addToCart(productId) {
      const product = PRODUCTS_DATA.find(function (p) { return p.id === productId; });
      if (!product) return;

      const existing = cartItems.find(function (c) { return c.id === productId; });
      if (existing) {
        existing.qty += 1;
      } else {
        cartItems.push({
          id: product.id,
          name: product.name,
          price: product.price,
          driveId: product.driveId,
          qty: 1
        });
      }
      renderCart();
      showToast('Đã thêm "' + product.name + '" vào giỏ hàng!');
    }

    function updateCartQty(productId, delta) {
      const item = cartItems.find(function (c) { return c.id === productId; });
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cartItems = cartItems.filter(function (c) { return c.id !== productId; });
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cart-count-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cartItems.reduce(function (sum, i) { return sum + i.qty; }, 0);
      const totalPrice = cartItems.reduce(function (sum, i) { return sum + i.price * i.qty; }, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cartItems.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-400 space-y-2">
            <i class="fa-solid fa-bag-shopping text-3xl opacity-40"></i>
            <p class="text-xs sm:text-sm">Chưa có sản phẩm nào trong giỏ hàng.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cartItems.map(function (item) {
        return `
          <div class="flex items-center gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
            <img
              src="${getDriveImg(item.driveId, 200)}"
              alt="${item.name}"
              class="w-14 h-14 rounded object-cover flex-shrink-0 bg-gray-100"
              onerror="handleDriveError(this, '${item.driveId}', 'SP')"
            />
            <div class="flex-1 min-w-0">
              <div class="text-xs font-semibold text-gray-800 leading-snug mb-1">${item.name}</div>
              <div class="text-xs font-bold text-[#c62828] mb-1.5">${formatVND(item.price)}</div>
              <div class="inline-flex items-center border border-gray-200 rounded">
                <button type="button" onclick="updateCartQty('${item.id}', -1)" class="px-2 py-0.5 text-xs hover:bg-gray-100">-</button>
                <span class="px-2.5 py-0.5 text-xs font-semibold">${item.qty}</span>
                <button type="button" onclick="updateCartQty('${item.id}', 1)" class="px-2 py-0.5 text-xs hover:bg-gray-100">+</button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function toggleCartDrawer(open) {
      const overlay = document.getElementById('cart-overlay');
      const drawer = document.getElementById('cart-drawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function checkoutFromCart() {
      if (cartItems.length === 0) {
        showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm cần báo giá!');
        return;
      }
      const listSummary = cartItems.map(function (i) { return i.name + ' (SL: ' + i.qty + ')'; }).join(', ');
      const noteEl = document.getElementById('q-note');
      if (noteEl) {
        noteEl.value = 'Yêu cầu báo giá các sản phẩm trong giỏ: ' + listSummary;
      }
      toggleCartDrawer(false);
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách sản phẩm xuống Form báo giá!');
    }

    // =========================================================================
    // MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT
    // =========================================================================
    function openProductModal(productId) {
      const item = PRODUCTS_DATA.find(function (p) { return p.id === productId; });
      if (!item) return;
      const discount = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
      document.getElementById('modal-header-title').textContent = item.subCategory;
      document.getElementById('modal-body-content').innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-lg overflow-hidden border border-gray-200 aspect-square bg-gray-100">
            <span class="flatsome-sale-badge">-${discount}%</span>
            <img
              src="${getDriveImg(item.driveId, 900)}"
              alt="${item.name}"
              class="w-full h-full object-cover"
              onerror="handleDriveError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')"
            />
          </div>
          <div class="space-y-3">
            <h4 class="text-base sm:text-lg font-bold text-[#0f2c59] leading-snug">${item.name}</h4>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-lg font-extrabold text-[#c62828]">${formatVND(item.price)}</span>
              <span class="text-xs text-gray-500">${item.unit}</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${item.desc}</p>
            <ul class="text-xs text-gray-600 space-y-1.5 bg-gray-50 p-3 rounded-lg border border-gray-100">
              <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Khảo sát &amp; lên thiết kế 3D miễn phí tại Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Vật tư chính hãng, bảo hành 12 – 36 tháng</li>
              <li><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Hotline / Zalo: <strong>0766.665.139</strong></li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-1">
              <button
                type="button"
                onclick="addToCart('${item.id}'); closeDetailModal();"
                class="flex-1 py-2.5 px-4 rounded-lg bg-[#c62828] hover:bg-[#9b1c1c] text-white text-xs font-bold uppercase transition-colors"
              >
                Thêm vào giỏ
              </button>
              <a
                href="https://zalo.me/0766665139"
                target="_blank"
                rel="noopener noreferrer"
                class="py-2.5 px-4 rounded-lg bg-[#0068FF] hover:opacity-90 text-white text-xs font-bold uppercase transition-colors"
              >
                Tư vấn Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openBlogModal(postId) {
      const post = BLOG_POSTS.find(function (p) { return p.id === postId; });
      if (!post) return;
      document.getElementById('modal-header-title').textContent = 'Tin tức & Tư vấn quảng cáo';
      document.getElementById('modal-body-content').innerHTML = `
        <div class="space-y-4">
          <div class="aspect-[16/9] rounded-lg overflow-hidden bg-gray-100">
            <img
              src="${getDriveImg(post.driveId, 900)}"
              alt="${post.title}"
              class="w-full h-full object-cover"
              onerror="handleDriveError(this, '${post.driveId}', 'TIN TUC')"
            />
          </div>
          <div class="text-xs text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} — Quảng Cáo Hưng Thịnh</div>
          <h4 class="text-base sm:text-lg font-extrabold text-[#0f2c59] leading-snug">${post.title}</h4>
          <p class="text-sm text-gray-700 leading-relaxed">${post.content}</p>
          <div class="pt-3 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs text-gray-500">Cần tư vấn trực tiếp? Gọi <strong>0766.665.139</strong></span>
            <a
              href="#bao-gia-form"
              onclick="closeDetailModal()"
              class="px-4 py-2 rounded-lg bg-[#c62828] text-white text-xs font-bold uppercase"
            >
              Nhận báo giá
            </a>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================================
    // MENU DI ĐỘNG, FORM BÁO GIÁ & THÔNG BÁO TOAST
    // =========================================================================
    function toggleMobileDrawer(open) {
      const overlay = document.getElementById('mobile-drawer-overlay');
      const drawer = document.getElementById('mobile-drawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleSubMenu(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
        return;
      }
      e.target.reset();
      showToast('Cảm ơn ' + name + '! Yêu cầu báo giá đã gửi thành công. Hưng Thịnh sẽ gọi lại số ' + phone + ' sớm nhất.');
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      const text = document.getElementById('toast-message');
      text.textContent = msg;
      box.classList.remove('translate-x-[120%]');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(function () {
        box.classList.add('translate-x-[120%]');
      }, 3600);
    }

    // Khởi tạo toàn bộ giao diện khi trang tải xong
    window.addEventListener('DOMContentLoaded', function () {
      try {
        renderAllCategories();
        renderBlogPosts();
        renderCart();
        updateBannerDisplay();
        resetBannerAutoSlide();

        const mobileBtn = document.getElementById('mobile-menu-open');
        if (mobileBtn) {
          mobileBtn.addEventListener('click', function () {
            toggleMobileDrawer(true);
          });
        }
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    });
  </script>
</body>
</html>
