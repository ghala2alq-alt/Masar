# Masar · مسار — Code Reference · مرجع الأكواد

**Project:** Masar: Job Opportunities for Fresh Graduates · مسار: الفرص الوظيفية للخريجين الجدد
**Source:** the project's analysis notebook (`notebook.ipynb`), which opens in Google Colab

يحتوي هذا الملف على كل كود Python معتمد ومستخدم فعليًا في التحليل النهائي وفي **لوحة مسار التجريبية**. نُسخت الأكواد حرفيًا من الدفتر دون اختصار أو تعديل، ورُتبت بترتيب تشغيلها.

> **Data note · ملاحظة عن البيانات:** البيانات اصطناعية لأغراض تعليمية ولا تمثل إحصاءات فعلية لسوق العمل السعودي.

## How to run · طريقة التشغيل

شغّل الأكواد بالترتيب في Google Colab. الكود 1 يستورد `pandas` و`matplotlib` وينشئ الجدول `df`، والكود 3 يستورد `seaborn`، والكود 10 ينشئ الجدول `jd` الذي يستخدمه الكود 11. الكود 3 يستورد `plotly.express` دون أن يستخدمه، والمكتبة مثبتة مسبقًا في Colab؛ إذا شغّلته خارج Colab فثبّتها أو ستتوقف الخلية عند سطر الاستيراد.

| # | Code · الكود | Notebook cell · خلية الدفتر | Charts · الرسوم |
|---|---|---|---|
| 1 | Create the Dataset · إنشاء مجموعة البيانات | 3 | — |
| 2 | Analysis Questions and Plan · أسئلة التحليل وخطته | 4 | — |
| 3 | Statistical Summary and Opportunities–Salary Relationship · الملخص الإحصائي وعلاقة الفرص بالراتب | 5 | ✓ |
| 4 | Job Opportunities by Specialization · الفرص الوظيفية حسب التخصص | 6 | ✓ |
| 5 | Opportunities vs Salary · الفرص الوظيفية مقابل الراتب | 7 | ✓ |
| 6 | Correlation Heatmap · خريطة الارتباط | 8 | ✓ |
| 7 | Job Opportunities Distribution · توزيع الفرص الوظيفية | 12 | ✓ |
| 8 | Opportunities and Graduates Share + Box Plot · نسب الفرص والخريجين ومخطط الصندوق | 13 | ✓ |
| 9 | Salary by Job with Mean and Median · الراتب حسب الوظيفة مع المتوسط والوسيط | 14 | ✓ |
| 10 | Join Opportunities and Graduates Tables · دمج جدولي الفرص والخريجين | 15 | — |
| 11 | Correlation Comparison · مقارنة الارتباط | 17 | ✓ |
| 12 | Job Opportunities and Graduates (Lollipop) · الفرص الوظيفية والخريجون (مخطط المصاصة) | 20 | ✓ |


---

## 1. Create the Dataset · إنشاء مجموعة البيانات

**Notebook cell · خلية الدفتر:** 3

### Purpose · الهدف
إنشاء جدول البيانات الأساسي للمشروع: 12 تخصصًا تقنيًا مع عدد الفرص الوظيفية والخريجين والراتب وعدد المهارات المطلوبة. هذا الجدول (`df`) هو المصدر الوحيد لكل التحليلات والرسوم وللوحة مسار التجريبية.

### Original Python Code · الكود الأصلي
```python
import pandas as pd
import matplotlib.pyplot as plt

data = {
    "job_title": [
        "Data Analyst", "Programmer", "Cybersecurity",
        "AI", "Cloud", "Data Scientist",
        "Software Developer", "Business Analyst",
        "DevOps Engineer", "Network Engineer",
        "Database Administrator", "IT Support Specialist"
    ],
    "opportunities": [120, 150, 90, 70, 100, 110, 140, 95, 85, 75, 65, 130],
    "graduates": [80, 100, 50, 30, 60, 55, 90, 70, 45, 50, 40, 100],
    "salary": [7000, 8500, 7500, 9000, 8000, 9500, 8200, 7800, 8800, 7200, 7600, 6000],
    "skills": [4, 5, 4, 6, 5, 6, 5, 4, 5, 4, 5, 3]
}

df = pd.DataFrame(data)

display(df)
```

### Code Explanation · شرح الكود
- يستورد `pandas` باسم `pd` و`matplotlib.pyplot` باسم `plt`.
- يعرّف قاموسًا `data` فيه خمسة مفاتيح، كل مفتاح عمود وكل قائمة فيها 12 قيمة بالترتيب نفسه.
- `pd.DataFrame(data)` يحوّل القاموس إلى جدول اسمه `df` من 12 صفًا و5 أعمدة.
- `display(df)` يعرض الجدول في Colab.

### Libraries and Functions · المكتبات والدوال
`pandas` (`pd.DataFrame`)، `matplotlib.pyplot` (مستورد هنا ويُستخدم في الخلايا التالية)، `display` من بيئة Colab/IPython.

### Output · المخرجات
جدول من 12 صفًا و5 أعمدة: `job_title`، `opportunities`، `graduates`، `salary`، `skills` (ناتج فعلي محفوظ في الدفتر).

### Analysis / Interpretation · التحليل والتفسير
البيانات اصطناعية لأغراض تعليمية. مجموع الفرص 1,230 ومجموع الخريجين 770، وفي كل تخصص عدد الفرص أكبر من عدد الخريجين.

---

## 2. Analysis Questions and Plan · أسئلة التحليل وخطته

**Notebook cell · خلية الدفتر:** 4

### Purpose · الهدف
توثيق أسئلة التحليل الخمسة، والمتغيرات التي يجيب عنها كل سؤال، ونوع المقارنة، في جدول واحد قبل بدء التحليل.

