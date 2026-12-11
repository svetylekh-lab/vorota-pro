<!DOCTYPE html>
<!-- saved from url=(0053)file:///D:/Documents/Downloads/vorota_site_final.html -->
<html lang="ru"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ворота PRO — откатные, распашные, секционные ворота под ключ в Москве и МО</title>
  <style>
    :root {
      --primary: #ff6b00;
      --dark: #1a1a1a;
      --gray: #333;
      --light: #f5f5f5;
      --white: #ffffff;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Segoe UI', Roboto, Arial, sans-serif; color: var(--dark); background: var(--light); line-height: 1.5; }
    a { text-decoration: none; color: inherit; }
    ul { list-style: none; }

    .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }

    header { background: var(--white); box-shadow: 0 2px 8px rgba(0,0,0,.06); position: sticky; top: 0; z-index: 1000; }
    .header-inner { display: flex; justify-content: space-between; align-items: center; height: 70px; }
    .logo { font-weight: 700; font-size: 1.4rem; color: var(--dark); }
    .header-right { display: flex; align-items: center; gap: 20px; }
    nav ul { display: flex; gap: 24px; }
    nav a:hover { color: var(--primary); }
    .call-btn { background: var(--primary); color: var(--white); padding: 10px 18px; border-radius: 6px; font-weight: 700; white-space: nowrap; }
    .call-btn:hover { background: #e05a00; }

    /* Hero */
    .hero { background: linear-gradient(rgba(26,26,26,.7), rgba(26,26,26,.7)), url('images/work1.jpg'); background-size: cover; background-position: center; color: var(--white); padding: 120px 0; text-align: center; }
    .hero h1 { font-size: 3rem; margin-bottom: 16px; line-height: 1.1; }
    .hero p { font-size: 1.2rem; margin-bottom: 32px; opacity: .9; }
    .btn { display: inline-block; background: var(--primary); color: var(--white); padding: 14px 30px; border-radius: 6px; font-weight: 600; transition: background .3s; }
    .btn:hover { background: #e05a00; }

    /* Sections */
    section { padding: 80px 0; }
    h2 { text-align: center; font-size: 2.2rem; margin-bottom: 56px; }

    /* Catalog grid */
    .catalog { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 30px; }
    .card { background: var(--white); border-radius: 12px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,.04); transition: transform .2s; }
    .card:hover { transform: translateY(-6px); }
    .card img { width: 100%; height: 220px; object-fit: cover; }
    .card-body { padding: 20px; }
    .card-title { font-weight: 700; margin-bottom: 8px; }
    .card-price { color: var(--primary); font-weight: 700; font-size: 1.1rem; margin: 8px 0 16px; }
    .card-desc { color: var(--gray); font-size: .95rem; margin-bottom: 16px; }

    /* Why us */
    .why-us { background: var(--dark); color: var(--white); }
    .why-us .container { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: center; }
    .stats { display: grid; gap: 20px; }
    .stat-item span { display: block; font-size: 2rem; font-weight: 700; color: var(--primary); }
    .stat-item small { color: #aaa; }
    .why-us img { border-radius: 12px; max-width: 100%; }

    /* Gallery */
    .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 20px; }
    .gallery-item { position: relative; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,.08); }
    .gallery-item img { width: 100%; height: 240px; object-fit: cover; display: block; transition: transform .3s; }
    .gallery-item:hover img { transform: scale(1.05); }
    .gallery-caption { position: absolute; left: 0; right: 0; bottom: 0; background: rgba(26,26,26,.75); color: var(--white); padding: 10px 14px; font-size: .95rem; }

    /* Process */
    .process { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 30px; text-align: center; }
    .step { background: var(--white); padding: 30px 20px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,.03); }
    .step-num { width: 48px; height: 48px; background: var(--primary); color: var(--white); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 16px; font-weight: 700; font-size: 1.1rem; }

    /* Reviews */
    .reviews { background: var(--white); }
    .review-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
    .review-card { background: #fafafa; padding: 24px; border-radius: 12px; border-left: 5px solid var(--primary); }
    .review-card p { margin-bottom: 16px; color: var(--gray); }
    .review-author { font-weight: 700; color: var(--dark); display: block; margin-top: 8px; }
    .review-city { color: var(--primary); font-size: .9rem; font-weight: 600; }

    /* Calculator */
    .calc-block { background: var(--white); }
    .calc-wrapper { max-width: 700px; margin: 0 auto; padding: 32px; border-radius: 16px; box-shadow: 0 8px 24px rgba(0,0,0,.08); background: #fff; }
    .calc-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px; }
    @media (max-width: 640px) { .calc-row { grid-template-columns: 1fr; } }
    .form-group { margin-bottom: 16px; }
    .form-group label { display: block; margin-bottom: 6px; font-weight: 600; }
    .form-group select, .form-group input, .form-group textarea { width: 100%; padding: 12px; border: 1px solid #ddd; border-radius: 8px; font: inherit; }
    #calc-result { margin-top: 20px; padding: 16px; background: #f9f9f9; border-radius: 8px; text-align: center; display: none; }
    #calc-result.visible { display: block; }
    #calc-result strong { color: var(--primary); font-size: 1.3rem; }
    .calc-note { margin-top: 12px; font-size: .9rem; color: var(--gray); text-align: center; }

    /* Form */
    .form-block { max-width: 600px; margin: 0 auto; background: var(--white); padding: 40px; border-radius: 16px; box-shadow: 0 8px 24px rgba(0,0,0,.08); }
    button[type="submit"] { width: 100%; background: var(--primary); color: var(--white); border: none; padding: 16px; border-radius: 8px; font-size: 1rem; font-weight: 700; cursor: pointer; transition: background .3s; }
    button[type="submit"]:hover { background: #e05a00; }

    /* Contacts info */
    .contacts-info { max-width: 600px; margin: 32px auto 0; text-align: center; font-size: 1.05rem; }
    .contacts-info p { margin: 6px 0; }

    footer { background: #000; color: #888; padding: 40px 0; text-align: center; font-size: .95rem; }

    @media (max-width: 768px) {
      .header-inner { flex-direction: column; align-items: stretch; height: auto; padding: 12px 0; }
      .header-right { flex-direction: column; align-items: stretch; margin-top: 12px; }
      nav ul { margin-top: 12px; justify-content: center; flex-wrap: wrap; gap: 14px; }
      .call-btn { text-align: center; }
      .why-us .container { grid-template-columns: 1fr; }
      .hero h1 { font-size: 2rem; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container header-inner">
      <a href="file:///D:/Documents/Downloads/vorota_site_final.html#" class="logo">ВОРОТА PRO</a>
      <div class="header-right">
        <nav>
          <ul>
            <li><a href="file:///D:/Documents/Downloads/vorota_site_final.html#catalog">Каталог</a></li>
            <li><a href="file:///D:/Documents/Downloads/vorota_site_final.html#gallery">Наши работы</a></li>
            <li><a href="file:///D:/Documents/Downloads/vorota_site_final.html#reviews">Отзывы</a></li>
            <li><a href="file:///D:/Documents/Downloads/vorota_site_final.html#calc">Калькулятор</a></li>
            <li><a href="file:///D:/Documents/Downloads/vorota_site_final.html#contacts">Контакты</a></li>
          </ul>
        </nav>
        <a href="tel:+79031194076" class="call-btn">📞 8-903-119-40-76</a>
      </div>
    </div>
  </header>

  <section class="hero">
    <div class="container">
      <h1>Ворота под ключ в Москве и Московской области: откатные, распашные, секционные</h1>
      <p>Профессиональный монтаж за 1 день. Гарантия до 5 лет. Бесплатный замер в Москве и МО.</p>
      <a href="file:///D:/Documents/Downloads/vorota_site_final.html#contacts" class="btn">Заказать расчёт</a>
    </div>
  </section>

  <section id="catalog">
    <div class="container">
      <h2>Популярные решения</h2>
      <div class="catalog">
        <article class="card">
          <img src="file:///D:/Documents/Downloads/images/work1.jpg" alt="Откатные ворота">
          <div class="card-body">
            <h3 class="card-title">Откатные ворота</h3>
            <p class="card-price">от 45 000 ₽</p>
            <p class="card-desc">Для частных домов и промышленных объектов. Автоматика в комплекте. Работаем в Москве и по всей Московской области.</p>
            <a href="file:///D:/Documents/Downloads/vorota_site_final.html#contacts" class="btn" style="padding: 8px 16px; font-size:.9rem;">Подробнее</a>
          </div>
        </article>
        <article class="card">
          <img src="file:///D:/Documents/Downloads/images/work2.jpg" alt="Распашные ворота">
          <div class="card-body">
            <h3 class="card-title">Распашные ворота</h3>
            <p class="card-price">от 32 000 ₽</p>
            <p class="card-desc">Классика для дачи и коттеджа. Прочные петли, антикоррозийное покрытие. Выезд инженера в Москве и МО.</p>
            <a href="file:///D:/Documents/Downloads/vorota_site_final.html#contacts" class="btn" style="padding: 8px 16px; font-size:.9rem;">Подробнее</a>
          </div>
        </article>
        <article class="card">
          <img src="file:///D:/Documents/Downloads/images/work3.jpg" alt="Секционные ворота">
          <div class="card-body">
            <h3 class="card-title">Секционные ворота</h3>
            <p class="card-price">от 58 000 ₽</p>
            <p class="card-desc">Идеально для гаража. Тепло- и шумоизоляция, плавный ход. Монтаж в день замера. Работаем в Москве и МО.</p>
            <a href="file:///D:/Documents/Downloads/vorota_site_final.html#contacts" class="btn" style="padding: 8px 16px; font-size:.9rem;">Подробнее</a>
          </div>
        </article>
        <article class="card">
          <img src="file:///D:/Documents/Downloads/images/work4.jpg" alt="Роллетные ворота">
          <div class="card-body">
            <h3 class="card-title">Роллетные ворота</h3>
            <p class="card-price">от 39 000 ₽</p>
            <p class="card-desc">Компактное решение для ограниченного пространства. Защита от взлома. Работаем в Клину, Москве и ближайших городах.</p>
            <a href="file:///D:/Documents/Downloads/vorota_site_final.html#contacts" class="btn" style="padding: 8px 16px; font-size:.9rem;">Подробнее</a>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section id="gallery" style="background: var(--white);">
    <div class="container">
      <h2>Наши работы в Москве и Московской области</h2>
      <div class="gallery">
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work1.jpg" alt="Откатные ворота с автоматикой">
          <div class="gallery-caption">Откатные ворота с автоматикой — частный дом (Клин)</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work2.jpg" alt="Распашные ворота — коттедж">
          <div class="gallery-caption">Распашные ворота с элементами ковки — коттедж (Солнечногорск)</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work3.jpg" alt="Секционные ворота — гараж">
          <div class="gallery-caption">Секционные ворота с утеплением — гараж (Дмитров)</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work4.jpg" alt="Роллетные ворота — склад">
          <div class="gallery-caption">Роллетные ворота — складской комплекс (Лобня)</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work5.jpg" alt="Промышленные ворота — база">
          <div class="gallery-caption">Промышленные ворота — производственная база (Клин)</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work6.jpg" alt="Монтаж и настройка автоматики">
          <div class="gallery-caption">Монтаж и настройка автоматики</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work7.jpg" alt="Откатные ворота — дача">
          <div class="gallery-caption">Откатные ворота с калиткой — дача (Истра)</div>
        </div>
        <div class="gallery-item">
          <img src="file:///D:/Documents/Downloads/images/work8.jpg" alt="Распашные ворота — частный дом">
          <div class="gallery-caption">Распашные ворота из профлиста — частный дом (Москва)</div>
        </div>
      </div>
    </div>
  </section>

  <section id="why-us" class="why-us">
    <div class="container">
      <div>
        <h2 style="color:var(--white); margin-bottom:32px;">Почему выбирают нас</h2>
        <div class="stats">
          <div class="stat-item"><span>с 2000 года</span><small>на рынке ворот</small></div>
          <div class="stat-item"><span>1 день</span><small>монтаж под ключ</small></div>
          <div class="stat-item"><span>5 лет</span><small>гарантия на работы</small></div>
          <div class="stat-item"><span>200+</span><small>объектов в год</small></div>
        </div>
      </div>
      <div style="text-align:center;">
        <img src="file:///D:/Documents/Downloads/images/work5.jpg" alt="Монтаж ворот">
      </div>
    </div>
  </section>

  <section id="reviews" class="reviews">
    <div class="container">
      <h2>Отзывы клиентов</h2>
      <div class="review-grid">
        <div class="review-card">
          <p>«Заказывали откатные ворота с автоматикой для дома в Клину. Замер сделали на следующий день, монтаж — за один день, как и обещали. Створка ходит мягко, пульт работает без нареканий. Рекомендую.»</p>
          <span class="review-author">Андрей С.</span>
          <span class="review-city">Клин</span>
        </div>
        <div class="review-card">
          <p>«Заказывал секционные ворота в гараж в Москве. Приехали в день обращения на замер, цена совпала с расчётом из калькулятора на сайте. Утеплили как надо, зимой в гараже стало заметно теплее. Спасибо команде!»</p>
          <span class="review-author">Дмитрий К.</span>
          <span class="review-city">Москва</span>
        </div>
        <div class="review-card">
          <p>«Ставили распашные ворота с калиткой на дачу. Порадовало покрытие — за два года ни ржавчины, ни перекосов. Периодически сами звонят и спрашивают, всё ли в порядке. Приятный сервис.»</p>
          <span class="review-author">Ольга М.</span>
          <span class="review-city">Истра</span>
        </div>
      </div>
    </div>
  </section>

  <section id="calc" class="calc-block">
    <div class="container">
      <h2>Калькулятор расчёта стоимости</h2>
      <div class="calc-wrapper">
        <div class="calc-row">
          <div class="form-group">
            <label for="calc-type">Тип ворот</label>
            <select id="calc-type">
              <option value="45000">Откатные — от 45 000 ₽</option>
              <option value="32000">Распашные — от 32 000 ₽</option>
              <option value="58000">Секционные — от 58 000 ₽</option>
              <option value="39000">Роллетные — от 39 000 ₽</option>
            </select>
          </div>
          <div class="form-group">
            <label for="calc-auto">Автоматика</label>
            <select id="calc-auto">
              <option value="0">Без автоматики</option>
              <option value="25000">С автоматикой (+25 000 ₽)</option>
            </select>
          </div>
        </div>
        <div class="calc-row">
          <div class="form-group">
            <label for="calc-width">Ширина проёма, м</label>
            <input type="number" id="calc-width" min="1" step="0.1" placeholder="4">
          </div>
          <div class="form-group">
            <label for="calc-height">Высота проёма, м</label>
            <input type="number" id="calc-height" min="1" step="0.1" placeholder="2.5">
          </div>
        </div>
        <button type="button" id="calc-btn" class="btn" style="width:100%;">Рассчитать стоимость</button>
        <div id="calc-result">
          Предварительная стоимость: <strong id="calc-price">—</strong>
          <p class="calc-note">Расчёт ориентировочный. Точную цену назовёт инженер после бесплатного замера — позвоните нам: 8-903-119-40-76.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="process">
    <div class="container">
      <h2>Как мы работаем</h2>
      <div class="process">
        <div class="step">
          <div class="step-num">1</div>
          <h3>Заявка</h3>
          <p>Оставьте номер — перезвоним за 15 минут.</p>
        </div>
        <div class="step">
          <div class="step-num">2</div>
          <h3>Замер</h3>
          <p>Выезд инженера и точные замеры проёма. Бесплатно в Москве и МО.</p>
        </div>
        <div class="step">
          <div class="step-num">3</div>
          <h3>Производство</h3>
          <p>Изготовление ворот на собственном производстве.</p>
        </div>
        <div class="step">
          <div class="step-num">4</div>
          <h3>Монтаж</h3>
          <p>Установка за 1 день и настройка автоматики. Гарантия до 5 лет.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="contacts">
    <div class="container">
      <h2>Оставьте заявку</h2>
      <div class="form-block">
        <form onsubmit="event.preventDefault(); alert('Спасибо! Мы перезвоним в течение 15 минут.');">
          <div class="form-group">
            <label for="name">Ваше имя</label>
            <input type="text" id="name" name="name" placeholder="Иван Иванов" required="">
          </div>
          <div class="form-group">
            <label for="phone">Телефон</label>
            <input type="tel" id="phone" name="phone" placeholder="8-903-119-40-76" required="">
          </div>
          <div class="form-group">
            <label for="type">Тип ворот</label>
            <select id="type" name="type">
              <option value="откатные">Откатные</option>
              <option value="распашные">Распашные</option>
              <option value="секционные">Секционные</option>
              <option value="роллетные">Роллетные</option>
            </select>
          </div>
          <div class="form-group">
            <label for="size">Размеры проёма (Ш×В), мм</label>
            <input type="text" id="size" name="size" placeholder="4000×2500">
          </div>
          <button type="submit" class="btn">Отправить заявку</button>
        </form>
      </div>

      <div class="contacts-info">
        <p><strong>Адрес:</strong> Клин, Волоколамское шоссе, 44</p>
        <p><strong>Телефон:</strong> <a href="tel:+79031194076" style="color:var(--primary); font-weight:700;">8-903-119-40-76</a></p>
        <p><strong>Email:</strong> <a href="mailto:vorotadveri00@mail.ru" style="color:var(--primary); font-weight:700;">vorotadveri00@mail.ru</a></p>
        <p>Работаем в Москве и по всей Московской области. Ежедневно с 9:00 до 20:00.</p>
      </div>
    </div>
  </section>

  <footer id="footer">
    <div class="container">
      <p>© 2026 ВОРОТА PRO. Все права защищены.</p>
      <p style="margin-top:8px;">
        <a href="tel:+79031194076" style="color:var(--primary);">8-903-119-40-76</a> |
        <a href="mailto:vorotadveri00@mail.ru" style="color:var(--primary);">vorotadveri00@mail.ru</a> |
        Клин, Волоколамское шоссе, 44
      </p>
    </div>
  </footer>

  <script>
    document.getElementById('calc-btn').addEventListener('click', function () {
      var type = parseFloat(document.getElementById('calc-type').value);
      var auto = parseFloat(document.getElementById('calc-auto').value);
      var w = parseFloat(document.getElementById('calc-width').value);
      var h = parseFloat(document.getElementById('calc-height').value);

      if (!w || !h || w <= 0 || h <= 0) {
        alert('Укажите ширину и высоту проёма.');
        return;
      }

      var area = w * h;
      var price = type + (area > 10 ? Math.round((area - 10) * 3500 / 500) * 500 : 0) + auto;
      price = Math.round(price / 500) * 500;

      var result = document.getElementById('calc-result');
      document.getElementById('calc-price').textContent = price.toLocaleString('ru-RU') + ' ₽';
      result.classList.add('visible');
    });
  </script>


</body></html>
[Ворота PRO — откатные, распашные, секционные ворота под ключ в Москве и МО.index.html.html](https://github.com/user-attachments/files/36214219/PRO.index.html.html)


<img width="3000" height="4000" alt="work7 jpg" src="https://github.com/user-attachments/assets/a4f3766c-1f83-4a04-8673-10cad35bc0a3" />
<img width="3000" height="4000" alt="work6 jpg" src="https://github.com/user-attachments/assets/3b992c6f-b3af-4914-ba6d-8bc41582f1c8" />

