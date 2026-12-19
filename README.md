# مطعمنا – مشروع أندرويد (APK)

هذا غلاف أندرويد (WebView) يفتح تطبيق مطعمنا المنشور على خادمك. التطبيق يحتاج خادم Python/FastAPI يعمل على HTTPS؛ الـAPK وحده لا يحتوي الخادم.

## الخطوات
1. انشر خادم `matamna` على استضافة HTTPS (انظر README الأصلي، القسم 7).
2. افتح `app/build.gradle` وغيّر `SERVER_URL` إلى رابط خادمك.
3. ابنِ الـAPK بإحدى الطريقتين:
   - **Android Studio:** افتح هذا المجلد ثم Build > Build APK(s). الملف: `app/build/outputs/apk/debug/app-debug.apk`.
   - **GitHub بدون برامج:** ارفع هذا المجلد إلى مستودع GitHub جديد > تبويب Actions > Build APK > Run workflow، ثم نزّل `Matamna-APK` من الـArtifacts.
4. انقل الـAPK للهاتف وثبّته (فعّل «التثبيت من مصادر غير معروفة»).

للنشر على Google Play تحتاج توقيعاً (release keystore) وبناء AAB.
