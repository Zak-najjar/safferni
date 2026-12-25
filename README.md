<div dir="rtl">

# سفرني (Safferni)

موقع ويب تعريفي لحجز واستكشاف الجولات والرحلات السياحية في الوطن العربي، مبني باستخدام **HTML5** و **SCSS** و **Bootstrap 5 (RTL)** و **Swiper** و **Webpack 5**.

---

## نظرة عامة على الصفحات

- **`index.html`**: الصفحة الرئيسية (الهيرو، خدماتنا، جولاتنا السياحية عبر Swiper، قسم التواصل مع خريطة Google Maps).
- **`pageEygpt.html`**: صفحة رحلة الأهرامات في مصر مع معرض صور متجاوب (Swiper).
- **`pageTurkey.html`**: صفحة رحلة إسطنبول في تركيا (أبرز المعالم السياحية + معرض صور متجاوب).
- **`login.html`**: صفحة تسجيل الدخول مع تحقق من الحقول (Validation).
- **`register.html`**: صفحة إنشاء حساب جديد.

---

## التقنيات والمكتبات المستخدمة

- **الحزم والبناء**: Webpack 5, webpack-dev-server, PostCSS, Sass, rtlcss-loader
- **التصميم والواجهة**: Bootstrap 5.3 (دعم كامل للغة العربية `RTL`), SCSS, FontAwesome 7
- **السلايدر والتفاعل**: Swiper 14, jQuery 4, Vanilla JavaScript
- **الخطوط**: خط Cairo (`Cairo-Regular.ttf`, `Cairo-Bold.ttf`)

---

## متطلبات التشغيل

- [Node.js](https://nodejs.org/) (يفضّل إصدار LTS)
- مدير الحزم `npm`

---

## طريقة التشغيل والبناء

1. **تثبيت الاعتماديات**:

</div>

<div dir="ltr">

```bash
npm install
```

</div>

<div dir="rtl">

2. **تشغيل خادم التطوير (Development Server)**:

</div>

<div dir="ltr">

```bash
npm run serve
```

</div>

<div dir="rtl">

   سيعمل الموقع تلقائياً على المنفذ `9000` (`http://localhost:9000`).

3. **بناء نسخة الإنتاج (Production Build)**:

</div>

<div dir="ltr">

```bash
npm run build
```

</div>

<div dir="rtl">

   سيتم توليد الملفات النهائية الجاهزة للرفع داخل مجلد `dist/`.

---

## هيكل المشروع

</div>

<div dir="ltr">

```text
safferni/
├── .gitignore
├── package.json
├── postcss.config.js
├── webpack.config.js
└── src/
    ├── index.html
    ├── pageEygpt.html
    ├── pageTurkey.html
    ├── login.html
    ├── register.html
    ├── index.js
    ├── swiper.js
    ├── fonts/
    │   ├── Cairo-Regular.ttf
    │   └── Cairo-Bold.ttf
    ├── images/
    └── styles/
        ├── _variables.scss
        ├── _mixins.scss
        ├── rtlboot.scss
        ├── styles.scss
        ├── home.scss
        ├── pageEygpt.scss
        ├── pageTurkey.scss
        ├── login.scss
        └── register.scss
```

</div>

<div dir="rtl">

---

## ملاحظة

تم بناء هذا المشروع كتطبيق عملي ضمن **مسار تطوير واجهات المستخدم — أكاديمية حسوب (Hsoub Academy)**، مع تنفيذ الواجهات والتنظيم البرمجي وإعدادات البناء (`Webpack 5` و`Sass` و`Bootstrap 5 RTL` و`Swiper`) بشكل كامل.

## المطور

- **زكريا نجار** — [GitHub Repository](https://github.com/Zak-najjar/safferni)

</div>