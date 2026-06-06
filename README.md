# My Fashion Store 🛍️

**متجر ملابس إلكتروني متقدم | Advanced Fashion E-Commerce Store**

متجر إلكتروني متخصص في بيع الملابس ومنتجات الموضة مع دعم بائعين متعددين ونظام دفع متقدم.

---

## 🌟 المميزات الرئيسية

### 📦 إدارة المنتجات
- ✅ كتالوج ملابس متقدم (رجالي، نسائي، أطفال)
- ✅ إدارة الأحجام والألوان والمقاسات
- ✅ معرض صور احترافي لكل منتج
- ✅ تصنيفات ومجموعات منتجات
- ✅ نظام تقييمات والتعليقات

### 🏪 البائعين المتعددين (Multi-Vendor)
- ✅ نظام تسجيل البائعين
- ✅ لوحة تحكم منفصلة لكل بائع
- ✅ إدارة المخزون الفردي
- ✅ نظام العمولات والأرباح
- ✅ إحصائيات مبيعات البائع

### 💳 نظام الدفع
- ✅ PayPal
- ✅ Stripe
- ✅ Razorpay
- ✅ دفع عند الاستلام (COD)
- ✅ تحويلات بنكية

### 🛒 تجربة التسوق
- ✅ سلة تسوق ديناميكية
- ✅ نظام الخصومات والعروض
- ✅ تتبع الطلبات
- ✅ نظام الاسترجاع والاستبدال
- ✅ برنامج الولاء والنقاط

### 🌐 اللغات والعملات
- ✅ دعم كامل للعربية والإنجليزية
- ✅ التبديل السهل بين اللغات
- ✅ دعم عملات متعددة (USD, SAR, AED, إلخ)
- ✅ واجهة RTL للعربية

### 📱 الواجهات
- ✅ متجاوب مع جميع الأجهزة (Responsive)
- ✅ تطبيق موبايل (Flutter)
- ✅ واجهة API حديثة

---

## 🚀 البدء السريع

### المتطلبات
```bash
- PHP 8.3+
- MySQL 8.0+
- Composer
- Node.js 18+
- Git
```

### خطوات التثبيت

#### 1. استنساخ المستودع
```bash
git clone https://github.com/essalehkantaoui9-gif/dgija.git
cd dgija
```

#### 2. تثبيت المكتبات
```bash
composer install
npm install
```

#### 3. إعداد ملف البيئة
```bash
cp .env.example .env
php artisan key:generate
```

#### 4. إعداد قاعدة البيانات
```bash
# تعديل معلومات قاعدة البيانات في ملف .env
DB_DATABASE=dgija_store
DB_USERNAME=root
DB_PASSWORD=

# تشغيل التحديثات
php artisan migrate
php artisan db:seed
```

#### 5. تشغيل خادم التطوير
```bash
php artisan serve
npm run dev
```

افتح المتصفح: `http://localhost:8000`

---

## 🔐 تفاصيل الوصول

### لوحة التحكم (Admin Panel)
```
URL: http://localhost:8000/admin
Email: admin@example.com
Password: admin123
```

⚠️ **غير كلمة المرور فوراً في بيئة الإنتاج**

### حساب بائع تجريبي
```
Email: vendor@example.com
Password: vendor123
URL: http://localhost:8000/admin (تسجيل دخول بائع)
```

### حساب عميل تجريبي
```
Email: customer@example.com
Password: customer123
```

---

## 📁 هيكل المشروع

```
dgija/
├── packages/                          # حزم Bagisto
│   ├── Webkul/Admin/                 # لوحة التحكم
│   ├── Webkul/Shop/                  # واجهة المتجر
│   ├── Webkul/Sales/                 # إدارة المبيعات
│   ├── Webkul/Product/               # إدارة المنتجات
│   ├── Webkul/Category/              # التصنيفات
│   ├── Webkul/Payment/               # نظام الدفع
│   ├── Webkul/Inventory/             # إدارة المخزون
│   └── Webkul/Customer/              # إدارة العملاء
├── app/                              # تطبيق Laravel
├── config/                           # ملفات الإعدادات
├── database/
│   ├── migrations/                   # تحديثات قاعدة البيانات
│   └── seeders/                      # بيانات البذور
├── resources/
│   ├── views/                        # قوالب Blade
│   ├── js/                           # ملفات JavaScript
│   └── css/                          # ملفات CSS
├── storage/                          # الملفات المرفوعة والسجلات
├── tests/                            # اختبارات البرنامج
├── .env.example                      # مثال على ملف البيئة
├── composer.json                     # متطلبات PHP
├── package.json                      # متطلبات Node.js
└── README.md                         # هذا الملف
```

---

## 🔧 الأوامر المهمة

```bash
# تنظيف الذاكرة المؤقتة
php artisan cache:clear
php artisan config:clear
php artisan view:clear

# إعادة تشغيل قاعدة البيانات (تطوير فقط)
php artisan migrate:fresh --seed

# تشغيل الاختبارات
php artisan test

# البناء للإنتاج
npm run build

# تشغيل العمال (للوظائف الفي الخلفية)
php artisan queue:work
```

---

## 📚 الموارد والتوثيق

- [توثيق Bagisto الرسمية](https://devdocs.bagisto.com/)
- [توثيق Laravel](https://laravel.com/docs)
- [منتدى Bagisto](https://forums.bagisto.com/)
- [دعم Bagisto](https://webkul.uvdesk.com/)

---

## 🤝 المساهمة

نرحب بمساهمات مجتمعك! يرجى اتباع الخطوات:

1. Fork المشروع
2. أنشئ فرع للميزة الجديدة (`git checkout -b feature/amazing-feature`)
3. Commit التغييرات (`git commit -m 'Add amazing feature'`)
4. Push إلى الفرع (`git push origin feature/amazing-feature`)
5. افتح Pull Request

---

## 📝 الترخيص

هذا المشروع مرخص تحت رخصة MIT. اطلع على ملف [LICENSE](LICENSE) للتفاصيل.

---

## 📞 التواصل والدعم

- **البريد الإلكتروني:** support@example.com
- **الموقع:** www.example.com
- **تقارير الأخطاء:** [GitHub Issues](https://github.com/essalehkantaoui9-gif/dgija/issues)

---

**شكراً لاستخدام DGija Fashion Store! 🎉**
