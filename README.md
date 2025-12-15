<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Цветы с доставкой</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        
        body {
            color: #333;
            line-height: 1.5;
            background: #fff;
        }
        
        /* Шапка */
        header {
            background: white;
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 100;
        }
        
        .logo {
            font-size: 24px;
            color: #e91e63;
            font-weight: bold;
        }
        
        nav a {
            margin-left: 20px;
            text-decoration: none;
            color: #333;
        }
        
        /* Главный экран */
        .hero {
            margin-top: 80px;
            padding: 50px 5%;
            text-align: center;
            background: linear-gradient(135deg, #fff5f9 0%, #fff 100%);
        }
        
        .hero h1 {
            font-size: 36px;
            margin-bottom: 20px;
        }
        
        .hero-image {
            width: 100%;
            max-width: 800px;
            height: 300px;
            object-fit: cover;
            border-radius: 10px;
            margin: 30px auto;
            display: block;
        }
        
        /* Кнопка */
        .btn {
            background: #e91e63;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
            margin: 20px 0;
        }
        
        /* Каталог */
        .catalog {
            padding: 60px 5%;
            background: white;
        }
        
        .section-title {
            text-align: center;
            font-size: 28px;
            margin-bottom: 40px;
        }
        
        .flowers-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 25px;
        }
        
        .flower-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .flower-card:hover {
            transform: translateY(-5px);
        }
        
        .flower-img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .flower-info {
            padding: 20px;
        }
        
        .flower-price {
            color: #e91e63;
            font-size: 20px;
            font-weight: bold;
            margin: 10px 0;
        }
        
        /* Преимущества */
        .benefits {
            padding: 60px 5%;
            background: #f9f9f9;
        }
        
        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .benefit-item {
            text-align: center;
            padding: 20px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        /* Галерея */
        .gallery {
            padding: 60px 5%;
            background: white;
        }
        
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 30px;
        }
        
        .gallery-img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 8px;
        }
        
        /* Форма */
        .order-form {
            padding: 60px 5%;
            background: #f9f9f9;
        }
        
        .form-container {
            max-width: 500px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group input, 
        .form-group select, 
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }
        
        /* Подвал */
        footer {
            background: #333;
            color: white;
            padding: 40px 5%;
            text-align: center;
        }
    </style>
