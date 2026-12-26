<div align="center">
  <h1>⚠️ Safety-Critical Risk Analysis &amp; Mitigation Matrix (تحليل المخاطر وخطة المعالجة)</h1>
  <h3>SafeHome — Environmental, Security, Availability &amp; Access Risks</h3>
  <p>
    <img src="https://img.shields.io/badge/Safety--Critical-9%20Core%20Risks-red" alt="9 Core Risks" />
    <img src="https://img.shields.io/badge/False%20Alarm%20Target-%3C1%25-brightgreen" alt="False Alarm Target" />
    <img src="https://img.shields.io/badge/Uptime%20Target-99.9%25-blue" alt="Uptime Target" />
    <img src="https://img.shields.io/badge/Local%20Fail--Safe-%3C500ms-00C7B7" alt="Local Fail-Safe" />
  </p>
  <p>
    <a href="../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This document presents the **safety-critical Risk & Mitigation Matrix** for **Safety Home System (SafeHome)**, mapping environmental hazards, perimeter threats, power/network failures, and cybersecurity risks to concrete automated countermeasures and SRS requirements (`FR-01`–`FR-10`, `NFR-01`–`NFR-07`).  
> **AR:** تقدم هذه الوثيقة **مصفوفة تحليل المخاطر الحرجة وخطط المعالجة** لنظام **Safety Home (SafeHome)**، مع ربط المخاطر البيئية والأمنية وانقطاعات الكهرباء والشبكة ومخاطر الأمان السيبراني بالإجراءات الآلية الوقائية ومتطلبات النظام (`FR-01`–`FR-10`, `NFR-01`–`NFR-07`).

---

## 🛡️ 1. Risk &amp; Mitigation Matrix (مصفوفة المخاطر وخطط المعالجة)

| Risk ID | Hazard / Risk (المخاطرة) | Likelihood | Severity | Automated &amp; Architectural Mitigation (EN) | خطة المعالجة والوقاية بالعربية | Mapped Req. |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: |
| **`R-01`** | **LPG / CO Gas Leak**<br/>*(تسرب غاز LPG/CO)* | Medium | **Critical** | Trigger solenoid gas shutoff valve &amp; cut non-essential power in $<500\text{ ms}$; sound local siren; send alerts in $<2\text{ s}$ (`10% LEL` threshold). | إغلاق محبس الغاز وفصل الكهرباء غير الأساسية في $<500\text{ ms}$، وتشغيل السرينة، وإرسال تنبيهات خلال $<2\text{ s}$ عند تجاوز `10% LEL`. | `FR-02`, `FR-04`, `FR-05`, `NFR-01` |
| **`R-02`** | **Fire / Heat Spike ($>57^\circ\text{C}$)**<br/>*(حريق أو ارتفاع حرارة مفاجئ)* | Low | **Critical** | Cross-verify smoke + heat sensors; activate sprinklers, siren &amp; unlock smart exit doors automatically; dispatch emergency responder. | التحقق المتقاطع بين الدخان والحرارة؛ تشغيل الرشاشات والسرينة وفتح مخارج الطوارئ آلياً واستدعاء الطوارئ فوراً. | `FR-02`, `FR-04`, `NFR-01`, `NFR-06` |
| **`R-03`** | **Water Flood / Pipe Leak**<br/>*(تسرب مياه أو فيضان)* | Medium | High | Detect standing water continuously, isolate affected zone alert, notify residents immediately, and record immutable incident log. | رصد تسرب المياه باستمرار، إرسال تنبيه فوري بمكان التسرب، وتوثيق الحادث في سجل التدقيق. | `FR-02`, `FR-05`, `FR-09` |
| **`R-04`** | **Perimeter Intrusion**<br/>*(تسلل أو اختراق المحيط)* | Medium | **Critical** | Monitor door/window magnetic contacts &amp; PIR motion when armed; trigger snapshot + encrypted live camera feed (`UC-11`) and siren. | مراقبة الأبواب والنوافذ وحساسات الحركة عند التسليح مع التقاط صورة وبث فيديو مشفر وتشغيل الإنذار. | `FR-03`, `FR-07`, `FR-08` |
| **`R-05`** | **Power / Wi-Fi Outage**<br/>*(انقطاع الكهرباء أو الإنترنت)* | Medium | High | Seamless failover to **backup battery** on Central Edge Hub; continue offline local detection &amp; mitigation ($99.9\%$ uptime target). | التحول التلقائي للبطارية الاحتياطية في المحور المحلي لاستمرار الرصد والحماية دون إنترنت ($99.9\%$ إتاحة). | `NFR-02` |
| **`R-06`** | **False Alarm Escalation**<br/>*(الإنذارات الكاذبة)* | Medium | Medium | Noise filtering + multi-sensor cross-verification (e.g., smoke AND heat) plus live camera confirmation before dispatch ($<1\%$ rate). | تصفية الضوضاء والتحقق المتقاطع بين أكثر من حساس مع تأكيد الكاميرا للحفاظ على نسبة خطأ أقل من $1\%$. | `FR-07`, `NFR-06` |
| **`R-07`** | **Unauthorized Access / Brute Force**<br/>*(دخول غير مصرح / تخمين كلمة المرور)* | Medium | **Critical** | Enforce hashed passwords, **2FA OTP**, **RBAC**, `TLS 1.3 / AES-256` encryption, and **3-attempt lockout** with audit logging. | تشفير كلمات المرور والمصادقة الثنائية والصلاحيات وتشفير الاتصال مع قفل الحساب بعد 3 محاولات فاشلة وتوثيقها. | `FR-01`, `FR-09`, `NFR-03` |
| **`R-08`** | **Expired / Reused Guest PIN**<br/>*(استخدام رمز ضيف منتهي)* | Low | High | Store hashed 6-digit PINs with strict start/end window checks on the keypad; reject &amp; log expired or revoked codes immediately. | فحص النافذة الزمنية لكل رمز ضيف مؤقت مشفر ورفض وتسجيل أي رمز منتهي أو ملغى فوراً. | `FR-06`, `FR-09` |
| **`R-09`** | **Offline / Low-Battery Sensor**<br/>*(انقطاع حساس أو ضعف بطاريته)* | High | Medium | Periodic heartbeat diagnostics (`HealthTelemetry`) flag offline or low-battery nodes and notify Homeowner/Admin proactively. | فحص دوري لحالة اتصال وبطاريات جميع الحساسات وإرسال تنبيه استباقي عند أي عطل أو ضعف بطارية. | `FR-10`, `NFR-02` |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
