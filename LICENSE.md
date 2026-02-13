<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>💎 Донаты для игры | VIP статусы</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
        }

        body {
            background: linear-gradient(145deg, #0b0c1a 0%, #1a1f35 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 16px;
        }

        .donate-card {
            max-width: 960px;
            width: 100%;
            background: rgba(18, 22, 48, 0.85);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(120, 140, 255, 0.25);
            border-radius: 48px 48px 40px 40px;
            box-shadow: 0 30px 50px rgba(0, 0, 0, 0.7), 0 0 0 2px rgba(170, 120, 255, 0.1) inset;
            padding: 32px 28px;
            transition: all 0.2s;
        }

        /* голова */
        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .game-title {
            font-size: 2.4rem;
            font-weight: 800;
            background: linear-gradient(135deg, #ffd966, #b794f4, #7b9eff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: 2px;
            text-shadow: 0 0 10px #7f6eff;
        }

        .sub {
            color: #a9b7e0;
            font-size: 1.1rem;
            margin-top: 8px;
            border-bottom: 1px dashed #3e4a7a;
            padding-bottom: 16px;
            display: inline-block;
        }

        /* сетка привилегий */
        .vip-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 24px;
            margin: 40px 0 30px;
        }

        .vip-item {
            flex: 1 1 200px;
            min-width: 200px;
            background: linear-gradient(165deg, #13182e, #1d2448);
            border-radius: 32px;
            padding: 28px 18px 22px;
            text-align: center;
            border: 1px solid rgba(200, 180, 255, 0.2);
            box-shadow: 0 15px 25px -8px #030414, 0 0 0 1px #2f3b70 inset;
            transition: transform 0.15s ease, box-shadow 0.2s;
            cursor: pointer;
            position: relative;
        }

        .vip-item:hover {
            transform: translateY(-6px);
            box-shadow: 0 25px 30px -10px #000, 0 0 0 2px #7f92ff inset;
            border-color: #7389ff;
        }

        /* особый стиль для Epstein (самый дорогой) */
        .vip-item.epstein-glow {
            background: linear-gradient(165deg, #221c3a, #2c2355);
            border: 1px solid #cc88ff;
            box-shadow: 0 0 20px #b77eff, 0 0 0 1px #c08aff inset;
        }

        .vip-item.epstein-glow .price {
            color: #ffbe5c;
            text-shadow: 0 0 5px orange;
        }

        .vip-badge {
            display: inline-block;
            font-weight: 800;
            font-size: 1.5rem;
            letter-spacing: 1px;
            background: #283153;
            padding: 6px 18px;
            border-radius: 60px;
            color: #eef3ff;
            box-shadow: 0 6px 0 #0f1429;
            margin-bottom: 16px;
            border: 1px solid #6175b0;
        }

        .price {
            font-size: 2.4rem;
            font-weight: 800;
            color: #fff3bf;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
            margin: 10px 0 8px;
        }

        .price span {
            font-size: 1.3rem;
            color: #8f9ed4;
            font-weight: 500;
            align-self: flex-end;
            margin-bottom: 5px;
        }

        .rub-symbol {
            font-size: 2rem;
            color: #b1c3ff;
        }

        .donate-btn {
            background: #3f4e8c;
            border: none;
            color: white;
            font-weight: 700;
            font-size: 1.15rem;
            padding: 12px 25px;
            border-radius: 40px;
            width: 100%;
            max-width: 180px;
            margin: 16px auto 0;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            box-shadow: 0 6px 0 #1d2448, 0 4px 15px #00000070;
            transition: 0.05s linear;
            border: 1px solid #8092dd;
            cursor: pointer;
        }

        .donate-btn:active {
            transform: translateY(5px);
            box-shadow: 0 2px 0 #1d2448;
        }

        .vip-item:hover .donate-btn {
            background: #5c72c0;
            border-color: #c6d2ff;
        }

        /* особые иконки */
        .vip-icon {
            font-size: 2.8rem;
            line-height: 1;
            margin-bottom: 5px;
            filter: drop-shadow(0 4px 4px black);
        }

        /* корзина/итог */
        .donate-summary {
            background: #0e1129cc;
            border-radius: 60px;
            padding: 24px 30px;
            margin-top: 20px;
            border: 2px solid #3d4e90;
            backdrop-filter: blur(8px);
            display: flex;
            flex-direction: row;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 20px;
        }

        .total-display {
            display: flex;
            align-items: baseline;
            flex-wrap: wrap;
            gap: 10px 20px;
            font-weight: 700;
        }

        .total-label {
            color: #b7c3f0;
            font-size: 1.3rem;
            letter-spacing: 1px;
        }

        .total-amount {
            background: #1f274e;
            padding: 10px 30px;
            border-radius: 60px;
            font-size: 2.2rem;
            color: #f7e05e;
            border: 2px solid #7689dc;
        }

        .total-amount small {
            font-size: 1.2rem;
            color: #99abec;
        }

        .action-buttons {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .action-btn {
            background: #262f57;
            border: 2px solid #6273b0;
            color: white;
            padding: 12px 24px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            display: flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            transition: 0.15s;
            box-shadow: 0 5px 0 #12162c;
        }

        .action-btn:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #12162c;
        }

        .action-btn.reset {
            background: #3b2f4b;
            border-color: #a377b0;
        }

        .action-btn.pay {
            background: #3f6b4b;
            border-color: #6fda8b;
            box-shadow: 0 5px 0 #1b3f23;
        }

        .info-message {
            color: #b3c2ff;
            font-size: 1rem;
            margin-top: 20px;
            text-align: center;
            border-top: 1px dashed #414d82;
            padding-top: 20px;
        }

        .info-message i {
            font-style: normal;
            background: #20284d;
            padding: 4px 14px;
            border-radius: 30px;
        }

        .click-hint {
            color: #cbb2ff;
            font-size: 0.9rem;
            margin-top: 8px;
            opacity: 0.7;
        }
    </style>
</head>
<body>
    <div class="donate-card">
        <div class="header">
            <div class="game-title">⚡ LEGENDARY ARENA ⚡</div>
            <div class="sub">Поддержи проект — получи особые привилегии</div>
        </div>

        <!-- VIP карточки (данные из описания) -->
        <div class="vip-grid">
            <!-- VIP+ 75 руб -->
            <div class="vip-item" data-price="75" data-name="VIP+">
                <div class="vip-icon">👑🌟</div>
                <div class="vip-badge">VIP +</div>
                <div class="price">75 <span>руб</span></div>
                <button class="donate-btn" data-price="75">➕ Выбрать</button>
                <div class="click-hint">нажми кнопку</div>
            </div>

            <!-- VIP 50 руб -->
            <div class="vip-item" data-price="50" data-name="VIP">
                <div class="vip-icon">⚜️💎</div>
                <div class="vip-badge">VIP</div>
                <div class="price">50 <span>руб</span></div>
                <button class="donate-btn" data-price="50">➕ Выбрать</button>
                <div class="click-hint">нажми кнопку</div>
            </div>

            <!-- MemberVid 10 руб -->
            <div class="vip-item" data-price="10" data-name="MemberVid">
                <div class="vip-icon">🎥🎮</div>
                <div class="vip-badge">MemberVid</div>
                <div class="price">10 <span>руб</span></div>
                <button class="donate-btn" data-price="10">➕ Выбрать</button>
                <div class="click-hint">нажми кнопку</div>
            </div>

            <!-- Epstein 175 руб (особый) -->
            <div class="vip-item epstein-glow" data-price="175" data-name="Epstein">
                <div class="vip-icon">🕶️🍾</div>
                <div class="vip-badge">EPSTEIN</div>
                <div class="price">175 <span>руб</span></div>
                <button class="donate-btn" data-price="175">➕ Выбрать</button>
                <div class="click-hint">нажми кнопку</div>
            </div>
        </div>

        <!-- Блок итога и донатной корзины -->
        <div class="donate-summary">
            <div class="total-display">
                <span class="total-label">💰 Твой вклад:</span>
                <span class="total-amount" id="totalAmount">0 <small>руб</small></span>
            </div>
            <div class="action-buttons">
                <button class="action-btn reset" id="resetBtn">🗑️ Сброс</button>
                <button class="action-btn pay" id="payBtn">⭐ Оплатить донат</button>
            </div>
        </div>

        <div class="info-message">
            <i>💎 VIP+ 75₽ &nbsp; | &nbsp; VIP 50₽ &nbsp; | &nbsp; MemberVid 10₽ &nbsp; | &nbsp; Epstein 175₽</i>
            <span style="display:block; margin-top: 8px;">👆 Нажми на кнопку привилегии, чтобы добавить в сумму</span>
        </div>
    </div>

    <script>
        (function() {
            // стартовая сумма
            let currentTotal = 0;

            // элементы
            const totalSpan = document.getElementById('totalAmount');
            const resetBtn = document.getElementById('resetBtn');
            const payBtn = document.getElementById('payBtn');

            // Функция обновления отображения суммы
            function updateTotalDisplay() {
                if (totalSpan) {
                    totalSpan.innerHTML = currentTotal + ' <small>руб</small>';
                }
            }

            // Добавление суммы с проверкой на число
            function addToTotal(amount) {
                if (typeof amount === 'number' && !isNaN(amount)) {
                    currentTotal += amount;
                    updateTotalDisplay();
                } else {
                    console.warn('Передано не число');
                }
            }

            // обработчик клика по кнопкам "Выбрать" (динамический)
            function handleDonateClick(event) {
                // Останавливаем всплытие, чтобы не активировать лишнее
                event.stopPropagation();
                const btn = event.currentTarget;
                // Получаем цену из атрибута data-price
                const price = parseInt(btn.getAttribute('data-price'), 10);
                if (!isNaN(price) && price > 0) {
                    addToTotal(price);
                    // маленькая обратная связь
                    btn.style.transform = 'scale(0.95)';
                    setTimeout(() => {
                        btn.style.transform = '';
                    }, 100);
                } else {
                    alert('Ошибка цены');
                }
            }

            // Привязка событий ко всем кнопкам .donate-btn
            const donateButtons = document.querySelectorAll('.donate-btn');
            donateButtons.forEach(btn => {
                btn.addEventListener('click', handleDonateClick);
            });

            // Сброс суммы
            if (resetBtn) {
                resetBtn.addEventListener('click', function() {
                    currentTotal = 0;
                    updateTotalDisplay();
                });
            }

            // Имитация оплаты (Pay)
            if (payBtn) {
                payBtn.addEventListener('click', function() {
                    if (currentTotal <= 0) {
                        alert('✨ Добавь привилегию сначала!');
                        return;
                    }
                    // красивый алерт под стать дизайну
                    const names = [];
                    // Небольшая аналитика: можно вывести какие привилегии выбраны (гипотетически)
                    // но по ТЗ просто сумма, поэтому креативно
                    alert(`🚀 СПАСИБО! Твой донат ${currentTotal} руб. принят.\nПривилегии уже активированы на сервере!`);
                    // можно сбросить после оплаты? (опционально)
                    // раскомментируй если хочешь сбрасывать после оплаты:
                    // currentTotal = 0;
                    // updateTotalDisplay();
                });
            }

            // Дополнительный комфорт: клик по самой карточке (вся карточка) тоже добавляет сумму (но без кнопочной анимации)
            const vipCards = document.querySelectorAll('.vip-item');
            vipCards.forEach(card => {
                card.addEventListener('click', function(e) {
                    // Если клик был именно по кнопке — игнорируем, так как кнопка уже сработала
                    if (e.target.classList.contains('donate-btn') || e.target.closest('.donate-btn')) {
                        return;
                    }
                    // Иначе парсим цену из карточки (data-price)
                    const price = parseInt(card.getAttribute('data-price'), 10);
                    if (!isNaN(price) && price > 0) {
                        addToTotal(price);
                        // Визуальный эффект на карточку
                        card.style.transform = 'scale(1.02)';
                        setTimeout(() => {
                            card.style.transform = '';
                        }, 120);
                    }
                });
            });

            // начальное состояние
            updateTotalDisplay();
        })();
    </script>

    <!-- Комментарий: все стили и скрипты в одном файле. 
    Цены: VIP+ 75, VIP 50, MemberVid 10, Epstein 175. 
    Работает без сервера, просто донатный концепт. -->
</body>
</html>
