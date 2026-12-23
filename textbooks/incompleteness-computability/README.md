<div dir="rtl">

# انکمپلیٹنس اور کمپیوٹیبلٹی

گوڈل کی تھیورموں کا ایک کھلا تعارف۔ یہ رچرڈ زاک کی کتاب _[Incompleteness and Computability](https://ic.openlogicproject.org/)_ ہے، بول چال کی اردو میں۔

گوڈل کی انکمپلیٹنس تھیورموں اور کمپیوٹیبلٹی کی کتاب: ریکرسیو فنکشن؛ فارمولوں اور ڈیریویشنوں کو نمبروں میں کیسے بدلیں؛ پہلی اور دوسری انکمپلیٹنس تھیورم؛ روسر، لوب اور ٹارسکی کی تھیورمیں؛ علمِ حساب کے ماڈل؛ سیکنڈ آرڈر لاجک اور لیمبڈا کیلکولس۔

- [سکرین پر پڑھنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/ic-screen-ur.pdf)
- [چھاپنے کے لیے (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/ic-print-ur.pdf)، اور اس کا [کور (PDF)](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/ic-print-cover-ur.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-ur/releases/latest/download/ic-ur.epub)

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
cd ur/textbooks/incompleteness-computability
latexmk -r ../../latexmkrc ic-screen.tex
```

<div dir="rtl">

`ic-screen.tex` سے سکرین والی رنگین کتاب بنتی ہے، `ic-print.tex` سے چھپائی والی کالی سفید کتاب۔

ترجمہ AI نے کیا ہے، اور کسی انسان نے اسے جانچا نہیں ہے۔ کس نے کیا کیا، یہ [پہلے صفحے](https://github.com/KokunoYumeto/OpenLogic-ur) پر لکھا ہے۔

لائسنس: [کریئیٹیو کامنز ایٹریبیوشن 4.0 انٹرنیشنل](https://creativecommons.org/licenses/by/4.0/deed.ur)۔

</div>
