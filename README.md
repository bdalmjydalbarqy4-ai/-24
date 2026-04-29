# -24
منصة صلحة لبيع وشراء الأراضي والعقارات
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>منصة الصلحة العقارية | أرقى وجهة للاستثمار</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    /* ==================== RESET & GLOBAL ==================== */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Cairo', sans-serif;
      background: #F5F0E8;
      color: #2C2A24;
      direction: rtl;
      scroll-behavior: smooth;
    }

    :root {
      --gold: #C9A87C;
      --gold-dark: #B48C5C;
      --olive: #7A8B5C;
      --olive-dark: #5E6E42;
      --sand: #E6DBCB;
      --charcoal: #2C2A24;
      --white-soft: #FFFDF9;
      --gray-light: #E8E3D9;
      --shadow-sm: 0 4px 12px rgba(0,0,0,0.05);
      --shadow-md: 0 8px 24px rgba(0,0,0,0.08);
      --shadow-lg: 0 16px 32px rgba(0,0,0,0.12);
      --transition: all 0.3s ease;
    }

    /* ==================== TYPOGRAPHY ==================== */
    h1, h2, h3, h4 {
      font-weight: 700;
      letter-spacing: -0.01em;
    }

    /* ==================== HEADER & NAVIGATION ==================== */
    .top-bar {
      background: linear-gradient(135deg, var(--gold), var(--olive));
      color: white;
      padding: 8px 0;
      text-align: center;
      font-size: 0.85rem;
      font-weight: 500;
    }

    .top-bar a {
      color: white;
      text-decoration: none;
      margin: 0 5px;
    }

    /* شريط الإعلانات المتحرك */
    .marquee-wrapper {
      background: linear-gradient(90deg, var(--gold), var(--olive), var(--gold-dark), var(--gold));
      background-size: 300% 100%;
      animation: gradientMove 8s ease infinite;
      padding: 10px 0;
      position: relative;
      z-index: 1001;
    }

    @keyframes gradientMove {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .marquee-container {
      overflow: hidden;
      white-space: nowrap;
    }

    .marquee-content {
      display: inline-block;
      animation: marqueeScroll 25s linear infinite;
      padding-right: 100%;
    }

    .marquee-content span {
      margin: 0 20px;
      font-weight: 600;
      color: white;
    }

    @keyframes marqueeScroll {
      0% { transform: translateX(0); }
      100% { transform: translateX(-100%); }
    }

    .header {
      background: var(--charcoal);
      padding: 15px 0;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: var(--shadow-md);
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }

    .nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
    }

    .logo-wrapper {
      display: flex;
      align-items: center;
      gap: 12px;
      cursor: pointer;
    }

    .logo-icon {
      width: 48px;
      height: 48px;
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.6rem;
      color: var(--charcoal);
      box-shadow: var(--shadow-sm);
    }

    .logo-text {
      text-align: right;
    }

    .logo-main {
      font-size: 1.3rem;
      font-weight: 800;
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      line-height: 1.3;
    }

    .logo-sub {
      font-size: 0.7rem;
      color: var(--sand);
      display: block;
    }

    .nav-links {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      align-items: center;
    }

    .nav-btn {
      background: none;
      border: none;
      color: var(--gray-light);
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      font-family: inherit;
      padding: 8px 16px;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: var(--transition);
      border-radius: 30px;
    }

    .nav-btn:hover {
      background: rgba(201,168,124,0.15);
      color: var(--gold);
    }

    .btn-add-land {
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: var(--charcoal);
      border: none;
      padding: 8px 20px;
      border-radius: 50px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: var(--transition);
    }

    .btn-add-land:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-sm);
    }

    /* ==================== PAGES SYSTEM ==================== */
    .page {
      display: none;
      animation: fadeIn 0.4s ease;
    }

    .page.active-page {
      display: block;
    }

    .dashboard-container {
      display: none;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(15px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ==================== HERO SECTION ==================== */
    .hero {
      min-height: 80vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      background: linear-gradient(135deg, rgba(0,0,0,0.7), rgba(30,28,20,0.8)), url('https://images.pexels.com/photos/1595108/pexels-photo-1595108.jpeg?auto=compress&w=1600') center/cover;
      background-attachment: fixed;
      position: relative;
    }

    .hero-content {
      max-width: 800px;
      padding: 0 20px;
    }

    .hero-content h1 {
      font-size: 2.8rem;
      background: linear-gradient(135deg, var(--gold), #fff8e7);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin-bottom: 20px;
    }

    .hero-content p {
      color: var(--gray-light);
      margin-bottom: 30px;
      font-size: 1.1rem;
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      padding: 12px 32px;
      border-radius: 50px;
      color: var(--charcoal);
      border: none;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: var(--transition);
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .btn-gold:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .btn-viewer {
      background: linear-gradient(135deg, var(--olive), var(--olive-dark));
      color: white;
    }

    /* ==================== LISTINGS CARDS ==================== */
    .listings {
      padding: 60px 0;
      background: var(--white-soft);
    }

    .section-header {
      text-align: center;
      margin-bottom: 40px;
    }

    .section-header h2 {
      font-size: 2rem;
      color: var(--charcoal);
      position: relative;
      display: inline-block;
    }

    .section-header h2::after {
      content: '';
      position: absolute;
      bottom: -12px;
      right: 0;
      width: 60px;
      height: 3px;
      background: var(--gold);
      border-radius: 3px;
    }

    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 30px;
    }

    .land-card {
      background: white;
      border-radius: 24px;
      overflow: hidden;
      box-shadow: var(--shadow-sm);
      transition: var(--transition);
      border: 1px solid rgba(201,168,124,0.2);
    }

    .land-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-lg);
      border-color: var(--gold);
    }

    .card-img {
      height: 210px;
      background-size: cover;
      background-position: center;
      position: relative;
    }

    .card-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: var(--charcoal);
      padding: 4px 14px;
      border-radius: 30px;
      font-size: 0.7rem;
      font-weight: 700;
    }

    .card-content {
      padding: 20px;
    }

    .card-title {
      font-size: 1.25rem;
      font-weight: 800;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      color: var(--charcoal);
    }

    .detail-item {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 8px 0;
      color: #6B6658;
      font-size: 0.85rem;
    }

    .detail-item i {
      width: 24px;
      color: var(--gold);
    }

    .price {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--olive-dark);
      margin-top: 10px;
    }

    .gps-icon {
      background: var(--olive-dark);
      color: white;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: var(--transition);
    }

    .gps-icon:hover {
      background: var(--gold);
      transform: scale(1.05);
    }

    /* ==================== FORM STYLES ==================== */
    .form-card {
      max-width: 800px;
      margin: 50px auto;
      background: white;
      border-radius: 32px;
      padding: 35px;
      box-shadow: var(--shadow-lg);
      border: 1px solid rgba(201,168,124,0.2);
    }

    .form-header {
      text-align: center;
      margin-bottom: 30px;
      color: var(--olive-dark);
    }

    .field-group {
      margin-bottom: 20px;
    }

    .field-group label {
      display: block;
      font-weight: 700;
      margin-bottom: 8px;
      color: var(--charcoal);
    }

    .field-group input,
    .field-group textarea,
    .field-group select {
      width: 100%;
      padding: 12px 18px;
      border: 1.5px solid #EADECF;
      border-radius: 50px;
      font-family: inherit;
      background: #FEFCF9;
      transition: var(--transition);
    }

    .field-group input:focus,
    .field-group textarea:focus {
      outline: none;
      border-color: var(--gold);
      box-shadow: 0 0 0 3px rgba(201,168,124,0.2);
    }

    .btn-icon {
      background: linear-gradient(135deg, var(--olive), var(--olive-dark));
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 50px;
      cursor: pointer;
      margin-top: 8px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-weight: 600;
      transition: var(--transition);
    }

    .btn-icon:hover {
      transform: translateY(-2px);
      opacity: 0.9;
    }

    .file-area {
      border: 2px dashed var(--gold);
      border-radius: 20px;
      padding: 25px;
      text-align: center;
      cursor: pointer;
      background: #FEFAF5;
      transition: var(--transition);
    }

    .file-area:hover {
      border-color: var(--gold-dark);
      background: #FCF6ED;
    }

    .preview-imgs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 15px;
    }

    .preview-img {
      width: 70px;
      height: 70px;
      object-fit: cover;
      border-radius: 12px;
      border: 2px solid var(--gold);
    }

    /* ==================== INFO PAGES ==================== */
    .info-card {
      max-width: 800px;
      margin: 50px auto;
      background: white;
      border-radius: 32px;
      padding: 45px;
      box-shadow: var(--shadow-lg);
    }

    .about-wrapper {
      display: flex;
      gap: 50px;
      align-items: center;
      flex-wrap: wrap;
      max-width: 1100px;
      margin: 50px auto;
      background: white;
      border-radius: 32px;
      padding: 45px;
      box-shadow: var(--shadow-lg);
    }

    .about-img {
      flex: 1;
      border-radius: 24px;
      overflow: hidden;
    }

    .about-text {
      flex: 1;
    }

    .about-text h2 {
      color: var(--olive-dark);
      margin-bottom: 20px;
    }

    .youtube-container {
      position: relative;
      padding-bottom: 56.25%;
      height: 0;
      overflow: hidden;
      border-radius: 24px;
    }

    .youtube-container iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border-radius: 24px;
    }

    /* ==================== VIDEO FOOTER ==================== */
    .video-footer {
      background: linear-gradient(135deg, #1a1a2e, #16213e);
      padding: 30px 0;
    }

    .video-banner {
      max-width: 1000px;
      margin: 0 auto;
      border-radius: 24px;
      overflow: hidden;
      box-shadow: var(--shadow-lg);
    }

    .video-banner video {
      width: 100%;
      max-height: 200px;
      object-fit: cover;
      display: block;
    }

    .video-controls {
      background: rgba(0,0,0,0.8);
      padding: 10px;
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 20px;
    }

    .video-controls button {
      background: none;
      border: none;
      color: var(--gold);
      font-size: 1.1rem;
      cursor: pointer;
      padding: 5px 10px;
      transition: var(--transition);
    }

    .video-controls button:hover {
      transform: scale(1.1);
      color: white;
    }

    .volume-slider {
      width: 100px;
      cursor: pointer;
    }

    .video-caption {
      background: rgba(0,0,0,0.8);
      color: var(--gold);
      padding: 10px;
      font-size: 0.8rem;
      font-weight: 600;
      text-align: center;
    }

    /* ==================== FOOTER ==================== */
    .footer {
      background: var(--charcoal);
      padding: 40px;
      text-align: center;
      color: #B8B2A4;
    }

    .footer a {
      color: var(--gold);
      text-decoration: none;
    }

    /* ==================== FLOATING BUTTON ==================== */
    .fab-add-land {
      position: fixed;
      bottom: 90px;
      right: 20px;
      width: 55px;
      height: 55px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: var(--charcoal);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      z-index: 1050;
      box-shadow: var(--shadow-lg);
      transition: var(--transition);
    }

    .fab-add-land:hover {
      transform: scale(1.08);
    }

    .contact-phone-widget {
      position: fixed;
      bottom: 25px;
      left: 20px;
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      padding: 10px 20px;
      border-radius: 50px;
      font-weight: 700;
      z-index: 1050;
      cursor: pointer;
      color: var(--charcoal);
      box-shadow: var(--shadow-md);
    }

    .contact-phone-widget a {
      color: var(--charcoal);
      text-decoration: none;
    }

    /* ==================== MODAL ==================== */
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.8);
      backdrop-filter: blur(5px);
      z-index: 2000;
      justify-content: center;
      align-items: center;
    }

    .modal-content {
      background: white;
      border-radius: 32px;
      padding: 35px;
      max-width: 420px;
      width: 90%;
      text-align: center;
      position: relative;
      box-shadow: var(--shadow-lg);
    }

    .close-modal {
      position: absolute;
      left: 20px;
      top: 15px;
      font-size: 1.3rem;
      cursor: pointer;
      color: #999;
      transition: var(--transition);
    }

    .close-modal:hover {
      color: var(--gold);
    }

    /* ==================== ADMIN DASHBOARD ==================== */
    .admin-header {
      background: var(--charcoal);
      padding: 20px;
      border-bottom: 3px solid var(--gold);
    }

    .admin-container-inner {
      max-width: 1300px;
      margin: 0 auto;
      padding: 20px;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 20px;
      margin-bottom: 30px;
    }

    .stat-card {
      background: var(--charcoal);
      padding: 25px;
      border-radius: 24px;
      text-align: center;
      color: white;
      border: 1px solid rgba(201,168,124,0.2);
    }

    .stat-value {
      font-size: 2rem;
      font-weight: 800;
      color: var(--gold);
    }

    .section-card {
      background: var(--charcoal);
      border-radius: 24px;
      padding: 25px;
      margin-bottom: 30px;
      border: 1px solid rgba(201,168,124,0.2);
    }

    .section-card h3 {
      color: var(--gold);
      margin-bottom: 20px;
    }

    .section-card input,
    .section-card textarea,
    .section-card select {
      width: 100%;
      padding: 12px;
      border-radius: 50px;
      border: 1px solid var(--gold);
      background: #3A3830;
      color: white;
      font-family: inherit;
    }

    .custom-file-upload {
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: var(--charcoal);
      padding: 12px 25px;
      border-radius: 50px;
      cursor: pointer;
      display: inline-block;
      font-weight: bold;
      margin: 10px 0;
      border: none;
      transition: var(--transition);
    }

    .custom-file-upload:hover {
      transform: translateY(-2px);
    }

    .listings-table {
      width: 100%;
      border-collapse: collapse;
      color: #E8E3D9;
    }

    .listings-table th,
    .listings-table td {
      padding: 12px;
      border-bottom: 1px solid rgba(201,168,124,0.3);
      text-align: right;
    }

    /* ==================== RESPONSIVE ==================== */
    @media (max-width: 768px) {
      .container {
        padding: 0 16px;
      }

      .hero-content h1 {
        font-size: 2rem;
      }

      .nav {
        flex-direction: column;
      }

      .nav-links {
        justify-content: center;
      }

      .logo-icon {
        width: 40px;
        height: 40px;
        font-size: 1.3rem;
      }

      .logo-main {
        font-size: 1.1rem;
      }

      .card-grid {
        grid-template-columns: 1fr;
      }

      .about-wrapper {
        flex-direction: column;
        padding: 25px;
      }

      .stats-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 480px) {
      .hero-content h1 {
        font-size: 1.6rem;
      }

      .btn-gold {
        padding: 10px 20px;
        font-size: 0.85rem;
      }

      .section-header h2 {
        font-size: 1.5rem;
      }
    }
  </style>
