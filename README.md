# مختبر الذاكرة الافتراضية وترحيل الصفحات | Virtual Memory & Paging Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة كمبيوتر | Computer Engineering

▶ **المعاينة الحية | Live preview:** https://murtaza-omr.github.io/virtual-memory-paging-lab/
📦 **المستودع | Repository:** https://github.com/Murtaza-omr/virtual-memory-paging-lab
🌐 **منصة المبرمج مرتضى | Mortada Platform:** https://murtaza-omr.github.io/

## العربية

مختبر حقيقي لخوارزميات استبدال الصفحات يعمل بالكامل في المتصفح على سلسلة مراجع يدخلها المستخدم — لا بيانات وهمية ولا نتائج مكتوبة سلفاً. أدوات مختبرات أنظمة التشغيل ومعمارية الحاسوب هذه منتشرة في جامعات أمريكا وأوروبا ونادرة بالعربية في الشرق الأوسط.

### الميزات الحقيقية
- خمس خوارزميات استبدال تُحسب فعلياً على نفس البيانات: **FIFO / LRU / OPT (حدّ نظري لا يُشغَّل عملياً) / Clock (الفرصة الثانية) / LFU**، مع جدول مقارنة ورسم أخطاء.
- **لوحة تحكم حية بارزة** بثمانية مؤشرات محسوبة من بياناتك: مراجع مُعالجة، أخطاء صفحات، معدل خطأ، إصابات، معدل إصابة، كتابات راجعة للصفحات المتّسخة، إصابة TLB، وزمن الوصول الفعّال EAT.
- **TLB حقيقي** بمحاكاة LRU وإبطال عند ترحيل الصفحة، وحساب EAT شفاف من عدّاداتك (إصابة/إخفاق TLB، خطأ صفحة، كتابة راجعة).
- كتابة تجعل الصفحة متّسخة بكتابة `w` بعد الرقم (مثل `5w`) وكتابات راجعة تُعدّ عند ترحيلها.
- **كشف شذوذ Belady** من بياناتك: منحنى أخطاء FIFO/LRU/OPT مقابل 1–10 إطارات.
- تحليل **مجموعة العمل** (نافذة 10) وخطر التخبّط Thrashing والصفحات المميزة.
- **ترجمة عنوان افتراضي إلى فعلي** بخريطة إطارات خطوة التشغيل الحالية — وخطأ صفحة صادق إن لم تكن الصفحة مقيمة.
- تشغيل خطوة بخطوة وتشغيل تلقائي مع شريط مراجع وإطارات متحركة، أمثلة جاهزة (كتاب مدرسي، Belady، حلقة، كتابة/اتّساخ)، مولّد نمط محلية ببذرة قابلة لإعادة الإنتاج يُكتب في الحقل لتعديله — نمط مولّد وليس بيانات مقاسة.
- حفظ السيناريو في المتصفح، تصدير CSV للخطوات وJSON كامل، ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد **صابونة AI** 🔴 يجيب عن المشروع وبياناتك الحالية محلياً والأسئلة العامة عبر موقع صابونة — دون أي مفتاح API.

### طريقة الاستخدام
1. اكتب سلسلة مراجع الصفحات (أرقام مفصولة بفواصل، `w` للكتابة) أو اختر مثالاً جاهزاً أو ولّد نمط محلية.
2. حرّك عدد الإطارات وحجم TLB، وعدّل الأزمنة إن أردت.
3. اضغط «احسب وقارن الخوارزميات الخمس» واقرأ لوحة التحكم وجدول المقارنة والرؤى.
4. شغّل خطوة بخطوة أو تلقائياً وشاهد الإطارات والترحيل والكتابات الراجعة.
5. جرّب ترجمة عنوان افتراضي (مثل `0x2A3F`) عند خطوتك الحالية، وصدّر CSV/JSON.

## English

A real page-replacement laboratory that runs entirely in your browser on a reference string you enter — no fake data, no pre-written results. Operating-system and computer-architecture labs like this are common in US and European universities and rare in Arabic in the Middle East.

### Real features
- Five replacement algorithms really computed on the same data: **FIFO / LRU / OPT (theoretical bound, not runnable in practice) / Clock (second chance) / LFU**, with a comparison table and fault chart.
- **Prominent live dashboard** with eight indicators computed from your data: processed references, page faults, fault rate, hits, hit rate, dirty write-backs, TLB hit rate, and effective access time (EAT).
- **Real TLB** with LRU simulation and invalidation on page eviction, plus transparent EAT from your counters (TLB hit/miss, page fault, write-back).
- Writes dirty a page via a `w` suffix (e.g. `5w`); write-backs are counted when dirty pages are evicted.
- **Belady's anomaly detection** from your data: FIFO/LRU/OPT faults vs 1–10 frames.
- **Working-set** analysis (window 10), thrashing risk, and distinct-page count.
- **Virtual → physical address translation** using the current playback frame map — with an honest page fault when the page is not resident.
- Step-by-step and auto playback with an animated reference tape and frames, presets (textbook, Belady, loop, writes/dirty), and a seeded reproducible locality-pattern generator written into the field for editing — a generated pattern, not measured data.
- Save the scenario in your browser, export steps CSV and full JSON, fully bilingual Arabic RTL / English LTR, and the **Sabouna AI** 🔴 assistant answering project and current-data questions locally and general questions via the Sabouna site — with no API key.

### How to use
1. Type a page reference string (comma-separated numbers, `w` for writes), pick a preset, or generate a locality pattern.
2. Set the frame count and TLB size, and adjust the timings if you like.
3. Press "Compute & compare all five algorithms" and read the dashboard, comparison table and insights.
4. Play step by step or automatically and watch frames, evictions and write-backs.
5. Translate a virtual address (e.g. `0x2A3F`) at your current step, and export CSV/JSON.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
