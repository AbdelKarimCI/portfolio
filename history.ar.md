# فهرس المستودعات

يعرض هذا الملف جميع المستودعات النشطة (بها التزام واحد على الأقل) ويسلط الضوء على أحدث التغييرات.

## abp
- الرابط: [abp](https://github.com/AbdelKarimCI/abp)
- عدد الالتزامات: 11 (2019-2025)
- أحدث التزام: *2025-08-21 - ترقية حل الفوترة ABP 9.3* (Angular 18، تطبيق Blazor WebApp بمكتبة MudBlazor، عامل إرسال تلقائي، مرونة عبر Polly).
- أبرز النقاط: منصة ABP 9.3 (طبقات Domain/Contracts/Application/EF/HttpApi/Web/Blazor/Worker)، واجهات REST + MVC + SPA بـ Angular 18، تطبيق Blazor WebApp باستخدام MudBlazor، عامل خلفي .NET 8، تحليلات عبر سطر الأوامر وWPF، تخزين Blob على SQL، دعم لغوي fr/en/ar.
- السجل الأخير:
  - 2025-08-21 | ABP 9.3 (Angular 18، Blazor WebApp، عامل إرسال تلقائي، مرونة Polly)
  - 2024-09-16 | ABP 8.3 (.NET 8، Angular 17، لوحة معلومات تحليلية مشتركة، وحدة تحكم وWPF محدّثتان)
  - 2023-10-26 | ABP 7.4 (.NET 7، Angular 16، CRUD كامل متعدد التطبيقات، خدمة Detail)
  - 2023-10-10 | ترقية إلى ABP 8.4.0، .NET 7، لوحة موحدة عبر MVC/Angular/واجهة سطر الأوامر/WPF
  - 2022-10-16 | ABP 6.0 (.NET 6، Angular 14، تحسين وحدة التحكم وWPF)
  - 2022-06-15 | ABP 5.3 (.NET 6، Angular 13، عملاء وحدة تحكم + WPF، إعادة تسمية Facture)
  - 2020-11-10 | ABP 3.3، Angular 10، تخزين Blob في SQL، إعدادات قابلة للرؤية من قبل العميل
  - 2020-06-24 | ABP 2.9، Angular 9، دعم المرفقات عبر Blob
  - 2019-10-25 | ABP 1.0، استقرار إدارة الإعدادات والخصائص، ملاحظات ديناميكية
  - 2019-09-28 | ABP 0.21، إدارة الإعدادات، واجهة Angular 8.2
  - 2019-08-23 | ABP 0.19 (إدارة الخصائص، حدود المسودات، الإصدار التجريبي 8)
  - 2019-07-20 | إعادة بناء كاملة لحل الفوترة (ABP 0.18، .NET Core 3.0 preview، طبقات Domain/Application/EF/HttpApi/Web)
- التوثيق/الواجهات: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/abp#readme)

## android
- الرابط [android](https://github.com/AbdelKarimCI/android)
- عدد الالتزامات: 8 (2014-2025)
- أحدث التزام: *2025-11-02 - حزمة Android 15 Jetpack Compose (Kotlin 2.1، AGP 9، اختبارات Managed Devices).*
- أبرز النقاط: عميل Compose متكيف يستهدف API 35، الترقية إلى Kotlin 2.1/AGP 9/Gradle 8.10، استخدام Retrofit 2.11/OkHttp 4.12، إعداد اختبارات Gradle Managed Devices؛ بينما تظل `billing-api` و`billing-web` و`billing-desktop` و`billing-console` على Java 17.
- السجل الحديث:
  - 2025-11-02 | Android 15 Compose، Kotlin 2.1، اختبارات Managed Devices
  - 2023-10-05 | Android 14، Java 17، واجهة CLI تفاعلية، تطبيق Swing بثلاثة أعمدة
  - 2022-09-21 | Android 13، شاشة بدء، وحدات SparkJava/الواجهة الطرفية/Swing
  - 2019-09-25 | ترحيل GA (ASP.NET Core 3.0، Blazor WebAssembly preview9، تحديث الوثائق)
  - 2019-05-13 | تهيئة الحل (نماذج مشتركة، صفحات Server/WebAssembly، توثيق fr/en/ar)
  - 2019-09-08 | ترحيل Android 10 + AndroidX
  - 2015-06-09 | الترقية إلى Android 5.0 Lollipop
  - 2014-10-28 | المصادقة
  - 2014-08-28 | إنشاء/تعديل الكيانات + ذاكرة مؤقتة دون اتصال + ترجمة
- المستندات / الواجهات البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/android#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## angular
- الرابط: [angular](https://github.com/AbdelKarimCI/angular)
- عدد الالتزامات: 19 (2014-2025)
- آخر التزام: *2025-02-15 - حزمة Angular 20 متعددة المنصات* (CLI 20، TypeScript 5.7، RxJS 7.9، جسر billingDesktop تلقائي، حقل source في بيانات التعريف، شارة runtime في الواجهة ووحدة التحكم).
- نقاط رئيسية: تطبيق Angular 20 مستقل (signals/computed، قوالب @if/@switch/@for/@defer، provideViewTransitions()، provideClientHydration(withEventReplay())، شارة runtime)، واجهة Node/Express 4.18 مع تحليلات وبيانات تعريف source، وحدة التحكم billing meta تعرض Source runtime، غلاف Electron 31 يصدّر billingDesktop، مجال مشترك shared/.
- السجل الحديث:
  - 2025-02-15 | Angular 20 (جسر billingDesktop، بيانات تعريف source، شارة runtime، TypeScript 5.7، RxJS 7.9)
  - 2025-01-05 | Angular 19 (تحليلات وبيانات تعريف تعتمد على signals، نهاية /api/meta، أمر billing meta، Electron 31 يصدّر getMetadata())
  - 2024-08-13 | Angular 18 (نماذج signals مع effect، انتقالات الواجهة، builder application، Electron 29)
  - 2023-11-14 | Angular 17 (مخزن signals، تدفق قوالب جديد، @defer، ApplicationConfig، Electron 25)
  - 2023-05-04 | Angular 16 (signals، *akeUntilDestroyed، CRUD لتفاصيل الفاتورة، CLI factures details*)
  - 2022-12-12 | Angular 15 متعددة المنصات (standalone، واجهة تحليلات، CLI موسعة)
  - 2022-06-09 | Angular 14 متعددة المنصات (نماذج typed، inject()، Express 4.18)
  - 2021-11-08 | Angular 13 متعددة المنصات (ويب/API/وحدة تحكم/سطح مكتب)
  - 2021-06-07 | الترقية إلى Angular 12
  - 2020-11-26 | الترقية إلى Angular 11
  - 2020-08-07 | الترقية إلى Angular 10
  - 2020-02-18 | الترقية إلى Angular 9
  - 2019-06-06 | الترقية إلى Angular 8
  - 2018-10-25 | الترقية إلى Angular 7
  - 2018-05-30 | الترقية إلى Angular 6
  - 2017-11-28 | الترقية إلى Angular 5 (HttpClient، CLI 1.5، RxJS 5.5)
  - 2017-04-05 | الترقية إلى Angular 4 واستخدام Angular CLI
  - 2016-09-30 | الترقية إلى Angular 2
- المستندات/واجهات البرمجة: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/angular#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## arcgis
- الرابط: [arcgis](https://github.com/AbdelKarimCI/arcgis)
- آخر تحديث: 2024-01-15 - معرض متعدد المنصات (React/Angular/Vue، Android Java/Kotlin، JavaFX، SwiftUI، WPF، GeoBlazor، MAUI، لوحة ArcGIS JS).
- أبرز المزايا: CRUD مشترك، تحسين مسار ArcGIS، بث SignalR، أمثلة  `samples/` تغطي الويب والهواتف وسطح المكتب.
- السجل الحديث:
  - 2024-01-15 | توسعة متعددة المنصات وتحديث التوثيق.
  - 2023-12-21 | تهيئة متعددة المنصات + توثيق FR/EN/AR (API، وحدة تحكم، WPF، GeoBlazor، MAUI، لوحة ArcGIS JS).
- الوثائق: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/arcgis#readme)

## aspnetboilerplate
- الرابط: [aspnetboilerplate](https://github.com/AbdelKarimCI/aspnetboilerplate)
- عدد الالتزامات: 7 (2018-2025)
- أحدث التزام: *2025-09-14 - تحديث الفوترة ABP 10.3 / .NET 9* (واجهات REST مدركة للثقافة، مساواة تدقيق LastModifier، توثيق باللغات fr/en/ar).
- أبرز النقاط: منصة ABP 10.3 على .NET 9 (EF Core 9.0.8، C# 13) تغطي طبقات Domain/Application/EF/Web، نقطة الثقافة `api/billing/localization/context` مع دعم ترويسة `X-Abp-Culture`، عميل HTTP مشترك على net9 يغذي MVC وAngular 18 وسطر الأوامر وWPF والعامل وخدمات `.http`.
- السجل الأخير:
  - 2025-09-14 | ABP 10.3، .NET 9، نقطة سياق الثقافة، تدفق `X-Abp-Culture`، تدقيق LastModifierUserId، تحديث الوثائق.
  - 2024-11-12 | ترقية إلى ABP 9.4.2 و.NET 8، وحدات تحكم REST جديدة، Swagger، Angular 18، عملاء net8.
  - 2022-10-24 | ترقية ABP 7.4.0، EF Core 6.0.10، Angular 14، دعم حالة المنتج، تحسينات MVC/WPF/Console
  - 2022-02-08 | ترقية إلى ABP 6.6.1 و .NET 6 و Angular 13 مع إضافة عملاء وحدة التحكم وWPF
  - 2019-11-05 | ترقية إلى ABP 5.1 و .NET Core 3.0 و Angular 8 و EF Core 3.0
  - 2018-12-15 | إطلاق حل Facturation الأولي (ABP 4.3، MVC + Angular 7، EF Core 2.1، دعم لغات متعدد)
- الوثائق / الواجهة البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/aspnetboilerplate#readme)

## aws
- الرابط: [aws](https://github.com/AbdelKarimCI/aws)
- عدد الالتزامات: 2 (2018-2025)
- آخر التزام: *2025-10-27 - تحديث .NET 8 + GitHub Actions* (.NET 8، EF Core 8، حزم AWSSDK 3.7، مهام GitHub Actions، قوالب CloudFormation و Terraform، صور Docker 8.0).
- أبرز الملامح: طبقات Domain/Data/Infrastructure/Api/Worker، تكاملات AWS (S3/SQS/SNS/DynamoDB/CloudSearch/Secrets Manager)، Docker/Helm، خط CI/CD بواسطة GitHub Actions وبنية تحتية ككود مشتركة.
- السجل الحديث:
  - 2025-10-27 | تحديث .NET 8 + GitHub Actions (حزم AWS SDK 3.7، CloudFormation & Terraform)
  - 2018-10-31 | الانتقال إلى AWS (S3/SQS/SNS، DynamoDB، CloudSearch، CodePipeline/CodeBuild)
- المستندات / الواجهات البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/aws#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## azure
- الرابط: [azure](https://github.com/AbdelKarimCI/azure)
- عدد الالتزامات: 5 (2016-2025)
- آخر التزام: *2025-10-28 - Azure Functions .NET 8 المعزولة* (عامل معزول، حزم Track 2 للتخزين وService Bus، IFactureProvider، اختبارات تكامل GitHub Actions).
- أهم النقاط: تطبيق Azure Functions .NET 8 بالوضع المعزول مع واجهة ASP.NET Core 2.1، تكامل Event Grid، تدقيق Cosmos، حزم Azure Track 2، Docker/Helm، سير عمل GitHub Actions.
- السجل الحديث:
  - 2025-10-28 | Azure Functions .NET 8 معزولة، حزم Track 2، GitHub Actions
  - 2020-02-06 | Azure Functions 3.0 (.NET Core 3.1، خط .NET Core 3.1.101)
  - 2018-09-25 | Azure DevOps وAKS (Docker/Helm، خط YAML)
  - 2018-09-04 | .NET Core 2.1 وخدمات Azure لعام 2018
  - 2016-12-01 | الإصدار الأول ASP.NET Core 1.1
- المستندات / الواجهات البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/azure#readme) · [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## c
- الرابط: [c](https://github.com/AbdelKarimCI/c)
- عدد الالتزامات: 2 (2021-2024)
- آخر التزام: *2024-11-30 - حزمة فوترة C23 متعددة التطبيقات* (واجهة طرفية CRUD، سطح مكتب Win32 تفاعلي عبر لوحة المفاتيح، خادم REST كامل، نواة `billing-core` ديناميكية).
- أبرز النقاط: ترقية C23 (خصائص [[nodiscard]] و nullptr و typeof_unqual)، مصفوفات ديناميكية في `billing-core`، واجهة طرفية CRUD، سطح مكتب عبر لوحة المفاتيح، خادم REST يدعم POST/PUT/DELETE.
- السجل الحديث:
  - 2024-11-30 | ترقية C23 (واجهة طرفية CRUD، سطح مكتب Win32 تفاعلي، خادم REST مع POST/PUT/DELETE، نواة ديناميكية)
  - 2021-06-13 | الإصدار الأول (واجهة طرفية، سطح مكتب Win32، خادم HTTP مع API JSON)
- التوثيق: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/c#readme)

## cpp
- الرابط: [cpp](https://github.com/AbdelKarimCI/cpp)
- عدد الالتزامات: 2 (2021-2025)
- أحدث تعديل: *2025-10-30 - ترقية ++C23، Boost 2025، وتكامل CI متعدد المنصات* (CMake 3.28، إعدادات Ninja، GitHub Actions لأوبونتو وويندوز).
- أبرز النقاط: ++C23 (
equires, std::expected, std::format)، Boost.Asio/Beast 1.88، إعدادات CMake (linux-*, windows-*)، مسار GitHub Actions مزدوج، نواة invoice_core المشتركة.
- السجل الحديث:
  - 2025-10-30 | انتقال إلى ++C23، Boost 1.88، إعدادات CMake وCI GitHub Actions
  - 2021-06-20 | الإصدار الأول C++20 (وحدة تحكم، REST API، خادم HTML، تطبيق Qt، اختبارات)
- الوثائق / API : [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/cpp#readme)

## cobol
- الرابط: [cobol](https://github.com/AbdelKarimCI/cobol)
- عدد الالتزامات: 3 (2021-2025)
- آخر تعديل: *2025-11-01 - Enterprise COBOL 2025 مع خدمة REST مبنية على .NET واختبارات دفعية مؤتمتة*.
- أبرز النقاط: تشغيل Enterprise COBOL 2025 (PROCESS RENT/THREAD/JSON)، مستودع CRUD موحّد، خدمة REST .NET بجسور COBOL أصلية، تقارير دفعية مع اختبارات GitHub Actions، مجموعة بيانات مشتركة data/state.json.
- التاريخ الحديث:
  - 2025-11-01 | Enterprise COBOL 2025، خدمة REST .NET، اختبارات دفعية مؤتمتة
  - 2024-06-30 | ترقية ISO/IEC 1989:2023، CRUD كامل، توثيق محدّث
  - 2021-06-27 | الإصدار الأولي (COBOL 2014 للتطبيقات الطرفية، SCREEN SECTION، CGI، REST، batch)
- الوثائق: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/cobol#readme)

## blazor
- الرابط: [blazor](https://github.com/AbdelKarimCI/blazor)
- عدد الالتزامات: 5 (2019-2025)
- آخر التزامات: *2025-11-03 - Blazor United على .NET 9* (Blazor Web App بوضع تلقائي، مكتبة Razor مشتركة بين الويب/WebAssembly/MAUI، تغطية Playwright شاملة).
- أبرز النقاط: مكتبة `Facturation.UI` الموحدة، نقاط REST `/api/v1` قابلة لإعادة الاستخدام، استضافة Blazor Web App التلقائية + عميل WebAssembly + MAUI هجينة + سيناريو وحدة تحكم، مستودع في الذاكرة مشترك، توثيق متعدد اللغات متناسق.
- التسلسل الزمني الحديث:
  - 2025-11-03 | ترقية .NET 9 Blazor United (استضافة Web App تلقائية، مكتبة مشتركة، MAUI هجينة، اختبارات Playwright)
  - 2023-11-18 | ترقية .NET 8 / Blazor 8 (واجهة REST مصغرة، عميل WebAssembly حديث، تطبيق WPF BlazorWebView، عرض وحدة تحكم)
  - 2020-06-05 | إصدار ASP.NET Core 3.1 GA + Blazor WebAssembly 3.2 GA وتحديث الوثائق
  - 2019-09-25 | إصدار ASP.NET Core 3.0 GA / Blazor WebAssembly preview9 وتحديث الوثائق
  - 2019-05-13 | الإطلاق الأولي (نماذج مشتركة، تطبيقات Server/WebAssembly، وثائق fr/en/ar)
- الوثائق / الواجهة البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/blazor#readme)

## clean architecture
- الرابط: [clean architecture](https://github.com/AbdelKarimCI/clean-architecture)
- عدد الالتزامات: 11 (2018-2025)
- آخر التحديث: *2025-08-14 - Ardalis Clean Architecture .NET 9* (قالب v10.1.1، FastEndpoints 6.2 مع Aspire AppHost، AddInfrastructure بحاوية .NET المدمجة + MediatR 12.5، EF Core 9 SQLite، تحديث التوثيق/الملف التعريفي).
- أبرز النقاط: حالات الاستخدام MediatR (CleanArchitecture.UseCases + FactureLignes) مع Ardalis.SharedKernel 3.x (MailKit أو التسجيل)، AddInfrastructure على DI المدمجة (EF Core 9، EmailOptions، seeding)، FastEndpoints 6.2 + Aspire AppHost، عملاء MVC/Console/WPF متزامنون.
- السجل الحديث:
  - 2025-08-14 | Ardalis Clean Architecture .NET 9 (قالب v10.1.1، FastEndpoints 6.2 + Aspire AppHost، AddInfrastructure بحاوية .NET المدمجة + MediatR 12.5، EF Core 9 SQLite، تحديث التوثيق/الملف التعريفي)
  - 2024-10-21 | Ardalis Clean Architecture .NET 8 (نموذج v9.3.0، مسارات /api/factures/{id}/lignes، أحداث نطاق + MailKit/Logging، بنية موحدة، تحديث الوثائق والملف التعريفي)
  - 2023-09-18 | Ardalis Clean Architecture لـ .NET 7 (القالب v8، FastEndpoints، حالات الاستخدام، EF Core 7 مع بذور SQLite، إدارة حزم مركزية)
  - 2022-09-12 | Ardalis Clean Architecture .NET 6 (استضافة minimal، /api/dashboard, تحسينات وحدة التحكم/WPF، تحديث الوثائق)
  - 2021-11-25 | Ardalis Clean Architecture .NET 5 (AddBillingInfrastructure، EF Core 5، Serilog، واجهات REST/MVC/Console/WPF، seed FacturationSeed)
  - 2021-03-03 | Ardalis Clean Architecture .NET Core 3.1 (SharedKernel، Autofac، حزم Ardalis، Swagger، خياري SQL Server/SQLite/InMemory)
  - 2019-11-28 | Ardalis Clean Architecture .NET Core 3.0 (ApplicationCore/Infrastructure/Web، Generic Host، /health)
  - 2019-08-28 | Ardalis Clean Architecture .NET Core 2.2 (إعادة تسمية ApplicationCore، EF Core 2.2.6، نقطة /health)
  - 2018-12-04 | Ardalis Clean Architecture (دمج Core/Infrastructure/Web، حقن تبعية موحد)
  - 2018-11-27 | Clean Architecture .NET Core 2.1 (حل CleanArchitecture.sln, فصل Entities/UseCases/InterfaceAdapters/Frameworks، تحديث README/History)
  - 2018-11-11 | بنية سداسية على .NET Core 2.1 (Ports & Adapters، EF Core InMemory/SQL Server، ASP.NET Core  `[ApiController]`)
- المستندات / الواجهات البرمجية: [![Docs](https://img.shields.io-badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/clean-architecture#readme)

## dotnet core
- الرابط: [dotnet core](https://github.com/AbdelKarimCI/dotnet-core)
- عدد الالتزامات: 10 (2016-2024)
- أحدث التزام: *2024-12-12 - ترقية .NET 9 STS والتحليلات المشتركة* (C# 13، EF Core 9 GroupBy، OpenAPI أصلي، ملخص عبر وحدة التحكم / تبويب WPF «Synthèse»).
- السجل الأخير:
  - 2024-12-12 | ترقية إلى .NET 9.0 (سجلات C# 13، EF Core 9 GroupBy، نقاط نهاية ملخص محدَّثة، لوحة معلومات MVC/WPF، أمر CLI للملخص)
  - 2023-11-15 | ترقية إلى .NET 8.0 (سجلات C# 12، EF Core 8 ExecuteUpdate/Delete، Minimal API قوية الكتابة، MVC/WPF/CLI على .NET 8)
  - 2022-11-16 | ترقية إلى .NET 7.0 (سجلات غير قابلة للتغيير، DateOnly، EF Core 7، Swagger، نقاط Minimal API جديدة)
- السجل الحديث:
  - 2021-11-12 | الترقية إلى .NET 6.0 (استضافة مصغّرة، EF Core 6، واجهة MVC Razor، تطبيق سطح مكتب WPF، عميل CLI بـ C# 10)
  - 2020-11-11 | الترقية إلى .Net 5.0 (ضغط HTTP، EF Core 5 `AsSplitQuery`, C# 9) 
  - 2019-12-09 | الترقية إلى .Net Core 3.1 (المضيف العام، نقاط النهاية، EF Core 3.1 async)
  - 2018-12-21 | الترقية إلى .Net Core 2.2
  - 2018-06-13 | الترقية إلى .Net Core 2.1
  - 2017-08-30 | الترقية إلى .Net Core 2.0
  - 2016-12-01 | الترقية إلى .Net Core 1.1
  - 2016-08-02 | الإصدار الأول لـ .Net Core 1.0
- المستندات/API : [![Docs](https://img.shields.io-badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/dotnet-core#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## dotnet framework
- الرابط: [dotnet framework](https://github.com/AbdelKarimCI/dotnet-framework)
- عدد الالتزامات: 29 (2005-2024)
- آخر التزامات: *2024-08-30 - تحديث مجموعة فوترة .NET Framework 4.8.1* (خدمة الفوترة المشتركة، مزودو Sql/InMemory/Json، تطبيقات CRUD، واجهة Web API dashboard، خدمات WCF للتفاصيل).
- أبرز النقاط: تغطية كاملة للتطبيقات (سطري، سطح مكتب، ويب، API)، إعداد موحد عبر `FacturationProvider`، بيانات JSON مشتركة، مجموعة اختبارات MSTest محدّثة.
- السجل الحديث:
  - 2024-08-30 | .NET 4.8.1، خدمة مشتركة، تحديث CRUD متعدد التطبيقات
  - 2019-04-24 | الترحيل إلى .NET Framework 4.8
  - 2018-06-18 | الترحيل إلى .NET Framework 4.7.2
- الوثائق/API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/dotnet-framework#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## flutter
- الرابط: [flutter](https://github.com/AbdelKarimCI/flutter)
- عدد الالتزامات: 5 (2019-2024)
- أحدث التزام: *2024-07-21 - تحديث Flutter 3.22 متعدد التطبيقات (الواجهة/واجهة البرمجة/سطر الأوامر)* (Material 3، Dart 3.4، CRUD كامل للعملاء/المنتجات/الفواتير/التفاصيل، نقاط نهاية تفصيلية لـ Shelf REST API، CRUD كامل عبر سطر أوامر Dart args، تحديث وثائق fr/en/ar).
- أبرز النقاط: Flutter 3.22، واجهة Material 3 تكيفية، خدمة InvoiceService مشتركة مع CRUD للتفاصيل، واجهة برمجة التطبيقات Shelf REST (العملاء/المنتجات/الفواتير/التفاصيل، الحالة)، سطر أوامر Dart args مع CRUD كامل، تصدير JSON.
- التاريخ الحديث:
  - 2024-07-21 | ترقية Flutter 3.22 (Dart 3.4، CRUD للتفاصيل، نقاط نهاية تفصيلية لـ Shelf، CRUD كامل عبر CLI، تحديث الوثائق).
  - 2023-12-21 | ترحيل Flutter 3.16 (Dart 3.2، REST API Shelf، وسائط CLI، تصدير JSON، مساعدين InvoiceService)
  - 2022-05-23 | ترقية Flutter 3.0 (Material 3، تنقل متكيف، CRUD كامل، تكرار/حالات)
  - 2021-04-26 | ترقية Flutter 2.0 (null safety، تحسين ColorScheme، نموذج حديث)
  - 2019-01-04 | إطلاق حل الفوترة Flutter (واجهة تبويبات للهواتف)
- مستندات / واجهة برمجة التطبيقات: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/flutter#readme)

## fsharp
- الرابط: [fsharp](https://github.com/AbdelKarimCI/fsharp)
- عدد الالتزامات: 5 (2021-2024)
- أحدث التزام: *2024-12-26 - ترقية .NET 9 / F# 9 مع البث المباشر وخدمات جديدة* (تدفق  `summaries`، بروتوكول SSE، واجهة API مصغرة، عامل خلفي).
- أبرز النقاط: BillingStore تنشر  `SummaryChanged` و`summaries`، نقطة REST SSE عند `/api/reports/summary/stream`، مشروع Billing.MinimalApi، خدمة الخلفية Billing.Worker، تحديث تلقائي للملخص بعد كل تغيير.
- السجل الأخير:
  - 2024-12-26 | ترحيل إلى .NET 9 / F# 9 مع بث  `summaries`، بروتوكول SSE، واجهة API مصغرة وعامل خلفي
  - 2023-11-28 | ترقية .NET 8 / F# 8 (دعم TimeProvider، نقاط نهاية لخطوط الفواتير، لوحات معلومات موسعة)
  - 2022-12-08 | الانتقال إلى .NET 7 / F# 7 (وحدة التقارير، لوحات تحكم وحدة التحكم/الويب/API/WPF)
  - 2021-11-16 | ترقية .NET 6، نماذج MVC، توسيع REST، تحسين واجهة WPF
  - 2021-07-03 | إنشاء الأساس (Billing.Core، تطبيقات Console / MVC / REST / WPF)
- الوثائق / الواجهة : [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/fsharp#readme)

## go
- الرابط: [go](https://github.com/AbdelKarimCI/go)
- عدد الإصدارات: 6 (2021-2025)
- آخر تحديث: *2025-03-10 - منصة Go 1.24 مع قوائم أفضل العملاء/المنتجات* (`ClientSummaries` و`ProductSummaries`، المساران `/api/reports/invoices/clients` و`/api/reports/invoices/products`، أوامر `report-clients`/`report-products`، لوحات تعرض أفضل العملاء/المنتجات).
- أبرز النقاط: خدمة `billing` تعتمد على المكررات وتقارير `SummarizeInvoices`/`ClientSummaries`/`ProductSummaries` (حالات، أعمار 14 يوماً، قوائم أفضل العملاء/المنتجات)، أوامر `report-status`/`report-aging`/`report-clients`/`report-products`، واجهة ServeMux لمسارات status/aging/clients/products، لوحات الويب وسطح المكتب بالأعمار وأفضل العملاء/المنتجات، وثائق/اختبارات محدثة.
- السجل الأخير:
  - 2025-03-10 | ترقية Go 1.24 (تقارير `ClientSummaries` و`ProductSummaries`، `/api/reports/invoices/clients` و`/api/reports/invoices/products`، أوامر `report-clients`/`report-products`، لوحات أفضل العملاء/المنتجات)
  - 2024-09-01 | ترقية Go 1.23 (فئات التقادم، `/api/reports/invoices/aging`، أمر `report-aging` في وحدة التحكم، تحديث اللوحات)
  - 2024-03-12 | Go 1.22 المكررات, ServeMux, SummarizeInvoices
  - 2023-08-22 | Go 1.21 خطوط CRUD للخطوط
  - 2022-03-29 | Go 1.18 توسيع CRUD
  - الوثائق: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/go#readme)

## ios
- الرابط: [ios](https://github.com/AbdelKarimCI/ios)
- عدد الالتزامات: 4 (2020-2024)
- احدث التحديثات: *2024-10-05 - حزمة iOS 18 / Swift 6 متعددة التطبيقات* (BillingEvent AsyncStream، تطبيقات watchOS/tvOS/visionOS، WidgetKit، AppIntents، امر CLI `watch`).
- ابرز الميزات: ترقية iOS 18 / Swift 6 مع تزامن صارم، تدفق الاحداث `BillingEvent` عبر AsyncStream وتحديث BillingStore التفاعلي، امر CLI `watch`، وتطبيقات watchOS/tvOS/visionOS مع WidgetKit و AppIntents.
- السجل الحديث:
  - 2024-10-05 | ترقية iOS 18 (BillingEvent AsyncStream، watchOS/tvOS/visionOS، WidgetKit، AppIntents، CLI `watch`)
  - 2023-09-28 | ترقية iOS 17 (Observation، CRUD في CLI/API/Web، تحسين HTTP)
  - 2022-10-04 | ترقية iOS 16 (FacturationKit، CLI، SwiftNIO API، موقع HTML، تطبيق macOS)
  - 2020-09-19 | اطلاق SwiftUI 2 (AppStorage، SceneStorage، LazyVGrid، ColorPicker، Combine)
- الوثائق: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/ios#readme)

## java
- الرابط: [java](https://github.com/AbdelKarimCI/java)
- عدد الالتزامات: 11 (2014-2024)
- آخر التزام: *2024-10-16 - الترقية إلى Java 23 (معاينة)* (خدمة ServiceContext بـ ScopedValue، اتجاهات/مجاميع الإيرادات عبر Stream Gatherers، Jersey 3.1.10/Jetty 12، SOAP JAX-WS 4.0.3).
- السجل الحديث:
  - 2024-10-16 | الترقية إلى Java 23 (ScopedValue، Gatherers، اتجاهات ومجاميع الإيرادات، تحسينات REST/SOAP)
  - 2024-05-13 | الترقية إلى Java 22 (structured concurrency، String Templates، Jetty 12، عملية SOAP `getDernieresFactures`)
  - 2023-10-02 | الترقية إلى Java 21 (سجلات غير قابلة للتغيير، Loom، لوحات Swing/JavaFX، Jakarta Servlet 6، Jersey 3.1/Jetty 11)
  - 2021-09-20 | الترقية إلى Java 17 (CRUD كامل، JavaFX TabPane، MVC/WebForms CRUD، Jersey 2.35، Jetty 9.4.43)
  - 2021-03-16 | الترقية إلى Java 16 (تعابير switch نهائية، text blocks، السجلات، sealed interface معاينة)
  - 2020-09-16 | الترقية إلى Java 15 (تعابير switch نهائية، text blocks، سجلات معاينة، sealed interface)
  - 2020-03-24 | الترقية إلى Java 14 (تعابير switch نهائية، text blocks معاينة، سجلات، pattern matching)
  - 2019-09-20 | الترقية إلى Java 13 (تعابير switch معاينة، text blocks)
  - 2019-03-26 | الترقية إلى Java 12 (var في lambda، Collectors.toUnmodifiableList)
  - 2018-10-18 | الترقية إلى Java 11 (var، List.copyOf)
  - 2018-04-30 | الترقية إلى Java 10 (var، List.copyOf)
  - 2017-09-26 | الترقية إلى Java 9 (List.of، Optional.ifPresentOrElse)
- المستندات / الواجهات البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/java#readme) · [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## kotlin
- الرابط: [kotlin](https://github.com/AbdelKarimCI/kotlin)
- الالتزامات: 10 (2016-2024)
- أحدث التزام: *2024-11-30 - حزمة Kotlin 2.1* (Kotlin 2.1.0، Java 17، Gradle 8.10/AGP 8.7.2، مسار PATCH لتحديث الحالة، اختبارات BillingResult، توافق الويب/سطح المكتب/Android).
- السجل الحديث:
  - 2024-11-30 | حزمة Kotlin 2.1 (Kotlin 2.1.0، مسار PATCH لتحديث الحالة، توافق CLI/Swing/web/Android، SPA Kotlin/JS IR، اختبارات الحالة)
    - 2024-07-25 | مجموعة الفوترة Kotlin 2.0 (Kotlin 2.0.0، عمليات التحقق من صحة BillingResult، Ktor 2.3.7 + Swagger/OpenAPI، Kotlin/JS 0.11.0 SPA، تحديثات CLI/Swing/Android)
  - 2023-08-28 | حزمة Kotlin 1.9 متعددة التطبيقات (Kotlin 1.9.10، Java 17، تكامل Swagger مع Ktor 2.3.3، SPA Kotlin/JS 0.9.1، تحديثات CLI/سطح المكتب/Android)
  - 2023-01-30 | حزمة Kotlin 1.8 متعددة التطبيقات
  - 2022-06-15 | حزمة Kotlin 1.7 متعددة التطبيقات
  - 2021-12-02 | حزمة كوتلن 1.6 متعددة التطبيقات
  - 2021-05-13 | الترقية إلى Kotlin 1.5.10
  - 2020-09-08 | الترقية إلى Kotlin 1.4.0
  - 2018-09-05 | الترقية إلى Kotlin 1.2.70
  - 2017-11-30 | الترقية إلى Kotlin 1.2
  - 2017-03-24 | الترقية إلى Kotlin 1.1
- الوثائق / الدليل: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/kotlin#readme)

## lua
- الرابط: [lua](https://github.com/AbdelKarimCI/lua)
- عدد الالتزامات: 2 (2021-2025)
- أحدث التحديثات: *2025-10-31 - حزمة Lua للفوترة وتحديث CLI متزامن* (`billing.*`, ملف rockspec لـ LuaRocks، اختبارات Busted، CLI REST).
- أبرز النقاط: نواة `billing.*` قابلة للتثبيت عبر LuaRocks، واجهة CLI متزامنة `billing-cli`, اختبارات وحدات Busted (النطاق/التخزين/الخدمة), عروض console/API/web/desktop, استخدام `<close>` في Lua 5.4.
- السجل الحديث:
  - 2025-10-31 | تنظيم `billing.*`, rockspec LuaRocks، CLI REST متزامن، اختبارات Busted (النطاق/التخزين/الخدمة).
  - 2021-07-17 | إطلاق المجموعة متعددة التطبيقات (وحدة تحكم، REST API بـ LuaSocket، خادم HTML، تطبيق IUP، محول JSON مدمج)
- الوثائق/واجهات البرمجة: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/lua#readme)

## maui
- الرابط: [maui](https://github.com/AbdelKarimCI/maui)
- عدد الالتزامات: 6 (2022-2025)
- أحدث التزام: *2025-10-21 - تحديث BillingSuite .NET 9 SR12* (MAUI 9.0.120، لوحة مشتركة، تحديثات لوحدات التحكم وWPF).
- أبرز النقاط: ترقية إلى .NET MAUI 9.0.120 SR12 عبر Android/iOS/MacCatalyst/Windows، تجميع  `BillingSummary` جديد مع نقطة النهاية `/api/dashboard` المستخدمة في API وBlazor وسطر الأوامر وWPF والعامل، عامل InvoiceReminder يسجل الملخص العام.
- السجل الأخير:
  - 2025-10-21 | MAUI 9.0.120 SR12، تجميع BillingSummary، نقطة  `/api/dashboard`، توسيع لوحات MAUI/الكونسول/Blazor/WPF وعامل مسجل.
  - 2024-12-19 | ترقية .NET 9 (MAUI 9.0، توافق الأدوات، التحقق من مسارات CRUD على جميع التطبيقات، تحديث الوثائق والمحفظة).
  - 2023-11-23 | ترقية .NET 8 (MAUI 8.0.3، HealthCheck، عامل TimeProvider، تحديث الوثائق).
  - 2023-10-11 | ترقية MAUI 7.0.96 مع Minimal API وسياسات التخزين المؤقت، CRUD لتفاصيل الفواتير.
  - 2022-11-08 | ترقية .NET 7 مع تطبيقات API/Blazor/console/WPF ومستودع مشترك.
  - 2022-06-02 | إطلاق MAUI 6 (CRUD كامل، بيانات SQLite، لوحة معلومات).
- التوثيق / API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/maui#readme)

## nextjs
- الرابط: [nextjs](https://github.com/AbdelKarimCI/nextjs)
- عدد الالتزامات: 4 (2021-2024)
- آخر تحديث: *2024-11-21 - منصة Next.js 15 متعددة القنوات* (Next.js 15.0.4، React 19.2، TypeScript 5.9، cache tags، `/api/reports`، CLI `reports summary`، Electron 29).
- أبرز المزايا: منصة Next.js 15 (React 19 `use()` على الخادم، cache tags عبر `unstable_cache`، صفحة `/insights`، مسار `GET /api/reports`، أمر CLI `reports summary`، سيناريو demo، وتطبيق سطح المكتب Electron 29).
- السجل الحديث:
  - 2024-11-21 | منصة Next.js 15 متعددة القنوات (cache tags، `/insights`، `/api/reports`، تقارير CLI، Electron 29)
  - 2023-11-02 | منصة Next.js 14 (app router + route handlers، React 18، TypeScript 5.2، server actions، Electron 25)
  - 2022-11-07 | منصة Next.js 13 (app directory، بث `Suspense`، CLI و route handlers محدّثة)
  - 2021-07-21 | الانطلاقة بـ Next.js 11 (مسارات pages، واجهة REST، CLI ts-node، Electron)
- المستندات/API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/nextjs#readme)

## nodejs
- الرابط: [nodejs](https://github.com/AbdelKarimCI/nodejs)
- نطاق التغطية: حزمة فوترة Node.js 23 (TypeScript 5.6، Express 4.19، React 18/Vite 5.4، واجهة CLI Commander 11 بأوامر audit/watch، تطبيق سطح مكتب Electron 32).
- أبرز النقاط: سجل تدقيق + حافلة أحداث ( `listAuditLog`, `subscribe`)، نقاط نهاية REST للبحث/التدقيق/SSE، علامات تبويب React **Audit** و**الأحداث المباشرة**، أوامر CLI audit/watch تبث مباشرة، جسر Electron يغطي البحث/التدقيق/الأحداث، وثائق محدّثة.
- السجل الأخير:
  - 2024-11-19 | ترقية Node.js 23 (تدقيق موحّد، SSE، CLI watch، جسر Electron للبحث/التدقيق/الأحداث)
  - 2024-05-21 | ترقية Node.js 22 مع تحليلات فورية، Vite 5، Electron 30
  - 2024-05-03 | الترقية إلى Node.js 20 وTypeScript 5 وReact 18/Vite 4، تنفيذ CRUD كامل (العملاء/المنتجات/الفواتير/الأسطر)، تحديثات CLI وسطح المكتب عبر IPC
  - 2021-07-25 | إطلاق متعدد التطبيقات (طبقة نطاق TypeScript، واجهة Express، واجهة React/Vite، سطر أوامر Commander، عميل Electron)
- التوثيق/API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/nodejs#readme)

## objective-c
- الرابط: [objective-c](https://github.com/AbdelKarimCI/objective-c)
- عدد الالتزامات: 3 (2015-2025)
- آخر تغيير: *2025-10-29 - تحديث iOS 18 + SwiftPM* (حزم `WebApiClientShared`/`InvoiceSummaryWidgets`، ويدجت iOS 17 تفاعلي، جسر Objective-C/Swift، توثيق Xcode 16 محدّث، اختبارات SwiftPM).
- السجل الحديث:
  - 2025-10-29 | iOS 18 + SwiftPM (حزم مشتركة، ويدجت AppIntents تفاعلي، جسر App Group)
  - 2020-09-18 | ترقية iOS 14 + WidgetKit (Xcode 12، App Library، امتداد SwiftUI مع التخزين المؤقت JSON)
  - 2015-02-04 | الإطلاق الأول Objective-C (مصادقة OAuth2، تخزين JSON، CRUD كامل)
- المستندات / الواجهات البرمجية: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/objective-c#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## php
- الرابط: [php](https://github.com/AbdelKarimCI/php)
- عدد الالتزامات: 15 (2015-2025)
- اخر تحديث: *2025-02-12 - Laravel 11 / PHP 8.4* (واجهات Sanctum للتوثيق، تبويب تقارير Vue، امر CLI billing:report، خدمات FactureService وBillingReportService، كائن Money بخاصية property hooks).
- أحدث السجل:
  - 2025-02-12 | Laravel 11 / PHP 8.4 (رموز Sanctum، تقارير سطح المكتب، امر billing:report، كائن Money)
  - 2023-04-18 | Laravel 10.0 + PHP 8.2 (Vite + Bootstrap 5، كونسول artisan محسّن، اختبار API متكامل)
  - 2022-03-14 | Laravel 9.0 + PHP 8.1 (تعداد FactureStatus، تطبيق سطح مكتب Vue، أمر artisan تفاعلي)
  - 2020-09-15 | Laravel 8.0 + PHP >= 7.3
  - 2020-03-17 | Laravel 7.0 + PHP >= 7.2.5
  - 2019-09-13 | Laravel 6.0 LTS + PHP >= 7.2
  - 2019-03-07 | Laravel 5.8 + PHP 7.3
  - 2018-09-19 | Laravel 5.7 (تفعيل البريد الإلكتروني)
  - 2018-03-20 | Laravel 5.5 LTS + PHP 7.2
- التوثيق/API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/php#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## python
- الرابط: [python](https://github.com/AbdelKarimCI/python)
- عدد الالتزامات: 5 (2021-2024)
- آخر تحديث: *2024-10-31 - ترقية Python 3.13 متعددة الواجهات* (BillingSnapshot، Typer 0.12، FastAPI 0.115، Flask 3.0، تحليلات snapshot).
- أبرز النقاط: BillingSnapshot (typing.ReadOnly/TypeIs)، أمر Typer analytics snapshot، دورة حياة FastAPI 0.115، لوحة Flask 3.0 المعتمدة على snapshot، تبويب Tkinter المحدّث.
- السجل الأخير:
  - 2024-10-31 | ترقية Python 3.13 مع BillingSnapshot ومسارات snapshot (Typer 0.12، FastAPI 0.115، Flask 3.0، Tkinter).
  - 2023-10-04 | ترقية Python 3.12 مع التحليلات (PEP 695، Pydantic 2، أوامر Typer، لوحة Flask Analyses، تبويب Tkinter Analytics).
  - 2022-10-25 | ترقية Python 3.11 مع تعداد العملات، حوارات التعديل، تحديث أوامر Typer.
  - 2021-10-21 | ترقية Python 3.10 مع تغطية CRUD كاملة عبر الواجهات.
  - 2021-07-28 | الإطلاق الأول متعدد الواجهات (Typer console، FastAPI API، Flask web، Tkinter desktop).
- المستندات / API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/python#readme)

## r
- الرابط: [r](https://github.com/AbdelKarimCI/r)
- عدد الالتزامات: 3 (2021-2025)
- آخر تحديث: *2025-05-28 - ترقية R 4.5 مع توسعة تحليلات شاملة* (ترقية R 4.5، مساحة أوامر CLI analytics، مسارات plumber /reports، تبويب Shiny Insights، نافذة tcltk للوحة المعلومات، تحديثات تقرير R Markdown).
- أبرز النقاط: مخزن موحد يدعم التحليلات، أوامر CLI analytics، مجموعة REST /reports، تبويب Shiny Insights، نافذة tcltk التحليلية، تقرير R Markdown محدث.
- السجل الحديث:
  - 2025-05-28 | ترقية R 4.5 مع تحليلات موحدة (مساحة console analytics، مسارات plumber /reports، تبويب Shiny Insights، نافذة tcltk للوحة المعلومات، تحديثات R Markdown).
  - 2024-06-27 | ترقية R 4.4.0 مع مخزن مشترك وإعادة بناء console/API/Shiny/tcltk لدعم CRUD كامل.
  - 2021-07-31 | الإصدار الأول (أداة سطر أوامر، نماذج R6، لوحة Shiny، واجهة plumber، تطبيق tcltk، تقرير R Markdown)
- التوثيق / API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/r#readme)

## react
- الرابط: [react](https://github.com/AbdelKarimCI/react)
- عدد الالتزامات: 7 (2015-2025)
- أحدث التزام: *2025-02-20 - ترقية React 19 مع إعادة تصميم متعددة التطبيقات* (Suspense `use`، نماذج `useActionState`/`useOptimistic`، واجهة API Express 4.19، واجهة CLI Ink 4 بخيار `--format=json`، تطبيق سطح مكتب Electron 30، عميل `fetch` محدّث).
- أبرز النقاط: إصدار React 19 يعتمد على Suspense للبث المؤجل، نماذج متفائلة عبر `useActionState`/`useOptimistic`، واجهة Express 4.19 مشتركة عبر الويب وCLI وسطح المكتب، تحديث عميل `fetch` لدعم Web Streams، تحسينات في توطين fr/en/ar.
- السجل الأخير:
  - 2025-02-20 | React 19 (Suspense `use`، `useActionState`/`useOptimistic`، Express 4.19، Ink 4، Electron 30)
  - 2022-05-11 | React 18 (React Router v6، واجهة Express 4.18، CLI Ink 3.2، تطبيق Electron 18)
  - 2020-10-28 | الترقية إلى React 17.0.1
  - 2018-08-22 | الترقية إلى React 16.5
  - 2017-10-13 | الترقية إلى React 16.0
  - 2016-06-27 | الترقية إلى React 15.0
- التوثيق/واجهات البرمجة: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/react#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)

## react-native
- الرابط: [react-native](https://github.com/AbdelKarimCI/react-native)
- عدد الالتزامات: 4 (2024-2025)
- احدث تحديث : *2025-11-04 - Expo SDK 52 / React 19* (React Native 0.82.1 + React 19.2، Expo SDK 52، مساحة عمل Detox 20.45، مصفوفة CI على Node 20).
- النقاط الرئيسية : تطبيق iOS/Android (نماذج FormDialog، SegmentedButtons، إدارة كاملة لعناصر الفاتورة مع Snackbar و `Intl`، Reanimated 4.1 و Gesture Handler 2.29، React 19.2 / Expo 52)، واجهة ويب Vite 5 + React Native Web، حاوية سطح مكتب Electron 29، واجهة REST Express 5 مع المسارات `POST/PATCH/DELETE /invoices/:id/details` وبث SSE، واجهة أوامر Node Commander تغطي جميع الكيانات، بيانات seed محسّنة مع اختبارات Jest، مساحة عمل Detox 20.45 (`yarn e2e:detox*`) وملف `.yarnrc.yml` لمعالجة الاعتمادات في Yarn 4.
  - 2025-11-04 | Expo SDK 52، React 19.2، مساحة عمل Detox 20.45، مصفوفة CI Node 20 (lint/unit/e2e)
  - 2025-10-25 | ترقية React Native 0.82.1 (Metro 0.91، مزامنة التدقيق، أمر `billing-cli audit`, تحديث الوثائق)
  - 2024-12-31 | ترقية React Native 0.76.5 (Metro 0.83، CRUD سطور كامل، CLI مطور، توثيق محدث)
  - 2024-09-10 | إطلاق React Native 0.75 (تطبيقات mobile/web/desktop/API/CLI، seed، تحليلات، توثيق متعدد اللغات)
- التوثيق / API: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/react-native#readme)

## ruby
- الرابط: [ruby](https://github.com/AbdelKarimCI/ruby)
- عدد الالتزامات: 3 (2021-2025)
- أحدث التزام: *2025-03-03 - ترقية Ruby 3.4 مع توحيد التصفية* (خدمة بحث مشتركة متعددة المعايير، فلاتر موحدة في CLI/الويب/سطح المكتب، نقاط نهاية تفاصيل جديدة في Roda).
- أبرز النقاط: حزمة فوترة Ruby 3.4 مع  `Billing::Services::Invoices.search` (الحالة، العميل، نطاقات الإصدار، المتأخرات)، فلاتر متزامنة في CLI tty-prompt وتطبيق Sinatra وتطبيق Tk، API Roda موسعة (`GET /invoices/:id/details`, `GET /invoices/:id/details/:detail_id`)، تحليلات مع Async/Ractors/RBS.
- السجل الأخير:
  - 2025-03-03 | ترقية Ruby 3.4، فلاتر موحدة، نقاط نهاية  `GET /invoices/:id/details`.
  - 2024-02-06 | ترقية Ruby 3.3 (خدمات CRUD موسعة، تحسينات تصفية وتفاصيل).
  - 2021-08-04 | الإصدار الأولي (Sinatra، Roda API، Tk، CLI tty-prompt، Async/Ractors).
- الوثائق/API: [ ![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/ruby#readme)

## rust
- الرابط: [rust](https://github.com/AbdelKarimCI/rust)
- عدد الالتزامات: 3 (2021-2025)
- أحدث التزام: *2025-03-31 - تحديث شامل لإصدار Rust 2024* (خدمة مشتركة، واجهة سطر أوامر Clap 4، واجهة Actix-Web 4، لوحة Rocket 0.5، تطبيق سطح مكتب GTK4).
- أبرز النقاط: ملف BillingSnapshot قابل للتصدير، قواعد تحقق أكثر صرامة، CLI Clap 4 مع تخزين JSON، واجهة Actix-Web 4 مع دعم CORS، لوحة تحكم Rocket 0.5، تجربة سطح مكتب GTK4.
- السجل الأخير:
  - 2025-03-31 | تحديث إصدار Rust 2024 (خدمة مشتركة، CLI Clap 4، Actix 4، Rocket 0.5، GTK4)
  - 2021-11-04 | ترقية Rust 2021 وإتاحة CRUD كامل (CLI، API REST، Rocket، GTK)
  - 2021-08-08 | إنشاء مساحة العمل الأولى (وحدة سطر الأوامر، REST، Rocket، GTK)
- التوثيق: [![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/rust#readme)

## swift
- الرابط: [swift](https://github.com/AbdelKarimCI/swift)
- عدد الالتزامات: 17 (2015-2025)
- آخر التحديث: *2025-04-11 - جناح Swift 6.1* (لقطات JSON متعددة القنوات، أوامر CLI  `snapshots export/import`, واجهة Vapor `GET/POST /api/snapshots`, صفحة Leaf `/snapshots`, عامل `--import-snapshot`/`--export-snapshot`, اختبارات اللقطات).
- السجل الحديث: 2025-04-11 | 2024-10-04 | 2024-03-19 | 2023-09-22 | 2023-01-11 | 2022-03-15 | 2021-10-04 | 2021-05-05 | 2020-09-17 | 2020-05-19 | 2019-09-23 | 2019-04-02 | 2018-09-24 | 2017-09-21 | 2016-09-14 | 2015-10-27.
  - 2025-04-11 | جناح Swift 6.1 (لقطات JSON مشتركة، أوامر CLI  `snapshots export/import`, واجهة Vapor `/api/snapshots`, صفحة Leaf `/snapshots`, عامل `--import-snapshot`/`--export-snapshot`, اختبارات اللقطات)
  - 2024-10-04 | حزمة Swift 6.0 (أخطاء `throws(BillingError)`، بحث `searchClients`/`searchProduits`، تدفق `metricsStream`، أوامر CLI `reports stream`، لوحة SwiftUI + Charts، عامل `--stream-metrics`)
  - 2024-03-19 | حزمة فوترة Swift 5.10 (FactureTotals، واجهة CLI  `factures totals --tva`, نقطة نهاية API totals، منزلق TVA في SwiftUI، عامل `--tva`, اختبارات للأسطر غير الصالحة)
  - 2023-09-22 | مجموعة الفوترة Swift 5.9 (واجهة CLI `clients details`, `produits details`, `factures show`, واجهة Vapor 4.74 مع `AsyncStream.makeStream`, تطبيق Observation لسطح المكتب، عامل `withThrowingDiscardingTaskGroup`)
  - 2023-01-11 | حزمة فوترة Swift 5.8 (أمر CLI `factures details list`, واجهة Vapor 4.65 `GET /api/factures/:numero/details`, ورقة SwiftUI لإدارة السطور، عامل `ContinuousClock.sleep`)
  - 2022-03-15 | جناح Swift 5.6 (AsyncStream، CLI محدّثة، تقارير Vapor SSE، تطبيق SwiftUI بزمن حقيقي، عامل دفعات)
  - 2021-10-04 | جناح Swift 5.5 (نطاق مشترك، actor للتخزين، CLI غير متزامن، Vapor Leaf، تطبيق SwiftUI مكتبي)
  - 2021-05-05 | الترقية إلى Swift 5.4 (SwiftPM CLI، إعداد بيئي، Xcode 12.5)
  - 2020-09-17 | الترقية إلى Swift 5.3 (SwiftPM CLI، إعداد بيئي، Xcode 12)
  - 2020-05-19 | الترقية إلى Swift 5.2 (`callAsFunction`، أغلفة 5.2، Xcode 11.4+)
  - 2019-09-23 | الترقية إلى Swift 5.1 (أغلفة الخصائص، Xcode 11، مؤشر .medium)
  - 2019-04-02 | الترقية إلى Swift 5.0 (Result، محلل ISO 8601)
  - 2018-09-24 | الترقية إلى Swift 4.2 (CaseIterable، UIActivityIndicatorView(style:))
  - 2017-09-21 | الترقية إلى Swift 4.0 (Codable، JSONDecoder)
  - 2016-09-14 | الترقية إلى Swift 3.0
  - 2015-10-27 | الترقية إلى Swift 2.0
  - 2015-07-29 | عميل WebApiApp في Swift 1.2

## vue
- المستودع: [vue](https://github.com/AbdelKarimCI/vue)
- عدد الالتزامات: 10 (2015-2024)
- أحدث التزام: *2024-09-12 - حزمة Vue 3.5 "Tengen Toppa Gurren Lagann"* (Vite 5.4، Vue Router 4.6، Pinia 3.0، تفكيك خصائص تفاعلية، تنبيهات `<Teleport defer>`, مراقبات تعتمد على `onWatcherCleanup()` و`AbortController`، واجهة برمجة تطبيقات Express 5.1، أمر CLI `meta`، تطبيق Electron 30).
- أبرز المستجدات:
  - 2024-09-12 | حزمة Vue 3.5 "Tengen Toppa Gurren Lagann"
  - 2024-03-04 | حزمة Vue 3.4 "Slam Dunk"
  - 2023-08-08 | حزمة Vue 3.3 "Rurouni Kenshin"
  - 2022-08-12 | حزمة Vue 2.7 "Naruto"
  - 2021-08-14 | حزمة Vue 3.2 "Quintessential Quintuplets"
  - 2020-10-15 | ترقية Vue 3.0 "One Piece"
  - 2019-02-07 | ترقية إلى Vue 2.6
  - 2017-10-17 | ترقية إلى Vue 2.5
  - 2016-11-15 | انتقال إلى Vue 2
  - 2015-12-03 | تطبيق Vue.js لـWebApiApp
- الوثائق / الواجهات:
[![Docs](https://img.shields.io/badge/docs-README-blue?style=flat-square)](https://github.com/AbdelKarimCI/vue#readme) - [WebApiApp](https://github.com/AbdelKarimCI/dotnet-framework/tree/master/WebApiApp)