</head>
<body>

<!-- الشريط العلوي -->
<div class="top-bar">
  <i class="fas fa-phone-alt"></i> للاستفسارات والاستشارات العقارية: <a href="tel:778167156">778167156</a>
  <i class="fas fa-envelope" style="margin-right: 15px;"></i> info@ard-alkhuloud.com
</div>

<!-- شريط الإعلانات المتحرك -->
<div class="marquee-wrapper" id="marqueeWrapper">
  <div class="marquee-container" id="marqueeContainer">
    <div class="marquee-content" id="marqueeContent"></div>
  </div>
</div>

<!-- الهيدر -->
<header class="header">
  <div class="container">
    <div class="nav">
      <div class="logo-wrapper" onclick="showPage('home')">
        <div class="logo-icon"><i class="fas fa-building"></i></div>
        <div class="logo-text">
          <div class="logo-main">منصة الصلحة العقارية</div>
          <div class="logo-sub">أرقى وجهة للاستثمار العقاري</div>
        </div>
      </div>
      <div class="nav-links">
        <button class="nav-btn" onclick="showPage('home')"><i class="fas fa-home"></i> الرئيسية</button>
        <button class="nav-btn" onclick="showPage('marketplace')"><i class="fas fa-store"></i> السوق</button>
        <button class="nav-btn" onclick="showPage('contact')"><i class="fas fa-headset"></i> اتصل بنا</button>
        <button class="nav-btn" onclick="showPage('about')"><i class="fas fa-info-circle"></i> من نحن</button>
        <button class="nav-btn" onclick="showPage('privacy')"><i class="fas fa-shield-alt"></i> سياسة الخصوصية</button>
        <button id="headerAddLandBtn" class="btn-add-land"><i class="fas fa-plus-circle"></i> أضف عرضك</button>
      </div>
    </div>
  </div>
