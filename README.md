# 👿 Shaytan Downloader Pro - تحميل فيديوهات يوتيوب

**أفضل أداة لتحميل فيديوهات YouTube بواجهة عربية كاملة وتحسينات SEO للبحث العربي**

## 🎯 نظرة عامة

Shaytan Downloader Pro هو تطبيق ويب متقدم لتحميل فيديوهات YouTube بجودة عالية، مصمم خصيصاً للمستخدمين العرب مع تحسينات SEO شاملة للظهور في محركات البحث العربية.

## ✨ المميزات الرئيسية

- ✅ **واجهة عربية كاملة (RTL)** - تصميم متجاوب يدعم اللغة العربية بالكامل
- ✅ **تحميل بجودات متعددة** - 720p, 480p, 360p وصوت فقط
- ✅ **تحسينات SEO للبحث العربي** - meta tags محسنة وكلمات مفتاحية عربية
- ✅ **robots.txt وsitemap.xml** - ملفات محسنة لمحركات البحث
- ✅ **تصميم عصري وأنيق** - واجهة مستخدم حديثة مع ألوان متدرجة
- ✅ **معاينة الفيديو** - عرض الصورة المصغرة ومعلومات الفيديو
- ✅ **تنظيف تلقائي** - إدارة ذكية للملفات المؤقتة
- ✅ **Open Graph tags** - مثالي للمشاركة على وسائل التواصل
- ✅ **JSON-LD structured data** - بيانات منظمة لمحركات البحث
- ✅ **استجابة سريعة** - تحميل وعرض فوري للمعلومات

## 🚀 كيفية التشغيل

### التشغيل على Replit (الطريقة الأسهل)

[![Run on Repl.it](https://replit.com/badge/github/yourusername/shaytan-downloader-pro)](https://replit.com/@yourusername/shaytan-downloader-pro)

1. استنسخ المشروع على Replit
2. انقر على زر "Run" 
3. التطبيق سيعمل تلقائياً على المنفذ 5000

### التشغيل المحلي

1. **استنسخ المستودع:**
```bash
git clone https://github.com/yourusername/shaytan-downloader-pro.git
cd shaytan-downloader-pro
```

2. **تثبيت المتطلبات باستخدام uv:**
```bash
# تثبيت uv إذا لم يكن مثبت
pip install uv

# تثبيت التبعيات
uv sync
```

3. **تشغيل التطبيق:**
```bash
uv run python main.py
```

4. **افتح المتصفح على:** `http://localhost:5000`

## 📁 بنية المشروع

```
├── main.py              # خادم FastAPI الرئيسي مع endpoints SEO
├── templates/
│   └── index.html       # الواجهة الأمامية مع تحسينات SEO
├── static/
│   ├── style.css        # تنسيقات CSS متطورة
│   ├── script.js        # JavaScript تفاعلي
│   ├── robots.txt       # ملف الروبوتات محسن
│   └── sitemap.xml      # خريطة الموقع
├── downloads/           # مجلد التحميلات المؤقت
├── pyproject.toml       # تبعيات Python وإعدادات المشروع
├── uv.lock             # ملف قفل التبعيات
├── replit.md           # توثيق خاص بـ Replit
└── README.md           # هذا الملف
```

## 🛠️ التقنيات المستخدمة

- **Backend**: FastAPI (Python 3.11+)
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Video Download**: yt-dlp (أحدث إصدار)
- **Template Engine**: Jinja2
- **Package Manager**: uv (سريع ومتطور)
- **Styling**: CSS Custom Properties مع Dark Mode
- **Icons**: Font Awesome 6.4.0

## 🔧 ميزات SEO المتقدمة

### تحسينات البحث العربي
- عناوين محسنة باللغة العربية
- وصف meta مفصل بالعربية
- كلمات مفتاحية مناسبة للبحث العربي
- دعم hreflang للمحتوى العربي

### تحسينات تقنية
- **robots.txt**: ملف محسن يسمح لجميع محركات البحث
- **sitemap.xml**: خريطة موقع XML مع تواريخ التحديث
- **Open Graph**: tags مثالية للمشاركة على وسائل التواصل
- **JSON-LD**: بيانات منظمة للفهرسة الأفضل
- **Canonical URLs**: روابط أساسية لتجنب التكرار

## 🎨 واجهة المستخدم

- **تصميم عصري**: ألوان متدرجة وتأثيرات بصرية متطورة
- **دعم RTL كامل**: تخطيط مناسب للنصوص العربية
- **استجابة كاملة**: يعمل بشكل مثالي على الجوال والكمبيوتر
- **تجربة مستخدم سهلة**: خطوات بسيطة وواضحة
- **ردود فعل تفاعلية**: تأثيرات hover وانيميشن

## 🔒 الأمان والخصوصية

- لا يتم حفظ الروابط أو البيانات الشخصية
- تنظيف تلقائي للملفات المؤقتة
- استخدام آمن لمكتبة yt-dlp
- لا توجد تتبع أو كوكيز غير ضرورية

## 🚀 النشر والتوزيع

### النشر على Replit
المشروع محسن للعمل على Replit بإعدادات:
- **المنفذ**: 5000 (مطلوب للواجهة الأمامية)
- **نوع التوزيع**: Autoscale
- **أمر التشغيل**: `uv run python main.py`

### النشر على خوادم أخرى
```bash
# تغيير المنفذ حسب الحاجة
PORT=8000 python main.py
```

## 🤝 المساهمة

مرحب بالمساهمات! لإضافة ميزات جديدة أو إصلاح مشاكل:

1. Fork المشروع
2. أنشئ branch جديد (`git checkout -b feature/amazing-feature`)
3. Commit تغييراتك (`git commit -m 'Add amazing feature'`)
4. Push إلى Branch (`git push origin feature/amazing-feature`)
5. افتح Pull Request

## 🐛 الإبلاغ عن المشاكل

إذا واجهت أي مشاكل أو لديك اقتراحات، يرجى فتح [Issue جديد](https://github.com/yourusername/shaytan-downloader-pro/issues).

## 📜 الترخيص

هذا المشروع مفتوح المصدر تحت رخصة MIT. اطلع على ملف [LICENSE](LICENSE) للمزيد من التفاصيل.

## 🌟 الدعم

إذا أعجبك المشروع، لا تنس إضافة ⭐ نجمة للمستودع!

---

**تم تطويره بحب للمجتمع العربي 🇸🇦🇪🇬🇯🇴🇱🇧🇲🇦🇦🇪**

![Shaytan Downloader Pro](https://img.shields.io/badge/Shaytan-Downloader%20Pro-blueviolet?style=for-the-badge)
![Arabic Support](https://img.shields.io/badge/Arabic-Support-green?style=for-the-badge)
![SEO Optimized](https://img.shields.io/badge/SEO-Optimized-orange?style=for-the-badge)