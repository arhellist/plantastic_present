# Документация фронтендовой части PLANTASTIC

## Обзор проекта

PLANTASTIC - это интерактивная веб-игра по выращиванию растений с интеграцией Telegram Web App и криптовалютными платежами. Фронтендовая часть представляет собой одностраничное приложение (SPA) с модульной архитектурой.

## Технологический стек

### Основные технологии
- **Vite** - современный инструмент сборки и dev-сервер
- **Vanilla JavaScript (ES6+)** - основной язык программирования
- **GSAP** - библиотека для анимаций
- **CSS3** - стилизация с поддержкой современных возможностей

### Инструменты разработки
- **Terser** - минификация JavaScript
- **JavaScript Obfuscator** - обфускация кода для защиты
- **Rollup Plugin Obfuscator** - интеграция обфускации в сборку

### Дополнительные библиотеки
- **Anime.js** - альтернативная библиотека анимаций
- **TweenMax** - расширение GSAP для продвинутых анимаций

## Архитектура приложения

### Структура файлов
```
FRONT/
├── src/
│   ├── index.js                 # Главный файл приложения
│   ├── modules/                 # Модульная система
│   │   ├── appStateManager.js   # Управление состоянием
│   │   ├── Storage.js           # Хранение данных в памяти
│   │   ├── insertMenuPanel.js   # Панель меню
│   │   ├── insertPlant.js       # Система растений
│   │   ├── insertWatering.js    # Система полива
│   │   ├── insertBoost.js       # Система бустов
│   │   └── ...                  # Другие модули
│   ├── css/                     # Стили
│   ├── img/                     # Изображения
│   ├── fonts/                   # Шрифты
│   └── sound/                   # Звуковые файлы
├── dist/                        # Собранное приложение
├── public/                      # Статические файлы
└── package.json                 # Зависимости и скрипты
```

### Модульная архитектура

Приложение построено на модульной архитектуре, где каждый функционал вынесен в отдельный модуль:

#### Основные модули:

1. **appStateManager.js** - Управление глобальным состоянием приложения
2. **Storage.js** - Централизованное хранение данных в памяти
3. **insertMenuPanel.js** - Система меню и навигации
4. **insertPlant.js** - Логика растений и их отображения
5. **insertWatering.js** - Система полива растений
6. **insertBoost.js** - Система бустов и ускорений
7. **healthManager.js** - Управление здоровьем растений
8. **plantHealthCalculator.js** - Расчеты здоровья растений
9. **backgroundSelector.js** - Динамические фоны
10. **optimizedResourceLoader.js** - Оптимизированная загрузка ресурсов

## Функциональность

### Основные возможности

#### 1. Система растений
- Выращивание растений в горшках
- Многоэтапное развитие (стадии роста)
- Визуальное отображение текущей стадии
- Система здоровья растений

#### 2. Система полива
- Автоматический расчет времени полива
- Индикаторы необходимости полива
- Звуковые уведомления
- Визуальные эффекты полива

#### 3. Система бустов
- Временные ускорения роста
- Ускорения полива
- Покупка и активация бустов

#### 4. Система здоровья
- Шкала здоровья (10 уровней)
- Автоматическая потеря здоровья при задержке полива
- Восстановление здоровья при поливе
- Эликсиры для восстановления

#### 5. Система монет (THC)
- Виртуальная валюта
- Заработок монет
- Трата на улучшения

#### 6. Динамические фоны
- Автоматическая смена фонов по времени суток
- Анимации переходов
- Адаптивные подоконники

#### 7. Telegram Web App интеграция
- Получение данных пользователя из Telegram
- Нативные функции Telegram
- Адаптация под мобильные устройства

### Игровые механики

#### Цикл роста растений
1. **Семечко** - начальная стадия
2. **Рост** - развитие через стадии
3. **Зрелость** - финальная стадия
4. **Сбор урожая** - получение награды

#### Система времени
- Реальное время с ускорением (time_multiplier)
- Таймеры роста и полива
- Автоматические обновления состояния

#### Система уведомлений
- Визуальные индикаторы
- Звуковые сигналы
- Автоматические напоминания

## Технические особенности

### Производительность

#### Оптимизация загрузки
- **Приоритетная загрузка** критических ресурсов
- **Lazy loading** для некритических элементов
- **Кэширование** через Service Worker
- **Предзагрузка** изображений и звуков

#### Управление памятью
- Хранение данных в памяти вместо localStorage
- Автоматическая очистка неиспользуемых ресурсов
- Оптимизированные алгоритмы расчета здоровья

