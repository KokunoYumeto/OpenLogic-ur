<div dir="rtl">

# سیٹ، لاجک، کمپیوٹیشن

[![سیٹ، لاجک، کمپیوٹیشن](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/slc-ur.png)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/slc-screen-ur.pdf)

میٹا لاجک کا ایک کھلا تعارف۔ یہ رچرڈ زاک کی کتاب _[Sets, Logic, Computation](https://slc.openlogicproject.org/)_ ہے، بول چال کی اردو میں۔

میٹا لاجک کی پہلی کتاب: سیٹ، فنکشن اور ریلیشن؛ فرسٹ آرڈر لاجک اور اس کے دو سسٹم، سیکوئنٹ کیلکولس اور نیچرل ڈیڈکشن؛ کمپلیٹنس اور کمپیکٹنس کی تھیورمیں؛ اور ٹیورنگ مشینیں، جن سے نظر آتا ہے کہ کچھ سوالوں کا جواب کوئی مشین کبھی نہیں دے سکتی۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/slc-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/slc-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/slc-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/slc-ur.epub)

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
cd ur/textbooks/sets-logic-computation
latexmk -r ../../latexmkrc slc-screen.tex
```

<div dir="rtl">

`slc-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `slc-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔ انگریزی کتاب پر بھی یہی لائسنس ہے۔ کور اور کتاب کے اندر کی تصویریں [میتھیو لیڈ بیٹر](http://mattleadbeater.com) نے بنائی ہیں (CC BY-NC 4.0)؛ فوٹو کی اپنی شرطیں ہیں، جو کتاب کے آخر میں لکھی ہیں۔

</div>

---
title: 'سیٹ، لاجک، کمپیوٹیشن: میٹا لاجک کا ایک کھلا تعارف'
lang: ur
dir: rtl
author:
- Richard Zach
- Open Logic Project
description: |
  رچرڈ زاک کی کتاب Sets, Logic, Computation، بول چال کی اردو میں۔ ترجمہ AI نے کیا ہے۔ میٹا لاجک کی پہلی کتاب: سیٹ، فنکشن اور ریلیشن؛ فرسٹ آرڈر لاجک اور اس کے دو سسٹم، سیکوئنٹ کیلکولس اور نیچرل ڈیڈکشن؛ کمپلیٹنس اور کمپیکٹنس کی تھیورمیں؛ اور ٹیورنگ مشینیں، جن سے نظر آتا ہے کہ کچھ سوالوں کا جواب کوئی مشین کبھی نہیں دے سکتی۔
---
