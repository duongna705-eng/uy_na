<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dương Thị Uy Na — Web Profile</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #f5f7fb;
      color: #1e293b;
      line-height: 1.6;
      padding: 40px 16px;
    }
    .container {
      max-width: 720px;
      margin: 0 auto;
      background: #fff;
      border-radius: 16px;
      padding: 36px;
      box-shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
    }
    header { margin-bottom: 28px; }
    h1 { font-size: 2rem; color: #0f172a; }
    .role { color: #2563eb; font-weight: 600; margin-top: 4px; }
    .bio { margin-top: 12px; color: #475569; }
    section { margin-top: 28px; }
    h2 { font-size: 1.15rem; margin-bottom: 12px; color: #0f172a; }
    .skills { display: flex; flex-wrap: wrap; gap: 8px; }
    .tag {
      background: #eff6ff;
      color: #1d4ed8;
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.9rem;
    }
    .project {
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 12px;
    }
    .project h3 { font-size: 1rem; color: #0f172a; }
    .project p { font-size: 0.92rem; color: #475569; margin-top: 4px; }
    .contact a {
      display: inline-block;
      margin-right: 16px;
      color: #2563eb;
      text-decoration: none;
      font-weight: 500;
    }
    .contact a:hover { text-decoration: underline; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Nguyễn Minh Anh</h1>
      <div class="role">Product Designer / Frontend Developer</div>
      <p class="bio">Mình thích tạo ra các sản phẩm số gọn gàng, dễ dùng và giải quyết đúng bài toán thực tế.</p>
    </header>

    <section>
      <h2>Kỹ năng</h2>
      <div class="skills">
        <span class="tag">UI/UX Design</span>
        <span class="tag">HTML / CSS</span>
        <span class="tag">JavaScript</span>
        <span class="tag">Figma</span>
      </div>
    </section>

    <section>
      <h2>Dự án nổi bật</h2>
      <div class="project">
        <h3>Dự án 01 — Tên dự án</h3>
        <p>Mô tả ngắn gọn mục tiêu, vai trò của bạn và kết quả đạt được.</p>
      </div>
      <div class="project">
        <h3>Dự án 02 — Tên dự án</h3>
        <p>Mô tả ngắn gọn công cụ sử dụng và điểm nổi bật của sản phẩm.</p>
      </div>
    </section>

    <section class="contact">
      <h2>Liên hệ</h2>
      <a href="mailto:email@example.com">Email</a>
      <a href="https://linkedin.com" target="_blank">LinkedIn</a>
      <a href="https://github.com" target="_blank">GitHub</a>
    </section>
  </div>
</body>
</html>
