# Javad Khanfini | Enterprise BI, SSAS & Applied AI

**Senior BI Developer · SSAS Tabular Specialist & Instructor · Applied AI & Enterprise Application Developer**

متخصص توسعه و پشتیبانی مدل‌های تحلیلی سازمانی، مهندسی داده و توسعه سامانه‌های هوشمند، با سابقه فعالیت در صنعت پخش و FMCG. تمرکز این پورتفولیو بر **SSAS، DAX، SQL Server، SSIS و استفاده کنترل‌شده از هوش مصنوعی در محیط سازمانی** است.

> این مجموعه، ویترین حرفه‌ای و غیرمحرمانه پروژه‌هاست. کدهای سازمانی، داده واقعی، نسخه‌های پشتیبان، اطلاعات سرور، کلیدها و اطلاعات پرسنلی در این مخزن منتشر نشده‌اند. نمودارهای معماری، نمونه‌های توضیحی هستند و تضمین وضعیت لحظه‌ای سرورهای تولید نیستند.

## Professional highlights

| Domain | Selected experience |
|---|---|
| Semantic models | Enterprise SSAS Tabular models for sales, distribution, customer, finance and planning |
| Data engineering | SSIS staging, incremental loading and model processing workflows; 120 DTSX files in a reviewed archive |
| Enterprise reporting | Power BI Report Server; 21 PBIX files in the private dashboard archive |
| Applied AI | SSAS and SQL agents, retrieval-augmented generation, multi-provider LLM orchestration, evaluation and authorization-aware architecture |
| Application development | Django, PostgreSQL, SQL Server integration, workflow, scoped access, audit and deployment preparation |

## Architecture overview

```mermaid
flowchart LR
    A["Operational data"] --> B["SQL Server / SSIS ETL"]
    B --> C["Data warehouse"]
    C --> D["SSAS Tabular / DAX"]
    D --> E["Power BI Report Server"]
    D --> F["Agentic BI"]
    C --> F
    G["Authorized documents"] --> H["RAG / Vector retrieval"]
    H --> I["AI gateway"]
    F --> I
    E --> J["Secure enterprise portal"]
    I --> J
    K["Enterprise workflow applications"] --> C
    J --> L["Managers and authorized staff"]
```

*Illustrative architecture: the data and system boundaries above show the portfolio's complementary capabilities, not a diagram of a specific production network.*

## Illustrative project capability previews

![Illustrative project capability previews with synthetic data](assets/project-capability-previews.png)

*These four mockups demonstrate the documented capabilities using fictional values; they are not production screenshots.*

## Project portfolio

### 1. Enterprise SSAS Semantic Models — مدل‌های سازمانی SSAS
**Technology:** SSAS Tabular · DAX · SQL Server · SSDT · SSMS

**Scope:** مدل یکپارچه فروش و توزیع، مدل مالی، مدل مشتریان، مدل برنامه‌ریزی و مدل‌های گزارش مدیریتی (TV-BI). آرشیو مدل‌ها و فایل‌های مرتبط در Git موجود است.

**Business use:** ایجاد زبان مشترک شاخص‌ها، استفاده مجدد از محاسبات، یکپارچگی تصمیم‌گیری و جداسازی گزارش از منطق کسب‌وکار.

**Example:** مدیر منطقه میزان تحقق هدف فروش را از شعبه تا مسیر و مشتری دنبال می‌کند؛ همان Measure در چند گزارش یکسان محاسبه می‌شود.

### 2. SSIS ETL & Model Processing — زیرساخت مهندسی داده و پردازش
**Technology:** SSIS · T-SQL · SQL Agent · Incremental Load · Hash

**Scope:** طراحی جریان Fact/Dimension، بارگذاری افزایشی، تشخیص تغییر با Hash، زمان‌بندی و پردازش SSAS. ۱۲۰ فایل DTSX در مخزن پروژه.

**Business use:** کاهش نیاز به بارگذاری کامل، کنترل بهتر خطا و جداسازی چرخه انتقال داده از چرخه پردازش مدل.

**Example:** به‌روزرسانی داده‌های فروش ماه جاری با اولویت تازگی، بدون پردازش غیرضروری کل تاریخچه.

