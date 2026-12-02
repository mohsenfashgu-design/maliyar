# مالی‌یار - اپ اندروید

## ساخت APK بدون Android Studio (GitHub Actions)
1. یک مخزن **جدید** در GitHub بسازید و **همه‌ی فایل‌های این پوشه** (از جمله پوشه‌ی .github) را آپلود کنید.
2. تب Actions > "Build APK" > Run workflow.
3. بعد از چند دقیقه، در پایین صفحه‌ی اجرا در بخش Artifacts فایل maliyar-apk را دانلود کنید. داخلش app-debug.apk است.
4. APK را روی گوشی نصب کنید (اجازه‌ی نصب از منابع ناشناس را بدهید).

## ساخت روی کامپیوتر
Node 20+ ، JDK 21 و Android SDK نصب باشد، سپس: ./build.sh  (خروجی: maliyar.apk)
