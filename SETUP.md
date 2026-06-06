# 🚀 دليل الإعداد الكامل | Complete Setup Guide

## العربية 🇸🇦

### المرحلة 1: التجهيز والمتطلبات

#### 1.1 متطلبات النظام
```
✅ PHP 8.3 أو أحدث
✅ MySQL 8.0 أو أحدث
✅ Composer 2.0+
✅ Node.js 18+
✅ NPM أو Yarn
✅ Git
✅ 2GB RAM على الأقل
✅ 500MB مساحة تخزين
```

#### 1.2 التحقق من المتطلبات
```bash
php --version          # يجب أن يكون 8.3+
mysql --version        # يجب أن يكون 8.0+
composer --version     # يجب أن يكون 2.0+
node --version         # يجب أن يكون 18+
npm --version
```

---

### المرحلة 2: التثبيت الأساسي

#### 2.1 استنساخ المستودع
```bash
git clone https://github.com/essalehkantaoui9-gif/dgija.git
cd dgija
```

#### 2.2 تثبيت المكتبات PHP
```bash
composer install
```

#### 2.3 تثبيت مكتبات Node.js
```bash
npm install
# أو بـ Yarn
yarn install
```

---

### المرحلة 3: إعداد قاعدة البيانات

#### 3.1 إنشاء قاعدة بيانات MySQL
```bash
mysql -u root -p
```

#### 3.2 تنفيذ الأوامر التالية
```sql
CREATE DATABASE dgija_store CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dgija_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON dgija_store.* TO 'dgija_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 3.3 نسخ ملف البيئة
```bash
cp .env.example .env
```

#### 3.4 تعديل بيانات قاعدة البيانات في `.env`
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=dgija_store
DB_USERNAME=dgija_user
DB_PASSWORD=secure_password
```

---

### المرحلة 4: إعداد التطبيق

#### 4.1 توليد مفتاح التطبيق
```bash
php artisan key:generate
```

#### 4.2 تشغيل التحديثات
```bash
php artisan migrate
```

#### 4.3 إضافة البيانات الأولية
```bash
php artisan db:seed
```

#### 4.4 إنشاء رابط التخزين
```bash
php artisan storage:link
```

#### 4.5 تجميع الأصول
```bash
npm run dev
# أو للإنتاج
npm run build
```

---

### المرحلة 5: التحقق والاختبار

#### 5.1 تشغيل خادم التطوير
```bash
# في نافذة Terminal منفصلة
php artisan serve
```

#### 5.2 تشغيل خادم Vite (في نافذة أخرى)
```bash
npm run dev
```

#### 5.3 الوصول إلى المتجر
```
واجهة المتجر: http://localhost:8000
لوحة التحكم: http://localhost:8000/admin
```

#### 5.4 بيانات الدخول الافتراضية
```
👨‍💼 Admin
📧 Email: admin@example.com
🔑 Password: admin123

🏪 Vendor
📧 Email: vendor@example.com
🔑 Password: vendor123

👤 Customer
📧 Email: customer@example.com
🔑 Password: customer123
```

---

## English 🇺🇸

### Phase 1: Preparation & Requirements

#### 1.1 System Requirements
```
✅ PHP 8.3 or later
✅ MySQL 8.0 or later
✅ Composer 2.0+
✅ Node.js 18+
✅ NPM or Yarn
✅ Git
✅ 2GB RAM minimum
✅ 500MB storage
```

#### 1.2 Verify Requirements
```bash
php --version          # Should be 8.3+
mysql --version        # Should be 8.0+
composer --version     # Should be 2.0+
node --version         # Should be 18+
npm --version
```

---

### Phase 2: Basic Installation

#### 2.1 Clone Repository
```bash
git clone https://github.com/essalehkantaoui9-gif/dgija.git
cd dgija
```

#### 2.2 Install PHP Dependencies
```bash
composer install
```

#### 2.3 Install Node.js Dependencies
```bash
npm install
# or using Yarn
yarn install
```

---

### Phase 3: Database Setup

#### 3.1 Create MySQL Database
```bash
mysql -u root -p
```

#### 3.2 Execute Commands
```sql
CREATE DATABASE dgija_store CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dgija_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON dgija_store.* TO 'dgija_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 3.3 Copy Environment File
```bash
cp .env.example .env
```

#### 3.4 Configure Database in `.env`
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=dgija_store
DB_USERNAME=dgija_user
DB_PASSWORD=secure_password
```

---

### Phase 4: Application Setup

#### 4.1 Generate Application Key
```bash
php artisan key:generate
```

#### 4.2 Run Migrations
```bash
php artisan migrate
```

#### 4.3 Seed Database
```bash
php artisan db:seed
```

#### 4.4 Create Storage Link
```bash
php artisan storage:link
```

#### 4.5 Compile Assets
```bash
npm run dev
# or for production
npm run build
```

---

### Phase 5: Verification & Testing

#### 5.1 Start Development Server
```bash
php artisan serve
```

#### 5.2 Start Vite Server (in another terminal)
```bash
npm run dev
```

#### 5.3 Access the Store
```
Storefront: http://localhost:8000
Admin Panel: http://localhost:8000/admin
```

#### 5.4 Default Credentials
```
👨‍💼 Admin
📧 Email: admin@example.com
🔑 Password: admin123

🏪 Vendor
📧 Email: vendor@example.com
🔑 Password: vendor123

👤 Customer
📧 Email: customer@example.com
🔑 Password: customer123
```

---

## 🐛 استكشاف الأخطاء | Troubleshooting

### مشكلة: خطأ في Composer
```bash
# الحل
composer dump-autoload
composer install --no-interaction
```

### مشكلة: خطأ في قاعدة البيانات
```bash
# التحقق من الاتصال
php artisan tinker
>>> DB::connection()->getPdo()

# إعادة تشغيل التحديثات
php artisan migrate:refresh --seed
```

### مشكلة: خطأ في الأصول (Assets)
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
npm run dev
```

---

## ✅ قائمة التحقق | Checklist

- [ ] تم التحقق من PHP 8.3+
- [ ] تم التحقق من MySQL 8.0+
- [ ] تم استنساخ المستودع
- [ ] تم تثبيت Composer
- [ ] تم تثبيت npm
- [ ] تم إنشاء قاعدة البيانات
- [ ] تم تعديل ملف .env
- [ ] تم تشغيل التحديثات
- [ ] تم إضافة البيانات الأولية
- [ ] تم تشغيل خادم التطوير
- [ ] تم الوصول لـ http://localhost:8000
- [ ] تم الدخول للوحة التحكم

---

**تم الإعداد بنجاح! 🎉**
