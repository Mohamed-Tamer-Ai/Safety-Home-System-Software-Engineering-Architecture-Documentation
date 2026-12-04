<div align="center">
<img width="1254" height="1254" alt="image" src="https://github.com/user-attachments/assets/d5d2e4ad-54e2-455c-9f08-e8c142fe256d" />
</div>

<div align="center">
  <img width="822" height="711" alt="Safety Home System" src="https://github.com/user-attachments/assets/fcb4402e-3c98-46aa-9a4a-b676980ef016" />
</div>

# 🏠 Safety Home System (SafeHome) | Software Engineering & Architecture Documentation

[![Platform](https://img.shields.io/badge/Architecture-IoT%20Edge%20Hub%20%7C%20MQTT%20%7C%20Web%20%26%20Mobile-blue)](#)
[![Security](https://img.shields.io/badge/Security-RBAC%20%7C%202FA%20%7C%20TLS%201.3%20%26%20AES--256-00C7B7)](#)
[![UML](https://img.shields.io/badge/UML%202.5-Use%20Case%20%7C%20Class%20%7C%207%20Activity%20Diagrams-purple)](#)
[![Performance](https://img.shields.io/badge/Latency-Local%20%3C500ms%20%7C%20Cloud%20%3C2s-brightgreen)](#)
[![Demo Video](https://img.shields.io/badge/Demo%20Video-Google%20Drive-red?logo=googledrive)](https://drive.google.com/drive/folders/1nKRErAWIuAQnNqOH6BSLMFKVWASHBSAZ)
[![Course](https://img.shields.io/badge/Course-Software%20Engineering%20(BFCAI)-orange)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **EN:** **Safety Home (SafeHome)** is an integrated, IoT-enabled web and mobile platform designed to transform traditional residences into proactive, intelligent, and secure living environments. The system continuously monitors critical environmental and physical parameters—including **smoke, fire, rapid heat spikes, toxic/flammable gas leaks (LPG/CO), water flooding, and unauthorized intrusions**—executing automated local countermeasures in under $500\text{ ms}$ while dispatching multi-channel alerts within $2\text{ s}$. Access is strictly governed by **Role-Based Access Control (RBAC)** and **Two-Factor Authentication (2FA)**, with **TLS 1.3 / AES-256** end-to-end encryption and immutable audit logging, targeting a $90\%$ **reduction in emergency response latency**.  
> **AR:** **Safety Home (SafeHome)** هو منصة متكاملة لإنترنت الأشياء (ويب وموبايل) تهدف إلى تحويل المنازل التقليدية إلى بيئات ذكية وآمنة واستباقية. يراقب النظام باستمرار المؤشرات البيئية والأمنية الحرجة—بما في ذلك **الدخان، الحرائق، ارتفاع الحرارة المفاجئ، تسريبات الغازات السامة والقابلة للاشتعال (LPG/CO)، تسرب المياه، ومحاولات التسلل غير المصرح بها**—وينفذ إجراءات حماية محلية آلية في أقل من $500\text{ ms}$ مع إرسال تنبيهات متعددة القنوات خلال ثانيتين ($2\text{ s}$)، وذلك تحت حماية **التحكم في الصلاحيات حسب الدور (RBAC)** و**المصادقة الثنائية (2FA)** وتشفير **TLS 1.3 / AES-256** وسجل تدقيق غير قابل للتعديل، بهدف **تقليل زمن الاستجابة للطوارئ بنسبة** $90\%$.

🎓 **Academic Supervision (الإشراف الأكاديمي):**
- **Course Instructor (أستاذ المادة):** **Dr. Ahmed Yousry (د. أحمد يسري)**
- **Teaching Assistant (المعيدة المشرفة):** **Eng. Sohila Amr (م. سهيلة عمرو)**
- **Institution (الكلية):** Faculty of Computers and Artificial Intelligence — Benha University (BFCAI) • *Third Year (Artificial Intelligence Department)*

📌 **Current Deliverable Milestone (التسليم الحالي — Team #5):**
- ✅ **Completed & Verified:** Project Scope, Problem Statement, Objectives, RBAC Stakeholders, **10 Functional Requirements**, **7 Quantifiable Non-Functional Requirements**, **System Use Case Diagram + 12 Detailed Scenarios (`UC-01` to `UC-12`)**, **UML Class Diagram**, and **7 Verified UML Activity Diagrams (`Activity 1` to `Activity 7`)**.
- 🔄 **Next Sprint (Upcoming):** UML Sequence Diagrams (Section 5) & Refinement.

🔗 **Quick Project Links (روابط المشروع السريعة):**
- 💻 **Documentation Repository (مستودع التوثيق الهندسي):** [Safety-Home-System-Software-Engineering-Architecture-Documentation](https://github.com/Mohamed-Tamer-Ai/Safety-Home-System-Software-Engineering-Architecture-Documentation)
- 🎥 **Project Documentation Demo Video (فيديو شرح وتوثيق المشروع):** [Watch Demo Walkthrough on Google Drive](https://drive.google.com/drive/folders/1nKRErAWIuAQnNqOH6BSLMFKVWASHBSAZ)
- 🌐 **Live Product Landing Page (صفحة الويب التعريفية):** [Safety Home Web Portal](https://github.com/mooaz-ebrahiem/safety_home)
- 📸 **Official Instagram Page (صفحة إنستجرام الرسمية):** [@safety.home.eg](https://www.instagram.com/safety.home.eg/)

---

## 📑 Table of Contents (فهرس المحتويات)
1. [Project Overview, Problem Statement & Objectives (نظرة عامة، المشكلة، والأهداف)](#-1-project-overview-problem-statement--objectives-نظرة-عامة-المشكلة-والأهداف)
2. [System Users & Stakeholders — RBAC (مستخدمو النظام وصلاحياتهم)](#-2-system-users--stakeholders--rbac-مستخدمو-النظام-وصلاحياتهم)
3. [System Architecture & Technology Stack (البنية المعمارية والتقنيات)](#-3-system-architecture--technology-stack-البنية-المعمارية-والتقنيات)
4. [Requirements Engineering — 10 FRs & 7 NFRs (هندسة المتطلبات)](#-4-requirements-engineering--10-frs--7-nfrs-هندسة-المتطلبات)
5. [UML Use Case Model & 12 Detailed Scenarios (مخطط وجداول حالات الاستخدام)](#-5-uml-use-case-model--12-detailed-scenarios-مخطط-وجداول-حالات-الاستخدام)
6. [UML Class Diagram — Domain & Architecture Model (مخطط الفئات والكيانات)](#-6-uml-class-diagram--domain--architecture-model-مخطط-الفئات-والكيانات)
7. [UML Activity Diagrams Suite — 7 Verified Workflows (مخططات الأنشطة السبعة)](#-7-uml-activity-diagrams-suite--7-verified-workflows-مخططات-الأنشطة-السبعة)
8. [Software Engineering Artifacts & Repository Structure (هيكل المستودع والمخرجات)](#-8-software-engineering-artifacts--repository-structure-هيكل-المستودع-والمخرجات)
9. [Course References & Section Drives (مصادر ودرايف سكاشن المادة)](#-9-course-references--section-drives-مصادر-ودرايف-سكاشن-المادة)
10. [Project Team — Team #5 (أعضاء الفريق)](#-10-project-team--team-5-أعضاء-الفريق)
11. [License (الترخيص)](#-11-license-الترخيص)

---

## 📌 1. Project Overview, Problem Statement & Objectives (نظرة عامة، المشكلة، والأهداف)

<div align="center">
  <b>Requirements Analysis ➔ Design & UML Modeling ➔ Implementation ➔ Testing ➔ Maintenance (OTA)</b>
</div>

### 1.1 Problem Statement (مشكلة البحث والنظام)
*Conventional residential properties rely heavily on passive, disconnected, or manual safety measures, exposing families to life-threatening emergencies, severe property loss, and constant psychological anxiety when homes are unattended:*

| # | Key Problem (المشكلة) | English Analysis | التحليل بالعربية |
| :-: | :--- | :--- | :--- |
| **1** | **Delayed Hazard Detection**<br/>*(تأخر اكتشاف المخاطر)* | Fires, gas leaks, and electrical short circuits often go unnoticed until they escalate into catastrophic damage, especially while residents are asleep or away. | غالباً لا يتم ملاحظة الحرائق وتسريبات الغاز والماس الكهربائي إلا بعد تفاقمها لخسائر كارثية، خاصة أثناء النوم أو غياب أهل المنزل. |
| **2** | **Lack of Automated Mitigation**<br/>*(غياب التدخل الوقائي الآلي)* | Traditional alarms only make local noise; they do not execute automated actions (such as cutting off gas or electricity) to stop hazards at their source. | تقتصر أجهزة الإنذار التقليدية على إصدار صوت محلي فقط دون اتخاذ إجراءات تلقائية (مثل غلق الغاز أو فصل الكهرباء) لإيقاف الخطر من مصدره. |
| **3** | **Vulnerability to Intrusions**<br/>*(الضعف أمام محاولات التسلل)* | Standard locks and non-connected cameras cannot actively alert homeowners in real time or log unauthorized access attempts remotely. | لا تستطيع الأقفال التقليدية والكاميرات غير المتصلة تنبيه صاحب المنزل لحظياً أو تسجيل محاولات الدخول غير المصرح بها عن بُعد. |
| **4** | **Fragmented Monitoring**<br/>*(تشتت المراقبة والتحكم)* | Using standalone devices (separate camera app, smart lock app, and basic smoke detector) creates fragmented control with no centralized dashboard. | الاعتماد على أجهزة منفصلة (تطبيق للكاميرا، وتطبيق للقفل، وحساس دخان منفصل) يؤدي إلى تشتت التحكم لغياب لوحة تحكم موحدة. |
| **5** | **Absence of Historical Data & Analytics**<br/>*(غياب السجلات التاريخية والتحليلات)* | Traditional setups provide no logs of past anomalies, sensor health, or security breaches, making insurance claims and safety audits difficult. | لا توفر الأنظمة التقليدية سجلات للحوادث السابقة أو حالة الحساسات أو الاختراقات الأمنية، مما يصعّب عمليات التدقيق الأمني ومطالبات التأمين. |

### 1.2 Project Objectives (أهداف المشروع)
- **General Objective (الهدف العام):** Design, develop, and deploy a reliable, secure, and user-friendly Smart Safety Home System integrating environmental hazard detection, intrusion prevention, automated emergency mitigation, and remote real-time monitoring into a single unified platform.

| # | Specific Objective (الهدف التفصيلي) | English Specification | التوصيف بالعربية |
| :-: | :--- | :--- | :--- |
| **1** | **🔥 Early Multi-Hazard Detection**<br/>*(الرصد المبكر متعدد المخاطر)* | Continuously monitor indoor environments for smoke, rapid temperature spikes, flammable/toxic gases (`LPG/CO`), and water leaks with high accuracy. | المراقبة المستمرة للبيئة الداخلية لرصد الدخان، الارتفاع المفاجئ في الحرارة، الغازات السامة والقابلة للاشتعال (`LPG/CO`)، وتسربات المياه بدقة عالية. |
| **2** | **⚡ Automated Emergency Response**<br/>*(الاستجابة الآلية الفورية)* | Program hardware-level countermeasures (activating sirens, closing solenoid gas valves, cutting non-essential power, activating sprinklers, unlocking emergency exits) within milliseconds. | برمجة استجابات هاردوير فورية (تشغيل السرينة، غلق محبس الغاز، فصل الكهرباء غير الأساسية، تشغيل الرشاشات، وفتح مخارج الطوارئ) في أجزاء من الثانية. |
| **3** | **📲 Real-Time Multi-Channel Alerting**<br/>*(التنبيه اللحظي متعدد القنوات)* | Deliver instant push notifications, SMS alerts, email warnings, and automated distress calls to homeowners and emergency contacts/responders. | إرسال إشعارات فورية (`Push`)، رسائل نصية (`SMS`)، بريد إلكتروني، وإشارات استغاثة آلية لأصحاب المنزل وجهات الطوارئ. |
| **4** | **📱 Centralized Remote Control & Surveillance**<br/>*(التحكم المركزي والمراقبة الحية)* | Enable residents to arm/disarm security zones, lock/unlock smart doors, manage guest PINs, and view live camera feeds via a unified mobile/web dashboard. | تمكين السكان من تفعيل/إلغاء أنماط الحماية، التحكم في الأقفال الذكية، ومشاهدة البث المباشر للكاميرات من أي مكان عبر لوحة تحكم موحدة. |
| **5** | **🧾 Comprehensive Audit & Event Logging**<br/>*(سجل التدقيق والأحداث الشامل)* | Maintain a searchable, immutable, time-stamped database of all sensor readings, alerts, diagnostics, and user access logs. | الاحتفاظ بقاعدة بيانات قابلة للبحث ومختومة بالوقت وغير قابلة للتعديل لجميع قراءات الحساسات والتنبيهات وسجلات الدخول للتدقيق الأمني. |
| **6** | **🔋 High Availability & Fail-Safe Operation**<br/>*(الإتاحة العالية والتشغيل الآمن)* | Ensure uninterrupted operation during power outages or internet drops using local edge processing and seamless backup battery power. | ضمان استمرار عمل النظام دون انقطاع أثناء انقطاع الكهرباء أو الإنترنت بالاعتماد على المعالجة المحلية (`Edge Hub`) والبطارية الاحتياطية. |

---

## 👥 2. System Users & Stakeholders — RBAC (مستخدمو النظام وصلاحياتهم)

The platform enforces **Role-Based Access Control (RBAC)** across **four distinct user roles** with tailored responsibilities and permissions:

| Role (الدور) | Responsibilities & Permissions (EN) | المسؤوليات والصلاحيات بالعربية |
| :--- | :--- | :--- |
| **👑 1. Homeowner**<br/>*(Primary Administrator)* | **Responsibilities:** Full control over the system; configures sensor thresholds, adds/removes family & guest accounts, sets emergency contacts, arms/disarms modes, controls smart actuators (locks, valves), and reviews full event logs.<br/>**Permissions:** Full Read, Write, Configure, and Override access across all rooms and devices. | **المسؤوليات:** التحكم الكامل في النظام؛ ضبط عتبات الحساسات، إدارة حسابات العائلة والضيوف، تحديد جهات الطوارئ، التحكم في الأقفال والمحابس، ومراجعة السجلات.<br/>**الصلاحيات:** صلاحيات كاملة للقراءة والتعديل والإعداد والتحكم اليدوي عبر جميع الغرف والأجهزة. |
| **🏠 2. Family Member**<br/>*(Standard Resident)* | **Responsibilities:** Monitors daily home safety status, arms/disarms security modes (`Disarmed`, `Home`, `Away`, `Night`), locks/unlocks smart doors, verifies live video, and receives real-time emergency alerts.<br/>**Permissions:** Read status and operational control of daily devices; restricted from altering system configurations, deleting logs, or managing users. | **المسؤوليات:** متابعة حالة أمان المنزل يومياً، التبديل بين أنماط الحماية، فتح وغلق الأبواب الذكية، واستلام تنبيهات الطوارئ الفورية.<br/>**الصلاحيات:** قراءة الحالة والتحكم التشغيلي اليومي؛ ممنوع من تعديل إعدادات النظام أو حذف السجلات أو إدارة المستخدمين. |
| **🔑 3. Guest / Temporary User**<br/>*(Housekeeper, Technician)* | **Responsibilities:** Enters the house during authorized time windows using temporary PIN codes or digital keys on the smart door keypad.<br/>**Permissions:** Time-bound, restricted access to specific entry doors only; no access to cameras, sensor settings, or logs. | **المسؤوليات:** الدخول إلى المنزل خلال فترات زمنية مصرح بها فقط باستخدام رمز PIN مؤقت عبر لوحة الباب الذكي.<br/>**الصلاحيات:** وصول مقيد بالوقت لباب الدخول المحدد فقط؛ بدون أي صلاحية للكاميرات أو الإعدادات أو السجلات. |
| **🚒 4. Emergency Responder / System Admin**<br/>*(External / Technical Role)* | **Responsibilities:** Responders (Fire Dept., Ambulance, Security) receive automated distress signals with exact location and hazard type; Technical Admin monitors system health, diagnostics, and OTA firmware updates.<br/>**Permissions:** View-only access to critical emergency telemetry and diagnostic health reports (no access to private indoor cameras unless authorized by an active emergency trigger). | **المسؤوليات:** تستقبل جهات الطوارئ إشارات استغاثة آلية بالموقع الدقيق ونوع الخطر؛ ويراقب المسؤول التقني صحة النظام وتحديثات الـ Firmware.<br/>**الصلاحيات:** صلاحية عرض فقط للبيانات الحرجة وقت الطوارئ وتقارير الصيانة (دون الوصول للكاميرات الخاصة إلا عند تفعيل حالة طوارئ). |

---

## 🏗️ 3. System Architecture & Technology Stack (البنية المعمارية والتقنيات)

Following a **Safety-Critical Edge-Cloud Architecture** (`Sensors -> Edge Central Hub -> Local Actuators & Cloud/RBAC Services`), ensuring local mitigation executes in $\lt 500\text{ ms}$ even offline:

```mermaid
flowchart LR
    subgraph Sensors["1. IoT Sensors & Cameras (MQTT)"]
        S1["Environmental Sensors<br/>Smoke, Heat, LPG/CO Gas & Water Leak"]
        S2["Perimeter & Security Sensors<br/>Door/Window Contacts & PIR Motion"]
        S3["Zone IP Cameras<br/>Encrypted Live Stream & Snapshots"]
    end

    subgraph EdgeHub["2. Edge Central IoT Hub (Under 500ms & Backup Battery)"]
        HUB["Central IoT Hub & Access Controller<br/>Multi-Sensor Cross-Verification (Under 1% False Alarm)<br/>TLS 1.3 / AES-256 & Diagnostic Scheduler"]
    end

    subgraph Actuators["3. Local Countermeasures & Access"]
        A1["Main Gas Solenoid Valve &<br/>Non-Essential Power Cutoff"]
        A2["Fire Sprinklers, Sirens &<br/>Auto-Unlock Emergency Exits"]
        A3["Smart Door Locks &<br/>Time-Bound Guest Keypad"]
    end

    subgraph Cloud["4. Cloud Platform, RBAC & Multi-Channel Alerts"]
        AUTH["Auth, 2FA & RBAC Server<br/>+ Immutable Audit & Diagnostics DB"]
        UI["SafeHome Web & Mobile Dashboard<br/>(English & Arabic RTL | OTA Updates)"]
        ALERT["Multi-Channel Alerting (Under 2s)<br/>Push, SMS, Email & Emergency Responder Dispatch"]
    end

    S1 -->|"telemetry: SensorData"| HUB
    S2 --> HUB
    S3 --> HUB
    HUB --> A1
    HUB --> A2
    HUB <--> A3
    HUB <-->|"MQTT over TLS 1.3 / AES-256"| AUTH
    AUTH <--> UI
    HUB -->|"Distress & Alerts"| ALERT
```

### 💻 Architecture & Technology Highlights (أبرز التقنيات والمكونات)

| Layer (الطبقة) | Technologies & Standards | English Description | الوصف الهندسي بالعربية |
| :--- | :--- | :--- | :--- |
| **Edge Processing & IoT** | `Central IoT Hub`, `MQTT`, `Backup Battery` | Modular IoT protocol supporting up to $50$ additional sensors with local edge processing ($\lt 500\text{ ms}$) and seamless battery fail-safe. | بروتوكول `MQTT` معياري يدعم ربط حتى $50$ حساساً إضافياً، مع معالجة محلية فورية ($\lt 500\text{ ms}$) وبطارية احتياطية عند انقطاع الكهرباء أو الإنترنت. |
| **Security & Access** | `RBAC`, `2FA`, `TLS 1.3`, `AES-256`, `Hashed Passwords` | End-to-end encrypted communication across IoT nodes, hub, and cloud, protected by 2FA login and role-based permissions. | تشفير شامل للبيانات بين الحساسات والسحابة باستخدام `TLS 1.3` و`AES-256`، مع مصادقة ثنائية (`2FA`) وصلاحيات دقيقة حسب الدور (`RBAC`). |
| **Multi-Sensor Detection** | `Smoke`, `Heat`, `LPG/CO Gas`, `Water`, `PIR`, `Magnetic Contacts`, `IP Cameras` | Cross-verification algorithms combining multiple sensors (e.g., smoke + heat) to keep the false-alarm rate below $1\%$. | خوارزميات تحقق متقاطع بين عدة حساسات وتصفية للضوضاء لخفض نسبة الإنذارات الكاذبة لأقل من $1\%$. |
| **Automated Mitigation** | `Gas Solenoid Valve`, `Power Relays`, `Sprinklers`, `Smart Locks`, `Sirens` | Immediate local isolation of gas/non-essential power (preserving safe evacuation), sprinkler activation, and emergency exit unlocking. | إغلاق محبس الغاز وفصل الدوائر غير الأساسية تلقائياً، وتشغيل الرشاشات والسرينة، وفتح أبواب الطوارئ الذكية فوراً. |
| **User Interface & Maintenance** | `Web & Mobile App (EN / AR RTL)`, `OTA Firmware Updates` | Clean dashboard with Green/Amber/Red status indicators, bilingual EN/AR RTL layout, and remote Over-The-Air (OTA) updates. | لوحة تحكم ويب وموبايل بدعم كامل للغتين العربية (RTL) والإنجليزية ومؤشرات حالة لونية، مع دعم التحديثات الهوائية (`OTA`) عن بُعد. |

---

## 📋 4. Requirements Engineering — 10 FRs & 7 NFRs (هندسة المتطلبات)

### 4.1 Functional Requirements (المتطلبات الوظيفية — FR-01 to FR-10)
*Functional Requirements define **what** the SafeHome system must do:*

| ID | Functional Requirement | English Specification | الوصف الوظيفي بالعربية |
| :---: | :--- | :--- | :--- |
| **FR-01** | **🔐 User Authentication & Role Management**<br/>*(المصادقة وإدارة الصلاحيات)* | Allow users to register, log in securely with **Two-Factor Authentication (2FA)**, reset passwords, and enforce **RBAC** permissions. | السماح بالتسجيل والدخول الآمن بالمصادقة الثنائية (`2FA`)، استعادة كلمة المرور، وتطبيق صلاحيات الأدوار (`RBAC`). |
| **FR-02** | **🌡️ Real-Time Environmental Monitoring**<br/>*(المراقبة البيئية اللحظية)* | Continuously collect, display, and evaluate data from **smoke, heat, gas (`LPG/CO`), and water leak** sensors across all home zones. | جمع وعرض وتقييم قراءات حساسات الدخان، الحرارة، الغازات (`LPG/CO`)، وتسرب المياه باستمرار في جميع مناطق المنزل. |
| **FR-03** | **🚨 Intrusion & Perimeter Detection**<br/>*(كشف التسلل ومراقبة المحيط)* | Monitor **door/window magnetic contacts** and indoor/outdoor **PIR motion sensors** whenever the security mode is armed. | مراقبة الحساسات المغناطيسية للأبواب والنوافذ وحساسات الحركة (`PIR`) الداخلية والخارجية عند تفعيل وضع الحماية. |
| **FR-04** | **⚡ Automated Emergency Mitigation**<br/>*(التدخل الوقائي الآلي الفوري)* | Upon critical threshold breach (gas leak or fire), automatically trigger local alarms, close the main gas solenoid valve, cut non-essential electrical circuits, activate sprinklers, and unlock smart exit doors. | عند تجاوز حد الخطر، تشغيل الإنذار المحلي تلقائياً، إغلاق محبس الغاز، فصل الكهرباء غير الأساسية، تشغيل الرشاشات، وفتح مخارج الطوارئ الذكية. |
| **FR-05** | **📲 Instant Multi-Channel Notifications**<br/>*(الإشعارات الفورية متعددة القنوات)* | Send immediate **push notifications, SMS messages, and email alerts** detailing hazard type, room location, and timestamp to authorized residents. | إرسال إشعارات فورية (`Push`) ورسائل `SMS` وبريد إلكتروني بتفاصيل نوع الخطر، الغرفة، والوقت الدقيق لجميع السكان المصرح لهم. |
| **FR-06** | **🔑 Remote Device & Lock Control**<br/>*(التحكم عن بُعد بالأقفال والأجهزة)* | Enable users to remotely lock/unlock smart doors, generate **time-bound temporary guest PIN codes**, and manually silence or activate alarms. | تمكين المستخدمين من فتح/غلق الأبواب الذكية عن بُعد، إنشاء رموز `PIN` مؤقتة للضيوف، وكتم أو تشغيل الإنذار يدوياً. |
| **FR-07** | **📹 Live Video Verification**<br/>*(التحقق عبر البث المرئي المباشر)* | Upon an intrusion or fire alert, stream **encrypted live video** and capture **automated snapshots** from the affected zone's IP camera. | عند حدوث تنبيه تسلل أو حريق، عرض بث فيديو مباشر مشفر والتقاط صور تلقائية من كاميرا المنطقة المتأثرة للتحقق البصري. |
| **FR-08** | **🛡️ Security Mode Management**<br/>*(إدارة أنماط الأمان)* | Switch between four predefined profiles: **Disarmed**, **Home Mode** (perimeter active, indoor PIR ignored), **Away Mode** (all sensors active), and **Night Mode** (night entry & ground active). | التبديل بين $4$ أنماط أمان: غير مفعل (`Disarmed`)، وضع المنزل (`Home`)، وضع الخروج (`Away`)، والوضع الليلي (`Night`). |
| **FR-09** | **🧾 Event & Audit Logging**<br/>*(سجل الأحداث والتدقيق)* | Automatically record every sensor trigger, alarm state change, door access event, and configuration update in an immutable timestamped database. | تسجيل كل قراءة خطر، تغيير حالة إنذار، عملية فتح باب، أو تعديل إعدادات تلقائياً في سجل تدقيق غير قابل للتعديل ومختوم بالوقت. |
| **FR-10** | **🩺 System Diagnostics & Sensor Health Check**<br/>*(التشخيص وفحص صحة الحساسات)* | Periodically ping all connected IoT sensors and notify the Homeowner/Admin immediately if any device goes **offline** or has a **low battery**. | فحص دوري لجميع الحساسات المتصلة (`Heartbeat Ping`) وإخطار صاحب المنزل/المسؤول فوراً عند انقطاع اتصال أي حساس أو انخفاض بطاريته. |

### 4.2 Non-Functional Requirements (المتطلبات غير الوظيفية — NFR-01 to NFR-07)
*Non-Functional Requirements define **how well** the system performs through strict, quantifiable engineering targets:*

| ID | Non-Functional Requirement | Quantifiable Specification (EN) | التوصيف الهندسي القابل للقياس (AR) |
| :---: | :--- | :--- | :--- |
| **NFR-01** | **⚡ Performance & Low Latency**<br/>*(الأداء وزمن الاستجابة)* | Critical hazard detection-to-local-alarm execution must occur in $\lt 500\text{ ms}$, and remote cloud notifications must reach the user's device within $\lt 2\text{ seconds}$. | تنفيذ الاستجابة المحلية والإنذار عند رصد الخطر في أقل من $500$ مللي ثانية، ووصول التنبيه السحابي للموبايل خلال أقل من ثانيتين ($2\text{ s}$). |
| **NFR-02** | **🔋 High Availability & Fault Tolerance**<br/>*(الإتاحة وتحمل الأعطال)* | Maintain $99.9\%$ **uptime**. During main power outages or Wi-Fi drops, the central hub switches seamlessly to a **backup battery** and continues local detection/mitigation offline. | الحفاظ على جاهزية بنسبة $99.9\%$؛ وعند انقطاع الكهرباء أو الإنترنت ينتقل المحور المركزي تلقائياً للبطارية الاحتياطية ويستمر في الحماية المحلية بدون إنترنت. |
| **NFR-03** | **🔒 Security & Data Encryption**<br/>*(الأمان وتشفير البيانات)* | All data between IoT nodes, gateway, and cloud must be encrypted using **TLS 1.3 / AES-256**. Passwords must be **hashed**, and video/audit logs protected against unauthorized access. | تشفير كامل الاتصالات عبر `TLS 1.3 / AES-256`، تخزين كلمات المرور مشفرة (`Hashed`)، وحماية الفيديو وسجلات التدقيق من أي وصول غير مصرح به. |
| **NFR-04** | **🎨 Usability & Accessibility**<br/>*(سهولة الاستخدام والوصول)* | Clean, intuitive web and mobile dashboards with clear color status indicators (**Green** = Safe, **Amber** = Warning, **Red** = Critical) supporting **English and Arabic (RTL)**. | واجهات بسيطة وواضحة بمؤشرات ألوان قياسية (أخضر آمن، كهرماني تحذير، أحمر حرج) مع دعم كامل للغتين الإنجليزية والعربية (`RTL`). |
| **NFR-05** | **📈 Scalability & Modularity**<br/>*(قابلية التوسع والتركيبية)* | Modular IoT architecture based on **MQTT**, allowing homeowners to pair and integrate up to $50$ **additional sensors/smart devices** without degrading performance. | معمارية معيارية تعتمد على بروتوكول `MQTT` تتيح إضافة ودمج حتى $50$ حساساً أو جهازاً ذكياً جديداً دون أي تراجع في الأداء. |
| **NFR-06** | **🛡️ Reliability & False-Alarm Minimization**<br/>*(الاعتمادية وتقليل الإنذار الكاذب)* | Incorporate noise filtering and **multi-sensor cross-verification** (e.g., validating both smoke and heat) to keep the false-alarm rate $\lt 1\%$. | استخدام تصفية الضوضاء والتحقق المتقاطع بين عدة حساسات (مثل الدخان مع الحرارة) لضمان بقاء معدل الإنذارات الكاذبة أقل من $1\%$. |
| **NFR-07** | **🔧 Maintainability (OTA Updates)**<br/>*(قابلية الصيانة والتحديث الهوائي)* | Codebase and IoT firmware must support **Over-The-Air (OTA)** updates so bug fixes and security patches can be deployed remotely without hardware disassembly. | دعم التحديثات عن بُعد (`OTA`) للسوفتوير والـ Firmware لنشر إصلاحات الأمان والأعطال دون الحاجة لفك الهاردوير. |

---

## 🧩 5. UML Use Case Model & 12 Detailed Scenarios (مخطط وجداول حالات الاستخدام)

### 5.1 Visualized System Use Case Diagram (مخطط حالات الاستخدام للنظام)

```mermaid
flowchart LR
    subgraph ActorsLeft["Primary & Guest Actors"]
        HO["Homeowner<br/>Primary Admin"]
        FM["Family Member<br/>Standard Resident"]
        GU["Guest / Temp User<br/>Time-Bound Access"]
    end

    subgraph SystemBoundary["SafeHome System Boundary"]
        UC01["UC-01: Log In<br/>to Platform"]
        UC02["UC-02: Verify<br/>2FA and RBAC"]
        UC03["UC-03: Display<br/>Auth Error"]
        UC04["UC-04: Configure<br/>Sensors and Roles"]
        UC05["UC-05: Manage<br/>Security Modes"]
        UC06["UC-06: Control<br/>Smart Locks"]
        UC07["UC-07: Access<br/>via Temp PIN"]
        UC08["UC-08: Monitor<br/>Env. Hazards"]
        UC09["UC-09: Detect<br/>Intrusion"]
        UC10["UC-10: Execute<br/>Mitigation and Alerts"]
        UC11["UC-11: Live Video<br/>Verification"]
        UC12["UC-12: Log Audit<br/>and Diagnostics"]
    end

    subgraph ActorsRight["IoT & Supporting Actors"]
        IOT["Smart Sensors and<br/>Actuators IoT"]
        ER["Emergency Responder<br/>and System Admin"]
    end

    HO --> UC01
    HO --> UC04
    HO --> UC05
    HO --> UC06
    FM --> UC01
    FM --> UC05
    FM --> UC06
    GU --> UC07

    UC01 -.->|"include"| UC02
    UC03 -.->|"extend"| UC01
    UC07 -->|"generalizes to"| UC06

    IOT --> UC08
    IOT --> UC09
    IOT --> UC10
    IOT --> UC12

    UC08 -.->|"include"| UC10
    UC09 -.->|"include"| UC10
    UC11 -.->|"extend"| UC09
    UC10 -.->|"include"| UC12

    UC10 --> ER
    UC12 --> ER
```

### 5.2 Complete Use Case Specifications (`UC-01` to `UC-12`)

| ID & Name | Initiator & Relation | Goal & Precondition / Postcondition (EN) | Main Success Scenario (EN) | الملخص بالعربية |
| :---: | :--- | :--- | :--- | :--- |
| **UC-01**<br/>**Log In to Platform** | `Homeowner` / `Family Member` | **Goal:** Authenticate into web/mobile platform.<br/>**Pre:** Registered account & valid credentials.<br/>**Post:** Authenticated & redirected to RBAC dashboard. | 1. Open SafeHome web/mobile app.<br/>2. Enter username & password.<br/>3. System verifies credentials & 2FA (`UC-02`).<br/>4. Grant RBAC permissions & display dashboard. | تسجيل الدخول الآمن للمنصة والتحقق عبر `UC-02` ثم فتح لوحة التحكم حسب صلاحية المستخدم. |
| **UC-02**<br/>**Verify 2FA & RBAC** | Initiated by `UC-01`<br/>*(`«include»`)* | **Goal:** Validate hashed password, 2FA token, & RBAC profile.<br/>**Pre:** User submitted credentials in `UC-01`.<br/>**Post:** Verification status & RBAC profile returned. | 1. Receive credentials.<br/>2. Compare against stored hashed passwords.<br/>3. Verify 2FA token & load RBAC role.<br/>4. Return verification result to `UC-01`. | التحقق الإجباري من كلمة المرور المشفرة ورمز المصادقة الثنائية وتحميل صلاحيات الدور. |
| **UC-03**<br/>**Display Auth Error** | `System` (Feedback)<br/>*(`«extend»`)* | **Goal:** Inform user of failed login & block unauthorized access.<br/>**Pre:** Credential or 2FA check fails during `UC-01`.<br/>**Post:** User stays unauthenticated; failure logged. | 1. Detect invalid credentials or expired 2FA.<br/>2. Display clear authentication error message.<br/>3. Prompt user to retry login or reset password. | إظهار رسالة خطأ واضحة عند فشل الدخول وتسجيل المحاولة مع خيار إعادة المحاولة أو الإلغاء. |
| **UC-04**<br/>**Configure Sensors & Roles** | `Homeowner`<br/>*(Primary Admin Only)* | **Goal:** Configure thresholds, family/guest accounts, & emergency contacts.<br/>**Pre:** Authenticated with Admin RBAC.<br/>**Post:** Updated config saved & logged via MQTT. | 1. Navigate to System Settings.<br/>2. Set smoke, heat, gas, & water limits.<br/>3. Add/remove family/guest roles or emergency contacts.<br/>4. Save settings & log update (`UC-12`). | صلاحية خاصة بصاحب المنزل لضبط عتبات الحساسات وإدارة حسابات العائلة والضيوف وجهات الطوارئ. |
| **UC-05**<br/>**Manage Security Modes** | `Homeowner` / `Family Member` | **Goal:** Switch between `Disarmed`, `Home`, `Away`, & `Night` modes.<br/>**Pre:** Authenticated with operational permissions.<br/>**Post:** Selected profile active across designated zones. | 1. Open Security Modes panel.<br/>2. Select `Disarmed`, `Home`, `Away`, or `Night`.<br/>3. Arm/disarm corresponding zone sensors.<br/>4. Confirm active mode & update UI indicator. | التبديل بين أنماط الحماية الأربعة وتفعيل أو تعطيل حساسات المحيط والحركة بناءً على النمط المختار. |
| **UC-06**<br/>**Control Smart Doors & Locks** | `Homeowner` / `Family Member` | **Goal:** Remotely lock/unlock doors, generate guest PINs, or silence alarms.<br/>**Pre:** Authenticated & actuators paired over TLS 1.3/AES-256.<br/>**Post:** State updated & access event logged. | 1. Select target smart door or alarm control.<br/>2. Issue Lock, Unlock, Silence Alarm, or Generate Guest PIN.<br/>3. Transmit encrypted command to actuator.<br/>4. Confirm state & log event (`UC-12`). | التحكم عن بُعد في الأقفال الذكية وإصدار رموز PIN مؤقتة للضيوف وكتم الإنذار عبر اتصال مشفر. |
| **UC-07**<br/>**Access Door via Temp PIN** | `Guest / Temp User`<br/>*(`Generalization`)* | **Goal:** Unlock authorized entry door within scheduled time window.<br/>**Pre:** Homeowner generated a valid active temp PIN.<br/>**Post:** Entry door unlocks for window; entry logged. | 1. Enter temp PIN on smart door keypad.<br/>2. Validate PIN & check active time window.<br/>3. Unlock authorized entry door only.<br/>4. Record timestamped access log (`UC-12`). | دخول الضيف أو الفني عبر لوحة الباب الذكي باستخدام رمز مؤقت صالح لفترة زمنية محددة فقط. |
| **UC-08**<br/>**Monitor Env. Hazards** | `Smart Sensors`<br/>*(Smoke, Heat, Gas, Water)* | **Goal:** Continuously collect & evaluate environmental telemetry.<br/>**Pre:** Environmental sensors active & paired with hub.<br/>**Post:** Safe status updated or `UC-10` triggered. | 1. Stream smoke, heat, `LPG/CO`, & water telemetry.<br/>2. Evaluate readings against thresholds.<br/>3. Cross-verify multi-sensor data (`<1%` false alarms).<br/>4. Trigger Mitigation & Alerts (`UC-10`). | المراقبة البيئية اللحظية والتحقق المتقاطع بين الحساسات لتأكيد الخطر وتفعيل بروتوكول الحماية. |
| **UC-09**<br/>**Detect Perimeter Intrusion** | `Smart Sensors`<br/>*(PIR & Door/Window)* | **Goal:** Detect unauthorized entry/motion when armed.<br/>**Pre:** Armed in `Home`, `Away`, or `Night` mode.<br/>**Post:** Breach flagged & `UC-10` mitigation starts. | 1. Monitor door/window contacts & PIR sensors.<br/>2. Detect unauthorized opening or motion.<br/>3. Flag security breach with exact room location.<br/>4. Trigger Mitigation & Alerts (`UC-10`). | رصد أي فتح غير مصرح به للأبواب والنوافذ أو حركة داخل المناطق المفعلة وإطلاق تنبيه اختراق. |
| **UC-10**<br/>**Execute Mitigation & Alerts** | `System` / Supporting: `Actuators` & `Responder`<br/>*(`«include»`)* | **Goal:** Run local countermeasures (`<500ms`) & multi-channel alerts (`<2s`).<br/>**Pre:** Critical hazard or intrusion confirmed.<br/>**Post:** Hazard mitigated locally; residents & responders alerted. | 1. Sound sirens, close gas valve, cut non-essential power, activate sprinklers, unlock exits.<br/>2. Send Push, SMS, & Email alerts to residents.<br/>3. Dispatch distress signal with location to Responder.<br/>4. Log incident (`UC-12`). | التنفيذ المتوازي الفوري لإجراءات الحماية المحلية وإرسال تنبيهات متعددة القنوات واستدعاء الطوارئ. |
| **UC-11**<br/>**Live Video Verification** | `Homeowner` / `Family Member`<br/>*(`«extend»`)* | **Goal:** Stream live camera feeds & capture snapshots during alerts.<br/>**Pre:** Intrusion/fire alert occurs or user requests feed.<br/>**Post:** Live encrypted video & snapshots displayed. | 1. Triggered on alert or opened by user.<br/>2. Capture automated snapshot of affected zone.<br/>3. Stream encrypted live video to dashboard.<br/>4. Visually verify threat & confirm or dismiss. | فتح بث فيديو مباشر مشفر والتقاط صورة فورية من كاميرا المنطقة المتضررة للتحقق البصري من الخطر. |
| **UC-12**<br/>**Log Audit & Diagnostics** | `System` / Supporting: `System Admin`<br/>*(`«include»`)* | **Goal:** Record immutable audit logs & monitor sensor health/battery.<br/>**Pre:** System event occurs or diagnostic ping runs.<br/>**Post:** Record stored; offline/low-battery devices flagged. | 1. Capture trigger, alarm, lock, or config event.<br/>2. Store immutable timestamped record in Audit DB.<br/>3. Periodically ping sensors for battery & online health.<br/>4. Notify Homeowner/Admin if fault detected. | حفظ سجلات التدقيق غير القابلة للتعديل وفحص اتصال وبطاريات الحساسات دورياً للتنبيه عند الأعطال. |

---

## 🏛️ 6. UML Class Diagram — Domain & Architecture Model (مخطط الفئات والكيانات)

### 6.1 Visualized SafeHome Class Diagram (مخطط الفئات للنظام)

```mermaid
classDiagram
    class User {
        -String userId
        -String fullName
        -String email
        -String passwordHash
        -Boolean twoFactorEnabled
        -String role
        +login(email, password, otp) Boolean
        +logout() Void
        +viewDashboard() Void
    }

    class Homeowner {
        -Boolean hasOverrideAccess
        +configureThresholds(sensorId, limit) Void
        +manageUserRoles(userId, role) Void
        +setEmergencyContacts(contacts) Void
    }

    class FamilyMember {
        -String preferredLanguage
        +switchSecurityMode(mode) Void
        +viewLiveCamera(zoneId) Void
    }

    class GuestUser {
        -String tempPinCode
        -String validFrom
        -String validUntil
        +unlockAuthorizedDoor(doorId, pin) Boolean
    }

    class EmergencyResponder {
        -String agencyName
        -String dispatchChannel
        +receiveDistressSignal(payload) Void
        +viewDiagnosticHealth() Void
    }

    class HomeSystem {
        -String hubId
        -String mqttBrokerUrl
        -String activeMode
        -Boolean batteryBackupActive
        -Float uptimePercentage
        +setSecurityMode(mode) Void
        +crossVerifyHazard(readings) Boolean
        +executeLocalMitigation() Void
        +runDiagnosticsPing() Void
    }

    class SmartDevice {
        -String deviceId
        -String zoneName
        -String status
        -Int batteryLevel
        -Boolean isOnline
        +connectMqtt() Boolean
        +sendHeartbeat() Void
        +applyOtaUpdate(firmwareVersion) Boolean
    }

    class EnvironmentalSensor {
        -String hazardType
        -Float currentReading
        -Float criticalThreshold
        +readTelemetry() Float
        +isThresholdBreached() Boolean
    }

    class PerimeterSensor {
        -String sensorSubtype
        -Boolean isArmed
        -Boolean breachDetected
        +detectBreach() Boolean
    }

    class CameraDevice {
        -String streamUrl
        -Boolean encryptedStream
        +startLiveStream() String
        +captureSnapshot() String
    }

    class ActuatorDevice {
        -String actuatorType
        -String currentState
        +triggerAction(command) Boolean
    }

    class SmartDoorLock {
        -String lockState
        +lockDoor() Boolean
        +unlockDoor() Boolean
        +validateTempPin(pin, timestamp) Boolean
    }

    class AlertNotification {
        -String alertId
        -String severity
        -String channel
        -String message
        -String timestamp
        +dispatchAlert() Boolean
    }

    class AuditLogEntry {
        -String logId
        -String eventType
        -String actorOrDeviceId
        -String details
        -String timestamp
        -Boolean immutable
        +recordEvent() Void
    }

    User <|-- Homeowner
    User <|-- FamilyMember
    User <|-- GuestUser
    User <|-- EmergencyResponder

    SmartDevice <|-- EnvironmentalSensor
    SmartDevice <|-- PerimeterSensor
    SmartDevice <|-- CameraDevice
    SmartDevice <|-- ActuatorDevice
    ActuatorDevice <|-- SmartDoorLock

    HomeSystem "1" *-- "1..*" SmartDevice : manages
    HomeSystem "1" --> "1..*" AlertNotification : dispatches
    HomeSystem "1" --> "1..*" AuditLogEntry : writes
    Homeowner "1" --> "1" HomeSystem : administers
    FamilyMember "1" --> "1" HomeSystem : operates
    GuestUser "0..*" --> "1" SmartDoorLock : accesses
    EmergencyResponder "0..*" --> "1..*" AlertNotification : receives
```

### 6.2 Key Class Diagram Relationships & Multiplicity Rules (علاقات الفئات والتعددية)

| Relationship Type | Connected Classes | Multiplicity | Engineering Meaning (EN / AR) |
| :--- | :--- | :---: | :--- |
| **Inheritance (`<|--`)** | `User` ➔ `Homeowner`, `FamilyMember`, `GuestUser`, `EmergencyResponder` | — | Specialized system roles inheriting authentication and dashboard behavior from `User` / أدوار النظام الوراثية من فئة `User`. |
| **Inheritance (`<|--`)** | `SmartDevice` ➔ `EnvironmentalSensor`, `PerimeterSensor`, `CameraDevice`, `ActuatorDevice` ➔ `SmartDoorLock` | — | Hardware hierarchy with shared MQTT connectivity, heartbeat diagnostics, and OTA support / تسلسل الأجهزة الذكية والمشغلات والأقفال. |
| **Composition (`*--`)** | `HomeSystem` ◆── `SmartDevice` | `1` to `1..*` | Connected devices belong to the central hub lifecycle / إدارة الحساسات والمشغلات بواسطة المحور المركزي. |
| **Association (`-->`)** | `HomeSystem` ──▶ `AlertNotification` & `AuditLogEntry` | `1` to `1..*` | Every confirmed hazard, access event, or diagnostic check generates alerts and immutable audit logs / إصدار التنبيهات وحفظ السجلات غير القابلة للتعديل. |
| **Association (`-->`)** | `GuestUser` ──▶ `SmartDoorLock` | `0..*` to `1` | Guests unlock authorized entry doors using time-bound temporary PINs / دخول الضيوف برمز مؤقت مقيد بالوقت. |

---

## 🔄 7. UML Activity Diagrams Suite — 7 Verified Workflows (مخططات الأنشطة السبعة)

### 7.1 Visualized All 7 Activity Workflows (تصوير مخططات الأنشطة السبعة كاملة)

#### Activity 1: User Login, 2FA & RBAC Verification (`UC-01`, `UC-02`, `UC-03`)

```mermaid
flowchart TB
    subgraph Lane1["Homeowner / Family Member"]
        S1(["Start"]) --> A1["Open SafeHome App"]
        A1 --> M1{"Enter Credentials and 2FA"}
        D2{"Auth Result"}
        A3["Display Auth Error UC-03"]
        A4["Cancel Login"]
        E1(["End"])
    end

    subgraph Lane2["SafeHome App"]
        A2["Encrypt and Send Payload"]
    end

    subgraph Lane3["Auth and RBAC Server"]
        V1["Validate Hashed Password"]
        V2["Verify 2FA Token UC-02"]
        D1{"Valid Credentials and 2FA"}
        V3["Load RBAC Profile and Log"]
        V4["Display Role Dashboard"]
        E2(["End"])
    end

    M1 --> A2 --> V1 --> V2 --> D1
    D1 -->|"invalid"| A3 --> D2
    D2 -->|"retry"| M1
    D2 -->|"cancel"| A4 --> E1
    D1 -->|"valid"| V3 --> V4 --> E2
```

#### Activity 2: Admin System, Sensor & Role Configuration (`UC-04`, `UC-12`)

```mermaid
flowchart TB
    subgraph Lane1["Homeowner Primary Admin"]
        S2(["Start"]) --> C1["Open System Settings"]
        D21{"RBAC Authorized"}
        C2["Show Access Denied"]
        EF2(["Flow End"])
        C3["Select Config Target"]
        D22{"Config Type"}
    end

    subgraph Lane2["Central IoT Hub MQTT"]
        H21["Update Sensor Thresholds"]
        H22["Update User Roles and Guest Access"]
        H23["Update Emergency Contacts"]
        M21{"Merge Config"}
        O21["Object: config SystemConfig"]
        H24["Publish Config over MQTT TLS 1.3"]
    end

    subgraph Lane3["Sensors and Audit DB"]
        S21["Apply Thresholds to Nodes"]
        L21["Write Config Audit Log UC-12"]
        AF2(["End"])
    end

    S2 --> C1 --> D21
    D21 -->|"denied"| C2 --> EF2
    D21 -->|"authorized"| C3 --> D22
    D22 -->|"thresholds"| H21 --> M21
    D22 -->|"user roles"| H22 --> M21
    D22 -->|"contacts"| H23 --> M21
    M21 --> O21 --> H24 --> S21 --> L21 --> AF2
```

#### Activity 3: Security Profile & Mode Management (`UC-05`, `UC-12`)

```mermaid
flowchart TB
    subgraph Lane1["Homeowner / Family Member"]
        S3(["Start"]) --> P31["Open Security Modes Panel"]
        P31 --> D31{"Select Security Mode"}
    end

    subgraph Lane2["Central IoT Hub"]
        H31["Set Mode Disarmed"]
        H32["Set Mode Home Perimeter Active"]
        H33["Set Mode Away All Active"]
        H34["Set Mode Night Entry and Ground"]
        M31{"Merge Mode"}
        H35["Update UI Status Indicator"]
    end

    subgraph Lane3["Zone Sensors and Audit DB"]
        Z31["Arm or Disarm Zone Sensors"]
        L31["Record Mode Change in Audit DB UC-12"]
        AF3(["End"])
    end

    S3 --> P31 --> D31
    D31 -->|"disarmed"| H31 --> M31
    D31 -->|"home"| H32 --> M31
    D31 -->|"away"| H33 --> M31
    D31 -->|"night"| H34 --> M31
    M31 --> Z31 --> H35 --> L31 --> AF3
```

#### Activity 4: Smart Door Control, Alarm Silence & Guest Temp PIN Access (`UC-06`, `UC-07`, `UC-12`)

```mermaid
flowchart TB
    subgraph Lane1["Resident / Guest"]
        S4(["Start"]) --> D41{"Access Channel"}
        R41["Select Door or Alarm Action"]
        D42{"Action Type"}
        G41["Enter Temp PIN on Keypad"]
        D43{"PIN and Time Window Valid"}
        G42["Reject PIN and Alert"]
        EF4(["Flow End"])
    end

    subgraph Lane2["Access Controller"]
        A41["Send Lock or Unlock Command"]
        A42["Generate Time-Bound Guest PIN"]
        A43["Issue Silence Alarm Command"]
        M41{"Merge Command"}
        A44["Encrypt Payload TLS 1.3 and AES-256"]
    end

    subgraph Lane3["Smart Lock, Siren and Audit DB"]
        L41["Execute Actuator or Keypad Unlock"]
        L42["Write Access Audit Log UC-12"]
        AF4(["End"])
    end

    S4 --> D41
    D41 -->|"resident app"| R41 --> D42
    D42 -->|"lock / unlock"| A41 --> M41
    D42 -->|"guest PIN"| A42 --> M41
    D42 -->|"silence alarm"| A43 --> M41
    M41 --> A44 --> L41 --> L42 --> AF4

    D41 -->|"guest PIN"| G41 --> D43
    D43 -->|"expired / invalid"| G42 --> EF4
    D43 -->|"valid"| L41
```

#### Activity 5: Environmental Hazard Detection & Concurrent Mitigation (`UC-08`, `UC-10`, `UC-12`)

```mermaid
flowchart TB
    subgraph Lane1["Environmental Sensors IoT"]
        S5(["Start"]) --> E51["Stream Smoke, Heat, Gas and Water Data"]
        O51["Object: telemetry SensorData"]
    end

    subgraph Lane2["Edge Central Hub Under 500ms"]
        H51["Cross-Verify Multi-Sensor"]
        D51{"Hazard Confirmed"}
        H52["Update Safe Status"]
        EF5(["Flow End"])
        F51["FORK Concurrent Mitigation"]
        J51["JOIN Mitigation Complete"]
    end

    subgraph Lane3["Actuators, Alerts and Responder"]
        M51["Close Gas Valve and Cut Non-Essential Power"]
        M52["Activate Sprinklers, Sirens and Unlock Exits"]
        M53["Send Push, SMS and Email Alerts Under 2s"]
        M54["Dispatch Distress Signal to Responder"]
        L51["Write Audit Log UC-12"]
        AF5(["End"])
    end

    S5 --> E51 --> O51 --> H51 --> D51
    D51 -->|"normal"| H52 --> EF5
    D51 -->|"hazard"| F51
    F51 --> M51 --> J51
    F51 --> M52 --> J51
    F51 --> M53 --> J51
    F51 --> M54 --> J51
    J51 --> L51 --> AF5
```

#### Activity 6: Perimeter Intrusion Detection & Live Video Verification (`UC-09`, `UC-10`, `UC-11`, `UC-12`)

```mermaid
flowchart TB
    subgraph Lane1["PIR and Door Sensors"]
        S6(["Start"]) --> P61["Detect Motion or Door Breach"]
        D61{"Security Mode Armed"}
        P62["Ignore Routine Motion"]
        EF6(["Flow End"])
    end

    subgraph Lane2["Hub and Zone Camera"]
        C61["Flag Breach and Sound Siren"]
        F61["FORK Camera Verification"]
        C62["Capture Snapshot"]
        C63["Stream Live Video"]
        J61["JOIN Verification Ready"]
    end

    subgraph Lane3["Homeowner and Responder"]
        U61["Verify Threat on Live Video"]
        D62{"Threat Status"}
        U62["Dispatch Security or Police"]
        M61{"Merge Flow"}
        U63["Silence Siren and Log Event UC-12"]
        AF6(["End"])
    end

    S6 --> P61 --> D61
    D61 -->|"disarmed"| P62 --> EF6
    D61 -->|"armed"| C61 --> F61
    F61 --> C62 --> J61
    F61 --> C63 --> J61
    J61 --> U61 --> D62
    D62 -->|"confirmed"| U62 --> M61
    D62 -->|"false alarm"| M61
    M61 --> U63 --> AF6
```

#### Activity 7: Automated System Diagnostics & Sensor Health Check (`UC-12`)

```mermaid
flowchart TB
    subgraph Lane1["Central IoT Hub Scheduler"]
        S7(["Start"]) --> H71["Trigger Periodic Heartbeat Ping"]
        H72["Collect Battery and Online Status"]
        O71["Object: report HealthTelemetry"]
        D71{"Sensor Health Status"}
        H73["Mark Devices Healthy"]
        M71{"Merge Diagnostics"}
    end

    subgraph Lane2["Connected IoT Sensors"]
        SN71["Respond with Battery Level and Status"]
    end

    subgraph Lane3["Audit DB and Homeowner / Admin"]
        A71["Alert Homeowner and Admin on Offline or Low Battery"]
        L71["Store Health Report in Audit DB UC-12"]
        AF7(["End"])
    end

    S7 --> H71 --> SN71 --> H72 --> O71 --> D71
    D71 -->|"all healthy"| H73 --> M71
    D71 -->|"sensor offline / low battery"| A71 --> M71
    M71 --> L71 --> AF7
```

### 7.2 Complete 7-Activity Reference Matrix (`Activity 1` to `Activity 7`)

Every Use Case (`UC-01` through `UC-12`) is mapped to **7 complete, multi-swimlane UML Activity Diagrams** incorporating formal UML 2.5 constructs (`Initial/Activity Final/Flow Final Nodes`, `Decision/Merge Nodes`, `Guard Conditions`, `Object Nodes`, and `Fork/Join Synchronization Bars`):

| # | Activity Diagram Name | Covered UCs | Swimlanes (Exact Partitions) | Verified UML 2.5 Constructs Drawn (EN) | ملخص تدفق العملية بالعربية |
| :-: | :--- | :---: | :--- | :--- | :--- |
| **1** | **Activity 1:** User Login, 2FA & RBAC Verification | `UC-01`, `UC-02`, `UC-03` | `Homeowner / Family Member` \| `SafeHome App` \| `Auth & RBAC Server` | Merge Node, 2 Decisions, Guarded `[retry]` / `[cancel]` Loop, 2 Activity Finals. | يوضح مسار تسجيل الدخول، التحقق من كلمة المرور المشفرة و`2FA`، معالجة الفشل (`[retry]` / `[cancel]`)، وتحميل لوحة التحكم. |
| **2** | **Activity 2:** Admin System, Sensor & Role Configuration | `UC-04`, `UC-12` | `Homeowner (Primary Admin)` \| `Central IoT Hub (MQTT)` \| `Sensors & Audit DB` | RBAC Guard (`[authorized]` / `[denied]`), 3-Way Config Decision (`[thresholds]`, `[user roles]`, `[contacts]`), Merge, Object Node (`config : SystemConfig`). | يفرض التحقق من صلاحية الـ Admin أولاً قبل تعديل عتبات الحساسات أو الأدوار أو جهات الطوارئ وتمرير كائن `SystemConfig` عبر `MQTT`. |
| **3** | **Activity 3:** Security Profile & Mode Management | `UC-05`, `UC-12` | `Homeowner / Family Member` \| `Central IoT Hub` \| `Zone Sensors & Audit DB` | 4-Way Profile Decision (`[disarmed]`, `[home]`, `[away]`, `[night]`), Merge Node, Activity Final. | يتيح لصاحب المنزل وأفراد العائلة التبديل بين أنماط الأمان الأربعة، وتطبيق حالة الحساسات، وتسجيل التغيير في سجل التدقيق. |
| **4** | **Activity 4:** Smart Door Control, Alarm Silence & Guest Temp PIN Access | `UC-06`, `UC-07`, `UC-12` | `Resident / Guest` \| `Access Controller` \| `Smart Lock, Siren & Audit DB` | Channel Decision (`[resident app]`, `[guest PIN]`), 3-Action Sub-Decision, `TLS 1.3 / AES-256` Check, Time-Window Guard (`[valid]` / `[expired/invalid]`), Merge. | يغطي إجراءات السكان المشفرة (فتح الباب، إصدار PIN للضيف، كتم الإنذار) بالتوازي مع تحقق لوحة المفاتيح من صلاحية الوقت للضيوف. |
| **5** | **Activity 5:** Environmental Hazard Detection & Concurrent Mitigation | `UC-08`, `UC-10`, `UC-12` | `Env. Sensors (IoT)` \| `Edge Central Hub (<500ms)` \| `Actuators, Alerts & Responder` | Object Node (`telemetry : SensorData`), Cross-Check Decision (`[normal]` / `[hazard]`), Flow Final, **4-Branch Concurrent `FORK` & `JOIN` Bars**. | يوضح التحقق المتقاطع للبيانات، والتنفيذ المتوازي لـ $4$ مسارات (`FORK`/`JOIN`): غلق الغاز والكهرباء، الرشاشات والسرينة والمخارج، تنبيهات `<2s`، واستدعاء الطوارئ. |
| **6** | **Activity 6:** Perimeter Intrusion Detection & Live Video Verification | `UC-09`, `UC-10`, `UC-11`, `UC-12` | `PIR & Door Sensors` \| `Hub & Zone Camera` \| `Homeowner & Responder` | Armed State Guard (`[armed]` / `[disarmed]`), Flow Final, Concurrent `FORK` & `JOIN` (`Capture Snapshot` & `Stream Live Video`), Threat Decision (`[confirmed]` / `[false alarm]`), Merge. | ينمذج رصد اختراق المحيط، والتقاط الصور والبث المباشر بالتوازي للتحقق البصري، ثم استدعاء الأمن/الشرطة أو كتم الإنذار والتوثيق. |
| **7** | **Activity 7:** Automated System Diagnostics & Sensor Health Check | `UC-12` | `Central IoT Hub (Scheduler)` \| `Connected IoT Sensors` \| `Audit DB & Homeowner/Admin` | Object Node (`report : HealthTelemetry`), Health Decision (`[all healthy]` / `[sensor offline / low battery]`), Merge, Activity Final. | ينفذ فحصاً دورياً لصحة وبطاريات جميع الحساسات عبر كائن `HealthTelemetry` مع إخطار المسؤولين فور وجود أي عطل أو بطارية منخفضة. |

---

## 📐 8. Software Engineering Artifacts & Repository Structure (هيكل المستودع والمخرجات)

This repository is organized to reflect the **SDLC stages** and **BFCAI Software Engineering Lab Sections**:

```text
├── Presentation/
│   └── Safety-Home-System-Presentation.pdf     # Complete 19-slide SE Presentation (Scope, FR/NFR, UCs & 7 Activities)
├── 01-Requirements/
│   ├── SRS_Document.pdf                        # Problem Statement, Objectives, RBAC, 10 FRs & 7 Quantifiable NFRs
│   └── Risk_Analysis.md                        # Safety-critical hazard & mitigation matrix
├── 02-System-Design-UML/
│   ├── Use-Case/
│   │   ├── SafeHome_Use_Case_Diagram.png       # 5 Actors, 12 UCs, Association, «include», «extend», Generalization
│   │   └── Use_Case_Scenarios_UC01_to_UC12.md  # Full tabular specifications for UC-01 to UC-12
│   ├── Class-Diagram/                          # Domain & Architecture Class Model
│   ├── Activity-Diagrams/
│   │   ├── Activity_1_Login_2FA_RBAC.png       # UC-01, UC-02, UC-03
│   │   ├── Activity_2_Admin_Config.png         # UC-04, UC-12
│   │   ├── Activity_3_Security_Modes.png       # UC-05, UC-12
│   │   ├── Activity_4_Smart_Locks_GuestPIN.png # UC-06, UC-07, UC-12
│   │   ├── Activity_5_Env_Hazard_Mitigation.png# UC-08, UC-10, UC-12 (4-Way FORK/JOIN)
│   │   ├── Activity_6_Intrusion_Live_Video.png # UC-09, UC-10, UC-11, UC-12 (2-Way FORK/JOIN)
│   │   └── Activity_7_Diagnostics_Health.png   # UC-12 (HealthTelemetry)
│   └── Sequence-Diagrams/                      # Upcoming (Section 5)
├── 03-UI-and-Prototypes/
│   └── Landing_Page_&_Dashboard_Previews/      # Web & Mobile UI (EN/AR RTL) previews
├── 04-Testing-and-QA/
│   └── Test_Cases_Report.md                    # Input -> Run -> Observe -> Compare -> Fix
├── LICENSE                                     # MIT Open-Source License
└── README.md
```

| Deliverable / Folder (المخرج) | Engineering Contents (EN) | محتويات المخرج بالعربية |
| :--- | :--- | :--- |
| 📊 `Safety-Home-System-Presentation.pdf` | Official 19-page presentation detailing Overview, Problem Statement, Objectives, RBAC Roles, 10 FRs, 7 NFRs, System Use Case Diagram, 12 Scenarios, and 7 Activity Diagrams. | العرض التقديمي الرسمي (19 صفحة) شامل النظرة العامة، المشكلة، الأهداف، أدوار RBAC، المتطلبات، مخطط وجداول Use Case الـ 12، ومخططات الأنشطة السبعة. |
| 📁 `01-Requirements/` | Formal SRS specifications (10 FRs & 7 quantifiable NFRs) and safety-critical Risk Analysis matrix. | وثيقة المتطلبات الرسمية (`SRS`) شاملة الـ 10 متطلبات وظيفية والـ 7 غير وظيفية القابلة للقياس وتحليل المخاطر. |
| 📁 `02-System-Design-UML/` | Visualized & verified UML 2.5 Use Case Diagram (`UC-01`–`UC-12`), Class Diagram, 7 Swimlane Activity Diagrams (`Activity 1`–`Activity 7`), plus upcoming Sequence Diagrams. | مخطط وجداول حالات الاستخدام الـ 12، ومخطط الفئات (`Class Diagram`)، وسبعة مخططات أنشطة كاملة (`Activity 1`–`7`)، بالإضافة لمجلد `Sequence` القادم. |
| 📁 `04-Testing-and-QA/` | Verification and test cases following the 5-step testing lifecycle ($\text{Input} \rightarrow \text{Run} \rightarrow \text{Observe} \rightarrow \text{Compare} \rightarrow \text{Fix}$). | تقرير حالات الاختبار والتحقق من الأداء والأمان وفق دورة الاختبار الخمسية. |
| 🎥 **[Project Demo Walkthrough (Google Drive)](https://drive.google.com/drive/folders/1nKRErAWIuAQnNqOH6BSLMFKVWASHBSAZ)** | Recorded video demonstration walking through the system architecture, SRS, and UML documentation. | فيديو ديمو مسجل لشرح معمارية النظام ووثيقة المتطلبات ومخططات `UML` الخاصة بالمشروع. |
| 📜 **[`LICENSE`](LICENSE)** | MIT Open-Source License governing reuse and attribution of the documentation and architecture artifacts. | رخصة المصدر المفتوح (`MIT License`) المنظمة لإعادة الاستخدام وحقوق الملكية الفكرية للفريق. |

---

## 📚 9. Course References & Section Drives (مصادر ودرايف سكاشن المادة)

All software engineering methodologies, SRS structures, and UML 2.5 diagrams in this project follow the official course lectures and lab sections taught at **BFCAI**:

| Reference / Resource (المصدر) | Link (الرابط) | Content Summary (EN) | ملخص المحتوى بالعربية |
| :--- | :--- | :--- | :--- |
| 📂 **Eng. Sohila Amr — Sections Drive** | [Google Drive — Eng. Sohila Amr](https://drive.google.com/drive/folders/1Cc5uqR_4g4JoxBAv0JILOPmbJsHCVlBW) | Covers Session 1 Intro to SE & SDLC, Section 2 UML Use Case Diagrams & Scenario Tables, Section 3 Activity Diagrams, Section 4 Class Diagrams, and Section 5 Sequence Diagrams. | يحتوي على شرح السكاشن من الأول للخامس: مقدمة هندسة البرمجيات ودورة حياة النظام، مخطط وجداول `Use Case`، ومخططات `Activity` و`Class` و`Sequence`. |
| 📂 **Eng. Roaa Ayman — Sections Drive** | [Google Drive — Eng. Roaa Ayman](https://drive.google.com/drive/folders/1G5Roq_Mc2sT9voUAzNUp9cH9soFu9CqV) | Covers Section 3 Activity Diagram, Section 4 Class Diagram, Section 5 Sequence Diagram, and Approved Modeling Tools. | يحتوي على ملفات شرح وتطبيقات السكشن الثالث والرابع والخامس وأدوات النمذجة الهندسية المعتمدة. |
| 🛠️ **Draw.io (diagrams.net)** | [Open Draw.io Online](https://app.diagrams.net/) | Free web-based UML 2.5 diagramming tool used for building system models. | أداة الرسم الهندسي المجانية عبر المتصفح لبناء مخططات `UML` الخاصة بالمشروع. |
| 🛠️ **Wondershare EdrawMax UML** | [EdrawMax UML Tool](https://edraw.wondershare.com/edraw-uml.html) | Desktop & online professional UML modeling software recommended in lab sections. | برنامج تصميم مخططات `UML` الاحترافي الموصى به في سكاشن المادة. |

---

## 👥 10. Project Team — Team #5 (أعضاء الفريق)

**Faculty of Computers and Artificial Intelligence — Benha University (BFCAI)**  
*Third Year • Artificial Intelligence Department (الفرقة الثالثة — قسم الذكاء الاصطناعي)*

| # | Team Member Name (الاسم بالكامل) | English Name | Section (السكشن) | Sec. BN (الرقم) |
| :-: | :--- | :--- | :-: | :-: |
| **1** | **محمد اكرم عبد المجيد محمد عبد الحميد** | Mohamed Akram Abd El-Mageed | سكشن 3 | رقم 5 |
| **2** | **محمد تامر محمد على الشيخ** | Mohamed Tamer Mohamed Elsheikh | سكشن 3 | رقم 6 |
| **3** | **محمد صبحى ابراهيم على عيد** | Mohamed Sobhy Ibrahim Ali | سكشن 3 | رقم 10 |
| **4** | **محمود محمد محمود محمد ابراهيم** | Mahmoud Mohamed Mahmoud | سكشن 3 | رقم 14 |
| **5** | **مريم محمد محمد لطفى صالح** | Mariam Mohamed Mohamed Lotfy | سكشن 3 | رقم 16 |
| **6** | **معاذ ابراهيم عطيه عبد السلام** | Mooaz Ebrahiem Attia | سكشن 3 | رقم 17 |
| **7** | **هبه الله محمد على فارس** | Heba Allah Mohamed Ali Fares | سكشن 4 | رقم 5 |

---

## 📜 11. License (الترخيص)

| License | English Summary | الملخص بالعربية |
| :---: | :--- | :--- |
| **MIT License** | This project and its Software Engineering documentation are licensed under the **[MIT License](LICENSE)** — Copyright © 2026 **BFCAI Software Engineering Team #5 (Mohamed Tamer Elsheikh & Team)**. You are free to use, copy, modify, and distribute this work with proper attribution. | هذا المشروع وملفات التوثيق الهندسي الخاصة به مرخصة بموجب **[رخصة MIT](LICENSE)** — جميع الحقوق محفوظة © 2026 لـ **فريق هندسة البرمجيات رقم 5 (BFCAI)**. يُسمح بالاستخدام والتعديل والمشاركة مجاناً مع ذكر المصدر وحقوق الفريق. |

---

<div align="center">
  <b>Academic Supervision (تحت إشراف):</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (2026)</i>
</div>