### Безопасность

#### Защита кода
- **Обфускация JavaScript** - защита от анализа
- **Минификация** - сжатие кода
- **Удаление console.log** в продакшене
- **Защита от отладки** - debugProtection

#### Валидация данных
- Проверка входящих данных от API
- Санитизация пользовательского ввода
- Обработка ошибок сети

### Адаптивность

#### Поддержка устройств
- **Responsive design** для всех экранов
- **Touch-friendly** интерфейс для мобильных
- **Оптимизация** для Telegram Web App

#### Браузерная совместимость
- Поддержка современных браузеров
- Graceful degradation для старых версий
- Проверка возможностей браузера

## Система состояний

### AppStateManager
Централизованное управление состоянием приложения:

```javascript
const state = {
    isLoaded: false,        // Загружено ли приложение
    isFirstStart: false,    // Первый запуск пользователя
    hasValidData: false,    // Есть ли валидные данные
    lastError: null,        // Последняя ошибка
    retryCount: 0          // Счетчик попыток
};
```

### Storage система
Хранение игровых данных в памяти:

```javascript
// Основные данные
userBalance          // Баланс пользователя
userPlants          // Растения пользователя
userBoosts          // Бусты пользователя
userActions         // Действия пользователя
activePlantData     // Активное растение
```

## API интеграция

### Базовый URL
Автоматическое определение окружения:
- **Development**: `http://localhost:3000`
- **Production**: `https://tetrahydrocoin.space`

### Основные эндпоинты
- `/api/login` - Авторизация пользователя
- `/api/watering` - Полив растения
- `/api/getCoin` - Получение монет
- `/api/buyPlant` - Покупка растений
- `/api/activeBoost` - Активация бустов

### Обработка ошибок
- **Retry механизм** - повторные попытки запросов
- **Fallback данные** - использование сохраненных данных
- **Graceful degradation** - работа в офлайн режиме

## Анимации и эффекты

### GSAP анимации
- Плавные переходы между состояниями
- Анимации появления элементов
- Параллакс эффекты для фонов

### Звуковые эффекты
- Звуки полива, сбора монет
- Фоновая музыка
- Уведомления

### Визуальные эффекты
- Частицы при поливе
- Анимации роста растений
- Динамические фоны

## Конфигурация сборки

### Vite конфигурация
```javascript
// vite.config.js
export default defineConfig({
  build: {
    minify: 'terser',
    rollupOptions: {
      plugins: [
        obfuscator({
          // Настройки обфускации
          compact: true,
          controlFlowFlattening: true,
          stringArray: true,
          // ... другие опции
        })
      ]
    }
  }
});
```

### Оптимизация бандла
- **Code splitting** - разделение кода на чанки
- **Tree shaking** - удаление неиспользуемого кода
- **Asset optimization** - оптимизация изображений и шрифтов

## Развертывание

### Команды сборки
```bash
npm run dev          # Разработка
npm run build        # Сборка для продакшена
npm run preview      # Предварительный просмотр
npm run build:prod   # Продакшен сборка
```

### Требования
- Node.js 16+
- Современный браузер с поддержкой ES6+
- HTTPS для Telegram Web App

## Отладка и мониторинг

### Debug функции
- `window.debugConsole()` - отладочная информация
- `window.debugStateManager` - состояние приложения
- Консольные логи для разработки

### Мониторинг производительности
- Время загрузки ресурсов
- Статистика кэширования
- Отслеживание ошибок

## Планы развития

### Краткосрочные цели
- Улучшение производительности на мобильных устройствах
- Добавление новых типов растений
- Расширение системы бустов

### Долгосрочные цели
- Переход на современный фреймворк (React/Vue)
- Внедрение TypeScript
- Добавление PWA функциональности








# Документация серверной части PLANTASTIC

## Обзор проекта

Серверная часть PLANTASTIC представляет собой Node.js приложение, построенное на архитектуре микросервисов с использованием Express.js, PostgreSQL и интеграцией с внешними API (Telegram Bot, CryptoPay). Система обеспечивает игровую логику, управление пользователями, обработку платежей и интеграцию с Telegram.

## Технологический стек

### Основные технологии
- **Node.js** - серверная платформа
- **Express.js** - веб-фреймворк
- **PostgreSQL** - реляционная база данных
- **Sequelize** - ORM для работы с БД
- **Socket.io** - WebSocket соединения

