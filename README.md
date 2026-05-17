<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Портфолио педагога | Образовательные продукты</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: #f8fafc;
            color: #0f172a;
            line-height: 1.5;
            scroll-behavior: smooth;
        }

        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Header */
        .header {
            background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
            color: white;
            padding: 60px 0 40px;
            border-bottom: 4px solid #38bdf8;
        }

        .profile {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 32px;
            justify-content: space-between;
        }

        .profile-info h1 {
            font-size: 2.8rem;
            font-weight: 700;
            letter-spacing: -0.02em;
            margin-bottom: 12px;
        }

        .profile-info .title {
            font-size: 1.25rem;
            color: #94a3b8;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .badge {
            background: #38bdf8;
            color: #0f172a;
            padding: 4px 12px;
            border-radius: 40px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .desc {
            max-width: 600px;
            color: #cbd5e1;
            margin-top: 12px;
        }

        .stats {
            display: flex;
            gap: 32px;
            background: rgba(255,255,255,0.05);
            padding: 20px 32px;
            border-radius: 32px;
            backdrop-filter: blur(4px);
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            color: #38bdf8;
        }

        /* секции */
        section {
            padding: 60px 0;
            border-bottom: 1px solid #e2e8f0;
        }

        .section-title {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 40px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .section-title i {
            color: #38bdf8;
            font-size: 1.8rem;
        }

        .grid-cards {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 28px;
        }

        .card {
            background: white;
            border-radius: 24px;
            overflow: hidden;
            box-shadow: 0 4px 6px -2px rgba(0,0,0,0.05), 0 10px 15px -3px rgba(0,0,0,0.1);
            transition: all 0.25s ease;
            border: 1px solid #eef2ff;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -12px rgba(0,0,0,0.15);
        }

        .card-header {
            padding: 20px 24px 12px;
            background: #fef9e3;
            border-left: 6px solid #38bdf8;
        }

        .card-header h3 {
            font-size: 1.5rem;
            font-weight: 600;
        }

        .card-body {
            padding: 16px 24px 24px;
        }

        .tag {
            display: inline-block;
            background: #e2e8f0;
            border-radius: 32px;
            padding: 4px 12px;
            font-size: 0.75rem;
            font-weight: 600;
            color: #1e293b;
            margin-bottom: 12px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: #0f172a;
            color: white;
            padding: 10px 20px;
            border-radius: 40px;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.2s;
            border: none;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .btn-outline {
            background: transparent;
            border: 1px solid #0f172a;
            color: #0f172a;
        }

        .btn-outline:hover {
            background: #0f172a;
            color: white;
        }

        .btn-sm {
            padding: 6px 14px;
            font-size: 0.8rem;
        }

        .quiz-demo {
            background: #f1f5f9;
            border-radius: 16px;
            padding: 16px;
            margin-top: 16px;
        }

        .quiz-question {
            font-weight: 600;
            margin-bottom: 12px;
        }

        .quiz-option {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 8px;
        }

        .quiz-option input {
            width: 18px;
            height: 18px;
        }

        .quiz-feedback {
            margin-top: 12px;
            font-size: 0.85rem;
            font-weight: 500;
        }

        .infographic {
            background: linear-gradient(145deg, #eef2ff, #ffffff);
            border-radius: 20px;
            padding: 20px;
            text-align: center;
        }

        footer {
            background: #0f172a;
            color: #94a3b8;
            padding: 32px 0;
            text-align: center;
        }

        @media (max-width: 768px) {
            .profile {
                flex-direction: column;
                align-items: start;
            }
            .profile-info h1 {
                font-size: 2rem;
            }
            .stats {
                width: 100%;
                justify-content: space-between;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <div class="container">
            <div class="profile">
                <div class="profile-info">
                    <h1>Анна Владимировна Белова</h1>
                    <div class="title">
                        <span>🎓 Преподаватель цифровых дисциплин</span>
                        <span class="badge">Высшая категория</span>
                    </div>
                    <p class="desc">Разработка интерактивных образовательных материалов, тестов, игр и визуального контента для вовлечения студентов. Более 50 уникальных продуктов за семестр.</p>
                </div>
                <div class="stats">
                    <div class="stat-item"><div class="stat-number">12+</div><div>Тестов</div></div>
                    <div class="stat-item"><div class="stat-number">8</div><div>Игр</div></div>
                    <div class="stat-item"><div class="stat-number">15</div><div>Инфографик</div></div>
                    <div class="stat-item"><div class="stat-number">20+</div><div>Других продуктов</div></div>
                </div>
            </div>
        </div>
    </div>

    <div class="container">
        <!-- ТЕСТЫ -->
        <section id="tests">
            <div class="section-title">
                <i class="fas fa-check-circle"></i>
                <span>📋 Интерактивные тесты</span>
            </div>
            <div class="grid-cards">
                <div class="card">
                    <div class="card-header"><h3>🧠 Основы алгоритмизации</h3></div>
                    <div class="card-body">
                        <div class="tag">Тест | 15 вопросов</div>
                        <p>Проверка знаний базовых конструкций: ветвления, циклы, блок-схемы.</p>
                        <div class="quiz-demo" id="quiz-demo-1">
                            <div class="quiz-question">1. Что такое алгоритм?</div>
                            <div class="quiz-option"><input type="radio" name="q1" value="a"> <label>Последовательность действий для решения задачи</label></div>
                            <div class="quiz-option"><input type="radio" name="q1" value="b"> <label>Язык программирования</label></div>
                            <div class="quiz-option"><input type="radio" name="q1" value="c"> <label>Программа для ЭВМ</label></div>
                            <button class="btn btn-sm btn-outline" onclick="checkQuizDemo()">Проверить</button>
                            <div id="quiz-feedback" class="quiz-feedback"></div>
                        </div>
                        <a href="#" class="btn btn-outline btn-sm" style="margin-top: 12px;">🔗 Полная версия теста</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>📊 Статистика и анализ данных</h3></div>
                    <div class="card-body">
                        <div class="tag">Тест | 20 заданий</div>
                        <p>Среднее, медиана, гистограммы, корреляция – интерактивная проверка.</p>
                        <a href="#" class="btn btn-outline btn-sm">📈 Пройти тест</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>🌐 Основы веб-технологий</h3></div>
                    <div class="card-body">
                        <div class="tag">Тест с адаптивом</div>
                        <p>HTML, CSS, JS: теория и практические кейсы.</p>
                        <a href="#" class="btn btn-outline btn-sm">🚀 Начать</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- ОБРАЗОВАТЕЛЬНЫЕ ИГРЫ -->
        <section id="games">
            <div class="section-title">
                <i class="fas fa-gamepad"></i>
                <span>🎮 Образовательные игры</span>
            </div>
            <div class="grid-cards">
                <div class="card">
                    <div class="card-header"><h3>🃏 Терминологическое домино</h3></div>
                    <div class="card-body">
                        <div class="tag">Настольная игра (онлайн-версия)</div>
                        <p>Сопоставь понятие и определение. Для 2-4 игроков или одиночного режима.</p>
                        <a href="#" class="btn btn-sm btn-outline">🎲 Играть демо</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>⚡ Кибер-квиз: "Битва языков"</h3></div>
                    <div class="card-body">
                        <div class="tag">Командная викторина</div>
                        <p>Соревнование между группами. 3 раунда: Python, JavaScript, Go.</p>
                        <a href="#" class="btn btn-sm btn-outline">🎯 Запустить квиз</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>🧩 Кроссворд "Структуры данных"</h3></div>
                    <div class="card-body">
                        <div class="tag">Интерактивный кроссворд</div>
                        <p>10 ключевых терминов: стек, очередь, дерево, хеш-таблица.</p>
                        <a href="#" class="btn btn-sm btn-outline">🔍 Решить кроссворд</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- ИНФОГРАФИКА -->
        <section id="infographics">
            <div class="section-title">
                <i class="fas fa-chart-simple"></i>
                <span>📊 Инфографика & визуализация</span>
            </div>
            <div class="grid-cards">
                <div class="card">
                    <div class="card-header"><h3>🔄 Жизненный цикл разработки ПО</h3></div>
                    <div class="card-body">
                        <div class="infographic">
                            <i class="fas fa-diagram-project" style="font-size: 3rem; color:#0284c7;"></i>
                            <p style="margin-top: 12px;"><strong>Waterfall → Agile → DevOps</strong><br>Этапы, роли, артефакты</p>
                            <div style="background:#e6f7ff; padding:8px; border-radius: 24px; font-size:0.8rem;">📅 Скачать PDF-инфографику</div>
                        </div>
                        <a href="#" class="btn btn-outline btn-sm" style="margin-top: 12px;">⬇️ Скачать (PDF)</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>🧮 7 алгоритмов сортировки</h3></div>
                    <div class="card-body">
                        <div class="infographic">
                            <div style="display:flex; justify-content:center; gap:12px; flex-wrap:wrap;">
                                <span class="badge" style="background:#3b82f6;">O(n²)</span>
                                <span class="badge" style="background:#10b981;">O(n log n)</span>
                            </div>
                            <p style="margin-top: 12px;">Визуализация временной сложности и сравнение.</p>
                        </div>
                        <a href="#" class="btn btn-outline btn-sm">📊 Интерактивная инфографика</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>📈 Тренды EdTech 2025</h3></div>
                    <div class="card-body">
                        <div class="infographic">
                            <i class="fas fa-chart-line"></i> Геймификация, ИИ-тьюторы, микрообучение
                            <hr style="margin: 12px 0;">
                            <span>✨ Студенческая аналитика</span>
                        </div>
                        <a href="#" class="btn btn-outline btn-sm">🌐 Открыть инфографику</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Другие разработки (рабочие листы, чек-листы, методички) -->
        <section id="other">
            <div class="section-title">
                <i class="fas fa-boxes"></i>
                <span>📁 Другие цифровые продукты</span>
            </div>
            <div class="grid-cards">
                <div class="card">
                    <div class="card-header"><h3>📄 Чек-лист "Подготовка к экзамену"</h3></div>
                    <div class="card-body">
                        <div class="tag">PDF-шаблон</div>
                        <p>60 пунктов для повторения перед зачетом по программированию.</p>
                        <a href="#" class="btn btn-outline btn-sm">✅ Скачать чек-лист</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>🗺️ Ментальная карта "Базы данных"</h3></div>
                    <div class="card-body">
                        <div class="tag">MindMap / Miro</div>
                        <p>Нормализация, SQL, индексы, транзакции — интерактивная схема.</p>
                        <a href="#" class="btn btn-outline btn-sm">🧠 Открыть карту</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>📹 Видеоурок "Git для начинающих"</h3></div>
                    <div class="card-body">
                        <div class="tag">Скринкаст + задания</div>
                        <p>Базовые команды, работа с удаленным репозиторием.</p>
                        <a href="#" class="btn btn-outline btn-sm">▶️ Смотреть на YouTube</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header"><h3>📖 Рабочая тетрадь "Python-практикум"</h3></div>
                    <div class="card-body">
                        <div class="tag">Интерактивный PDF</div>
                        <p>15 упражнений с автопроверкой через QR-коды.</p>
                        <a href="#" class="btn btn-outline btn-sm">📚 Открыть тетрадь</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Контакт/ссылка на полный архив -->
        <section style="border-bottom: none; text-align: center;">
            <div class="section-title justify-center" style="justify-content: center;">
                <i class="fas fa-folder-open"></i> <span>Весь архив семестра</span>
            </div>
            <p style="max-width: 600px; margin: 0 auto 24px;">Все тесты, игры, инфографика и методические материалы доступны для скачивания и использования по лицензии CC BY-NC.</p>
            <div style="display: flex; gap: 16px; justify-content: center; flex-wrap: wrap;">
                <a href="#" class="btn"><i class="fab fa-github"></i> Репозиторий с продуктами</a>
                <a href="#" class="btn btn-outline"><i class="fas fa-download"></i> Скачать ZIP-архив (все продукты)</a>
            </div>
        </section>
    </div>

    <footer>
        <div class="container">
            <p>© 2026 Анна Владимировна Белова — Портфолио педагогических разработок за весенний семестр</p>
            <p style="margin-top: 12px;"><i class="fas fa-envelope"></i> a.belova@edu-portfolio.ru  |  <i class="fab fa-telegram"></i> @anna_teach_tech</p>
        </div>
    </footer>

    <script>
        function checkQuizDemo() {
            const selected = document.querySelector('input[name="q1"]:checked');
            const feedbackDiv = document.getElementById('quiz-feedback');
            if(!selected) {
                feedbackDiv.innerHTML = '<span style="color:#b91c1c;">❌ Выберите вариант ответа!</span>';
                return;
            }
            if(selected.value === 'a') {
                feedbackDiv.innerHTML = '<span style="color:#2b9348;">✅ Верно! Алгоритм — это точная последовательность действий.</span>';
            } else {
                feedbackDiv.innerHTML = '<span style="color:#b91c1c;">❌ Неверно. Алгоритм — это последовательность шагов для достижения цели.</span>';
            }
        }
    </script>
    <!-- Для полноты имитации ссылок: все # можно заменить на реальные документы -->
</body>
</html>
