# Lightrun — Гармония тела и разума

Быстрый, легковесный информационный веб-сайт о здоровом образе жизни. Без регистрации, без зависимостей, без серверной логики. Чистый HTML + CSS + JavaScript.

## 🌿 О проекте

Lightrun — это статический информационный ресурс, предоставляющий практичные и научно обоснованные знания о:
- **Правильном питании** — сбалансированный рацион, нутриенты, осознанное питание
- **Физической активности** — рекомендации ВОЗ, программы тренировок, йога, дыхание
- **Осознанности и философии** — медитация, управление стрессом, дзен-практики
- **Здоровых отношениях** — эмоциональный интеллект, коммуникация, границы

Сайт выполнен в пастельных природных тонах с минималистичным современным дизайном.

## 📁 Структура проекта

```
lightrun/
├── index.html              # Главная страница
├── nutrition.html          # Правильное питание
├── fitness.html            # Физическая активность
├── philosophy.html         # Осознанность и Дзен
├── relationships.html      # Отношения с собой и другими
├── css/
│   └── style.css           # Стили сайта (пастельные природные тона)
├── js/
│   └── main.js             # Интерактивность (меню, аккордеон, анимации)
├── images/                 # Директория для изображений (опционально)
├── AGENTS.MD               # Описание проекта для AI-агентов
└── README.md               # Этот файл
```

## 🚀 Быстрый старт (локально)

### Вариант 1: Простое открытие файла

Просто откройте файл `index.html` в браузере двойным кликом. Сайт работает полностью локально без сервера.

### Вариант 2: Простой HTTP-сервер (Python)

```bash
# Python 3
python3 -m http.server 8000

# Откройте в браузере: http://localhost:8000
```

### Вариант 3: Node.js

```bash
# Установите простой HTTP-сервер
npx serve .

# Или используйте live-server с горячей перезагрузкой
npx live-server --port=8000
```

### Вариант 4: PHP

```bash
php -S localhost:8000
```

---

## 🖥️ Деплой на Linux-сервер

### Полная инструкция по установке и настройке

#### 1. Подготовка сервера

Подключитесь к серверу по SSH:

```bash
ssh user@your-server-ip
```

Обновите систему:

```bash
# Ubuntu/Debian
sudo apt update && sudo apt upgrade -y

# CentOS/RHEL/Fedora
sudo dnf update -y
```

#### 2. Установка Nginx

```bash
# Ubuntu/Debian
sudo apt install nginx -y

# CentOS/RHEL/Fedora
sudo dnf install nginx -y
```

Запустите и добавьте в автозагрузку:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Проверьте статус:

```bash
sudo systemctl status nginx
```

#### 3. Загрузка файлов сайта

**Способ A: через SCP (с локального компьютера)**

```bash
# С локальной машины загрузите файлы на сервер
scp -r ./* user@your-server-ip:/var/www/lightrun/
```

**Способ B: через Git (на сервере)**

```bash
# Установите git, если ещё не установлен
sudo apt install git -y

# Создайте директорию и клонируйте репозиторий
sudo mkdir -p /var/www/lightrun
cd /var/www/lightrun
sudo git clone https://github.com/your-repo/lightrun.git .
```

**Способ C: через rsync (для синхронизации)**

```bash
# С локальной машины
rsync -avz --progress ./ user@your-server-ip:/var/www/lightrun/
```

#### 4. Настройка прав доступа

```bash
# Создайте директорию для сайта
sudo mkdir -p /var/www/lightrun

# Установите владельца (www-data — стандартный пользователь Nginx в Ubuntu/Debian)
sudo chown -R www-data:www-data /var/www/lightrun

# Установите права
sudo chmod -R 755 /var/www/lightrun
```

> **Примечание:** В CentOS/RHEL пользователь nginx может называться `nginx` вместо `www-data`. Проверьте: `grep -E '^(user|group)' /etc/nginx/nginx.conf`

#### 5. Конфигурация Nginx

Создайте конфигурационный файл:

```bash
sudo nano /etc/nginx/sites-available/lightrun
```

Вставьте следующую конфигурацию:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name your-domain.com www.your-domain.com;
    # Замените your-domain.com на ваш домен или IP-адрес сервера

    root /var/www/lightrun;
    index index.html;

    # Основные настройки безопасности и производительности
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Кэширование статических файлов
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|webp|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Gzip-сжатие
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 256;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml
        application/rss+xml
        image/svg+xml;

    # Обработка HTML
    location / {
        try_files $uri $uri/ =404;
    }

    # Запрет доступа к скрытым файлам
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    # Страницы ошибок
    error_page 404 /index.html;
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}
```

> **Если у вас нет директории `sites-available`** (CentOS/RHEL), создайте конфиг в `/etc/nginx/conf.d/lightrun.conf` с тем же содержимым.

Активируйте конфигурацию:

```bash
# Ubuntu/Debian
sudo ln -s /etc/nginx/sites-available/lightrun /etc/nginx/sites-enabled/

