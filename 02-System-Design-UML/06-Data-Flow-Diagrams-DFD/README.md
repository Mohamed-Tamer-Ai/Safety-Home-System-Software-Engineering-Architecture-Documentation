<div align="center">
  <h1>🌊 Data Flow Diagrams — Gane &amp; Sarson (مخططات تدفق البيانات)</h1>
  <h3>SafeHome — Balanced 3-Level DFDs: Context (Level 0), Main Processes (Level 1) &amp; Detailed (Level 2)</h3>
  <p>
    <img src="https://img.shields.io/badge/Notation-Gane%20%26%20Sarson-teal" alt="Gane & Sarson Notation" />
    <img src="https://img.shields.io/badge/Levels-0%2C%201%20%26%202%20Balanced-blue" alt="Balanced 3 Levels" />
    <img src="https://img.shields.io/badge/Entities%20%7C%20Stores-E1%E2%80%93E6%20%7C%20D1%E2%80%93D5-00C7B7" alt="E1-E6 and D1-D5" />
    <img src="https://img.shields.io/badge/Decks-v1%20(49%E2%80%9358)%20%7C%20v2%20(57%E2%80%9368)-orange" alt="Slides Reference" />
  </p>
  <p>
    <a href="../../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This module documents SafeHome's **balanced 3-level Gane & Sarson Data Flow Diagrams (DFD)**—decomposing Context Process `0` into **7 Level 1 main processes (`1.0`–`7.0`)**, **6 External Entities (`E1`–`E6`)**, **5 Data Stores (`D1`–`D5`)**, and **22 Level 2 sub-processes (`1.1`–`7.3`)**.  
> **AR:** يوثق هذا القسم **مخططات تدفق البيانات المتوازنة ثلاثية المستويات وفق أسلوب Gane &amp; Sarson**—بتفكيك العملية السياقية `0` إلى **7 عمليات رئيسية (`1.0`–`7.0`)**، و**6 كيانات خارجية (`E1`–`E6`)**، و**5 مخازن بيانات (`D1`–`D5`)**، و**22 عملية فرعية في المستوى الثاني (`1.1`–`7.3`)**.

---

## 🧭 1. External Entities (`E1`–`E6`) &amp; Data Stores (`D1`–`D5`) (الكيانات الخارجية ومخازن البيانات)

| ID | Element (الكيان / المخزن) | Category | Data Responsibility &amp; Flows (EN) | الوصف الهندسي بالعربية |
| :---: | :--- | :---: | :--- | :--- |
| **`E1`** | **Homeowner**<br/>*(صاحب المنزل)* | External Entity | Credentials/2FA, thresholds, roles, contacts, mode/door/PIN commands, video &amp; log requests. | يُدخل بيانات الدخول والإعدادات والأوامر ويستقبل التنبيهات والفيديو وسجلات التدقيق. |
| **`E2`** | **Family Member**<br/>*(فرد العائلة)* | External Entity | Credentials/2FA, daily mode/door/alarm commands, live video viewing, emergency alerts. | يستخدم التحكم التشغيلي اليومي ويتابع حالة الأمان والبث المباشر والتنبيهات الفورية. |
| **`E3`** | **Guest / Temp User**<br/>*(الضيف / المستخدم المؤقت)* | External Entity | 6-digit temporary PIN submitted on the smart door keypad. | يُدخل رمز PIN مؤقت لفتح الباب المحدد خلال الفترة الزمنية المصرح بها فقط. |
| **`E4`** | **Smart Sensors &amp; Cameras**<br/>*(الحساسات والكاميرات الذكية)* | External Entity | Smoke, heat, LPG/CO, water, PIR, contact telemetry, heartbeat/battery, encrypted video stream. | يرسل القراءات البيئية والأمنية ونبضات الصحة وبث الفيديو المشفر إلى المحور المركزي. |
| **`E5`** | **Actuators &amp; Smart Locks**<br/>*(المشغلات والأقفال الذكية)* | External Entity | Receives valve/power/sprinkler/siren/lock commands and returns device state confirmations. | ينفذ أوامر الحماية المحلية ($<500\text{ ms}$) ويعيد تأكيد حالة الأجهزة والأقفال. |
| **`E6`** | **Emergency Responder &amp; Admin**<br/>*(الطوارئ ومسؤول النظام)* | External Entity | Receives automated distress dispatch (location + hazard type) and sensor health reports. | يستلم بلاغات الاستغاثة الآلية وتقارير التشخيص وصحة الحساسات دون وصول غير مصرح للكاميرات. |
| **`D1`** | **Users &amp; Roles**<br/>*(المستخدمون والأدوار)* | Data Store | Hashed passwords, 2FA secrets, RBAC role definitions, and family/admin profiles. | مخزن بيانات الحسابات وكلمات المرور المشفرة والمصادقة الثنائية وصلاحيات الأدوار. |
| **`D2`** | **System Config**<br/>*(إعدادات النظام)* | Data Store | Sensor thresholds (`57°C` / `10% LEL`) and emergency contact lists. | مخزن عتبات استشعار المخاطر وقائمة جهات اتصال الطوارئ المعتمدة. |
| **`D3`** | **Guest PINs**<br/>*(رموز الضيوف المؤقتة)* | Data Store | Hashed temporary PINs, target entry door ID, and valid start/end time windows. | مخزن رموز الدخول المؤقتة وصلاحية الأبواب والنوافذ الزمنية المسموح بها. |
| **`D4`** | **Security State**<br/>*(حالة الأمان الحالية)* | Data Store | Active security profile (`Disarmed`, `Home`, `Away`, `Night`) and armed zone flags. | مخزن نمط الحماية النشط حالياً وحالة تسليح كل منطقة في المنزل. |
| **`D5`** | **Audit Log**<br/>*(سجل التدقيق والأحداث)* | Data Store | Immutable timestamped events, login attempts, snapshots, and sensor health records. | سجل تاريخي غير قابل للتعديل لجميع الأحداث والتنبيهات والصور وفحوصات الصحة. |

