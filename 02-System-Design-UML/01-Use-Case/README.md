<div align="center">
  <h1>🧩 UML Use Case Model (نموذج حالات الاستخدام)</h1>
  <h3>SafeHome — System Boundary, 5 External Actors &amp; 12 Detailed Scenarios (<code>UC-01</code>–<code>UC-12</code>)</h3>
  <p>
    <img src="https://img.shields.io/badge/UML%202.5-Use%20Case%20Model-purple" alt="UML 2.5 Use Case Model" />
    <img src="https://img.shields.io/badge/Actors-5%20External-blue" alt="5 External Actors" />
    <img src="https://img.shields.io/badge/Scenarios-UC--01%20to%20UC--12-00C7B7" alt="UC-01 to UC-12" />
    <img src="https://img.shields.io/badge/Decks-v1%20(8%E2%80%9311)%20%7C%20v2%20(10%E2%80%9316)-orange" alt="Slides Reference" />
  </p>
  <p>
    <a href="../../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This module documents the **UML 2.5 System Use Case Model** for **Safety Home System (SafeHome)**, defining **5 External Actors**, **12 Core Use Cases (`UC-01`–`UC-12`)**, and all formal relationships (`Association`, `«include»`, `«extend»`, and `Generalization`).  
> **AR:** يوثق هذا القسم **نموذج حالات الاستخدام وفق معيار UML 2.5** لنظام **Safety Home (SafeHome)**، محدداً **5 أطراف خارجية (Actors)**، و**12 حالة استخدام أساسية (`UC-01`–`UC-12`)**، وجميع العلاقات القياسية (`Association`, `«include»`, `«extend»`, `Generalization`).

---

## 👥 1. External Actors (الأطراف الخارجية — 5 Actors)

| # | Actor Name (الطرف الخارجي) | Type & Role (EN) | الدور والمسؤولية بالعربية |
| :-: | :--- | :--- | :--- |
| **1** | **Homeowner**<br/>*(صاحب المنزل)* | **Primary Actor (Left)** — Primary Admin with full read/write/configure rights over sensors, roles, contacts, and audit logs. | **طرف أساسي:** المسؤول الكامل عن إعداد عتبات الحساسات وإدارة الأدوار وجهات الطوارئ ومراجعة السجلات. |
| **2** | **Family Member**<br/>*(فرد العائلة)* | **Primary Actor (Left)** — Standard resident operating security modes, smart locks, alarm silence, and live video verification. | **طرف أساسي:** مقيم يومي يدير أنماط الأمان والأقفال الذكية ويكتم الإنذار ويتحقق عبر الفيديو المباشر. |
| **3** | **Guest / Temp User**<br/>*(الضيف / المستخدم المؤقت)* | **Primary Actor (Left)** — Time-bound entry access to authorized doors only via a 6-digit temporary PIN keypad. | **طرف أساسي:** دخول مقيد بالزمن لباب محدد فقط عبر رمز PIN مؤقت من 6 أرقام على لوحة القفل الذكي. |
| **4** | **Smart Sensors & Actuators (IoT)**<br/>*(الحساسات والمشغلات الذكية)* | **Supporting Actor (Right)** — Smoke, heat, LPG/CO gas, water, PIR, door contacts, cameras, valves, relays, sprinklers, sirens, smart locks. | **طرف داعم:** يرسل قراءات الحساسات والصور وينفذ إجراءات الإغلاق والإنذار وفتح المخارج في أقل من $500\text{ ms}$. |
| **5** | **Emergency Responder & System Admin**<br/>*(جهات الطوارئ ومسؤول النظام)* | **Supporting Actor (Right)** — Receives automated distress dispatches with room/hazard info; monitors sensor diagnostics and OTA firmware. | **طرف داعم:** يستقبل بلاغات الاستغاثة الآلية بالموقع ونوع الخطر، ويتابع تقارير صحة الحساسات وتحديثات النظام. |

---

## 🔗 2. UML 2.5 Relationships (العلاقات القياسية في المخطط)