### Интеграции
- **Telegram Bot API** - интеграция с Telegram
- **CryptoPay API** - криптовалютные платежи
- **Payeer API** - альтернативная платежная система

### Дополнительные библиотеки
- **bcrypt** - хеширование паролей
- **jsonwebtoken** - JWT токены
- **axios** - HTTP клиент
- **dotenv** - управление переменными окружения
- **cookie-parser** - работа с cookies
- **body-parser** - парсинг тела запросов

## Архитектура системы

### Структура файлов
```
BACKEND/
├── server.js                    # Главный файл сервера
├── package.json                 # Зависимости
├── pg.config.js                 # Конфигурация PostgreSQL
├── router/                      # Маршрутизация
│   ├── index.js                # Основные маршруты
│   └── admin-router.js         # Админские маршруты
├── controllers/                 # Контроллеры
│   ├── game-controller.js      # Игровая логика
│   ├── payment-controller.js   # Платежи
│   ├── state-controller.js     # Состояние
│   └── admin-controller.js     # Администрирование
├── services/                    # Сервисы
│   ├── database.service.js     # Работа с БД
│   ├── telegram-bot.service.js # Telegram Bot
│   ├── crypto-pay.service.js   # CryptoPay
│   ├── game-logic.service.js   # Игровая логика
│   ├── background-tasks.service.js # Фоновые задачи
│   ├── whitelist.service.js    # Белый список
│   ├── auth.service.js         # Аутентификация
│   └── logging.service.js      # Логирование
├── Models/                      # Модели данных
│   ├── UserModels.js           # Пользователи
│   ├── Plants/                 # Растения
│   ├── Accounts/               # Аккаунты
│   ├── Actions/                # Действия
│   ├── Boosts/                 # Бусты
│   ├── Shop/                   # Магазин
│   └── Referals/               # Рефералы
├── sql/                         # SQL скрипты
└── documentation/               # Документация
```

### Архитектурные принципы

#### 1. Модульная архитектура
- Разделение на контроллеры, сервисы и модели
- Принцип единственной ответственности
- Инверсия зависимостей

#### 2. Сервис-ориентированная архитектура
- Независимые сервисы для каждой функции
- Четкие интерфейсы между компонентами
- Возможность масштабирования

#### 3. Event-driven архитектура
- Асинхронная обработка событий
- WebSocket для real-time обновлений
- Фоновые задачи

## Модели данных

### Основные сущности

#### 1. Пользователи (Users)
```javascript
{
  id: INTEGER PRIMARY KEY,
  tgid: BIGINT UNIQUE,           // Telegram ID
  statusPerson: ENUM('first', 'active'), // Статус пользователя
  createdAt: DATE,
  updatedAt: DATE
}
```

#### 2. Растения (CurrentPlants)
```javascript
{
  id: INTEGER PRIMARY KEY,
  player_id_plant: INTEGER,      // ID игрока
  plant_id_category: INTEGER,    // Категория растения
  current_stage: INTEGER,        // Текущая стадия
  end_time_growth_currentStage: DATE, // Время роста
  date_time_irrigation: DATE,    // Время полива
  irrigation_status: BOOLEAN,    // Статус полива
  irrigation_skip_counter: INTEGER, // Счетчик пропусков
  notification_indicator: INTEGER,  // Индикатор уведомлений
  healthLevel: INTEGER,          // Уровень здоровья
  createdAt: DATE,
  updatedAt: DATE
}
```

#### 3. Аккаунты (Accounts)
```javascript
{
  id: INTEGER PRIMARY KEY,
  user_Id: INTEGER,              // ID пользователя
  account_value: DECIMAL,        // Баланс
  status: ENUM('active', 'blocked'), // Статус аккаунта
  createdAt: DATE,
  updatedAt: DATE
}
```

#### 4. Действия (CurrentActions)
```javascript
{
  id: INTEGER PRIMARY KEY,
  player_id: INTEGER,            // ID игрока
  action_id: INTEGER,            // ID действия
  quantity_value_action: INTEGER, // Количество
  status: ENUM('active', 'inactive'), // Статус
  createdAt: DATE,
  updatedAt: DATE
}
```

#### 5. Бусты (CurrentBoosts)
```javascript
{
  id: INTEGER PRIMARY KEY,
  player_id: INTEGER,            // ID игрока
  boost_id: INTEGER,             // ID буста
  plants_by_boost: INTEGER,      // ID растения
  end_time_boost: DATE,          // Время окончания
  status: ENUM('active', 'expired'), // Статус
  createdAt: DATE,
  updatedAt: DATE
}
```

