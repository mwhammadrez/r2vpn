<p align="center">
  <img src="assets/banner.png" alt="R2vpn — Multi-Engine Android VPN" width="100%">
</p>

<p align="center">
  <a href="https://github.com/mwhammadrez/r2vpn/releases/latest"><img src="https://img.shields.io/badge/Version-2.6.4-2563eb?style=for-the-badge&logo=android&logoColor=white" alt="Version 2.6.4"></a>
  <img src="https://img.shields.io/badge/Platform-Android%208%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8+">
  <img src="https://img.shields.io/badge/Architecture-arm64--v8a-0ea5e9?style=for-the-badge" alt="arm64-v8a">
  <img src="https://img.shields.io/badge/License-Proprietary-64748b?style=for-the-badge" alt="Proprietary License">
</p>

<h1 align="center">R2vpn</h1>

<p align="center">
  <b>VPN چندموتوره برای اتصال پایدار در سخت‌ترین شرایط شبکه</b><br>
  Multi-Engine · Severe Censorship Resistance · National Net Ready · Zero-Logs
</p>

---

## معرفی

**R2vpn** یک اپلیکیشن VPN اندرویدی با معماری چندموتوره (Multi-Engine) است که برای حفظ اتصال پایدار، سرعت مناسب و عبور از اختلالات شدید شبکه طراحی شده است.

این اپلیکیشن چند موتور اتصال قدرتمند را در کنار هم قرار می‌دهد و به‌صورت هوشمند بهترین مسیر را انتخاب می‌کند؛ بنابراین وقتی یک پروتکل یا مسیر مسدود یا کند شود، اتصال به‌صورت خودکار از مسیر جایگزین ادامه پیدا می‌کند. R2vpn روی شبکه‌های فیلترشده، اینترنت ملی و شرایط اختلال شدید — از جمله مسدودسازی پروتکل‌ها، اختلال DNS و کندی شدید — آزمایش و بهینه‌سازی شده است.

---

## مزایا و ویژگی‌ها

- 🧠 **معماری چندموتوره (Multi-Engine):** ترکیب موتورهای قدرتمند **Xray**، **sing-box**، **WireGuard/WARP** و موتورهای اختصاصی **تونل DNS** (StormDNS، Soar، CottenDNS و Relay) در یک اپلیکیشن.
- ⚡ **انتخاب هوشمند مسیر و اتصال موازی:** آزمایش هم‌زمان موتورها و نودها، انتخاب سریع‌ترین مسیر و جابه‌جایی خودکار در صورت خطا یا افت کیفیت.
- 🛡️ **مقاوم در اختلالات شدید و اینترنت ملی:** طراحی‌شده برای شرایطی که روش‌های معمول اتصال از کار می‌افتند؛ از جمله مسدودسازی پروتکل‌ها، اختلال DNS و محدودیت‌های شدید شبکه.
- 🌐 **سازگاری با پروتکل‌های مدرن:** VLESS، VMess، Trojan، Shadowsocks، Hysteria2، TUIC، WireGuard، SSH، OpenVPN، SOCKS5 و بیشتر.
- 🔍 **اسکن هوشمند نودها:** بررسی خودکار سلامت و کیفیت سرورها و حذف مسیرهای ناپایدار.
- 🔒 **حریم خصوصی و بدون لاگ (Zero-Logs):** عدم ثبت ترافیک و اطلاعات کاربری، همراه با نگهداری امن تنظیمات.
- 🇮🇷 **رابط کاربری فارسی و راست‌به‌چپ:** سبک، سریع و ساده برای استفاده روزمره.
- 📱 **بهینه برای اندروید:** سازگار با معماری `arm64-v8a` و اندروید 8 به بالا.

---

## دانلود

- **GitHub Releases:** [آخرین نسخه (v2.6.4)](https://github.com/mwhammadrez/r2vpn/releases/latest)
- **صفحه دانلود:** [mmdrlx.ir/downloads](https://mmdrlx.ir/downloads/)
- **لینک مستقیم APK:** [R2vpn-latest.apk](https://mmdrlx.ir/downloads/R2vpn-latest.apk)

<p align="center">
  <a href="https://github.com/mwhammadrez/r2vpn/releases/latest"><img src="https://img.shields.io/badge/Download_Latest_APK-GitHub_Releases-2563eb?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK"></a>
  &nbsp;
  <a href="https://mmdrlx.ir/downloads/"><img src="https://img.shields.io/badge/Download-mmdrlx.ir-06b6d4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Download"></a>
</p>

### مشخصات نسخه ۲.۶.۴

| مشخصه | مقدار |
|---|---|
| نسخه | `2.6.4` (versionCode `69`) |
| نام فایل | `R2vpn-2.6.4-arm64.apk` |
| حجم | ۶۷٬۵۱۵٬۱۵۱ بایت (حدود ۶۴٫۴ مگابایت) |
| معماری | `arm64-v8a` |
| حداقل اندروید | Android 8.0 (API 26) |
| SHA-256 | `84258d6316bab28debb697a24fafa081fc8d8041d41ae306f9785e9388d40d6b` |

---

## راهنمای نصب

1. فایل `R2vpn-2.6.4-arm64.apk` را دانلود کنید.
2. در گوشی اندروید، اجازه **نصب از منابع ناشناس** را برای مرورگر یا فایل‌منیجر فعال کنید.
3. فایل APK را باز کرده و روی **Install** بزنید.
4. بعد از نصب، وارد اپلیکیشن شوید و اتصال را برقرار کنید.

> **نکته:** این نسخه مخصوص گوشی‌های `arm64-v8a` (اکثر گوشی‌های اندروید امروزی) است.

---

## تغییرات نسخه ۲.۶.۴

- بهبود پایداری اتصال و رفع خطاهای **اینترنت ملی و حالت اختلالات**
- بهبود عملکرد موتورهای اتصال و انتخاب هوشمند مسیر
- بهینه‌سازی رابط کاربری و رفع خطاهای جزئی

نسخه‌های قبلی و فایل‌های APK در بخش [Releases](https://github.com/mwhammadrez/r2vpn/releases) در دسترس هستند.

---

## لایسنس

این پروژه و اپلیکیشن **R2vpn** اختصاصی (Proprietary) هستند. تمامی حقوق محفوظ است.  
برای مشاهده شرایط کامل به فایل [LICENSE](LICENSE) مراجعه کنید.

> این ریپو صرفاً برای انتشار نسخه رسمی اپلیکیشن و لینک‌های دانلود است و **سورس‌کد اپلیکیشن در آن قرار ندارد**.
