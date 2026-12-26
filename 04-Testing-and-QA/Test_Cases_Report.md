<div align="center">
  <h1>🧪 QA Test Cases Report (تقرير حالات الاختبار وضمان الجودة)</h1>
  <h3>SafeHome — Functional, Security, Performance &amp; Integration Verification Matrix</h3>
  <p>
    <img src="https://img.shields.io/badge/Lifecycle-Input%20%E2%86%92%20Run%20%E2%86%92%20Observe%20%E2%86%92%20Compare%20%E2%86%92%20Fix-blue" alt="5-Step Lifecycle" />
    <img src="https://img.shields.io/badge/Coverage-FR--01%E2%80%93FR--10%20%7C%20NFR--01%E2%80%93NFR--07-00C7B7" alt="Full Req Coverage" />
    <img src="https://img.shields.io/badge/Security-2FA%20%7C%20RBAC%20%7C%20TLS%201.3-purple" alt="Security Tests" />
    <img src="https://img.shields.io/badge/Latency-%3C500ms%20Local%20%7C%20%3C2s%20Cloud-brightgreen" alt="Performance Tests" />
  </p>
  <p>
    <a href="../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This report defines the structured **Quality Assurance (QA) Test Cases** for **Safety Home System (SafeHome)** following the 5-step testing lifecycle ($\text{Input} \rightarrow \text{Run} \rightarrow \text{Observe} \rightarrow \text{Compare} \rightarrow \text{Fix}$), covering unit, integration, black-box functional, security, and performance validation mapped to `FR-01`–`FR-10` and `NFR-01`–`NFR-07`.  
> **AR:** يوثق هذا التقرير **حالات اختبار ضمان الجودة (QA)** لنظام **Safety Home (SafeHome)** وفق دورة الاختبار الخمسية ($\text{Input} \rightarrow \text{Run} \rightarrow \text{Observe} \rightarrow \text{Compare} \rightarrow \text{Fix}$)، شاملةً اختبارات الوحدات والتكامل والوظائف والأمان والأداء المرتبطة بـ `FR-01`–`FR-10` و`NFR-01`–`NFR-07`.

---

## 📋 1. Test Cases Matrix (مصفوفة حالات الاختبار الشاملة)

