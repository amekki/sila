# صِلَة – SILA Platform
## منصة العلاقات العامة والتواصل الرقمي

موقع ويب عصري ومتكامل بثلاث لغات (العربية، الإنجليزية، الفرنسية) مع نظام إدارة مستخدمين وقاعدة بيانات Supabase.

---

## 📋 المحتويات

- [المميزات](#المميزات)
- [التقنيات المستخدمة](#التقنيات-المستخدمة)
- [هيكل المشروع](#هيكل-المشروع)
- [التثبيت والإعداد](#التثبيت-والإعداد)
- [إعداد Supabase](#إعداد-supabase)
- [الصفحات المتوفرة](#الصفحات-المتوفرة)
- [الاستخدام](#الاستخدام)

---

## ✨ المميزات

### 🌍 دعم متعدد اللغات
- **3 لغات**: العربية (افتراضية)، الإنجليزية، الفرنسية
- تبديل سلس بين اللغات مع حفظ الاختيار في localStorage
- دعم RTL/LTR تلقائي

### 🎨 تصميم عصري وجذاب
- ألوان متدرجة (أزرق ملكي + ذهبي)
- حركات وتأثيرات سلسة (animations & transitions)
- تصميم متجاوب 100% (Responsive Design)
- خطوط عربية أنيقة (Cairo) وإنجليزية (Inter)

### 👥 نظام المستخدمين
- تسجيل حساب جديد
- تسجيل الدخول مع خيار "تذكرني"
- لوحة تحكم للمستخدمين
- إدارة العضويات (مجاني، أساسي، احترافي، مؤسسي)

### 📊 قاعدة بيانات Supabase
- تخزين بيانات المستخدمين
- حفظ رسائل الاتصال
- تتبع طلبات الخدمات
- إحصائيات الزيارات والتسجيلات

### 📱 تطبيق ويب (PWA Ready)
- يعمل كتطبيق على الهواتف
- سريع وخفيف
- تجربة مستخدم سلسة

---

## 🛠 التقنيات المستخدمة

### Frontend
- **HTML5**: هيكل الصفحات
- **CSS3**: التصميم والتنسيق
  - Flexbox & Grid
  - CSS Variables
  - Animations & Transitions
- **JavaScript (ES6+)**: التفاعلية
  - Fetch API
  - LocalStorage
  - Intersection Observer

### Backend
- **PHP 7.4+**: معالجة الطلبات
- **Supabase**: قاعدة البيانات
  - PostgreSQL
  - REST API
  - Authentication

### الخطوط والأيقونات
- **Google Fonts**: Cairo, Inter
- **Font Awesome 6**: الأيقونات

---

## 📁 هيكل المشروع

```
sila_pack/
├── index.html                 # الصفحة الرئيسية
├── about.html                 # حول صِلَة
├── who-we-are.html           # من نحن
├── services.html             # الخدمات
├── packages.html             # الباقات
├── contact.html              # اتصل بنا
├── login.html                # تسجيل الدخول
├── register.html             # التسجيل
├── dashboard.html            # لوحة التحكم
│
├── assets/
│   ├── css/
│   │   ├── style.css         # الأنماط الرئيسية
│   │   ├── responsive.css    # الأنماط المتجاوبة
│   │   └── auth.css          # أنماط صفحات التسجيل
│   │
│   ├── js/
│   │   ├── i18n.js          # نظام اللغات
│   │   └── main.js          # الوظائف الرئيسية
│   │
│   ├── lang/
│   │   ├── ar.json          # الترجمة العربية
│   │   ├── en.json          # الترجمة الإنجليزية
│   │   └── fr.json          # الترجمة الفرنسية
│   │
│   └── images/              # الصور والشعارات
│
├── api/
│   ├── config.php           # إعدادات Supabase
│   ├── register.php         # API التسجيل
│   ├── login.php            # API تسجيل الدخول
│   └── contact.php          # API الاتصال
│
└── README.md                # هذا الملف
```

---

## 🚀 التثبيت والإعداد

### المتطلبات
- خادم ويب (Apache/Nginx)
- PHP 7.4 أو أحدث
- حساب Supabase (مجاني)

### الخطوات

#### 1. تحميل الملفات
```bash
# نسخ المشروع إلى مجلد الخادم
cd /path/to/your/server
git clone [repository-url] sila_pack
# أو رفع الملفات يدوياً
```

#### 2. إعداد الخادم
تأكد من تفعيل:
- PHP
- cURL extension
- JSON extension

#### 3. إعداد Supabase (انظر القسم التالي)

---

## 🗄 إعداد Supabase

### 1. إنشاء مشروع جديد
1. اذهب إلى [supabase.com](https://supabase.com)
2. سجل دخول أو أنشئ حساب جديد
3. اضغط "New Project"
4. اختر اسم المشروع وكلمة مرور قوية

### 2. إنشاء الجداول (Tables)

#### جدول المستخدمين (users)
```sql
CREATE TABLE users (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(50),
    company VARCHAR(255),
    password VARCHAR(255) NOT NULL,
    membership_type VARCHAR(50) DEFAULT 'free',
    membership_status VARCHAR(50) DEFAULT 'active',
    membership_expiry TIMESTAMP,
    auth_token VARCHAR(255),
    token_expiry TIMESTAMP,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_auth_token ON users(auth_token);
```

#### جدول الاتصالات (contacts)
```sql
CREATE TABLE contacts (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    service_type VARCHAR(100),
    message TEXT NOT NULL,
    status VARCHAR(50) DEFAULT 'new',
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_contacts_status ON contacts(status);
CREATE INDEX idx_contacts_created_at ON contacts(created_at);
```

#### جدول طلبات الخدمات (service_requests)
```sql
CREATE TABLE service_requests (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    service_type VARCHAR(100) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending',
    details TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_service_requests_user_id ON service_requests(user_id);
CREATE INDEX idx_service_requests_status ON service_requests(status);
```

#### جدول الإحصائيات (analytics)
```sql
CREATE TABLE analytics (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    user_id UUID REFERENCES users(id),
    event_data JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_analytics_event_type ON analytics(event_type);
CREATE INDEX idx_analytics_created_at ON analytics(created_at);
```

### 3. الحصول على مفاتيح API

1. في لوحة تحكم Supabase، اذهب إلى **Settings** → **API**
2. انسخ:
   - **Project URL**: `https://xxxxx.supabase.co`
   - **anon/public key**: المفتاح العام
   - **service_role key**: مفتاح الخدمة (سري)

### 4. تحديث ملف config.php

افتح `api/config.php` وعدّل:

```php
define('SUPABASE_URL', 'https://your-project.supabase.co');
define('SUPABASE_KEY', 'your-anon-key-here');
define('SUPABASE_SERVICE_KEY', 'your-service-role-key-here');
```

⚠️ **مهم**: لا تشارك مفتاح `service_role` علناً!

---

## 📄 الصفحات المتوفرة

### 1. الصفحة الرئيسية (index.html)
- Hero section جذاب
- إحصائيات متحركة
- معاينة الخدمات
- Call-to-Action

### 2. حول صِلَة (about.html)
- نبذة عن المنصة
- الرؤية والرسالة
- القيم الأساسية

### 3. من نحن (who-we-are.html)
- قصة صِلَة
- فريق العمل
- منهجية العمل

### 4. الخدمات (services.html)
7 خدمات رئيسية:
- إدارة حسابات التواصل الاجتماعي
- إنتاج محتوى بصري ومرئي
- كتابة محتوى إعلامي وتسويقي
- استشارات علاقات عامة
- تغطية إعلامية للفعاليات
- دورات وورشات تدريبية
- إدارة الأزمات الإعلامية

### 5. الباقات (packages.html)
- باقة مجانية (تجربة)
- باقة أساسية
- باقة احترافية (الأكثر شعبية)
- باقة مؤسسية

### 6. اتصل بنا (contact.html)
- نموذج اتصال تفاعلي
- معلومات التواصل
- خريطة الموقع

### 7. تسجيل الدخول (login.html)
- نموذج تسجيل دخول
- خيار "تذكرني"
- رابط استعادة كلمة المرور

### 8. التسجيل (register.html)
- نموذج إنشاء حساب
- التحقق من البيانات
- الموافقة على الشروط

### 9. لوحة التحكم (dashboard.html)
- معلومات الحساب
- حالة العضوية
- الخدمات المطلوبة
- الإحصائيات

---

## 💻 الاستخدام

### تشغيل المشروع محلياً

#### باستخدام PHP Built-in Server
```bash
cd sila_pack
php -S localhost:8000
```

ثم افتح المتصفح على: `http://localhost:8000`

#### باستخدام XAMPP/WAMP
1. ضع المجلد في `htdocs` (XAMPP) أو `www` (WAMP)
2. شغّل Apache
3. افتح: `http://localhost/sila_pack`

### تغيير اللغة
- اضغط على أزرار اللغة في الشريط العلوي
- اللغة المختارة تُحفظ تلقائياً

### التسجيل وتسجيل الدخول
1. اذهب إلى صفحة التسجيل
2. املأ البيانات المطلوبة
3. سجّل دخول باستخدام البريد وكلمة المرور

### إرسال رسالة
1. اذهب إلى صفحة "اتصل بنا"
2. املأ النموذج
3. اضغط "إرسال"
4. ستُحفظ الرسالة في Supabase

---

## 🎨 التخصيص

### تغيير الألوان
افتح `assets/css/style.css` وعدّل المتغيرات:

```css
:root {
    --primary-color: #1e3a8a;      /* اللون الأساسي */
    --secondary-color: #d4af37;    /* اللون الثانوي */
    /* ... */
}
```

### إضافة محتوى جديد
1. أضف النص في ملفات اللغات (`assets/lang/*.json`)
2. استخدم `data-i18n="key.name"` في HTML
3. سيتم الترجمة تلقائياً

### تعديل الخطوط
في `<head>` بملفات HTML:
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont&display=swap" rel="stylesheet">
```

ثم في CSS:
```css
--font-arabic: 'YourFont', sans-serif;
```

---

## 🔒 الأمان

### نصائح مهمة:
1. **لا تشارك** مفاتيح Supabase علناً
2. استخدم **HTTPS** في الإنتاج
3. فعّل **Row Level Security (RLS)** في Supabase
4. قم بـ **تشفير كلمات المرور** (تم تطبيقه)
5. تحقق من **صحة المدخلات** (تم تطبيقه)

### إعداد RLS في Supabase
```sql
-- مثال: السماح للمستخدمين برؤية بياناتهم فقط
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own data"
ON users FOR SELECT
USING (auth.uid() = id);
```

---

## 📱 جعل الموقع PWA

أضف `manifest.json`:
```json
{
  "name": "صِلَة - SILA",
  "short_name": "SILA",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#1e3a8a",
  "theme_color": "#1e3a8a",
  "icons": [
    {
      "src": "assets/images/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    }
  ]
}
```

وأضف Service Worker للعمل بدون إنترنت.

---

## 🐛 استكشاف الأخطاء

### المشكلة: لا تعمل الترجمة
- تأكد من وجود ملفات JSON في `assets/lang/`
- افتح Console في المتصفح للتحقق من الأخطاء

### المشكلة: لا يعمل التسجيل
- تحقق من إعدادات Supabase في `api/config.php`
- تأكد من إنشاء الجداول بشكل صحيح
- افتح Network tab لرؤية الطلبات

### المشكلة: خطأ CORS
- تأكد من تفعيل CORS في `api/config.php`
- في Supabase: Settings → API → CORS Origins

---

## 📞 الدعم

للمساعدة أو الاستفسارات:
- البريد: info@sila-platform.com
- الموقع: [sila-platform.com](#)

---

## 📄 الترخيص

© 2024 صِلَة – SILA. جميع الحقوق محفوظة.

---

## 🙏 شكر وتقدير

- Google Fonts
- Font Awesome
- Supabase
- المجتمع المفتوح المصدر

---

**صُنع بـ ❤️ لمنصة صِلَة**
