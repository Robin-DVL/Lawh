<picture>
  <source media="(prefers-color-scheme: light)" srcset="images/lawh-banner-light.png">
  <img src="images/lawh-banner-dark.png" width="100%" alt="لوح: عارض ملفات PDF وPowerPoint للعرض أمام الطلاب والجمهور">
</picture>

<div dir="rtl">

### [تنزيل لوح 1.0.11](installer/Lawh-Setup-1.0.11.exe?raw=true)

ويندوز 10 و11 (64 بت)، 21.4 ميغا. [بصمة الملف SHA-256](installer/Lawh-Setup-1.0.11.exe.sha256)، و[الإصدارات السابقة وسجل التغييرات](update).

لوح برنامج صغير لعرض ملفات PDF وPowerPoint من مجلد واحد، للي يشرح أو يعرض من أكثر من ملف في نفس الجلسة. تفتح المجلد مرة وحدة، والملفات تطلع على جنب والشرائح على الجنب الثاني، وتضغط <kbd>F5</kbd> وتعرض.

<p align="center">
  <img src="images/app-dark-ar.png" width="100%" alt="واجهة لوح بالعربي: قائمة الملفات، والشريحة في النص، والشرائح المصغرة على الجنب">
</p>

## وش يسوي

يفتح ملفات `.pdf` و`.pptx` و`.ppt` من نفس المجلد، ويرتّبها بالاسم مع رقم كل ملف ونوعه. ملفات PowerPoint يحوّلها مرة وحدة بالخلفية ويحفظها، فالمرة الجاية تنفتح على طول. والماكرو اللي داخل ملفات PowerPoint ما تشتغل أبداً.

وقت العرض تتنقّل بالأسهم أو المسافة أو ريموت العرض، و<kbd>Shift</kbd> مع السهم ينقلك للملف اللي بعده بدون ما تطلع من ملء الشاشة. رقم الشريحة يطلع تحت يمين، وتقدر تسوّد الشاشة بـ <kbd>B</kbd> أو تبيّضها بـ <kbd>W</kbd>. وفيه خيار ينقلك للملف التالي لحاله بعد آخر شريحة.

الواجهة عربي وإنجليزي، بثيم داكن أو فاتح.

<table>
<tr>
<td width="50%" align="center"><img src="images/start-dark-ar.png" alt="شاشة البداية لاختيار المجلد"><br><sub>شاشة البداية</sub></td>
<td width="50%" align="center"><img src="images/settings-dark-ar.png" width="80%" alt="نافذة الإعدادات"><br><sub>الإعدادات</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="images/app-light-en.png" alt="لوح بالثيم الفاتح والواجهة الإنجليزية"><br><sub>الثيم الفاتح بالإنجليزي</sub></td>
</tr>
</table>

## وش يحتاج

ملفات PDF تشتغل على أي جهاز ويندوز بدون أي برنامج ثاني.

