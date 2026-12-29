# مختبر الجمان الجانبي — مشروع Android و Windows

هذا مجلد مصدر لتغليف نسخة HTML الحالية (V4) كتطبيق Android وكتطبيق Windows.
لم يتم تغيير منطق المختبر أو بياناته؛ تم وضع ملف HTML داخل `www/index.html`.

## أولاً: إنشاء تطبيق Windows (على جهاز Windows)
1. ثبّت Node.js إصدار LTS.
2. فك ضغط المجلد وافتح Terminal داخله.
3. نفّذ:
   ```bash
   npm install
   npm run dist:win
   ```
4. ستجد ملف التثبيت داخل مجلد `release` باسم `Al-Juman-Side-Lab-Setup-1.0.0.exe`.

## ثانياً: إنشاء APK (على جهاز Windows أو Linux مع Android Studio)
1. ثبّت Node.js و Android Studio و Android SDK.
2. افتح Terminal داخل هذا المجلد ونفّذ:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. في Android Studio اختر Build > Build Bundle(s) / APK(s) > Build APK(s).
4. سيظهر APK في مسار build/outputs/apk داخل مشروع android.

## ملاحظات مهمة
- هذه الحزمة مشروع بناء (Source Project)، وليست ملف APK أو EXE جاهزاً.
- لا تتوفر في بيئة إعداد هذه الحزمة أدوات Android SDK/Gradle ولا بيئة Windows؛ لذلك لا يمكن إصدار APK أو EXE مُجمّعَين من هنا.
- بيانات النظام المحلية تبقى على الجهاز/داخل التطبيق نفسه. لا توجد مزامنة تلقائية بين الهاتف والكمبيوتر؛ يلزم Backend وقاعدة بيانات سحابية آمنة لذلك.
- يتضمن HTML مكتبات للباركود/قارئ الباركود تُحمّل من الإنترنت؛ الوظائف المرتبطة بها قد تحتاج اتصالاً بالإنترنت.
- قبل استخدام بيانات مرضى حقيقية، يلزم اختبار النسختين والطباعة والنسخ الاحتياطي والصلاحيات على الأجهزة المستهدفة.
