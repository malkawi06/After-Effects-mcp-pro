<div dir="rtl">

# After Effects MCP Pro

[![الإصدار](https://img.shields.io/badge/version-1.6.0-FF5A1F)](CHANGELOG.md) [![الترخيص: MIT](https://img.shields.io/badge/license-MIT-1F2937)](LICENSE) [![MCP](https://img.shields.io/badge/MCP-server-8D1E2D)](https://modelcontextprotocol.io) [![Tests](https://github.com/malkawi06/After-Effects-mcp-pro/actions/workflows/test.yml/badge.svg)](https://github.com/malkawi06/After-Effects-mcp-pro/actions/workflows/test.yml) [![M8ven Trust](https://m8ven.ai/badge/mcp/malkawi06/after-effects-mcp-pro)](https://m8ven.ai/mcp/malkawi06/after-effects-mcp-pro?s=readme)

**بيخلّي Claude يشتغل جوّا After Effects كأنه مصمم موشن خبير: بيبني، وبيشوف شو عمل، وبينتقد شغله، وبيعمل render، وكل هاد بأقل عدد توكنز ممكن.**

![Hello wink](docs/hello-wink.gif)

## الفيديو التعريفي

![معاينة الفيديو التعريفي](docs/promo-preview.webp)

*معاينة من الفيديو الكامل (56 ثانية، 1080p، 60 فريم)، انعمل من برومت واحد بهالأداة.*

## شغل معمول بالأداة

هاي مقاطع حقيقية عملها Claude جوّا After Effects بهالأداة، لإطلاقات وحملات حقيقية. كل معاينة هي 6 ثواني بدون صوت من الفيديو الكامل.

**iPad Market (9:16)**

<p>
<img src="docs/showcase/ipad-make-your-move.webp" width="180" alt="Make Your Move">
<img src="docs/showcase/ipad-website-comes-alive.webp" width="180" alt="The Website Comes Alive">
<img src="docs/showcase/ipad-art-of-ipad.webp" width="180" alt="The Art of iPad">
</p>

**ابتكر و Be The Spark (16:9)**

<p>
<img src="docs/showcase/ibtakir-60s.webp" width="260" alt="ابتكر">
<img src="docs/showcase/ibtakir-stomp.webp" width="260" alt="Ibtakir Stomp">
<img src="docs/showcase/be-the-spark.webp" width="260" alt="Be The Spark">
</p>

**RoboCraft 2.0 (9:16):** سلسلة الريلز اليومية

<p>
<img src="docs/showcase/robocraft-reel-1.webp" width="120" alt="ريل 1">
<img src="docs/showcase/robocraft-reel-2.webp" width="120" alt="ريل 2">
<img src="docs/showcase/robocraft-reel-3.webp" width="120" alt="ريل 3">
<img src="docs/showcase/robocraft-reel-4.webp" width="120" alt="ريل 4">
<img src="docs/showcase/robocraft-reel-5.webp" width="120" alt="ريل 5">
<img src="docs/showcase/robocraft-reel-6.webp" width="120" alt="ريل 6">
</p>

**فيديوهات شرح بالموشن (16:9):** Control The Motion و Mars Among Us

<p>
<img src="docs/showcase/control-the-motion.webp" width="380" alt="Control The Motion">
<img src="docs/showcase/mars-among-us.webp" width="380" alt="Mars Among Us">
</p>

## ليش بدك تجربها؟

- **جملة وحدة بتصير فيديو كامل:** Claude بيبني الطبقات والكيفريمات والكاميرا والانتقالات جوّا After Effects، وبتحصل على مشروع حقيقي بتقدر تفتحه وتعدّل عليه.
- **الموسيقى أولًا:** بيقرأ الضربة، ويحدد الـ drops والـ breaks، ويحط القصّات على الضربة مع مؤثر صوتي عند كل ضربة.
- **بيراجع شغله بنفسه:** بيفحص الفريمات والتوقيت والصوت قبل الـ render، ولما يلقى مشكلة بيقولك شو تصلح.
- **جاهزة للعربي:** كتابة من اليمين لليسار، وخطوط Google بتشتغل فورًا.
- **آمنة افتراضيًا:** الكود الخام مطفي لحد ما تفعّله، والملفات بتنكتب بمجلد واحد، وكل استدعاء بيتسجّل بدون محتواه.

## شو الفرق عن غيره؟

- **مش أوامر محدودة:** Claude بيقدر يعمل أي إشي إله scripting بـ After Effects، عن طريق ExtendScript ومكتبة حركة جاهزة اسمها AEH.
- **بيشوف شغله:** أداة `ae_review` بترجعله فريمات المقطع، وتحتها شريط فيه الحركة والـ keyframes وموجة الصوت، ومعها فحوصات تلقائية: الحواف، والفريمات الفاضية، والـ easing، والـ motion blur، وتزامن الصوت.
- **تزامن حقيقي مع الموسيقى:** بيحلّل الأغنية (الـ kick والـ snare، والأقسام الهادية والقوية، والـ drop والـ break)، وبيحط markers، وبيفحص إذا كل قصّة واقعة على ضربة. ومكتبة مؤثرات صوتية (SFX) بتحفظ لحظة الضربة بكل صوت وبتنزّلها بالضبط على الفريم اللي بدك ياه.
- **خطوط ولقطات شاشة:** بيثبّت خطوط Google المجانية، وبيعرض 3 خيارات تختار منها، والخط بيشتغل فورًا بدون تسجيل خروج، وبيصوّر نافذة After Effects نفسها.
- **بيفهم الـ reference:** بتعطيه فيديو أو صورة، وهو بيحلّلهم وبيعمل زيهم أو بيطوّر عليهم.
- **Render بالخلفية:** باستخدام `aerender`، فـ After Effects ما بيعلق.
- **صوت:** بيولّد voice-over بأصوات النظام.
- **ذاكرة اختيارية:** بيحفظ ستايلك أو دروس أو recipes بس لما تطلب منه.
- **أمان:** بيتصل بس من نفس الجهاز (127.0.0.1) بمفتاح سري، وكل أمر بيتسجّل بالـ panel، وفي زر بيوقف تنفيذ الكود الحر.

## التوكنز

| الشي | قبل | بعد |
|---|---:|---:|
| تعريفات الأدوات (بتنبعت مع كل رسالة) | 1,625 (10 أدوات) | **1,792 (14 أداة)** |
| فحص comp فيه 10 layers | 1,430 | **518** |
| كود مقطع الـ Hello (ExtendScript عادي مقابل AEH) | 4,001 | **1,362** |
| مراجعة بصرية بـ 12 فريم | 1,533 | **1,202** |

## التثبيت

> 📘 الدليل الكامل خطوة بخطوة، مع طريقة الاستخدام وحل المشاكل، موجود بـ [docs/SETUP.md](docs/SETUP.md)

1. شغّل `install\install-windows.ps1`.
2. من After Effects روح على Preferences ← Scripting & Expressions وفعّل **Allow Scripts to Write Files and Access Network**، وبعدين اعمل restart للبرنامج.
3. نزّل [`after-effects-mcp-pro.mcpb`](https://github.com/malkawi06/After-Effects-mcp-pro/raw/main/install/after-effects-mcp-pro.mcpb) من مجلد `install` وثبّته بـ Claude Desktop (Settings ← Extensions).
4. اختياري: ضيف `skill/SKILL.md` كـ skill.

## التشغيل كل مرة

1. افتح After Effects، والـ bridge بيشتغل لحاله بالخلفية.
2. إذا بدك تشوفه: Window ← Extensions ← **Claude Bridge**. إذا النقطة خضرا، يعني جاهز.
3. بـ Claude اكتب: "Check the After Effects connection"، وبعدها اطلب أي إشي بالكلام العادي.

إذا النقطة حمرا، أو ما ظهر بالقائمة، أو Claude ما وصل للـ panel، شوف قسم Troubleshooting بـ [docs/SETUP.md](docs/SETUP.md).

## المطوّر

**محمد ملكاوي** · [@malkawi06](https://github.com/malkawi06)

طالب شبكات وأمن سيبراني من الأردن، بيشتغل على مشاريع بتجمع بين الذكاء الاصطناعي والتصميم والهاردوير. محمد صاحب فكرة After Effects MCP Pro: هو اللي حدّد المتطلبات (جودة احترافية، مراجعة بصرية ذاتية، ذاكرة اختيارية، أقل استهلاك توكنز)، وهو اللي اختبرها على After Effects حقيقي. الكود انكتب بالتعاون مع Claude من Anthropic.

التفاصيل الكاملة موجودة بـ [README.md](README.md).

</div>