</header>

<main>
  <!-- الصفحة الرئيسية -->
  <div id="homePage" class="page active-page">
    <section class="hero">
      <div class="hero-content">
        <h1>أرقى شمسة الاستثمار العقاري</h1>
        <p>منصة الصلحة العقارية - بوابتك الموثوقة لعالم الأراضي الفاخرة والاستثمار الآمن</p>
        <button class="btn-gold" onclick="showPage('marketplace')"><i class="fas fa-search"></i> استكشف العروض</button>
        <button class="btn-gold btn-viewer" onclick="openViewerDashboard()" style="margin-right: 12px;"><i class="fas fa-eye"></i> لوحة المستطلعين</button>
      </div>
    </section>
    <section class="listings">
      <div class="container">
        <div class="section-header"><h2>أحدث العروض العقارية</h2></div>
        <div class="card-grid" id="homeLandGrid"></div>
      </div>
    </section>
  </div>

  <!-- سوق العقارات -->
  <div id="marketplacePage" class="page">
    <section class="listings">
      <div class="container">
        <div class="section-header"><h2>جميع الأراضي المتاحة</h2></div>
        <div class="card-grid" id="marketGrid"></div>
      </div>
    </section>
  </div>

  <!-- إضافة عرض جديد -->
  <div id="addListingPage" class="page">
    <div class="container">
      <div class="form-card">
        <div class="form-header">
          <i class="fas fa-plus-circle" style="font-size: 2rem; color: var(--gold);"></i>
          <h2 style="margin-top: 10px;">إضافة عرض أرض جديد</h2>
          <p>مستندات مطلوبة / نموذج استراتيجي معتمد</p>
        </div>
        <form id="agentLandForm">
          <div class="field-group"><label>اسم الأرض / البيان</label><input type="text" id="agentLandName" placeholder="مثال: واحة النخيل الفاخرة" required></div>
          <div class="field-group"><label>السعر (ريال سعودي)</label><input type="number" id="agentLandPrice" placeholder="مثال: 950000" required></div>
          <div class="field-group"><label>المساحة (م²)</label><input type="text" id="agentLandArea" placeholder="مثال: 2500" required></div>
          <div class="field-group">
            <label><i class="fas fa-map-marker-alt"></i> رابط الموقع GPS</label>
            <input type="url" id="agentGpsLink" placeholder="https://maps.google.com/...">
            <button type="button" id="getLocationBtn" class="btn-icon"><i class="fas fa-map-marker-alt"></i> تحديد موقعي الحالي</button>
            <div id="locationStatus" style="font-size:0.75rem; margin-top:5px; color: var(--olive);"></div>
          </div>
          <div class="field-group">
            <label>صور الأرض</label>
            <div class="file-area" id="uploadTrigger"><i class="fas fa-cloud-upload-alt"></i><p>اضغط لرفع الصور (JPEG, PNG)</p><input type="file" id="agentImages" accept="image/*" multiple style="display:none;"></div>
            <div id="imagePreviewArea" class="preview-imgs"></div>
          </div>
          <div class="field-group"><label>اسم المصلح / المكتب</label><input type="text" id="agentName" placeholder="الاسم الكامل أو اسم المكتب" required></div>
          <button type="submit" class="btn-gold" style="width:100%"><i class="fas fa-save"></i> إضافة العرض الآن</button>
          <p id="formFeedback" style="margin-top:15px; text-align:center;"></p>
        </form>
      </div>
    </div>
  </div>

  <!-- اتصل بنا -->
  <div id="contactPage" class="page">
    <div class="container">
      <div class="info-card">
        <i class="fas fa-phone-alt" style="font-size: 2.5rem; color: var(--gold);"></i>
        <h2 style="margin: 15px 0;">تواصل مع فريق الصلحة</h2>
        <p style="font-size: 1.8rem; margin: 15px 0;"><a href="tel:778167156" style="color: var(--olive-dark); text-decoration: none;">778167156</a></p>
        <p><i class="fas fa-envelope"></i> info@ard-alkhuloud.com</p>
        <p><i class="fas fa-map-marker-alt"></i> المملكة العربية السعودية - الرياض</p>
        <hr style="margin: 25px 0;">
        <p><i class="fas fa-file-alt"></i> مستندات مطلوبة / نموذج استراتيجي متوفر لدى فريق الدعم</p>
        <p style="margin-top: 15px;">خدمة العملاء متاحة 24/7</p>
      </div>
    </div>
  </div>

  <!-- من نحن -->
  <div id="aboutPage" class="page">
    <div class="container">
      <div class="about-wrapper">
        <div class="about-text">
          <h2>منصة الصلحة العقارية</h2>
          <p style="line-height: 1.7;">أرقى وجهة للاستثمار في الأراضي الفاخرة. نربط كبار المستثمرين بأجمل المواقع البكر في المملكة العربية السعودية.</p>
          <p style="margin-top: 10px;">نقدم استشارات عقارية متكاملة، ونوفر جميع المستندات المطلوبة والنماذج الاستراتيجية لضمان صفقات آمنة ومربحة.</p>
          <div style="display: flex; gap: 30px; margin-top: 25px;">
            <div><strong style="font-size: 1.5rem; color: var(--gold);">+1,200</strong><br>عميل سعيد</div>
            <div><strong style="font-size: 1.5rem; color: var(--gold);">+500K</strong><br>متر مربع</div>
            <div><strong style="font-size: 1.5rem; color: var(--gold);">98%</strong><br>رضا العملاء</div>
          </div>
        </div>
        <div class="about-img">
          <div class="youtube-container">
            <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&mute=1&loop=1&playlist=dQw4w9WgXcQ" 
                    title="فيديو تعريفي عن الاستثمار العقاري" 
                    frameborder="0" 
                    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                    allowfullscreen>
            </iframe>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- سياسة الخصوصية -->
  <div id="privacyPage" class="page">
    <div class="container">
      <div class="info-card">
        <h1 style="color: var(--olive-dark);">سياسة الخصوصية</h1>
        <p style="margin-top: 20px;">نحن في منصة الصلحة العقارية نلتزم بحماية خصوصية بياناتك الشخصية. يتم جمع المعلومات فقط لغرض تحسين خدماتنا العقارية وتسهيل عملية التواصل بين المشترين والبائعين.</p>
        <h3 style="margin-top: 25px;">جمع المعلومات</h3>
        <p>نقوم بجمع البيانات التي تقدمها طواعية مثل الاسم والبريد الإلكتروني ورقم الهاتف عند التسجيل أو إرسال الاستفسارات.</p>
        <h3 style="margin-top: 20px;">استخدام البيانات</h3>
        <p>تُستخدم بياناتك لتقديم عروض الأراضي المناسبة، وإدارة الطلبات، وتحسين تجربة المستخدم.</p>
        <h3 style="margin-top: 20px;">حماية المعلومات</h3>
        <p>نستخدم أحدث تقنيات التشفير لحماية بياناتك من الوصول غير المصرح به.</p>
        <p style="margin-top: 30px;">آخر تحديث: أبريل 2026</p>
        <div style="text-align: center; margin-top: 40px; padding-top: 20px; border-top: 1px solid var(--sand);">
          <a href="#" id="hiddenAdminGateway" style="background: linear-gradient(135deg, var(--gold), var(--gold-dark)); color: var(--charcoal); padding: 12px 30px; border-radius: 50px; text-decoration: none; font-weight: bold; display: inline-block;">
            <i class="fas fa-lock"></i> بوابة الإدارة
          </a>
        </div>
      </div>
    </div>
  </div>

  <!-- لوحة استطلاع المستطلعين -->
  <div id="viewerDashboard" class="dashboard-container">
    <div class="admin-header">
      <div class="admin-container-inner" style="display: flex; justify-content: space-between; align-items: center;">
        <h2 style="color: var(--gold);"><i class="fas fa-eye"></i> لوحة استطلاع منصة الصلحة</h2>
        <button id="logoutViewerBtn" class="btn-gold"><i class="fas fa-sign-out-alt"></i> خروج</button>
      </div>
    </div>
    <div class="admin-container-inner">
      <div class="section-card">
        <h3>📋 قائمة الأراضي المعروضة</h3>
        <div style="overflow-x: auto;">
          <table class="listings-table">
            <thead>
              <tr><th>اسم الأرض</th><th>المصلح</th><th>السعر</th><th>الموقع</th>
              </tr>
            </thead>
            <tbody id="viewerTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <!-- لوحة تحكم المدير الرئيسي -->
  <div id="masterAdminDashboard" class="dashboard-container">
    <div class="admin-header">
      <div class="admin-container-inner" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px;">
        <h2 style="color: var(--gold);"><i class="fas fa-crown"></i> لوحة تحكم المدير الرئيسي</h2>
        <button id="logoutMasterBtn" class="btn-gold"><i class="fas fa-sign-out-alt"></i> خروج</button>
      </div>
    </div>
    <div class="admin-container-inner">
      <!-- إحصائيات -->
      <div class="stats-grid">
        <div class="stat-card"><div class="stat-value" id="totalListingsCount">0</div><div>إجمالي العروض</div></div>
        <div class="stat-card"><div class="stat-value" id="pendingListingsCount">0</div><div>قيد الانتظار</div></div>
        <div class="stat-card"><div class="stat-value" id="todayViewersCount">0</div><div>زوار اليوم</div></div>
      </div>

      <!-- إدارة الإعدادات -->
      <div class="section-card">
        <h3><i class="fas fa-sliders-h"></i> إدارة الإعدادات العامة</h3>
        <div style="display: grid; gap: 20px; margin-bottom: 20px;">
          <div><label>كود المصلحين</label><input type="text" id="agentCodeSetting" value="Salha2026"></div>
          <div><label><i class="fas fa-bullhorn"></i> نص الإعلان المتحرك</label><textarea id="marqueeText" rows="3">✨ منصة الصلحة العقارية ✨ | أرقى وجهة للاستثمار العقاري | للاستفسار: 778167156 | عروض حصرية بأفضل الأسعار</textarea></div>
          <div><label><i class="fas fa-palette"></i> لون الإعلان</label><input type="color" id="marqueeColor" value="#C9A87C"></div>
          <div><label><i class="fas fa-tachometer-alt"></i> سرعة الإعلان (ثانية)</label><input type="range" id="marqueeSpeed" min="10" max="40" value="25" style="width: 100%;"><span id="speedValue" style="margin-right: 10px;">25</span> ثانية</div>
        </div>
        <button id="applyMarqueeSettings" class="btn-gold"><i class="fas fa-save"></i> تطبيق تغييرات الإعلان</button>

        <hr style="margin: 25px 0; border-color: rgba(201,168,124,0.3);">

        <h3><i class="fas fa-video"></i> إدارة الفيديو السفلي</h3>
        <div style="margin: 15px 0;">
          <label for="footerVideoInput" class="custom-file-upload"><i class="fas fa-folder-open"></i> اختيار فيديو من الملفات</label>
          <input type="file" id="footerVideoInput" accept="video/mp4,video/webm" style="display: none;">
          <small style="color: #aaa; display: block; margin-top: 5px;">MP4, WebM - الحجم الموصى به: أقل من 20 ميجابايت</small>
        </div>
        <div id="currentVideoPreview" style="margin-top: 15px; padding: 15px; background: #3A3830; border-radius: 20px;">
          <p style="color: var(--gold); margin-bottom: 10px;"><i class="fas fa-play-circle"></i> معاينة الفيديو الحالي:</p>
          <video width="100%" style="max-height: 120px; border-radius: 15px;" controls id="previewVideo">
            <source src="" id="currentVideoSource" type="video/mp4">
          </video>
        </div>
        <p id="videoFeedback" style="margin-top: 10px; color: var(--gold); text-align: center;"></p>

        <button id="saveCodesBtn" class="btn-gold" style="margin-top: 20px;"><i class="fas fa-save"></i> حفظ جميع التغييرات</button>
        <p id="codeFeedback" style="margin-top: 10px; color: var(--gold);"></p>
      </div>

      <!-- العروض المقدمة -->
      <div class="section-card">
        <h3><i class="fas fa-list-check"></i> العروض المقدمة من المصلحين</h3>
        <div style="overflow-x: auto;">
          <table class="listings-table">
            <thead><tr><th>اسم الأرض</th><th>المصلح</th><th>السعر</th><th>GPS</th><th>الصورة</th><th>الحالة</th><th>إجراءات</th></tr></thead>
            <tbody id="adminTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</main>

