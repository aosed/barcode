# QR Code Manager — Django PWA

An Arabic (RTL) progressive web app for registering QR codes and verifying them later by camera scan or manual entry. It was built for a simple, practical problem: keep a small registry of known QR codes (each with a number, optional name, and description) and be able to check in seconds whether a scanned code is in that registry, with basic statistics on how many codes were registered today, this week, and this month.

> The original Arabic documentation is preserved in full below the English section.

## Features

- **QR registry CRUD** through a Django REST Framework viewset: list, create, retrieve, update, and delete records.
- **Duplicate protection:** creating a record with an already-registered number is rejected with HTTP 400.
- **Verification endpoint:** given scanned content, the backend first matches the raw content exactly, then falls back to extracting the longest number from the content and matching by number.
- **Statistics endpoint:** total codes, plus counts created today, in the last 7 days, and in the last 30 days.
- **Camera scanning and manual entry** in the web UI (scanner, app, and PWA scripts under `static/js/`).
- **Installable PWA:** web app manifest, service worker, and icons in 8 sizes (72–512 px).
- **Arabic RTL interface** served from a single Django template.

## Stack

- Python · Django 5.2 · Django REST Framework
- SQLite (default development database)
- Vanilla JavaScript, HTML, and CSS (no frontend framework)

## Run locally

There is no `requirements.txt` in this repository yet, so install the packages directly:

```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install django djangorestframework django-cors-headers
python manage.py migrate
python manage.py runserver
```

Then open <http://localhost:8000>. Camera access requires `localhost` or HTTPS in production.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/qrcodes/` | List registered QR codes |
| POST | `/api/qrcodes/` | Register a new QR code (duplicate numbers are rejected) |
| GET / PUT / PATCH / DELETE | `/api/qrcodes/{id}/` | Retrieve, update, or delete one record |
| POST | `/api/qrcodes/verify/` | Verify scanned content against the registry |
| GET | `/api/qrcodes/stats/` | Total / today / last 7 days / last 30 days counts |

## Project structure

```
qr_project/     Django project settings and root URLs
qr_manager/     App: models, DRF viewset, serializers, URLs, migrations
templates/      Single-page Arabic RTL interface (index.html)
static/         CSS, JS (app / scanner / PWA), icons, manifest, service worker
manage.py
```

## Known limitations

- `qr_manager/tests.py` is still the Django placeholder — there are no automated tests yet.
- No authentication or permission classes are configured on the API viewset; add them before any public deployment.
- SQLite is a development default, not a production database choice.
- No `LICENSE` file is present in the repository root.

---

# التوثيق العربي الأصلي

# نظام إدارة رموز QR - Django PWA

تطبيق ويب تقدمي (PWA) لإدارة رموز QR مبني بـ Django مع واجهة أمامية حديثة ومتجاوبة.

## الميزات الرئيسية

### ✨ إدارة رموز QR
- **إضافة رموز QR جديدة**: إدخال الرقم الأساسي مع اسم ووصف اختياري
- **قائمة رموز QR**: عرض وإدارة جميع رموز QR المسجلة
- **حذف رموز QR**: إمكانية حذف رموز QR غير المرغوب فيها
- **الإحصائيات**: عرض إحصائيات شاملة (إجمالي، اليوم، الأسبوع، الشهر)

### 📱 مسح رموز QR
- **مسح بالكاميرا**: استخدام كاميرا الجهاز لمسح رموز QR
- **إدخال يدوي**: إمكانية إدخال محتوى رمز QR يدوياً
- **التحقق الفوري**: البحث في قاعدة البيانات والتحقق من وجود الرمز
- **نتائج مفصلة**: عرض تفاصيل رمز QR عند العثور عليه

### 🚀 ميزات PWA
- **قابل للتثبيت**: يمكن تثبيته على الهاتف والحاسوب
- **يعمل دون اتصال**: Service Worker للعمل بدون إنترنت
- **تصميم متجاوب**: يعمل على جميع الأجهزة والشاشات
- **واجهة عربية**: دعم كامل للغة العربية (RTL)

## التقنيات المستخدمة

### Backend
- **Django 5.2.6**: إطار العمل الرئيسي
- **Django REST Framework**: لبناء واجهات API
- **Django CORS Headers**: للسماح بطلبات CORS
- **SQLite**: قاعدة البيانات الافتراضية

### Frontend
- **HTML5**: هيكل الصفحات
- **CSS3**: التصميم والتخطيط المتجاوب
- **JavaScript ES6+**: المنطق والتفاعل
- **QR Scanner Library**: لمسح رموز QR
- **Font Awesome**: الأيقونات
- **Google Fonts (Cairo)**: الخطوط العربية

### PWA
- **Web App Manifest**: إعدادات التطبيق
- **Service Worker**: العمل دون اتصال
- **أيقونات متعددة الأحجام**: للأجهزة المختلفة

## متطلبات النظام