#### 6. Депозиты (Deposits)
```javascript
{
  id: INTEGER PRIMARY KEY,
  order_id: STRING UNIQUE,       // ID заказа
  user_id: INTEGER,              // ID пользователя
  amount: DECIMAL,               // Сумма
  currency: STRING,              // Валюта
  status: ENUM('pending', 'completed', 'failed'), // Статус
  payment_method: STRING,        // Способ оплаты
  createdAt: DATE,
  updatedAt: DATE
}
```

### Связи между моделями

```javascript
// Пользователь имеет много растений
User.hasMany(CurrentPlant, { as: 'relationship_Of_PLANTS_And_GAMERS' });

// Пользователь имеет много действий
User.hasMany(CurrentAction, { as: 'relationship_Of_ACTION_And_GAMERS' });

// Пользователь имеет один аккаунт
User.hasOne(Account, { as: 'relationship_Of_ACCOUNTS_And_GAMERS' });

// Растение принадлежит пользователю
CurrentPlant.belongsTo(User, { as: 'relationship_Of_PLANTS_And_GAMERS' });
```

## API эндпоинты

### Игровые эндпоинты

#### Авторизация
- **POST/GET** `/api/login` - Вход в систему
- **POST/GET** `/api/registerNewUser` - Регистрация нового пользователя
- **POST/GET** `/api/completeFirstStart` - Завершение первого запуска

#### Игровые действия
- **POST/GET** `/api/watering` - Полив растения
- **POST/GET** `/api/getCoin` - Получение монет
- **POST/GET** `/api/buyPlant` - Покупка растения
- **POST/GET** `/api/activeBoost` - Активация буста
- **POST/GET** `/api/timeout` - Обработка таймаутов

#### Информационные эндпоинты
- **POST/GET** `/api/plant-health` - Здоровье растений
- **POST/GET** `/api/getTime` - Получение времени
- **GET** `/api/getShop` - Каталог магазина

### Платежные эндпоинты

- **POST** `/api/saleNotification` - Уведомления о платежах
- **POST/GET** `/api/cryptoBot` - CryptoPay интеграция

### Административные эндпоинты

- **POST** `/api/destroyGlobal` - Уничтожение глобальных данных
- **POST** `/api/destroyAllData` - Уничтожение всех данных
- **POST** `/api/deleteUser` - Удаление пользователя

### Состояние приложения

- **POST/GET** `/api/state/balance` - Обновление баланса
- **POST/GET** `/api/state/free-waterings` - Бесплатные поливы
- **POST/GET** `/api/state/plant-stage` - Стадия растения
- **POST/GET** `/api/state/watering-time` - Время полива
- **POST/GET** `/api/state/user` - Состояние пользователя

## Сервисы

### Database Service
Центральный сервис для работы с базой данных:

```javascript
// Основные функции
async function findUserByTgId(tgId)          // Поиск пользователя
async function createUser(tgId)              // Создание пользователя
async function findUserWithRelations(tgId)   // Пользователь с связями
async function createPlant(plantData)        // Создание растения
async function updatePlant(plantId, data)    // Обновление растения
async function createAccount(accountData)    // Создание аккаунта
async function updateAccount(userId, data)   // Обновление аккаунта
```

### Game Logic Service
Игровая логика и расчеты:

```javascript
// Функции времени
function addHours(hours)           // Добавление часов
function addDays(days)             // Добавление дней
function calculateHealthLoss()     // Расчет потери здоровья
function calculateGrowthTime()     // Расчет времени роста

// Игровые механики
function processWatering()         // Обработка полива
function processGrowth()           // Обработка роста
function calculateRewards()        // Расчет наград
```

### Telegram Bot Service
Интеграция с Telegram:

```javascript
// Основные функции
function initializeTelegramBot(token, devId)  // Инициализация бота
function sendMessage(userId, message)         // Отправка сообщения
function sendNotification(userId, type)       // Отправка уведомления
function sendMessageToDevelopment(devId, msg) // Сообщение разработчику
```

### CryptoPay Service
Интеграция с CryptoPay:

```javascript
// Функции платежей
function initializeCryptoPayService(token, testToken, devId) // Инициализация
async function createInvoice(amount, currency)               // Создание счета
async function checkInvoiceStatus(invoiceId)                 // Проверка статуса
async function setWebhook(url, isTest)                       // Настройка webhook
```

### Background Tasks Service
Фоновые задачи:

