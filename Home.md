<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Agência Mundos Digitais — Escola e Estúdio Criativo</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet">

  <style>
    /* Nova paleta de cores com foco educacional-tecnológico */
    :root {
      --primary: #4A6CF7; /* Azul vibrante para tecnologia */
      --primary-light: #6A8AFF;
      --secondary: #00C9A7; /* Verde-água para inovação */
      --accent: #FF6B9D; /* Rosa para criatividade */
      --dark: #051025;
      --dark-light: #0F1A35;
      --text: #E8F1FF;
      --text-muted: #B6C3D9;
      --card-bg: rgba(255, 255, 255, 0.05);
      --card-border: rgba(255, 255, 255, 0.08);
      --gradient-primary: linear-gradient(135deg, var(--primary), var(--secondary));
      --gradient-dark: linear-gradient(180deg, var(--dark) 0%, var(--dark-light) 100%);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      background: var(--gradient-dark);
      color: var(--text);
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      line-height: 1.6;
      overflow-x: hidden;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 1.5rem;
    }

    /* Header */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 100;
      padding: 0.8rem 0;
      background: rgba(5, 16, 37, 0.85);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      display: flex;
      align-items: center;
      text-decoration: none;
      color: var(--text);
    }

    .logo {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      object-fit: cover;
      margin-right: 0.9rem;
      border: 2px solid var(--primary);
    }

    .brand-text {
      display: flex;
      flex-direction: column;
    }

    .brand-title {
      font-weight: 800;
      font-size: 1.15rem;
      letter-spacing: 0.3px;
      background: var(--gradient-primary);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .brand-sub {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .nav {
      display: flex;
      align-items: center;
      gap: 1.5rem;
    }

    .nav a {
      color: var(--text);
      text-decoration: none;
      font-weight: 600;
      padding: 0.5rem 1rem;
      border-radius: 8px;
      transition: all 0.3s ease;
      position: relative;
    }

    .nav a:hover {
      background: rgba(255, 255, 255, 0.05);
      color: var(--primary-light);
    }

    .nav a::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 50%;
      width: 0;
      height: 2px;
      background: var(--gradient-primary);
      transition: all 0.3s ease;
      transform: translateX(-50%);
    }

    .nav a:hover::after {
      width: 70%;
    }

    .btn-primary {
      background: var(--gradient-primary);
      color: white;
      padding: 0.6rem 1.2rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      transition: all 0.3s ease;
      box-shadow: 0 4px 15px rgba(74, 108, 247, 0.3);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(74, 108, 247, 0.4);
    }

    #menu-toggle {
      display: none;
      background: none;
      border: none;
      color: var(--primary);
      font-size: 1.6rem;
      cursor: pointer;
    }

    /* Hero Section */
    .hero {
      position: relative;
      padding: 8rem 0 6rem;
      overflow: hidden;
    }

    .hero-overlay {
      position: absolute;
      inset: 0;
      background: 
        radial-gradient(600px 300px at 10% 20%, rgba(74, 108, 247, 0.15), transparent 20%),
        radial-gradient(500px 250px at 90% 80%, rgba(0, 201, 167, 0.1), transparent 20%);
      pointer-events: none;
    }

    .hero-inner {
      display: flex;
      gap: 3rem;
      align-items: center;
    }

    .hero-left {
      flex: 1;
    }

    .hero-right {
      flex: 0 0 400px;
      display: flex;
      justify-content: flex-end;
    }

    .hero-title {
      font-family: 'Playfair Display', serif;
      font-size: 3.5rem;
      margin: 0 0 0.8rem;
      line-height: 1.1;
    }

    .hero-title span {
      background: var(--gradient-primary);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      position: relative;
    }

    .hero-title span::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 4px;
      background: var(--gradient-primary);
      border-radius: 2px;
    }

    .hero-sub {
      font-size: 1.2rem;
      margin: 0 0 1.5rem;
      color: var(--text-muted);
      font-weight: 600;
      max-width: 600px;
    }

    .hero-cta {
      font-size: 1.1rem;
      margin-bottom: 2rem;
      color: var(--text);
      max-width: 640px;
      line-height: 1.7;
    }

    .hero-actions {
      display: flex;
      gap: 1rem;
      align-items: center;
      flex-wrap: wrap;
    }

    .btn-cta {
      background: var(--gradient-primary);
      color: white;
      padding: 1rem 1.8rem;
      border-radius: 12px;
      text-decoration: none;
      font-weight: 700;
      transition: all 0.3s ease;
      box-shadow: 0 4px 15px rgba(74, 108, 247, 0.3);
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
    }

    .btn-cta:hover {
      transform: translateY(-3px);
      box-shadow: 0 8px 25px rgba(74, 108, 247, 0.4);
    }

    .btn-ghost {
      background: transparent;
      border: 2px solid rgba(255, 255, 255, 0.1);
      padding: 1rem 1.8rem;
      border-radius: 12px;
      color: var(--text);
      text-decoration: none;
      font-weight: 600;
      transition: all 0.3s ease;
    }

    .btn-ghost:hover {
      border-color: var(--primary);
      background: rgba(74, 108, 247, 0.05);
    }

    .card-glass {
      width: 100%;
      max-width: 380px;
      padding: 2rem;
      border-radius: 20px;
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(10px);
      border: 1px solid var(--card-border);
      box-shadow: 0 10px 30px rgba(4, 10, 20, 0.5);
      position: relative;
      overflow: hidden;
    }

    .card-glass::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 4px;
      background: var(--gradient-primary);
    }

    .card-glass h3 {
      margin: 0 0 0.8rem;
      font-size: 1.3rem;
      color: var(--secondary);
    }

    .card-glass p {
      color: var(--text-muted);
      margin-bottom: 1.5rem;
    }

    .card-link {
      font-weight: 700;
      color: var(--primary);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 0.5rem;
      transition: all 0.3s ease;
    }

    .card-link:hover {
      gap: 0.8rem;
      color: var(--primary-light);
    }

    /* Sections */
    section {
      padding: 6rem 0;
    }

    .section-title {
      font-size: 2.2rem;
      margin: 0 0 3rem;
      text-align: center;
      position: relative;
      color: var(--text);
    }

    .section-title::after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 80px;
      height: 4px;
      background: var(--gradient-primary);
      border-radius: 2px;
    }

    .grid {
      display: grid;
      gap: 2rem;
    }

    .services {
      grid-template-columns: repeat(3, 1fr);
    }

    .service {
      background: var(--card-bg);
      padding: 2rem;
      border-radius: 16px;
      border: 1px solid var(--card-border);
      transition: all 0.3s ease;
      position: relative;
      overflow: hidden;
    }

    .service::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 4px;
      background: var(--gradient-primary);
      transform: scaleX(0);
      transition: transform 0.3s ease;
    }

    .service:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
    }

    .service:hover::before {
      transform: scaleX(1);
    }

    .service-icon {
      font-size: 2.5rem;
      margin-bottom: 1rem;
      display: inline-block;
      background: var(--gradient-primary);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .service h3 {
      margin: 0 0 1rem;
      font-size: 1.3rem;
      color: var(--text);
    }

    .service p {
      color: var(--text-muted);
      margin: 0;
    }

    .project-list {
      grid-template-columns: repeat(3, 1fr);
    }

    .project {
      background: var(--card-bg);
      padding: 2rem;
      border-radius: 16px;
      border: 1px solid var(--card-border);
      transition: all 0.3s ease;
      text-align: center;
    }

    .project:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      border-color: var(--primary);
    }

    .project-thumb {
      font-size: 3rem;
      margin-bottom: 1rem;
      display: inline-block;
      background: var(--gradient-primary);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .project h4 {
      margin: 0.6rem 0 0.8rem;
      font-size: 1.2rem;
    }

    .project p {
      color: var(--text-muted);
      margin: 0;
    }

    .sobre .lead {
      font-size: 1.2rem;
      color: var(--text-muted);
      max-width: 900px;
      margin: 0 auto 3rem;
      text-align: center;
      line-height: 1.7;
    }

    .values {
      display: flex;
      gap: 2rem;
      margin-top: 2rem;
    }

    .values div {
      background: var(--card-bg);
      padding: 2rem;
      border-radius: 16px;
      flex: 1;
      border: 1px solid var(--card-border);
      transition: all 0.3s ease;
    }

    .values div:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
    }

    .values strong {
      display: block;
      margin-bottom: 0.8rem;
      font-size: 1.1rem;
      color: var(--secondary);
    }

    .values p {
      color: var(--text-muted);
      margin: 0;
    }

    /* Contato */
    .contato {
      text-align: center;
    }

    .contato p {
      margin-bottom: 2rem;
      color: var(--text-muted);
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
    }

    .contact-form {
      display: flex;
      flex-direction: column;
      gap: 1.2rem;
      max-width: 640px;
      margin: 0 auto;
    }

    .contact-form input,
    .contact-form textarea {
      padding: 1rem 1.2rem;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.1);
      background: rgba(255, 255, 255, 0.05);
      color: var(--text);
      font-family: 'Inter', sans-serif;
      font-size: 1rem;
      transition: all 0.3s ease;
    }

    .contact-form input:focus,
    .contact-form textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(74, 108, 247, 0.2);
    }

    .contact-form input::placeholder,
    .contact-form textarea::placeholder {
      color: rgba(255, 255, 255, 0.4);
    }

    .micro {
      color: var(--text-muted);
      margin-top: 2rem;
      font-size: 0.9rem;
    }

    .micro a {
      color: var(--primary-light);
      text-decoration: none;
    }

    .micro a:hover {
      text-decoration: underline;
    }

    /* Footer */
    .site-footer {
      padding: 3rem 0;
      text-align: center;
      color: var(--text-muted);
      border-top: 1px solid rgba(255, 255, 255, 0.05);
      background: rgba(5, 16, 37, 0.5);
    }

    /* Responsive */
    @media (max-width: 1024px) {
      .services {
        grid-template-columns: repeat(2, 1fr);
      }
      
      .project-list {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 900px) {
      .hero-inner {
        flex-direction: column-reverse;
      }
      
      .hero-right {
        width: 100%;
        justify-content: center;
        margin-bottom: 2rem;
      }
      
      .values {
        flex-direction: column;
      }
    }

    @media (max-width: 768px) {
      .services, .project-list {
        grid-template-columns: 1fr;
      }
      
      .hero-title {
        font-size: 2.8rem;
      }
      
      .section-title {
        font-size: 1.8rem;
      }
      
      #menu-toggle {
        display: inline-block;
      }
      
      .nav {
        display: none;
        position: fixed;
        top: 80px;
        left: 0;
        width: 100%;
        background: rgba(5, 16, 37, 0.95);
        backdrop-filter: blur(10px);
        flex-direction: column;
        padding: 2rem;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        z-index: 99;
      }
      
      .nav.active {
        display: flex;
      }
      
      .brand-title {
        font-size: 1rem;
      }
    }

    @media (max-width: 480px) {
      .hero-title {
        font-size: 2.2rem;
      }
      
      .hero-actions {
        flex-direction: column;
        align-items: stretch;
      }
      
      .btn-cta, .btn-ghost {
        text-align: center;
        justify-content: center;
      }
    }

    /* Animações suaves */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .service, .project, .values div {
      animation: fadeIn 0.6s ease forwards;
    }

    .service:nth-child(2), .project:nth-child(2), .values div:nth-child(2) {
      animation-delay: 0.1s;
    }

    .service:nth-child(3), .project:nth-child(3), .values div:nth-child(3) {
      animation-delay: 0.2s;
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#">
        <img src="Assets/Imagens/logo_circular.png" alt="Mundos Digitais" class="logo" onerror="this.style.display='none'">
        <div class="brand-text">
          <span class="brand-title">Mundos Digitais</span>
          <span class="brand-sub">Estúdio criativo • Oficina de Talentos</span>
        </div>
      </a>

      <nav class="nav" id="main-nav">
        <a href="#sobre">Sobre</a>
        <a href="#oferta">O que fazemos</a>
        <a href="#projetos">Projetos</a>
        <a href="#contato" class="btn-primary">Contato</a>
      </nav>

      <button id="menu-toggle" aria-label="Abrir menu">☰</button>
    </div>
  </header>

  <main>
    <section id="hero" class="hero">
      <div class="hero-overlay"></div>
      <div class="container hero-inner">
        <div class="hero-left">
          <h1 class="hero-title">Agência <span>Mundos Digitais</span></h1>
          <p class="hero-sub">Escola de Criação de Títulos · Estúdio de Vídeo‑Marketing e Info‑produtos · Marketing Digital</p>

          <p class="hero-cta">Unimos criatividade, técnica e estratégia para transformar ideias em projetos audiovisuais e produtos digitais impactantes.</p>

          <div class="hero-actions">
            <a href="#oferta" class="btn-cta">Conheça nossa oferta</a>
            <a href="#contato" class="btn-ghost">Agendar conversa</a>
          </div>
        </div>

        <div class="hero-right">
          <!-- área visual com cartão promocional -->
          <div class="card-glass">
            <h3>Oficina de Talentos</h3>
            <p>Programa contínuo de formação — práticas de criação, roteiro, edição, motion e distribuição.</p>
            <a href="#projetos" class="card-link">Explorar projetos →</a>
          </div>
        </div>
      </div>
    </section>

    <section id="oferta" class="container oferta">
      <h2 class="section-title">Nossa oferta</h2>
      <div class="grid services">
        <article class="service">
          <div class="service-icon">🎓</div>
          <h3>Escola de Criação de Títulos</h3>
          <p>Aulas práticas para criação de títulos, identidade visual e storytelling aplicado a vídeo e projetos editoriais.</p>
        </article>

        <article class="service">
          <div class="service-icon">🎥</div>
          <h3>Estúdio de Vídeo‑Marketing & Info‑produtos</h3>
          <p>Produção end‑to‑end: roteiro, filmagem, edição, motion e lançamento de infoprodutos.</p>
        </article>

        <article class="service">
          <div class="service-icon">📈</div>
          <h3>Marketing Digital</h3>
          <p>Estratégia de conteúdo, tráfego e funis para amplificar alcance e monetizar projetos criativos.</p>
        </article>
      </div>
    </section>

    <section id="projetos" class="container projetos">
      <h2 class="section-title">Projetos em destaque</h2>
      <div class="grid project-list">
        <div class="project">
          <div class="project-thumb">📺</div>
          <h4>Vitrine Educativa</h4>
          <p>Sequência de micro‑aulas e trailer para lançamento de curso online.</p>
        </div>

        <div class="project">
          <div class="project-thumb">🌐</div>
          <h4>Campanha Interativa</h4>
          <p>Série de vídeos e materiais digitais para campanha de impacto social.</p>
        </div>

        <div class="project">
          <div class="project-thumb">🎬</div>
          <h4>Product Launch</h4>
          <p>Estúdio e estratégia para lançamento de info‑produto com tráfego pago e orgânico.</p>
        </div>
      </div>
    </section>

    <section id="sobre" class="container sobre">
      <h2 class="section-title">Sobre nós</h2>
      <p class="lead">A Agência Mundos Digitais é um estúdio de criação e um espaço de formação que combina arte, tecnologia e metodologias aplicadas para capacitar criadores e instituições. Nossa Oficina de Talentos apoia iniciativas desde protótipos até lançamentos comerciais.</p>

      <div class="values">
        <div>
          <strong>Metodologias ativas</strong>
          <p>Aprender fazendo, com projetos reais e mentoria contínua.</p>
        </div>
        <div>
          <strong>Integração técnica</strong>
          <p>Produção audiovisual, motion design e marketing digital integrados.</p>
        </div>
        <div>
          <strong>Impacto criativo</strong>
          <p>Foco em cultura, educação e inovação social.</p>
        </div>
      </div>
    </section>

    <section id="contato" class="container contato">
      <h2 class="section-title">Vamos conversar?</h2>
      <p>Escreva para nós e conte sobre seu projeto.</p>

      <form id="contact-form" class="contact-form">
        <input type="text" name="nome" placeholder="Seu nome" required>
        <input type="email" name="email" placeholder="Seu e‑mail" required>
        <textarea name="mensagem" rows="4" placeholder="Conte sobre seu projeto" required></textarea>
        <button type="submit" class="btn-cta">Enviar mensagem</button>
      </form>

      <p class="micro">Email: <a href="mailto:contato@mundosdigitais.org">contato@mundosdigitais.org</a> • Instagram: <a href="https://instagram.com/mundosdigitais" target="_blank">@mundosdigitais</a></p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">© 2025 Agência Mundos Digitais — Oficina de Talentos</div>
  </footer>

  <script>
    // Menu toggle
    const toggle = document.getElementById('menu-toggle');
    const nav = document.getElementById('main-nav');
    if (toggle) {
      toggle.addEventListener('click', () => nav.classList.toggle('active'));
    }

    // Smooth scroll for internal links
    document.querySelectorAll('a[href^="#"]').forEach(a => {
      a.addEventListener('click', e => {
        const href = a.getAttribute('href');
        if (href.length > 1) {
          e.preventDefault();
          const el = document.querySelector(href);
          if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });
    });

    // Simple contact form handler (local only)
    const form = document.getElementById('contact-form');
    if (form) {
      form.addEventListener('submit', e => {
        e.preventDefault();
        const data = new FormData(form);
        // Apenas simulação local: mostrar alerta
        alert('Mensagem enviada! Obrigado, ' + (data.get('nome') || 'você') + '. Iremos responder em breve.');
        form.reset();
      });
    }

    // Adicionar animação de entrada para elementos ao rolar
    const observerOptions = {
      threshold: 0.1,
      rootMargin: '0px 0px -50px 0px'
    };

    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.style.opacity = '1';
          entry.target.style.transform = 'translateY(0)';
        }
      });
    }, observerOptions);

    // Observar elementos para animação
    document.querySelectorAll('.service, .project, .values div').forEach(el => {
      el.style.opacity = '0';
      el.style.transform = 'translateY(20px)';
      el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
      observer.observe(el);
    });
  </script>
</body>
</html>
