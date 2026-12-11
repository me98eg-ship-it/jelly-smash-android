جيلي سماش — تجهيز مشروع Android

مهم: هذه ملفات المشروع الجاهزة للبدء وليست APK مبنيًا بعد. بناء APK يحتاج Node.js وAndroid Studio وAndroid SDK على جهازك.

1) ثبّت Node.js وAndroid Studio.
2) فك ضغط الملف وافتح Terminal / PowerShell داخل مجلد jelly-smash-android.
3) نفّذ الأوامر التالية بالترتيب:
   npm install
   npm install @capacitor/android@^7.4.3
   npx cap add android
   npx cap sync android
   npx cap open android
4) بعد فتح Android Studio وانتظار انتهاء Gradle Sync، من القائمة اختر Build > Build Bundle(s) / APK(s) > Build APK(s).
5) ستجد APK التجريبي داخل android/app/build/outputs/apk/debug/ غالبًا.

ملاحظة: أزرار الإعلانات في ملف اللعبة الحالي تجريبية وليست إعلانات حقيقية؛ إدماج AdMob يحتاج إعدادًا منفصلًا.
