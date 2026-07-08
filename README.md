# my-tools — أدواتي لكل المشاريع

مجلد مركزي يحتوي على مراجع التصميم والمهارات القابلة للاستخدام في أي مشروع.

---

## الهيكل

```
D:\my-tools\
├── cinematic-refs\   ← 31 ملف HTML تأثيرات بصرية جاهزة
└── skills\           ← 27 مهارة لـ Claude Code
```

---

## cinematic-refs — الملفات الـ 31

افتح أي ملف في المتصفح مباشرة لترى التأثير.

| الملف | التأثير | الأفضل لـ |
|-------|---------|-----------|
| kinetic-marquee.html | شريط متحرك يتسارع بالتمرير | المراجعات |
| sticky-cards.html | كروت تتراكم عند التمرير | الأطباق / الخدمات |
| sticky-stack.html | كروت تنكشف بالتتالي | Features bar |
| cursor-reactive.html | توهج يتبع المؤشر | كل الصفحة ambient |
| spotlight-border.html | حدود تضيء بالمؤشر | كروت المنيو |
| mesh-gradient.html | خلفية ملونة حية | About / Contact |
| text-mask.html | كشف النص بالتمرير | عناوين الأقسام |
| zoom-parallax.html | طبقات بأعماق مختلفة | أقسام الصور |
| text-scramble.html | نص يتشوش ثم يتوضح | عناوين الـ Hero |
| image-trail.html | أثر صور خلف المؤشر | معارض الصور |
| curtain-reveal.html | ستارة تنفتح بالتمرير | انتقالات الأقسام |
| flip-cards.html | كروت تنقلب عند hover | عروض المنتجات |
| glitch-effect.html | تشويش رقمي | تأثيرات درامية |
| magnetic-grid.html | شبكة تنجذب للمؤشر | معارض الصور |

---

## skills — المهارات الـ 27

### مهارات التصميم البصري (الأهم)
- **impeccable** ← الأقوى: craft / bolder / animate / polish
- **design-taste-frontend** ← landing pages احترافية
- **high-end-visual-design** ← تصميم مستوى agency
- **redesign-existing-projects** ← ترقية مواقع موجودة
- **ui-ux-pro-max** ← 67 أسلوب، 96 لوحة ألوان

### مهارات متخصصة
- **extract-design-system** ← استخراج tokens من أي موقع
- **frontend-design** ← بناء واجهات من الصفر
- **image-to-code** ← تحويل صورة لكود
- **brandkit** ← هوية بصرية كاملة
- **full-output-enforcement** ← منع اختصار الكود

### مهارات الأنماط البصرية
- **minimalist-ui** ← تصميم نظيف ومبسط
- **industrial-brutalist-ui** ← brutalist style
- **gpt-taste** ← GSAP animations متقدمة

---

## كيف تستخدم في مشروع جديد

### الملفات المرجعية:
اذكر للـ Claude: "اقرأ D:\my-tools\cinematic-refs\kinetic-marquee.html"

### المهارات:
انسخ مجلد المهارة التي تريدها إلى مشروعك:
```
D:\my-tools\skills\impeccable  →  D:\your-project\assets\skills\impeccable
```
أو اذكر للـ Claude مباشرة: "استلهم من D:\my-tools\skills\impeccable\SKILL.md"

---

## إضافة أدوات جديدة

لإضافة مهارة جديدة:
```
npx skills add username/skill-name
ثم انسخها هنا من C:\Users\الوليدي\.agents\skills\skill-name
```

لإضافة ملف HTML جديد:
ضعه مباشرة في D:\my-tools\cinematic-refs\