# Удалите стандартный конфиг (если мешает)
sudo rm -f /etc/nginx/sites-enabled/default
```

Проверьте конфигурацию:

```bash
sudo nginx -t
```

Перезагрузите Nginx:

```bash
sudo systemctl reload nginx
```

#### 6. Настройка firewall

```bash
# Ubuntu/Debian (UFW)
sudo ufw allow 'Nginx Full'
sudo ufw allow OpenSSH
sudo ufw enable

# CentOS/RHEL (firewalld)
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

#### 7. Настройка SSL (Let's Encrypt) — опционально, но рекомендуется

```bash
# Установите Certbot
sudo apt install certbot python3-certbot-nginx -y  # Ubuntu/Debian
# или
sudo dnf install certbot python3-certbot-nginx -y  # Fedora
# или
sudo yum install certbot python3-certbot-nginx -y  # CentOS/RHEL

# Получите SSL-сертификат
sudo certbot --nginx -d your-domain.com -d www.your-domain.com

# Certbot автоматически обновит конфигурацию Nginx для HTTPS

# Проверьте автоматическое обновление
sudo certbot renew --dry-run
```

Certbot автоматически настроит cron для обновления сертификатов.

#### 8. Настройка SELinux (для CentOS/RHEL/Fedora)

Если SELinux включён, разрешите Nginx доступ к файлам:

```bash
# Проверьте статус SELinux
sestatus

# Если Enforcing, настройте контексты
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/lightrun(/.*)?"
sudo restorecon -Rv /var/www/lightrun

# Разрешите сетевые подключения
sudo setsebool -P httpd_can_network_connect on
```

#### 9. Проверка работоспособности

```bash
# Локальная проверка
curl -I http://localhost

# Внешняя проверка
curl -I http://your-server-ip
curl -I https://your-domain.com

# Проверка заголовков безопасности
curl -I https://your-domain.com | grep -E '(X-Frame|X-Content|X-XSS|Strict-Transport)'
```

#### 10. Мониторинг и логирование

```bash
# Логи Nginx
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# Статус Nginx
sudo systemctl status nginx

# Тест конфигурации
sudo nginx -t
```

---

## 🐳 Альтернатива: Docker

Если предпочитаете контейнеризацию:

### Dockerfile

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Запуск

```bash
# Сборка образа
docker build -t lightrun .

# Запуск контейнера
docker run -d --name lightrun -p 80:80 lightrun

# С volume для горячей перезагрузки
docker run -d --name lightrun -p 80:80 -v $(pwd):/usr/share/nginx/html:ro lightrun
```

### Docker Compose

```yaml
version: '3.8'
services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - .:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    restart: unless-stopped
```

```bash
docker-compose up -d
```

---

## 🔧 Обновление контента

После изменения файлов обновите сайт на сервере:

```bash
# Если через Git
cd /var/www/lightrun
sudo git pull origin main

# Если через rsync (с локальной машины)
rsync -avz --delete ./ user@your-server-ip:/var/www/lightrun/

# Изменения вступают в силу мгновенно (Nginx отдаёт файлы напрямую)
```

---

## ⚡ Оптимизация производительности

### Проверка скорости

```bash
# Проверка времени ответа
time curl -o /dev/null -s http://your-domain.com

# Проверка размера страницы
curl -s http://your-domain.com | wc -c

# Gzip-тест
curl -H "Accept-Encoding: gzip" -I http://your-domain.com
```

### Дополнительные оптимизации

1. **Кэширование браузера** — уже настроено в конфиге Nginx
2. **Gzip** — уже включён в конфиге
3. **HTTP/2** — включается при настройке SSL:
   ```nginx
   listen 443 ssl http2;
   listen [::]:443 ssl http2;
   ```

---

## 🛡️ Безопасность

Сайт статический, что уже значительно безопаснее динамических приложений. Дополнительные меры:

- ✅ SSL-сертификат (Let's Encrypt)
- ✅ HTTP-заголовки безопасности (настроены)
- ✅ Запрет доступа к скрытым файлам
- ✅ Нет серверного кода = нет уязвимостей серверных языков
- ✅ Нет базы данных = нет SQL-инъекций

---

## 📋 Системные требования

- **Для разработки:** любой современный браузер
- **Для деплоя:** Linux-сервер с Nginx (или Apache)
- **RAM:** 512 MB минимум (Nginx + Linux)
- **Диск:** ~10 MB (сайт) + ~50 MB (система)
- **CPU:** 1 vCPU достаточно

---

## 📄 Лицензия

Содержимое сайта предоставляется для свободного использования.

---

## 🤝 Поддержка

При возникновении проблем:

1. Проверьте логи Nginx: `sudo tail -f /var/log/nginx/error.log`
2. Проверьте конфигурацию: `sudo nginx -t`
3. Проверьте права доступа: `ls -la /var/www/lightrun/`
4. Проверьте firewall: `sudo ufw status` или `sudo firewall-cmd --list-all`
5. Проверьте SELinux (CentOS): `sestatus`