| Relationship (العلاقة) | SafeHome Mapping (EN) | التفسير الهندسي بالعربية |
| :--- | :--- | :--- |
| **`«include»`**<br/>*(تضمين إجباري)* | `UC-01 → UC-02`, `UC-08 → UC-10`, `UC-09 → UC-10`, `UC-10 → UC-12` | تنفيذ إجباري مشترك: التحقق من `2FA & RBAC` لازم عند الدخول، وتنفيذ الحماية لازم عند رصد خطر/تسلل، والتدقيق لازم بعد الاستجابة. |
| **`«extend»`**<br/>*(امتداد شرطي)* | `UC-03 → UC-01` *(invalid/locked auth)*, `UC-11 → UC-09` *(alert verification)* | مسار شرطي إضافي: رسالة الخطأ تمتد للدخول عند الفشل، والبث المرئي يمتد لكشف التسلل للتحقق البصري. |
| **`Generalization`**<br/>*(تخصيص / توريث)* | `UC-07 → UC-06` *(temporary PIN door unlock)* | الدخول برمز ضيف مؤقت هو حالة مخصصة من التحكم العام في الأقفال الذكية مع قيد نافذة زمنية. |
| **`Association`**<br/>*(ارتباط مباشر)* | Primary and supporting actors connected to their initiated or assisted use cases. | خط اتصال مباشر يوضح أي طرف يبدأ حالة الاستخدام أو يشارك في تنفيذها. |

---

## 📋 3. Complete Use Case Scenarios Catalog (جداول سيناريوهات حالات الاستخدام — `UC-01`–`UC-12`)

