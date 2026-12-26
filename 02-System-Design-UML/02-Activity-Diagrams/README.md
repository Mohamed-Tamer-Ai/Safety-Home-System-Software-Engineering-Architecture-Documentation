<div align="center">
  <h1>🔄 UML Activity Diagrams Suite (مخططات الأنشطة السبعة)</h1>
  <h3>SafeHome — 7 Multi-Swimlane UML 2.5 Workflows (<code>Activity 1</code>–<code>Activity 7</code>)</h3>
  <p>
    <img src="https://img.shields.io/badge/UML%202.5-Activity%20Diagrams-purple" alt="UML 2.5 Activity Diagrams" />
    <img src="https://img.shields.io/badge/Workflows-7%20Swimlane%20Diagrams-blue" alt="7 Swimlane Diagrams" />
    <img src="https://img.shields.io/badge/Coverage-UC--01%20to%20UC--12-00C7B7" alt="Full UC Coverage" />
    <img src="https://img.shields.io/badge/Decks-v1%20(12%E2%80%9319)%20%7C%20v2%20(17%E2%80%9324)-orange" alt="Slides Reference" />
  </p>
  <p>
    <a href="../../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** All 12 SafeHome Use Cases (`UC-01`–`UC-12`) are decomposed into **7 multi-swimlane UML 2.5 Activity Diagrams** modeling decisions, guards, object nodes (`SystemConfig`, `SensorData`, `HealthTelemetry`), flow finals, and concurrent `FORK`/`JOIN` synchronization bars.  
> **AR:** تم تفصيل جميع حالات الاستخدام الـ 12 (`UC-01`–`UC-12`) في **7 مخططات أنشطة متعددة المسارات (Swimlanes) وفق معيار UML 2.5**، شاملةً عقد القرار والحراس وعقد الكائنات (`SystemConfig`, `SensorData`, `HealthTelemetry`) وقضبان التوازي (`FORK`/`JOIN`).

---

## 🗺️ 1. Activity Diagrams Mapping Matrix (مصفوفة مخططات الأنشطة السبعة)

| # | Activity Diagram (مخطط النشاط) | Covered UCs | Swimlanes (المسارات التنظيمية) | UML 2.5 Constructs (العناصر المرسومة) | ملخص تدفق العملية بالعربية |
| :-: | :--- | :---: | :--- | :--- | :--- |
| **1** | **User Login, 2FA & RBAC Verification**<br/>*(دخول المستخدم والتحقق الثنائي)* | `UC-01`, `UC-02`, `UC-03` | `Homeowner / Family Member` \| `SafeHome App` \| `Auth & RBAC Server` | Merge node, 2 Decisions, `[retry]` / `[cancel]` loop, 2 Activity Finals. | يوضح مسار إدخال البيانات، فحص كلمة المرور و`2FA`، حلقة إعادة المحاولة أو الإلغاء، وتحميل لوحة التحكم. |
| **2** | **Admin System, Sensor & Role Configuration**<br/>*(إعدادات المسؤول والحساسات والأدوار)* | `UC-04`, `UC-12` | `Homeowner (Primary Admin)` \| `Central IoT Hub (MQTT)` \| `Sensors & Audit DB` | RBAC Guard (`[authorized]` / `[denied]`), 3-way branch, Object Node (`config : SystemConfig`). | يفرض التحقق من صلاحية صاحب المنزل قبل تعديل العتبات أو الأدوار أو جهات الطوارئ وتمرير `SystemConfig` عبر `MQTT`. |
| **3** | **Security Profile & Mode Management**<br/>*(إدارة أنماط الأمان والغرف)* | `UC-05`, `UC-12` | `Homeowner / Family Member` \| `Central IoT Hub` \| `Zone Sensors & Audit DB` | 4-way Decision (`[disarmed]`, `[home]`, `[away]`, `[night]`), Merge, Activity Final. | ينمذج التبديل بين أنماط الأمان الأربعة وتطبيق قواعد الحساسات وتسجيل التغيير في سجل التدقيق. |
| **4** | **Smart Door Control, Alarm Silence & Guest PIN**<br/>*(التحكم بالأقفال وكتم الإنذار ورمز الضيف)* | `UC-06`, `UC-07`, `UC-12` | `Resident / Guest` \| `Access Controller` \| `Smart Lock, Siren & Audit DB` | Channel Decision, `TLS 1.3 / AES-256` check, Time-window Guard (`[valid]` / `[expired]`). | يغطي أوامر السكان المشفرة بالتوازي مع تحقق لوحة الباب الذكي من صلاحية الوقت لرمز الضيف المؤقت. |
| **5** | **Environmental Hazard Detection & Mitigation**<br/>*(رصد المخاطر البيئية والاستجابة المتوازية)* | `UC-08`, `UC-10`, `UC-12` | `Env. Sensors (IoT)` \| `Edge Central Hub (<500ms)` \| `Actuators, Alerts & Responder` | Object Node (`telemetry : SensorData`), Flow Final, **4-Branch `FORK` & `JOIN`**. | ينفذ التحقق المتقاطع ثم يُطلق $4$ مسارات متوازية: غلق الغاز/الكهرباء، الرشاشات/السرينة/المخارج، تنبيهات $<2\text{ s}$، واستدعاء الطوارئ. |
| **6** | **Perimeter Intrusion & Live Video Verification**<br/>*(كشف التسلل والتحقق بالفيديو المباشر)* | `UC-09`, `UC-10`, `UC-11`, `UC-12` | `PIR & Door Sensors` \| `Hub & Zone Camera` \| `Homeowner & Responder` | Armed Guard, Flow Final, **2-Branch `FORK` & `JOIN`** (Snapshot + Live Video), Threat Decision. | يرصد اختراق المحيط المفعّل، ويلتقط صورة ويبث فيديو مباشر بالتوازي للتحقق البصري ثم استدعاء الأمن أو كتم الإنذار. |
| **7** | **Automated Diagnostics & Sensor Health Check**<br/>*(التشخيص الآلي وفحص صحة الحساسات)* | `UC-12` | `Central IoT Hub (Scheduler)` \| `Connected IoT Sensors` \| `Audit DB & Homeowner/Admin` | Object Node (`report : HealthTelemetry`), Health Decision (`[healthy]` / `[offline / low battery]`). | يرسل فحصاً دورياً للحساسات ويُخرج تقرير `HealthTelemetry` مع تنبيه فوري عند انقطاع اتصال أو ضعف بطارية. |

---

## 📊 2. Presentation Deck References (مراجع الشرائح في العروض التقديمية)

| Deck (العرض التقديمي) | Slides (الشرائح) | Content Summary (EN) | الملخص بالعربية |
| :--- | :---: | :--- | :--- |
| **[SafeHome-Technical-Reference-Deck-v1.pdf](../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf)** | **Slides 12–19** | Activity-to-Use-Case mapping + all 7 swimlane diagrams. | جدول الربط مع حالات الاستخدام ومخططات الأنشطة السبعة الكاملة. |
| **[SafeHome-Executive-Presentation-v2.pdf](../../Presentation/SafeHome-Executive-Presentation-v2.pdf)** | **Slides 17–24** | Refined executive Activity Diagrams (`Activity 1`–`Activity 7`). | النسخة التنفيذية المحسّنة لمخططات الأنشطة السبعة. |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
