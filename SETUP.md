# ========================================
# SILA Platform - Quick Setup Guide
# دليل الإعداد السريع
# ========================================

## 🚀 خطوات الإعداد السريعة (5 دقائق)

### الخطوة 1: إعداد Supabase

1. **إنشاء مشروع جديد**
   - اذهب إلى: https://supabase.com
   - اضغط "New Project"
   - اختر اسم المشروع: `sila-platform`
   - اختر كلمة مرور قوية
   - اختر المنطقة الأقرب لك

2. **تنفيذ SQL Schema**
   - في لوحة تحكم Supabase، اذهب إلى: **SQL Editor**
   - اضغط "New Query"
   - انسخ محتوى ملف `database/schema.sql` بالكامل
   - الصقه في المحرر
   - اضغط "Run" أو F5
   - انتظر حتى تظهر رسالة النجاح ✅

3. **الحصول على مفاتيح API**
   - اذهب إلى: **Settings** → **API**
   - انسخ:
     * **Project URL**: `https://xxxxx.supabase.co`
     * **anon public**: المفتاح العام
     * **service_role**: المفتاح السري

### الخطوة 2: تكوين المشروع

1. **تحديث ملف config.php**
   ```bash
   افتح: api/config.php
   ```

2. **استبدل المفاتيح**
   ```php
   define('SUPABASE_URL', 'https://your-project.supabase.co');
   define('SUPABASE_KEY', 'your-anon-key-here');
   define('SUPABASE_SERVICE_KEY', 'your-service-role-key-here');
   ```

### الخطوة 3: تشغيل المشروع

#### الطريقة 1: PHP Built-in Server (الأسهل)
```bash
cd sila_pack
php -S localhost:8000
```
افتح المتصفح: http://localhost:8000

