# Инструкция по деплою на Timeweb

Полное руководство по размещению сайта Dvor-granita.ru на хостинге Timeweb Cloud.

---

## Содержание

1. [Подготовка на Timeweb](#шаг-1-подготовка-на-timeweb)
2. [Скачивание проекта из Replit](#шаг-2-скачивание-проекта-из-replit)
3. [Загрузка на GitHub](#шаг-3-загрузка-на-github)
4. [Настройка VPS](#шаг-4-настройка-vps)
5. [Настройка Nginx](#шаг-5-настройка-nginx)
6. [Привязка домена](#шаг-6-привязка-домена-dvor-granitaru)
7. [SSL-сертификат](#шаг-7-установка-ssl-сертификата)
8. [Перенос данных](#шаг-8-перенос-данных)
9. [Полезные команды](#полезные-команды)

---

## Шаг 1: Подготовка на Timeweb

### 1.1 Регистрация и создание VPS

1. Зайдите на **https://timeweb.cloud** (не путать с timeweb.com - это старый виртуальный хостинг)
2. Зарегистрируйтесь или войдите в аккаунт
3. Перейдите в **Облачные серверы → Создать сервер**
4. Выберите параметры:
   - **ОС**: Ubuntu 22.04 или 24.04
   - **Тариф**: минимум 2GB RAM, 2 vCPU (от 500₽/мес)
   - **Локация**: Москва или Санкт-Петербург (ближе к пользователям)
5. Нажмите "Создать"
6. **ВАЖНО**: Сохраните **IP-адрес** и **пароль root** после создания сервера

### 1.2 Создание базы данных PostgreSQL

1. В панели Timeweb Cloud перейдите в **Базы данных → Создать PostgreSQL**
2. Выберите:
   - Тариф (минимальный подойдёт для старта)
   - Локацию (такую же как VPS для минимальных задержек)
3. После создания сохраните данные подключения:
   - **Хост** (например: `pg-12345.timeweb.cloud`)
   - **Порт**: `5432`
   - **Имя БД**
   - **Пользователь**
   - **Пароль**

---

## Шаг 2: Скачивание проекта из Replit

1. В Replit нажмите на **три точки (⋮)** рядом с названием проекта в левой панели
2. Выберите **Download as ZIP**
3. Дождитесь скачивания архива
4. Распакуйте архив на вашем компьютере

---

## Шаг 3: Загрузка на GitHub

Рекомендуется использовать GitHub для удобного обновления кода на сервере.

### 3.1 Создайте репозиторий на GitHub

1. Зайдите на https://github.com
2. Нажмите **New repository**
3. Назовите: `dvor-granita`
4. Выберите **Private** (приватный)
5. Нажмите **Create repository**

### 3.2 Загрузите код

Откройте терминал (командную строку) в папке с распакованным проектом:

```bash
# Инициализация Git
git init

# Добавление всех файлов
git add .

# Первый коммит
git commit -m "Initial commit"

# Подключение к GitHub (замените на свой URL)
git remote add origin https://github.com/ваш-аккаунт/dvor-granita.git

# Загрузка
git branch -M main
git push -u origin main
```

При запросе введите логин и пароль от GitHub (или токен).

---

## Шаг 4: Настройка VPS

### 4.1 Подключение по SSH

**На Windows**: используйте PuTTY или Windows Terminal
**На Mac/Linux**: откройте терминал

```bash
ssh root@ВАШ_IP_АДРЕС
```

Введите пароль, который получили при создании сервера.

### 4.2 Установка Node.js

```bash
# Скачивание и установка Node.js 20 (LTS версия)
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs

# Проверка установки
node -v
# Должно показать: v20.x.x

npm -v
# Должно показать версию npm
```

### 4.3 Установка дополнительных инструментов

```bash
# PM2 - менеджер процессов для Node.js
npm install -g pm2

# Git для клонирования репозитория
apt install git -y
```

### 4.4 Клонирование проекта

```bash
# Создание папки для сайтов
mkdir -p /var/www
cd /var/www

# Клонирование репозитория (замените на свой URL)
git clone https://github.com/ваш-аккаунт/dvor-granita.git

# Переход в папку проекта
cd dvor-granita
```

### 4.5 Установка зависимостей

```bash
npm install
```

Это займёт несколько минут.

### 4.6 Создание файла настроек (.env)

```bash
nano .env
```

Вставьте следующее (замените значения на свои):

```env
# База данных (данные из Шага 1.2)
DATABASE_URL=postgresql://пользователь:пароль@хост:5432/имя_базы

# Режим работы
NODE_ENV=production

# Секретный ключ для сессий (придумайте случайную строку 32+ символов)
SESSION_SECRET=ваш_случайный_секрет_минимум_32_символа

# Telegram бот (если используется)
TELEGRAM_BOT_TOKEN=ваш_токен_бота
TELEGRAM_CHAT_ID=ваш_chat_id
```

**Сохранение файла:**
- Нажмите `Ctrl+O` (сохранить)
- Нажмите `Enter` (подтвердить имя файла)
- Нажмите `Ctrl+X` (выйти)

### 4.7 Сборка проекта

```bash
npm run build
```

### 4.8 Создание таблиц в базе данных

```bash
npm run db:push
```

### 4.9 Запуск приложения через PM2

```bash
# Запуск
pm2 start npm --name "dvor-granita" -- start

# Сохранение конфигурации PM2
pm2 save

# Автозапуск при перезагрузке сервера
pm2 startup
```

Проверьте, что приложение работает:

```bash
pm2 status
```

Должно показать статус "online".

---

## Шаг 5: Настройка Nginx

Nginx нужен для обработки запросов и SSL.

### 5.1 Установка Nginx

```bash
apt install nginx -y
```

### 5.2 Создание конфигурации сайта

```bash
nano /etc/nginx/sites-available/dvor-granita
```

Вставьте:

```nginx
server {
    listen 80;
    server_name dvor-granita.ru www.dvor-granita.ru;

    # Максимальный размер загружаемых файлов (для изображений)
    client_max_body_size 50M;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        
        # Таймаут для WebSocket (чат)
        proxy_read_timeout 86400;
    }

    # Статические файлы (изображения товаров и т.д.)
    location /uploads/ {
        alias /var/www/dvor-granita/uploads/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

Сохраните: `Ctrl+O`, `Enter`, `Ctrl+X`

### 5.3 Активация конфигурации

```bash
# Создание символической ссылки
ln -s /etc/nginx/sites-available/dvor-granita /etc/nginx/sites-enabled/

# Удаление стандартного сайта
rm /etc/nginx/sites-enabled/default

# Проверка конфигурации на ошибки
nginx -t

# Перезапуск Nginx
systemctl restart nginx
```

---

## Шаг 6: Привязка домена Dvor-granita.ru

### Вариант А: Через регистратора домена (REG.RU, RU-CENTER и т.д.)

1. Войдите в панель управления доменом у вашего регистратора
2. Найдите раздел **DNS-записи** или **Управление зоной**
3. Добавьте или измените **A-записи**:

| Тип | Хост | Значение |
|-----|------|----------|
| A | @ | ВАШ_IP_АДРЕС |
| A | www | ВАШ_IP_АДРЕС |

**Примечание**: DNS-записи обновляются от 15 минут до 24 часов.

### Вариант Б: Перенос DNS на Timeweb

1. В панели Timeweb Cloud → **Домены и DNS → Добавить домен**
2. Укажите `dvor-granita.ru`
3. У регистратора домена измените **NS-серверы** на:
   ```
   ns1.timeweb.ru
   ns2.timeweb.ru
   ns3.timeweb.org
   ns4.timeweb.org
   ```

---

## Шаг 7: Установка SSL-сертификата

**ВАЖНО**: Выполняйте этот шаг только после того, как домен начал работать (можно проверить открыв http://dvor-granita.ru в браузере).

```bash
# Установка Certbot
apt install certbot python3-certbot-nginx -y

# Получение сертификата
certbot --nginx -d dvor-granita.ru -d www.dvor-granita.ru
```

Следуйте инструкциям:
1. Введите email для уведомлений
2. Согласитесь с условиями (Y)
3. Выберите автоматическое перенаправление с HTTP на HTTPS (рекомендуется)

Сертификат будет автоматически обновляться.

---

## Шаг 8: Перенос данных

### 8.1 Экспорт базы данных из Replit

В Replit откройте **Shell** и выполните:

```bash
pg_dump $DATABASE_URL > backup.sql
```

Скачайте файл `backup.sql` через файловый менеджер Replit.

### 8.2 Импорт базы данных на Timeweb

Загрузите `backup.sql` на VPS (через SFTP или scp) и выполните:

```bash
psql "postgresql://пользователь:пароль@хост:5432/имя_базы" < backup.sql
```

### 8.3 Перенос загруженных файлов (изображения товаров и т.д.)

1. Скачайте папку `uploads/` из Replit
2. Используйте **FileZilla** или другой SFTP-клиент для загрузки на сервер:
   - **Хост**: ваш IP-адрес
   - **Пользователь**: root
   - **Пароль**: пароль от сервера
   - **Порт**: 22
3. Загрузите содержимое в `/var/www/dvor-granita/uploads/`

### 8.4 Установка прав доступа

```bash
chown -R www-data:www-data /var/www/dvor-granita/uploads
chmod -R 755 /var/www/dvor-granita/uploads
```

---

## Полезные команды

### Управление приложением (PM2)

```bash
# Статус всех приложений
pm2 status

# Перезапуск
pm2 restart dvor-granita

# Остановка
pm2 stop dvor-granita

# Просмотр логов (в реальном времени)
pm2 logs dvor-granita

# Просмотр последних 100 строк логов
pm2 logs dvor-granita --lines 100

# Мониторинг ресурсов
pm2 monit
```

### Обновление сайта (после изменений в GitHub)

```bash
cd /var/www/dvor-granita

# Получение последних изменений
git pull

# Установка новых зависимостей (если добавлялись)
npm install

# Пересборка
npm run build

# Применение изменений базы данных (если были)
npm run db:push

# Перезапуск
pm2 restart dvor-granita
```

### Управление Nginx

```bash
# Перезапуск
systemctl restart nginx

# Проверка статуса
systemctl status nginx

# Проверка конфигурации
nginx -t

# Просмотр логов ошибок
tail -f /var/log/nginx/error.log
```

### Бэкап базы данных

```bash
# Создание бэкапа
pg_dump "postgresql://пользователь:пароль@хост:5432/имя_базы" > backup_$(date +%Y%m%d).sql

# Восстановление из бэкапа
psql "postgresql://пользователь:пароль@хост:5432/имя_базы" < backup_20240101.sql
```

---

## Чеклист после деплоя

- [ ] Сайт открывается по адресу https://dvor-granita.ru
- [ ] Работает HTTPS (замочек в браузере)
- [ ] www.dvor-granita.ru перенаправляет на dvor-granita.ru
- [ ] Админ-панель доступна (/admin)
- [ ] Изображения товаров отображаются
- [ ] Формы заказов работают
- [ ] Telegram-бот отправляет уведомления
- [ ] Чат работает

---

## Поддержка

При возникновении проблем:
1. Проверьте логи: `pm2 logs dvor-granita`
2. Проверьте статус: `pm2 status`
3. Проверьте Nginx: `nginx -t` и `tail -f /var/log/nginx/error.log`

---

*Документ создан: Январь 2026*
