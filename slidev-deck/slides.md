---
theme: default
title: SALQYN — Pitch Deck
info: |
  ## SALQYN · AI-managed smart-vending · Astana 2026
  Первый AI-managed smart-vending в Центральной Азии.
  Холодное. Рядом. Без касс. AI ведёт операционку — вы получаете процент.
canvasWidth: 1440
aspectRatio: 36/25
fonts:
  sans: 'Inter'
  mono: 'JetBrains Mono'
class: s1
layout: default
transition: fade
mdc: true
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">PITCH DECK · ASTANA 2026</div>
</div>

<div class="glow-1"></div>

<div class="stage">
  <div class="top-meta">
    <span>ASTANA</span>
    <span class="sep">·</span>
    <span>AI-MANAGED SMART-VENDING</span>
  </div>
  <div class="hero-num">20</div>
  <div class="seconds">СЕКУНД</div>
  <div class="tagline">
    Холодное. Рядом. Без касс.<br>
    <strong>AI ведёт операционку — вы получаете процент.</strong>
  </div>
</div>

<div class="deck-footer">
  <span>Первый AI-managed smart-vending в Центральной Азии</span>
  <span>01 / 14</span>
</div>

---
class: s2
layout: default
title: Problem
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">02 / 14 · PROBLEM</div>
</div>

<div class="body-stage">
  <div class="head">
    <span class="eyebrow">проблема</span>
    <h1>Микроточка теряет <span class="time">10–30%</span></h1>
    <p class="lede">Холодильник самообслуживания в БЦ или коливинге звучит просто. Но операционка съедает маржу: усушка и кражи на honest-системах, ручной учёт и заказы, списания просрочки. <strong>Без данных точка убыточна.</strong></p>
  </div>
  <div class="cards">
    <div class="card">
      <div class="num">01</div>
      <h3>Усушка и кражи</h3>
      <p>10–30% потерь на honest-системах без контроля доступа и сверки. Камера постфактум не возвращает товар.</p>
    </div>
    <div class="card">
      <div class="num">02</div>
      <h3>Ручная операционка</h3>
      <p>Заказы поставщику, инкассация, ротация просрочки — «на глаз». Час человека на каждую точку каждый день.</p>
    </div>
    <div class="card">
      <div class="num">03</div>
      <h3>Слепые продажи</h3>
      <p>Нет прогноза спроса → пустые полки в пик или списания на спаде. Деньги теряются с двух сторон.</p>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>Операционка, а не железо — вот где умирает маржа вендинга</span>
  <span>02 / 14</span>
</div>

---
class: s3
layout: default
title: Solution
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">03 / 14 · SOLUTION</div>
</div>

<div class="body-stage">
  <span class="eyebrow">решение</span>
  <h1>Открыл. Взял.<br>Kaspi QR. Ушёл.</h1>
  <p class="lede">Весовые полки фиксируют, что именно ты взял. Платёж — <code>Kaspi QR</code> на дверце, сумма подтягивается сама. Фискальный чек ОФД РК — в Kaspi. Без касс, без приложения, без выбора в интерфейсе. <strong>20 секунд от двери до чека.</strong></p>
  <div class="steps">
    <div class="step">
      <div class="ix">01 · open</div>
      <h3>Открой</h3>
      <p>Дверь открывается свободно. Весовые полки <code>HX711</code> фиксируют baseline.</p>
    </div>
    <div class="step">
      <div class="ix">02 · take</div>
      <h3>Возьми</h3>
      <p>Берёшь товар. Delta веса = что взято. Без распознавания лиц и камер-кассы.</p>
    </div>
    <div class="step">
      <div class="ix">03 · pay</div>
      <h3>Оплати</h3>
      <p>Скан <code>Kaspi QR</code> на дверце. Сумма уже посчитана. Подтверждаешь в один тап.</p>
    </div>
    <div class="step">
      <div class="ix">04 · take</div>
      <h3>Готово</h3>
      <p>Ушёл. Фискальный чек ОФД РК в Kaspi. Без касс, без app, без очереди.</p>
    </div>
  </div>
  <div class="summary">
    <div class="total"><span class="num">20s</span>от двери до чека</div>
    <div class="compare">vs <s>app + pre-auth холд Kaspi у Galmart</s> · <s>3–5 мин поход в магазин</s></div>
  </div>
</div>