### Original Python Code · الكود الأصلي
```python
questions = {
    "Question": [
        "Which job has more opportunities?",
        "Which job has more graduates?",
        "Which job has the highest salary?",
        "Which job requires more skills?",
        "Is there a relationship between opportunities and salary?"
    ],
    "Variables": [
        "job_title, opportunities",
        "job_title, graduates",
        "job_title, salary",
        "job_title, skills",
        "opportunities, salary"
    ],
    "Comparison": [
        "Compare job opportunities",
        "Compare graduate numbers",
        "Compare salaries",
        "Compare required skills",
        "Analyze opportunities and salary"
    ]
}

plan = pd.DataFrame(questions)

display(plan)
```

### Code Explanation · شرح الكود
- قاموس `questions` فيه ثلاث قوائم: السؤال، والمتغيرات، والمقارنة.
- `pd.DataFrame(questions)` يحوّله إلى جدول `plan`، ثم يُعرض بـ`display`.

### Libraries and Functions · المكتبات والدوال
`pandas` (`pd.DataFrame`)، `display`.

### Output · المخرجات
جدول من 5 صفوف و3 أعمدة: Question، Variables، Comparison (ناتج فعلي).

### Analysis / Interpretation · التحليل والتفسير
الخطة تربط كل سؤال بالأعمدة التي يحتاجها، وتجيب عنها الخلايا التالية: الفرص (الخلية 6)، والخريجون (13)، والراتب (14)، والمهارات (5)، والعلاقة بين الفرص والراتب (5، 7، 8، 17).

---

## 3. Statistical Summary and Opportunities–Salary Relationship · الملخص الإحصائي وعلاقة الفرص بالراتب

**Notebook cell · خلية الدفتر:** 5

### Purpose · الهدف
طباعة المتوسط وأعلى قيمة والتخصص صاحب أعلى قيمة لكل مقياس من المقاييس الأربعة، وحساب الارتباط بين الفرص والراتب ورسمه بخط انحدار.

### Original Python Code · الكود الأصلي
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px

metrics = ["opportunities", "graduates", "salary", "skills"]

# Visual style
colors = {
    "primary": "#3D7C78",
    "blue": "#52658F",
    "coral": "#D96C5F",
    "mustard": "#E3B65B",
    "pink": "#D98CB3",
    "slate": "#718096",
    "background": "#F7F8FA",
    "text": "#263238"
}

print("=" * 55)
print("JOB OPPORTUNITIES - STATISTICAL SUMMARY")
print("=" * 55)

for metric in metrics:
    average = df[metric].mean()
    highest = df[metric].max()
    job_name = df.loc[df[metric].idxmax(), "job_title"]

    print(f"\nMetric: {metric.replace('_', ' ').title()}")
    print(f"Average: {average:,.2f}")
    print(f"Highest: {highest:,.2f}")
    print(f"Job: {job_name}")
    print("-" * 40)

correlation = df["opportunities"].corr(df["salary"])

print("\n" + "=" * 55)
print(f"Correlation: {correlation:.2f}")
print("=" * 55)

# Visualize correlation
plt.figure(figsize=(8, 5))
sns.regplot(
    data=df,
    x="opportunities",
    y="salary",
    color=colors["primary"],
    scatter_kws={"color": colors["pink"], "s": 110, "alpha": 0.85},
    line_kws={"color": colors["coral"], "linewidth": 2}
)

plt.title("Relationship Between Opportunities and Salary",
          fontsize=15, fontweight="bold", color=colors["text"], pad=15)
plt.xlabel("Job Opportunities", fontsize=12)
plt.ylabel("Salary (SAR)", fontsize=12)
plt.grid(alpha=0.2)
plt.gca().set_facecolor(colors["background"])
plt.tight_layout()
plt.show()
```

### Code Explanation · شرح الكود
- `metrics` قائمة بالمقاييس الأربعة، و`colors` قاموس لألوان المشروع.
- الحلقة `for metric in metrics` تحسب `mean()` و`max()`، ثم `idxmax()` لمعرفة صف أعلى قيمة، و`df.loc[...]` لجلب اسم التخصص.
- `df['opportunities'].corr(df['salary'])` يحسب معامل ارتباط بيرسون.
- `sns.regplot` يرسم النقاط وخط الانحدار الخطي مع نطاق الثقة.
- ملاحظة: `plotly.express` مستورد في هذه الخلية لكنه لا يُستخدم فيها ولا في أي خلية معتمدة.

### Libraries and Functions · المكتبات والدوال
`pandas` (`mean`، `max`، `idxmax`، `loc`، `corr`)، `matplotlib.pyplot` (`figure`، `title`، `xlabel`، `ylabel`، `grid`، `gca().set_facecolor`، `tight_layout`، `show`)، `seaborn` (`regplot`)، `plotly.express` (مستورد فقط).

### Output · المخرجات
ناتج نصي فعلي: Opportunities متوسط 102.50، أعلى 150.00، Programmer؛ Graduates متوسط 64.17، أعلى 100.00، Programmer؛ Salary متوسط 7,925.00، أعلى 9,500.00، Data Scientist؛ Skills متوسط 4.67، أعلى 6.00، AI؛ Correlation: ‎-0.11. ثم رسم واحد.

**Chart · الرسم**

| | |
|---|---|
| English name | Relationship Between Opportunities and Salary |
| الاسم العربي | العلاقة بين الفرص الوظيفية والراتب |
| نوع الرسم | مخطط انتشار مع خط انحدار (Regression Plot) |
| الهدف | معرفة هل ترتفع الرواتب في التخصصات الأكثر فرصًا. |
| قراءة المحاور | المحور الأفقي: عدد الفرص الوظيفية. المحور الرأسي: الراتب بالريال. كل نقطة تخصص واحد، والخط المرجاني اتجاه العلاقة الخطية. |
| الاستنتاجات المدعومة | خط الانحدار شبه أفقي ومائل قليلًا إلى الأسفل، ومعامل الارتباط ‎-0.11، أي علاقة سالبة ضعيفة جدًا. كثرة الفرص لا تعني راتبًا أعلى في هذه البيانات. |

### Analysis / Interpretation · التحليل والتفسير
أعلى الفرص والخريجين في Programmer، وأعلى راتب في Data Scientist، وأكثر المهارات في AI. ومع 12 نقطة فقط يُقرأ الارتباط وصفيًا، لا سببيًا.

---

## 4. Job Opportunities by Specialization · الفرص الوظيفية حسب التخصص

**Notebook cell · خلية الدفتر:** 6

### Purpose · الهدف
مقارنة عدد الفرص الوظيفية بين التخصصات الـ12 في رسم أعمدة أفقي مرتب.

### Original Python Code · الكود الأصلي
```python
metric = "opportunities"

