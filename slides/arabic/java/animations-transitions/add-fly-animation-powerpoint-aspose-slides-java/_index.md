---
date: '2026-12-05'
description: تعلم كيفية حفظ PowerPoint مع الرسوم المتحركة باستخدام Aspose.Slides for
  Java، وكيفية إضافة الرسوم المتحركة، وكيفية تكوين تبعية Aspose Slides Maven.
images:
- /java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/og-image.png
keywords:
- how to save powerpoint with animation
- apply fly effect powerpoint
- save powerpoint with animation java
- aspose slides maven dependency
- java add slide animation
lastmod: '2026-12-05'
og_description: كيفية حفظ PowerPoint مع الرسوم المتحركة باستخدام Aspose.Slides for
  Java. يوضح هذا الدليل كيفية إضافة تأثير الطيران، وتكوين Maven، وإنشاء شرائح ديناميكية
  تحافظ على جميع بيانات الرسوم المتحركة دون تغيير.
og_image_alt: 'Developer guide: save PowerPoint with animation using Aspose.Slides
  for Java'
og_title: كيفية حفظ PowerPoint مع الرسوم المتحركة باستخدام Aspose.Slides
schemas:
- author: Aspose
  dateModified: '2026-12-05'
  description: Learn how to save PowerPoint with animation using Aspose.Slides for
    Java, how to add animation, and how to configure the Aspose Slides Maven dependency.
  headline: How to save PowerPoint with animation using Aspose.Slides for Java
  type: TechArticle
- description: Learn how to save PowerPoint with animation using Aspose.Slides for
    Java, how to add animation, and how to configure the Aspose Slides Maven dependency.
  name: How to save PowerPoint with animation using Aspose.Slides for Java
  steps:
  - name: initialize the presentation object
    text: 'Create and initialize a `Presentation` object that points to your existing
      PowerPoint file: Here, we’re opening an existing presentation named `Presentation1.pptx`.
      The constructor automatically parses the file structure, making every slide
      and shape available through the object model.'
  - name: access the target slide and shape
    text: 'Retrieve the first slide and its first auto‑shape (which contains the text
      you want to animate): `AutoShape` is a shape type that can contain a text frame.
      We assume the shape is an `AutoShape` with a text frame, which is the most common
      container for paragraph‑level animations.'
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
- save PowerPoint
- Aspose.Slides
- Java animation
- fly animation
- PowerPoint API
title: كيفية حفظ PowerPoint مع الرسوم المتحركة باستخدام Aspose.Slides for Java
url: /ar/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية حفظ PowerPoint مع الرسوم المتحركة باستخدام Aspose.Slides for Java

## مقدمة

في هذا الدليل ستكتشف **كيفية حفظ PowerPoint** مع الحفاظ على الرسوم المتحركة المتقدمة. ستتعلم إضافة تأثير الطيران إلى فقرة، تكوين مشغل الرسوم المتحركة، وإنشاء ملف `.pptx` نهائي يبدو تمامًا كعرض شرائح تم إنشاؤه يدويًا. باستخدام **Aspose.Slides for Java**، يمكنك أتمتة إنشاء العروض التقديمية على الخادم دون الحاجة إلى تثبيت Microsoft Office، وهو مثالي للمعالجة الدفعية، خدمات الويب، وأنابيب CI.

## إجابات سريعة
- **ما المكتبة التي تضيف تأثير الطيران إلى PowerPoint؟** Aspose.Slides for Java.  
- **ما أداة البناء التي يمكنني استخدامها؟** كل من Maven (`aspose‑slides` Maven dependency) و Gradle مدعومان.  
- **كيف أضبط مشغل الرسوم المتحركة؟** استخدم `EffectTriggerType.OnClick` أو `AfterPrevious` في استدعاء `addEffect`.  
- **هل يمكنني الاختبار بدون ترخيص مدفوع؟** نعم—استخدم نسخة تجريبية مجانية أو **ترخيص Aspose مؤقت** أثناء التطوير.  
- **ما الصيغة التي يجب حفظها للحفاظ على الرسوم المتحركة؟** احفظ كـ `.pptx`؛ الصيغ القديمة تحذف بيانات الرسوم المتحركة.  

