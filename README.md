# ⚡ After Effects Clone — Fully Dynamic

محاكي احترافي لبرنامج **Adobe After Effects** يعمل بالكامل داخل المتصفح، مبني بـ **HTML5** و **CSS3** و **JavaScript** خالص (بدون مكتبات خارجية)، مع واجهة داكنة احترافية، لوحة Timeline تفاعلية، نظام Keyframes، مكتبة تأثيرات ديناميكية، وتصدير بصيغ متعددة.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Version](https://img.shields.io/badge/version-2.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---👨‍💻 المطور
humzahali182-spec

📧 البريد الإلكتروني: humzahali182@gmail.com

🐙 GitHub: @humzahali182-spec

## ✨ المزايا

### 🖥️ واجهة احترافية (AE-like UI)
- ✅ **شريط قوائم كامل**: File, Edit, Composition, Layer, Effect, Animation, View, Window, Help
- ✅ **قوائم منسدلة مع Submenus** — File → Import → File/Image Sequence/Placeholder
- ✅ **شريط أدوات (Toolbar)** — 14 أداة مع Tooltips واختصارات
- ✅ **4 لوحات رئيسية**:
  - 📁 **Project Panel** — شجرة المشروع (Root, Compositions, Footage, Solids)
  - 🎞️ **Composition Panel** — معاينة اللوحة مع تحكم في التكبير
  - 🎛️ **Effect Controls Panel** — خصائص الطبقة المحددة
  - 🎬 **Timeline Panel** — قائمة الطبقات + مسارات زمنية + Keyframes
- ✅ **شريط حالة (Status Bar)** — الوقت، الـ Composition، الـ FPS، التكبير، الأداة، وقت الـ Render
- ✅ **نظام Tabs** — Project / Comp / Effect Controls / Info / Timeline / Graph Editor

### 🎬 إدارة الطبقات (Layers)
- ✅ **إنشاء طبقات**: Text, Solid, Shape, Adjustment, Null Object
- ✅ **تحديد متعدد** (`Ctrl+A`) / إلغاء التحديد (`Ctrl+Shift+A`)
- ✅ **إخفاء / قفل** لكل طبقة (أيقونات 👁 و 🔒)
- ✅ **تكرار** (`Ctrl+D`) — ينسخ الطبقة مع إزاحة بسيطة
- ✅ **قص / نسخ / لصق** (`Ctrl+X/C/V`) — مع الحافظة (Clipboard)
- ✅ **إعادة تسمية** — عبر Prompt
- ✅ **ترتيب الطبقات**: Bring to Front / Forward / Backward / Send to Back
- ✅ **حذف** (`Delete`)

### 🎞️ Timeline تفاعلية
- ✅ **Time Ruler** — مسطرة زمنية بنقر للانتقال
- ✅ **Playhead** — مؤشر أحمر متحرك يتبع الوقت الحالي
- ✅ **Track Clips** — مقاطع ملونة لكل طبقة حسب مدتها
- ✅ **Keyframes** — ماسات صفراء تظهر على المسار
- ✅ **تشغيل / إيقاف** (`Space`) — مع `requestAnimationFrame`
- ✅ **عرض الوقت بصيغة Timecode** — `HH:MM:SS:FF`

### 🎛️ خصائص الطبقات (Properties)
- ✅ **Opacity** (0-100%) مع سلايدر
- ✅ **Rotation** (-180 إلى 180°)
- ✅ **Scale** (10-300%)
- ✅ **Blur** (0-20px)
- ✅ **Position X / Y** (نسبة مئوية 0-100%)
- ✅ **Fill Color** — منتقي ألوان
- ✅ **Text Properties**: النص، حجم الخط، لون النص
- ✅ **Stopwatch (⏱)** — لتفعيل/إلغاء Keyframes لكل خاصية

### ⏱️ نظام Keyframes
- ✅ **إضافة Keyframe** تلقائياً عند تغيير خاصية مفعّلة
- ✅ **تحديث Keyframe موجود** إذا كان الوقت قريباً (< 50ms)
- ✅ **توليد تلقائي (Interpolation)** — Linear بين القيم
- ✅ **تطبيق مباشر أثناء التشغيل**
- ✅ **عرض الماسات** على Timeline

### ✨ مكتبة التأثيرات (14 تأثير)
| التأثير | الوصف |
|---------|-------|
| 🌫 **Gaussian Blur** | تمويه غاوسي |
| 💡 **Glow** | توهج خارجي |
| 📳 **Shake** | اهتزاز عشوائي |
| 🔍 **Zoom Blur** | تكبير مؤقت |
| 🔄 **Rotate** | دوران 360° |
| 🌈 **Color Shift** | تدوير الألوان (Hue) |
| 🌓 **Fade In/Out** | تلاشي |
| 🏀 **Bounce** | ارتداد |
| 〰 **Wiggle** | اهتزاز دوراني |
| 🔴 **Chromatic Aberration** | انزياح لوني |
| ⚫ **Vignette** | تظليل الحواف |
| 🎞 **Film Grain** | حبيبات فيلم |
| 🟦 **Pixelate** | بكسلة |
| 🌊 **Wave Warp** | تموج |

> 💡 كل تأثير يعمل **بشكل مرئي فوري** (Animated Demo) عند اختياره، ويُسجَّل في قائمة تأثيرات الطبقة.

### 🎨 اللوحة (Composition Canvas)
- ✅ **سحب وإفلات الطبقات** (Drag & Drop) — لتغيير X/Y
- ✅ **8 مقابض تحجيم** (Resize Handles) — 4 زوايا + 4 حواف
- ✅ **أداة التدوير** (Rotation Tool) — بالسحب
- ✅ **إنشاء أشكال بالسحب** (Rect / Ellipse) — Drag to Draw
- ✅ **Grid & Snap** — شبكة قابلة للتبديل + التصاق
- ✅ **Zoom** — من 10% إلى 400% مع أزرار − / + / Fit / Fit Window
- ✅ **Outline Selection** — إطار سماوي حول الطبقة المحددة

### 💾 التصدير (Export)
- ✅ **JSON Project** (`.json`) — يحتوي على الـ Composition والطبقات والـ Keyframes
- ✅ **HTML Preview** (`.html`) — صفحة تعرض ملخص المشروع
- ✅ **SVG Snapshot** (`.svg`) — تحويل الطبقات إلى SVG
- ✅ **Text Info** (`.txt`) — ملخص نصي
- ✅ **تخصيص اسم الملف** — قبل التصدير

### ⚡ إضافات احترافية
- ✅ **Undo / Redo** — حتى 100 خطوة (`Ctrl+Z` / `Ctrl+Shift+Z`)
- ✅ **إشعارات Toast** — تنبيهات ملونة لكل إجراء
- ✅ **Help Search** — بحث في المساعدة (اكتب `keyboard` أو `about` واضغط Enter)
- ✅ **Modal Dialog** — لكل عملية (New Comp, New Solid, New Text, Export, Shortcuts)
- ✅ **تصميم متجاوب** — يعمل على جميع الشاشات (Grid Layout)
- ✅ **Scrollbar داكن مخصص** — متناسق مع الواجهة

---

## 🚀 التشغيل

### الطريقة 1: مباشرة في المتصفح
افتح ملف `index.html` في أي متصفح حديث — لا يحتاج تثبيت أو خادم.

### الطريقة 2: عبر خادم محلي
```bash
# باستخدام Python
python -m http.server 8000

# أو باستخدام Node.js
npx serve
