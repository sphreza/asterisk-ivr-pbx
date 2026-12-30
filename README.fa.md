<div dir="rtl">

# سامانه تلفن گویا و مرکز تلفن Asterisk

[English](README.md) | **فارسی**

یک IVR فارسی برای خطوط آنالوگ PSTN، ساخته‌شده با Asterisk 20، زبان AEL، درایور DAHDI و کارت آنالوگ OpenVox.

## قابلیت‌ها

- منوی صوتی فارسی (`fa`) برای تماس‌های ورودی
- زیرمنوی ۹ واحد با انتخاب از طریق DTMF
- شماره‌گیری مستقیم داخلی با اعتبارسنجی (چهار رقم، بازه ۶۰۰۰ تا ۶۰۴۰)
- انتقال به اپراتور (۶۰۰۰) در صورت وارد نکردن عدد در منوی اصلی
- پخش پیام ورودی نامعتبر در منوی اصلی و شماره‌گیری داخلی

## فناوری‌ها

| بخش | مقدار |
|---|---|
| سیستم‌عامل | Rocky Linux 8 Minimal |
| مرکز تلفن | Asterisk 20.22.0 |
| زبان Dialplan | AEL |
| کارت تلفنی | OpenVox A1610P |
| درایور | DAHDI |
| رابط | Analog PSTN |
| صدا | WAV, Mono, 8000 Hz, 16-bit PCM |

## جریان تماس

```mermaid
flowchart TD
 A[تماس PSTN] --> B[from-pstn: پاسخ و پخش welcome]
 B --> C{ورودی}
 C -->|0| D[شماره‌گیری داخلی]
 C -->|1-9| E[زیرمنوی واحد]
 C -->|بدون ورودی| F[اپراتور 6000]
 C -->|نامعتبر| G[پخش invalid-option و قطع]
 D --> H{چهار رقم، 6000 تا 6040؟}
 H -->|بله| I[تماس با داخلی]
 H -->|خیر| G
```

## منوی اصلی

| کلید | مقصد | داخلی‌ها |
|---|---|---|
| 0 | شماره‌گیری داخلی | 6000–6040 |
| 1 | واحد اصلی | 6001–6004 |
| 2 | تدارکات | 6005 |
| 3 | مدیریت | 6006–6010 |
| 4 | امور مالی | 6011–6018 |
| 5 | بازرسی | 6040 |
| 6 | روابط عمومی | 6019–6025 |
| 7 | حراست | 6026–6029 |
| 8 | امور اداری | 6030–6034 |
| 9 | پشتیبانی فناوری اطلاعات | 6035–6039 |

در زیرمنوی واحدها، اگر کلید معتبری زده نشود تماس قطع می‌شود.

## سخت‌افزار پیشنهادی

| قطعه | حداقل قابل قبول | پیشنهاد |
|---|---|---|
| پردازنده | Intel Core i3 دو هسته‌ای | Intel Core i5 چهار هسته‌ای |
| RAM | 4GB | 8GB |
| فضای ذخیره‌سازی | SSD 64GB | SSD 120GB یا 128GB |
| شبکه | یک پورت Gigabit | دو پورت Gigabit |
| منبع تغذیه | پاور استاندارد | پاور باکیفیت و پایدار |
| برق پشتیبان | ضروری برای پایداری | UPS مناسب |
| خنک‌سازی | فن سالم | تهویه مناسب و مداوم |

## نصب و راه‌اندازی

پیش‌نیاز: Asterisk، DAHDI و درایور کارت نصب شده باشند. در پیکربندی کانال‌های DAHDI، کانال‌های ورودی باید `context=from-pstn` داشته باشند. تماس‌های خروجی از گروه `0` برقرار می‌شوند.

۱. از dialplan فعلی پشتیبان بگیرید و فایل جدید را کپی کنید:

```bash
cp -a /etc/asterisk/extensions.ael /etc/asterisk/extensions.ael.bak
cp -i extensions.ael /etc/asterisk/extensions.ael
```

۲. فایل‌های صوتی زیر را در مسیر `/var/lib/asterisk/sounds/fa/` قرار دهید (این فایل‌ها بخشی از فایل dialplan نیستند):

```text
welcome.wav            invalid-option.wav     Internal_Dialing.wav
Main_Office.wav        Procurement.wav        Management.wav
Finance.wav            Inspection.wav         Public_Relations.wav
Security.wav           Administration.wav     IT_Support.wav
```

۳. بارگذاری و بررسی:

```bash
asterisk -rx "ael reload"
asterisk -rx "dialplan show from-pstn"
asterisk -rx "dahdi show channels"
```

## مستندات

مستند فنی کامل: [Asterisk-IVR-Technical-Documentation-FA.pdf](Asterisk-IVR-Technical-Documentation-FA.pdf)

## توسعه‌های آینده

موارد زیر هنوز پیاده‌سازی نشده‌اند: اتصال تلفن‌های SIP، مسیریابی پیشرفته، مدیریت بهتر خطا، نظارت بر تماس‌ها، ثبت لاگ و مدیریت متمرکز داخلی‌ها.

## توسعه‌دهنده

**Reza Sepahvand** — Network Specialist | VoIP & Asterisk  
GitHub: [@Sphreza](https://github.com/Sphreza)

</div>