### 3. Enterprise Power BI Dashboards — داشبوردهای مدیریت و عملیات
**Technology:** Power BI · PBIRS · DAX · SSAS · SSRS

**Scope:** گزارش فروش، مالی، خزانه‌داری، منابع انسانی، مشتریان، توزیع، تحقق هدف و نقشه. ۲۱ فایل PBIX در آرشیو خصوصی داشبورد.

**Business use:** شفافیت وضعیت عملکرد و تحلیل از سطح مدیران ارشد تا شعب و فروشندگان.

**Example:** رصد فروش وزنی، مبلغی و تعدادی، نرخ برگشت و میزان تحقق هدف با فیلترهای منطقه، شعبه و گروه کالا.

### 4. Customer Intelligence / RFM & CLV — تحلیل مشتری و ارزش طول عمر
**Technology:** T-SQL · DAX · RFM · CLV · Customer Segmentation

**Scope:** تحلیل تازگی خرید، تکرار، ارزش پولی، ارزش طول عمر و بخش‌بندی مشتریان؛ نمونه تحلیل ریسک مشتری در مخزن Nexus.

**Business use:** اولویت‌بندی اقدامات فروش، توسعه مشتری، پایش ریزش و مدیریت مشتریان با ارزش.

**Example:** تفکیک مشتریان ارزشمند، مشتریان نیازمند پیگیری و مشتریان کم‌فعال برای تخصیص فعالیت تیم فروش.

### 5. Secure Enterprise BI & RAG Portal — پرتال گزارش‌گیری و هوش سازمانی
**Technology:** Django · PBIRS/SSRS · SSAS · AD/LDAPS · pgvector · RAG

**Scope:** پرتال یکپارچه گزارش‌ها، کنترل مجوز و نگاشت نقش، RLS، احراز هویت سازمانی، جست‌وجوی معنایی اسناد، دستیار چند ارائه‌دهنده LLM و RAG تخصصی پورسانت.

**Business use:** دسترسی امن و متمرکز به گزارش‌ها، پاسخ‌گویی سریع‌تر به سوالات سازمان و استفاده از دانش داخلی کنار داده‌های تحلیلی.

**Example:** مدیر فروش گزارش مجاز خود را مشاهده می‌کند و درباره شرایط آیین‌نامه پورسانت سؤال می‌پرسد؛ دستیار پاسخ را با رجوع به سند مربوط آماده می‌کند.

### 6. Agentic BI / SSAS & SQL Analysis — ایجنت تحلیل هوشمند داده
**Technology:** Python · Django · ADOMD · DAX · SQL · LLM Agents

**Scope:** مسیریابی سؤال، ایجنت‌های SSAS، SQL، توسعه BI و داشبورد؛ اجرای DAX از طریق ADOMD، تولید نمودار، کنترل ساختاری SQL و چارچوب ارزیابی پرس‌وجو.

**Business use:** دسترسی طبیعی‌تر به داده و لایه معنایی، بدون جایگزین‌کردن کنترل‌های امنیتی و اعتبارسنجی محاسبات.

**Example:** کاربر مجاز می‌پرسد «کدام گروه محصول کمترین تحقق هدف را دارد؟»؛ سامانه پرس‌وجوی تحلیل را تولید و پس از کنترل، خروجی قابل بررسی ارائه می‌کند.

### 7. HRBOX | Modular Enterprise Platform — HRBOX، پلتفرم خدمات منابع انسانی
**Technology:** Django · PostgreSQL · RBAC · Workflow · AI Gateway · IIS

**Scope:** معماری Modular Monolith، Foundation مشترک، گردش‌کار، بازخورد کارکنان، تسویه، جذب و استخدام، ثبت خروج، اطلاع‌رسانی، حضور، پروفایل پرسنلی، مستندات و دروازه چند ارائه‌دهنده AI. برخی قابلیت‌ها برنامه‌ریزی‌شده‌اند.

**Business use:** یکپارچه‌سازی خدمات و فرآیندهای HR، کاهش پراکندگی سامانه‌ها، ردیابی درخواست‌ها و تسهیل اتصال AI تحت کنترل.

**Example:** کارمند درخواست یا بازخورد ثبت می‌کند؛ واحد مسئول در کارتابل رسیدگی می‌کند و مدیر وضعیت را دنبال می‌کند. دروازه AI استفاده از ارائه‌دهندگان مختلف را با سهمیه و نظارت مدیریت می‌کند.