</head>
<body>
    <!-- Шапка -->
    <header>
        <div class="logo">🌸 Цветы с доставкой</div>
        <nav>
            <a href="#catalog">Букеты</a>
            <a href="#benefits">Преимущества</a>
            <a href="#order">Заказать</a>
        </nav>
        <div style="color: #e91e63; font-weight: bold;">+7 (800) 123-45-67</div>
    </header>

    <!-- Главный экран -->
    <section class="hero">
        <h1>Свежие цветы с доставкой за 90 минут</h1>
        <p>Более 1000 букетов в нашем каталоге. Доставим сегодня!</p>
        <img src="https://storage.florist.ru/f/get/supplier/269/products/2b/4c/_63d285b18d9a1c625bc4a508f8e7/6685582d014dc.jpg" 
             alt="Красивый букет роз" class="hero-image">
        <button class="btn" onclick="document.getElementById('catalog').scrollIntoView({behavior: 'smooth'})">
            Выбрать букет
        </button>
    </section>

    <!-- Каталог цветов -->
    <section id="catalog" class="catalog">
        <h2 class="section-title">Популярные букеты</h2>
        
        <div class="flowers-grid">
            <!-- Букет 1 -->
            <div class="flower-card">
                <img src="https://avatars.mds.yandex.net/get-mpic/4615396/2a000001929eaeddd141354ad1f6db5ee693/orig" 
                     alt="Белые хризантемы" class="flower-img">
                <div class="flower-info">
                    <h3>Белые хризантемы</h3>
                    <p>Нежные белые хризантемы в элегантной упаковке</p>
                    <div class="flower-price">1 800 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 2 -->
            <div class="flower-card">
                <img src="https://img.freepik.com/premium-photo/close-up-orange-rose-against-white-background_1048944-2847096.jpg?semt=ais_hybrid&w=740&q=80" 
                     alt="Смешанный букет" class="flower-img">
                <div class="flower-info">
                    <h3>Смешанный букет</h3>
                    <p>Яркая композиция из сезонных цветов</p>
                    <div class="flower-price">3 200 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 3 -->
            <div class="flower-card">
                <img src="https://cdn1.ozone.ru/s3/multimedia-1-c/7347786816.jpg" 
                     alt="Цветы в коробке" class="flower-img">
                <div class="flower-info">
                    <h3>Цветы в коробке</h3>
                    <p>Элегантная композиция в подарочной коробке</p>
                    <div class="flower-price">2 900 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 4 -->
            <div class="flower-card">
                <img src="https://santreyd.ru/upload/iblock/bc9/bc90c390db0061ca86fc935042953ec1.jpg" 
                     alt="Пионы" class="flower-img">
                <div class="flower-info">
                    <h3>Пионы в вазе</h3>
                    <p>Пышные пионы в стеклянной вазе</p>
                    <div class="flower-price">3 500 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 5 -->
            <div class="flower-card">
                <img src="https://cdn1.ozone.ru/s3/multimedia-1-6/7341139626.jpg" 
                     alt="Тюльпаны" class="flower-img">
                <div class="flower-info">
                    <h3>Тюльпаны (25 шт)</h3>
                    <p>Свежие тюльпаны разных оттенков</p>
                    <div class="flower-price">1 900 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 6 -->
            <div class="flower-card">
                <img src="https://avatars.mds.yandex.net/get-mpic/3912211/2a0000018ef73286bd442244f3e919c858e4/orig" 
                     alt="Розовые розы" class="flower-img">
                <div class="flower-info">
                    <h3>Розовые розы</h3>
                    <p>15 нежных розовых роз в упаковке</p>
                    <div class="flower-price">2 500 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 7 -->
            <div class="flower-card">
                <img src="https://i.pinimg.com/736x/df/5e/a9/df5ea904d599d71e88616c97c55e28c9.jpg" 
                     alt="Летний букет" class="flower-img">
                <div class="flower-info">
                    <h3>Летний букет</h3>
                    <p>Светлая композиция из полевых цветов</p>
                    <div class="flower-price">2 100 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
            
            <!-- Букет 8 -->
            <div class="flower-card">
                <img src="https://ireland.apollo.olxcdn.com/v1/files/lcuc8g0s2n1f3-UA/image;s=785x664" 
                     alt="Экзотические цветы" class="flower-img">
                <div class="flower-info">
                    <h3>Экзотический букет</h3>
                    <p>Необычные цветы для особого случая</p>
                    <div class="flower-price">4 200 ₽</div>
                    <button class="btn" style="width: 100%; padding: 10px;">Добавить в корзину</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Преимущества -->
    <section id="benefits" class="benefits">
        <h2 class="section-title">Наши преимущества</h2>
        
        <div class="benefits-grid">
            <div class="benefit-item">
                <img src="https://static.insales-cdn.com/files/1/7346/11812018/original/dostavka.png" 
                     alt="Доставка" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                <h3>Быстрая доставка</h3>
                <p>Доставим за 90 минут в любую точку города</p>
            </div>
            
            <div class="benefit-item">
                <img src="https://www.artfloral.ru/design/work_2/images/quality.png" 
                     alt="Свежие цветы" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                <h3>Свежие цветы</h3>
                <p>Гарантия свежести 24 часа</p>
            </div>
            
            <div class="benefit-item">
                <img src="https://img.joomcdn.net/ca52e8ac2ba6ab211fe5a564dbe4ceb8643040ef_original.jpeg" 
                     alt="Подарочная упаковка" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                <h3>Подарочная упаковка</h3>
                <p>Бесплатная красивая упаковка для каждого букета</p>
            </div>
            
            <div class="benefit-item">
                <img src="https://i.pinimg.com/236x/81/65/82/81658244b5f113c05ac5f0750bd323b1.jpg" 
                     alt="Круглосуточная доставка" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                <h3>24/7</h3>
                <p>Работаем и доставляем круглосуточно</p>
            </div>
        </div>
    </section>

    <!-- Галерея работ -->
    <section class="gallery">
        <h2 class="section-title">Наши работы</h2>
        
        <div class="gallery-grid">
            <img src="https://i.pinimg.com/videos/thumbnails/originals/45/ee/03/45ee03a5690b482d008dbc214d76f87e.0000000.jpg" 
                 alt="Букет 1" class="gallery-img">
            <img src="https://gde.ru/images/img_ru/700/59/b5/59b56cf17cbe0ce0ff6116420fd1f4dd.webp" 
                 alt="Букет 2" class="gallery-img">
            <img src="https://stavropol-flowers.ru/upload/iblock/739/61imnxddjy2eikpa5gnb47plev7uu2dv.jpeg" 
                 alt="Букет 3" class="gallery-img">
            <img src="https://i.pinimg.com/736x/ac/49/ae/ac49aed8ba63f6ba9fe19c03836349ad.jpg" 
                 alt="Букет 4" class="gallery-img">
            <img src="https://avatars.mds.yandex.net/i?id=54b44aa6939193514dcb698189cef0c4_l-5218867-images-thumbs&n=13" 
                 alt="Букет 5" class="gallery-img">
            <img src="https://i.pinimg.com/originals/de/1d/a8/de1da889911379dcab315b4a973615bf.jpg" 
                 alt="Букет 6" class="gallery-img">
        </div>
    </section>

    <!-- Форма заказа -->
    <section id="order" class="order-form">
        <h2 class="section-title">Заказать доставку цветов</h2>
        
        <div class="form-container">
            <div class="form-group">
                <input type="text" placeholder="Ваше имя">
            </div>
            
            <div class="form-group">
                <input type="tel" placeholder="Телефон">
            </div>
            
            <div class="form-group">
                <select>
                    <option>Выберите букет</option>
                    <option>Белые хризантемы - 1 800 ₽</option>
                    <option>Смешанный букет - 3 200 ₽</option>
                    <option>Цветы в коробке - 2 900 ₽</option>
                    <option>Пионы в вазе - 3 500 ₽</option>
                </select>
            </div>
            
            <div class="form-group">
                <input type="text" placeholder="Адрес доставки">
            </div>
            
            <div class="form-group">
                <textarea placeholder="Пожелания к заказу" rows="3"></textarea>
            </div>
            
            <button class="btn" style="width: 100%;">Заказать доставку</button>
        </div>
    </section>

    <!-- Подвал -->
    <footer>
        <p style="font-size: 20px; margin-bottom: 10px;">🌸 Цветы с доставкой</p>
        <p>+7 (800) 123-45-67 | Работаем круглосуточно</p>
        <p style="margin-top: 20px;">© 2023 Все права защищены</p>
    </footer>

    <script>
        // Обработка кнопок "Добавить в корзину"
        document.querySelectorAll('.flower-card .btn').forEach(button => {
            button.addEventListener('click', function() {
                const flowerName = this.parentElement.querySelector('h3').textContent;
                const originalText = this.textContent;
                
                this.textContent = 'Добавлено ✓';
                this.style.background = 'green';
                
                setTimeout(() => {
                    this.textContent = originalText;
                    this.style.background = '#e91e63';
                }, 2000);
            });
        });
        
        // Обработка формы заказа
        document.querySelector('.order-form .btn').addEventListener('click', function() {
            const name = document.querySelector('.order-form input[type="text"]').value;
            const phone = document.querySelector('.order-form input[type="tel"]').value;
            
            if (name && phone) {
                alert(`Спасибо за заказ, ${name}! Мы свяжемся с вами по номеру ${phone} в течение 10 минут.`);
                document.querySelector('.form-container').reset();
            } else {
                alert('Пожалуйста, заполните имя и телефон');
            }
        });
    </script>
</body>
</html>
