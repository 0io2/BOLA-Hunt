# BOLA Hunt — Architecture & Design

## Design movement
**Ops console / forensic observability**: لوحة تحقيق أمنية هادئة، عملية، عالية التباين، تستعير وضوح أدوات المراقبة دون مظهر عسكري أو زخرفة زائدة.

## Core principles
1. الدليل قبل الضجيج: كل نتيجة تحمل confidence وevidence واضحين.
2. الأمان الافتراضي: الجلسات مخفية، والفحص محلي/محاكاة في MVP.
3. قابلية المسح السريع: شريط جانبي، أرقام مختصرة، ومراتب خطورة واضحة.
4. ثنائية اللغة حقيقية: تبديل RTL/LTR يغير ترتيب اللوحة واتجاه النص.

## Color philosophy
خلفية حبرية شبه سوداء تمنح التركيز، مع cyan كإشارة للبيانات والعمليات، وamber للتحذير، وred للخطر، وmint للحالات السليمة. الألوان لا تستخدم للزينة؛ كل لون يعبّر عن حالة أو قرار.

## Layout paradigm
لوحة عمليات ذات rail جانبي ثابت وشريط علوي صغير، ثم مساحة عمل واسعة فيها ملخصات و"مسار فحص" رأسي بدل شبكة بطاقات متساوية.

## Signature elements
- بصمة شبكية خافتة في خلفية المساحة الرئيسية.
- شريط مؤشر cyan يوضح حالة الحملة.
- بطاقات الأدلة بخط monospace للطلبات والحقول.

## Typography
Inter للنصوص وIBM Plex Mono للأرقام والمسارات والـ evidence. العناوين كبيرة ومضغوطة، والشرح قصير.

## Brand essence
BOLA Hunt = "اعثر على تسريب الصلاحيات قبل أن يتحول إلى حادثة". الشخصية: دقيقة، مباشرة، مطمئنة.

## Brand voice
- "نتائج أقل، دليل أقوى."
- "افحص ما تملك أو ما لديك تصريح مكتوب لاختباره فقط."

## Wordmark & logo
رمز بصري عبارة عن قوسين متداخلين حول نقطة مضيئة، يرمز إلى مقارنة حسابين حول مورد واحد. ينفذ كـ CSS mark داخل الواجهة.

## Signature brand color
`#79F2D0` mint-cyan.

## Technical architecture
React + Vite + Tailwind CSS frontend with the managed Express/tRPC starter retained for future persistence. Current MVP keeps imported files, sessions, campaigns and findings in client state to avoid sending credentials to a server. `analyzer.ts` parses HAR/OpenAPI and generates deterministic local findings; it never performs network I/O.