## لماذا تستخدم Aspose.Slides for Java؟

معالجة Aspose.Slides for Java **أكثر من 500 مجموعة شرائح** في أقل من 5 ثوانٍ على خادم 8 نوى نموذجي، وتدعم **أكثر من 50 صيغة إدخال وإخراج** بما في ذلك PPTX و PDF و HTML وأنواع الصور. تعمل المكتبة بالكامل دون اتصال، لذا لا تحتاج أبدًا إلى تثبيت Microsoft Office، مما يلغي مخاوف الترخيص لأتمتة جانب الخادم.

## المتطلبات المسبقة

قبل أن تبدأ، تحقق من أنك تمتلك:

- **Java Development Kit (JDK) 16 أو أعلى** مثبت.  
- بيئة تطوير متكاملة (IDE) مثل IntelliJ IDEA أو Eclipse أو NetBeans.  
- إلمام أساسي بملفات I/O في Java وأدوات البناء Maven أو Gradle.  

### المكتبات المطلوبة
- **Aspose.Slides for Java** – الإصدار 25.4 أو أحدث (يوصى بأحدث إصدار).  

### المتطلبات المعرفية
- فهم إنشاء كائنات Java ومعالجة الاستثناءات.  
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
ضمن هذا في ملف `build.gradle` الخاص بك:
```gradle
implementation group: 'com.aspose', name: 'aspose-slides', version: '25.4', classifier: 'jdk16'
```

