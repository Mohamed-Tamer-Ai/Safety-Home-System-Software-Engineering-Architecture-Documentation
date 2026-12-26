<div align="center">
  <h1>⏱️ UML Sequence Diagrams Suite (مخططات التسلسل الزمني)</h1>
  <h3>SafeHome — 7 End-to-End Interaction Flows (<code>SD-01</code>–<code>SD-07</code>) Mapped to <code>UC-01</code>–<code>UC-12</code></h3>
  <p>
    <img src="https://img.shields.io/badge/UML%202.5-Sequence%20Diagrams-purple" alt="UML 2.5 Sequence Diagrams" />
    <img src="https://img.shields.io/badge/Flows-SD--01%20to%20SD--07-blue" alt="7 Sequence Diagrams" />
    <img src="https://img.shields.io/badge/Fragments-loop%20%7C%20alt%20%7C%20opt%20%7C%20par-00C7B7" alt="Combined Fragments" />
    <img src="https://img.shields.io/badge/Decks-v1%20(33%E2%80%9339)%20%7C%20v2%20(39%E2%80%9346)-orange" alt="Slides Reference" />
  </p>
  <p>
    <a href="../../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This module catalogs the **7 UML 2.5 Sequence Diagrams (`SD-01`–`SD-07`)** illustrating time-ordered synchronous/asynchronous message exchanges, participating lifelines, and formal combined fragments (`loop`, `alt`, `opt`, `par`) across all SafeHome scenarios.  
> **AR:** يوثق هذا القسم **7 مخططات تسلسل زمني وفق UML 2.5 (`SD-01`–`SD-07`)** توضح تسلسل الرسائل المتزامنة وغير المتزامنة بين الكائنات (`Lifelines`) وإطارات التحكم (`loop`, `alt`, `opt`, `par`) عبر جميع سيناريوهات المشروع.

---

## 📋 1. Sequence Diagrams Catalog (فهرس مخططات التسلسل — `SD-01`–`SD-07`)

| ID | Interaction Flow (تدفق التفاعل) | UCs | Participating Lifelines (الكائنات) | Combined Fragments &amp; Key Messages (EN) | ملخص التفاعل الزمني بالعربية | Slides (v1 / v2) |
| :---: | :--- | :---: | :--- | :--- | :--- | :---: |
| **`SD-01`** | **Secure Login, 2FA &amp; RBAC**<br/>*(الدخول الآمن والمصادقة الثنائية)* | `UC-01`–`UC-03` | `User`, `SafeHomeApp`, `AuthServer`, `UserDB`, `AuditLog` | `loop` *(max 3 attempts)*, `alt` *(`[valid]` / `[invalid/locked]`)*; verifies password hash, OTP, returns RBAC profile &amp; logs result. | حلقة بحد أقصى 3 محاولات؛ يفحص كلمة المرور المشفرة و`2FA` ثم يمنح الصلاحيات أو يقفل الحساب ويسجل المحاولة. | 33 / 40 |
| **`SD-02`** | **Admin Configuration**<br/>*(إعدادات المسؤول)* | `UC-04`, `UC-12` | `Homeowner`, `Dashboard`, `AuthServer`, `IoTHub`, `AuditLog` | `alt` *(`[admin authorized]` / `[denied]`)*, `opt` *(MQTT sync)*; updates thresholds/roles/contacts &amp; persists audit entry. | يتحقق من صلاحية صاحب المنزل أولاً قبل إرسال التعديلات عبر `MQTT` وتسجيلها أو رفض الطلب دون أي تغيير. | 34 / 41 |
| **`SD-03`** | **Security Mode Management**<br/>*(تبديل أنماط الأمان)* | `UC-05`, `UC-12` | `Resident`, `SafeHomeApp`, `IoTHub`, `ZoneSensors`, `AuditLog` | `alt` *(`[disarmed]` / `[home]` / `[away]` / `[night]`)*; sends arming rule per zone &amp; returns confirmed status. | يبدّل حالة حساسات المحيط والحركة بناءً على النمط المختار ويعيد تأكيد الحالة للواجهة مع التوثيق. | 35 / 42 |
| **`SD-04`** | **Smart Door &amp; Guest PIN**<br/>*(الأقفال الذكية ورمز الضيف)* | `UC-06`, `UC-07`, `UC-12` | `Resident/Guest`, `AccessController`, `SmartLock`, `Siren`, `AuditLog` | `alt` *(`[TLS 1.3 app]` / `[keypad PIN]`)*, `alt` *(`[window valid]` / `[expired]`)*; executes unlock/lock/silence &amp; logs access. | يميز بين أوامر السكان المشفرة وإدخال رمز الضيف، ويرفض أي رمز منتهي مع تسجيل كل محاولة دخول. | 36 / 43 |
| **`SD-05`** | **Hazard Detection &amp; Mitigation**<br/>*(رصد الخطر والاستجابة المتوازية)* | `UC-08`, `UC-10`, `UC-12` | `EnvSensors`, `EdgeHub`, `Actuators`, `AlertService`, `Responder`, `AuditLog` | `alt` *(`[cross-verified hazard]`)*, **`par`** *(4 parallel tracks: valve/power, sprinklers/siren/exits, $<2\text{ s}$ alerts, responder dispatch)*. | بعد التحقق المتقاطع ينطلق $4$ مسارات متوازية (`par`) لإيقاف الخطر محلياً في $<500\text{ ms}$ وإرسال التنبيهات في $<2\text{ s}$. | 37 / 44 |
| **`SD-06`** | **Intrusion &amp; Live Video**<br/>*(كشف التسلل والفيديو المباشر)* | `UC-09`–`UC-12` | `PIR/Contact`, `EdgeHub`, `ZoneCamera`, `Resident`, `Responder`, `AuditLog` | `opt` *(`[armed]`)*, **`par`** *(snapshot + live stream)*, `alt` *(`[confirmed]` / `[false alarm]`)*. | لا يُفعَّل إلا أثناء التسليح؛ يلتقط صورة ويبث فيديو مشفر بالتوازي للتحقق البصري قبل التصعيد أو الإغلاق. | 38 / 45 |
| **`SD-07`** | **Diagnostics &amp; Health Check**<br/>*(التشخيص وفحص الحساسات)* | `UC-12` | `Scheduler`, `IoTHub`, `IoTSensors`, `AuditLog`, `Homeowner/Admin` | `loop` *(each sensor ping)*, `opt` *(`[offline / low battery]`)*; stores `HealthTelemetry` &amp; notifies admin on fault. | فحص دوري متكرر لكل حساس مع إشعار فوري لصاحب المنزل والمسؤول التقني عند وجود انقطاع أو بطارية منخفضة. | 39 / 46 |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
