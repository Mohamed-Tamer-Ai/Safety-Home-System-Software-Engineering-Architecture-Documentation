<div align="center">
  <h1>📱 Interactive UI Prototype (النموذج التفاعلي للواجهات)</h1>
  <h3>SafeHome — 8-Screen Web &amp; Mobile Prototype (English &amp; Arabic RTL)</h3>
  <p>
    <a href="https://mohamed-tamer-ai.github.io/Safety-Home-System-Software-Engineering-Architecture-Documentation/"><img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00C7B7?style=for-the-badge&logo=githubpages" alt="Live Demo" /></a>
    <img src="https://img.shields.io/badge/Screens-8%20Interactive-indigo?style=for-the-badge" alt="8 Interactive Screens" />
    <img src="https://img.shields.io/badge/Languages-EN%20%26%20AR%20RTL-blue?style=for-the-badge" alt="EN and AR RTL" />
  </p>
  <p>
    <a href="../README.md">🏠 Master README (العودة للتوثيق الرئيسي)</a> &nbsp;|&nbsp;
    <a href="../Presentation/SafeHome-Technical-Reference-Deck-v1.pdf">📊 Technical Deck v1</a> &nbsp;|&nbsp;
    <a href="../Presentation/SafeHome-Executive-Presentation-v2.pdf">📽️ Executive Deck v2</a> &nbsp;|&nbsp;
    <a href="https://drive.google.com/drive/folders/13Tr1xsejzSIRVOk1KZzfjKykNg3HjTy9">📂 Team 5 Submission Drive</a>
  </p>
</div>

> **EN:** This directory contains the self-contained **8-screen interactive SafeHome UI/UX prototype** ([`SafeHome-UI-Interactive.html`](./SafeHome-UI-Interactive.html)) and its printable showcase PDF ([`SafeHome-UI-Screens-Showcase.pdf`](./SafeHome-UI-Screens-Showcase.pdf)), demonstrating **2FA login lockout**, **live gas-leak simulation**, **smart lock & guest PIN workflows**, **full Arabic RTL mirroring**, and the **Web Admin Dashboard**.  
> **AR:** يحتوي هذا المجلد على **النموذج التفاعلي المتكامل من 8 شاشات** ([`SafeHome-UI-Interactive.html`](./SafeHome-UI-Interactive.html)) وملف العرض المطبوع ([`SafeHome-UI-Screens-Showcase.pdf`](./SafeHome-UI-Screens-Showcase.pdf))، متضمناً **قفل الدخول بعد 3 محاولات فاشلة**، و**محاكاة حية لتسرب الغاز**، و**لوحة رمز الضيف**، و**واجهة عربية RTL كاملة**، و**لوحة تحكم المسؤول على الويب**.

---

## 🖼️ 1. Complete 8-Screen Showcase (عرض الشاشات الثماني التفاعلية)

