# portfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jansi Rani H | Junior Web Developer</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    header {
      position: sticky;
      top: 0;
      background: rgba(15, 23, 42, 0.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      z-index: 100;
    }

    .nav-container {
      max-width: 960px;
      margin: 0 auto;
      padding: 1rem 1.25rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .brand {
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--text);
    }

    nav {
      display: flex;
      gap: 1.25rem;
      flex-wrap: wrap;
      font-size: 0.95rem;
    }

    nav a {
      color: var(--muted);
    }

    nav a:hover {
      color: var(--accent);
      text-decoration: none;
    }

    main {
      max-width: 960px;
      margin: 0 auto;
      padding: 2rem 1.25rem 4rem;
    }

    .hero {
      padding: 2.5rem 0 2rem;
      border-bottom: 1px solid var(--border);
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 0.75rem;
    }

    .hero h1 {
      font-size: clamp(2rem, 4vw, 2.75rem);
      margin-bottom: 0.5rem;
    }

    .hero p {
      color: var(--muted);
      max-width: 720px;
      margin-bottom: 1rem;
    }

    .btn-row {
      display: flex;
      gap: 0.75rem;
      flex-wrap: wrap;
      margin-top: 1.25rem;
    }

    .btn {
      display: inline-block;
      padding: 0.6rem 1.15rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
    }

    .btn-primary {
      background: var(--accent);
      color: #0f172a;
    }

    .btn-primary:hover {
      opacity: 0.92;
      text-decoration: none;
    }

    .btn-outline {
      border: 1px solid var(--border);
      color: var(--text);
    }

    .btn-outline:hover {
      border-color: var(--accent);
      text-decoration: none;
    }

    section {
      padding: 2.5rem 0;
      border-bottom: 1px solid var(--border);
    }

    section:last-of-type {
      border-bottom: none;
    }

    h2 {
      font-size: 1.5rem;
      margin-bottom: 1.15rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.25rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem;
    }

    .card h3 {
      font-size: 1.1rem;
      margin-bottom: 0.35rem;
    }

    .tag {
      display: inline-block;
      font-size: 0.8rem;
      color: var(--accent);
      background: rgba(56, 189, 248, 0.12);
      padding: 0.15rem 0.6rem;
      border-radius: 6px;
      margin-bottom: 0.65rem;
    }

    .card p, .card li {
      color: var(--muted);
      font-size: 0.95rem;
    }

    ul {
      padding-left: 1.15rem;
      margin-top: 0.5rem;
    }

    .contact-list {
      list-style: none;
      padding-left: 0;
      display: grid;
      gap: 0.6rem;
    }

    .contact-list li {
      color: var(--text);
    }

    footer {
      text-align: center;
      padding: 1.75rem 1rem;
      color: var(--muted);
      font-size: 0.9rem;
      border-top: 1px solid var(--border);
    }
  </style>
</head>
<body>
  <header>
    <div class="nav-container">
      <a class="brand" href="#home">Jansi Rani H</a>
      <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#internships">Internships</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <!-- Home / Introduction -->
    <section id="home" class="hero">
      <span class="badge">Junior Web Developer • Fresher</span>
      <h1>Hi, I'm Jansi Rani H!</h1>
      <p>
        I'm a passionate Computer Science and Engineering student and aspiring Junior Web Developer.
        I have knowledge of HTML, CSS, Java, Python, and MySQL.
      </p>
      <p>
        I enjoy developing websites, exploring new technologies, and creating practical software solutions.
        I am looking for an opportunity to begin my career in the IT industry and improve my technical skills.
      </p>
      <div class="btn-row">
        <a class="btn btn-primary" href="#projects">View Projects</a>
        <a class="btn btn-outline" href="#contact">Get in Touch</a>
      </div>
    </section>

    <!-- About Me -->
    <section id="about">
      <h2>About Me</h2>
      <p style="color: var(--muted); margin-bottom: 0.85rem;">
        I am a Computer Science and Engineering student at Mangayarkarasi College of Engineering.
        I am interested in Web Development, Full Stack Development, and Software Engineering.
      </p>
      <p style="color: var(--muted); margin-bottom: 0.85rem;">
        I have worked on academic projects and gained exposure to Full Stack Development and UI/UX
        through internship experiences.
      </p>
      <p style="color: var(--muted);">
        My goal is to become a skilled software developer and contribute to innovative projects while
        continuously learning new technologies.
      </p>
    </section>

    <!-- Technical Skills -->
    <section id="skills">
      <h2>Technical Skills</h2>
      <div class="grid">
        <div class="card">
          <h3>Frontend</h3>
          <p>HTML, CSS</p>
        </div>
        <div class="card">
          <h3>Programming</h3>
          <p>Java, Python</p>
        </div>
        <div class="card">
          <h3>Database</h3>
          <p>MySQL</p>
        </div>
        <div class="card">
          <h3>Other Interests</h3>
          <p>UI/UX, Full Stack Development</p>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects">
      <h2>My Projects</h2>
      <div class="grid">
        <article class="card">
          <h3>AI Student Support Assistant</h3>
          <span class="tag">Python</span>
          <p>
            An AI-based student support application designed to answer college-related questions about
            syllabus, regulations, attendance, FAQs and notices.
          </p>
        </article>
        <article class="card">
          <h3>Golden Bakery World</h3>
          <span class="tag">HTML</span>
          <p>
            A bakery website designed to showcase bakery products, cakes, bread and business
            information with a simple user-friendly interface.
          </p>
        </article>
      </div>
    </section>

    <!-- Internship Experience -->
    <section id="internships">
      <h2>Internship Experience</h2>
      <div class="grid">
        <article class="card">
          <h3>Futurik – Full Stack Development</h3>
          <ul>
            <li>Learned Full Stack Development concepts.</li>
            <li>Gained exposure to web development workflows.</li>
          </ul>
        </article>
        <article class="card">
          <h3>Novitech – UI/UX</h3>
          <ul>
            <li>Learned UI/UX design fundamentals.</li>
          </ul>
        </article>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact">
      <h2>Contact Information</h2>
      <ul class="contact-list">
        <li><strong>Name:</strong> Jansi Rani H</li>
        <li><strong>Department:</strong> Computer Science and Engineering</li>
        <li><strong>College:</strong> Mangayarkarasi College of Engineering</li>
        <li><strong>Location:</strong> Tamil Nadu, India</li>
        <li><strong>Email:</strong> <a href="mailto:jansirani24062005@gmail.com">jansirani24062005@gmail.com</a></li>
        <li><strong>Phone:</strong> <a href="tel:6383671519">6383671519</a></li>
      </ul>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Jansi Rani H. All rights reserved.</p>
  </footer>
</body>
</html>
