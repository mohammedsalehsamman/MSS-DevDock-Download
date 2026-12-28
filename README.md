# MSS DevDock

**Your entire development environment. Under control.** A project won't start and you don't know why? DevDock finds the projects on your computer, shows what is wrong, starts all their services with one click and repairs known problems after you confirm.

![DevDock finds a port conflict, suggests a free port, repairs the project after a preview and starts it](images/demo.gif)

[![Download for Windows](images/download.svg)](../../releases/latest)

Windows 11, 64-bit · Free · Works offline · English and Arabic · [Report a problem](#report-a-problem) · [العربية بالأسفل](#العربية)

## What it does

- **Finds your projects.** Choose a folder, and DevDock lists the projects in it with their technologies and required versions. It only reads files and runs nothing.
- **Explains problems.** 65 checks look at ports, versions, packages, `.env` files, databases and PATH. Each result shows what was expected, what was found and what to do next.
- **Starts everything in order.** Frontend, backend and other services start together. DevDock shows when each one is really ready, with live logs, CPU and memory.
- **Repairs safely.** You see the exact change first. DevDock makes a backup, applies the change and checks again. You can roll back file changes.
- **Includes the tools around it.** Port list, service map, API requests, Git changes, HTML and PDF reports, and quick actions from any program.

## Install

Download the file that ends in `Setup.exe` and open it. You don't need administrator rights, an account, or a separate .NET download.

**Windows may show a blue “Windows protected your PC” screen.** The file is not digitally signed yet, so Windows doesn't recognize the publisher. Download DevDock only from this page and [check the file](#check-your-download). If it matches, choose **More info**, then **Run anyway**.

## Use it

1. Choose your language and the folder that contains your projects, then import the ones you want.
2. Open a project, go to **Diagnostics** and choose **Run checks**.
3. Go to **Launch** and choose **Use detected commands**. Read the commands and approve them. DevDock never runs a project before you approve it.
4. Choose **Start all**.

Press **Ctrl+Alt+D** in any program to open the quick actions. You can change this shortcut in the settings.

Closing the window keeps DevDock and your services running next to the clock. To close it completely, right-click its icon there and choose **Exit**.

## Screenshots

| Dashboard | Launch |
|---|---|
| ![Dashboard with projects, services and recent activity](images/dashboard.png) | ![Two running services with their ports and readiness](images/launch.png) |
| **Diagnostics** | **Repair preview** |
| ![A finding with the expected and the observed state](images/diagnostics.png) | ![The exact lines of a new .env file before it is created, with the password hidden](images/repair.png) |

## Which projects it supports

| Technology | Find and check | Start |
|---|---|---|
| Node.js with npm | ✅ | ✅ |
| Next.js, React, Vite, Vue, Angular, Express, NestJS | ✅ | ✅ Through their npm, pnpm or Yarn script |
| Python, Django, FastAPI, Flask | ✅ | ✅ |
| PHP, Composer, Laravel | ✅ | ✅ |
| XAMPP | ✅ Ports of MySQL, Apache and phpMyAdmin | – |
| .NET | ✅ | ✅ |
| Flutter | ✅ | ✅ |
| Docker Compose | ✅ | ✅ |

**This is the first version.** Launching was tested with Node.js and Python services. The other technologies use the same way of starting, but have not been tried with real projects yet. If one of them doesn't start, please [report it](#report-a-problem).

You can add any other program as a service yourself. DevDock doesn't include Node.js, PHP, Python or Docker. It uses what you have installed.

## Privacy

- DevDock needs no account and sends no usage data. Your projects stay on your computer.
- It uses the network only when you send a request in the API Inspector or confirm an install command such as `npm ci`. The services you start can use the network themselves.
- It stores its data in `%LOCALAPPDATA%\MSS\DevDock`, and passwords in Windows Credential Manager.
- It hides known passwords and tokens in logs and reports. It can't recognize every secret, so read a report before you share it.

## Check your download

Open PowerShell in your download folder and run:

```powershell
Get-FileHash .\MSS-DevDock-*-Setup.exe
```

The value under **Hash** must match the SHA-256 value on the [release page](../../releases/latest). If it doesn't, delete the file and download it again.

## Report a problem

[Open a new issue](../../issues/new) and tell us which kind of project you used, what you clicked and the message DevDock showed. You need a free GitHub account. Issues are public, so don't include passwords, private code or complete logs.

## Uninstall

Open Windows **Settings → Apps → Installed apps**, find MSS DevDock and choose **Uninstall**. It asks whether to remove your DevDock data too. Your projects are never deleted.

## License

DevDock is free to use at home and at work. You may not copy it for others, upload it elsewhere, sell it or change it without written permission. To share it, send people the link to this page. The full terms are in the [license](LICENSE).

---

<div dir="rtl">

## العربية

**بيئة التطوير كاملة تحت سيطرتك.** مشروعك لا يعمل ولا تعرف السبب؟ يجد DevDock المشاريع على جهازك، ويوضّح لك المشكلة، ويشغّل كل خدمات المشروع بضغطة واحدة، ويصلح المشاكل المعروفة بعد موافقتك.

[![تحميل لويندوز](images/download-ar.svg)](../../releases/latest)

ويندوز 11 (64 بت) · مجاني · يعمل بدون إنترنت · بالعربية والإنجليزية · [الإبلاغ عن مشكلة](#الإبلاغ-عن-مشكلة)

![لوحة التحكم بالعربية](images/dashboard-ar.png)

### ماذا يفعل؟

- **يجد مشاريعك.** اختر مجلدًا، فيعرض DevDock المشاريع الموجودة فيه مع تقنياتها والإصدارات المطلوبة. يقرأ الملفات فقط ولا يشغّل شيئًا.
- **يشرح المشاكل.** 65 فحصًا للمنافذ والإصدارات والحزم وملفات <span dir="ltr">`.env`</span> وقواعد البيانات و PATH. كل نتيجة توضّح المتوقع والموجود فعلًا والخطوة التالية.
- **يشغّل كل شيء بالترتيب.** تعمل الواجهة والخادم وباقي الخدمات معًا، ويبيّن DevDock متى تصبح كل خدمة جاهزة فعلًا، مع السجلات المباشرة واستهلاك المعالج والذاكرة.
- **يصلح بأمان.** ترى التغيير الدقيق أولًا، ثم يأخذ DevDock نسخة احتياطية ويطبّق التغيير ويعيد الفحص. ويمكنك التراجع عن تغييرات الملفات.
- **يجمع الأدوات التي تحتاجها.** قائمة المنافذ، وخريطة الخدمات، وطلبات API، وتغييرات Git، وتقارير HTML و PDF، وإجراءات سريعة من أي برنامج.

### التثبيت

حمّل الملف الذي ينتهي اسمه بـ <span dir="ltr">`Setup.exe`</span> وافتحه. لا تحتاج إلى صلاحيات المسؤول ولا إلى حساب ولا إلى تحميل ‎.NET بشكل منفصل.

**قد يعرض ويندوز شاشة زرقاء بعنوان “Windows protected your PC”.** السبب أن الملف غير موقّع رقميًا بعد، فلا يتعرّف ويندوز على الناشر. حمّل البرنامج من هذه الصفحة فقط و[تحقّق من الملف](#التحقق-من-الملف). إذا تطابق، اختر **More info** ثم **Run anyway**.

### الاستخدام

1. اختر اللغة والمجلد الذي يحتوي على مشاريعك، ثم استورد المشاريع التي تريدها.
2. افتح مشروعًا، وانتقل إلى **التشخيص** واختر **تشغيل الفحوص**.
3. انتقل إلى **التشغيل** واختر **استخدام الأوامر المكتشفة**. اقرأ الأوامر ثم اعتمدها. لا يشغّل DevDock أي مشروع قبل موافقتك.
4. اختر **تشغيل الكل**.

اضغط **Ctrl+Alt+D** في أي برنامج لفتح الإجراءات السريعة. يمكنك تغيير الاختصار من الإعدادات.

إغلاق النافذة لا يوقف DevDock ولا خدماتك، بل يبقى بجانب الساعة. لإغلاقه نهائيًا، انقر على أيقونته هناك بالزر الأيمن واختر **خروج**.

### المشاريع المدعومة

| التقنية | الاكتشاف والفحص | التشغيل |
|---|---|---|
| Node.js مع npm | ✅ | ✅ |
| Next.js و React و Vite و Vue و Angular و Express و NestJS | ✅ | ✅ عبر أوامر npm أو pnpm أو Yarn |
| Python و Django و FastAPI و Flask | ✅ | ✅ |
| PHP و Composer و Laravel | ✅ | ✅ |
| XAMPP | ✅ منافذ MySQL و Apache و phpMyAdmin | – |
| ‎.NET | ✅ | ✅ |
| Flutter | ✅ | ✅ |
| Docker Compose | ✅ | ✅ |

**هذا هو الإصدار الأول.** اختُبر التشغيل مع خدمات Node.js و Python. باقي التقنيات تعمل بالطريقة نفسها، لكنها لم تُجرَّب بعد مع مشاريع حقيقية. إذا لم يعمل أحدها، فنرجو [الإبلاغ عنه](#الإبلاغ-عن-مشكلة).

يمكنك إضافة أي برنامج آخر كخدمة بنفسك. لا يحتوي DevDock على Node.js أو PHP أو Python أو Docker، بل يستخدم الموجود على جهازك.

### الخصوصية

- لا يحتاج البرنامج إلى حساب ولا يرسل بيانات استخدام، وتبقى مشاريعك على جهازك.
- يستخدم الشبكة فقط عندما ترسل طلبًا من فاحص الواجهات أو توافق على أمر تثبيت مثل <span dir="ltr">`npm ci`</span>. أما الخدمات التي تشغّلها فقد تستخدم الشبكة بنفسها.
- يحفظ بياناته في <span dir="ltr">`%LOCALAPPDATA%\MSS\DevDock`</span>، وكلمات المرور في Windows Credential Manager.
- يخفي كلمات المرور والرموز المعروفة في السجلات والتقارير. لا يمكنه التعرّف على كل الأسرار، فاقرأ التقرير قبل مشاركته.

### التحقق من الملف

افتح PowerShell في مجلد التحميل واكتب:

</div>

```powershell
Get-FileHash .\MSS-DevDock-*-Setup.exe
```

<div dir="rtl">

يجب أن تطابق القيمة تحت **Hash** قيمة SHA-256 المكتوبة في [صفحة الإصدار](../../releases/latest). إذا لم تتطابق، احذف الملف وحمّله من جديد.

### الإبلاغ عن مشكلة

[افتح بلاغًا جديدًا](../../issues/new) واذكر نوع المشروع، وماذا ضغطت، والرسالة التي أظهرها DevDock. تحتاج إلى حساب GitHub مجاني. البلاغات علنية، فلا تكتب فيها كلمات مرور أو شيفرة خاصة أو سجلات كاملة.

### إلغاء التثبيت

من **إعدادات** ويندوز افتح **التطبيقات** ثم **التطبيقات المثبتة**، وابحث عن MSS DevDock واختر **إلغاء التثبيت**. سيسألك إن كنت تريد حذف بيانات DevDock أيضًا. لا تُحذف مشاريعك أبدًا.

### الترخيص

استخدام DevDock مجاني في المنزل والعمل. لا يُسمح بنسخه للآخرين أو رفعه في مكان آخر أو بيعه أو تعديله دون إذن خطي. لمشاركته، أرسل رابط هذه الصفحة. الشروط الكاملة بالإنجليزية في [ملف الترخيص](LICENSE).

</div>

---

© 2026 MSS. All rights reserved. [License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