### 8. Quality Complaint Management CRM — سامانه شکایات کیفی CRM
**Technology:** Django · PostgreSQL · SQL Server DW · RBAC · Audit

**Scope:** گردش‌کار هفت‌مرحله‌ای، شش نقش سازمانی، محدوده شعبه/کارخانه، مدیریت مستندات، اعلان و ۸ گزارش تحلیلی؛ اعتبارسنجی خرید با DW.

**Business use:** کاهش پراکندگی ثبت شکایت و ایجاد چرخه قابل ردیابی بین فروش، CRM و کنترل کیفیت؛ تحلیل علل و نقاط پرتکرار.

**Example:** شعبه شکایت محصول را ثبت می‌کند، CRM اعتبار خرید را بررسی می‌کند، QC تصمیم می‌گیرد و وضعیت نهایی در گزارش مدیریتی تجمیع می‌شود.

### 9. Personnel Settlement & Exit Workflow — سامانه تسویه و خروج پرسنل
**Technology:** Django · SQL Server · Workflow · HR Analytics

**Scope:** ثبت دلایل خروج، صف کاری واحدها، پیگیری تسویه، پرونده‌های منتظر و تأخیر، داشبورد علل خروج و گلوگاه‌های مالی/عملیاتی.

**Business use:** شفافیت مسئولیت واحدها و کاهش پیگیری دستی وضعیت پرونده‌ها.

**Example:** منابع انسانی پرونده‌ای را در صف مالی، انبار یا واحد دیگر دنبال می‌کند و پرونده‌های تأخیردار را در داشبورد می‌بیند.

### 10. Salary & Payslip Management — سامانه حقوق و فیش حقوقی
**Technology:** Django · Excel Import · PDF/HTML · IIS

**Scope:** مدیریت دوره حقوق، ورود فیش از Excel، پنل مدیریت، بازیابی رمز و تولید فیش حقوقی HTML/PDF.

**Business use:** ارائه خودخدمت خدمات حقوقی و مدیریت متمرکز دوره‌های پرداخت.

**Example:** کارمند فیش دوره خود را می‌بیند و واحد حقوق فایل دوره جدید را وارد می‌کند؛ اطلاعات هر فرد باید فقط در سطح دسترسی مجاز باشد.

### 11. Employee Meal Ordering & Feedback — سامانه سفارش غذا و نظرسنجی
**Technology:** Django · Access Control · Excel Reports · RTL

**Scope:** ثبت سفارش روزانه/هفتگی کارکنان، مدیریت منو، نظر‌سنجی کترینگ، کنترل دسترسی دپارتمان و گزارش‌های دوره‌ای.

**Business use:** تسهیل برنامه‌ریزی تهیه غذا، ثبت رضایت و کنترل تعداد سفارش‌ها.

**Example:** واحد خدمات تعداد سفارش هفتگی را تجمیع می‌کند و عملکرد کترینگ را با امتیاز کارکنان ارزیابی می‌کند.

### 12. AI Content Production & Workflow Automation — سامانه تولید محتوای هوشمند
**Technology:** Django · LLM Routing · RAG/Research · Playwright · HITL

**Scope:** گردآوری و رتبه‌بندی موضوعات، تولید محتوا، طراحی و رندر، منتقد کیفیت، بازبینی انسانی، مدیریت هزینه و چند ارائه‌دهنده LLM.

**Business use:** طراحی خط تولید خودکارِ قابل کنترل برای فرآیندهای محتوایی و نمونه انتقال‌پذیر Agent Orchestration.

**Example:** موضوع از میان منابع منتخب پیشنهاد می‌شود، پس از تایید انسانی محتوای آموزشی تولید و پیش از انتشار بازبینی می‌شود.

### 13. E-commerce & AI Shopping Assistant — فروشگاه اینترنتی با دستیار هوشمند
**Technology:** Django · Catalog · Cart · Orders · Inventory · Multi-provider LLM

**Scope:** ساختار محصولات، سبد خرید، سفارش، موجودی، تخفیف، ارسال و چت‌بات مبتنی بر کاتالوگ و LLM.

