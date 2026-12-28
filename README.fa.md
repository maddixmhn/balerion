<div dir="rtl">

# Balerion

[English](README.md) · نسخهٔ زنده: [Balerion](https://maddixmhn-balerion.vercel.app) · [Dashyar](https://dashyar.vercel.app)

وب‌سایت دوزبانه با رابط React، Vite، TypeScript و Tailwind و سمت سرور Django، DRF و JWT.

## اجرای سمت سرور

</div>

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py create_admin_user --email YOUR_EMAIL --password YOUR_STRONG_PASSWORD
python manage.py seed_initial_content
python manage.py runserver
```

<div dir="rtl">

## اجرای رابط

</div>

```bash
npm ci
npm run dev
```

<div dir="rtl">

رابط روی `http://localhost:3000` باز می‌شود و `/api` را به Django می‌فرستد. پنل مدیریت در `http://localhost:8000/admin/` است.

## انتشار

- رابط در Vercel: `VITE_API_URL` را برابر نشانی سمت سرور بگذارید.
- سمت سرور: `DEBUG=False`، `ALLOWED_HOSTS`، `CORS_ALLOWED_ORIGINS` و `CSRF_TRUSTED_ORIGINS` را تنظیم کنید.

</div>
