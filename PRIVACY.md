# VelamKon privacy notice

**Pre-release notice for version 0.1.1.** This describes the current implementation; review of the final public release is still pending.

VelamKon is an on-device call and SMS filtering app. Protection starts disabled. Users choose each channel's mode and grant Android roles or permissions explicitly.

## Information used

- Phone numbers, contact lookup results, call state and call-log metadata for phone rules and missed-alert matching.
- SMS sender, timestamps, subscription and content for the default SMS inbox, sending, delivery, private quarantine and recovery.
- In companion SMS mode, notification access allows Android to deliver broad notification information. Matching is limited to eligible new notifications from the current default SMS application using an explicit telephone identity. Notification bodies are not persisted or logged by the listener.
- User-selected rules, schedules, exceptions, preferences and private blocked-call history.

## Storage and sharing

Settings, blocked-call history, SMS staging and quarantine, and delivery bookkeeping are stored in app-private device storage. Allowed SMS, recovered SMS and ordinary calls may also appear in Android's system providers. The app does not request Internet permission or include advertising or analytics services. It does not transmit these records to a VelamKon server. Android, carriers, other apps and document providers have their own privacy practices.

Users can explicitly export filtered call history as CSV or configuration as JSON through Android's document picker. A chosen destination may be cloud storage. Configuration export contains rules and preferences, not SMS bodies or blocked-call history. Treat exported files as sensitive; the app cannot delete third-party copies.

## Control and retention

Users can disable protection independently, revoke optional contact or notification access, and restore other default phone/SMS apps in Android settings. Recover wanted quarantined SMS before changing roles or uninstalling. Call history and SMS quarantine have separate retention and deletion controls. Receipt/deduplication metadata can remain after a message body is discarded. Clearing app storage or uninstalling removes app-private records but not system-provider records or exported files. Android application backup is disabled.

Full SMS mode does not support normal MMS/RCS handling. Companion SMS may dismiss some alerts after posting and cannot guarantee silence. Carrier and system call behavior may differ. Test allowed communications before relying on filtering.

## Contact

For general privacy questions, use the [official release repository's Issues page](https://github.com/sarmadiali98/velamkon-releases/issues). Issues are public; do not include personal data, message contents, private logs or signing credentials.

<div dir="rtl">

## خلاصهٔ حریم خصوصی

پردازش تماس‌ها و پیامک‌ها در خود دستگاه انجام می‌شود. نسخهٔ فعلی مجوز اینترنت، تبلیغات یا خدمات تحلیل رفتار ندارد. اطلاعات قرنطینه و تاریخچه در حافظهٔ خصوصی برنامه نگهداری می‌شود؛ پیامک‌های عادی یا بازیابی‌شده ممکن است در پایگاه دادهٔ اندروید نیز ثبت شوند. دسترسی به اعلان‌ها در حالت همراه گسترده است، اما برنامه فقط اعلان‌های واجد شرایط برنامهٔ پیامک پیش‌فرض را بررسی می‌کند و متن اعلان را ذخیره نمی‌کند.

کاربر می‌تواند محافظت را غیرفعال کند، مجوزها را لغو کند و تاریخچه یا پیامک‌های قرنطینه‌شده را مدیریت کند. فایل‌های صادرشده ممکن است در فضای ابری ذخیره شوند و حذف برنامه آن‌ها را حذف نمی‌کند. قبل از حذف برنامه، پیامک‌های موردنیاز را بازیابی کنید.

این اطلاعیه مربوط به نسخهٔ پیش از انتشار است.

</div>
