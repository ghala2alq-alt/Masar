# Masar · مسار — Job Opportunities for Fresh Graduates

## ▶ [Live Demo: Open the Masar Dashboard](https://YOUR-USERNAME.github.io/masar-job-opportunities/)
### ▶ [العرض المباشر: افتح لوحة مسار](https://YOUR-USERNAME.github.io/masar-job-opportunities/)

**Notebook:** [Download notebook.ipynb](notebook.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/YOUR-USERNAME/masar-job-opportunities/blob/main/notebook.ipynb)

*Synthetic educational data · بيانات تعليمية اصطناعية*

---

**English** · [العربية](#arabic)

## 1. Project Title
**Masar: Job Opportunities for Fresh Graduates**

*Masar* (مسار) means "path" in Arabic. The project helps fresh graduates compare 12 technology specializations and see which path suits them.

## 2. Overview
The project analyzes 12 technology specializations using four measures: job opportunities, graduates, salary and required skills. The analysis was done in Python in Google Colab, and the results are presented in **Masar Demo Dashboard** (`index.html`), an interactive website in Arabic and English. The original notebook (`notebook.ipynb`) is included so you can run the analysis yourself.

The **Live Demo** and **Notebook** links are at the top of this page.

## 3. Problem Statement
A fresh graduate often does not know which specialization has more jobs, better pay or less competition, or what skills it requires. This project puts those answers side by side in one simple dashboard.

## 4. Objectives
1. Find the specialization with the most job opportunities.
2. Find the specialization with the most graduates.
3. Find the highest-paying specialization.
4. Find the specialization that requires the most skills.
5. Check whether more opportunities means a higher salary.
6. Present the results in an interactive, bilingual dashboard.

## 5. Dataset Description
One table: **12 rows** (one per specialization) and **5 columns**.

| Column | Meaning |
|---|---|
| `job_title` | Specialization name |
| `opportunities` | Number of job opportunities |
| `graduates` | Number of graduates |
| `salary` | Monthly salary (SAR) |
| `skills` | Number of required skills |

**Totals:** 1,230 opportunities · 770 graduates

**Averages:** 102.5 opportunities · 64.17 graduates · 7,925 SAR · 4.67 skills

## 6. Data Limitations
- **The data is synthetic and for education only. It does not represent real Saudi labor-market statistics.**
- With only 12 specializations, the results describe this sample and do not prove cause and effect.
- There is no time, city or experience-level data.
- The skill names in the demo account are an educational reference list; the dataset contains only the number of skills.

## 7. Technologies and Libraries Used
| Tool | Used for |
|---|---|
| Python · Google Colab | Running the analysis |
| pandas | The table, statistics, correlation and merging |
| matplotlib | Bar, scatter, histogram and lollipop charts |
| seaborn | Regression plot, heatmap and box plot |
| HTML · CSS · JavaScript | The dashboard (no external libraries) |
| GitHub Pages | Publishing the dashboard online |

## 8. Data Analysis Process
1. Build the dataset and define the analysis questions.
2. Calculate the average and maximum of each measure.
3. Compare specializations across the four measures.
4. Study the distribution: histogram, box plot, mean and median.
5. Calculate each specialization's share of all opportunities and graduates.
6. Merge two tables and confirm that no rows or values are lost.
7. Measure the relationships between the measures with correlation.

**Key findings**

- **Programmer** has the most opportunities (150) and the most graduates (100).
- **Data Scientist** has the highest salary (9,500 SAR).
- **AI** and **Data Scientist** require the most skills (6).
- Opportunities and graduates are strongly linked (0.93).
- Opportunities and salary are barely linked (−0.11): more jobs does not mean higher pay.

## 9. Data Visualization Techniques
- Sorted bar charts to compare specializations.
- Grouped bars and percentages to compare shares.
- A histogram and box plot to show distribution.
- Average and median lines as reference points.
- A scatter plot with a trend line to show relationships.
- A heatmap to show all correlations at once.
- One consistent color palette across the project.

## 10. Dashboard Features
**Masar Demo Dashboard** has three tabs:

| Tab | What you can do |
|---|---|
| **General Dashboard** | See key totals and averages, 5 charts and a full sortable table of all 12 specializations. |
| **Interactive Dashboard** | Create a demo account and enter your target job, skills, expected salary and city. You get the job titles that match you, your own dashboard, your skill gap and a 30-day plan. |
| **Data Explorer** | Filter by specialization, salary, opportunities, graduates and skills. Rank results, try what-if scenarios and read automatic insights. |

The dashboard also offers:

- Arabic and English, with a one-click switch.
- Desktop and mobile layouts.
- No sign-up with real data; the demo account is saved in your browser only.

## 11. Project Structure
```
├── index.html       Masar Demo Dashboard (the website)
├── README.md        Project overview
├── notebook.ipynb   The original analysis notebook (opens in Google Colab)
├── GUIDE.md         How to use the dashboard
└── CODING.md        The approved Python code, explained
```

## 12. How to Run
**Open on your computer:** double-click `index.html`. It opens in any browser, with no installation needed.

**Publish on GitHub Pages:**

1. Upload the five files to the main folder of a GitHub repository.
2. Go to **Settings → Pages**.
3. Under *Branch*, choose `main` and `/ (root)`, then click **Save**.
4. After one or two minutes, the **Live Demo** link at the top of this page opens the dashboard.

**Run the analysis:** download `notebook.ipynb` and open it in Google Colab (**File → Upload notebook**), or use the *Open in Google Colab* link at the top of this page. Then click **Runtime → Run all**. `CODING.md` explains each approved code cell.

## 13. Key Learning Outcomes
- Turning questions into data and comparisons.
- Using the mean, median and correlation, and knowing their limits.
- Choosing the right chart for each question.
- Checking data when merging tables.
- Building a clear, bilingual, interactive dashboard and publishing it online.
- Being honest about what synthetic data can and cannot show.

## 14. Training Program & Acknowledgment
This project was developed as part of the **Data Visualization & Storytelling Program** at **SDAIA Academy**.

It applies data analysis, data visualization and storytelling techniques to explore and communicate insights about job opportunities for fresh graduates across 12 specializations.

Special thanks to SDAIA Academy and the program trainers for their guidance and a valuable learning experience.

| Item | Details |
|---|---|
| **Project** | Masar: Job Opportunities for Fresh Graduates |
| **Program** | Data Visualization & Storytelling |
| **Training Institution** | [SDAIA Academy](https://github.com/SDAIAAcademy) |
| **GitHub** | [@SDAIAAcademy](https://github.com/SDAIAAcademy) |

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

# مسار · Masar — الفرص الوظيفية للخريجين الجدد

## 1. عنوان المشروع
**مسار: الفرص الوظيفية للخريجين الجدد**

يساعد المشروع الخريج الجديد على مقارنة 12 تخصصًا تقنيًا ومعرفة المسار المناسب له.

## 2. نظرة عامة
يحلل المشروع 12 تخصصًا تقنيًا بأربعة مقاييس: الفرص الوظيفية، والخريجون، والراتب، والمهارات المطلوبة. أُجري التحليل بلغة Python في Google Colab، وتُعرض النتائج في **لوحة مسار التجريبية** (`index.html`)، وهي موقع تفاعلي بالعربية والإنجليزية. والدفتر الأصلي (`notebook.ipynb`) مرفق لتشغيل التحليل بنفسك.

رابطا **العرض المباشر** و**الدفتر** في أعلى هذه الصفحة.

## 3. المشكلة
كثيرًا ما لا يعرف الخريج الجديد أي التخصصات فيه وظائف أكثر، أو رواتب أعلى، أو منافسة أقل، وما المهارات المطلوبة. يجمع هذا المشروع الإجابات في لوحة واحدة بسيطة.

## 4. الأهداف
1. معرفة التخصص الأكثر فرصًا وظيفية.
2. معرفة التخصص الأكثر خريجين.
3. معرفة التخصص الأعلى راتبًا.
4. معرفة التخصص الذي يتطلب مهارات أكثر.
5. معرفة هل تعني كثرة الفرص راتبًا أعلى.
6. عرض النتائج في لوحة تفاعلية ثنائية اللغة.

## 5. وصف البيانات
جدول واحد: **12 صفًا** (صف لكل تخصص) و**5 أعمدة**.

| العمود | معناه |
|---|---|
| `job_title` | اسم التخصص |
| `opportunities` | عدد الفرص الوظيفية |
| `graduates` | عدد الخريجين |
| `salary` | الراتب الشهري (ريال) |
| `skills` | عدد المهارات المطلوبة |

**المجاميع:** 1,230 فرصة · 770 خريجًا

**المتوسطات:** 102.5 فرصة · 64.17 خريجًا · 7,925 ريالًا · 4.67 مهارة

## 6. حدود البيانات
- **البيانات اصطناعية لأغراض تعليمية فقط، ولا تمثل إحصاءات حقيقية لسوق العمل السعودي.**
- عدد التخصصات 12 فقط، لذلك تصف النتائج هذه العينة ولا تثبت علاقة سبب ونتيجة.
- لا توجد بيانات عن الزمن أو المدن أو مستوى الخبرة.
- أسماء المهارات في الحساب التجريبي قائمة مرجعية تعليمية، والبيانات فيها عدد المهارات فقط.

## 7. التقنيات والمكتبات المستخدمة
| الأداة | الاستخدام |
|---|---|
| Python · Google Colab | تشغيل التحليل |
| pandas | الجدول والإحصاءات والارتباط والدمج |
| matplotlib | رسوم الأعمدة والانتشار والمدرج التكراري والمصاصة |
| seaborn | رسم الانحدار وخريطة الارتباط ومخطط الصندوق |
| HTML · CSS · JavaScript | اللوحة (دون مكتبات خارجية) |
| GitHub Pages | نشر اللوحة على الإنترنت |

## 8. مراحل تحليل البيانات
1. بناء البيانات وتحديد أسئلة التحليل.
2. حساب متوسط وأعلى قيمة لكل مقياس.
3. مقارنة التخصصات في المقاييس الأربعة.
4. دراسة التوزيع: المدرج التكراري، ومخطط الصندوق، والمتوسط والوسيط.
5. حساب نصيب كل تخصص من إجمالي الفرص والخريجين.
6. دمج جدولين والتأكد من عدم فقد أي صف أو قيمة.
7. قياس العلاقات بين المقاييس بمعامل الارتباط.

**أبرز النتائج**

- **مبرمج** الأعلى في الفرص (150) وفي عدد الخريجين (100).
- **عالم بيانات** الأعلى راتبًا (9,500 ريال).
- **ذكاء اصطناعي** و**عالم بيانات** يتطلبان أكثر المهارات (6).
- الفرص والخريجون مرتبطان بقوة (0.93).
- الفرص والراتب شبه منفصلين (‎−0.11): كثرة الوظائف لا تعني راتبًا أعلى.

## 9. أساليب التصوير البياني
- أعمدة مرتبة لمقارنة التخصصات.
- أعمدة مجمعة ونسب مئوية لمقارنة الحصص.
- مدرج تكراري ومخطط صندوق لعرض التوزيع.
- خطوط المتوسط والوسيط كنقاط مرجعية.
- مخطط انتشار مع خط اتجاه لعرض العلاقات.
- خريطة ارتباط تعرض كل العلاقات دفعة واحدة.
- ألوان موحدة في المشروع كله.

## 10. مزايا اللوحة
للوحة **مسار التجريبية** ثلاثة تبويبات:

| التبويب | ماذا يمكنك أن تفعل |
|---|---|
| **اللوحة العامة** | رؤية أهم المجاميع والمتوسطات، و5 رسوم، وجدول كامل قابل للترتيب للتخصصات الـ12. |
| **اللوحة التفاعلية** | إنشاء حساب تجريبي وإدخال وظيفتك المستهدفة ومهاراتك وراتبك المتوقع ومدينتك، فتحصل على المسميات المناسبة لك، ولوحتك الخاصة، وفجوة مهاراتك، وخطة لمدة 30 يومًا. |
| **مستكشف البيانات** | التصفية حسب التخصص والراتب والفرص والخريجين والمهارات، وترتيب النتائج، وتجربة سيناريوهات افتراضية، وقراءة ملاحظات تلقائية. |

وتوفر اللوحة أيضًا:

- العربية والإنجليزية، والتبديل بينهما بضغطة واحدة.
- تصميمًا يناسب الكمبيوتر والجوال.
- لا يلزم تسجيل ببيانات حقيقية، فالحساب التجريبي يُحفظ في متصفحك فقط.

## 11. هيكل المشروع
<div dir="ltr">

```
├── index.html       Masar Demo Dashboard (the website)
├── README.md        Project overview
├── notebook.ipynb   The original analysis notebook (opens in Google Colab)
├── GUIDE.md         How to use the dashboard
└── CODING.md        The approved Python code, explained
```

</div>

## 12. طريقة التشغيل
**الفتح على جهازك:** انقر نقرًا مزدوجًا على `index.html`، فيفتح في أي متصفح دون تثبيت.

**النشر على GitHub Pages:**

1. ارفع الملفات الخمسة إلى المجلد الرئيسي لمستودع على GitHub.
2. افتح **Settings ← Pages**.
3. تحت *Branch* اختر `main` و`/ (root)`، ثم اضغط **Save**.
4. بعد دقيقة أو دقيقتين، يفتح رابط **العرض المباشر** في أعلى هذه الصفحة اللوحة مباشرة.

**تشغيل التحليل:** نزّل `notebook.ipynb` وافتحه في Google Colab (**File ← Upload notebook**)، أو استخدم رابط *Open in Google Colab* في أعلى هذه الصفحة، ثم اضغط **Runtime ← Run all**. ويشرح `CODING.md` كل كود معتمد.

## 13. أبرز مخرجات التعلم
- تحويل الأسئلة إلى بيانات ومقارنات.
- استخدام المتوسط والوسيط والارتباط مع فهم حدودها.
- اختيار الرسم المناسب لكل سؤال.
- التحقق من البيانات عند دمج الجداول.
- بناء لوحة تفاعلية واضحة ثنائية اللغة ونشرها على الإنترنت.
- الوضوح فيما تستطيع البيانات الاصطناعية إثباته وما لا تستطيع.

## 14. البرنامج التدريبي والشكر
طُوّر هذا المشروع ضمن **برنامج تصوير البيانات وسرد القصص بالبيانات** في **أكاديمية سدايا**.

يطبق المشروع أساليب تحليل البيانات وتصويرها وسرد القصص بها، لاستكشاف الفرص الوظيفية للخريجين الجدد في 12 تخصصًا وإيصال نتائجها بوضوح.

شكر خاص لأكاديمية سدايا ومدربي البرنامج على توجيههم وتجربة التعلم القيّمة.

| البند | التفاصيل |
|---|---|
| **المشروع** | مسار: الفرص الوظيفية للخريجين الجدد |
| **البرنامج** | Data Visualization & Storytelling |
| **الجهة التدريبية** | [SDAIA Academy](https://github.com/SDAIAAcademy) |
| **GitHub** | [@SDAIAAcademy](https://github.com/SDAIAAcademy) |

</div>