| # | Screen Name (اسم الشاشة) | Key Interactive Features (EN) | المميزات التفاعلية بالعربية | Mapped FR / UC |
| :-: | :--- | :--- | :--- | :---: |
| **1** | **Secure Sign-In &amp; 2FA**<br/>*(تسجيل الدخول والمصادقة الثنائية)* | Email, password, OTP verification, and simulated **3-attempt lockout** protection. | تسجيل دخول آمن بالمصادقة الثنائية مع محاكاة قفل الحساب بعد 3 محاولات خاطئة. | `FR-01` / `UC-01`–`UC-03` |
| **2** | **My Home Dashboard**<br/>*(لوحة منزلي الرئيسية)* | Green/Amber/Red status card, security mode switcher, and **live Gas Leak Simulator** trigger. | بطاقة حالة لونية، تبديل أنماط الحماية، وزر محاكاة حي لتسرب الغاز. | `FR-02`, `FR-08` / `UC-05`, `UC-08` |
| **3** | **Critical Emergency Alert**<br/>*(شاشة طوارئ تسرب الغاز)* | Red evacuation banner (*Kitchen Gas Leak · 18:04*), automated valve-close &amp; power-cut confirmation. | تنبيه إخلاء أحمر حرج يؤكد غلق محبس الغاز وفصل الكهرباء تلقائياً. | `FR-04`, `FR-05` / `UC-10` |
| **4** | **Smart Doors &amp; Guest PIN**<br/>*(الأبواب الذكية ورمز الضيف)* | Remote lock/unlock controls for main entrance plus time-bound **Guest Temp PIN generator**. | التحكم عن بُعد في الأقفال الذكية وتوليد رموز دخول مؤقتة للضيوف. | `FR-06` / `UC-06` |
| **5** | **Activity Log &amp; Sensor Health**<br/>*(سجل الأحداث وصحة الحساسات)* | Timestamped immutable event history and battery/online diagnostics indicators. | سجل زمني غير قابل للتعديل للأحداث مع حالة اتصال وبطارية الحساسات. | `FR-09`, `FR-10` / `UC-12` |
| **6** | **Guest Entry Keypad (`123456`)**<br/>*(لوحة إدخال رمز الضيف)* | Interactive 6-digit keypad validating demo PIN `123456` within its authorized window. | لوحة أرقام تفاعلية للضيف للتحقق من الرمز المؤقت `123456` وصلاحيته الزمنية. | `FR-06` / `UC-07` |
| **7** | **Arabic RTL Home (`بيتي`)**<br/>*(الواجهة العربية المتكاملة RTL)* | Full right-to-left localized dashboard mirroring status, controls, and mode labels in Arabic. | نسخة عربية كاملة من اليمين إلى اليسار (`RTL`) مطابقة لجميع عناصر التحكم والحالة. | `NFR-04` |
| **8** | **Web Admin Dashboard**<br/>*(لوحة تحكم المسؤول على الويب)* | Desktop overview configuring heat threshold (`57°C`), gas threshold (`10% LEL`), roles, and logs. | لوحة ويب للمسؤول لضبط عتبات الحرارة (`57°C`) والغاز (`10% LEL`) والأدوار والسجلات. | `FR-04`, `FR-10` / `UC-04` |

---

## 🚀 2. How to Launch the Prototype (طريقة تشغيل النموذج التفاعلي)

| Mode (طريقة التشغيل) | Command / Link (الأمر أو الرابط) | Notes (ملاحظات بالعربية) |
| :--- | :--- | :--- |
| **🌐 Live Demo (GitHub Pages)**<br/>*(تشغيل مباشر أونلاين)* | [Launch SafeHome UI Prototype](https://mohamed-tamer-ai.github.io/Safety-Home-System-Software-Engineering-Architecture-Documentation/) | يعمل مباشرة عبر GitHub Pages من الملف [`../docs/index.html`](../docs/index.html). |
| **💻 Local Browser (Offline)**<br/>*(تشغيل محلي بدون إنترنت)* | Open [`./SafeHome-UI-Interactive.html`](./SafeHome-UI-Interactive.html) in Chrome or Edge | ملف HTML مستقل بالكامل ولا يحتاج أي سيرفر أو تثبيت مكتبات. |
| **📄 Printable PDF Showcase**<br/>*(ملف PDF للعرض والطباعة)* | Open [`./SafeHome-UI-Screens-Showcase.pdf`](./SafeHome-UI-Screens-Showcase.pdf) | يعرض الشاشات الثماني كاملة بجودة عالية للتسليم والمناقشة. |

---
<div align="center">
  <b>Safety Home System (SafeHome) — Team #5 | Detect. Protect. Evolve.</b><br/>
  👨‍🏫 <b>Dr. Ahmed Yousry (د. أحمد يسري)</b> &nbsp;|&nbsp; 👩‍💻 <b>Eng. Sohila Amr (م. سهيلة عمرو)</b><br/>
  <i>Software Engineering Course — Faculty of Computers and Artificial Intelligence, Benha University (BFCAI • 2026)</i>
</div>