**Business use:** اتصال تجربه خرید به داده محصول و پاسخ‌گویی هوشمند، همراه با منطق سفارش و موجودی.

**Example:** مشتری محصول مناسب را با گفت‌وگو پیدا می‌کند و مسیر خرید را بر اساس اطلاعات کاتالوگ دنبال می‌کند.

## Enterprise dashboard gallery | نمونه داشبوردهای سازمانی

**Privacy-safe visual reconstructions based on actual PBIX report metadata.** The following five images reproduce selected analytical capabilities and visual types from my enterprise Power BI reports using a newly designed presentation layout and entirely fictional datasets. They are **not production screenshots** and do not contain company data, employee details, customer identities, server connections, or proprietary PBIX files.

### 1. HR analytics — منابع انسانی و ترک خدمت
تحلیل روند خروج، نرخ ترک خدمت، سابقه کارکنان، دلایل خروج و مقایسه واحدها و شعب. کاربرد: شناسایی گلوگاه‌های نگهداشت نیروی انسانی و اولویت‌بندی بررسی‌های مدیریتی.

[![HR workforce turnover dashboard — synthetic data](assets/dashboards/hr-workforce-turnover.png)](assets/dashboards/hr-workforce-turnover.png)

### 2. Sales analytics — فروش وزنی و عملکرد تجاری
تحلیل فروش وزنی، رشد سالانه، میانگین خرید مشتری، تنوع اقلام، مقایسه گروه کالا، کانال و مناطق. کاربرد: بررسی رشد فروش و شناسایی فرصت‌های بهبود عملکرد. بازسازی بر اساس نسخه جدید گزارش فروش.

[![Weighted sales performance dashboard — synthetic data](assets/dashboards/sales-weighted-performance.png)](assets/dashboards/sales-weighted-performance.png)

### 3. TV-BI — پایش مدیریتی تحقق اهداف
نمایش میزان تحقق اهداف به تفکیک مناطق و گروه محصول، رتبه‌بندی شعب و روزهای کاری با هدف ارائه نمای مدیریتی مناسب مانیتورینگ.

[![TV-BI target achievement monitor — synthetic data](assets/dashboards/tv-bi-target-monitor.png)](assets/dashboards/tv-bi-target-monitor.png)

### 4. Customer intelligence — بخش‌بندی RFM
ماتریس سگمنت مشتریان و نمودار پراکندگی رفتار خرید بر اساس تازگی، تکرار و ارزش پولی. کاربرد: اولویت‌بندی مشتریان ارزشمند، مشتریان در معرض ریزش و فرصت‌های توسعه.

[![Customer RFM segmentation dashboard — synthetic data](assets/dashboards/customer-rfm.png)](assets/dashboards/customer-rfm.png)

### 5. Customer intelligence — ارزش طول عمر مشتری (CLV)
نمایی از ارزش طول عمر مشتری به تفکیک کانال و گروه ارزش، توزیع فروش و رتبه‌بندی نمونه مشتریان. کاربرد: تصمیم‌گیری برای حفظ و توسعه رابطه با مشتریان.

[![Customer lifetime value dashboard — synthetic data](assets/dashboards/customer-clv.png)](assets/dashboards/customer-clv.png)

### Additional previously published sample
[![Sales dashboard representative sample](https://raw.githubusercontent.com/khanfini/sample-bi-project/main/1.jpg)](https://github.com/khanfini/sample-bi-project/blob/main/1.jpg)

*Previously published separate portfolio sample; not a new export from the private enterprise report archive.*

[Customer-risk SQL and interactive synthetic demo](https://github.com/khanfini/Nexus)

## AI use cases and visual previews

- [Applied AI and architecture](docs/applied-ai.md) — BI agents, RAG, provider governance and safe deployment.
- [Enterprise applications and workflows](docs/enterprise-apps.md) — illustrative workflow views and business use cases.
- Private enterprise case studies can be demonstrated in a supervised technical session using anonymized or synthetic data, subject to the relevant organization's authorization.

## Contact
[GitHub](https://github.com/khanfini) · [LinkedIn](https://www.linkedin.com/in/javad-khanfini)

**Core specialization: SSAS Tabular, DAX, enterprise BI & data engineering.** Multidimensional/MDX requirements should be scoped separately according to the existing model portfolio.