<div class="deck-footer">
  <span>Самый короткий self-service flow на рынке Казахстана</span>
  <span>03 / 14</span>
</div>

---
class: s4
layout: default
title: Product
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">04 / 14 · PRODUCT</div>
</div>

<div class="body-stage">
  <span class="eyebrow">продукт · 3 слоя</span>
  <h1>Три слоя.<br>Один moat — AI-ops.</h1>
  <p class="lede">Железо считает, коммерция продаёт, <strong>AI ведёт операционку</strong>. Hardware и оплата воспроизводимы. Невоспроизводим — слой управления на Claude API.</p>
  <div class="pipeline">
    <div class="node">
      <div class="marker"></div>
      <div class="label">01 · hardware</div>
      <h3>Smart-shelf</h3>
      <p>ESP32 + HX711<br>load cells<br>весовые полки<br>+2…+8 °C</p>
    </div>
    <div class="node">
      <div class="marker"></div>
      <div class="label">02 · hardware</div>
      <h3>Учёт веса</h3>
      <p>delta веса = SKU<br>без камеры-кассы<br>без распознавания<br>локальная логика</p>
    </div>
    <div class="node">
      <div class="marker"></div>
      <div class="label">03 · commerce</div>
      <h3>Kaspi QR + ОФД</h3>
      <p>оплата в 1 скан<br>фискализация РК<br>чек в Kaspi<br>без pre-auth</p>
    </div>
    <div class="node">
      <div class="marker"></div>
      <div class="label">04 · commerce</div>
      <h3>Medusa.js</h3>
      <p>каталог + цены<br>остатки + заказы<br>open-source<br>zero lock-in</p>
    </div>
    <div class="node">
      <div class="marker"></div>
      <div class="label">05 · moat</div>
      <h3>AI-ops</h3>
      <p>Claude API<br>прогноз + заказ<br>цены + аномалии<br>авто-отчёты</p>
    </div>
  </div>
  <div class="summary">
    <p><strong>Слой 1 — Hardware:</strong> smart-shelf на весах. <strong>Слой 2 — Commerce:</strong> Medusa.js + Kaspi QR + ОФД РК. <strong>Слой 3 — AI-ops на Claude API:</strong> прогноз, ценообразование, детекция потерь — <code>это и есть ров</code>.</p>
    <div class="latency">AI-managed · первый в ЦА</div>
  </div>
  <div class="endpoints">
    <span class="lab">Юр. периметр РК</span>
    <code>ТОО · Kaspi QR-эквайринг · фискализация ОФД РК · ЗРК «О персональных данных» · договор размещения (не аренда)</code>
  </div>
</div>

<div class="deck-footer">
  <span>Железо воспроизводимо · операционка на Claude API — нет</span>
  <span>04 / 14</span>
</div>

---
class: s8
layout: default
title: AI-Ops
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">05 / 14 · AI-OPS</div>
</div>

<div class="body-stage">
  <span class="eyebrow">AI-операционка · moat</span>
  <h1>Operations на автопилоте.</h1>
  <p class="lede">Построено на <code>Claude API</code>. Четыре петли, которые человек не успевает крутить на каждой точке. Project Vend (Anthropic + Andon Labs) и бенчмарк Vending-Bench-2 — <strong>отраслевой референс жизнеспособности AI-вендинга, не партнёрство и не endorsement.</strong></p>
  <div class="modules">
    <div class="module">
      <div class="top">
        <div>
          <div class="name">Прогноз + автозаказ</div>
          <div class="role">forecast · replenishment</div>
        </div>
        <div class="ix">01</div>
      </div>
      <p><strong>Claude анализирует</strong> историю продаж, день недели, погоду → формирует заявку поставщику и план ротации. Меньше пустых полок и списаний.</p>
    </div>
    <div class="module">
      <div class="top">
        <div>
          <div class="name">Динамические цены</div>
          <div class="role">pricing</div>
        </div>
        <div class="ix">02</div>
      </div>
      <p><strong>Цены подстраиваются</strong> под спрос, срок годности и время суток. Скидка на короткий срок вместо списания. Маржа вверх, потери вниз.</p>
    </div>
    <div class="module">
      <div class="top">
        <div>
          <div class="name">Детекция аномалий</div>
          <div class="role">loss prevention</div>
        </div>
        <div class="ix">03</div>
      </div>
      <p><strong>Расхождение вес ↔ оплата</strong>, всплеск усушки, сбой полки → алерт оператору в реальном времени. Усушка не копится месяцами.</p>
    </div>
    <div class="module">
      <div class="top">
        <div>
          <div class="name">Поддержка + отчёты</div>
          <div class="role">support · reporting</div>
        </div>
        <div class="ix">04</div>
      </div>
      <p><strong>Бот отвечает</strong> клиенту и партнёру площадки. Недельный P&L и операционные сводки генерируются сами — партнёр видит прозрачный дашборд.</p>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>Claude API · Project Vend / Vending-Bench-2 — референс, не endorsement</span>
  <span>05 / 14</span>
