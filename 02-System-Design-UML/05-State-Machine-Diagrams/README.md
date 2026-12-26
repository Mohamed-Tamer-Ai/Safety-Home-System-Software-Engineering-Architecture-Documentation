<div align="center">
  <h1>🔁 UML State Machine Diagrams Suite (مخططات دورة حياة الكائنات)</h1>
  <h3>SafeHome — 8 Object State Machines (<code>SM-01</code>–<code>SM-08</code>) Mapped to <code>UC-01</code>–<code>UC-12</code></h3>
  <p>
    <img src="https://img.shields.io/badge/UML%202.5-State%20Machines-purple" alt="UML 2.5 State Machines" />
    <img src="https://img.shields.io/badge/Objects-SM--01%20to%20SM--08%20(8)-blue" alt="8 State Machines" />
    <img src="https://img.shields.io/badge/Composite%20State-HazardIncident%20Mitigating-00C7B7" alt="Composite State" />
    <img src="https://img.shields.io/badge/Decks-v1%20(40%E2%80%9348)%20%7C%20v2%20(47%E2%80%9356)-orange" alt="Slides Reference" />
  </p>
  <p>
    <a href="../../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This directory documents the **8 UML 2.5 State Machine Diagrams (`SM-01`–`SM-08`)** describing every key SafeHome object's states, entry actions, guard conditions, transitions, and composite states—including `HazardIncident`'s composite `Mitigating` state.  
> **AR:** يوثق هذا المجلد **8 مخططات حالة وفق معيار UML 2.5 (`SM-01`–`SM-08`)** تصف حالات كل كائن أساسي، إجراءات الدخول، الشروط الحارسة، الانتقالات، والحالات المركبة مثل حالة `Mitigating` في كائن `HazardIncident`.

---

## 📋 1. State Machine Catalog (فهرس مخططات الحالة — `SM-01`–`SM-08`)

| ID | Object Class (الكائن) | States, Entry Actions &amp; Guards (EN) | UCs | شرح دورة الحياة بالعربية | Slides (v1 / v2) |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **`SM-01`** | **`UserSession`**<br/>*(جلسة المستخدم)* | `Logged Out → Authenticating → Choice → Authenticated / Auth Error`; guard `[attempts == 3]` locks account. | `UC-01`–`UC-03` | تبدأ غير مسجلة ثم تمر بالتحقق، وتنتهي إما بدخول مصرح أو بخطأ وقفل بعد 3 محاولات فاشلة. | 40 / 48 |
| **`SM-02`** | **`SecurityProfile`**<br/>*(نمط الحماية)* | `Disarmed ↔ Home Mode ↔ Away Mode ↔ Night Mode`; entry action updates armed zone flags &amp; logs change. | `UC-05`, `UC-12` | تتبدل بين الأنماط الأربعة وتحدث حالة الحساسات النشطة تلقائياً مع توثيق كل انتقال. | 41 / 49 |
| **`SM-03`** | **`SmartDoorLock`**<br/>*(القفل الذكي)* | `Closed/Locked ↔ Closed/Unlocked ↔ Open`, plus `Access Denied` on invalid PIN or unauthorized command. | `UC-06`, `UC-07`, `UC-12` | يدير قفل وفتح الباب ومراقبة فتحه الفعلي مع رفض أي أمر غير مصرح أو رمز خاطئ. | 42 / 50 |
| **`SM-04`** | **`HazardIncident`**<br/>*(حادث الخطر)* | `Monitoring → Verifying → Mitigating [Composite: LocalCountermeasures → AlertDispatch → ResponderNotified] → Resolved → Final`. | `UC-08`–`UC-12` | تمر بالرصد ثم التحقق المتقاطع، ثم حالة الاستجابة المركبة ($<500\text{ ms}$ محلي و$<2\text{ s}$ سحابي)، ثم الإنهاء. | 43 / 51 |
| **`SM-05`** | **`SensorNode`**<br/>*(عقدة الحساس)* | `Healthy` *(self-ping heartbeat)* `↔ Fault Detected ↔ Restoring`; entry alert on low battery/offline. | `UC-08`, `UC-09`, `UC-12` | تفحص نفسها دورياً؛ وعند العطل تنتقل لحالة الخطأ وتنبه المسؤول حتى تعود للعمل السليم. | 44 / 52 |
| **`SM-06`** | **`GuestTempPIN`**<br/>*(رمز الضيف المؤقت)* | `Pending Activation → Active Window` *(self-loop on valid use)* `→ Expired / Revoked`. | `UC-07`, `UC-12` | يبدأ معلقاً ثم ينشط خلال نافذته الزمنية فقط، وينتهي تلقائياً أو بإلغاء صاحب المنزل. | 45 / 53 |
| **`SM-07`** | **`EmergencyActuator`**<br/>*(مشغل الطوارئ)* | `Standby/Normal → Engaged` *($<500\text{ ms}$)* `→ Silenced / Resetting → Normal`. | `UC-10`, `UC-12` | في حالة استعداد دائم، وينطلق في أقل من $500\text{ ms}$ عند الخطر ثم يُعاد ضبطه بأمان بعد زوال السبب. | 46 / 54 |
| **`SM-08`** | **`ZoneCameraStream`**<br/>*(بث كاميرا المنطقة)* | `Idle/Encrypted ↔ Capturing & Streaming ↔ Stream Error` *(auto-reconnect lane)*. | `UC-11`, `UC-12` | تبقى مشفرة وخاملة، وتنشط عند التنبيه أو الطلب مع مسار إعادة اتصال تلقائي عند الخطأ. | 47 / 55 |

---

## 🔥 2. `SM-04` — `HazardIncident` Lifecycle (دورة حياة حادث الخطر — Mermaid)

```mermaid
stateDiagram-v2
    [*] --> Monitoring
    Monitoring --> Verifying : thresholdExceeded()
    Verifying --> Monitoring : falseAlarm() [single sensor noise]
    Verifying --> Mitigating : crossVerified() [confirmed hazard]

    state Mitigating {
        [*] --> LocalCountermeasures
        LocalCountermeasures --> AlertDispatch : <500ms actuators engaged
        AlertDispatch --> ResponderNotified : <2s Push/SMS/Email sent
    }

    Mitigating --> Resolved : hazardCleared() & manualReset()
    Resolved --> [*]
```

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