```javascript
// Периодические задачи
function startHealthCheck()        // Проверка здоровья растений
function startGrowthProcessing()   // Обработка роста
function startNotificationSending() // Отправка уведомлений
function startDataCleanup()        // Очистка данных
```

## Игровая логика

### Система времени
Использование `time_multiplier` для ускорения игрового времени:

```javascript
// Пример расчета времени полива
const wateringInterval = 2; // 2 часа
const actualInterval = wateringInterval / time_multiplier;
const nextWatering = new Date(Date.now() + actualInterval * 3600000);
```

### Система здоровья растений
```javascript
// Расчет потери здоровья
function calculateHealthLoss(overdueHours) {
  const healthLossPerInterval = 1;
  const wateringInterval = 2; // часа
  return Math.floor(overdueHours / wateringInterval) * healthLossPerInterval;
}
```

### Система роста растений
```javascript
// Расчет времени роста
function calculateGrowthTime(currentStage, plantType) {
  const stageMultiplier = [1, 2, 4, 8, 16]; // Множители для каждой стадии
  const baseTime = 24; // часа
  return baseTime * stageMultiplier[currentStage] / time_multiplier;
}
```

### Система наград
```javascript
// Расчет награды за полив
function calculateWateringReward(plantStage, healthLevel) {
  const baseReward = 10;
  const stageMultiplier = plantStage * 0.5;
  const healthMultiplier = healthLevel / 10;
  return Math.floor(baseReward * stageMultiplier * healthMultiplier);
}
```

## Безопасность

### Аутентификация
- Проверка Telegram ID
- Валидация входящих данных
- Защита от SQL инъекций через Sequelize

### Авторизация
- Whitelist система для доступа
- Роли пользователей (user, admin)
- Проверка прав доступа

### Защита данных
- Хеширование чувствительных данных
- Валидация всех входящих параметров
- Логирование подозрительной активности

## Мониторинг и логирование

### Логирование
```javascript
// Структурированные логи
console.log(`${new Date().toISOString()} - ${req.method} ${req.url}`);
console.log(`Ошибка в ${functionName}: ${error.message}`);
```

### Мониторинг
- Отслеживание производительности БД
- Мониторинг API запросов
- Уведомления о критических ошибках

### Метрики
- Количество активных пользователей
- Статистика платежей
- Производительность системы

## Конфигурация

### Переменные окружения
```env
# База данных
DB_HOST=localhost
DB_PORT=5432
DB_NAME=PLANTASTIC
DB_USER=postgres
DB_PASSWORD=password

# Telegram
TG_BOT_TOKEN=your_bot_token
TG_id_Development=your_dev_id

# CryptoPay
cryptoPay_token=your_crypto_token
cryptoPay_token_test=your_test_token

# Сервер
PORT=3000
NODE_ENV=production
HOST=your_domain.com
```

### Конфигурация PostgreSQL
```javascript
// pg.config.js
module.exports = {
  host: process.env.DB_HOST,
  port: process.env.DB_PORT,
  database: process.env.DB_NAME,
  username: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  dialect: 'postgres',
  logging: false,
  pool: {
    max: 5,
    min: 0,
    acquire: 30000,
    idle: 10000
  }
};
```

## Развертывание

### Требования
- Node.js 16+
- PostgreSQL 12+
- Nginx (для проксирования)
- SSL сертификат

### Процесс развертывания
```bash
# Установка зависимостей
npm install

# Миграции базы данных
npm run migrate

# Запуск сервера
npm start

# Или для разработки
npm run dev
```

### Docker (опционально)
```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

## Производительность

### Оптимизация базы данных
- Индексы на часто используемые поля
- Connection pooling
- Кэширование запросов

### Масштабирование
- Горизонтальное масштабирование через кластеризацию
- Разделение на микросервисы
- Использование Redis для кэширования

### Мониторинг производительности
- Профилирование медленных запросов
- Отслеживание использования памяти
- Мониторинг CPU нагрузки

## Резервное копирование

### Стратегия бэкапов
- Ежедневные автоматические бэкапы БД
- Резервное копирование конфигураций
- Версионирование кода

### Восстановление
- Процедуры восстановления из бэкапов
- Тестирование процедур восстановления
- Документация процессов

## Планы развития

### Краткосрочные цели
- Улучшение производительности запросов
- Добавление новых игровых механик
- Расширение API документации

### Долгосрочные цели
- Переход на микросервисную архитектуру
- Внедрение GraphQL API
- Добавление системы аналитики
- Интеграция с дополнительными платежными системами
