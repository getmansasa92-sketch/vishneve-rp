# vishneve-rp
Офіційний RolePlay сервер Minecraft міста Вишневе. Поліція НПУ, кримінальні фракції, судова система, закони та реалістичний GTA RP стиль гри.
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <title>Vishneve RP — GTA Ukraine Style</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body{
      margin:0;
      font-family: Arial, sans-serif;
      background:#0a0d18;
      color:#eaeaea;
    }

    header{
      background: linear-gradient(90deg,#0f172a,#1e3a8a);
      padding:25px;
      text-align:center;
      font-size:26px;
      font-weight:bold;
      letter-spacing:1px;
      border-bottom:2px solid #3b82f6;
    }

    nav{
      display:flex;
      flex-wrap:wrap;
      justify-content:center;
      background:#0f172a;
      padding:10px;
      position:sticky;
      top:0;
      z-index:100;
    }

    nav a{
      color:white;
      text-decoration:none;
      padding:10px 14px;
      margin:5px;
      background:#1e293b;
      border-radius:10px;
      transition:0.2s;
      font-size:14px;
    }

    nav a:hover{
      background:#2563eb;
      transform:scale(1.05);
    }

    .hero{
      text-align:center;
      padding:60px 20px;
      background: radial-gradient(circle,#1e3a8a,#0a0d18);
    }

    .hero h1{
      font-size:40px;
      margin-bottom:10px;
    }

    .hero p{
      opacity:0.8;
    }

    section{
      max-width:1000px;
      margin:auto;
      padding:20px;
    }

    .card{
      background:#111827;
      padding:15px;
      margin:10px 0;
      border-radius:12px;
      border:1px solid #1f2937;
      box-shadow:0 0 10px rgba(37,99,235,0.1);
    }

    h2{
      color:#60a5fa;
      border-left:4px solid #3b82f6;
      padding-left:10px;
    }

    .grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:10px;
    }

    .badge{
      display:inline-block;
      padding:4px 8px;
      background:#2563eb;
      border-radius:6px;
      font-size:12px;
      margin:2px;
    }

    footer{
      text-align:center;
      padding:20px;
      background:#0f172a;
      margin-top:30px;
      font-size:12px;
      opacity:0.7;
    }
  </style>
</head>
<body>

<header>
  🚔 VISHNEVE ROLEPLAY — GTA UKRAINE STYLE
</header>

<nav>
  <a href="#info">Головна</a>
  <a href="#laws">Закони</a>
  <a href="#police">НПУ</a>
  <a href="#crime">Кримінал</a>
  <a href="#jobs">Роботи</a>
  <a href="#economy">Економіка</a>
  <a href="#map">Місто</a>
</nav>

<div class="hero">
  <h1>Ласкаво просимо в RP Вишневе</h1>
  <p>GTA Ukraine стиль • Minecraft сервер • Реалістичний RP світ</p>
</div>

<section id="info">
  <h2>📌 Інформація</h2>
  <div class="card">
    Це офіційний RP сервер міста Вишневе. Тут ти можеш стати поліцейським, бізнесменом або кримінальним авторитетом.
    Повний RolePlay режим обов’язковий.
  </div>
</section>

<section id="laws">
  <h2>⚖️ Закони сервера Вишневе RP</h2>
  <div class="card">
    <b>Основні правила RP:</b><br><br>
    <span class="badge">DM заборонено</span>
    <span class="badge">MG заборонено</span>
    <span class="badge">PG заборонено</span>
    <span class="badge">RK заборонено</span>
    <span class="badge">NonRP заборонено</span><br><br>

    <b>Пояснення:</b><br>
    • DM — вбивство без RP причини<br>
    • MG — використання OOC інформації в RP<br>
    • PG — нереалістичні дії (1 vs 5 і т.д.)<br>
    • RK — помста після смерті<br><br>

    <b>Додаткові закони:</b><br>
    • Заборонено стріляти в спавні<br>
    • Заборонено використання читів<br>
    • Обов’язковий адекватний RP чат<br>
    • Заборонено токсичність та OOC образи
  </div>
</section>

<section id="police">
  <h2>👮 НПУ — Коди, тен-коди та службова документація</h2>

  <div class="card">
    <b>🚨 ОСНОВНІ КОДИ</b><br><br>
    Код 1 — Стабільна обстановка<br>
    Код 2 — Підозріла особа біля/на території НПУ<br>
    Код 3 — Вивести сторонню особу з території НПУ<br>
    Код 4 — Введено особливий (військовий) стан<br>
    Код 5 — Загальне шикування (вказати місце)<br>
    Код 6 — Шикування старшого складу<br>
  </div>

  <div class="card">
    <b>📡 ТЕН-КОДИ</b><br><br>
    10-4 — Прийнято<br>
    10-9 — Повторіть<br>
    10-10 — Неможливо / Відмовлено<br>
    10-20 — Повідомте місцезнаходження<br>
    10-34 — Потрібна допомога<br>
  </div>

  <div class="card">
    <b>🚓 КОДИ ПАТРУЛЮВАННЯ</b><br><br>
    15-10 — Початок патрулювання<br>
    20-10 — Продовження патрулювання<br>
    30-10 — Завершення патрулювання<br><br>
    <i>Приклад:</i><br>
    15-10, склад: [Ім’я1, Ім’я2] | Код: 1<br>
    20-10, склад: [Ім’я1, Ім’я2] | Код: 1<br>
    30-10, склад: [Ім’я1, Ім’я2] | Код: 1
  </div>

  <div class="card">
    <b>⚖️ ЮРИДИЧНІ ТЕРМІНИ</b><br><br>
    Закон — нормативний акт<br>
    Конституція — основний закон держави<br>
    Кодекс — збірник норм<br>
    Правопорушення — порушення закону<br>
    Відповідальність — наслідки порушення<br>
    Ієрархія — службове підпорядкування<br>
    ІТТ — ізолятор тимчасового тримання<br>
    СІЗО — слідчий ізолятор<br>
    КУпАП — адмінкодекс<br>
    ККУ — кримінальний кодекс<br>
  </div>

  <div class="card">
    <b>👮 ПОЛІЦЕЙСЬКА ДІЯЛЬНІСТЬ</b><br><br>
    Затримання — обмеження свободи<br>
    Обшук — перевірка особи/майна<br>
    Арешт — утримання за рішенням<br>
    Допит — отримання інформації<br>
    Докази — факти провини або невинності<br>
  </div>

  <div class="card">
    <b>📌 СЛУЖБОВІ ПОНЯТТЯ</b><br><br>
    Субординація — підпорядкування<br>
    Наказ — обов’язкове розпорядження<br>
    Патруль — контроль території<br>
    Рапорт — службова доповідь<br>
    Інструктор — відповідальний за навчання<br>
  </div>

  <div class="card">
    <b>🪖 СУБОРДИНАЦІЯ ТА МОВА</b><br><br>
    Так — «Так точно»<br>
    Ні — «Ніяк ні»<br>
    Добре — «Слухаюсь»<br>
    Можна — «Дозвольте»<br>
    Не знаю — «Не володію інформацією»<br>
  </div>

  <div class="card">
    <b>⚖️ ДИСЦИПЛІНА</b><br><br>
    Попередження<br>
    Стягнення<br>
    Зниження звання<br>
    Відсторонення<br>
  </div>

  <div class="card">
    <b>🚨 ПРАВА МІРАНДИ</b><br><br>
    Ви маєте право зберігати мовчання... (повний текст RP прав)<br>
  </div>

  <div class="card">
    <b>📜 ПРИСЯГА ПОЛІЦЕЙСЬКОГО</b><br><br>
    Я, (ім’я), присягаю служити народу України, дотримуватись законів...
  </div>

  <div class="card">
    <b>📄 ПІДСТАВИ ДІЙ ПОЛІЦІЇ</b><br><br>
    Ст.10 — зупинка транспорту<br>
    Ст.11 — перевірка документів<br>
    Ст.12 — обшук<br><br>
    Поліцейський має право зупинки, перевірки та обшуку при наявності підстав.
  </div>
</section>

<section id="crime">
  <h2>🔫 Кримінал</h2>
  <div class="card">
    Банди • Мафії • Контрабанда • RP пограбування • Рейди
  </div>
</section>





<section id="map">
  <h2>🗺️ Місто Вишневе</h2>
  <div class="card">
    📍 Спавн<br>
    📍 Поліція<br>
    📍 Мерія<br>
    📍 Банк<br>
    📍 Лікарня<br>
    📍 Кримінальні райони
  </div>
</section>

<footer>
  © Vishneve RP — GTA Ukraine Style Server
<section id="constitution">
  <h2>📜 Конституція Подільського Краю</h2>
  <div class="card">
    <b>Основний закон RP держави:</b><br><br>

    <b>1. Загальні положення</b><br>
    • Подільський край є RP територією сервера Вишневе RP<br>
    • Усі гравці зобов’язані дотримуватись законів сервера<br>
    • Конституція має найвищу юридичну силу<br><br>

    <b>2. Права громадян</b><br>
    • Право на свободу слова в RP чаті<br>
    • Право на захист поліцією<br>
    • Право на чесний суд<br>
    • Право на працю та бізнес<br><br>

    <b>3. Обов’язки громадян</b><br>
    • Дотримання RP правил (DM, MG, PG заборонені)
    • Повага до адміністрації та поліції
    • Заборона порушення громадського порядку<br><br>

    <b>4. Влада</b><br>
    • Мерія — керує містом
    • НПУ — забезпечує порядок
    • Суд — розглядає порушення<br><br>

    <b>5. Покарання</b><br>
    • Штрафи RP Coin
    • Тюремне ув’язнення
    • Бан на сервері за тяжкі порушення
  </div>
</section>

<section id="court">
  <h2>🧑‍⚖️ Судова система Вишневе RP</h2>
  <div class="card">
    <b>👨‍⚖️ Учасники суду:</b><br>
    • Суддя — приймає рішення у справах<br>
    • Адвокат — захищає обвинуваченого<br>
    • Прокурор — звинувачує гравця<br>
    • Поліція — надає докази<br><br>

    <b>📁 Типи справ:</b><br>
    • Порушення RP правил (DM, MG, PG)<br>
    • Кримінальні справи (крадіжки, напади)<br>
    • Скарги на поліцію<br>
    • Спори між гравцями<br><br>

    <b>⚖️ Процес суду:</b><br>
    1. Відкриття справи<br>
    2. Надання доказів поліцією<br>
    3. Виступ адвоката<br>
    4. Виступ прокурора<br>
    5. Рішення судді<br><br>

    <b>📌 Можливі вироки:</b><br>
    • Штраф RP Coin<br>
    • Тюремне ув’язнення<br>
    • Бан на сервері<br>
    • Виправні роботи<br>
  </div>
</section>

</footer>

</body>
</html>