<!-- شريط فيديو سفلي -->
<div class="video-footer">
  <div class="video-banner">
    <video id="footerVideo" autoplay loop playsinline>
      <source src="" type="video/mp4" id="footerVideoSource">
    </video>
    <div class="video-controls">
      <button id="playPauseBtn" title="تشغيل/إيقاف"><i class="fas fa-play"></i></button>
      <button id="muteBtn" title="كتم الصوت"><i class="fas fa-volume-up"></i></button>
      <input type="range" id="volumeSlider" class="volume-slider" min="0" max="1" step="0.01" value="0.5">
      <span id="volumeValue">50%</span>
    </div>
    <div class="video-caption">
      <i class="fas fa-info-circle"></i> شاهد جمال الأراضي الفاخرة | فرص استثمارية لا تعوض
    </div>
  </div>
</div>

<!-- فوتر -->
<footer class="footer">
  <p>© 2025 منصة الصلحة العقارية — جميع الحقوق محفوظة</p>
  <p style="margin-top: 8px;"><a href="tel:778167156"><i class="fas fa-phone"></i> 778167156</a> | <a href="#"><i class="fab fa-whatsapp"></i> واتساب</a> | <a href="#"><i class="fab fa-instagram"></i> انستقرام</a></p>
  <p style="font-size: 0.75rem; margin-top: 12px;">مستندات مطلوبة / نموذج استراتيجي - Hsn Greenworks - Al-Imamah</p>
