<div dir="rtl">

# باکس اور ڈائمنڈ

[![باکس اور ڈائمنڈ](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/bd-ur.png)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/bd-screen-ur.pdf)

موڈل لاجک کا ایک کھلا تعارف۔ یہ رچرڈ زاک کی کتاب _[Boxes and Diamonds](https://bd.openlogicproject.org/)_ ہے، بول چال کی اردو میں۔

موڈل لاجک، یعنی "ضرور ہوگا" اور "ہو سکتا ہے" کی لاجک کی کتاب: ممکن دنیاؤں والے ماڈل، ڈیریویشن، کمپلیٹنس، فلٹریشن اور ٹیبلو؛ اور اس کے بعد انٹیوشنسٹک لاجک، کاؤنٹر فیکچوئل، اور وقت اور علم کی لاجکیں۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/bd-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/bd-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/bd-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/bd-ur.epub)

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
cd ur/textbooks/boxes-and-diamonds
latexmk -r ../../latexmkrc bd-screen.tex
```

<div dir="rtl">

`bd-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `bd-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔ انگریزی کتاب پر بھی یہی لائسنس ہے۔ کور اور کتاب کے اندر کی تصویریں [میتھیو لیڈ بیٹر](http://mattleadbeater.com) نے بنائی ہیں (CC BY-NC 4.0)؛ فوٹو کی اپنی شرطیں ہیں، جو کتاب کے آخر میں لکھی ہیں۔

</div>

---
title: 'باکس اور ڈائمنڈ: موڈل لاجک کا ایک کھلا تعارف'
lang: ur
dir: rtl
author:
- Richard Zach
- Open Logic Project
description: |
  رچرڈ زاک کی کتاب Boxes and Diamonds، بول چال کی اردو میں۔ ترجمہ AI نے کیا ہے۔ موڈل لاجک، یعنی "ضرور ہوگا" اور "ہو سکتا ہے" کی لاجک کی کتاب: ممکن دنیاؤں والے ماڈل، ڈیریویشن، کمپلیٹنس، فلٹریشن اور ٹیبلو؛ اور اس کے بعد انٹیوشنسٹک لاجک، کاؤنٹر فیکچوئل، اور وقت اور علم کی لاجکیں۔
---
