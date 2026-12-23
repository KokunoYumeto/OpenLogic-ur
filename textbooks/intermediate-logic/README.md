<div dir="rtl">

# آگے کی لاجک

[![آگے کی لاجک](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/il-ur.png)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/il-screen-ur.pdf)

ایک کھلا تعارف۔ یہ مائیکل ہیلیٹ اور رچرڈ زاک کی کتاب _[Intermediate Logic](https://builds.openlogicproject.org/textbooks/intermediate-logic/)_ ہے، بول چال کی اردو میں۔

سیٹوں اور فرسٹ آرڈر لاجک سے شروع ہو کر کمپلیٹنس تھیورم تک، اور وہاں سے گوڈل کی انکمپلیٹنس تھیورموں، ٹارسکی اور لوب کی تھیورموں اور علمِ حساب کے نان سٹینڈرڈ ماڈلوں تک جانے والی کتاب۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/il-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/il-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/il-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/il-ur.epub)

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
cd ur/textbooks/intermediate-logic
latexmk -r ../../latexmkrc il-screen.tex
```

<div dir="rtl">

`il-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `il-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔ انگریزی کتاب پر بھی یہی لائسنس ہے۔ کور اور کتاب کے اندر کی تصویریں [میتھیو لیڈ بیٹر](http://mattleadbeater.com) نے بنائی ہیں (CC BY-NC 4.0)؛ فوٹو کی اپنی شرطیں ہیں، جو کتاب کے آخر میں لکھی ہیں۔

</div>

---
title: 'آگے کی لاجک: ایک کھلا تعارف'
lang: ur
dir: rtl
author:
- Michael Hallett
- Richard Zach
- Open Logic Project
description: |
  مائیکل ہیلیٹ اور رچرڈ زاک کی کتاب Intermediate Logic، بول چال کی اردو میں۔ ترجمہ AI نے کیا ہے۔ سیٹوں اور فرسٹ آرڈر لاجک سے شروع ہو کر کمپلیٹنس تھیورم تک، اور وہاں سے گوڈل کی انکمپلیٹنس تھیورموں، ٹارسکی اور لوب کی تھیورموں اور علمِ حساب کے نان سٹینڈرڈ ماڈلوں تک جانے والی کتاب۔
---