#### الطريقة 2: XAMPP/WAMP
1. انسخ مجلد `sila_pack` إلى:
   - XAMPP: `C:\xampp\htdocs\`
   - WAMP: `C:\wamp64\www\`
2. شغّل Apache
3. افتح: http://localhost/sila_pack

#### الطريقة 3: Live Server (VS Code)
1. ثبّت إضافة "Live Server"
2. انقر بزر الماوس الأيمن على `index.html`
3. اختر "Open with Live Server"

### الخطوة 4: اختبار النظام

1. **اختبار الصفحة الرئيسية**
   - افتح: http://localhost:8000
   - تحقق من ظهور الصفحة بشكل صحيح
   - جرّب تبديل اللغات

2. **اختبار التسجيل**
   - اذهب إلى: http://localhost:8000/register.html
   - املأ النموذج
   - اضغط "إنشاء الحساب"
   - يجب أن تظهر رسالة نجاح ✅

3. **اختبار تسجيل الدخول**
   - استخدم البيانات التجريبية:
     * Email: `test@sila-platform.com`
     * Password: `123456`
   - أو استخدم الحساب الذي أنشأته

4. **اختبار نموذج الاتصال**
   - اذهب إلى: http://localhost:8000/contact.html
   - املأ النموذج
   - اضغط "إرسال"
   - تحقق من حفظ الرسالة في Supabase

---

## ✅ قائمة التحقق

- [ ] إنشاء مشروع Supabase
- [ ] تنفيذ SQL Schema
- [ ] نسخ مفاتيح API
- [ ] تحديث config.php
- [ ] تشغيل الخادم المحلي
- [ ] اختبار الصفحة الرئيسية
- [ ] اختبار التسجيل
- [ ] اختبار تسجيل الدخول
- [ ] اختبار نموذج الاتصال

---

## 🔧 حل المشاكل الشائعة

### المشكلة: "Failed to load translations"
**الحل:**
- تأكد من وجود ملفات `assets/lang/*.json`
- تحقق من المسار الصحيح للملفات

### المشكلة: "CORS Error"
**الحل:**
- في Supabase: Settings → API → CORS Origins
- أضف: `http://localhost:8000`
- أو: `*` للسماح لجميع النطاقات (للتطوير فقط)

### المشكلة: "Connection refused"
**الحل:**
- تأكد من تشغيل خادم PHP
- تحقق من رقم المنفذ (Port)
- جرّب منفذ آخر: `php -S localhost:8080`

### المشكلة: "Invalid credentials"
**الحل:**
- تحقق من صحة مفاتيح Supabase في `config.php`
- تأكد من نسخ المفاتيح كاملة بدون مسافات

### المشكلة: "Table does not exist"
**الحل:**
- تأكد من تنفيذ `schema.sql` بنجاح
- في Supabase: Table Editor → تحقق من وجود الجداول
- أعد تنفيذ SQL Schema

---

## 📊 التحقق من قاعدة البيانات

### في Supabase Table Editor، يجب أن ترى:

1. **users** - جدول المستخدمين
2. **contacts** - جدول الرسائل
3. **service_requests** - طلبات الخدمات
4. **subscriptions** - الاشتراكات
5. **analytics** - الإحصائيات
6. **notifications** - الإشعارات

### اختبار البيانات التجريبية:

```sql
-- في SQL Editor
SELECT * FROM users WHERE email = 'test@sila-platform.com';
```

يجب أن يظهر مستخدم واحد.

---

## 🌐 نشر الموقع (Production)

### 1. اختيار استضافة

**خيارات مجانية:**
- Vercel (للواجهة الأمامية)
- Netlify (للواجهة الأمامية)
- 000webhost (PHP + MySQL)
- InfinityFree (PHP + MySQL)

**خيارات مدفوعة:**
- HostGator
- Bluehost
- SiteGround
- DigitalOcean

### 2. رفع الملفات

```bash
# عبر FTP
- استخدم FileZilla أو WinSCP
- ارفع جميع الملفات إلى public_html

# عبر Git
git init
git add .
git commit -m "Initial commit"
git push origin main
```

### 3. تكوين الإنتاج

1. **تحديث config.php**
   - استخدم مفاتيح Supabase الحقيقية
   - فعّل HTTPS

2. **تأمين الموقع**
   - استخدم HTTPS (شهادة SSL)
   - فعّل RLS في Supabase
   - أخفِ مفتاح service_role

3. **تحسين الأداء**
   - ضغط الصور
   - تصغير CSS/JS
   - تفعيل التخزين المؤقت (Caching)

---

## 📱 تحويل إلى PWA

### 1. إنشاء manifest.json

```json
{
  "name": "صِلَة - SILA Platform",
  "short_name": "SILA",
  "description": "منصة العلاقات العامة والتواصل الرقمي",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#1e3a8a",
  "theme_color": "#1e3a8a",
  "orientation": "portrait",
  "icons": [
    {
      "src": "assets/images/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "assets/images/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

### 2. إضافة إلى HTML

```html
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#1e3a8a">
```

### 3. إنشاء Service Worker (اختياري)

```javascript
// sw.js
self.addEventListener('install', (e) => {
  e.waitUntil(
    caches.open('sila-v1').then((cache) => {
      return cache.addAll([
        '/',
        '/index.html',
        '/assets/css/style.css',
        '/assets/js/main.js'
      ]);
    })
  );
});
```

---

## 🎯 الخطوات التالية

بعد الإعداد الناجح:

1. **تخصيص المحتوى**
   - عدّل النصوص في ملفات اللغات
   - أضف صور حقيقية
   - حدّث معلومات الاتصال

2. **إضافة ميزات**
   - نظام الدفع (Stripe/PayPal)
   - إشعارات البريد الإلكتروني
   - لوحة تحكم الإدارة

3. **تحسين SEO**
   - أضف meta tags
   - أنشئ sitemap.xml
   - سجّل في Google Search Console

4. **التسويق**
   - ربط حسابات السوشيال ميديا
   - إنشاء محتوى تسويقي
   - إطلاق حملات إعلانية

---

## 📞 الدعم الفني

إذا واجهت أي مشاكل:

1. **راجع README.md** - يحتوي على شرح مفصل
2. **تحقق من Console** - افتح Developer Tools في المتصفح
3. **راجع Supabase Logs** - في لوحة التحكم
4. **تواصل معنا** - info@sila-platform.com

---

## 🎉 تهانينا!

موقع صِلَة جاهز الآن! 🚀

ابدأ باستخدام المنصة وشارك رابطها مع عملائك.

**صُنع بـ ❤️ لمنصة صِلَة**
