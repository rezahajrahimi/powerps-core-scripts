# PowerPs Core Install Scripts

اسکریپت نصب و به‌روزرسانی خودکار هستهٔ [telegram-vpn-seller-bot-v2](https://github.com/rezahajrahimi/telegram-vpn-seller-bot-v2) و بیلد وب‌اپ [powerps-webapp](https://github.com/rezahajrahimi/powerps-webapp) (خروجی Flutter از [power_ps_front_3](https://github.com/rezahajrahimi/power_ps_front_3)).

> **Open Source:** سورس هسته رمزگذاری نمی‌شود. برای توسعهٔ محلی با Docker به README هسته مراجعه کنید.
>
> اگر از پروژه استفاده می‌کنید، می‌توانید از طریق کیف‌پول‌های کریپتو در README هسته / وب‌اپ دونیت کنید. در پنل ادمین هم هر چند روز یک‌بار یادآوری حمایت نمایش داده می‌شود.

## نصب سریع (Ubuntu 24.04)

```sh
sudo bash -c "$(curl -sL https://raw.githubusercontent.com/rezahajrahimi/powerps-core-scripts/refs/heads/main/install.sh)"
```

نصب غیرتعاملی:

```sh
sudo POWERPS_AUTO_INSTALL=1 \
  POWERPS_BOT_TOKEN='bot...' \
  POWERPS_ADMIN_ID='123456' \
  bash -c "$(curl -sL https://raw.githubusercontent.com/rezahajrahimi/powerps-core-scripts/refs/heads/main/install.sh)"
```

## این اسکریپت چه کار می‌کند؟

1. PHP **8.4** و پکیج‌های لازم را نصب می‌کند
2. Composer رسمی را در `/usr/local/bin/composer` می‌گذارد
3. ریپوی `telegram-vpn-seller-bot-v2` را clone/update می‌کند
4. پیکربندی قدیمی phpBolt (اگر باشد) را پاک می‌کند
5. `composer install`، migrate، cron، queue و SSL را راه‌اندازی می‌کند
6. خروجی آمادهٔ وب‌اپ را از مخزن `powerps-webapp` نصب/به‌روز می‌کند (بیلد Flutter روی سرور انجام نمی‌شود؛ CI مخزن `power_ps_front_3` آن را می‌سازد)
7. Bot Token / Admin ID را در صورت خالی بودن می‌پرسد

## گزینه‌های منو

| گزینه | کار |
|-------|-----|
| 1 | نصب / به‌روزرسانی |
| 2 | حذف کامل |
| 3 | تنظیم SSL (Certbot) |

## مسیرهای مهم

| مسیر | توضیح |
|------|-------|
| `/var/www/html/laravel-app` | هسته Laravel |
| `/var/www/html/powerps-webapp` | وب‌اپ |
| `/var/www/html/laravel-app/.env` | تنظیمات |

## مهاجرت از نسخهٔ قدیمی (phpBolt)

```sh
sudo bash -c "$(curl -sL https://raw.githubusercontent.com/rezahajrahimi/powerps-core-scripts/refs/heads/main/fix-phpbolt.sh)"
sudo bash -c "$(curl -sL https://raw.githubusercontent.com/rezahajrahimi/powerps-core-scripts/refs/heads/main/install.sh)"
```

## Docker

برای محیط توسعه، از `docker compose` داخل مخزن هسته استفاده کنید (README همان مخزن).

## English

Installer for the open-source PowerPs Laravel core (`telegram-vpn-seller-bot-v2`) and Flutter web build (`powerps-webapp`).
