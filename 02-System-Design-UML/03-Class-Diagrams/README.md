<div align="center">
  <h1>🏛️ UML Class Diagrams Suite (مخططات الفئات المعمارية)</h1>
  <h3>SafeHome — 13 Object-Oriented Models (<code>CM-02</code>–<code>CM-14</code>) &amp; Integrated Architecture</h3>
  <p>
    <img src="https://img.shields.io/badge/UML%202.5-Class%20Diagrams-purple" alt="UML 2.5 Class Diagrams" />
    <img src="https://img.shields.io/badge/Models-CM--02%20to%20CM--14%20(13)-blue" alt="13 Class Models" />
    <img src="https://img.shields.io/badge/Integrated-18%20Core%20Classes-00C7B7" alt="18 Core Classes" />
    <img src="https://img.shields.io/badge/Decks-v1%20(20%E2%80%9332)%20%7C%20v2%20(25%E2%80%9338)-orange" alt="Slides Reference" />
  </p>
  <p>
    <a href="../../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This directory indexes all **13 UML 2.5 Class Models (`CM-02`–`CM-14`)** defining SafeHome's object-oriented domain, RBAC security hierarchy, IoT sensor/actuator abstractions, telemetry pipeline, alerting chain, and immutable audit architecture—culminating in the **integrated 18-class system diagram (`CM-14`)**.  
> **AR:** يوثق هذا المجلد **13 نموذجاً لمخططات الفئات وفق UML 2.5 (`CM-02`–`CM-14`)** التي تغطي الكيانات الأساسية، هرمية الصلاحيات (`RBAC`)، تجريد الحساسات والمشغلات، خط معالجة البيانات، الإشعارات، وسجل التدقيق—انتهاءً بالمخطط المعماري المتكامل (`CM-14`).

---

## 🔗 1. Five Core UML Relationship Patterns (أنماط العلاقات الخمسة — `CM-13`)

| Pattern (نمط العلاقة) | Notation (الرمز) | SafeHome Example (EN) | التوضيح الهندسي بالعربية |
| :--- | :---: | :--- | :--- |
| **Association**<br/>*(ارتباط)* | `──` | `User` communicates with `SecurityController` | علاقة تعاون مباشر مع تحديد التعددية (`1..*`). |
| **Aggregation**<br/>*(تجميع ضعيف)* | `◇──` | `Zone ◇── Camera` / `Home ◇── CentralIoTHub` | جزء مستقل يمكن أن يبقى موجوداً عند حذف الكل. |
| **Composition**<br/>*(تركيب قوي)* | `◆──` | `Home ◆── Zone` / `Zone ◆── Sensor` | امتلاك كامل لدورة الحياة؛ حذف الكل يحذف الجزء تلقائياً. |
| **Generalization**<br/>*(توريث)* | `◁──` | `SmokeSensor`, `GasSensor` inherit `Sensor` | توريث الخصائص والدوال من فئة مجردة إلى فئات فرعية متخصصة. |
| **Dependency**<br/>*(اعتماد مؤقت)* | `«use» ┈┈>` | `HazardDetector ┈┈> SensorReading` | استخدام مؤقت لكائن آخر داخل معالجة أو دالة دون امتلاكه. |

---

## 📚 2. Complete Class Models Catalog (فهرس مخططات الفئات — `CM-02`–`CM-14`)

