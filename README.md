# Bitcoin Price Direction Prediction
[English](#english) | [فارسی](#فارسی)

## English
An educational binary classification experiment predicting whether the next daily closing price exceeds today's close, using information available after today's close.

### Dataset and workflow
3,793 daily observations (2013–2023), with Date, Open, High, Low, Close and Vol. columns. Volume is textual and excluded from the models. The source and redistribution license were not supplied; verify them before publishing the CSV or derived outputs.

1. Inspect missing values, distributions and historical trends with pandas, Matplotlib and Seaborn.
2. Engineer signed Open−Close and Low−High differences and a quarter-ending-month indicator using pandas/NumPy-compatible operations.
3. Label next-day increases as 1, otherwise 0; discard the final unlabeled row.
4. Split chronologically (85/15), purge the boundary row, and fit scaling only on training data using scikit-learn pipelines.
5. Compare Logistic Regression (linear baseline), Decision Tree (nonlinear rules), and KNN (distance-based classification).

### Results
| Model | Train ROC-AUC | Validation ROC-AUC | Validation accuracy |
|---|---:|---:|---:|
| Logistic Regression | 0.5340 | 0.5289 | 0.4851 |
| Decision Tree | 1.0000 | 0.4938 | 0.4886 |
| KNN | 0.7520 | 0.4769 | 0.4938 |

Logistic Regression has the highest validation AUC in this revised experiment, but all models perform near random ranking. The tree overfits. No reliable trading edge is established. The original random-split experiment is not directly comparable.

![Historical prices](assets/closing_price.png)
![Model comparison](assets/model_comparison.png)
![ROC curves](assets/roc_curves.png)

### Run locally
Place `bitcoin.csv` next to the notebook, then run:
```bash
python -m pip install -r requirements.txt
jupyter notebook
```
Open `Predicting_Bitcoin_Price_with_Machine_Learning.ipynb` and select Run All. Figures and metrics are saved in `assets/`.

### Limitations and future work
Single chronological holdout, no independent test or backtest. Explore walk-forward validation, lagged returns, relative price ranges, volume parsing and regularized trees. This is an educational project, not a trading system.

## فارسی
<div dir="rtl">

### معرفی پروژه
هدف پروژه پیش‌بینی جهت تغییر قیمت بسته‌شدن روز بعد بیت‌کوین است، نه مقدار دقیق قیمت. مسئله از نوع طبقه‌بندی دودویی است و پیش‌بینی پس از پایان روز جاری انجام می‌شود.

### داده‌ها و مراحل اجرا
دیتاست شامل ۳۷۹۳ رکورد روزانه از سال ۲۰۱۳ تا ۲۰۲۳ است. ستون حجم معاملات متنی است و در مدل‌ها استفاده نشده است. منبع و مجوز انتشار دیتاست مشخص نیست و باید پیش از انتشار بررسی شود.

- تحلیل اکتشافی و بررسی داده‌های خالی با Pandas و مصورسازی با Matplotlib و Seaborn.
- ساخت ویژگی اختلاف قیمت باز و بسته، اختلاف کمترین و بیشترین قیمت و نشانگر ماه پایانی فصل.
- تعیین برچسب افزایش قیمت روز بعد و حذف آخرین ردیف فاقد برچسب معتبر.
- تقسیم زمانی ۸۵/۱۵، حذف ردیف مرزی و استانداردسازی فقط بر اساس داده آموزش.
- مقایسه رگرسیون لجستیک، درخت تصمیم و نزدیک‌ترین همسایه با Scikit-learn.

### نتایج
در نسخه اصلاح‌شده، رگرسیون لجستیک با ROC-AUC اعتبارسنجی ۰٫۵۲۸۹ بهترین نتیجه نسبی را دارد. عملکرد هر سه مدل نزدیک به تصادفی است و درخت تصمیم بیش‌برازش دارد. جدول و نمودارهای بخش انگلیسی نتایج اجرای واقعی نسخه اصلاح‌شده هستند.

### اجرا و توسعه
پس از نصب وابستگی‌ها طبق دستورات بخش انگلیسی، نوت‌بوک را باز کرده و همه سلول‌ها را اجرا کنید. نمودارها و معیارها در پوشه assets ذخیره می‌شوند. برای توسعه آینده می‌توان از اعتبارسنجی پیش‌رونده، بازده‌های تأخیری، ویژگی‌های نسبی و محدودکردن عمق درخت استفاده کرد. این پروژه آموزشی است و سودآوری را اثبات نمی‌کند.

</div>