ملفات PowerPoint يحوّلها لوح قبل العرض، فيحتاج Microsoft PowerPoint مثبّت ومفعّل على الجهاز. لو ما عندك PowerPoint، يكفي [LibreOffice](https://www.libreoffice.org/download/download/) المجاني، بس PowerPoint أسرع والشكل يطلع أقرب للأصل.

## التثبيت

**1. نزّل الملف** من الرابط فوق. اسمه `Lawh-Setup-1.0.11.exe`. لو المتصفح قال إن الملف ما يتنزّل كثير، اختر الاحتفاظ به (Keep).

**2. شغّله.** أول مرة غالباً يطلع لك تحذير ويندوز «Windows protected your PC». هذا التحذير يطلع لأي برنامج جديد ما عليه شهادة توقيع مدفوعة، ولوح ما عليه شهادة للحين. اضغط **More info**، وبعدها **Run anyway**.

<table>
<tr>
<td width="50%" align="center"><img src="images/install/smartscreen-1.png" alt="تحذير Windows protected your PC، ورابط More info تحت النص"><br><sub>اضغط More info</sub></td>
<td width="50%" align="center"><img src="images/install/smartscreen-2.png" alt="نفس التحذير بعد More info، ويطلع زر Run anyway"><br><sub>بعدها Run anyway</sub></td>
</tr>
</table>

لو تبي تتأكد إن الملف هو نفسه اللي نشرته، قارن بصمته قبل التشغيل. شغّل هذا في PowerShell داخل مجلد التنزيلات، والرقم اللي يطلع لازم يطابق اللي في ملف [`.sha256`](installer/Lawh-Setup-1.0.11.exe.sha256):

```powershell
Get-FileHash .\Lawh-Setup-1.0.11.exe -Algorithm SHA256
```

**3. كمّل خطوات المثبّت.** كلها «التالي» إلا إذا تبي تغيّر شي. المثبّت يحط لوح في حسابك أنت، فما يطلب صلاحية المسؤول.

<table>
<tr>
<td width="50%" align="center"><img src="images/install/setup-1-welcome.png" alt="شاشة الترحيب في مثبّت لوح"><br><sub>الترحيب</sub></td>
<td width="50%" align="center"><img src="images/install/setup-2-folder.png" alt="شاشة اختيار مكان التثبيت"><br><sub>مكان التثبيت، واتركه مثل ما هو</sub></td>
</tr>
<tr>
<td align="center"><img src="images/install/setup-3-shortcut.png" alt="خيار إنشاء اختصار على سطح المكتب"><br><sub>اختصار على سطح المكتب لو تبيه</sub></td>
<td align="center"><img src="images/install/setup-4-ready.png" alt="شاشة جاهز للتثبيت وزر تثبيت"><br><sub>اضغط «تثبيت»</sub></td>
</tr>
</table>

**4. افتح لوح** من قائمة ابدأ أو من الاختصار، واختر المجلد اللي فيه ملفاتك.

## التحديث

نزّل ملف الإصدار الجديد من هنا، وبعدها في لوح افتح الإعدادات واضغط «تحديث من ملف» واختر الملف. لوح يتأكد إن الملف موقّع مني قبل ما يثبّته، ويرفض أي ملف معدّل أو أقدم من نسختك. إعداداتك تبقى مثل ما هي.

## الحذف

من الإعدادات داخل لوح: «حذف البرنامج…». أو من إعدادات ويندوز ← التطبيقات. ملفاتك وعروضك ما تنحذف.

## اختصارات الكيبورد

| الاختصار | وش يسوي |
|---|---|
| <kbd>→</kbd> <kbd>↓</kbd> <kbd>Space</kbd> <kbd>Enter</kbd> | الشريحة التالية |
| <kbd>←</kbd> <kbd>↑</kbd> <kbd>Backspace</kbd> | الشريحة السابقة |
| <kbd>Home</kbd> / <kbd>End</kbd> | أول شريحة / آخر شريحة |
| <kbd>Shift</kbd> + <kbd>↓</kbd> / <kbd>↑</kbd> | الملف التالي / السابق، حتى أثناء العرض |
| <kbd>Ctrl</kbd> + <kbd>→</kbd> / <kbd>←</kbd> | الملف التالي / السابق |
| <kbd>Tab</kbd> | قائمة الملفات أثناء العرض |
| <kbd>F5</kbd> أو <kbd>F11</kbd> | العرض بملء الشاشة |
| <kbd>Esc</kbd> | الخروج من العرض |
| <kbd>B</kbd> / <kbd>W</kbd> | شاشة سوداء / بيضاء أثناء العرض |
| <kbd>Ctrl</kbd> + <kbd>F</kbd> | البحث في الملفات |
| <kbd>Ctrl</kbd> + <kbd>,</kbd> | الإعدادات |

## لو صار عندك خطأ

كل رسالة خطأ في لوح معها رمز، مثل `L-101`. شرح كل رمز وطريقة حله في [صفحة رموز الأخطاء](errors). ولو ما انحلت، افتح بلاغ في [Issues](https://github.com/Robin-DVL/Lawh/issues) واكتب الرمز واسم الملف، ولو تقدر أرفق ملف السجل `lawh.log` (مكانه مكتوب في نفس الصفحة).

## الأمان

نزّل لوح من هذي الصفحة بس. أي نسخة من مكان ثاني ممكن تكون معدّلة.

كل ملف تثبيت رسمي فيه توقيع رقمي مني، ولوح نفسه يتحقق منه وقت التحديث. البرنامج ما يرسل أي شي من جهازك لأي مكان، وملفاتك وإعداداتك تبقى عندك.

## كيف انبنى لوح

انبنى لوح بمساعدة الذكاء الاصطناعي، باستخدام Claude من شركة Anthropic، وتحت إشرافي. أنا اللي أقرر وش ينضاف، وأراجع كل تغيير وأجربه قبل ما ينزل أي إصدار.

## الرخصة

لوح مجاني، وكوده المصدري غير منشور. جميع الحقوق محفوظة.

يستخدم لوح مكتبات مفتوحة المصدر، أهمها Qt for Python (PySide6) تحت رخصة LGPL-3.0، وPDFium لعرض ملفات PDF. أسماؤها ورخصها وروابط كودها المصدري في ملف `THIRD_PARTY_NOTICES.txt` ومجلد `licenses` داخل مجلد البرنامج بعد التثبيت. مكتبات Qt ملفات DLL منفصلة داخل مجلد `_internal`، وتقدر تستبدلها بنسخة متوافقة تبنيها بنفسك.

</div>
