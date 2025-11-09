# منصة ثانوي — نسخة GitHub Pages + Proxy آمن للمساعد

هذه الحزمة تحتوي على:
- **موقع ثابت** جاهز للنشر على GitHub Pages (داخل الجذر).
- **خادمين اختياريين** لحماية مفتاح OpenAI:
  - Vercel Serverless (داخل `serverless/vercel`)
  - Cloudflare Workers (داخل `serverless/cloudflare`)

> 🔒 لا تضع مفتاح الـ API داخل كود الموقع. استخدم أحد الخوادم أعلاه.

---

## 1) نشر الموقع على GitHub Pages

1. أنشئ Repository جديد على GitHub (مثال: `thanaawy-education`).
2. ارفع كل الملفات والمجلدات من الجذر (ماعدا إذا أردت حذف مجلد `serverless` ليس ضروريًا للموقع نفسه).
3. افتح **Settings → Pages** واجعل **Source = main** و **Folder = /(root)** ثم Save.
4. رابط الموقع سيظهر بالشكل: `https://USERNAME.github.io/REPO/`.

---

## 2) تفعيل المساعد الذكي بأمان

### خيار A) Vercel Serverless (الموصى به لسهولة الإعداد)

1. ادخل لمجلد `serverless/vercel` كـ مشروع منفصل على Vercel.
2. أنشئ متغير بيئة على Vercel باسم: `OPENAI_API_KEY` (سرّي).
3. انشر المشروع. سيصبح لديك رابط مثل:
   `https://your-vercel-app.vercel.app/api/chat`
4. عد للموقع وثبّت الرابط في الملف: `assets/js/config.js` داخل `PROXY_URL`.
5. افتح صفحة `assistant.html` وجرب.

### خيار B) Cloudflare Workers

1. ثبت أداة Wrangler.
2. داخل `serverless/cloudflare`:
   ```bash
   npm init -y
   npm i --save-dev wrangler
   npx wrangler login
   npx wrangler secret put OPENAI_API_KEY
   npx wrangler deploy
   ```
3. ستحصل على رابط Worker (مثال: `https://thanaawy-proxy.YOUR_SUBDOMAIN.workers.dev`).
4. ضعه في `assets/js/config.js` داخل `PROXY_URL`.

---

## ملاحظات مهمة

- لا تشارك مفتاحك مع أحد.
- تأكد من تفعيل CORS في الخادم (مفعل هنا).
- يمكنك تغيير الموديل من `gpt-4o-mini` حسب خطتك.