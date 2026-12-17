[English](README.md) · **العربية**

<div dir="rtl">

# Lumi

متصفّح خلفيات (Wallpapers) بلغة Python، له واجهة ويب محلية وأدوات سطر أوامر. المعرض يستخدم دوّار WebGL، والمعاينات تُخدَّم من خدمة Python المحلية.

## التشغيل من المصدر

```bash
PYTHONPATH=src python3 -m lumi --help
PYTHONPATH=src python3 -m lumi                    # يشغّل الواجهة المحلية ويفتحها في المتصفح
PYTHONPATH=src python3 -m lumi --web-server --port 5910
PYTHONPATH=src python3 -m lumi --check-sources    # فحص المصادر
```

الواجهة المحلية تعمل على `127.0.0.1:5910`. افتح رابط خادم Lumi نفسه، وليس معاينة ملف ثابت، لأن الواجهة تحتاج مسارات `/api/*`. مفاتيح الـ API للمصادر تُقرأ من `~/.config/lumi/config.json`.

## المصادر

مصادر تعمل بدون مفتاح مثل Wallhaven وReddit وWikimedia Commons وBing Image of the Day وNASA وThe Met وArt Institute of Chicago وOpenverse وAniList وKitsu. وبعضها يحتاج مفتاح API (مثل Rijksmuseum وTMDB وfanart.tv). التحقق من ترخيص كل صورة وشروط كل مصدر مسؤوليتك.

يمكنك إضافة مصدر خاص من **الإعدادات → المصادر** بملف Python (scraper) يعرّف `SOURCE_NAME` و`SOURCE_URL` ودالة `search`. التفاصيل في [README الإنجليزي](README.md).

الواجهة تدعم العربية وخط المطلق (Almotlaq).

## هيكل المشروع

- `src/lumi/`: حزمة Python الفعّالة.
- `ui/`: معاينة معرض Lumi.
- `lumi-web/`: صفحة الهبوط العامة.
- معرّف تطبيق سطح المكتب: `io.github.abdullah4xx.Lumi`.

## الترخيص

هذا المشروع تحت [رخصة MIT](LICENSE).

</div>