| ID | Use Case (حالة الاستخدام) | Initiator & Relation | Goal, Pre/Postconditions & Main Scenario (EN) | الملخص بالعربية |
| :---: | :--- | :--- | :--- | :--- |
| **`UC-01`** | **Log In to Platform**<br/>*(تسجيل الدخول للمنصة)* | `Homeowner` / `Family Member` (`«include» UC-02`) | **Goal:** Authenticate and open RBAC dashboard. **Pre:** Registered account. **Flow:** Enter email/password → verify credentials & 2FA (`UC-02`) → load role dashboard. | المصادقة الآمنة على تطبيق الويب أو الموبايل وتحميل لوحة التحكم وفق صلاحيات الدور. |
| **`UC-02`** | **Verify 2FA & RBAC**<br/>*(التحقق الثنائي والصلاحيات)* | Included by `UC-01` | **Goal:** Validate password hash, 2FA code, and role. **Flow:** Compare hashed password → verify OTP → load RBAC permissions → return result to `UC-01`. | فحص كلمة المرور المشفرة ورمز المصادقة الثنائية وتحميل صلاحيات المستخدم بشكل إجباري. |
| **`UC-03`** | **Display Auth Error**<br/>*(عرض خطأ المصادقة)* | `System` (`«extend» UC-01`) | **Goal:** Reject invalid login safely. **Flow:** Detect wrong password/2FA → show error message → lock account after 3 failed attempts → log event. | رفض الدخول الخاطئ وإظهار رسالة واضحة وقفل المحاولات بعد 3 مرات مع تسجيل الحدث. |
| **`UC-04`** | **Configure Sensors & Roles**<br/>*(إعداد الحساسات والأدوار)* | `Homeowner` (Admin Only) | **Goal:** Update thresholds, roles, & emergency contacts. **Flow:** Verify Admin RBAC → save thresholds (`57°C` / `10% LEL`) & roles over MQTT → log (`UC-12`). | صلاحية حصرية لصاحب المنزل لتعديل العتبات وإدارة حسابات العائلة والضيوف وجهات الطوارئ. |
| **`UC-05`** | **Manage Security Modes**<br/>*(إدارة أنماط الأمان)* | `Homeowner` / `Family Member` | **Goal:** Switch between `Disarmed`, `Home`, `Away`, and `Night`. **Flow:** Select profile → arm/disarm matching zone sensors → update UI badge & log (`UC-12`). | التبديل بين أنماط الحماية الأربعة وتفعيل حساسات كل منطقة وفق النمط المختار. |
| **`UC-06`** | **Control Smart Doors & Locks**<br/>*(التحكم في الأقفال الذكية)* | `Homeowner` / `Family Member` | **Goal:** Lock/unlock doors, silence alarms, generate guest PINs. **Flow:** Send command over `TLS 1.3 / AES-256` → update actuator state → log (`UC-12`). | التحكم عن بُعد في الأبواب الذكية وإصدار رموز الضيوف المؤقتة وكتم الإنذار عبر اتصال مشفر. |
| **`UC-07`** | **Access Door via Temp PIN**<br/>*(الدخول برمز ضيف مؤقت)* | `Guest / Temp User` (`Generalizes UC-06`) | **Goal:** Unlock authorized door during valid window. **Flow:** Enter 6-digit PIN → validate hash & time window → unlock door only → log (`UC-12`). | فتح باب الدخول المحدد فقط للضيف أو الفني خلال الفترة الزمنية المصرح بها. |
| **`UC-08`** | **Monitor Env. Hazards**<br/>*(مراقبة المخاطر البيئية)* | `Smart Sensors` (`«include» UC-10`) | **Goal:** Detect smoke, heat, LPG/CO, & water leaks. **Flow:** Stream telemetry → evaluate thresholds → cross-verify sensors (`<1%` false alarm) → trigger `UC-10`. | الرصد المستمر للدخان والحرارة والغاز والمياه مع التحقق المتقاطع لتقليل الإنذار الكاذب. |
| **`UC-09`** | **Detect Perimeter Intrusion**<br/>*(كشف اختراق المحيط)* | `PIR & Door Contacts` (`«include» UC-10`) | **Goal:** Detect unauthorized opening/motion when armed. **Flow:** Check armed profile → detect breach with exact zone → trigger `UC-10`. | اكتشاف أي فتح غير مصرح به للأبواب والنوافذ أو حركة عند تفعيل وضع الحماية. |
| **`UC-10`** | **Execute Mitigation & Alerts**<br/>*(تنفيذ الحماية والتنبيهات)* | `System` / `Actuators` / `Responder` (`«include» UC-12`) | **Goal:** Mitigate locally in $<500\text{ ms}$ & alert in $<2\text{ s}$. **Flow:** Close gas valve, cut non-essential power, sound siren, unlock exits, send Push/SMS/Email, dispatch responder. | التنفيذ المتوازي لإجراءات الإيقاف المحلي وإرسال التنبيهات واستدعاء جهات الطوارئ. |
| **`UC-11`** | **Live Video Verification**<br/>*(التحقق عبر الفيديو المباشر)* | `Homeowner` / `Family Member` (`«extend» UC-09`) | **Goal:** Visually verify active alert. **Flow:** Capture encrypted snapshot → stream live IP camera feed → confirm threat or mark false alarm. | التقاط صورة تلقائية وبث فيديو مباشر مشفر من المنطقة المتأثرة للتحقق البصري. |
| **`UC-12`** | **Log Audit & Diagnostics**<br/>*(سجل التدقيق وفحص الصحة)* | `System` / `System Admin` | **Goal:** Maintain immutable logs & monitor device health. **Flow:** Append timestamped record → run heartbeat/battery pings → alert on offline/low battery. | حفظ سجل تدقيق غير قابل للتعديل وفحص اتصال وبطاريات جميع الحساسات دورياً. |

---

## 📊 4. Presentation Deck References (مراجع الشرائح في العروض التقديمية)

| Deck (العرض التقديمي) | Slides (الشرائح) | Content Summary (EN) | الملخص بالعربية |
| :--- | :---: | :--- | :--- |
| **[SafeHome-Technical-Reference-Deck-v1.pdf](../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf)** | **Slides 8–11** | System Use Case Diagram + full tabular specifications for `UC-01`–`UC-12`. | مخطط حالات الاستخدام المرجعي مع جداول السيناريوهات الكاملة من `UC-01` إلى `UC-12`. |
| **[SafeHome-Executive-Presentation-v2.pdf](../../Presentation/SafeHome-Executive-Presentation-v2.pdf)** | **Slides 10–16** | Executive Use Case overview and expanded scenario cards (`UC-01`–`UC-12`). | العرض التنفيذي المحسّن لحالات الاستخدام وتوزيع السيناريوهات على الشرائح. |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
