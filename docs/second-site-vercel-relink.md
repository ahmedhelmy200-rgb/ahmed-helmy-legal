# النسخة الثانية ahmed-helmy-legal.vercel.app — حالة الربط وخطوة الإصلاح

## الحالة المؤكدة (2026-12-24)
- مشروع Vercel باسم `ahmed-helmy-legal` مربوط خطأً بمستودع `ahmedhelmy200-rgb/HELM-PORTAL`،
  وآخر نشر إنتاجي له من ذلك المستودع انتهى بـ ERROR (BUILD_FAILED)، فبقي النطاق على محتوى قديم مجمّد.
- مشروع `ahmed-helmy-legal-bowy` مربوط بالمستودع الصحيح `ahmedhelmy200-rgb/ahmed-helmy-legal`
  وينشر منه بنجاح (READY). بوابة حلم `helm-protal.vercel.app` هي المنصة الأساسية،
  والمكتبة القانونية فيها: https://helm-protal.vercel.app/PublicLegalLibrary
- أدوات Vercel المتاحة للمكتب لا تتضمن إعادة ربط مشروع قائم بمستودع آخر:
  `update_project` لا يقبل حقل مستودع Git، و`create_git_project` يصرّح أنه لا يعيد ربط
  مشروع قائم بالاسم نفسه. لذلك إعادة الربط خطوة يدوية واحدة في لوحة Vercel (أدناه)،
  ولا حاجة لحذف أي مشروع أو موقع.

## صفحة الانتشار الجاهزة
- `guides/ahmed-helmy-legal-office-uae.html` في هذا المستودع: صفحة غنية (خدمات مفصلة،
  خطوات تجهيز الملف، أسئلة شائعة، إخلاء مسؤولية، هاتف/واتساب +971542190900، صورة،
  SEO وschema LegalService/FAQ) بلا أي ادعاءات غير مؤكدة (لا أعداد قضايا ولا سنوات خبرة
  ولا ترخيص وزارة عدل ولا استشارة مجانية ولا خدمة 24 ساعة ولا شهادات).
- canonical الصفحة ذاتي على نطاق النسخة الثانية:
  https://ahmed-helmy-legal.vercel.app/guides/ahmed-helmy-legal-office-uae.html
- مجلد `guides/` يُنسخ كاملاً في البناء الحالي، فتُنشر الصفحة تلقائياً على النطاقين
  متى ارتبط مشروع النسخة الثانية بهذا المستودع، دون حذف أي محتوى من موقع bowy.
- CTA الرئيسي في الصفحة وكل صفحات المكتب: بوابة حلم، ثم المكتبة القانونية، وواتساب ثانوي.

## الخطوة اليدوية الدقيقة (مرة واحدة، دقيقتان)
1. افتح Vercel Dashboard → مشروع `ahmed-helmy-legal` → Settings → Git.
2. في Connected Git Repository اضغط Disconnect لفصل `HELM-PORTAL`
   (هذا يفصل الربط فقط، لا يحذف المشروع ولا النطاق ولا أي نشر سابق).
3. اضغط Connect Git Repository واختر GitHub ثم المستودع
   `ahmedhelmy200-rgb/ahmed-helmy-legal` والفرع `main`.
4. تأكد في Settings → Build and Deployment أن الإعدادات تأتي من `vercel.json`
   في المستودع (Framework: Other/بدون إطار، Root Directory: الجذر `./`)،
   وأزل أي Framework Preset قديم (Vite) إن ظهر متعارضاً.
5. Deployments → Redeploy لآخر نشر، أو ادفع أي commit جديد إلى `main`،
   ثم تحقق من https://ahmed-helmy-legal.vercel.app/ ومن صفحة الانتشار أعلاه.
6. ملحوظة: مشروعان مرتبطان بالمستودع نفسه أمر طبيعي في Vercel؛ سيبقى bowy كما هو.

## محاولة نشر مباشر على مشروع النسخة الثانية (2026-12-24)
- جُرّب نشر المستودع الصحيح مباشرة على مشروع `ahmed-helmy-legal` (production، commit fa79661)
  مرتين، وبعد ضبط Framework المشروع من Vite إلى بدون إطار مع build/output مطابقين لـ`vercel.json`.
- النتيجة في المرتين: ERROR فوري `BUILD_FAILED / Resource provisioning failed`
  (dpl_DwZPnUewrR67nSRc3KfCmfmYXJXJ ثم dpl_Em2A3XawZcdWLLZpzP1zQGbRFgCi)،
  وهو نفس فشل نشرات HELM-PORTAL على هذا المشروع، أي أن العطل في تجهيز موارد المشروع نفسه
  لدى Vercel لا في الكود. النطاق بقي على محتواه المجمد ولم يُحذف شيء.
- لذلك تبقى الخطوة اليدوية أعلاه (فصل HELM-PORTAL وربط المستودع الصحيح من لوحة Vercel)
  هي المسار، وإن استمر `Resource provisioning failed` بعد إعادة الربط فالمشروع يحتاج
  مراجعة دعم Vercel أو إنشاء مشروع جديد وربط النطاق به يدوياً من اللوحة (دون حذف القديم
  حتى يثبت الجديد).

## تحديث 2026-12-27 (حزمة رفع كفاءة)
- أُضيفت صفحتا فرع دبي `dubai.html` وفرع عجمان `ajman.html` وربطتا من الرئيسية والتواصل وتذييل كل الصفحات وصفحة الانتشار الجاهزة أعلاه، مع رابط تقييم Google وCTA واتساب/اتصال ثابت وشريط موبايل وSEO تقني (OG/Twitter/Breadcrumb/FAQ حيث يناسب) وsitemap محدّث.
- عند إعادة الربط اليدوية أعلاه سينشر هذا المستودع كاملاً على مشروع `ahmed-helmy-legal` أيضاً، فتظهر الصفحات الجديدة وصفحة الانتشار على النطاق الثالث دون حذف أي صفحة من موقع bowy، وبوابة حلم تبقى المنصة الأساسية في كل الروابط.
- ساعات العمل المنشورة سابقاً وعبارة «المقر الرئيسي: العين» بقيتا كما هما دون تأكيد جديد أو حذف، بانتظار تأكيد صاحب المكتب.