</div>

---
class: s5
layout: default
title: Market
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">06 / 14 · MARKET</div>
</div>

<div class="todo-badge">TODO: цифры рынка — подтвердить источником</div>

<div class="body-stage">
  <div>
    <span class="eyebrow">рынок · Алматы → Астана</span>
    <h1>Стартуем в Астане.</h1>
    <p class="lede">Целимся в коворкинги, БЦ класса A, коливинги и IT-офисы 30–150 человек. Астана первой: столичный акселератор, пилоты с акиматом, бум коливингов и <strong>−30 °C зимой = спрос на «рядом»</strong>. Дальше — Алматы.</p>
  </div>
  <div class="center">
    <div class="hero-stat">
      <div class="v">0</div>
      <div class="lab">операторов AI-managed<br>smart-vending в&nbsp;Казахстане</div>
    </div>
    <div class="breakdown">
      <div class="row">
        <div class="ix">01</div>
        <div>
          <div class="name">Коворкинги</div>
          <div class="desc"><!-- TODO(основатель): впиши число + примеры локаций в Астане -->примеры локаций · уточнить</div>
        </div>
        <div class="v">—</div>
      </div>
      <div class="row">
        <div class="ix">02</div>
        <div>
          <div class="name">БЦ класса A</div>
          <div class="desc"><!-- TODO(основатель): впиши число БЦ класса A в Астане -->примеры локаций · уточнить</div>
        </div>
        <div class="v">—</div>
      </div>
      <div class="row">
        <div class="ix">03</div>
        <div>
          <div class="name">Коливинги + IT-офисы</div>
          <div class="desc"><!-- TODO(основатель): впиши число коливингов/офисов 30–150 чел -->примеры локаций · уточнить</div>
        </div>
        <div class="v">—</div>
      </div>
    </div>
  </div>
  <div class="urgency">
    <span class="lab">Astana-binding</span>
    <p><strong>Почему столица.</strong> Акселератор Astana Innovations, доступ к пилотам акимата, плотная сеть новых коливингов, суровая зима усиливает спрос на формат «холодное рядом». Конкурентов с AI-ops пока нет.</p>
  </div>
</div>

<div class="deck-footer">
  <span>SAM-цель — 20–30 точек в Астане за 18 месяцев · затем Алматы</span>
  <span>06 / 14</span>
</div>

---
class: s6
layout: default
title: Business Model
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">07 / 14 · BUSINESS MODEL</div>
</div>

<div class="body-stage">
  <span class="eyebrow">бизнес-модель</span>
  <h1>Не аренда — партнёрство.</h1>
  <p class="lede">Площадка не платит за железо и товар. Все риски — оборудование, кражи, налоги, просрочка — на нас. Партнёр получает % с оборота. Оплата клиента — <code>Kaspi QR</code>. <strong>0% риска. 5% выручки.</strong></p>
  <div class="grid">
    <div class="terms">
      <div class="term">
        <div class="key">Фиксированная аренда</div>
        <div class="val">— нет —</div>
      </div>
      <div class="term featured">
        <div class="key">% от GMV партнёру</div>
        <div class="val">5%</div>
      </div>
      <div class="term">
        <div class="key">Электричество</div>
        <div class="val">~500 ₸ / компенсация</div>
      </div>
      <div class="term">
        <div class="key">Оплата клиента</div>
        <div class="val">Kaspi QR + ОФД РК</div>
      </div>
      <div class="term">
        <div class="key">Срок пилота</div>
        <div class="val">3 мес + автопродление</div>
      </div>
      <div class="term">
        <div class="key">Отчётность партнёру</div>
        <div class="val">AI-дашборд online</div>
      </div>
    </div>
    <div class="calc">
      <div class="lab">Расчёт примера</div>
      <div class="gmv">При GMV <span class="num">140 000</span> ₸/мес</div>
      <div class="arrow">↓</div>
      <div class="partner-label">Партнёру / месяц</div>
      <div class="amount">7 500</div>
      <div class="amount-unit">тенге</div>
      <div class="formula">5% × 140 000 + 500 свет = 7 500 ₸</div>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>400 транз × 350 ₸ = 140 000 ₸ GMV/мес · пассивно для площадки</span>
  <span>07 / 14</span>
