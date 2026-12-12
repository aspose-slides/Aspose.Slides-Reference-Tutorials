---
date: '2026-12-12'
description: تعلم كيفية إضافة fly animation إلى PowerPoint باستخدام Aspose.Slides
  for Java، وتكوين تبعية Maven، وتعيين مشغل animation، وحفظ العرض التقديمي مع animation.
images:
- /java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/og-image.png
keywords:
- fly animation powerpoint
- change animation direction
- set animation trigger
- save powerpoint animation
- aspose slides dependency
lastmod: '2026-12-12'
og_description: تعلم كيفية إضافة fly animation إلى PowerPoint باستخدام Aspose.Slides
  for Java، وتكوين تبعية Maven، وتعيين مشغل animation، وحفظ العرض التقديمي مع animation.
og_image_alt: 'Developer guide: add fly animation PowerPoint using Aspose.Slides for
  Java'
og_title: إضافة fly animation إلى PowerPoint باستخدام Aspose.Slides for Java
schemas:
- author: Aspose
  dateModified: '2026-12-12'
  description: Learn how to add fly animation PowerPoint using Aspose.Slides for Java,
    configure the Maven dependency, set animation trigger, and save the presentation
    with animation.
  headline: Add fly animation PowerPoint with Aspose.Slides for Java
  type: TechArticle
- description: Learn how to add fly animation PowerPoint using Aspose.Slides for Java,
    configure the Maven dependency, set animation trigger, and save the presentation
    with animation.
  name: Add fly animation PowerPoint with Aspose.Slides for Java
  steps:
  - name: initialize the presentation object
    text: 'Create and initialize a `Presentation` object that points to your existing
      PowerPoint file: Here, we’re opening an existing presentation named `Presentation1.pptx`.
      The constructor automatically parses the file structure, making every slide
      and shape available through the object model.'
  - name: access the target slide and shape
    text: 'Retrieve the first slide and its first auto‑shape (which contains the text
      you want to animate): We assume the shape is an `AutoShape` with a text frame,
      which is the most common container for paragraph‑level animations.'
  - name: apply the fly animation effect
    text: 'Add a **fly animation PowerPoint** effect to the first paragraph of the
      shape. This example configures the animation to fly in from the left and trigger
      on a mouse click: The `EffectTriggerType` enum determines when the animation
      starts (e.g., `OnClick` or `AfterPrevious`). The `EffectSubtype` enum '
  - name: save the presentation with animation
    text: 'Persist the changes by saving the file. This step **saves the presentation
      with animation** intact: Saving as `SaveFormat.Pptx` guarantees that all animation
      data is written to the output file.'
  type: HowTo
