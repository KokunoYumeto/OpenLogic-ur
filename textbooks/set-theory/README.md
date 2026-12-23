<div dir="rtl">

# سیٹ تھیوری

[![سیٹ تھیوری](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/settheory-ur.png)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/settheory-screen-ur.pdf)

ایک کھلا تعارف۔ یہ ٹم بٹن کی کتاب _[Set Theory](https://st.openlogicproject.org/)_ ہے، بول چال کی اردو میں۔

سیٹ تھیوری کو اس کے ایکسیوموں سے قدم بہ قدم کھڑا کرنے والی کتاب: سیدھے سادے سیٹوں سے ZFC تک، آرڈینل، کارڈینل اور چننے کے ایکسیوم کے ساتھ۔ ہر ایکسیوم پر یہ کتاب پوچھتی ہے کہ ہم اسے مانیں تو کیوں مانیں۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/settheory-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/settheory-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/settheory-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/settheory-ur.epub)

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
cd ur/textbooks/set-theory
latexmk -r ../../latexmkrc settheory-screen.tex
```

<div dir="rtl">

`settheory-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `settheory-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔ انگریزی کتاب پر بھی یہی لائسنس ہے۔ کور اور کتاب کے اندر کی تصویریں [میتھیو لیڈ بیٹر](http://mattleadbeater.com) نے بنائی ہیں (CC BY-NC 4.0)؛ فوٹو کی اپنی شرطیں ہیں، جو کتاب کے آخر میں لکھی ہیں۔

</div>

---
title: 'سیٹ تھیوری: ایک کھلا تعارف'
lang: ur
dir: rtl
author:
- Tim Button
- Open Logic Project
description: |
  ٹم بٹن کی کتاب Set Theory، بول چال کی اردو میں۔ ترجمہ AI نے کیا ہے۔ سیٹ تھیوری کو اس کے ایکسیوموں سے قدم بہ قدم کھڑا کرنے والی کتاب: سیدھے سادے سیٹوں سے ZFC تک، آرڈینل، کارڈینل اور چننے کے ایکسیوم کے ساتھ۔ ہر ایکسیوم پر یہ کتاب پوچھتی ہے کہ ہم اسے مانیں تو کیوں مانیں۔
---
