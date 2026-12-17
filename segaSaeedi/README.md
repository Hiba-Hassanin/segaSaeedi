# سيجا صعيدي
- اللعبة: www/index.html — الأصل دون تعديل: original/
- البناء محليًا (Node 22 + JDK 21 + Android Studio): npm install && npx cap sync android && npx cap open android
- APK: cd android && ./gradlew assembleDebug  ←  app/build/outputs/apk/debug/
- البناء على GitHub: ارفع المجلد كمستودع، ثم Actions > apk ونزّل الملفات.
- الـ AAB غير موقّع؛ وقّعه قبل النشر على Google Play.
- التعليق الصوتي: ضع تسجيلك في www/nosphom.mp3 ثم npx cap sync.