df_sorted = df.sort_values(by=metric)

plt.figure(figsize=(10, 6))

bars = plt.barh(
    df_sorted["job_title"],
    df_sorted[metric],
    color="#3D7C78",
    edgecolor="white",
    height=0.7
)

plt.title("Job Opportunities by Specialization",
          fontsize=16, fontweight="bold", color="#263238", pad=15)

plt.xlabel("Number of Opportunities", fontsize=12, color="#52658F")
plt.ylabel("Job Title", fontsize=12, color="#52658F")

plt.xticks(fontsize=10)
plt.yticks(fontsize=10)

plt.grid(axis="x", linestyle="--", alpha=0.25)
plt.gca().set_axisbelow(True)

# Display values on the bars
for bar in bars:
    value = bar.get_width()
    plt.text(
        value + 2,
        bar.get_y() + bar.get_height() / 2,
        str(int(value)),
        va="center",
        fontsize=10,
        color="#263238"
    )

plt.xlim(0, df_sorted[metric].max() + 25)

plt.tight_layout()
plt.show()
```

### Code Explanation · شرح الكود
- `df.sort_values(by=metric)` يرتب التخصصات تصاعديًا حسب الفرص، فيظهر الأعلى في أعلى الرسم.
- `plt.barh` يرسم أعمدة أفقية باللون التركوازي.
- الحلقة على `bars` تكتب قيمة كل عمود بجانبه بـ`plt.text`.
- `plt.xlim` يترك مساحة لأرقام القيم.

### Libraries and Functions · المكتبات والدوال
`pandas` (`sort_values`، `max`)، `matplotlib.pyplot` (`barh`، `text`، `title`، `xlabel`، `ylabel`، `xticks`، `yticks`، `grid`، `xlim`، `gca().set_axisbelow`).

### Output · المخرجات
رسم أعمدة أفقي فيه 12 عمودًا مع القيم (ناتج متوقع: رسم بلا نص مطبوع).

**Chart · الرسم**

| | |
|---|---|
| English name | Job Opportunities by Specialization |
| الاسم العربي | الفرص الوظيفية حسب التخصص |
| نوع الرسم | مخطط أعمدة أفقي (Horizontal Bar Chart) |
| الهدف | الإجابة عن سؤال: أي التخصصات فيها فرص أكثر؟ |
| قراءة المحاور | المحور الأفقي: عدد الفرص. المحور الرأسي: اسم التخصص. العمود الأطول يعني فرصًا أكثر. |
| الاستنتاجات المدعومة | أكثر التخصصات فرصًا: Programmer (150)، ثم Software Developer (140)، ثم IT Support Specialist (130). وأقلها Database Administrator (65). |

### Analysis / Interpretation · التحليل والتفسير
الفرق بين أعلى تخصص وأدناه 85 فرصة. وخمسة من 12 تخصصًا فقط فوق المتوسط (102.5).

---

## 5. Opportunities vs Salary · الفرص الوظيفية مقابل الراتب

**Notebook cell · خلية الدفتر:** 7

### Purpose · الهدف
عرض موقع كل تخصص بحسب عدد فرصه وراتبه، مع اسم التخصص بجانب نقطته.

### Original Python Code · الكود الأصلي
```python
import matplotlib.pyplot as plt

plt.figure(figsize=(9, 6))

plt.scatter(
    df["opportunities"],
    df["salary"],
    color="#D98CB3",
    s=110,
    alpha=0.8,
    edgecolor="#52658F",
    linewidth=1.2
)