### تحميل مباشر
قم بتنزيل أحدث إصدار من [Aspose.Slides for Java releases](https://releases.aspose.com/slides/java/).

#### خطوات الحصول على الترخيص
- **نسخة تجريبية مجانية** – ابدأ بنسخة تجريبية لاستكشاف جميع الميزات.  
- **ترخيص مؤقت** – احصل على ترخيص مؤقت للوصول الكامل أثناء التطوير.  
- **شراء** – فكر في ترخيص كامل للنشر في بيئات الإنتاج.

بعد إكمال الإعداد، دعنا ننتقل إلى تنفيذ تأثير **الرسوم المتحركة الطائرة في PowerPoint**.

## كيفية حفظ PowerPoint مع الرسوم المتحركة باستخدام Aspose.Slides for Java؟

حمّل ملف PPTX المصدر، طبّق تأثير الطيران على الفقرة المطلوبة، اضبط المشغل، ثم احفظ الملف كـ `SaveFormat.Pptx`. هذه العملية ذات الثلاث خطوات تحافظ على كل الرسوم المتحركة، الانتقالات، وخصائص الأشكال، مما يضمن أن المخرجات تتصرف تمامًا كعرض تم إنشاؤه يدويًا عند فتحه في PowerPoint أو Google Slides أو LibreOffice.

### ما هي فئة Presentation؟

فئة `Presentation` تمثل ملف PowerPoint في الذاكرة، وتوفر الوصول إلى الشرائح، الأشكال، والرسوم المتحركة. تقوم بإنشاء مثيل `Presentation`، تعديل نموذج الكائن الخاص به، وأخيرًا تستدعي `save` لكتابة جميع التغييرات—بما في ذلك بيانات الرسوم المتحركة—إلى ملف جديد. لأن الـ API يعمل بالكامل في الذاكرة، يمكنك ربط تعديلات متعددة دون عمليات I/O على القرص الوسيطة، مما يسرّع سيناريوهات المعالجة الدفعية.

### الخطوة 1: تهيئة كائن العرض

أنشئ وقم بتهيئة كائن `Presentation` يشير إلى ملف PowerPoint الحالي لديك:
```java
String dataDir = "YOUR_DOCUMENT_DIRECTORY";
Presentation presentation = new Presentation(dataDir + "/Presentation1.pptx");
```
هنا، نفتح عرضًا موجودًا اسمه `Presentation1.pptx`. يقوم المُنشئ تلقائيًا بتحليل بنية الملف، مما يجعل كل شريحة وشكل متاحًا عبر نموذج الكائن.

### الخطوة 2: الوصول إلى الشريحة والشكلة المستهدفة

استرجع الشريحة الأولى وشكلها الأول auto‑shape (الذي يحتوي على النص الذي تريد تحريكه): `AutoShape` هو نوع من الأشكال يمكنه احتواء إطار نص. نفترض أن الشكل هو `AutoShape` يحتوي على إطار نص، وهو الحاوية الأكثر شيوعًا لتحريكات الفقرات.
```java
ISlide slide = presentation.getSlides().get_Item(0);
IAutoShape autoShape = (IAutoShape) slide.getShapes().get_Item(0);
```

### الخطوة 3: تطبيق تأثير الرسوم المتحركة الطائر

أضف تأثير **الرسوم المتحركة الطائرة في PowerPoint** إلى الفقرة الأولى من الشكل. يضبط هذا المثال التحريك ليظهر من اليسار ويُشغل عند النقر بالفأرة:
```java
IParagraph paragraph = autoShape.getTextFrame().getParagraphs().get_Item(0);
IEffect effect = slide.getTimeline().getMainSequence().addEffect(
    paragraph,
    EffectType.Fly,
    EffectSubtype.Left,
    EffectTriggerType.OnClick
);
```
تحدد تعداد `EffectTriggerType` متى يبدأ التحريك (مثلاً `OnClick` أو `AfterPrevious`).  
تحدد تعداد `EffectSubtype` اتجاه التحريك الطائر (مثلاً `Left`، `Right`).  
يمكنك تغيير `EffectSubtype` إلى `Right` أو `Top` أو `Bottom` لتعديل الاتجاه، وتعديل `EffectTriggerType` إلى `AfterPrevious` إذا كنت تفضل بدءًا تلقائيًا.

#### تكوين مشغل الرسوم المتحركة

معامل `EffectTriggerType` يتيح لك **تكوين سلوك مشغل الرسوم المتحركة**. `OnClick` ينتظر نقرة المستخدم، بينما `AfterPrevious` يبدأ تلقائيًا بعد انتهاء التحريك السابق.

### الخطوة 4: حفظ العرض مع الرسوم المتحركة

احفظ التغييرات عن طريق حفظ الملف. هذه الخطوة **تحفظ العرض مع الرسوم المتحركة** دون فقدان:
```java
presentation.save("YOUR_OUTPUT_DIRECTORY/AnimationEffectinParagraph.pptx", SaveFormat.Pptx);
```
الحفظ كـ `SaveFormat.Pptx` يضمن كتابة جميع بيانات الرسوم المتحركة إلى ملف الإخراج.

## التطبيقات العملية

يمكن استخدام الرسوم المتحركة الطائرة في العديد من السيناريوهات الواقعية:

- **العروض التعليمية** – إبراز المفاهيم الرئيسية أو كشف نقاط القائمة واحدةً تلو الأخرى.  
- **الاجتماعات المؤسسية** – تسليط الضوء على النتائج ربع السنوية، الرسوم البيانية، أو المبادرات الاستراتيجية.  
- **حملات التسويق** – إنشاء عروض إطلاق منتجات ديناميكية تجذب انتباه الجمهور.  

نظرًا لأن المخرجات هي `.pptx` قياسي، فإن أي عارض عروض حديث (PowerPoint أو Google Slides أو LibreOffice) سيعرض الرسوم المتحركة بشكل صحيح.

## اعتبارات الأداء

بينما Aspose.Slides قوية، احرص على مراعاة النصائح التالية للحفاظ على الأداء المثالي:

- **تخصيص مساحة heap كافية** – قد تتطلب العروض الكبيرة (مئات الشرائح) `-Xmx2g` أو أكثر.  
- **تحرير الموارد بسرعة** – استخدم try‑with‑resources أو كتلة `finally` لإغلاق كائن `Presentation`.  
- **تجنب الحلقات غير الضرورية** – عالج فقط الشرائح والأشكال التي تحتاجها؛ العمليات الضخمة قد تزيد من ضغط الذاكرة.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **OutOfMemoryError** عند معالجة ملفات كبيرة | زيادة مساحة الذاكرة JVM (`-Xmx`) ومعالجة الشرائح على دفعات. |
| خطأ **License not found** | حمّل ملف الترخيص المؤقت أو المشتري قبل إنشاء كائن `Presentation`. |
| **Animation not visible after saving** | تحقق من أنك حفظت كـ `SaveFormat.Pptx`؛ الصيغ القديمة تحذف بيانات الرسوم المتحركة. |

## الأسئلة المتكررة

**س: كيف أغيّر اتجاه الرسوم المتحركة؟**  
قم بتعديل معامل `EffectSubtype` في استدعاء `addEffect()` إلى `Right` أو `Top` أو `Bottom`.

**س: هل يمكنني تطبيق الرسوم المتحركة الطائرة على فقرات متعددة في آن واحد؟**  
نعم. قم بالتكرار عبر كل فقرة في إطار النص الخاص بالشكل واستدعِ `addEffect` لكل واحدة.

**س: ماذا أفعل إذا واجهت أخطاء أثناء الإعداد؟**  
تحقق مرة أخرى من إعدادات Maven/Gradle، تأكد من المصنف الصحيح (`jdk16`)، وتأكد من تحميل ترخيص Aspose بشكل صحيح.

**س: كيف أحصل على ترخيص Aspose مؤقت للاختبار؟**  
قم بزيارة [صفحة الترخيص المؤقت لـ Aspose](https://purchase.aspose.com/temporary-license/) واتبع عملية الطلب.

**س: ما هي أفضل طريقة للتعامل مع الاستثناءات عند العمل مع العروض؟**  
ضع كود الوصول إلى الملفات والرسوم المتحركة داخل كتل try‑catch، وتأكد دائمًا من إغلاق كائن `Presentation` في كتلة finally أو استخدم try‑with‑resources.

## الموارد

- **التوثيق**: [Aspose.Slides Java Reference](https://reference.aspose.com/slides/java/)  
- **التنزيل**: [Latest Releases](https://releases.aspose.com/slides/java/)  
- **الشراء**: [Buy Aspose.Slides](https://purchase.aspose.com/buy)  
- **نسخة تجريبية مجانية**: [Get a Free License](https://releases.aspose.com/slides/java/)  
- **ترخيص مؤقت**: [Apply for Temporary Access](https://purchase.aspose.com/temporary-license/)  
- **الدعم**: [Aspose Forums](https://forum.aspose.com/c/slides/11)

ابدأ بأتمتة عروض الشرائح الخاصة بك اليوم واستمتع بزيادة الإنتاجية التي تأتي من إضافة الرسوم المتحركة المتقدمة برمجيًا.

**آخر تحديث:** 2026-12-05  
**تم الاختبار مع:** Aspose.Slides for Java 25.4 (مصنف jdk16)  
**المؤلف:** Aspose

## الدروس ذات الصلة

- [إنشاء Powerpoint ديناميكي Java – دليل أنواع الرسوم المتحركة في Aspose.Slides](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)
- [كيفية إنشاء أداة تحليل الرسوم المتحركة - استرجاع تأثيرات PowerPoint باستخدام Aspose.Slides for Java](/slides/java/animations-transitions/retrieve-powerpoint-animations-aspose-slides-java/)
- [كيفية ضبط الانتقالات في شرائح PowerPoint باستخدام Aspose.Slides for Java](/slides/java/animations-transitions/master-slide-transitions-aspose-slides-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}