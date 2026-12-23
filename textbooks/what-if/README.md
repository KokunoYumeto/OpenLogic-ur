<div dir="rtl">

# یوں ہوتا تو کیا ہوتا؟

[![یوں ہوتا تو کیا ہوتا؟](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/wi-ur.png)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/wi-screen-ur.pdf)

نان کلاسیکل لاجکوں کا ایک کھلا تعارف۔ یہ آڈری یاپ اور رچرڈ زاک کی کتاب _[What If?](https://builds.openlogicproject.org/textbooks/what-if/)_ ہے، بول چال کی اردو میں۔

ان لاجکوں کی کتاب جو کلاسیکل لاجک سے الگ راستہ لیتی ہیں یا اس سے آگے جاتی ہیں: کئی ویلیوز والی، موڈل، کاؤنٹر فیکچوئل، انٹیوشنسٹک اور تضاد جھیلنے والی لاجکیں۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/wi-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/wi-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/wi-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/wi-ur.epub)

اس فولڈر میں صرف وہ فائلیں ہیں جو اسی کتاب کی ہیں۔ باب [بول چال کی اردو والے Open Logic Text](https://github.com/KokunoYumeto/OpenLogic-ur) سے آتے ہیں۔

## PDF خود بنانا

آپ کو چاہیے TeX Live، [OpenLogic](https://github.com/OpenLogicProject/OpenLogic)، اور اس کی تصویریں:

</div>

```sh
git clone https://github.com/OpenLogicProject/OpenLogic.git
cd OpenLogic/assets
git clone https://github.com/OpenLogicProject/portraits.git
git clone https://github.com/OpenLogicProject/photos.git
cd ../locale
git clone https://github.com/KokunoYumeto/OpenLogic-ur.git ur
cd ur/textbooks/what-if
latexmk -r ../../latexmkrc wi-screen.tex
```

<div dir="rtl">

`wi-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `wi-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔ انگریزی کتاب پر بھی یہی لائسنس ہے۔ کور اور کتاب کے اندر کی تصویریں [میتھیو لیڈ بیٹر](http://mattleadbeater.com) نے بنائی ہیں (CC BY-NC 4.0)؛ فوٹو کی اپنی شرطیں ہیں، جو کتاب کے آخر میں لکھی ہیں۔

</div>

---
title: 'یوں ہوتا تو کیا ہوتا؟ نان کلاسیکل لاجکوں کا ایک کھلا تعارف'
lang: ur
dir: rtl
author:
- Audrey Yap
- Richard Zach
- Open Logic Project
description: |
  آڈری یاپ اور رچرڈ زاک کی کتاب What If?، بول چال کی اردو میں۔ ترجمہ AI نے کیا ہے۔ ان لاجکوں کی کتاب جو کلاسیکل لاجک سے الگ راستہ لیتی ہیں یا اس سے آگے جاتی ہیں: کئی ویلیوز والی، موڈل، کاؤنٹر فیکچوئل، انٹیوشنسٹک اور تضاد جھیلنے والی لاجکیں۔
---