</div>

---
class: s7
layout: default
title: Unit Economics
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">08 / 14 · UNIT ECONOMICS</div>
</div>

<div class="todo-badge">TODO: CapEx/COGS — подставить реальные цифры</div>

<div class="body-stage">
  <span class="eyebrow">юнит-экономика · ₸</span>
  <h1>Экономика одной точки.</h1>
  <p class="lede">Главный рычаг — <strong>shrinkage</strong>. Весовой учёт + детекция аномалий на Claude API дают <code>&lt;2%</code> против 10–30% на honest-системах. Это и есть moat в цифрах. <strong>Числа ниже — модель, не факт.</strong></p>
  <div class="kpis">
    <div class="kpi featured">
      <div class="ix">Shrinkage с AI</div>
      <div class="v">&lt; 2<span class="small">%</span></div>
      <div class="lab">Весовой аудит + детекция аномалий vs 10–30% на honest-системах. Moat в одной метрике.</div>
    </div>
    <div class="kpi">
      <div class="ix">GMV / точка</div>
      <div class="v">140<span class="small">k ₸</span></div>
      <div class="lab">Цель M3 · 400 транз × 350 ₸. Модель, подтверждается пилотом.</div>
    </div>
    <div class="kpi">
      <div class="ix">Партнёру</div>
      <div class="v">5<span class="small">% GMV</span></div>
      <div class="lab">~7 500 ₸/мес при GMV 140k. Пассивно, без затрат площадки.</div>
    </div>
    <div class="kpi">
      <div class="ix">CapEx / payback</div>
      <div class="v">?<span class="small">мес</span></div>
      <div class="lab"><!-- TODO(основатель): впиши CapEx/точка (железо), COGS и payback -->Зависит от спецификации железа — впиши после первой сборки.</div>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>Moat = shrinkage &lt;2% · остальное — модель до пилота</span>
  <span>08 / 14</span>
</div>

---
class: s2
layout: default
title: Traction
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">09 / 14 · TRACTION</div>
</div>

<div class="todo-badge">TODO: LOI / статус ТОО — впиши реальное</div>

<div class="body-stage">
  <div class="head">
    <span class="eyebrow">трекшен · честно</span>
    <h1>Pre-revenue. <span class="time">M0</span></h1>
    <p class="lede">Мы на стадии прототипа. Выручки и подписанных точек ещё нет. Вот что есть и что дальше — <strong>без приукрашивания.</strong></p>
  </div>
  <div class="cards">
    <div class="card">
      <div class="num">01</div>
      <h3>Что готово</h3>
      <p><!-- TODO(основатель): уточни реальный статус прототипа -->Прототип weight-shelf (ESP32 + HX711), flow Kaspi QR, дизайн-система и бренд SALQYN.</p>
    </div>
    <div class="card">
      <div class="num">02</div>
      <h3>Что в работе</h3>
      <p><!-- TODO(основатель): впиши реальные LOI/переговоры и статус ТОО. НЕ выдумывай. -->Переговоры с площадками (LOI), регистрация ТОО — впиши фактический статус.</p>
    </div>
    <div class="card">
      <div class="num">03</div>
      <h3>Следующий шаг</h3>
      <p>Пилот: 1 точка в Астане (коворкинг / коливинг / акимат) → валидация спроса и shrinkage &lt;5% за 8 недель.</p>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>Честный pre-revenue · следующая веха — первый платящий пилот</span>
  <span>09 / 14</span>
</div>

---
class: s10
layout: default
title: Competition
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">10 / 14 · COMPETITION</div>
</div>