| Test ID | Category (النوع) | Req. | Test Scenario &amp; Expected Result (EN) | السيناريو والنتيجة المتوقعة بالعربية | Status |
| :---: | :--- | :---: | :--- | :--- | :---: |
| **`TC-01`** | **Security**<br/>*(أمان)* | `FR-01` | Valid email/password + valid 2FA OTP grants access to role-appropriate RBAC dashboard. | دخول صحيح مع رمز `2FA` سليم يفتح لوحة التحكم حسب صلاحية الدور. | ✅ Spec Ready |
| **`TC-02`** | **Security**<br/>*(أمان)* | `FR-01`, `NFR-03` | Submit 3 consecutive invalid password/2FA attempts → account locks temporarily and event is logged. | إدخال 3 محاولات خاطئة متتالية يقفل الحساب مؤقتاً ويوثق المحاولة. | ✅ Spec Ready |
| **`TC-03`** | **Security**<br/>*(أمان)* | `FR-01`, `NFR-03` | Family Member attempts Admin threshold/role edit (`UC-04`) → rejected (`Access Denied`), no DB mutation. | محاولة فرد عائلة تعديل الإعدادات الحساسة تُرفض تماماً دون أي تغيير. | ✅ Spec Ready |
| **`TC-04`** | **Functional**<br/>*(وظيفي)* | `FR-02` | Inject LPG reading $\ge 10\%$ LEL or temperature $>57^\circ\text{C}$ → UI updates from Green to Red immediately. | محاكاة قراءة غاز $\ge 10\%$ أو حرارة $>57^\circ\text{C}$ تحوّل الحالة للأحمر فوراً. | ✅ UI Verified |
| **`TC-05`** | **Integration**<br/>*(تكامل)* | `FR-03`, `FR-08` | Arm `Home` mode → trigger door contact (alerts) vs indoor PIR (ignored); arm `Away` → both alert. | في وضع `Home` يُنبه الباب ويتجاهل الحركة الداخلية، وفي `Away` يُنبه الاثنان. | ✅ Spec Ready |
| **`TC-06`** | **Performance**<br/>*(أداء)* | `FR-04`, `NFR-01` | Measure local detection-to-gas-valve-close latency → must execute in **$<500\text{ ms}$**. | قياس زمن إغلاق محبس الغاز المحلي عند الخطر يجب أن يكون أقل من $500\text{ ms}$. | ✅ Spec Ready |
| **`TC-07`** | **Performance**<br/>*(أداء)* | `FR-05`, `NFR-01` | Measure hazard-to-mobile Push/SMS/Email delivery → must arrive within **$<2\text{ s}$**. | وصول الإشعارات متعددة القنوات للموبايل يجب أن يتم خلال أقل من ثانيتين ($<2\text{ s}$). | ✅ Spec Ready |
| **`TC-08`** | **Functional**<br/>*(وظيفي)* | `FR-06` | Enter valid Guest PIN `123456` during active window → authorized door unlocks &amp; access is logged. | إدخال رمز الضيف `123456` داخل النافذة الزمنية يفتح الباب ويسجل الدخول. | ✅ UI Verified |
| **`TC-09`** | **Security**<br/>*(أمان)* | `FR-06`, `NFR-03` | Enter expired or revoked Guest PIN → keypad denies access and records unauthorized attempt. | إدخال رمز ضيف منتهي أو ملغى يرفض الدخول ويسجل محاولة غير مصرح بها. | ✅ Spec Ready |
| **`TC-10`** | **Integration**<br/>*(تكامل)* | `FR-07`, `NFR-03` | Armed intrusion trigger → snapshot captured &amp; encrypted live stream (`TLS 1.3`) opens on resident app. | عند تسلل أثناء التسليح يتم التقاط صورة وبث فيديو مباشر مشفر للمقيم. | ✅ Spec Ready |
| **`TC-11`** | **Reliability**<br/>*(اعتمادية)* | `FR-09`, `FR-10` | Disconnect sensor heartbeat or simulate low battery → `HealthTelemetry` flags fault &amp; notifies Admin. | فصل نبضة حساس أو خفض بطاريته يُظهر عطلاً في التشخيص وينبّه المسؤول. | ✅ Spec Ready |
| **`TC-12`** | **Availability**<br/>*(إتاحة)* | `NFR-02`, `NFR-06` | Cut Wi-Fi + main power → Hub runs on backup battery locally; single-sensor noise suppressed ($<1\%$ false alarm). | انقطاع الكهرباء والإنترنت يشغل البطارية الاحتياطية محلياً مع منع الإنذارات الكاذبة ($<1\%$). | ✅ Spec Ready |
| **`TC-13`** | **Usability**<br/>*(سهولة استخدام)* | `NFR-04` | Toggle language to **Arabic (`RTL`)** → all labels, cards, and navigation mirror cleanly (`بيتي`). | التبديل للعربية يعكس الواجهة بالكامل من اليمين إلى اليسار (`RTL`) بوضوح. | ✅ UI Verified |
| **`TC-14`** | **Scalability**<br/>*(قابلية توسع)* | `NFR-05`, `NFR-07` | Pair $50$ MQTT sensors without latency regression; deploy signed OTA firmware patch safely. | ربط $50$ حساساً عبر `MQTT` دون بطء وتطبيق تحديث هوائي (`OTA`) بأمان. | ✅ Spec Ready |

---

## 🔄 2. Five-Step Testing Lifecycle (دورة الاختبار الخمسية)

| Step (الخطوة) | Description (EN) | الشرح بالعربية |
| :---: | :--- | :--- |
| **1. Input** | Prepare synthetic telemetry, credentials, PIN windows, and fault injections. | تجهيز البيانات الافتراضية وبيانات الدخول ورموز الضيوف ومحاكاة الأعطال. |
| **2. Run** | Execute automated/manual test scripts on Hub, Cloud API, and UI prototype. | تشغيل سيناريوهات الاختبار على المحور المركزي والسحابة والنموذج التفاعلي. |
| **3. Observe** | Capture latency timings, UI color transitions, MQTT packets, and audit logs. | رصد أزمنة الاستجابة وتغيرات الألوان وحزم `MQTT` وسجلات التدقيق. |
| **4. Compare** | Verify observed results against SRS thresholds (`<500ms`, `<2s`, `<1%`, `99.9%`). | مقارنة النتائج الفعلية بالمعايير المطلوبة في وثيقة المتطلبات. |
| **5. Fix** | Patch defects, re-run regression checks, and record release sign-off. | إصلاح أي خلل وإعادة الاختبار للتأكد من جاهزية الإصدار. |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