</footer>

<div class="contact-phone-widget"><a href="tel:778167156"><i class="fas fa-phone-alt"></i> 778167156</a></div>
<div id="fabAddLand" class="fab-add-land"><i class="fas fa-plus-circle"></i></div>

<!-- مودالات -->
<div id="agentPasswordModal" class="modal">
  <div class="modal-content"><span class="close-modal">&times;</span><i class="fas fa-user-shield" style="font-size: 2.5rem; color: var(--gold);"></i><h3>بوابة المصلحين</h3><input type="password" id="agentPasswordInput" placeholder="كلمة مرور المصلحين" style="width:100%; padding:10px; margin:15px 0; border-radius:50px;"><button id="verifyAgentBtn" class="btn-gold" style="width:100%"><i class="fas fa-check"></i> تأكيد</button><p id="agentPassError" style="color:red; margin-top:10px;"></p><hr style="margin:15px 0;"><p>ليس لديك كود؟ <a href="tel:778167156" style="color: var(--gold);">اتصل بالدعم</a></p></div>
</div>

<div id="masterLoginModal" class="modal">
  <div class="modal-content"><span class="close-modal">&times;</span><i class="fas fa-shield-alt" style="font-size: 2.5rem; color: var(--gold);"></i><h3>دخول المدير الرئيسي</h3><input type="password" id="masterPasswordInput" placeholder="كلمة مرور المدير" style="width:100%; padding:10px; margin:15px 0; border-radius:50px;"><button id="verifyMasterBtn" class="btn-gold" style="width:100%"><i class="fas fa-check"></i> تأكيد الدخول</button><p id="masterPassError" style="color:red; margin-top:10px;"></p></div>
