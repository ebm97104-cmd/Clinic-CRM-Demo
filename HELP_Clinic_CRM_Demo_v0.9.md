# HELP — How to Run Clinic CRM Demo v0.9

**راهنمای اجرا و مشاهده Clinic CRM Demo v0.9**

This guide explains how to run the project locally for portfolio/demo purposes. It does not deploy the application to the internet.

این راهنما نحوه اجرای محلی پروژه را برای مشاهده و بررسی نمونه‌کار توضیح می‌دهد. با این روش، نرم‌افزار روی کامپیوتر خودتان اجرا می‌شود و به‌صورت عمومی روی اینترنت منتشر نمی‌شود.

> **Important / مهم:** This is a demonstration project only. Use fictional data. Do not enter real patient information. The Django development server is not suitable for production.
>
> این پروژه صرفاً نمونه‌کار است. فقط از اطلاعات ساختگی استفاده کنید و اطلاعات واقعی بیماران را وارد نکنید. سرور توسعه Django برای استفاده عملیاتی مناسب نیست.

---

## 1. Requirements / پیش‌نیازها

- Python **3.12 or newer** (64-bit recommended) / پایتون نسخه ۳.۱۲ یا جدیدتر
- Git (optional, only if cloning the repository) / گیت (اختیاری)
- Internet connection for installing Python packages / اتصال اینترنت برای نصب کتابخانه‌ها

Check Python:

```bash
python --version
```

On Windows, if `python` is not recognized, try:

```bat
py --version
```

## 2. Get the project / دریافت پروژه

### Option A — Download ZIP (easiest) / روش ساده: دانلود ZIP

1. Open the GitHub repository page.
2. Select **Code → Download ZIP**.
3. Extract the ZIP file.
4. Open a terminal/Command Prompt in the extracted `Clinic-CRM-Demo` folder — the folder containing `manage.py`.

۱. صفحه مخزن GitHub را باز کنید.
۲. روی **Code → Download ZIP** کلیک کنید.
۳. فایل ZIP را از حالت فشرده خارج کنید.
۴. ترمینال یا CMD را در پوشه `Clinic-CRM-Demo` باز کنید؛ همان پوشه‌ای که فایل `manage.py` در آن قرار دارد.

### Option B — Clone with Git / دریافت با Git

```bash
git clone https://github.com/<YOUR-USERNAME>/Clinic-CRM-Demo.git
cd Clinic-CRM-Demo
```

Replace `<YOUR-USERNAME>` with the GitHub account that hosts the repository.

به‌جای `<YOUR-USERNAME>` نام کاربری GitHub مالک مخزن را قرار دهید.

## 3. Create a virtual environment / ساخت محیط مجازی

