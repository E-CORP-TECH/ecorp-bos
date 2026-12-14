# E CORP Business OS — کانال به‌روزرسانی

این مخزن فقط برای انتشار به‌روزرسانی‌های E CORP Business OS است.
کد اصلی برنامه در این مخزن نیست.

## فایل‌ها

- `latest.json` — آخرین نسخه. برنامه این فایل را می‌خواند و می‌فهمد نسخهٔ جدید هست یا نه.
- بخش **Releases** — فایل ZIP به‌روزرسانی (`ECorpBOS-Update-<version>.zip`).

## ساختار latest.json

| فیلد | معنی |
|---|---|
| `version` | شمارهٔ نسخهٔ جدید، مثل `1.0.1` |
| `min_version` | کمترین نسخه‌ای که می‌تواند مستقیم به این نسخه به‌روز شود |
| `url` | لینک دانلود فایل ZIP |
| `sha256` | اثر انگشت فایل ZIP برای بررسی سالم بودن دانلود |
| `size` | حجم فایل به بایت |
| `notes` | توضیح کوتاه تغییرها |
| `published_at` | تاریخ انتشار (ISO 8601) |

## نحوهٔ انتشار نسخهٔ جدید

1. بسته را با `tools\installer\build-update-package.ps1` بساز.
2. در GitHub یک Release با تگ `v<version>` بساز.
3. فایل ZIP را به همان Release پیوست کن.
4. `latest.json` را با نسخه، لینک، `sha256` و حجم جدید به‌روز کن.

## لینک‌های ثابت

- آخرین نسخه: `https://raw.githubusercontent.com/E-CORP-TECH/ecorp-bos/main/latest.json`
- صفحهٔ انتشارها: `https://github.com/E-CORP-TECH/ecorp-bos/releases`