- Python 3.8+
- pip (مدير حزم Python)
- متصفح حديث يدعم PWA وكاميرا الويب

## التثبيت والتشغيل

### 1. فك ضغط الملف
```bash
tar -xzf qr_manager_django_pwa_new.tar.gz
cd qr_manager_new
```

### 2. إنشاء بيئة افتراضية (اختياري ولكن مُوصى به)
```bash
python3 -m venv venv
source venv/bin/activate  # على Linux/Mac
# أو
venv\Scripts\activate     # على Windows
```

### 3. تثبيت المتطلبات
```bash
pip install django djangorestframework django-cors-headers
```

### 4. إجراء الهجرات
```bash
python manage.py migrate
```

### 5. تشغيل الخادم
```bash
python manage.py runserver
```

### 6. فتح التطبيق
افتح المتصفح وانتقل إلى: `http://localhost:8000`

## الاستخدام

### إضافة رمز QR جديد
1. انتقل إلى تبويب "إضافة رمز QR"
2. أدخل الرقم الأساسي (مطلوب)
3. أدخل الاسم والوصف (اختياري)
4. اضغط "حفظ رمز QR"

### مسح رمز QR
1. انتقل إلى تبويب "مسح رمز QR"
2. اضغط "بدء المسح" لتشغيل الكاميرا
3. وجه الكاميرا نحو رمز QR
4. أو أدخل محتوى رمز QR يدوياً واضغط "تحقق"

### عرض قائمة رموز QR
1. انتقل إلى تبويب "قائمة رموز QR"
2. اضغط "تحديث" لإعادة تحميل القائمة
3. اضغط أيقونة الحذف لحذف رمز QR

### عرض الإحصائيات
1. اضغط زر "الإحصائيات" في الرأس
2. ستظهر نافذة منبثقة بالإحصائيات
3. اضغط خارج النافذة أو زر الإغلاق للإغلاق

## حل المشاكل

### مشاكل الكاميرا - الدليل الشامل

إذا لم تعمل الكاميرا، اتبع هذه الخطوات بالترتيب:

#### 1. التحقق من أذونات المتصفح

**في Google Chrome:**
1. اضغط على أيقونة القفل أو الكاميرا في شريط العنوان
2. اختر "السماح" للكاميرا
3. أو اذهب إلى الإعدادات > الخصوصية والأمان > إعدادات الموقع > الكاميرا
4. تأكد من أن الموقع مسموح له بالوصول إلى الكاميرا

**في Mozilla Firefox:**
1. اضغط على أيقونة القفل بجانب العنوان
2. اختر "السماح بالكاميرا"
3. أو اذهب إلى الإعدادات > الخصوصية والأمان > الأذونات > الكاميرا
4. أضف الموقع إلى قائمة المواقع المسموحة

**في Microsoft Edge:**
1. اضغط على أيقونة القفل في شريط العنوان
2. اختر "السماح" للكاميرا
3. أو اذهب إلى الإعدادات > ملفات تعريف الارتباط وأذونات الموقع > الكاميرا

#### 2. التحقق من توفر الكاميرا

- **للحاسوب المكتبي**: تأكد من توصيل كاميرا ويب خارجية
- **للحاسوب المحمول**: تأكد من أن الكاميرا المدمجة تعمل
- **للهاتف/الجهاز اللوحي**: تأكد من أن الكاميرا تعمل في تطبيقات أخرى

#### 3. التحقق من استخدام الكاميرا

- أغلق جميع التطبيقات الأخرى التي قد تستخدم الكاميرا (Zoom, Skype, Teams, إلخ)
- أغلق علامات تبويب المتصفح الأخرى التي تستخدم الكاميرا
- أعد تشغيل المتصفح إذا لزم الأمر

#### 4. متطلبات البروتوكول

**للاختبار المحلي:**
- `http://localhost:8000` يجب أن يعمل بشكل طبيعي

**للنشر في الإنتاج:**
- **يجب استخدام HTTPS** - المتصفحات الحديثة تتطلب HTTPS للوصول إلى الكاميرا
- تأكد من أن شهادة SSL صالحة
- تجنب استخدام HTTP في بيئة الإنتاج

#### 5. التحقق من دعم المتصفح

**المتصفحات المدعومة:**
- Chrome 53+ ✅
- Firefox 36+ ✅
- Safari 11+ ✅
- Edge 12+ ✅

**المتصفحات غير المدعومة:**
- Internet Explorer ❌
- المتصفحات القديمة جداً ❌

#### 6. خطوات استكشاف الأخطاء المتقدمة

1. **افتح أدوات المطور** (F12)
2. **انتقل إلى تبويب Console**
3. **ابحث عن رسائل الخطأ** المتعلقة بالكاميرا
4. **تحقق من تبويب Network** للتأكد من تحميل مكتبات JavaScript

#### 7. رسائل الخطأ الشائعة وحلولها

