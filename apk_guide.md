# 📱 دليل تحويل لعبة "النطاط السريع" إلى تطبيق أندرويد APK

تم تجهيز وهيكلة ملفات اللعبة بالكامل كـ **Progressive Web App (PWA)** مع دعم العمل أوفلاين بدون إنترنت، مما يجعل تحويلها إلى ملف APK أمراً سهلاً وسريعاً جداً.

---

## 🌟 الطريقة الأولى: بنقرة واحدة أونلاين (الأسهل والأسرع - مجاناً 100%)

بعد رفع ملفات اللعبة وتفعيل GitHub Pages (كما هو موضح في الـ Settings):
1. اذهب إلى موقع: **[PWABuilder.com](https://www.pwabuilder.com/)**
2. ضع رابط لعبتك: `https://asdasdzx55.github.io/Master-of-the-jump/`
3. اضغط على **Start** $\rightarrow$ سيتعرف الموقع تلقائياً على ملف `manifest.json` و `sw.js` والأيقونة.
4. اضغط على **Package for Stores** واختر **Android**.
5. اضغط **Download Package** لتحميل ملف APK جاهز للتثبيت على أي هاتف فوراً!

---

## 🛠️ الطريقة الثانية: التحويل محلياً عبر Capacitor (احترافي وبدون إنترنت)

إذا أردت إنشاء مشروع Android Studio كامل مع كود APK خام:

1. افتح مجلد المشروع في الـ Terminal:
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "النطاط السريع" "com.ahmed.masterjump" --web-dir .
npx cap add android
npx cap sync
```

2. لفتح المشروع وبناء الـ APK في Android Studio:
```bash
npx cap open android
```
3. من داخل Android Studio اضغط على: `Build` $\rightarrow$ `Build Bundle(s) / APK(s)` $\rightarrow$ `Build APK(s)`.

---

## ⚡ ميزات النسخة الحالية:
- تعمل **أوفلاين 100%** بدون إنترنت.
- تحفظ التقدم والذهب والشخصيات محلياً على الجهاز فورياً.
- خفيفة جداً ومصممة لتعمل بسلاسة 60FPS على أضعف الأجهزة.
