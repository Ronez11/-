<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Создание сайтов — Портфолио</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Rubik:wght@400;700&display=swap');

    :root {
      --bg1: #0f0f10;
      --bg2: #1a1b2a;
      --text: #e8ffff;
      --accent: #00f5ff;
      --accent-2: #00c8c8;
      --muted: #9edcdc;
      --card: rgba(0, 245, 255, 0.08);
      --card-hover: rgba(0, 245, 255, 0.16);
      --shadow: 0 10px 30px rgba(0, 245, 255, 0.15);
      --radius: 16px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Rubik', system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: linear-gradient(135deg, var(--bg1), var(--bg2));
      color: var(--text);
      line-height: 1.6;
      scroll-behavior: smooth;
      overflow-x: hidden;
      position: relative;
    }

    /* Анимированный фон (точечная сетка) */
    body::before {
      content: "";
      position: fixed; inset: 0;
      background: radial-gradient(circle, rgba(0,230,230,.12) 1px, transparent 1px);
      background-size: 48px 48px;
      animation: moveBg 24s linear infinite;
      z-index: 0;
      pointer-events: none;
    }

    /* Прогресс-бар скролла */
    .progress {
      position: fixed; top: 0; left: 0; height: 3px; width: 0;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      box-shadow: var(--shadow);
      z-index: 50;
    }

    header, section, footer, nav { position: relative; z-index: 1; }

    /* Навбар */
    nav {
      position: sticky; top: 0; backdrop-filter: saturate(180%) blur(10px);
      background: rgba(15,16,20,0.5);
      border-bottom: 1px solid rgba(0,245,255,0.15);
    }
    .nav-wrap { max-width: 1100px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; padding: 10px 16px; }
    .brand { font-weight: 700; letter-spacing: .5px; color: var(--accent); }
    .links a { color: var(--muted); text-decoration: none; margin-left: 14px; padding: 8px 12px; border-radius: 999px; transition: .25s; }
    .links a:hover, .links a:focus-visible { color: #001516; background: var(--accent); outline: none; }

    header {
      text-align: center; padding: 110px 20px 70px;
    }

    .title { font-size: clamp(28px, 6vw, 56px); font-weight: 800; color: var(--accent); animation: fadeDown 1.2s ease both; }
    .subtitle { font-size: clamp(16px, 2.6vw, 22px); color: var(--muted); margin-top: 12px; animation: fadeUp 1.2s ease .1s both; }

    /* Парящий анимированный акцент */
    .halo { position: absolute; inset: auto 0 -80px 0; margin: auto; width: min(720px, 90vw); height: 160px; filter: blur(60px); opacity: .5; background: radial-gradient(ellipse at center, var(--accent) 10%, transparent 60%); animation: float 6s ease-in-out infinite; z-index: 0; }

    section { max-width: 1100px; margin: 0 auto; padding: 70px 20px; }

    .reveal { opacity: 0; transform: translateY(40px); transition: .8s ease; }
    .reveal.show { opacity: 1; transform: translateY(0); }

    h2.section-title { font-size: clamp(20px, 3.5vw, 30px); margin-bottom: 26px; color: var(--accent); display: inline-flex; align-items: center; gap: 10px; }
    h2.section-title::after { content: ""; display: inline-block; width: 60px; height: 3px; border-radius: 3px; background: linear-gradient(90deg, var(--accent), var(--accent-2)); animation: grow 1s ease both; }

    /* Карточный стиль */
    .card { background: var(--card); border: 1px solid rgba(0,245,255,0.2); border-radius: var(--radius); box-shadow: var(--shadow); transition: .35s ease; }
    .card:hover { background: var(--card-hover); transform: translateY(-4px); box-shadow: 0 16px 40px rgba(0,245,255,.25); }

    .stack { display: grid; gap: 14px; justify-items: center; margin-bottom: 36px; }
    .stack .item { padding: 14px 20px; border-radius: 12px; font-weight: 700; letter-spacing: .4px; }
    .lvl-1 { background: var(--accent); color:#001012; }
    .lvl-2 { background: #05d6d6; color:#001012; }
    .lvl-3 { background: #059b9b; color:#eaffff; }
    .lvl-4 { background: #046363; color:#eaffff; }
    .lvl-5 { background: #033636; color: var(--accent); }

    .services { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px,1fr)); gap: 16px; }
    .services li { list-style: none; padding: 16px 18px; border-radius: 14px; background: var(--card); border: 1px solid rgba(0,245,255,.16); transition: .3s; position: relative; }
    .services li:hover { background: var(--card-hover); transform: translateY(-6px); box-shadow: 0 12px 30px rgba(0,245,255,.22); }

    /* Телеграм кнопка */
    .cta-wrap { display: flex; justify-content: center; margin-top: 32px; }
    .btn { width: 74px; height: 74px; display: grid; place-items: center; text-decoration: none; color:#001516; background: var(--accent); border-radius: 50%; box-shadow: 0 8px 26px rgba(0,245,255,.35); transition: transform .25s, box-shadow .25s, background .25s; position: relative; }
    .btn:hover { transform: scale(1.12); background: var(--accent-2); box-shadow: 0 16px 42px rgba(0,245,255,.55); }
    .btn i { font-size: 30px; }
    .btn:after { content: 'Telegram'; position: absolute; bottom: -38px; left: 50%; transform: translateX(-50%); font-size: 12px; color: var(--muted); opacity: .9; }
    .btn:focus-visible { outline: 3px solid var(--accent); outline-offset: 4px; }

    footer { text-align: center; padding: 56px 16px 28px; color: var(--muted); border-top: 1px solid rgba(0,245,255,.15); background: rgba(0,0,0,.25); }

    /* Кнопка наверх */
    #toTop { position: fixed; bottom: 22px; right: 22px; background: var(--accent); color:#001516; border: none; border-radius: 50%; width: 56px; height: 56px; font-size: 22px; cursor: pointer; opacity: 0; visibility: hidden; transition: .35s ease; box-shadow: 0 10px 28px rgba(0,245,255,.35); z-index: 10; }
    #toTop.show { opacity: 1; visibility: visible; transform: translateY(-4px); }
    #toTop:hover { background: var(--accent-2); transform: translateY(-6px) scale(1.06); box-shadow: 0 16px 40px rgba(0,245,255,.55); }

    /* Анимации */
    @keyframes moveBg { from { background-position: 0 0; } to { background-position: 100px 100px; } }
    @keyframes fadeDown { from {opacity:0; transform: translateY(-40px);} to {opacity:1; transform: translateY(0);} }
    @keyframes fadeUp { from {opacity:0; transform: translateY(40px);} to {opacity:1; transform: translateY(0);} }
    @keyframes grow { from {width:0;} to {width:60px;} }
    @keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }

    /* Предпочтение: без анимаций */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation: none !important; transition: none !important; }
    }

    /* Адаптив */
    @media (max-width: 640px) {
      .links { display: none; }
      .btn:after { display: none; }
    }
  </style>
</head>
<body>
  <div class="progress" id="progress"></div>
  <nav>
    <div class="nav-wrap">
      <div class="brand">WPDJWS</div>
      <div class="links">
        <a href="#stack">Стек</a>
        <a href="#services">Услуги</a>
        <a href="#contact">Контакты</a>
      </div>
    </div>
  </nav>

  <header id="top">
    <h1 class="title">Создаю сайты под ключ</h1>
    <p class="subtitle">Красиво, адаптивно и с любовью к деталям</p>
    <div class="halo" aria-hidden="true"></div>
  </header>

  <section id="stack" class="reveal">
    <h2 class="section-title">🧠 Пирамида технологий</h2>
    <div class="stack">
      <div class="item lvl-1 card">🧠 PHP + MySQL (бэкенд + БД)</div>
      <div class="item lvl-2 card">⚙️ React.js / Vue.js (SPA фреймворки)</div>
      <div class="item lvl-3 card">🛠️ JavaScript (нативный)</div>
      <div class="item lvl-4 card">🎨 CSS (анимации, адаптив, Flex/Grid)</div>
      <div class="item lvl-5 card">📄 HTML (структура страниц)</div>
    </div>
  </section>

  <section id="services" class="reveal">
    <h2 class="section-title">💼 Что я делаю</h2>
    <ul class="services">
      <li class="card">🔥 Лендинги, сайты-визитки</li>
      <li class="card">🛍️ Интернет-магазины (каталог, корзина, оплата)</li>
      <li class="card">📱 Адаптивный дизайн под все устройства</li>
      <li class="card">⚡ Быстрая загрузка и SEO оптимизация</li>
      <li class="card">🎨 Доработка и редизайн готовых сайтов</li>
      <li class="card">🔧 Поддержка и развитие проектов</li>
    </ul>
    <div class="cta-wrap">
      <a class="btn" href="https://t.me/wpdjws" target="_blank" aria-label="Написать в Telegram">
        <i class="fa-brands fa-telegram"></i>
      </a>
    </div>
  </section>

  <section id="contact" class="reveal">
    <h2 class="section-title">📬 Контакты</h2>
    <div class="card" style="padding:18px 20px;">
      <p>Пишите в Telegram: <a href="https://t.me/wpdjws" target="_blank" style="color: var(--accent); text-decoration: none;">@wpdjws</a></p>
      <p style="color:var(--muted); font-size:14px; margin-top:6px;">Отвечаю быстро, могу подсказать по проекту и срокам.</p>
    </div>
  </section>

  <footer>
    <span>© <span id="year"></span> WPDJWS — создание сайтов.</span>
  </footer>

  <button id="toTop" aria-label="Наверх" title="Наверх">↑</button>

  <script>
    // Год в футере
    document.getElementById('year').textContent = new Date().getFullYear();

    // IntersectionObserver для появления секций
    const io = new IntersectionObserver((entries) => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('show'); });
    }, { threshold: 0.15 });
    document.querySelectorAll('.reveal').forEach(el => io.observe(el));

    // Прогресс-бар скролла
    const progress = document.getElementById('progress');
    const onScroll = () => {
      const h = document.documentElement; const sc = h.scrollTop; const sh = h.scrollHeight - h.clientHeight;
      const pct = (sc / sh) * 100; progress.style.width = pct + '%';
    };
    document.addEventListener('scroll', onScroll, { passive: true });
    onScroll();

    // Кнопка наверх
    const toTop = document.getElementById('toTop');
    const showToTop = () => { if (window.scrollY > 450) toTop.classList.add('show'); else toTop.classList.remove('show'); };
    document.addEventListener('scroll', showToTop, { passive: true });
    showToTop();
    toTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

    // Лёгкий магнитный эффект для кнопки Telegram
    const btn = document.querySelector('.btn');
    const strength = 18; // px
    btn.addEventListener('mousemove', (e) => {
      const r = btn.getBoundingClientRect();
      const x = e.clientX - (r.left + r.width/2);
      const y = e.clientY - (r.top + r.height/2);
      btn.style.transform = `translate(${x/strength}px, ${y/strength}px) scale(1.06)`;
    });
    btn.addEventListener('mouseleave', () => { btn.style.transform = ''; });
  </script>
</body>
</html>