| Model ID | Model Title (عنوان النموذج) | Core Classes &amp; Relationships (EN) | الوصف المعماري بالعربية | Slides (v1 / v2) |
| :---: | :--- | :--- | :--- | :---: |
| **`CM-02`** | **Core Domain Architecture**<br/>*(البنية الأساسية للنطاق)* | `User`, `Home`, `Zone`, `Sensor`, `Actuator` containment hierarchy. | يحدد الهيكل الرئيسي للمنزل والمناطق والأجهزة المرتبطة بها. | 20 / 26 |
| **`CM-03`** | **User Roles &amp; Inheritance**<br/>*(هرمية أدوار المستخدمين)* | `User` base generalized to `Homeowner`, `FamilyMember`, `Guest`, `SystemAdmin`. | يوضح علاقة التوريث بين المستخدم العام والأدوار الأربعة المتخصصة. | 21 / 27 |
| **`CM-04`** | **RBAC &amp; Guest PIN Access**<br/>*(الصلاحيات ورمز الضيف)* | `Role`, `User`, `TemporaryAccess` with time-bound PIN validation. | يربط المستخدم بدوره وصلاحيات الوصول المؤقت المحددة بالوقت. | 22 / 28 |
| **`CM-05`** | **Sensor Specializations**<br/>*(تخصصات الحساسات)* | Abstract `Sensor` + 5 concrete subclasses (Smoke, Heat, Gas, Water, PIR/Contact). | تجريد موحد لكل الحساسات يسهل التوسع حتى $50$ جهازاً جديداً. | 23 / 29 |
| **`CM-06`** | **Hardware Actuators**<br/>*(المشغلات التنفيذية)* | Abstract `Actuator` + Gas Valve, Power Relay, Sprinkler, Siren, Smart Lock. | يوحد واجهة أوامر الإيقاف والحماية الفورية ($<500\text{ ms}$). | 24 / 30 |
| **`CM-07`** | **Zone Surveillance**<br/>*(مراقبة المناطق بالكاميرا)* | `Home`, `Zone`, `Sensor`, `Camera` encrypted live-stream &amp; snapshot link. | يربط كل منطقة سكنية بحساساتها وكاميرتها للتحقق البصري. | 25 / 31 |
| **`CM-08`** | **Security Profiles**<br/>*(أنماط الحماية)* | `SecurityMode`, `SecurityController`, `Zone` arming state rules. | يدير التبديل بين أنماط `Disarmed`, `Home`, `Away`, و`Night`. | 26 / 32 |
| **`CM-09`** | **Telemetry Pipeline**<br/>*(خط معالجة القراءات)* | Linear 4-stage pipeline: `Sensor → SensorReading → HazardDetector → HazardIncident`. | يحوّل القراءة الخام إلى حدث خطر مؤكَّد بعد التحقق المتقاطع. | 27 / 33 |
| **`CM-10`** | **Mitigation &amp; Dispatch**<br/>*(الاستجابة واستدعاء الطوارئ)* | `ResponseController`, `Actuator`, `EmergencyResponder` dispatch orchestration. | يربط حادث الخطر بتشغيل المشغلات المحلية وإخطار جهات الطوارئ. | 28 / 34 |
| **`CM-11`** | **Multi-Channel Alerting**<br/>*(الإشعارات متعددة القنوات)* | `NotificationService` dispatching over Push, SMS, and Email channels ($<2\text{ s}$). | يدير إرسال التنبيهات اللحظية لكل المستلمين المصرح لهم. | 29 / 35 |
| **`CM-12`** | **Audit &amp; Diagnostics**<br/>*(سجل التدقيق والتشخيص)* | `SystemEvent`, append-only `AuditLog`, and periodic sensor health checks. | يضمن حفظ سجل غير قابل للتعديل ومتابعة الأعطال والبطارية. | 30 / 36 |
| **`CM-13`** | **UML Notation Reference**<br/>*(مرجع رموز UML)* | Standard UML 2.5 arrowheads for all 5 relationship patterns used in SafeHome. | دليل بصري سريع لمراجعة صحة جميع الأسهم والعلاقات في المشروع. | 31 / 37 |
| **`CM-14`** | **Integrated Architecture**<br/>*(المخطط المعماري المتكامل)* | Complete 18-class, 3-tier SafeHome architecture integrating all sub-models. | يجمع النظام بالكامل في مخطط فئات واحد مترابط ومتوازن. | 32 / 38 |

---

## 🧬 3. Integrated SafeHome Class Diagram (المخطط المعماري المتكامل — Mermaid)

```mermaid
classDiagram
    class Role {
        +roleId: String
        +name: String
        +permissions: List
    }
    class User {
        +userId: String
        +email: String
        +passwordHash: String
        +verify2FA(otp): Boolean
    }
    class TemporaryAccess {
        +pinHash: String
        +validFrom: DateTime
        +validUntil: DateTime
        +isValidWindow(now): Boolean
    }
    class Home {
        +homeId: String
        +address: String
    }
    class Zone {
        +zoneId: String
        +name: String
        +armed: Boolean
    }
    class Camera {
        +cameraId: String
        +streamUrlEncrypted: String
        +captureSnapshot(): Image
    }
    class SecurityMode {
        +modeName: String
        +perimeterArmed: Boolean
        +indoorPirArmed: Boolean
    }
    class SecurityController {
        +setMode(mode): void
        +validateDoorAccess(): Boolean
    }
    class Sensor {
        <<abstract>>
        +sensorId: String
        +batteryPct: Float
        +online: Boolean
        +readTelemetry(): SensorReading
    }
    class SensorReading {
        +readingId: String
        +value: Float
        +timestamp: DateTime
    }
    class HazardDetector {
        +crossVerify(): Boolean
        +evaluateThreshold(): Boolean
    }
    class HazardIncident {
        +incidentId: String
        +hazardType: String
        +severity: String
        +status: String
    }
    class ResponseController {
        +executeMitigation(): void
        +dispatchEmergency(): void
    }
    class Actuator {
        <<abstract>>
        +actuatorId: String
        +state: String
        +engage(): void
        +reset(): void
    }
    class NotificationService {
        +sendPushSMSAndEmail(): void
    }
    class SystemEvent {
        +eventId: String
        +eventType: String
        +timestamp: DateTime
    }
    class AuditLog {
        +appendImmutable(event): void
        +queryLogs(): List
    }

    Role "1" <-- "*" User : assigned
    User "1" --> "*" TemporaryAccess : issues
    Home *-- Zone
    Zone o-- Camera
    Zone *-- Sensor
    Zone *-- Actuator
    SecurityController --> SecurityMode
    SecurityController --> Zone
    Sensor --> SensorReading : emits
    HazardDetector ..> SensorReading : «use»
    HazardDetector --> HazardIncident : creates
    ResponseController --> HazardIncident : handles
    ResponseController --> Actuator : <500ms
    ResponseController --> NotificationService : <2s
    ResponseController --> SystemEvent : emits
    AuditLog *-- SystemEvent
```

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