- questions:
  - answer: Modify the `EffectSubtype` parameter in the `addEffect()` call to `Right`,
      `Top`, or `Bottom`.
    question: How do I change the animation direction?
  - answer: Yes. Loop through each paragraph in the shape’s text frame and call `addEffect`
      for each one.
    question: Can I apply the fly animation to multiple paragraphs at once?
  - answer: Double‑check your Maven/Gradle configuration, ensure the correct classifier
      (`jdk16`), and verify that the Aspose license is correctly loaded.
    question: What should I do if I encounter errors during setup?
  - answer: Visit the [temporary Aspose license page](https://purchase.aspose.com/temporary-license/)
      and follow the request process.
    question: How do I obtain a temporary Aspose license for testing?
  - answer: Wrap file‑access and animation code in try‑catch blocks, and always close
      the `Presentation` object in a finally block or use try‑with‑resources.
    question: What is the best way to handle exceptions when working with presentations?
  type: FAQPage
tags:
- fly animation powerpoint
- Aspose.Slides
- Java animation
- PowerPoint API
- slide automation
title: إضافة fly animation إلى PowerPoint باستخدام Aspose.Slides for Java
url: /ar/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إضافة حركة طيران PowerPoint باستخدام Aspose.Slides for Java

## مقدمة

في هذا الدليل ستكتشف **كيفية إضافة حركة طيران إلى ملفات PowerPoint** مع الحفاظ على الرسوم المتحركة المتقدمة. ستتعلم تطبيق تأثير الطيران على فقرة، ضبط مشغل الرسوم المتحركة، وإنشاء ملف `.pptx` نهائي يبدو تمامًا كعرض شرائح تم إنشاؤه يدويًا. باستخدام **Aspose.Slides for Java**، يمكنك أتمتة إنشاء العروض التقديمية على الخادم دون الحاجة إلى تثبيت Microsoft Office، وهو مثالي للمعالجة الدفعية، خدمات الويب، وأنابيب CI.

## إجابات سريعة
- **ما المكتبة التي تضيف حركة طيران إلى PowerPoint؟** Aspose.Slides for Java.  
- **أي أداة بناء يمكنني استخدامها؟** يدعم كل من Maven (`aspose‑slides` Maven dependency) وGradle.  
- **كيف أضبط مشغل الرسوم المتحركة؟** استخدم `EffectTriggerType.OnClick` أو `AfterPrevious` في استدعاء `addEffect`.  
- **هل يمكنني الاختبار دون ترخيص مدفوع؟** نعم—استخدم نسخة تجريبية مجانية أو **ترخيص Aspose مؤقت** أثناء التطوير.  
- **ما الصيغة التي يجب حفظها للحفاظ على الرسوم المتحركة؟** احفظ كـ `.pptx`؛ الصيغ القديمة تحذف بيانات الرسوم المتحركة.  

## لماذا تستخدم Aspose.Slides for Java؟

حمّل عرضك التقديمي، طبّق حركة طيران، واحفظه—كل ذلك في كتلتين من التعليمات البرمجية الموجزة. يدعم Aspose.Slides **أكثر من 50 صيغة إدخال وإخراج** ويمكنه معالجة العروض التقديمية التي تحتوي على **أكثر من 500 شريحة** دون تحميل الملف بالكامل إلى الذاكرة، مما يجعله أحد أكثر مكتبات Java قابلية للتوسع لأتمتة الشرائح.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من أن لديك:

- **مجموعة تطوير جافا (JDK) 16 أو أعلى** مثبتة.  
- بيئة تطوير متكاملة (IDE) مثل IntelliJ IDEA أو Eclipse أو NetBeans.  
- إلمام أساسي بـ I/O للملفات في جافا وأدوات بناء Maven أو Gradle.  

### المكتبات المطلوبة
- **Aspose.Slides for Java** – الإصدار 25.4 أو أحدث (يوصى بأحدث إصدار).  

### المتطلبات المعرفية
- فهم إنشاء كائنات الفئات في جافا ومعالجة الاستثناءات.  
- الإلمام بمفاهيم PowerPoint مثل الشرائح، الأشكال، وتأثيرات الرسوم المتحركة.

## إعداد Aspose.Slides for Java

للبدء، أضف مكتبة Aspose.Slides إلى مشروعك.

### تبعية Maven لـ Aspose Slides
أضف هذه التبعية إلى ملف `pom.xml` الخاص بك:
```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-slides</artifactId>
    <version>25.4</version>
    <classifier>jdk16</classifier>
</dependency>
```

### إعداد Gradle
تضمين هذا في ملف `build.gradle` الخاص بك:
```gradle
implementation group: 'com.aspose', name: 'aspose-slides', version: '25.4', classifier: 'jdk16'
```

### تحميل مباشر
حمّل أحدث نسخة من [إصدارات Aspose.Slides for Java](https://releases.aspose.com/slides/java/).

#### خطوات الحصول على الترخيص
- **نسخة تجريبية مجانية** – ابدأ بنسخة تجريبية لاستكشاف جميع الميزات.  
- **ترخيص مؤقت** – احصل على ترخيص مؤقت للوصول الكامل أثناء التطوير.  
- **شراء** – فكر في ترخيص كامل للنشر في بيئات الإنتاج.

بعد إكمال الإعداد، دعنا ننتقل إلى تنفيذ تأثير **حركة طيران PowerPoint**.

## كيفية إضافة حركة طيران PowerPoint باستخدام Aspose.Slides for Java

فيما يلي دليل خطوة بخطوة يرافقك خلال العملية بالكامل، من تحميل الملف إلى حفظ النتيجة المتحركة.

### ما هي فئة Presentation؟

فئة `Presentation` هي الكائن الأعلى مستوى في Aspose.Slides الذي يمثل ملف PowerPoint واحد في الذاكرة. تمنحك وصولًا برمجيًا إلى الشرائح، الأشكال، وجداول توقيت الرسوم المتحركة، مما يتيح تعديلًا كاملاً دون تشغيل PowerPoint.

حمّل ملف المصدر، عدّله، ثم احفظه مرة أخرى—كل ذلك دون لمس نظام الملفات حتى استدعاء `save` النهائي.

### الخطوة 1: تهيئة كائن العرض التقديمي

أنشئ وتهيئ كائن `Presentation` يشير إلى ملف PowerPoint الموجود لديك:
```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
Presentation presentation = new Presentation(dataDir + "/Presentation1.pptx");
```
هنا، نفتح عرضًا تقديميًا موجودًا اسمه `Presentation1.pptx`. يقوم المُنشئ تلقائيًا بتحليل بنية الملف، مما يجعل كل شريحة وشكل متاحين عبر نموذج الكائن.

### الخطوة 2: الوصول إلى الشريحة والشكلة المستهدفة

استرجع الشريحة الأولى وأول شكل تلقائي (AutoShape) يحتوي على النص الذي تريد تحريكه:
```java
ISlide slide = presentation.getSlides().get_Item(0);
IAutoShape autoShape = (IAutoShape) slide.getShapes().get_Item(0);
```
نفترض أن الشكل هو `AutoShape` يحتوي على إطار نص، وهو الحاوية الأكثر شيوعًا لتطبيق الرسوم المتحركة على مستوى الفقرة.

### الخطوة 3: تطبيق تأثير حركة الطيران

أضف تأثير **حركة طيران PowerPoint** إلى الفقرة الأولى من الشكل. يضبط هذا المثال الرسوم المتحركة لتظهر من اليسار وتُشغَّل عند النقر بالفأرة:
```java
IParagraph paragraph = autoShape.getTextFrame().getParagraphs().get_Item(0);
IEffect effect = slide.getTimeline().getMainSequence().addEffect(
    paragraph,
    EffectType.Fly,
    EffectSubtype.Left,
    EffectTriggerType.OnClick
);
```
تحدد قيمة تعداد `EffectTriggerType` متى يبدأ الرسوم المتحركة (مثلاً `OnClick` أو `AfterPrevious`).

تحدد قيمة تعداد `EffectSubtype` اتجاه حركة الطيران (مثلاً `Left`، `Right`).

يمكنك تغيير `EffectSubtype` إلى `Right` أو `Top` أو `Bottom` لتعديل الاتجاه، وتعديل `EffectTriggerType` إلى `AfterPrevious` إذا كنت تفضّل بدءًا تلقائيًا.

#### ضبط مشغل الرسوم المتحركة

معامل `EffectTriggerType` يتيح لك **ضبط سلوك مشغل الرسوم المتحركة**. `OnClick` ينتظر نقرة المستخدم، بينما `AfterPrevious` يبدأ تلقائيًا بعد انتهاء الرسوم المتحركة السابقة.

### الخطوة 4: حفظ العرض التقديمي مع الرسوم المتحركة

احفظ التغييرات عن طريق حفظ الملف. هذه الخطوة **تحفظ العرض التقديمي مع الرسوم المتحركة** كما هي:
```java
presentation.save("YOUR_OUTPUT_DIRECTORY/AnimationEffectinParagraph.pptx", SaveFormat.Pptx);
```
الحفظ كـ `SaveFormat.Pptx` يضمن كتابة جميع بيانات الرسوم المتحركة إلى ملف الإخراج.

## التطبيقات العملية

يمكن استخدام حركات الطيران في العديد من السيناريوهات الواقعية:

- **عروض تقديمية تعليمية** – إبراز المفاهيم الرئيسية أو كشف النقاط النقطية واحدة تلو الأخرى.  
- **اجتماعات الشركات** – تسليط الضوء على النتائج الفصلية، المخططات، أو المبادرات الإستراتيجية.  
- **حملات تسويقية** – إنشاء عروض إطلاق منتجات ديناميكية تجذب انتباه الجمهور.  

نظرًا لأن الناتج هو ملف `.pptx` قياسي، فإن أي عارض عروض تقديمية حديث (PowerPoint، Google Slides، LibreOffice) سيعرض الرسوم المتحركة بشكل صحيح.

## اعتبارات الأداء

على الرغم من قوة Aspose.Slides، احرص على مراعاة النصائح التالية للحفاظ على الأداء الأمثل:

- **تخصيص مساحة كومة كافية** – قد تتطلب العروض الكبيرة (مئات الشرائح) `-Xmx2g` أو أكثر.  
- **التخلص من الموارد بسرعة** – استخدم try‑with‑resources أو كتلة `finally` لإغلاق كائن `Presentation`.  
- **تجنب الحلقات غير الضرورية** – عالج فقط الشرائح والأشكال التي تحتاجها؛ العمليات الضخمة قد تزيد من ضغط الذاكرة.  
- **القياس** – عادةً ما يتم معالجة مجموعة من 200 شريحة في أقل من ثانيتين على خادم قياسي بثمانية نوى.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **OutOfMemoryError** عند معالجة ملفات كبيرة | زيادة مساحة كومة JVM (`-Xmx`) ومعالجة الشرائح على دفعات. |
| خطأ **License not found** | حمّل ملف الترخيص المؤقت أو المشتري قبل إنشاء كائن `Presentation`. |
| **Animation not visible after saving** | تحقق من أنك حفظت كـ `SaveFormat.Pptx`؛ الصيغ القديمة تحذف بيانات الرسوم المتحركة. |

## الأسئلة المتكررة

**س: كيف أغيّر اتجاه الرسوم المتحركة؟**  
ج: عدّل معامل `EffectSubtype` في استدعاء `addEffect()` إلى `Right` أو `Top` أو `Bottom`.

**س: هل يمكنني تطبيق حركة الطيران على عدة فقرات في آن واحد؟**  
ج: نعم. كرّر عبر كل فقرة في إطار نص الشكل واستدعِ `addEffect` لكل واحدة.

**س: ماذا أفعل إذا واجهت أخطاء أثناء الإعداد؟**  
ج: تحقق مرة أخرى من إعدادات Maven/Gradle، تأكد من اختيار المصنف الصحيح (`jdk16`)، وتأكد من تحميل ترخيص Aspose بشكل صحيح.

**س: كيف أحصل على ترخيص Aspose مؤقت للاختبار؟**  
ج: زر [صفحة الترخيص المؤقت لـ Aspose](https://purchase.aspose.com/temporary-license/) واتبع عملية الطلب.

**س: ما هي أفضل طريقة للتعامل مع الاستثناءات عند العمل مع العروض التقديمية؟**  
ج: احيط كود الوصول إلى الملفات والرسوم المتحركة بكتل try‑catch، وتأكد دائمًا من إغلاق كائن `Presentation` في كتلة finally أو استخدم try‑with‑resources.

## الموارد

- **التوثيق**: [Aspose.Slides Java Reference](https://reference.aspose.com/slides/java/)  
- **التنزيل**: [Latest Releases](https://releases.aspose.com/slides/java/)  
- **الشراء**: [Buy Aspose.Slides](https://purchase.aspose.com/buy)  
- **نسخة تجريبية**: [Get a Free License](https://releases.aspose.com/slides/java/)  
- **ترخيص مؤقت**: [Apply for Temporary Access](https://purchase.aspose.com/temporary-license/)  
- **الدعم**: [Aspose Forums](https://forum.aspose.com/c/slides/11)

ابدأ بأتمتة مجموعات الشرائح اليوم واستمتع بزيادة الإنتاجية التي تأتي من إضافة الرسوم المتحركة المتقدمة برمجيًا.

---

**آخر تحديث:** 2026-12-12  
**تم الاختبار مع:** Aspose.Slides for Java 25.4 (مصنف jdk16)  
**المؤلف:** Aspose

## دروس ذات صلة

- [إنشاء PowerPoint ديناميكي Java – دليل أنواع الرسوم المتحركة في Aspose.Slides](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)
- [كيفية إنشاء أداة تحليل الرسوم المتحركة - استرجاع تأثيرات رسوم PowerPoint باستخدام Aspose.Slides for Java](/slides/java/animations-transitions/retrieve-powerpoint-animations-aspose-slides-java/)
- [كيفية ضبط الانتقالات في شرائح PowerPoint باستخدام Aspose.Slides for Java](/slides/java/animations-transitions/master-slide-transitions-aspose-slides-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}