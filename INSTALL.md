# Installation and setup | راهنمای نصب

## Availability

No public APK is available yet. Wait for a release marked ready for testing in the official [Releases page](https://github.com/sarmadiali98/velamkon-releases/releases). Play Protect currently blocks the signed candidate on the developer's phone; keep it enabled. If installation is blocked, stop and report the exact warning and Android version. Do not circumvent device protection.

## When a release is available

1. Download the signed APK and published SHA-256 checksum directly from the official release.
2. On macOS, run `shasum -a 256 /path/to/VelamKon.apk` (substitute the actual filename). On Linux use `sha256sum`; on Windows use PowerShell `Get-FileHash -Algorithm SHA256`. Compare the complete result with the published checksum. If it differs, do not install.
3. Open the APK on a compatible Android 10+ device. Android may require per-source permission to install downloaded apps. Only proceed for the verified official file and if Android's security checks allow installation. You can revoke that source's installation permission afterwards.
4. Open VelamKon. Choose Full, Companion or Disabled independently for calls and SMS. Review the disclosures and grant only access you choose. Protection initially remains disabled.
5. Confirm normal incoming and outgoing calls and SMS with a trusted second device before adding rules and enabling protection. Verify allowed and matching events, screen-on and screen-off alerts, and recovery. Do not test by dialing real emergency numbers.
6. If ordinary communications fail, disable filtering and restore your original default apps through Android settings. Recover wanted quarantined SMS first.

## Updates and data

Install updates signed by the same release certificate over the existing installation. Do not install an APK with a mismatched checksum or signature. Earlier debug builds may use another certificate. Android may reject replacing them with a release APK. Before uninstalling a debug build, recover wanted quarantined messages and export configuration and any needed call history. Uninstalling deletes app-private settings and history. Normal system call-log and SMS records, and files you exported, are separate.

Full SMS mode is not suitable if MMS or RCS is required; returning to another app may not recover messages missed during the default-role period. Companion SMS may dismiss only eligible notifications after posting, so sound or vibration can already have occurred. Companion calls may still display incoming and missed-call UI. See [Permissions](PERMISSIONS.md).

<div dir="rtl">

## نصب و راه‌اندازی

در حال حاضر فایل نصب عمومی در دسترس نیست. پس از انتشار، فایل امضاشده و مقدار SHA-256 را از بخش انتشارهای رسمی دریافت و بررسی کنید. اگر Play Protect مانع نصب شد، نصب را متوقف کنید و پیام خطا و نسخهٔ اندروید را گزارش دهید؛ محافظت امنیتی دستگاه را غیرفعال نکنید.

پس از نصب، حالت کامل، همراه یا غیرفعال را برای تماس و پیامک جداگانه انتخاب کنید. پیش از فعال کردن فیلتر، دریافت و ارسال عادی را با یک دستگاه دیگر آزمایش کنید. اگر مشکلی پیش آمد، فیلتر را غیرفعال کنید و برنامه‌های پیش‌فرض قبلی را بازگردانید. قبل از حذف برنامه، پیامک‌های موردنیاز را از قرنطینه بازیابی و تنظیمات را صادر کنید.

حالت کامل پیامک از MMS و RCS پشتیبانی معمول ندارد. حالت همراه ممکن است اعلان را پس از پخش صدا حذف کند یا رابط تماس و اعلان تماس ازدست‌رفته را پنهان نکند.

</div>