<div class="body-stage">
  <span class="eyebrow">конкуренция</span>
  <h1>Vending есть.<br>AI-ops — <span class="accent">нет</span>.</h1>
  <p class="lede">Конкуренты ставят железо и приложение. Никто не строит операционный слой. Наш ров — <strong>управление на Claude API</strong>: прогноз, цены, детекция потерь.</p>
  <div class="competition">
    <div class="comp">
      <div class="flag">KZ</div>
      <div class="name">Galmart 24/7</div>
      <div class="stat">Пилот Астана</div>
      <div class="stat-lab">trust + camera + app</div>
      <ul>
        <li class="no">Pre-auth холд Kaspi</li>
        <li class="no">Mobile app обязателен</li>
        <li class="no">Операционка — вручную</li>
      </ul>
    </div>
    <div class="comp">
      <div class="flag">KZ</div>
      <div class="name">Kit Shop / vendors</div>
      <div class="stat">Продают железо</div>
      <div class="stat-lab">не операторы сети</div>
      <ul>
        <li class="no">Нет своей сети</li>
        <li class="no">Нет AI-операционки</li>
        <li class="no">Нет данных по точкам</li>
      </ul>
    </div>
    <div class="comp">
      <div class="flag">INTL</div>
      <div class="name">Классический vending</div>
      <div class="stat">Автоматы</div>
      <div class="stat-lab">снеки + напитки</div>
      <ul>
        <li class="no">Нет свежей категории</li>
        <li class="no">Ручной учёт и заказ</li>
        <li class="no">Высокая усушка</li>
      </ul>
    </div>
    <div class="comp us">
      <div class="flag">KZ · WE</div>
      <div class="name">SALQYN</div>
      <div class="stat">First AI-managed</div>
      <div class="stat-lab">smart-vending в ЦА</div>
      <ul>
        <li>20s · Kaspi QR без app</li>
        <li>Weight-shelf, без pre-auth</li>
        <li>AI-ops на Claude API</li>
        <li>Shrinkage &lt;2%</li>
      </ul>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>Ров — операционка на Claude API, а не железо</span>
  <span>10 / 14</span>
</div>

---
class: s13
layout: default
title: Team
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">11 / 14 · TEAM</div>
</div>

<div class="todo-badge">TODO: имена и бэкграунд команды</div>

<div class="body-stage">
  <span class="eyebrow">команда · 3 человека</span>
  <h1>Кто строит SALQYN.</h1>
  <p class="lede">Маленькая команда, закрывающая три фронта: продукт и бизнес, железо и софт, операционка на земле. <strong>Имена и бэкграунд — впишет основатель.</strong></p>
  <div class="team">
    <div class="member featured">
      <div class="role">CEO · product + biz</div>
      <div class="name"><!-- TODO(основатель): впиши имя -->[Имя Фамилия]</div>
      <div class="focus">Стратегия, продажи площадкам, фандрейзинг</div>
      <ul>
        <li><!-- TODO: бэкграунд -->Бэкграунд — впиши</li>
        <li>Партнёрства и пилоты</li>
      </ul>
    </div>
    <div class="member">
      <div class="role">CTO · hardware + AI</div>
      <div class="name"><!-- TODO(основатель): впиши имя -->[Имя Фамилия]</div>
      <div class="focus">Smart-shelf, Medusa.js, AI-ops на Claude API</div>
      <ul>
        <li><!-- TODO: бэкграунд -->Бэкграунд — впиши</li>
        <li>ESP32 / HX711, бэкенд</li>
      </ul>
    </div>
    <div class="member">
      <div class="role">COO · operations</div>
      <div class="name"><!-- TODO(основатель): впиши имя -->[Имя Фамилия]</div>
      <div class="focus">Логистика, закуп, операционка точек</div>
      <ul>
        <li><!-- TODO: бэкграунд -->Бэкграунд — впиши</li>
        <li>Поставщики, ротация, инкассация</li>
      </ul>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>Продукт · железо+AI · операционка — три фронта, три человека</span>
  <span>11 / 14</span>
</div>

---
class: s9
layout: default
title: Roadmap
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">12 / 14 · ROADMAP</div>
</div>

