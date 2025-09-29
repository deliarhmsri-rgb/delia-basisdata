<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Profil Mahasiswa - Basis Data</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh;
      padding: 20px;
      position: relative;
      overflow-x: hidden;
    }

    /* Animated background particles */
    .bg-animation {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: -1;
      overflow: hidden;
    }

    .particle {
      position: absolute;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 50%;
      animation: float 6s ease-in-out infinite;
    }

    .particle:nth-child(1) { width: 80px; height: 80px; left: 10%; animation-delay: 0s; }
    .particle:nth-child(2) { width: 120px; height: 120px; left: 20%; animation-delay: 1s; }
    .particle:nth-child(3) { width: 60px; height: 60px; left: 70%; animation-delay: 2s; }
    .particle:nth-child(4) { width: 100px; height: 100px; left: 80%; animation-delay: 1.5s; }

    @keyframes float {
      0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.3; }
      50% { transform: translateY(-100px) rotate(180deg); opacity: 0.8; }
    }

    .container {
      max-width: 900px;
      margin: auto;
      background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(10px);
      border-radius: 20px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.1);
      overflow: hidden;
      animation: slideUp 0.8s ease-out;
    }

    @keyframes slideUp {
      from {
        opacity: 0;
        transform: translateY(50px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .header {
      background: linear-gradient(135deg, #ff6b6b, #ee5a24);
      padding: 30px;
      text-align: center;
      position: relative;
    }

    .header h1 {
      color: white;
      font-size: 2.5em;
      margin-bottom: 10px;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
      position: relative;
      z-index: 1;
    }

    .header .subtitle {
      color: rgba(255,255,255,0.9);
      font-size: 1.2em;
      position: relative;
      z-index: 1;
    }

    .profile {
      display: flex;
      align-items: center;
      padding: 40px;
      gap: 30px;
      flex-wrap: wrap;
    }

    .profile-image {
      position: relative;
    }

    .profile img {
      width: 150px;
      height: 180px;
      border-radius: 20px;
      object-fit: cover;
      box-shadow: 0 15px 30px rgba(0,0,0,0.2);
      transition: transform 0.3s ease;
      border: 4px solid #fff;
    }

    .profile img:hover {
      transform: scale(1.05) rotate(2deg);
    }

    .profile-info {
      flex: 1;
      min-width: 300px;
    }

    .profile-info h2 {
      color: #2c3e50;
      font-size: 2em;
      margin-bottom: 20px;
      position: relative;
    }

    .profile-info h2::after {
      content: '';
      position: absolute;
      bottom: -5px;
      left: 0;
      width: 50px;
      height: 3px;
      background: linear-gradient(45deg, #ff6b6b, #ee5a24);
      border-radius: 2px;
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      margin-top: 20px;
    }

    .info-item {
      background: linear-gradient(135deg, #f8f9fa, #e9ecef);
      padding: 15px;
      border-radius: 12px;
      border-left: 4px solid #667eea;
      transition: all 0.3s ease;
      position: relative;
      overflow: hidden;
    }

    .info-item:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    }

    .info-label {
      font-weight: bold;
      color: #495057;
      font-size: 0.9em;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .info-value {
      color: #2c3e50;
      margin-top: 5px;
      font-size: 1.1em;
    }

    .info-value a {
      color: #667eea;
      text-decoration: none;
      transition: color 0.3s ease;
    }

    .info-value a:hover {
      color: #764ba2;
      text-decoration: underline;
    }

    .status-active {
      color: #27ae60;
      font-weight: bold;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .status-active::before {
      content: '●';
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.5; }
    }

    .posts {
      padding: 40px;
      background: #f8f9fa;
    }

    .posts h2 {
      color: #2c3e50;
      font-size: 2em;
      margin-bottom: 30px;
      text-align: center;
      position: relative;
    }

    .posts h2::before {
      content: '';
      position: absolute;
      top: 50%;
      left: 0;
      right: 0;
      height: 1px;
      background: linear-gradient(to right, transparent, #dee2e6, transparent);
      z-index: -1;
    }

    .posts h2 span {
      background: #f8f9fa;
      padding: 0 30px;
    }

    .post {
      background: white;
      margin-bottom: 25px;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
      overflow: hidden;
      transition: all 0.3s ease;
      border: 1px solid rgba(0,0,0,0.05);
    }

    .post:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 30px rgba(0,0,0,0.15);
    }

    .post-header {
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
      padding: 20px;
      position: relative;
    }

    .post-header h3 {
      font-size: 1.3em;
      margin: 0;
      text-shadow: 1px 1px 2px rgba(0,0,0,0.2);
    }

    .post-content {
      padding: 25px;
      line-height: 1.7;
      color: #495057;
      font-size: 1.05em;
    }

    .post-number {
      position: absolute;
      top: 15px;
      right: 20px;
      background: rgba(255,255,255,0.2);
      width: 30px;
      height: 30px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 0.9em;
    }

    /* Responsive */
    @media (max-width: 768px) {
      .profile {
        flex-direction: column;
        text-align: center;
      }
      .info-grid {
        grid-template-columns: 1fr;
      }
      .header h1 {
        font-size: 2em;
      }
      body {
        padding: 10px;
      }
    }

    html {
      scroll-behavior: smooth;
    }
  </style>
</head>
<body>
  <div class="bg-animation">
    <div class="particle"></div>
    <div class="particle"></div>
    <div class="particle"></div>
    <div class="particle"></div>
  </div>

  <div class="container">
    <!-- Header Section -->
    <div class="header">
      <h1>Profil Mahasiswa</h1>
      <div class="subtitle">Mata Kuliah Basis Data</div>
    </div>

    <!-- Profile Section -->
    <div class="profile">
      <div class="profile-image">
        <!-- Gunakan link avatar GitHub sebagai contoh -->
        <img src="https://avatars.githubusercontent.com/u/9919?s=200&v=4" 
             alt="Foto Profil Delia Rahmasari">
      </div>
      <div class="profile-info">
        <h2>Delia Rahmasari</h2>
        <div class="info-grid">
          <div class="info-item">
            <div class="info-label">NIM</div>
            <div class="info-value">24416255201041</div>
          </div>
          <div class="info-item">
            <div class="info-label">Email</div>
            <div class="info-value">if24.deliarahmasari@mhs.ubpkarawang.ac.id</div>
          </div>
          <div class="info-item">
            <div class="info-label">Telepon</div>
            <div class="info-value">+62 89639551889</div>
          </div>
          <div class="info-item">
            <div class="info-label">Lokasi</div>
            <div class="info-value">Karawang</div>
          </div>
          <div class="info-item">
            <div class="info-label">Website</div>
            <div class="info-value">
              <a href="https://www.ubpkarawang.ac.id" target="_blank">www.ubpkarawang.ac.id</a>
            </div>
          </div>
          <div class="info-item">
            <div class="info-label">Status</div>
            <div class="info-value">
              <span class="status-active">Aktif</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Posts Section -->
    <div class="posts">
      <h2><span>Postingan</span></h2>
      
      <div class="post">
        <div class="post-header">
          <div class="post-number">1</div>
          <h3>Apa yang anda harapkan dari MK Basis Data</h3>
        </div>
        <div class="post-content">
          Saya harap dari mata kuliah Basis Data dapat memahami konsep dasar pengelolaan data, mulai dari perancangan hingga implementasi dalam sistem yang nyata. Selain itu, saya ingin menguasai cara membuat dan mengelola database dengan baik, efisien, serta dapat menerapkannya pada berbagai aplikasi.
        </div>
      </div>

      <div class="post">
        <div class="post-header">
          <div class="post-number">2</div>
          <h3>Apa itu Basis Data</h3>
        </div>
        <div class="post-content">
          Basis Data adalah sekumpulan data yang terorganisir dan saling berhubungan, disimpan secara sistematis sehingga dapat diakses, dikelola, dan diperbarui dengan mudah. Basis data berfungsi untuk menghindari redundansi, meningkatkan konsistensi data, serta mempermudah penyimpanan dan pencarian informasi.
        </div>
      </div>

      <div class="post">
        <div class="post-header">
          <div class="post-number">3</div>
          <h3>Apa itu Conceptual DB</h3>
        </div>
        <div class="post-content">
          Conceptual Database (atau model konseptual) adalah representasi tingkat tinggi dari struktur basis data yang menggambarkan entitas, atribut, dan hubungan antar entitas tanpa memperhatikan aspek fisik atau teknis. Model ini biasanya divisualisasikan menggunakan ERD (Entity Relationship Diagram) untuk memberikan gambaran logis tentang bagaimana data disimpan dan dihubungkan.
        </div>
      </div>

      <div class="post">
        <div class="post-header">
          <div class="post-number">4</div>
          <h3>Apa itu Physical Model</h3>
        </div>
        <div class="post-content">
          Physical Model adalah representasi basis data pada level fisik, yaitu bagaimana data benar-benar disimpan di dalam sistem manajemen basis data (DBMS). Model ini memperhatikan aspek teknis seperti tipe data, indeks, partisi tabel, struktur penyimpanan, hingga optimasi kinerja.
        </div>
      </div>
    </div>
  </div>
</body>
</html>