### Windows CMD

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate
```

### Windows PowerShell

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use the CMD instructions instead. You do not need to change the system execution policy.

اگر PowerShell اجازه فعال‌سازی نداد، از روش CMD استفاده کنید؛ نیازی به تغییر سیاست امنیتی ویندوز نیست.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

When activated, the terminal usually shows `(.venv)` at the beginning of the prompt.

پس از فعال‌سازی، معمولاً عبارت `(.venv)` در ابتدای خط فرمان نمایش داده می‌شود.

## 4. Install dependencies / نصب کتابخانه‌ها

Run these commands from the project folder, with the virtual environment activated:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

این دستورات را در پوشه اصلی پروژه و پس از فعال‌سازی محیط مجازی اجرا کنید.

## 5. Prepare the local database / آماده‌سازی دیتابیس محلی

```bash
python manage.py migrate
```

This creates the local SQLite database file (`db.sqlite3`) and applies the project migrations.

این دستور دیتابیس SQLite محلی (`db.sqlite3`) را ایجاد می‌کند و تغییرات ساختار دیتابیس را اعمال می‌کند.

## 6. Create a login account / ساخت حساب ورود

Create your own administrator account:

```bash
python manage.py createsuperuser
```

Follow the prompts to enter a username, email (if requested), and password. The password will not appear while typing; this is normal.

طبق راهنمای ترمینال، نام کاربری و رمز عبور دلخواه خود را وارد کنید. هنگام تایپ رمز، کاراکترها نمایش داده نمی‌شوند؛ این رفتار طبیعی است.

**No shared demo administrator password is provided.** Do not publish your own password in GitHub screenshots or issues.

**نام کاربری و رمز عبور مشترک یا از پیش تعیین‌شده‌ای ارائه نشده است.** رمز حساب خود را در GitHub یا تصاویر صفحه منتشر نکنید.

## 7. (Optional) Add fictional demo data / افزودن اطلاعات آزمایشی (اختیاری)

To populate an empty database with fictional patients, a doctor, schedules, appointments and a sample stock item, run:

```bash
python manage.py seed_demo
```

Run this only on a fresh/empty demo database. The command intentionally stops if patient, doctor or appointment records already exist. It creates fictional patient accounts but does not provide passwords for those accounts.

این دستور اطلاعات ساختگی شامل بیمار، پزشک، برنامه کاری، نوبت و یک قلم انبار ایجاد می‌کند. آن را فقط روی دیتابیس آزمایشی خالی اجرا کنید. اگر از قبل بیمار، پزشک یا نوبت وجود داشته باشد، دستور اجرا متوقف می‌شود. برای حساب‌های بیماران آزمایشی رمز ورود ارائه نشده است.

## 8. Check and start the application / بررسی و اجرای برنامه

Optional system check:

```bash
python manage.py check
```

Start the local development server:

```bash
python manage.py runserver 127.0.0.1:8000
```

Keep this terminal window open while using the application. To stop the server, return to the terminal and press `Ctrl + C`.

هنگام استفاده از نرم‌افزار، پنجره ترمینال را باز نگه دارید. برای متوقف کردن سرور، به همان پنجره برگردید و `Ctrl + C` را فشار دهید.

Open these addresses in your web browser:

| Page | URL |
|---|---|
| Public clinic website / سایت عمومی | http://127.0.0.1:8000/ |
| Clinic dashboard / داشبورد کلینیک | http://127.0.0.1:8000/crm/ |
| Django administration / مدیریت Django | http://127.0.0.1:8000/admin/ |

Log in using the administrator account you created in Step 6. Access to some pages depends on the user's role and configured demo data.

برای ورود از حساب مدیریتی‌ای استفاده کنید که در مرحله ۶ ساخته‌اید. دسترسی به بعضی صفحات به نقش کاربر و اطلاعات ثبت‌شده بستگی دارد.

## 9. Run automated tests / اجرای تست‌ها

```bash
python manage.py test
```

The command runs the automated tests included in this repository. A successful test run does not certify the application for real clinical use.

این دستور تست‌های خودکار موجود در مخزن را اجرا می‌کند. موفقیت تست‌ها به‌معنای تأیید نرم‌افزار برای استفاده درمانی واقعی نیست.

## 10. Common issues / خطاهای رایج

**`python` or `py` is not recognized**  
Install Python 3.12+ and enable the option to add Python to PATH during installation. Close and reopen the terminal.

**دستور `python` یا `py` شناخته نمی‌شود:** پایتون ۳.۱۲ یا جدیدتر را نصب کنید و هنگام نصب گزینه افزودن Python به PATH را فعال کنید. سپس ترمینال را ببندید و دوباره باز کنید.

**`No module named django`**  
Activate `.venv` and run `python -m pip install -r requirements.txt` again.

**خطای `No module named django`:** محیط مجازی `.venv` را فعال کنید و دستور نصب وابستگی‌ها را دوباره اجرا کنید.

**`That port is already in use`**  
Another process is using port 8000. Stop the other development server, or run:

```bash
python manage.py runserver 127.0.0.1:8001
```

**خطای اشغال بودن پورت:** سرور دیگری از پورت ۸۰۰۰ استفاده می‌کند. آن را متوقف کنید یا دستور بالا را با پورت ۸۰۰۱ اجرا کنید. در این صورت آدرس مرورگر نیز باید به `http://127.0.0.1:8001/` تغییر کند.

**PowerShell does not allow script activation**  
Use the Windows CMD activation command shown in Step 3.

**PowerShell اجازه فعال‌سازی نمی‌دهد:** از دستور فعال‌سازی CMD در مرحله ۳ استفاده کنید.

## 11. Data and security / اطلاعات و امنیت

- The local database is stored in `db.sqlite3` in the project root.
- Back up the database before deleting or replacing the project folder.
- Do not commit `db.sqlite3`, `.env`, uploaded media, passwords or secret keys.
- This demo uses local development settings and SQLite. It is not configured for production hosting or real patient records.

- دیتابیس محلی در فایل `db.sqlite3` در پوشه اصلی پروژه ذخیره می‌شود.
- پیش از حذف یا جایگزینی پوشه پروژه، از دیتابیس پشتیبان تهیه کنید.
- فایل‌های `db.sqlite3`، `.env`، مدارک بارگذاری‌شده، رمزها و کلیدهای محرمانه را در GitHub قرار ندهید.
- این نسخه با تنظیمات توسعه محلی و SQLite اجرا می‌شود و برای میزبانی عملیاتی یا نگهداری اطلاعات واقعی بیماران پیکربندی نشده است.

---

**Need more details? / راهنمای بیشتر:** See [`README.md`](README.md) for the project overview and [`SECURITY.md`](SECURITY.md) for security guidance.
