# 🏛️ مديرية بلدية الكرمة — لوحة الإدارة

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat&logo=netlify&logoColor=white)

**نظام إدارة المعاملات الإلكترونية — محافظة الأنبار**

</div>

---

## 📁 هيكل المشروع

```
karma-admin/
├── index.html       ← صفحة الترحيب (تحويل لـ admin)
├── admin.html       ← لوحة الإدارة الكاملة
├── netlify.toml     ← إعدادات النشر
├── .gitignore       ← ملفات مستبعدة
└── README.md        ← هذا الملف
```

---

## ✨ المميزات

| الميزة | التفاصيل |
|--------|---------|
| 🔐 تسجيل الدخول | SHA-256 + قفل تلقائي |
| 📋 إدارة الطلبات | 6 أقسام + فلاتر + بحث |
| 🖨️ الطباعة | 6 قوالب احترافية |
| 📱 SMS | Vonage / Twilio / Custom API |
| 📊 التقارير | Chart.js — عمودي + دائري + رادار |
| 🗂️ الأرشيف | أرشفة واسترجاع |
| 👥 المستخدمين | 3 مستويات صلاحية |
| 📋 الاستنساخ | نسخ المعاملات |
| 📥 التصدير | CSV |

---

## 🔑 بيانات الدخول (الاختبار)

> ⚠️ غيّر كلمات المرور قبل الاستخدام الرسمي

| المستخدم | كلمة المرور | الصلاحية |
|---------|------------|---------|
| `admin` | `Admin@2025` | مدير النظام |
| `supervisor` | `Super@2025` | مشرف |
| `employee` | `Emp@2025` | موظف |

---

## 🚀 النشر على Netlify

### طريقة 1 — Drag & Drop (أسرع):
1. افتح [app.netlify.com/drop](https://app.netlify.com/drop)
2. اسحب المجلد كاملاً وأفلته
3. ✅ رابط جاهز خلال ثوانٍ

### طريقة 2 — من GitHub (تلقائي):
1. ارفع المشروع على GitHub
2. في Netlify: **Add new site → Import from Git**
3. اختر المستودع → **Deploy** ✅
4. كل تعديل على GitHub ينشر تلقائياً

---

## 🛠️ التقنيات

- **HTML5 / CSS3 / JavaScript** — بدون frameworks
- **LocalStorage** — تخزين البيانات محلياً
- **Chart.js 4.4** — الرسوم البيانية
- **SubtleCrypto** — تشفير SHA-256
- **Vonage REST API** — إرسال SMS
- **Google Fonts** — Cairo + Tajawal

---

<div align="center">
مديرية بلدية الكرمة — محافظة الأنبار © 2025
</div>
