<div align="center">

# 🔐 Arvan Wildcard SSL

<p dir="rtl"><strong>صدور و تمدید خودکار گواهی SSL برای دامنه‌ها و زیردامنه‌های آروان‌کلاد</strong></p>

<p dir="rtl">یک بار راه‌اندازی کنید؛ تمدید گواهی‌ها را به اسکریپت بسپارید.</p>

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white)
![DNS-01](https://img.shields.io/badge/DNS--01-0E7490?style=flat-square)
![Auto Renewal](https://img.shields.io/badge/Auto%20Renewal-16A34A?style=flat-square)
![PasarGuard](https://img.shields.io/badge/PasarGuard-Compatible-6366F1?style=flat-square)

[راهنمای فارسی](#fa) • [English Documentation](#en)

</div>

---

<a name="fa"></a>
<div dir="rtl" align="right">

## 📖 معرفی پروژه

اگر مدیریت DNS دامنه‌های شما روی آروان‌کلاد است، با این اسکریپت می‌توانید گواهی رایگان و معتبر **Let's Encrypt** را برای دامنه و تمام زیردامنه‌های یک‌سطحی آن دریافت کنید؛ بدون نیاز به ساخت دستی رکوردهای تأیید مالکیت یا تمدید دستی گواهی‌ها.

اسکریپت با استفاده از رابط برنامه‌نویسی آروان‌کلاد و ابزار `lego`، مراحل صدور گواهی را خودکار انجام می‌دهد. همچنین در صورت شناسایی مسیر پیش‌فرض پاسارگارد، گواهی‌ها را در پوشه قابل دسترس پنل قرار می‌دهد تا بتوانید از آن‌ها در اینباندهای TLS استفاده کنید.

### 🌐 چرا گواهی Wildcard؟

به‌جای دریافت یک گواهی جداگانه برای هر زیردامنه، کافی است دامنه اصلی را وارد کنید. برای مثال، یک گواهی برای دامنه `example.com` نام‌های زیر را پوشش می‌دهد:

</div>

<div dir="ltr">

```text
example.com + *.example.com
│
├── example.com          ✓
├── panel.example.com    ✓
├── node1.example.com    ✓
├── api.example.com      ✓
└── api.dev.example.com  ✗
```

</div>

<div dir="rtl" align="right">

برای پوشش زیردامنه‌های عمیق‌تر مانند `api.dev.example.com`، دامنه `dev.example.com` را نیز جداگانه وارد کنید.

## ✨ امکانات

- 🔒 **گواهی رایگان و معتبر:** صدور گواهی برای دامنه اصلی و زیردامنه‌های یک‌سطحی آن.
- ⚡ **نصب آسان:** راه‌اندازی با یک دستور و نصب خودکار پیش‌نیازهای لازم.
- 🔄 **تمدید خودکار:** بررسی روزانه گواهی‌ها با تایمر سیستم و تمدید در زمان لازم.
- 🌍 **پشتیبانی از چند دامنه:** مدیریت چندین دامنه با یک کلید API دارای مجوز کافی.
- 🛡️ **تأیید مالکیت از طریق DNS:** بدون نیاز به باز کردن پورت ۸۰ برای چالش صدور گواهی یا تغییر وب‌سرور.
- 🚀 **سازگار با پاسارگارد:** شناسایی مسیر پیش‌فرض پنل و ذخیره گواهی‌ها در پوشه مشترک آن.
- 📂 **مسیر ثابت فایل‌ها:** بدون نیاز به تغییر مسیر گواهی در تنظیمات سرویس پس از تمدید.
- 🔑 **محافظت از اطلاعات حساس:** ورود مخفی کلید API، ذخیره محلی با دسترسی محدود و اعتبارسنجی جفت گواهی و کلید قبل از انتشار.

## 📋 پیش‌نیازها

- سرور اوبونتو با معماری `AMD64` یا `ARM64` و سرویس `systemd`.
- دسترسی به ترمینال تعاملی سرور، ابزار `curl` و دسترسی `root` یا `sudo`.
- دامنه‌ای که نام‌سرورهای عمومی آن روی آروان‌کلاد تنظیم شده باشند.
- کلید API آروان‌کلاد با مجوز ایجاد و حذف رکوردهای DNS برای تمام دامنه‌های موردنظر.

[🔑 ساخت و مدیریت کلید API آروان‌کلاد](https://npanel.arvancloud.ir/profile/api-keys)

## 🚀 نصب و راه‌اندازی

دستور زیر را در ترمینال سرور اوبونتو اجرا کنید:

</div>

<div dir="ltr">

```bash
curl -fsSL https://raw.githubusercontent.com/mmdkevin/arvan-wildcard-ssl/main/install.sh | bash
```

</div>

<div dir="rtl" align="right">

پس از اجرای دستور، مراحل زیر را انجام دهید:

1. تعداد دامنه‌هایی را که نیاز به گواهی دارند وارد کنید.
2. نام هر دامنه را بدون پروتکل وارد کنید؛ برای مثال `example.com`.
3. کلید API آروان‌کلاد را وارد کنید (هنگام تایپ نمایش داده نمی‌شود).

پس از تکمیل مراحل، اسکریپت گواهی‌ها را صادر می‌کند، تایمر تمدید را فعال می‌کند و مسیر فایل‌ها را در ترمینال نمایش می‌دهد.

> پیش از اجرا می‌توانید [کد نصاب](install.sh) و [اسکریپت اصلی](arvan_ssl.py) را بررسی کنید. ادامه نصب به معنی پذیرش [شرایط Let's Encrypt](https://letsencrypt.org/repository/) است.

## 📁 مسیر ذخیره گواهی‌ها

برای هر دامنه یک پوشه مجزا ایجاد می‌شود. مسیرها برای دامنه نمونه به شکل زیر هستند:

| نوع نصب | مسیر پوشه |
| --- | --- |
| سرور معمولی | `/var/lib/arvan-wildcard/certs/example.com/` |
| نصب پیش‌فرض پاسارگارد | `/var/lib/pasarguard/arvan-certs/example.com/` |

در هر پوشه، دو فایل اصلی در دسترس قرار می‌گیرد:

| فایل | کاربرد |
| --- | --- |
| `fullchain.pem` | گواهی SSL به همراه زنجیره گواهی‌ها |
| `privkey.pem` | کلید خصوصی گواهی |

مسیر این فایل‌ها بعد از تمدید تغییر نمی‌کند.

## 🚀 استفاده در پنل پاسارگارد (PasarGuard)

در نصب پیش‌فرض داکر پاسارگارد، پوشه `/var/lib/pasarguard` از قبل در اختیار کانتینر پنل قرار دارد. بنابراین با شناسایی این مسیر توسط نصاب، برای همین ساختار پیش‌فرض نیازی به تعریف یک Docker mount جدید نیست.

برای استفاده از گواهی در اینباند، مقدار `streamSettings.security` را روی `tls` قرار دهید و نمونه زیر را به آرایه `streamSettings.tlsSettings.certificates` اضافه کنید:

</div>

<div dir="ltr">

```json
{
  "certificateFile": "/var/lib/pasarguard/arvan-certs/example.com/fullchain.pem",
  "keyFile": "/var/lib/pasarguard/arvan-certs/example.com/privkey.pem"
}
```

</div>

<div dir="rtl" align="right">

نام `example.com` را در هر دو مسیر با دامنه خود جایگزین کنید. اگر اینباند روی یک نود جداگانه اجرا می‌شود، هر دو فایل باید در مسیر تنظیم‌شده برای Xray روی همان نود قابل خواندن باشند.

[مستندات تنظیم هسته پاسارگارد](https://docs.pasarguard.org/fa/panel/core/) • [ساختار Docker پنل](https://github.com/PasarGuard/panel/blob/main/docker-compose.yml)

## 🔄 تمدید خودکار گواهی‌ها

پس از نصب، تایمر `systemd` هر روز گواهی‌ها را بررسی می‌کند. در صورت نیاز به تمدید، گواهی جدید و کلید آن پس از اعتبارسنجی در همان مسیرهای قبلی منتشر می‌شوند.

**بررسی وضعیت تایمر:**

</div>

<div dir="ltr">

```bash
systemctl list-timers arvan-wildcard-renew.timer
```

</div>

<div dir="rtl" align="right">

**مشاهده گزارش‌های تمدید:**

</div>

<div dir="ltr">

```bash
sudo journalctl -u arvan-wildcard-renew.service -n 50 --no-pager
```

</div>

<div dir="rtl" align="right">

**نکته:** سرویس استفاده‌کننده از TLS ممکن است برای خواندن گواهی جدید به بارگذاری مجدد نیاز داشته باشد. این اسکریپت به‌صورت خودکار سرویس پنل یا Xray را ری‌استارت نمی‌کند.

## ⚙️ تغییر دامنه‌ها و به‌روزرسانی

برای به‌روزرسانی اسکریپت یا تغییر تنظیمات، همان دستور نصب را دوباره اجرا کنید. وقتی سؤال `Change the saved configuration?` نمایش داده شد:

- برای حفظ تنظیمات فعلی، کلید Enter را بزنید. در صورت شناسایی نصب پیش‌فرض پاسارگارد، گواهی‌های قبلی نیز در شرایط عادی به مسیر مشترک منتقل می‌شوند.
- برای تغییر دامنه‌ها یا کلید API، گزینه `y` را وارد کنید و فهرست کامل دامنه‌هایی را که می‌خواهید مدیریت شوند، ثبت کنید.

برای توقف تمدید یک دامنه، پس از تهیه نسخه پشتیبان و اطمینان از عدم استفاده سرویس‌ها، پوشه گواهی آن دامنه را حذف کنید؛ بررسی‌های بعدی از آن عبور می‌کنند. برای افزودن مجدد دامنه، تنظیمات را با نصاب تغییر دهید.

## 🛡️ امنیت و رفع خطا

کلید API در فایل `/etc/arvan-wildcard/config.json` روی خود سرور با دسترسی محدود به کاربر ریشه ذخیره می‌شود. این فایل و کلیدهای خصوصی گواهی‌ها را در GitHub یا گزارش‌های خطا منتشر نکنید.

| مشکل | راه‌حل |
| --- | --- |
| خطای API آروان‌کلاد | مجوز مدیریت رکوردهای DNS را برای همه دامنه‌ها بررسی کنید. |
| خطای تأیید DNS | نام‌سرورهای عمومی دامنه و گزارش تمدید را بررسی کنید. |
| خطای پیدا نشدن فایل در پاسارگارد | مسیر نمایش‌داده‌شده توسط نصاب و دسترسی Xray به هر دو فایل را بررسی کنید. |

برای گزارش مشکل، نسخه اوبونتو و بخش مرتبط گزارش خطا را (بدون اطلاعات محرمانه) در [Issues](https://github.com/mmdkevin/arvan-wildcard-ssl/issues) ثبت کنید.

اگر این پروژه برای شما مفید بود، با دادن یک ستاره ⭐ در GitHub از توسعه آن حمایت کنید.

</div>

---

<a name="en"></a>

## 🇬🇧 English Documentation

### 📖 Overview

**Arvan Wildcard SSL** automates Let's Encrypt certificate issuance for domains hosted on ArvanCloud DNS. It uses `lego` and the DNS-01 challenge to obtain and maintain certificates, with built-in support for the default PasarGuard Docker directory layout.

A single certificate covers the requested domain and its first-level subdomains. For example, `example.com` and `*.example.com` cover `panel.example.com`, but not `api.dev.example.com`. To cover the latter, configure `dev.example.com` separately.

### ✨ Features

- Free Let's Encrypt certificates for the domain and its wildcard.
- Interactive one-command setup on Ubuntu (AMD64 and ARM64).
- Multiple domains with a single authorized ArvanCloud API key.
- DNS-01 validation without opening port 80 for certificate issuance.
- Daily checks and automatic renewal via a persistent systemd timer.
- PasarGuard shared-directory detection and stable PEM file paths.
- Hidden API key input, root-only configuration and certificate/key validation before publishing.

### 📋 Requirements

Ubuntu with systemd, curl, an interactive terminal and root or sudo privileges; domains delegated to ArvanCloud DNS; and an [ArvanCloud API key](https://npanel.arvancloud.ir/profile/api-keys) authorized to create and delete DNS records for every managed domain.

### 🚀 Installation

```bash
curl -fsSL https://raw.githubusercontent.com/mmdkevin/arvan-wildcard-ssl/main/install.sh | bash
```

Enter the number of domains, their names and your API key. The installer sets up the required components and renewal timer, obtains certificates and prints their paths. You can review [install.sh](install.sh) and [arvan_ssl.py](arvan_ssl.py) before execution. Continuing means accepting the [Let's Encrypt Subscriber Agreement](https://letsencrypt.org/repository/).

### 📁 Certificate locations

| Environment | Directory for `example.com` |
| --- | --- |
| Standard Ubuntu | `/var/lib/arvan-wildcard/certs/example.com/` |
| Default PasarGuard layout | `/var/lib/pasarguard/arvan-certs/example.com/` |

Each directory exposes `fullchain.pem` (certificate chain) and `privkey.pem` (private key). Both paths remain stable across renewals.

### 🚀 PasarGuard integration

The default PasarGuard Docker mount exposes `/var/lib/pasarguard` to the panel. Set `streamSettings.security` to `tls` and add this entry to the `streamSettings.tlsSettings.certificates` array:

```json
{
  "certificateFile": "/var/lib/pasarguard/arvan-certs/example.com/fullchain.pem",
  "keyFile": "/var/lib/pasarguard/arvan-certs/example.com/privkey.pem"
}
```

Replace `example.com` with your domain. For remote inbounds, both files must be readable by Xray at the configured paths on the node itself.

[Core configuration](https://docs.pasarguard.org/en/panel/core/) • [Docker configuration](https://github.com/PasarGuard/panel/blob/main/docker-compose.yml)

### 🔄 Automatic renewal

A systemd timer checks managed certificates daily and publishes validated replacements when renewal is due. The TLS-serving application may need to reload its certificates; the script does not automatically restart Xray or PasarGuard.

Check the timer:

```bash
systemctl list-timers arvan-wildcard-renew.timer
```

View renewal logs:

```bash
sudo journalctl -u arvan-wildcard-renew.service -n 50 --no-pager
```

### ⚙️ Updates and configuration

Run the installation command again. At `Change the saved configuration?`, press Enter to keep existing settings (and migrate certificates to the default PasarGuard directory when applicable), or enter `y` to configure the full domain list and API key again.

To skip a domain in future renewals, back up and remove its certificate directory only after confirming no service still depends on it. Reconfigure the installer to add it back.

### 🛡️ Security and troubleshooting

The API key is stored locally in `/etc/arvan-wildcard/config.json` with root-only file permissions. Never commit it or any private key.

| Symptom | What to check |
| --- | --- |
| ArvanCloud API error | DNS record permissions for all configured domains. |
| DNS challenge timeout | Authoritative nameservers and renewal logs. |
| Missing certificate in PasarGuard | Installer output paths and file access from the Xray container or node. |

Report reproducible problems in [GitHub Issues](https://github.com/mmdkevin/arvan-wildcard-ssl/issues) with your Ubuntu version and relevant logs, after removing secrets.

---

<div align="center">

**Developed by [mmdkevin](https://github.com/mmdkevin)**

[⭐ Star this project](https://github.com/mmdkevin/arvan-wildcard-ssl) • [🐛 Report an issue](https://github.com/mmdkevin/arvan-wildcard-ssl/issues)

</div>