| رسالة الخطأ | السبب | الحل |
|-------------|--------|------|
| `NotAllowedError` | تم رفض الإذن | اتبع خطوات أذونات المتصفح أعلاه |
| `NotFoundError` | لا توجد كاميرا | تحقق من توصيل/تفعيل الكاميرا |
| `NotSupportedError` | المتصفح لا يدعم الكاميرا | استخدم متصفحاً حديثاً |
| `NotReadableError` | الكاميرا مستخدمة | أغلق التطبيقات الأخرى |
| `OverconstrainedError` | إعدادات الكاميرا غير متاحة | جرب كاميرا أخرى |

#### 8. اختبار الكاميرا

لاختبار ما إذا كانت الكاميرا تعمل:
1. اذهب إلى `https://webcamtests.com`
2. أو افتح تطبيق الكاميرا المدمج في نظام التشغيل
3. تأكد من أن الكاميرا تعمل قبل العودة إلى التطبيق

#### 9. إعادة تعيين أذونات المتصفح

**في Chrome:**
1. اذهب إلى `chrome://settings/content/camera`
2. ابحث عن الموقع في القائمة
3. احذفه واختبر مرة أخرى

**في Firefox:**
1. اذهب إلى `about:preferences#privacy`
2. انتقل إلى قسم "الأذونات"
3. اضغط على "إعدادات" بجانب الكاميرا
4. احذف الموقع من القائمة

#### 10. الحلول الأخيرة

إذا لم تنجح جميع الحلول السابقة:
1. **أعد تشغيل المتصفح** بالكامل
2. **أعد تشغيل الجهاز**
3. **جرب متصفحاً مختلفاً**
4. **تحقق من تحديثات نظام التشغيل**
5. **تحقق من تحديثات تعريفات الكاميرا**

### مشاكل الشبكة
إذا لم تعمل واجهات API:

1. تأكد من تشغيل خادم Django
2. تحقق من عنوان URL الصحيح
3. تأكد من إعدادات CORS

### مشاكل PWA
إذا لم يظهر زر التثبيت:

1. تأكد من استخدام HTTPS (في الإنتاج)
2. تحقق من ملف manifest.json
3. تأكد من تسجيل Service Worker

## النشر في الإنتاج

### 1. إعدادات Django
```python
# في settings.py
DEBUG = False
ALLOWED_HOSTS = ['yourdomain.com']

# إعدادات قاعدة البيانات للإنتاج
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        # إعدادات PostgreSQL
    }
}
```

### 2. جمع الملفات الثابتة
```bash
python manage.py collectstatic
```

### 3. استخدام خادم WSGI
```bash
# مثال باستخدام Gunicorn
pip install gunicorn
gunicorn qr_project.wsgi:application
```

### 4. إعداد HTTPS
تأكد من تكوين HTTPS لضمان عمل ميزات PWA والكاميرا بشكل صحيح.

## هيكل المشروع

```
qr_manager_new/
├── qr_project/          # إعدادات Django الرئيسية
│   ├── settings.py      # إعدادات المشروع
│   ├── urls.py          # URLs الرئيسية
│   └── wsgi.py          # إعدادات WSGI
├── qr_manager/          # تطبيق إدارة رموز QR
│   ├── models.py        # نماذج البيانات
│   ├── views.py         # Views وAPI
│   ├── serializers.py   # Serializers للAPI
│   └── urls.py          # URLs التطبيق
├── static/              # الملفات الثابتة
│   ├── css/            # ملفات CSS
│   ├── js/             # ملفات JavaScript
│   ├── icons/          # أيقونات PWA
│   ├── manifest.json   # إعدادات PWA
│   └── sw.js           # Service Worker
├── templates/           # قوالب HTML
│   └── index.html      # الصفحة الرئيسية
├── db.sqlite3          # قاعدة البيانات
└── manage.py           # أداة إدارة Django
```

## API Endpoints

### رموز QR
- `GET /api/qrcodes/` - جلب جميع رموز QR
- `POST /api/qrcodes/` - إنشاء رمز QR جديد
- `DELETE /api/qrcodes/{id}/` - حذف رمز QR
- `POST /api/qrcodes/verify/` - التحقق من رمز QR
- `GET /api/qrcodes/stats/` - جلب الإحصائيات

## المساهمة

نرحب بالمساهمات! يرجى:

1. عمل Fork للمشروع
2. إنشاء فرع جديد للميزة
3. إجراء التغييرات
4. إرسال Pull Request

## الترخيص

هذا المشروع مرخص تحت رخصة MIT.

## الدعم

إذا واجهت أي مشاكل أو لديك أسئلة، يرجى:

1. التحقق من قسم "حل المشاكل" أعلاه
2. البحث في Issues الموجودة
3. إنشاء Issue جديد مع تفاصيل المشكلة

---

**تم تطوير هذا التطبيق بـ ❤️ باستخدام Django و PWA**