plt.title(
    "Opportunities vs Salary",
    fontsize=16,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.xlabel("Number of Opportunities", fontsize=12, color="#3D7C78")
plt.ylabel("Salary (SAR)", fontsize=12, color="#52658F")

plt.xticks(fontsize=10)
plt.yticks(fontsize=10)

plt.grid(True, linestyle="--", alpha=0.25)

for i in range(len(df)):
    plt.annotate(
        df["job_title"][i],
        (df["opportunities"][i], df["salary"][i]),
        xytext=(6, 6),
        textcoords="offset points",
        fontsize=8,
        color="#263238"
    )

plt.tight_layout()
plt.show()
```

### Code Explanation · شرح الكود
- `plt.scatter` يرسم نقطة لكل تخصص (الفرص على X والراتب على Y).
- الحلقة `for i in range(len(df))` تضيف اسم التخصص بـ`plt.annotate` مزاحًا قليلًا عن النقطة.

### Libraries and Functions · المكتبات والدوال
`matplotlib.pyplot` (`scatter`، `annotate`، `title`، `xlabel`، `ylabel`، `grid`).

### Output · المخرجات
مخطط انتشار فيه 12 نقطة مسماة (ناتج متوقع: رسم).

**Chart · الرسم**

| | |
|---|---|
| English name | Opportunities vs Salary |
| الاسم العربي | الفرص الوظيفية مقابل الراتب |
| نوع الرسم | مخطط انتشار (Scatter Plot) |
| الهدف | تحديد التخصصات التي تجمع فرصًا كثيرة وراتبًا مرتفعًا، أو العكس. |
| قراءة المحاور | المحور الأفقي: عدد الفرص. المحور الرأسي: الراتب بالريال. النقاط في الأعلى يمين تجمع فرصًا كثيرة وراتبًا مرتفعًا. |
| الاستنتاجات المدعومة | لا يوجد تخصص يجمع أعلى الفرص وأعلى الراتب معًا: Data Scientist أعلى راتبًا (9,500) بـ110 فرص، وIT Support Specialist لديه 130 فرصة لكنه الأقل راتبًا (6,000). |

### Analysis / Interpretation · التحليل والتفسير
يكمل هذا الرسم الخلية 5: هناك يظهر اتجاه العلاقة، وهنا تظهر أسماء التخصصات. وفي اللوحة دُمج الاثنان في رسم واحد فيه الأسماء وخط الانحدار.

---

## 6. Correlation Heatmap · خريطة الارتباط

**Notebook cell · خلية الدفتر:** 8

### Purpose · الهدف
حساب مصفوفة الارتباط بين المتغيرات الرقمية الأربعة وعرضها كخريطة حرارية.

### Original Python Code · الكود الأصلي
```python
metrics = ["opportunities", "graduates", "salary", "skills"]

correlation_matrix = df[metrics].corr()

plt.figure(figsize=(9, 6))

sns.heatmap(
    correlation_matrix,
    annot=True,
    cmap="coolwarm",
    fmt=".2f",
    linewidths=1,
    linecolor="white",
    vmin=-1,
    vmax=1,
    square=True,
    annot_kws={"size": 11}
)

plt.title(
    "Correlation Heatmap",
    fontsize=16,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.xticks(rotation=30, ha="right", fontsize=10)
plt.yticks(rotation=0, fontsize=10)

plt.tight_layout()
plt.show()
```

### Code Explanation · شرح الكود
- `df[metrics].corr()` يحسب معاملات بيرسون لكل زوج من المتغيرات.
- `sns.heatmap` يلون الخلايا من ‎-1 إلى 1 ويكتب القيمة بمنزلتين عشريتين (`annot=True`، `fmt='.2f'`).

### Libraries and Functions · المكتبات والدوال
`pandas` (`corr`)، `seaborn` (`heatmap`)، `matplotlib.pyplot` (`title`، `xticks`، `yticks`).

### Output · المخرجات
خريطة 4×4 (ناتج متوقع: رسم). القيم: الفرص–الخريجون 0.93، الفرص–الراتب ‎-0.11، الفرص–المهارات ‎-0.18، الخريجون–الراتب ‎-0.40، الخريجون–المهارات ‎-0.47، الراتب–المهارات 0.93.

**Chart · الرسم**

| | |
|---|---|
| English name | Correlation Heatmap |
| الاسم العربي | خريطة الارتباط |
| نوع الرسم | خريطة حرارية (Heatmap) |
| الهدف | رؤية قوة العلاقات واتجاهها بين جميع المتغيرات في نظرة واحدة. |
| قراءة المحاور | الصفوف والأعمدة هي المتغيرات الأربعة، وكل خلية فيها معامل الارتباط بين متغيرين. في الدفتر اللون الأحمر موجب والأزرق سالب (coolwarm)، وفي اللوحة التركوازي موجب والمرجاني سالب بألوان المشروع، والأرقام نفسها. |
| الاستنتاجات المدعومة | علاقتان قويتان موجبتان: الفرص مع الخريجين (0.93)، والراتب مع المهارات (0.93). والعلاقة بين الفرص والراتب ضعيفة (‎-0.11). |

### Analysis / Interpretation · التحليل والتفسير
التخصصات التي تتطلب مهارات أكثر تدفع رواتب أعلى في هذه البيانات. والارتباط لا يعني سببية، والعينة 12 تخصصًا فقط.

---

## 7. Job Opportunities Distribution · توزيع الفرص الوظيفية

**Notebook cell · خلية الدفتر:** 12

### Purpose · الهدف
معرفة كيف تتوزع أعداد الفرص على التخصصات باستخدام مدرج تكراري بفئات طولها 20.

### Original Python Code · الكود الأصلي
```python
import matplotlib.pyplot as plt

# Chart Name: Job Opportunities Distribution
# Chart Type: Histogram

opportunities = df["opportunities"]

bin_width = 20
chart_color = "#3D7C78"

plt.figure(figsize=(9, 5))

plt.hist(
    opportunities,
    bins=range(60, 181, bin_width),
    color=chart_color,
    edgecolor="white",
    linewidth=1.5,
    alpha=0.9
)

plt.xlabel(
    "Number of Opportunities",
    fontsize=11,
    color="#52658F"
)

plt.ylabel(
    "Number of Jobs",
    fontsize=11,
    color="#52658F"
)

plt.title(
    "Job Opportunities Distribution",
    fontsize=16,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.xticks(range(60, 181, 20))
plt.grid(axis="y", linestyle="--", alpha=0.25)
plt.gca().set_axisbelow(True)

# Add frequency labels above the bars
counts, bins, patches = plt.hist(
    opportunities,
    bins=range(60, 181, bin_width),
    alpha=0
)

for count, patch in zip(counts, patches):
    if count > 0:
        plt.text(
            patch.get_x() + patch.get_width() / 2,
            count + 0.05,
            int(count),
            ha="center",
            fontsize=10,
            color="#263238",
            fontweight="bold"
        )

plt.figtext(
    0.5, 0.01,
    "Chart: Histogram",
    ha="center",
    fontsize=9,
    color="#718096",
    alpha=0.8
)

plt.tight_layout(rect=[0, 0.04, 1, 1])
plt.show()
```

### Code Explanation · شرح الكود
- `bins=range(60, 181, bin_width)` ينشئ الفئات 60–80، 80–100، … 160–180.
- `plt.hist` يرسم المدرج، ثم يُستدعى مرة ثانية بشفافية `alpha=0` لاستخراج `counts` و`patches` فقط.
- الحلقة تكتب العدد فوق كل عمود غير فارغ.

### Libraries and Functions · المكتبات والدوال
`matplotlib.pyplot` (`hist`، `text`، `xticks`، `grid`، `figtext`، `tight_layout`).

### Output · المخرجات
مدرج تكراري بالأعداد 3، 3، 2، 2، 2، 0 للفئات من 60 إلى 180 (ناتج متوقع: رسم).

**Chart · الرسم**

| | |
|---|---|
| English name | Job Opportunities Distribution |
| الاسم العربي | توزيع الفرص الوظيفية |
| نوع الرسم | مدرج تكراري (Histogram) |
| الهدف | فهم شكل توزيع الفرص: هل تتركز في نطاق معين؟ |
| قراءة المحاور | المحور الأفقي: فئات عدد الفرص. المحور الرأسي: عدد التخصصات في كل فئة. |
| الاستنتاجات المدعومة | 6 من 12 تخصصًا لديها بين 60 و100 فرصة، والبقية موزعة بالتساوي تقريبًا حتى 160، ولا يوجد تخصص فوق 160. |

### Analysis / Interpretation · التحليل والتفسير
التوزيع مائل قليلًا نحو القيم المنخفضة، لذلك الوسيط (97.5) أقل من المتوسط (102.5).

---

## 8. Opportunities and Graduates Share + Box Plot · نسب الفرص والخريجين ومخطط الصندوق

**Notebook cell · خلية الدفتر:** 13

### Purpose · الهدف
مقارنة نصيب كل تخصص من إجمالي الفرص ومن إجمالي الخريجين، ثم مقارنة انتشار القيم بين المقياسين بمخطط الصندوق، وحساب الوسيط.

### Original Python Code · الكود الأصلي
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Prepare Data
# Using all 12 job titles from the original dataset
data = df.set_index("job_title")[["opportunities", "graduates"]]

# Calculate percentage share for each metric
shares = data.div(data.sum(axis=0)) * 100

# ==========================================
# Chart 1: Grouped Bar Chart
# ==========================================

ax = shares.plot(
    kind="bar",
    figsize=(13, 6),
    color=["#3D7C78", "#D98CB3"],
    edgecolor="white",
    width=0.75
)

# Add percentage labels above bars
for container in ax.containers:
    ax.bar_label(
        container,
        fmt="%.1f%%",
        padding=3,
        fontsize=8,
        color="#263238"
    )

plt.xlabel("Job Title", fontsize=11, color="#52658F")
plt.ylabel("Percentage (%)", fontsize=11, color="#52658F")

plt.title(
    "Opportunities and Graduates Share by Job",
    fontsize=15,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.xticks(rotation=35, ha="right")
plt.grid(axis="y", linestyle="--", alpha=0.25)
plt.gca().set_axisbelow(True)

plt.legend(
    ["Opportunities", "Graduates"],
    frameon=False
)

plt.figtext(
    0.5, 0.01,
    "Chart 1: Grouped Bar Chart",
    ha="center",
    fontsize=9,
    color="#718096",
    alpha=0.8
)

plt.tight_layout(rect=[0, 0.07, 1, 1])
plt.show()


# ==========================================
# Chart 2: Box Plot
# ==========================================

plt.figure(figsize=(8, 5))

ax = sns.boxplot(
    data=data,
    palette=["#3D7C78", "#D98CB3"],
    width=0.5,
    linewidth=1.5,
    flierprops=dict(
        marker="o",
        markerfacecolor="#E3B65B",
        markeredgecolor="#52658F",
        markersize=7
    )
)

plt.xlabel("Metric", fontsize=11, color="#52658F")
plt.ylabel("Count", fontsize=11, color="#52658F")

plt.title(
    "Opportunities vs Graduates",
    fontsize=15,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.grid(axis="y", linestyle="--", alpha=0.25)
plt.gca().set_axisbelow(True)

plt.figtext(
    0.5, 0.01,
    "Chart 2: Box Plot",
    ha="center",
    fontsize=9,
    color="#718096",
    alpha=0.8
)

plt.tight_layout(rect=[0, 0.07, 1, 1])
plt.show()


# ==========================================
# Median Calculation
# ==========================================

print("Median:")
print(data.median())
```

### Code Explanation · شرح الكود
- `df.set_index('job_title')[['opportunities','graduates']]` يجهز جدولًا من عمودين.
- `data.div(data.sum(axis=0)) * 100` يقسم كل قيمة على مجموع عمودها فيعطي النسبة المئوية.
- `shares.plot(kind='bar')` يرسم أعمدة مجمعة، و`ax.bar_label` يكتب النسب.
- `sns.boxplot(data=data)` يرسم صندوقًا لكل مقياس: الربيع الأول والوسيط والربيع الثالث والشعيرات.
- `data.median()` يطبع الوسيط.

### Libraries and Functions · المكتبات والدوال
`pandas` (`set_index`، `div`، `sum`، `plot`، `median`)، `matplotlib.pyplot` (`bar_label`، `legend`، `figtext`)، `seaborn` (`boxplot`).

### Output · المخرجات
رسمان، ثم ناتج نصي فعلي: Median — opportunities 97.5، graduates 57.5.

**Chart · الرسم**

| | |
|---|---|
| English name | Opportunities and Graduates Share by Job · Opportunities vs Graduates (Box Plot) |
| الاسم العربي | نسبة الفرص والخريجين لكل تخصص · الفرص الوظيفية مقابل الخريجين (مخطط الصندوق) |
| نوع الرسم | أعمدة مجمعة (Grouped Bar Chart) + مخطط الصندوق (Box Plot) |
| الهدف | الأول يقارن نسبة كل تخصص من الفرص بنسبته من الخريجين، والثاني يقارن انتشار القيم بين المقياسين. |
| قراءة المحاور | الأعمدة المجمعة: التخصص على أحد المحورين والنسبة المئوية على الآخر، والتركوازي للفرص والوردي للخريجين. مخطط الصندوق: المقياس على X والعدد على Y، والصندوق من الربيع الأول إلى الثالث، والخط داخله الوسيط. |
| الاستنتاجات المدعومة | Programmer لديه 12.2% من الفرص و13.0% من الخريجين، وIT Support Specialist لديه 10.6% من الفرص و13.0% من الخريجين، أي أن نسبته من الخريجين أعلى من نسبته من الفرص. وAI لديه 5.7% من الفرص مقابل 3.9% من الخريجين. وفي مخطط الصندوق قيم الفرص أعلى وأوسع انتشارًا (الربيعان 82.5–122.5) من الخريجين (48.75–82.5)، ولا توجد قيم شاذة. |

### Analysis / Interpretation · التحليل والتفسير
المقارنة بالنسب تزيل أثر اختلاف المجموعين (1,230 فرصة مقابل 770 خريجًا).

---

## 9. Salary by Job with Mean and Median · الراتب حسب الوظيفة مع المتوسط والوسيط

**Notebook cell · خلية الدفتر:** 14

### Purpose · الهدف
عرض راتب كل تخصص مع خطين مرجعيين للمتوسط والوسيط، وحساب الانحراف المعياري.

### Original Python Code · الكود الأصلي
```python
import pandas as pd
import matplotlib.pyplot as plt

# Chart Name: Salary by Job with Mean and Median
# Chart Type: Bar Chart with Reference Lines

salary = df["salary"]
jobs = df["job_title"]

# Calculate Statistics
mean_salary = salary.mean()
median_salary = salary.median()
std_salary = salary.std()

print("Mean:", round(mean_salary, 2))
print("Median:", median_salary)
print("STD:", round(std_salary, 2))

# Create Bar Chart
plt.figure(figsize=(12, 6))

bars = plt.bar(
    jobs,
    salary,
    color="#3D7C78",
    edgecolor="white",
    width=0.7
)

# Add Salary Labels
for bar in bars:
    plt.text(
        bar.get_x() + bar.get_width() / 2,
        bar.get_height() + 100,
        f'{bar.get_height():,.0f}',
        ha="center",
        fontsize=9,
        color="#263238"
    )

# Add Mean Line
plt.axhline(
    mean_salary,
    color="#D96C5F",
    linestyle="--",
    linewidth=2,
    label=f"Mean: {mean_salary:,.0f}"
)

# Add Median Line
plt.axhline(
    median_salary,
    color="#D98CB3",
    linestyle="-.",
    linewidth=2,
    label=f"Median: {median_salary:,.0f}"
)

plt.xlabel("Job Title", fontsize=11)
plt.ylabel("Salary (SAR)", fontsize=11)

plt.title(
    "Average Salary by Job",
    fontsize=15,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.xticks(rotation=35, ha="right")
plt.grid(axis="y", linestyle="--", alpha=0.25)
plt.gca().set_axisbelow(True)

plt.legend(frameon=False)

plt.figtext(
    0.5, 0.01,
    "Chart: Salary by Job with Mean and Median",
    ha="center",
    fontsize=9,
    color="#718096",
    alpha=0.8
)

plt.tight_layout(rect=[0, 0.07, 1, 1])
plt.show()
```

### Code Explanation · شرح الكود
- `salary.mean()` و`median()` و`std()` تحسب الإحصاءات الثلاثة وتطبعها.
- `plt.bar` يرسم عمودًا لكل تخصص، وتُكتب القيمة فوقه.
- `plt.axhline` يرسم خط المتوسط (مرجاني متقطع) وخط الوسيط (وردي نقطة-شرطة).

### Libraries and Functions · المكتبات والدوال
`pandas` (`mean`، `median`، `std`)، `matplotlib.pyplot` (`bar`، `text`، `axhline`، `legend`، `figtext`).

### Output · المخرجات
ناتج نصي فعلي: Mean: 7925.0، Median: 7900.0، STD: 963.07، ثم رسم.

**Chart · الرسم**

| | |
|---|---|
| English name | Average Salary by Job |
| الاسم العربي | متوسط الراتب حسب الوظيفة |
| نوع الرسم | مخطط أعمدة مع خطوط مرجعية (Bar Chart with Reference Lines) |
| الهدف | الإجابة عن سؤال: أي التخصصات أعلى راتبًا؟ ومقارنة كل تخصص بالمتوسط والوسيط. |
| قراءة المحاور | في الدفتر التخصص على X والراتب على Y. وفي اللوحة الأعمدة أفقية ليسهل قراءة الأسماء، بالقيم والخطوط نفسها. |
| الاستنتاجات المدعومة | Data Scientist أعلى راتبًا (9,500)، ثم AI (9,000)، ثم DevOps Engineer (8,800). وIT Support Specialist الأقل (6,000). والمتوسط (7,925) قريب من الوسيط (7,900). |

### Analysis / Interpretation · التحليل والتفسير
تقارب المتوسط والوسيط يعني أن الرواتب متوازنة بلا قيم متطرفة تسحب المتوسط. والانحراف المعياري نحو 963 ريالًا.

---

## 10. Join Opportunities and Graduates Tables · دمج جدولي الفرص والخريجين

**Notebook cell · خلية الدفتر:** 15

### Purpose · الهدف
التحقق من صحة دمج جدولين منفصلين (الفرص والخريجون) على عمود `job_title` دون فقد صفوف أو قيم.

### Original Python Code · الكود الأصلي
```python
import pandas as pd
import numpy as np

# Create Job Opportunities Table
jobs = pd.DataFrame({
    "job_title": [
        "Data Analyst",
        "Programmer",
        "Cybersecurity",
        "AI",
        "Cloud",
        "Data Scientist",
        "Software Developer",
        "Business Analyst",
        "DevOps Engineer",
        "Network Engineer",
        "Database Administrator",
        "IT Support Specialist"
    ],
    "opportunities": [
        120, 150, 90, 70, 100, 110,
        140, 95, 85, 75, 65, 130
    ]
})

# Create Graduates Table
graduates_data = pd.DataFrame({
    "job_title": [
        "Data Analyst",
        "Programmer",
        "Cybersecurity",
        "AI",
        "Cloud",
        "Data Scientist",
        "Software Developer",
        "Business Analyst",
        "DevOps Engineer",
        "Network Engineer",
        "Database Administrator",
        "IT Support Specialist"
    ],
    "graduates": [
        80, 100, 50, 30, 60, 55,
        90, 70, 45, 50, 40, 100
    ]
})

# Join Data
jd = jobs.merge(
    graduates_data,
    on="job_title",
    how="left"
)

# Results
print("Before Join:", len(jobs))
print("After Join:", len(jd))
print("Missing Graduates:", jd["graduates"].isna().sum())

# Display Joined Data
display(
    jd.style
    .format({
        "opportunities": "{:,.0f}",
        "graduates": "{:,.0f}"
    })
    .set_caption("Job Opportunities and Graduates")
    .background_gradient(subset=["opportunities"], cmap="GnBu")
    .background_gradient(subset=["graduates"], cmap="PuRd")
    .set_properties(**{
        "text-align": "center",
        "padding": "10px"
    })
)
```

### Code Explanation · شرح الكود
- ينشئ جدول `jobs` (التخصص والفرص) وجدول `graduates_data` (التخصص والخريجون) بالقيم نفسها الموجودة في `df`.
- `jobs.merge(graduates_data, on='job_title', how='left')` يدمجهما في `jd`.
- يطبع عدد الصفوف قبل الدمج وبعده، وعدد القيم المفقودة بـ`isna().sum()`.
- يعرض الجدول المدمج بتنسيق `Styler`: تنسيق الأرقام وتدرج لوني لكل عمود.
- ملاحظة: `numpy` مستورد في هذه الخلية لكنه لا يُستخدم.

### Libraries and Functions · المكتبات والدوال
`pandas` (`DataFrame`، `merge`، `isna`، `sum`، `style.format`، `background_gradient`، `set_properties`، `set_caption`)، `numpy` (مستورد فقط).

### Output · المخرجات
ناتج نصي فعلي: Before Join: 12، After Join: 12، Missing Graduates: 0، ثم جدول منسق.

### Analysis / Interpretation · التحليل والتفسير
الدمج سليم: لم يُفقد أي صف ولا توجد قيم مفقودة. ويُستخدم الجدول `jd` في الخلية 17.

---

## 11. Correlation Comparison · مقارنة الارتباط

**Notebook cell · خلية الدفتر:** 17

### Purpose · الهدف
مقارنة قوة ارتباط الفرص بالخريجين بقوة ارتباطها بالراتب في رسم واحد.

### Original Python Code · الكود الأصلي
```python
import pandas as pd
import matplotlib.pyplot as plt

# Chart Name: Correlation Comparison
# Chart Type: Bar Chart

# Match Salary Data with Job Titles
salary_data = df[["job_title", "salary"]]

jd_corr = jd.merge(
    salary_data,
    on="job_title",
    how="left",
    validate="one_to_one"
)

# Calculate Correlations
job_corr = jd_corr["opportunities"].corr(
    jd_corr["graduates"]
)

salary_corr = jd_corr["opportunities"].corr(
    jd_corr["salary"]
)

# Display Results
print("Opportunities & Graduates:", round(job_corr, 2))
print("Opportunities & Salary:", round(salary_corr, 2))

# Prepare Chart Data
labels = [
    "Opportunities & Graduates",
    "Opportunities & Salary"
]

values = [job_corr, salary_corr]

# Create Chart
plt.figure(figsize=(10, 6))

bars = plt.bar(
    labels,
    values,
    color=["#3D7C78", "#D98CB3"],
    width=0.55,
    edgecolor="white"
)

# Add Value Labels
plt.bar_label(
    bars,
    fmt="%.2f",
    padding=5,
    fontsize=11,
    color="#263238"
)

# Reference Line
plt.axhline(
    0,
    color="#718096",
    linewidth=1
)

# Chart Formatting
plt.ylim(-1, 1.1)

plt.title(
    "Correlation Comparison",
    fontsize=15,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.ylabel("Correlation", fontsize=11)
plt.xticks(rotation=12, ha="right")

plt.yticks(
    [-1, -0.5, 0, 0.5, 1]
)

plt.grid(
    axis="y",
    linestyle="--",
    alpha=0.25
)

plt.gca().set_axisbelow(True)

plt.figtext(
    0.5, 0.01,
    "Chart: Correlation Comparison",
    ha="center",
    fontsize=9,
    color="#718096",
    alpha=0.8
)

plt.tight_layout(rect=[0, 0.07, 1, 1])
plt.show()
```

### Code Explanation · شرح الكود
- يدمج `jd` مع عمودي التخصص والراتب من `df` بـ`merge(..., validate='one_to_one')` للتأكد من عدم تكرار أي تخصص.
- يحسب معاملين بـ`corr` ويطبعهما.
- `plt.bar` يرسم عمودين، و`plt.axhline(0)` خط الصفر، و`plt.ylim(-1, 1.1)` يثبت مدى المحور.

### Libraries and Functions · المكتبات والدوال
`pandas` (`merge` مع `validate`، `corr`)، `matplotlib.pyplot` (`bar`، `bar_label`، `axhline`، `ylim`، `yticks`، `figtext`).

### Output · المخرجات
ناتج نصي فعلي: Opportunities & Graduates: 0.93، Opportunities & Salary: ‎-0.11، ثم رسم.

**Chart · الرسم**

| | |
|---|---|
| English name | Correlation Comparison |
| الاسم العربي | مقارنة الارتباط |
| نوع الرسم | مخطط أعمدة (Bar Chart) |
| الهدف | إبراز الفرق بين علاقة قوية وعلاقة ضعيفة. |
| قراءة المحاور | المحور الأفقي: زوج المتغيرات. المحور الرأسي: معامل الارتباط من ‎-1 إلى 1. العمود فوق الصفر علاقة موجبة، وتحته علاقة سالبة. |
| الاستنتاجات المدعومة | الفرص ترتبط بقوة بعدد الخريجين (0.93)، ولا ترتبط تقريبًا بالراتب (‎-0.11). |

### Analysis / Interpretation · التحليل والتفسير
النتيجة تطابق خريطة الارتباط (الخلية 8) والملخص الإحصائي (الخلية 5).

---

## 12. Job Opportunities and Graduates (Lollipop) · الفرص الوظيفية والخريجون (مخطط المصاصة)

**Notebook cell · خلية الدفتر:** 20

### Purpose · الهدف
عرض الفرص والخريجين لكل تخصص في رسم واحد: طول الخط للفرص وحجم الفقاعة للخريجين.

### Original Python Code · الكود الأصلي
```python
import matplotlib.pyplot as plt
import pandas as pd

# Chart Name: Job Opportunities and Graduates
# Chart Type: Lollipop Scatter Plot with Bubble Sizes

# Prepare Data: All 12 Job Titles
data = df[["job_title", "opportunities", "graduates"]].copy()

data = data.rename(columns={
    "job_title": "job"
})

# Settings
chart_color = "#3D7C78"
size_factor = 10

# Chart
plt.figure(figsize=(12, 7))

# Horizontal Lines
plt.hlines(
    data["job"],
    0,
    data["opportunities"],
    color="#D9DEE5",
    linewidth=2
)

# Scatter Points
plt.scatter(
    data["opportunities"],
    data["job"],
    s=data["graduates"] / size_factor * 10,
    color=chart_color,
    edgecolors="#52658F",
    linewidths=1,
    alpha=0.7
)

# Add Labels
for job, opportunities, graduates in zip(
    data["job"], data["opportunities"], data["graduates"]
):
    plt.text(
        opportunities + 3,
        job,
        f"Opportunities: {opportunities} | Graduates: {graduates}",
        va="center",
        fontsize=8,
        color="#263238"
    )

plt.gca().invert_yaxis()
plt.xlim(0, data["opportunities"].max() + 150)

plt.xlabel(
    "Number of Opportunities",
    fontsize=11,
    color="#52658F"
)

plt.ylabel(
    "Job Titles",
    fontsize=11,
    color="#52658F"
)

plt.title(
    "Job Opportunities and Graduates",
    fontsize=15,
    fontweight="bold",
    color="#263238",
    pad=15
)

plt.grid(axis="x", linestyle="--", alpha=0.25)
plt.gca().set_axisbelow(True)

plt.figtext(
    0.5, 0.01,
    "Chart: Lollipop Scatter Plot with Bubble Sizes",
    ha="center",
    fontsize=9,
    color="#718096",
    alpha=0.8
)

plt.tight_layout(rect=[0, 0.06, 1, 1])
plt.show()
```

### Code Explanation · شرح الكود
- ينسخ الأعمدة الثلاثة ويعيد تسمية `job_title` إلى `job`.
- `plt.hlines` يرسم خطًا أفقيًا من صفر إلى عدد الفرص.
- `plt.scatter` يضع فقاعة في نهاية الخط حجمها `s=data['graduates'] / size_factor * 10`.
- تُكتب القيمتان بجانب كل فقاعة، و`invert_yaxis()` يعرض التخصصات بترتيب الجدول من الأعلى.

### Libraries and Functions · المكتبات والدوال
`pandas` (`copy`، `rename`)، `matplotlib.pyplot` (`hlines`، `scatter`، `text`، `gca().invert_yaxis`، `xlim`، `figtext`).

### Output · المخرجات
مخطط مصاصة فيه 12 خطًا وفقاعة مع القيم (ناتج متوقع: رسم).

**Chart · الرسم**

| | |
|---|---|
| English name | Job Opportunities and Graduates |
| الاسم العربي | الفرص الوظيفية والخريجون |
| نوع الرسم | مخطط مصاصة مع فقاعات (Lollipop Scatter Plot with Bubble Sizes) |
| الهدف | قراءة مقياسين معًا لكل تخصص دون عمودين منفصلين. |
| قراءة المحاور | المحور الأفقي: عدد الفرص. المحور الرأسي: التخصص. الفقاعة الأكبر تعني خريجين أكثر. في اللوحة تُرتب التخصصات من الأكثر فرصًا. |
| الاستنتاجات المدعومة | Programmer وIT Support Specialist لديهما أكبر الفقاعات (100 خريج لكل منهما). وAI لديه أصغر فقاعة (30) مع 70 فرصة. |

### Analysis / Interpretation · التحليل والتفسير
في كل التخصصات الخط أطول من عدد الخريجين، أي أن الفرص تزيد على الخريجين في البيانات كلها.

---

## Link to the dashboard · الربط مع اللوحة

لوحة مسار التجريبية Masar Demo Dashboard (`index.html`) تعرض نتائج هذه الأكواد بلغة JavaScript داخل الصفحة، بالبيانات نفسها، لأن الملف يعمل دون Python أو خادم. اللوحة العامة فيها:
- الفرص الوظيفية حسب التخصص (الكود 4)؛
- مقارنة الرواتب مع خط المتوسط 7,925 (من الكود 9)؛
- الفرص الوظيفية مقابل الراتب مع خط الاتجاه والارتباط ‎−0.11 (الكودان 3 و5)؛
- رسمان يعرضان أعمدة الجدول `df` مباشرة: «الخريجون مقابل الفرص الوظيفية» و«مقارنة المهارات المطلوبة».

أما المؤشرات (المجاميع والمتوسطات وأعلى قيمة) فهي نتائج الكود 3. والأسماء العربية للتخصصات مأخوذة من الدفتر. وأسماء المهارات في الحساب التجريبي قائمة مرجعية تعليمية أُعدت للنموذج، وليست من الدفتر ولا من البيانات.