<div class="body-stage">
  <span class="eyebrow">roadmap</span>
  <h1>От пилота к сети.</h1>
  <p class="lede">Ближний горизонт честный и измеримый: <code>1 точка</code> → <code>сеть в Астане</code> → <code>Алматы + готовая еда</code>. AI-ops включается с первого дня.</p>
  <div class="phases">
    <div class="phase">
      <div class="ix">фаза 1 · сейчас</div>
      <div class="period">M&nbsp;1–6</div>
      <div class="title">1 → 5 точек · Астана</div>
      <ul>
        <li>Smart-shelf + Kaspi QR + ОФД РК</li>
        <li>Базовый AI-ops: прогноз, отчёты</li>
        <li>Валидация shrinkage &lt;5%</li>
      </ul>
    </div>
    <div class="phase">
      <div class="ix">фаза 2 · M7–12</div>
      <div class="period">M&nbsp;7–12</div>
      <div class="title">10 → 15 точек · сеть</div>
      <ul>
        <li>Полный AI-ops: цены, автозаказ, аномалии</li>
        <li>Shrinkage &lt;2%, маржа +15–20%</li>
        <li>Сеть коливингов и БЦ Астаны</li>
      </ul>
    </div>
    <div class="phase">
      <div class="ix">фаза 3 · M13–18+</div>
      <div class="period">M&nbsp;13–18+</div>
      <div class="title">20–30+ · Алматы + food</div>
      <ul>
        <li>Экспансия в Алматы</li>
        <li>Готовая еда где shrinkage под контролем</li>
        <li>B2B white-label на AI-ops</li>
      </ul>
    </div>
  </div>
  <div class="timeline">
    <div class="seg-1"></div>
    <div class="seg-2"></div>
  </div>
</div>

<div class="deck-footer">
  <span>Пилот M1–6 → сеть Астаны M7–12 → Алматы + food M13–18+</span>
  <span>12 / 14</span>
</div>

---
class: s11
layout: default
title: Ask
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">13 / 14 · ASK</div>
</div>

<div class="todo-badge">TODO: сумма SAFE и cap</div>

<div class="body-stage">
  <span class="eyebrow">ask</span>
  <h1>Раунд <span class="accent">SAFE</span> + пилот.</h1>
  <p class="lede">Привлекаем SAFE на запуск сети из <code>5 точек за 6 месяцев</code> с полным AI-ops. Параллельно — пилот с акиматом и сетью коливингов Астаны.</p>
  <div class="ask">
    <div class="num-card featured">
      <div class="lab">Привлекаем · SAFE</div>
      <div class="v">?<span class="unit">₸ / $</span></div>
      <p><!-- TODO(основатель): впиши сумму раунда и cap. НЕ выдумывай. -->Сумма и cap — впиши после финмодели.</p>
    </div>
    <div class="num-card">
      <div class="lab">Use of funds</div>
      <div class="v">5<span class="unit">точек</span></div>
      <p>Железо 5× smart-shelf + товар + разработка AI-ops + операционка на 6 мес.</p>
    </div>
    <div class="num-card">
      <div class="lab">Пилот</div>
      <div class="v">90<span class="unit">дней</span></div>
      <p>Акимат + коливинг Астаны. 1 → 5 точек, валидация спроса и shrinkage.</p>
    </div>
  </div>
  <div class="closing">
    <div>
      <div class="lab">Что предлагаем</div>
      <div class="text">Холодное. Рядом. <strong>AI ведёт операционку.</strong></div>
    </div>
    <div class="arrow">→</div>
  </div>
</div>

<div class="deck-footer">
  <span>SAFE на 5 точек за 6 мес + пилот Акимат / коливинг Астаны</span>
  <span>13 / 14</span>
</div>

---
class: s12
layout: default
title: Contacts
---

<div class="chrome">
  <div class="wm">SALQYN<span class="triangle"></span></div>
  <div class="pg">14 / 14 · CONTACTS</div>
</div>

<div class="stage">
  <div class="top-meta">ASTANA · 2026 · LET'S TALK</div>
  <div class="triangle-big"></div>
  <div class="salkyn">SALQYN</div>
  <div class="promise"><span class="accent">Холодное.</span> Рядом. Без касс. AI ведёт операционку.</div>
  <div class="contacts">
    <div class="contact">
      <div class="lab">Сайт</div>
      <div class="val">salqyn.kz</div>
    </div>
    <div class="contact">
      <div class="lab">Deck online</div>
      <div class="val">luvor.github.io/salqyn-deck</div>
    </div>
    <div class="contact">
      <div class="lab">Email</div>
      <div class="val"><!-- TODO(основатель): впиши email -->hello@salqyn.kz</div>
    </div>
    <div class="contact">
      <div class="lab">Telegram</div>
      <div class="val"><!-- TODO(основатель): впиши telegram -->@salqyn</div>
    </div>
  </div>
</div>

<div class="deck-footer">
  <span>salqyn.kz · первый AI-managed smart-vending в ЦА</span>
  <span>END · 14 / 14</span>
</div>
