# IQ .NET

> **VPN سریع، امن و رایگان برای ویندوز و اندروید** — رابط فارسی، موتور sing-box، سرورهای اختصاصی IQ Cloud و کانفیگ‌های اختصاصی.

![بنر IQ .NET](graphics/feature-graphic-1024x500.png)

## دانلود

آخرین نسخه را از بخش [Releases](../../releases/latest) دانلود کنید:

| پلتفرم | فایل | حداقل نیازمندی | حجم |
|---|---|---|---|
| Windows 10/11 (x64) | [IQ.NET.exe](../../releases/latest) | ویندوز ۶۴ بیتی، دسترسی مدیر برای حالت تونل | حدود ۸۷ مگابایت |
| Android 8.0+ | [IQ.NET-android.apk](../../releases/latest) | پردازنده ARM (arm64-v8a / armeabi-v7a) | حدود ۴۸ مگابایت |

فایل `SHA256SUMS.txt` در هر ریلیز برای بررسی سلامت دانلود قرار دارد.

## نصب

**ویندوز**
1. فایل `IQ.NET.exe` را اجرا کنید.
2. اگر ویندوز پیام SmartScreen نمایش داد (چون فایل امضای تجاری ندارد)، روی `More info` و سپس `Run anyway` بزنید.
3. برای حالت تونل کامل (TUN) ممکن است ویندوز دسترسی مدیر (UAC) بخواهد؛ اجازه دهید.

**اندروید**
1. فایل `IQ.NET-android.apk` را روی گوشی کپی و نصب کنید (اجازه «نصب از منابع ناشناس» لازم است).
2. در اولین اتصال، اندروید اجازه ساخت VPN را از شما می‌پرسد؛ تأیید کنید.

## امکانات

- **اتصال امن با یک کلیک:** تونل کامل VPN روی کل ترافیک دستگاه با موتور sing-box و هسته hev-socks5-tunnel
- **IQ Cloud:** سرورها و کانفیگ‌های اختصاصی IQ SERVICES؛ طرح رایگان و اشتراک ویژه با کد فعال‌سازی
- **پروتکل‌ها:** VLESS (Reality / TLS / WS / gRPC)، Trojan، Hysteria2 و VMess؛ کانفیگ‌های ناامن (allowInsecure یا بدون رمزنگاری) رد می‌شوند
- **سرورهای عمومی رایگان:** دریافت از منابع عمومی، تست پینگ واقعی، حذف سرورهای کند و به‌روزرسانی خودکار روزانه
- **کانفیگ اختصاصی:** افزودن لینک تک‌کانفیگ یا لینک اشتراک (Subscription)، بارگذاری از فایل و پشتیبان‌گیری با IQ Pack
- **آمار زنده:** سرعت لحظه‌ای، پینگ سرور، مدت اتصال و نمودار ترافیک دانلود/آپلود
- **رابط فارسی راست‌به‌چپ** با تم تیره؛ بدون نیاز به روت یا نصب گواهی

## اسکرین‌شات‌ها

<p align="center">
  <img src="screenshots/01-home-connect.png" width="220" alt="اتصال امن">
  <img src="screenshots/02-home-traffic.png" width="220" alt="ترافیک زنده">
  <img src="screenshots/03-servers.png" width="220" alt="سرورها">
</p>
<p align="center">
  <img src="screenshots/04-iq-cloud.png" width="220" alt="IQ Cloud">
  <img src="screenshots/06-configs-list.png" width="220" alt="کانفیگ‌های اختصاصی">
  <img src="screenshots/07-settings.png" width="220" alt="تنظیمات">
</p>

> تصاویر بالا رندر رابط کاربری برنامه با داده نمونه هستند.

## نکات مهم

- سرورهای عمومی رایگان توسط اشخاص ثالث اداره می‌شوند و ممکن است هر لحظه از دسترس خارج یا مسدود شوند؛ سرورهای IQ Cloud به‌صورت اختصاصی توسط IQ SERVICES ارائه می‌شوند.
- IQ .NET نیازی به ثبت‌نام، شماره تلفن یا ایمیل ندارد. تنظیمات و کانفیگ‌های اختصاصی به‌صورت محلی روی دستگاه ذخیره می‌شوند.
- استفاده از برنامه باید مطابق قوانین محل زندگی شما باشد.

## اعتبارها

- موتور [sing-box](https://github.com/SagerNet/sing-box) — نسخه ۱.۱۴ — تحت مجوز GPLv3، ساخته SagerNet
- هسته [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) — تحت مجوز MIT
- فونت [Vazirmatn](https://github.com/rastikerdar/vazirmatn) — تحت مجوز SIL Open Font License

## توسعه‌دهنده

IQ SERVICES — امیرحسین بابائی
