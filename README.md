<div dir="rtl">

# قالب لاتک گزارش پروژه مهندسی به فارسی

قالب آماده برای گزارش پروژه کارشناسی یا گزارش شبیه‌سازی در رشته‌های مهندسی. فصل‌ها، جدول استقلال از شبکه، نمودار خطا، فهرست نمادها و منابع از پیش چیده شده‌اند. هر بخش یک کادر «راهنما» دارد که می‌گوید آنجا چه باید نوشت.

نمونه خروجی: [main.pdf](main.pdf)

![نمونه صفحه‌ها](preview.png)

## شروع در Overleaf

۱. وارد حساب Overleaf شوید و این پیوند را بزنید. یک نسخه از قالب با کامپایلر درست در حساب شما ساخته می‌شود:

**[باز کردن قالب در Overleaf](https://www.overleaf.com/docs?snip_uri=https://github.com/sharifpr-ir/persian-engineering-report-template/archive/refs/heads/main.zip&engine=xelatex&main_document=main.tex&snip_name=persian-engineering-report-template)**

۲. نام و عنوان را فقط در `settings.tex` عوض کنید.

اگر پیوند باز نشد، فایل‌ها را با دکمه Code و سپس Download ZIP بگیرید، در Overleaf گزینه New Project و سپس Upload Project را بزنید و Compiler را روی XeLaTeX بگذارید.

## شروع روی رایانه خودتان

به TeX Live با بسته‌های `xepersian`، `siunitx` و `pgfplots` نیاز دارید.

</div>

```
latexmk -xelatex main.tex
```

<div dir="rtl">

## فایل‌ها

| فایل | کار |
|---|---|
| `settings.tex` | عنوان، نام دانشجو، استاد و دانشگاه |
| `chapters/` | هر فصل در یک فایل |
| `references.bib` | منابع |
| `preamble.tex` | بسته‌ها، قلم و کادر راهنما |
| `chapters/A-checklist.tex` | فهرست بازبینی پیش از تحویل |

## پیش از تحویل

- همه دستورهای `\guide` را پاک کنید.
- اگر دانشگاه شما شیوه‌نامه دارد، حاشیه‌ها و صفحه جلد را با آن هماهنگ کنید. این قالب، قالب رسمی هیچ دانشگاهی نیست.
- پیوست بازبینی را پس از بررسی از `main.tex` بردارید.

عددهای جدول و نمودار نمونه از [قالب پروژه متلب](https://github.com/sharifpr-ir/matlab-student-project-template) آمده‌اند و با اجرای آن دوباره ساخته می‌شوند.

کد قالب آزاد است (مجوز MIT). قلم وزیرمتن مجوز OFL دارد که در پوشه `fonts` آمده است. این قالب را تیم [شریف پروژه](https://sharifpr.ir/) ساخته است.

</div>

## English

**[Open in Overleaf](https://www.overleaf.com/docs?snip_uri=https://github.com/sharifpr-ir/persian-engineering-report-template/archive/refs/heads/main.zip&engine=xelatex&main_document=main.tex&snip_name=persian-engineering-report-template)**

A Persian (right-to-left) LaTeX template for undergraduate engineering and simulation reports. It includes a cover page, symbol list, grid-independence table, log-log error plot drawn with pgfplots, Persian bibliography style, and a pre-submission checklist. Every section has a grey guidance box that says what belongs there. Compile with XeLaTeX. Works as an Overleaf upload. Not an official template of any university. Code: MIT. Vazirmatn font: SIL OFL.