</div>

<script>
  // البيانات الأساسية
  let lands = JSON.parse(localStorage.getItem('platformLandsMaster')) || [
    { id: 1, name: "واحة النخيل الذهبي", agentName: "مكتب الصلحة", price: "950,000 ر.س", priceRaw: 950000, area: "2,450 م²", gpsLink: "https://www.google.com/maps?q=24.7136,46.6753", imageUrl: "https://images.pexels.com/photos/1252890/pexels-photo-1252890.jpeg?auto=compress&w=200", status: "approved" },
    { id: 2, name: "مرتفعات الأفق - العلا", agentName: "أحمد المصلح", price: "1,250,000 ر.س", priceRaw: 1250000, area: "3,200 م²", gpsLink: "https://www.google.com/maps?q=26.5,37.9", imageUrl: "https://images.pexels.com/photos/296282/pexels-photo-296282.jpeg?auto=compress&w=200", status: "pending" }
  ];

  let accessCodes = JSON.parse(localStorage.getItem('platform_access_codes')) || {
    agentCode: "Salha2026",
    marqueeText: "✨ منصة الصلحة العقارية ✨ | أرقى وجهة للاستثمار العقاري | للاستفسار: 778167156 | عروض حصرية بأفضل الأسعار",
    marqueeColor: "#C9A87C",
    marqueeSpeed: 25,
    footerVideoUrl: "https://assets.mixkit.co/videos/preview/mixkit-aerial-shot-of-a-luxury-house-2199-large.mp4"
  };
  let viewerLogins = JSON.parse(localStorage.getItem('viewer_daily_logins')) || [];

  function saveLands() { localStorage.setItem('platformLandsMaster', JSON.stringify(lands)); }
  function saveCodes() { localStorage.setItem('platform_access_codes', JSON.stringify(accessCodes)); }
  function saveViewerLogins() { localStorage.setItem('viewer_daily_logins', JSON.stringify(viewerLogins)); }

  // تحديث شريط الإعلانات
  function updateMarquee() {
    const marqueeDiv = document.getElementById('marqueeContent');
    if (marqueeDiv && accessCodes.marqueeText) {
      const parts = accessCodes.marqueeText.split('|');
      let html = '';
      for (let i = 0; i < parts.length; i++) {
        html += `<span><i class="fas fa-star"></i> ${parts[i].trim()} <i class="fas fa-star"></i></span>`;
      }
      marqueeDiv.innerHTML = html;
      marqueeDiv.style.animation = 'none';
      setTimeout(() => {
        marqueeDiv.style.animation = `marqueeScroll ${accessCodes.marqueeSpeed || 25}s linear infinite`;
      }, 10);
    }
    const wrapper = document.getElementById('marqueeWrapper');
    if (wrapper && accessCodes.marqueeColor) {
      wrapper.style.background = `linear-gradient(90deg, ${accessCodes.marqueeColor}, #7A8B5C, #B48C5C, ${accessCodes.marqueeColor})`;
      wrapper.style.backgroundSize = '300% 100%';
    }
  }

  // تحديث الفيديو
  function updateFooterVideo() {
    const videoSource = document.getElementById('footerVideoSource');
    const video = document.getElementById('footerVideo');
    if (videoSource && video && accessCodes.footerVideoUrl) {
      videoSource.src = accessCodes.footerVideoUrl;
      video.load();
      video.play().catch(e => console.log('Auto-play prevented'));
    }
    const previewSource = document.getElementById('currentVideoSource');
    if (previewSource) {
      previewSource.src = accessCodes.footerVideoUrl;
    }
  }

  // إعدادات الفيديو
  function setupVideoControls() {
    const video = document.getElementById('footerVideo');
    const playPauseBtn = document.getElementById('playPauseBtn');
    const muteBtn = document.getElementById('muteBtn');
    const volumeSlider = document.getElementById('volumeSlider');
    const volumeValue = document.getElementById('volumeValue');
    if (!video) return;

    video.volume = 0.5;

    playPauseBtn.addEventListener('click', () => {
      video.paused ? video.play() : video.pause();
    });
    video.addEventListener('play', () => playPauseBtn.innerHTML = '<i class="fas fa-pause"></i>');
    video.addEventListener('pause', () => playPauseBtn.innerHTML = '<i class="fas fa-play"></i>');

    muteBtn.addEventListener('click', () => {
      video.muted = !video.muted;
      muteBtn.innerHTML = video.muted ? '<i class="fas fa-volume-mute"></i>' : '<i class="fas fa-volume-up"></i>';
      if (!video.muted) volumeSlider.value = video.volume;
    });

    volumeSlider.addEventListener('input', () => {
      video.volume = parseFloat(volumeSlider.value);
      video.muted = false;
      muteBtn.innerHTML = '<i class="fas fa-volume-up"></i>';
      volumeValue.textContent = Math.round(video.volume * 100) + '%';
    });
  }

  // عرض الصفحات
  function hideAll() {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active-page'));
    document.querySelectorAll('.dashboard-container').forEach(d => d.style.display = 'none');
  }

  function showPage(pageId) {
    hideAll();
    document.getElementById(pageId + 'Page').classList.add('active-page');
    window.scrollTo(0, 0);
  }

  function openViewerDashboard() {
    hideAll();
    document.getElementById('viewerDashboard').style.display = 'block';
    renderViewerTable();
    const today = new Date().toISOString().split('T')[0];
    if (!viewerLogins.some(l => l.date === today)) {
      viewerLogins.push({ date: today, count: 1 });
    } else {
      viewerLogins.find(l => l.date === today).count++;
    }
    saveViewerLogins();
  }

  function showMasterDashboard() {
    hideAll();
    document.getElementById('masterAdminDashboard').style.display = 'block';
    document.getElementById('agentCodeSetting').value = accessCodes.agentCode;
    document.getElementById('marqueeText').value = accessCodes.marqueeText;
    document.getElementById('marqueeColor').value = accessCodes.marqueeColor;
    document.getElementById('marqueeSpeed').value = accessCodes.marqueeSpeed;
    document.getElementById('speedValue').innerText = accessCodes.marqueeSpeed;
    renderAdminTable();
  }

  // عرض البطاقات
  function renderCards() {
    const approvedLands = lands.filter(l => l.status === 'approved');
    const html = approvedLands.map(land => `
      <div class="land-card">
        <div class="card-img" style="background-image:url('${land.imageUrl}');"><div class="card-badge">متاح</div></div>
        <div class="card-content">
          <div class="card-title">${land.name}<div class="gps-icon" onclick="window.open('${land.gpsLink}','_blank')"><i class="fas fa-map-marker-alt"></i></div></div>
          <div class="detail-item"><i class="fas fa-user-tie"></i> ${land.agentName}</div>
          <div class="detail-item"><i class="fas fa-expand-alt"></i> ${land.area}</div>
          <div class="price">${land.price}</div>
          <button onclick="alert('📞 للاستفسار اتصل على 778167156')" style="margin-top: 12px; background: linear-gradient(135deg, var(--gold), var(--gold-dark)); border: none; padding: 10px; border-radius: 50px; width: 100%; color: #2C2A24; font-weight: 700; cursor: pointer;"><i class="fas fa-question-circle"></i> استفسار</button>
        </div>
      </div>
    `).join('');
    document.getElementById('homeLandGrid') && (document.getElementById('homeLandGrid').innerHTML = html);
    document.getElementById('marketGrid') && (document.getElementById('marketGrid').innerHTML = html);
  }

  function renderAdminTable() {
    const tbody = document.getElementById('adminTableBody');
    if (!tbody) return;
    tbody.innerHTML = lands.map(land => `
      <tr>
        <td>${land.name}</td>
        <td>${land.agentName}</td>
        <td>${land.price}</td>
        <td><a href="${land.gpsLink}" target="_blank" style="color: var(--gold);"><i class="fas fa-map-marker-alt"></i></a></td>
        <td><img src="${land.imageUrl}" style="width: 40px; height: 40px; object-fit: cover; border-radius: 8px;"></td>
        <td><span style="background: ${land.status === 'approved' ? '#2E7D32' : '#856404'}; padding: 4px 10px; border-radius: 20px;">${land.status === 'approved' ? 'موافق' : 'قيد الانتظار'}</span></td>
        <td>
          <button onclick="approveLand(${land.id})" style="background: #2E7D32; border: none; padding: 5px 10px; border-radius: 15px; color: white;"><i class="fas fa-check"></i></button>
          <button onclick="deleteLand(${land.id})" style="background: #c0392b; border: none; padding: 5px 10px; border-radius: 15px; color: white; margin-right: 5px;"><i class="fas fa-trash"></i></button>
        </td>
      </tr>
    `).join('');
    document.getElementById('totalListingsCount').innerText = lands.length;
    document.getElementById('pendingListingsCount').innerText = lands.filter(l => l.status === 'pending').length;
    const today = new Date().toISOString().split('T')[0];
    document.getElementById('todayViewersCount').innerText = viewerLogins.filter(l => l.date === today).length;
  }

  function renderViewerTable() {
    const tbody = document.getElementById('viewerTableBody');
    if (!tbody) return;
    const approvedLands = lands.filter(l => l.status === 'approved');
    tbody.innerHTML = approvedLands.map(land => `
      <tr>
        <td>${land.name}</td>
        <td>${land.agentName}</td>
        <td>${land.price}</td>
        <td><a href="${land.gpsLink}" target="_blank" style="color: var(--gold);"><i class="fas fa-map-marker-alt"></i> عرض الموقع</a></td>
      </tr>
    `).join('');
  }

  window.approveLand = function(id) {
    const land = lands.find(l => l.id === id);
    if (land) {
      land.status = 'approved';
      saveLands();
      renderAdminTable();
      renderCards();
      renderViewerTable();
      alert(`✅ تمت الموافقة على عرض "${land.name}"`);
    }
  };

  window.deleteLand = function(id) {
    if (confirm('حذف العرض نهائياً؟')) {
      lands = lands.filter(l => l.id !== id);
      saveLands();
      renderAdminTable();
      renderCards();
      renderViewerTable();
    }
  };

  // GPS
  function getAccurateLocation() {
    const btn = document.getElementById('getLocationBtn');
    const statusDiv = document.getElementById('locationStatus');
    const gpsInput = document.getElementById('agentGpsLink');
    if (!navigator.geolocation) {
      statusDiv.innerHTML = '❌ متصفحك لا يدعم GPS';
      return;
    }
    btn.disabled = true;
    btn.innerHTML = 'جاري التحديد...';
    navigator.geolocation.getCurrentPosition(
      (position) => {
        gpsInput.value = `https://www.google.com/maps?q=${position.coords.latitude},${position.coords.longitude}`;
        statusDiv.innerHTML = `✅ تم تحديد موقعك بنجاح`;
        btn.innerHTML = '<i class="fas fa-check-circle"></i> تم التحديد';
        setTimeout(() => {
          btn.innerHTML = '<i class="fas fa-map-marker-alt"></i> تحديد موقعي الآن';
          btn.disabled = false;
        }, 2000);
      },
      () => {
        statusDiv.innerHTML = '❌ فشل تحديد الموقع';
        btn.innerHTML = '<i class="fas fa-map-marker-alt"></i> تحديد موقعي الآن';
        btn.disabled = false;
      }
    );
  }

  // إرسال نموذج إضافة أرض
  document.getElementById('agentLandForm')?.addEventListener('submit', (e) => {
    e.preventDefault();
    const newLand = {
      id: Date.now(),
      name: document.getElementById('agentLandName').value,
      agentName: document.getElementById('agentName').value,
      price: parseFloat(document.getElementById('agentLandPrice').value).toLocaleString() + ' ر.س',
      priceRaw: parseFloat(document.getElementById('agentLandPrice').value),
      area: document.getElementById('agentLandArea').value + ' م²',
      gpsLink: document.getElementById('agentGpsLink').value,
      imageUrl: document.getElementById('agentImages').files[0] ? URL.createObjectURL(document.getElementById('agentImages').files[0]) : 'https://images.pexels.com/photos/1183099/pexels-photo-1183099.jpeg?auto=compress&w=200',
      status: 'pending'
    };
    lands.push(newLand);
    saveLands();
    renderAdminTable();
    renderCards();
    renderViewerTable();
    document.getElementById('formFeedback').innerHTML = '<span style="color: #2E7D32;">✅ تم إرسال العرض للمراجعة!</span>';
    e.target.reset();
    document.getElementById('imagePreviewArea').innerHTML = '';
    setTimeout(() => document.getElementById('formFeedback').innerHTML = '', 3000);
  });

  // رفع الصور
  document.getElementById('uploadTrigger')?.addEventListener('click', () => document.getElementById('agentImages').click());
  document.getElementById('agentImages')?.addEventListener('change', (e) => {
    const preview = document.getElementById('imagePreviewArea');
    preview.innerHTML = '';
    Array.from(e.target.files).forEach(f => {
      const reader = new FileReader();
      reader.onload = ev => {
        const img = document.createElement('img');
        img.src = ev.target.result;
        img.classList.add('preview-img');
        preview.appendChild(img);
      };
      reader.readAsDataURL(f);
    });
  });

  // رفع الفيديو
  const videoFileInput = document.getElementById('footerVideoInput');
  const uploadButton = document.querySelector('.custom-file-upload');
  if (uploadButton && videoFileInput) {
    uploadButton.addEventListener('click', (e) => {
      e.preventDefault();
      videoFileInput.click();
    });
    videoFileInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (file) {
        if (file.type === 'video/mp4' || file.type === 'video/webm') {
          const reader = new FileReader();
          reader.onload = (ev) => {
            accessCodes.footerVideoUrl = ev.target.result;
            saveCodes();
            updateFooterVideo();
            document.getElementById('videoFeedback').innerHTML = '✅ تم رفع الفيديو بنجاح!';
            setTimeout(() => document.getElementById('videoFeedback').innerHTML = '', 3000);
          };
          reader.readAsDataURL(file);
        } else {
          document.getElementById('videoFeedback').innerHTML = '⚠️ يرجى اختيار ملف فيديو بصيغة MP4 أو WebM';
          setTimeout(() => document.getElementById('videoFeedback').innerHTML = '', 3000);
        }
      }
    });
  }

  // أحداث الأزرار
  document.getElementById('headerAddLandBtn')?.addEventListener('click', () => document.getElementById('agentPasswordModal').style.display = 'flex');
  document.getElementById('fabAddLand')?.addEventListener('click', () => document.getElementById('agentPasswordModal').style.display = 'flex');
  document.getElementById('getLocationBtn')?.addEventListener('click', getAccurateLocation);
  document.querySelectorAll('.close-modal').forEach(el => el.onclick = function () { this.closest('.modal').style.display = 'none'; });

  document.getElementById('verifyAgentBtn').onclick = () => {
    if (document.getElementById('agentPasswordInput').value === accessCodes.agentCode) {
      document.getElementById('agentPasswordModal').style.display = 'none';
      hideAll();
      document.getElementById('addListingPage').classList.add('active-page');
    } else {
      document.getElementById('agentPassError').innerHTML = '⚠️ كلمة المرور غير صحيحة';
    }
  };

  document.getElementById('verifyMasterBtn').onclick = () => {
    if (document.getElementById('masterPasswordInput').value === "abdh ai") {
      document.getElementById('masterLoginModal').style.display = 'none';
      showMasterDashboard();
    } else {
      document.getElementById('masterPassError').innerHTML = '⚠️ كلمة المرور غير صحيحة';
    }
  };

  document.getElementById('logoutViewerBtn')?.addEventListener('click', () => showPage('home'));
  document.getElementById('logoutMasterBtn')?.addEventListener('click', () => showPage('home'));

  document.getElementById('saveCodesBtn')?.addEventListener('click', () => {
    accessCodes.agentCode = document.getElementById('agentCodeSetting').value;
    saveCodes();
    document.getElementById('codeFeedback').innerHTML = '✅ تم التحديث بنجاح!';
    setTimeout(() => document.getElementById('codeFeedback').innerHTML = '', 3000);
  });

  document.getElementById('applyMarqueeSettings')?.addEventListener('click', () => {
    accessCodes.marqueeText = document.getElementById('marqueeText').value;
    accessCodes.marqueeColor = document.getElementById('marqueeColor').value;
    accessCodes.marqueeSpeed = parseInt(document.getElementById('marqueeSpeed').value);
    saveCodes();
    updateMarquee();
    document.getElementById('codeFeedback').innerHTML = '✅ تم تحديث الإعلان بنجاح!';
    setTimeout(() => document.getElementById('codeFeedback').innerHTML = '', 3000);
  });

  document.getElementById('hiddenAdminGateway')?.addEventListener('click', (e) => {
    e.preventDefault();
    document.getElementById('masterLoginModal').style.display = 'flex';
  });

  document.getElementById('marqueeSpeed')?.addEventListener('input', function () {
    document.getElementById('speedValue').innerText = this.value;
  });

  // التهيئة
  updateMarquee();
  updateFooterVideo();
  setupVideoControls();
  renderCards();
  saveLands();
</script>
</body>
</html>
