# تطبيق المساعد الصوتي للتليفون (Android - Kotlin)

## ليه أندرويد مش آيفون؟
- نظام **Android** بيسمح للتطبيق يشتغل في الخلفية كـ Foreground Service ويسمع الميكروفون ويفتح أي تطبيق تاني (يوتيوب، فيسبوك، واتساب...).
- نظام **iOS (آيفون)** بيمنع التطبيقات الخارجية من الاستماع في الخلفية أو فتح تطبيقات تانية بشكل تلقائي بدون Siri / Shortcuts.

## خطوات استخراج ملف APK للتثبيت على التليفون
1. أنشئ مشروع جديد في **Android Studio** (Empty Views Activity - Kotlin).
2. انسخ الملفات الموجودة هنا (`AndroidManifest.xml`، `MainActivity.kt`، `VoiceService.kt`، `activity_main.xml`) في أماكنها داخل مجلد `app/src/main/`.
3. من قائمة Android Studio اختر: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. انقل ملف الـ `.apk` على تليفونك وثبته.
