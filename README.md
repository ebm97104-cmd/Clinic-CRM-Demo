# Clinic CRM Demo v0.9
[![Interactive Demo](https://img.shields.io/badge/Interactive_Demo-Try_Now-0D9488?style=for-the-badge&logo=github)](https://ebm97104-cmd.github.io/Clinic-CRM-Demo/)

**A Persian, RTL clinic-management demo built with Python and Django.**

> Portfolio / educational demonstration only. This repository is not certified or approved for real clinical use. Do not store real patient information in this demo.

## Interactive portfolio / دموی تعاملی

[Open demo files / فایل‌های دمو](docs/index.html) · [Screenshots / تصاویر](docs/gallery.html) · [Installation / راهنمای نصب](HELP.md)

To launch in a browser without installing Django, enable GitHub Pages: Settings → Pages → Deploy from a branch → main → /docs → Save. Open the published URL shown by GitHub. Alternatively download the repository and open `docs/index.html` locally.

برای اجرای دمو بدون نصب جنگو، در تنظیمات Pages شاخه main و پوشه /docs را انتخاب کنید. یا فایل docs/index.html را پس از استخراج پروژه در مرورگر باز کنید.

The static demo is a frontend simulation with fictional data, not a live Django deployment. Changes reset on reload. / دمو شبیه‌سازی فرانت‌اند است و تغییرات با بازخوانی صفحه پاک می‌شوند.

## Quick start / شروع سریع

See **[HELP.md — How to Run the Project](HELP.md)** for step-by-step instructions in English and Persian.

برای راهنمای مرحله‌به‌مرحله اجرای پروژه به فایل **[HELP.md — راهنمای اجرا](HELP.md)** مراجعه کنید.

## Overview

Clinic CRM Demo is a Django-based clinic workflow prototype. The interface is primarily Persian (RTL), with Jalali-calendar support in the appointment workflow.

### Demonstrated modules

- Clinic dashboard and quick navigation
- Patient registration and patient profiles
- Doctor directory and doctor schedules
- Appointment booking, cancellation and availability checks
- Jalali date utilities and appointment calendar components
- Basic medical encounter / clinical-record workflows
- Reception and doctor-oriented dashboard views
- Basic invoices, payments and clinic reports
- Django authentication and role-related access controls

The exact availability of features depends on the configured user roles and the data entered into the demo database.

## Screenshots / تصاویر واقعی

Actual dashboard from an earlier development build (cropped and anonymized):

![Clinic CRM dashboard](docs/screenshots/dashboard.png)

[Gallery / گالری](docs/gallery.html)

## Technology

- Python 3.12+
- Django 6.0.x
- SQLite for local demonstration
- Pillow
- jdatetime
- HTML, CSS and JavaScript

## Run locally (Windows, macOS or Linux)

### 1. Clone the repository

```bash
git clone https://github.com/<your-account>/Clinic-CRM-Demo.git
cd Clinic-CRM-Demo
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

Windows CMD:

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure the local demo

The settings read configuration from environment variables. The built-in fallback secret is for local development only. For a local environment, you can set a fresh secret key before starting the app.

PowerShell:

```powershell
$env:DJANGO_SECRET_KEY = "replace-this-with-a-long-random-development-key"
$env:DJANGO_DEBUG = "1"
$env:DJANGO_ALLOWED_HOSTS = "127.0.0.1,localhost"
```

CMD:

```bat
set DJANGO_SECRET_KEY=replace-this-with-a-long-random-development-key
set DJANGO_DEBUG=1
set DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
```

macOS / Linux:

```bash
export DJANGO_SECRET_KEY='replace-this-with-a-long-random-development-key'
export DJANGO_DEBUG=1
export DJANGO_ALLOWED_HOSTS='127.0.0.1,localhost'
```

### 5. Initialize the database and create an administrator

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Start the development server

```bash
python manage.py runserver 127.0.0.1:8000
```

Open:

- Public site: http://127.0.0.1:8000/
- Clinic dashboard: http://127.0.0.1:8000/crm/
- Django administration: http://127.0.0.1:8000/admin/

The Django development server is for local demonstration only, not production deployment.

## Demo data

The repository includes a Django management command for generating fictional demo data:

```bash
python manage.py seed_demo
```

Run it only against a fresh demo database. Do not mix generated sample records with real patient information.

## Tests and checks

```bash
python manage.py check
python manage.py test
```

The latest test report supplied during development recorded **12 tests passing**. This public repository export has not been independently re-run in the current packaging environment, so run the commands above after installation and review the output on your machine.

## Known limitations

This is a portfolio snapshot, not a production-ready medical information system. Before any real-world deployment, the application needs an independent security and privacy review, production-grade database and deployment configuration, robust record-level authorization, secure private-file handling, backup/restore validation, audit coverage, and broader workflow testing. Some advanced functions discussed during product planning (such as SMS, insurance integrations, multi-branch operations, advanced accounting, advanced inventory, and AI features) are not part of this demo snapshot.

## Security and privacy

- No production database, uploaded media, customer records, or production credentials are included in this repository snapshot.
- Use fictional data only.
- Never commit `.env` files, SQLite databases, uploaded files, secret keys, passwords, or customer data.
- `DEBUG` must be disabled and a unique secret key and appropriate allowed hosts must be configured for any deployment. This demo is not approved for deployment with real patient data.

## Repository structure

```text
account/       Custom user model and account workflows
appointments/  Appointment scheduling and Jalali date helpers
core/          Public pages and shared core views
doctors/       Doctor directory and schedules
operations/    Clinic dashboard, workflows and reports
patients/      Patient profiles
clinic/        Django project settings and URL configuration
templates/     Shared templates
static/        Project CSS and JavaScript
manage.py
requirements.txt
```

## License

No open-source license is granted in this repository. Unless a separate license is added by the copyright holder, all rights are reserved. You may view the code on GitHub, but copying, modifying, redistributing or using it commercially is not granted by this notice.

---

# فارسی

## معرفی

**Clinic CRM Demo v0.9** یک نمونه نرم‌افزار مدیریت کلینیک است که با Python و Django ساخته شده است. رابط کاربری عمدتاً فارسی و راست‌چین است و بخش نوبت‌دهی از ابزارهای تاریخ شمسی استفاده می‌کند.

> این مخزن صرفاً برای نمایش نمونه‌کار و اهداف آموزشی منتشر شده است. نرم‌افزار برای استفاده درمانی واقعی تأیید یا گواهی نشده است. اطلاعات واقعی بیماران را در این نسخه ذخیره نکنید.

### ماژول‌های موجود در نمونه

- داشبورد کلینیک و دسترسی سریع به بخش‌ها
- ثبت‌نام و پروفایل بیماران
- فهرست پزشکان و برنامه کاری
- ثبت، لغو و بررسی دسترس‌پذیری نوبت‌ها
- ابزارهای تاریخ شمسی و اجزای تقویم نوبت‌دهی
- گردش‌کار پایه پرونده و سوابق پزشکی
- نماهای مربوط به پذیرش و پزشک
- فاکتور، پرداخت و گزارش‌های پایه
- احراز هویت Django و کنترل دسترسی مبتنی بر نقش

فعال بودن هر قابلیت به نقش کاربر و اطلاعاتی که در دیتابیس آزمایشی ثبت می‌شود بستگی دارد.

## فناوری‌ها

- Python 3.12 یا بالاتر
- Django 6.0.x
- SQLite برای اجرای محلی و آزمایشی
- Pillow و jdatetime
- HTML، CSS و JavaScript

## اجرای محلی در ویندوز، مک یا لینوکس

۱. مخزن را دریافت و وارد پوشه `clinic` شوید:

```bash
git clone https://github.com/<your-account>/Clinic-CRM-Demo.git
cd Clinic-CRM-Demo
```

۲. محیط مجازی بسازید و فعال کنید:

ویندوز CMD:

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate
```

PowerShell:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

مک و لینوکس:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

۳. وابستگی‌ها را نصب کنید:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

۴. متغیرهای محیطی توسعه محلی را تنظیم کنید:

CMD:

```bat
set DJANGO_SECRET_KEY=یک-کلید-تصادفی-طولانی-برای-محیط-محلی
set DJANGO_DEBUG=1
set DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
```

PowerShell:

```powershell
$env:DJANGO_SECRET_KEY = "یک-کلید-تصادفی-طولانی-برای-محیط-محلی"
$env:DJANGO_DEBUG = "1"
$env:DJANGO_ALLOWED_HOSTS = "127.0.0.1,localhost"
```

۵. دیتابیس را ایجاد و مدیر را تعریف کنید:

```bash
python manage.py migrate
python manage.py createsuperuser
```

۶. سرور توسعه را اجرا کنید:

```bash
python manage.py runserver 127.0.0.1:8000
```

نشانی‌ها:

- سایت عمومی: http://127.0.0.1:8000/
- داشبورد کلینیک: http://127.0.0.1:8000/crm/
- مدیریت Django: http://127.0.0.1:8000/admin/

سرور توسعه Django فقط برای نمایش و آزمایش محلی است و برای محیط عملیاتی مناسب نیست.

## داده‌های آزمایشی

برای ایجاد اطلاعات ساختگی از دستور زیر استفاده کنید. آن را فقط روی دیتابیس آزمایشی و تازه اجرا کنید:

```bash
python manage.py seed_demo
```

اطلاعات ساختگی را با اطلاعات واقعی بیماران مخلوط نکنید.

## تست و بررسی

```bash
python manage.py check
python manage.py test
```

آخرین گزارش تست ارائه‌شده در زمان توسعه، موفقیت **۱۲ تست** را نشان می‌داد. این خروجی در محیط بسته‌بندی فعلی دوباره اجرا نشده است؛ پس پس از نصب، دستورات بالا را روی سیستم خود اجرا کنید.

## محدودیت‌ها

این نسخه یک نمونه‌کار است و نرم‌افزار آماده بهره‌برداری پزشکی محسوب نمی‌شود. پیش از هرگونه استفاده واقعی، بررسی مستقل امنیت و حریم خصوصی، پایگاه داده و استقرار مناسب، کنترل دسترسی در سطح پرونده، حفاظت از فایل‌های خصوصی، آزمون پشتیبان‌گیری و بازیابی، ثبت کامل رویدادها و تست گسترده گردش‌کارها ضروری است. قابلیت‌های پیشرفته‌ای مانند پیامک، اتصال بیمه، چند شعبه، حسابداری پیشرفته، انبارداری پیشرفته و هوش مصنوعی در این نسخه ارائه نشده‌اند.

## امنیت و حریم خصوصی

- دیتابیس عملیاتی، فایل‌های رسانه‌ای آپلودشده، اطلاعات مشتریان و اعتبارنامه‌های تولیدی در این بسته وجود ندارند.
- فقط از داده‌های ساختگی استفاده کنید.
- فایل‌های `.env`، دیتابیس SQLite، فایل‌های آپلودی، کلیدهای محرمانه، رمزها و اطلاعات مشتریان را در GitHub قرار ندهید.
- برای هر استقرار واقعی باید DEBUG غیرفعال و کلید محرمانه یکتا و میزبان‌های مجاز تنظیم شوند. این نسخه برای نگهداری اطلاعات واقعی بیماران تأیید نشده است.

## مجوز

در این مخزن مجوز متن‌باز اعطا نشده است. مگر اینکه مالک حق نشر مجوز جداگانه‌ای اضافه کند، تمام حقوق محفوظ است. مشاهده کد در GitHub به‌معنای اعطای حق کپی، تغییر، بازتوزیع یا استفاده تجاری نیست.
