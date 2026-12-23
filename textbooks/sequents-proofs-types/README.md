<div dir="rtl">

# سیکوئنٹ، ثبوت، ٹائپ

[![سیکوئنٹ، ثبوت، ٹائپ](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/spt-ur.png)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/spt-screen-ur.pdf)

پروف تھیوری کا ایک کھلا تعارف۔ یہ رچرڈ زاک کی کتاب _[Sequents, Proofs, Types](https://builds.openlogicproject.org/textbooks/sequents-proofs-types)_ ہے، بول چال کی اردو میں۔

پروف تھیوری کی کتاب: سیکوئنٹ کیلکولس اور کٹ ہٹانا، نیچرل ڈیڈکشن اور نارمل فارم، باتیں ٹائپ کی طرح اور ثبوت پروگرام کی طرح، اور ثبوت کی تلاش۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/spt-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/spt-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/spt-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/spt-ur.epub)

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
cd ur/textbooks/sequents-proofs-types
latexmk -r ../../latexmkrc spt-screen.tex
```

<div dir="rtl">

`spt-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `spt-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔ انگریزی کتاب پر بھی یہی لائسنس ہے۔ کور اور کتاب کے اندر کی تصویریں [میتھیو لیڈ بیٹر](http://mattleadbeater.com) نے بنائی ہیں (CC BY-NC 4.0)؛ فوٹو کی اپنی شرطیں ہیں، جو کتاب کے آخر میں لکھی ہیں۔

</div>

---
title: 'سیکوئنٹ، ثبوت، ٹائپ: پروف تھیوری کا ایک کھلا تعارف'
lang: ur
dir: rtl
author:
- Richard Zach
- Open Logic Project
description: |
  رچرڈ زاک کی کتاب Sequents, Proofs, Types، بول چال کی اردو میں۔ ترجمہ AI نے کیا ہے۔ پروف تھیوری کی کتاب: سیکوئنٹ کیلکولس اور کٹ ہٹانا، نیچرل ڈیڈکشن اور نارمل فارم، باتیں ٹائپ کی طرح اور ثبوت پروگرام کی طرح، اور ثبوت کی تلاش۔
---