---

## 🌐 2. Level 0 — Context Diagram (المخطط السياقي — المستوى صفر)

| Process | Connected Entities | Key Data In (EN) | Key Data Out (EN) | ملخص التدفق بالعربية |
| :---: | :--- | :--- | :--- | :--- |
| **`0`**<br/>**SafeHome Safety System** | `E1`–`E6` *(No Data Stores at Level 0)* | Credentials, thresholds, commands, guest PIN, sensor telemetry &amp; video stream. | Dashboard, alerts ($<2\text{ s}$), actuator commands ($<500\text{ ms}$), live video, logs, distress dispatch. | يوضح حدود النظام بالكامل كعملية واحدة (`0`) وتبادله للبيانات مع الكيانات الستة دون مخازن بيانات. |

---

## 🧩 3. Level 1 &amp; Level 2 Balanced Decomposition (تفكيك المستويين الأول والثاني — `1.0`–`7.3`)

| Level 1 Process (العملية الرئيسية) | UCs | Level 2 Sub-Processes (العمليات الفرعية) | Stores &amp; Entities | ملخص تدفق البيانات بالعربية |
| :--- | :---: | :--- | :--- | :--- |
| **`1.0` Authenticate User**<br/>*(مصادقة المستخدم)* | `UC-01`–`UC-03` | `1.1` Receive Credentials · `1.2` Verify Hashed Password · `1.3` Verify 2FA &amp; Load RBAC Role · `1.4` Grant Access or Show Error | `E1`, `E2`, `D1`, `D5` | يتحقق من كلمة المرور و`2FA` ويحمّل الدور الوظيفي ثم يسجل النجاح أو الفشل في `D5`. |
| **`2.0` Configure System &amp; Roles**<br/>*(إعداد النظام والأدوار)* | `UC-04` | `2.1` Verify Admin Permission · `2.2` Apply Configuration · `2.3` Confirm &amp; Log Changes | `E1`, `D1`, `D2`, `D5` | يتحقق من صلاحية صاحب المنزل قبل تحديث العتبات والأدوار وجهات الطوارئ وتوثيق التعديل. |
| **`3.0` Control Modes, Doors &amp; PINs**<br/>*(إدارة الأنماط والأقفال والضيوف)* | `UC-05`–`UC-07` | `3.1` Manage Security Mode · `3.2` Control Doors &amp; Alarm · `3.3` Manage &amp; Validate Guest Temp PIN | `E1`, `E2`, `E3`, `E5`, `D3`, `D4`, `D5` | يطبق نمط الحماية في `D4`، ويتحكم في الأقفال، ويتحقق من صلاحية رمز الضيف في `D3`. |
| **`4.0` Monitor Hazards &amp; Intrusion**<br/>*(مراقبة المخاطر والتسلل)* | `UC-08`, `UC-09` | `4.1` Collect &amp; Filter Sensor Data · `4.2` Evaluate Thresholds &amp; Armed Zones · `4.3` Cross-Verify &amp; Confirm Event | `E4`, `D2`, `D4`, `→ 5.0` | يصفي قراءات الحساسات ويقارنها بعتبات `D2` وحالة `D4` ثم يتحقق تقاطعياً قبل تمرير الخطر إلى `5.0`. |
| **`5.0` Execute Mitigation &amp; Alerts**<br/>*(تنفيذ الحماية والتنبيهات)* | `UC-10` | `5.1` Build Response Plan · `5.2` Activate Local Countermeasures ($<500\text{ ms}$) · `5.3` Send Multi-Channel Alerts ($<2\text{ s}$) · `5.4` Dispatch Responder &amp; Record | `E1`, `E2`, `E5`, `E6`, `D2`, `D5` | يطلق الإجراءات المحلية الفورية والتنبيهات متعددة القنوات واستدعاء الطوارئ ويوثق الحادث. |
| **`6.0` Verify Live Video**<br/>*(التحقق بالفيديو المباشر)* | `UC-11` | `6.1` Open Camera Session · `6.2` Capture Snapshot · `6.3` Stream Encrypted Video | `E1`, `E2`, `E4`, `D5`, `← 5.0` | يفتح جلسة كاميرا مشفرة عند التنبيه أو الطلب ويلتقط صورة في `D5` ثم يبث الفيديو المباشر. |
| **`7.0` Audit &amp; Diagnostics**<br/>*(التدقيق والتشخيص)* | `UC-12` | `7.1` Ping &amp; Check Sensors · `7.2` Detect Faults &amp; Notify · `7.3` Record &amp; Retrieve Logs | `E1`, `E4`, `E6`, `D5` | يفحص اتصال وبطاريات الحساسات دورياً، وينبّه عن الأعطال، ويتيح استرجاع السجلات من `D5`. |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
