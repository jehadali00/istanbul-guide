# دليل رحلة إسطنبول (موقع ثابت + PWA)

ملفات المشروع: `index.html` (كل الدليل)، `manifest.webmanifest` و`sw.js` و`icon-*.png` (للتثبيت كتطبيق وللعمل بدون إنترنت بعد أول زيارة)، `render.yaml`.
لا يحتاج بناء ولا خادم: هو موقع ثابت.

## الرفع على GitHub Pages
1. أنشئا مستودعاً جديداً على github.com (مثلاً `istanbul-guide`).
2. زر **Add file → Upload files** وارفعا كل الملفات (بدون المجلد الأب)، ثم **Commit**.
3. من **Settings → Pages**: Source = *Deploy from a branch*، الفرع `main`، المجلد `/ (root)`.
4. بعد دقيقة يظهر الرابط: `https://اسمكما.github.io/istanbul-guide/`.

## الرفع على Render
1. من **dashboard.render.com → New → Static Site** واربطا المستودع.
2. Build Command: اتركاه فارغاً. Publish Directory: `.`
   (أو **New → Blueprint** وسيقرأ `render.yaml`).
3. **Create Static Site** فيظهر الرابط `https://istanbul-guide.onrender.com`.

## الآيفون
افتحا الرابط في Safari ثم مشاركة ← إضافة إلى الشاشة الرئيسية. تعمل بعدها الخريطة والتنقل بدون إنترنت جزئياً (الخريطة نفسها تحتاج إنترنت).

## خريطة Google
- الافتراضي خريطة OpenStreetMap المجانية بلا مفتاح.
- لخرائط Google: في Google Cloud أنشئا مفتاحاً وفعّلا **Maps JavaScript API** فقط، وقيّدا المفتاح بعناوين موقعكما (HTTP referrers) مثل `اسمكما.github.io/*`. ثم الصقاه في تبويب 🗺️ الخريطة. يُحفظ في متصفحكما ولا يُكتب في الملفات.

## المساعد (Gemini)
الصقا مفتاح Google AI في تبويب 🔑؛ يُحفظ في المتصفح فقط. قيّدا المفتاح وضعا حد إنفاق، ولا تضعاه داخل الملفات ولا ترفعاه إلى GitHub.

## ملاحظات
- مواقع بعض العلامات تقريبية وموسومة بذلك، وبعض الأماكن بلا علامة؛ استخدما زر Google Maps.
- الأوقات والأسعار تقديرية وتحتاج تأكيداً.
