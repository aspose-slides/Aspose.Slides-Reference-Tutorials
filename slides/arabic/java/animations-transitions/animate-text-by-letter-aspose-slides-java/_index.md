---
date: '2026-12-18'
description: تعلم كيفية تحريك النص حرفًا بحرف في Java باستخدام Aspose.Slides. يوضح
  لك هذا الدليل كيفية إضافة شكل بيضاوي java، وضبط تأخير الرسوم المتحركة، وحفظ العرض
  التقديمي كملف pptx.
images:
- /java/animations-transitions/animate-text-by-letter-aspose-slides-java/og-image.png
keywords:
- how to animate text
- animate text by letter
- add oval shape java
- aspose slides maven dependency
- set animation delay
lastmod: '2026-12-18'
og_description: تعلم كيفية تحريك النص حرفًا بحرف في Java باستخدام Aspose.Slides. يوضح
  لك هذا الدليل كيفية إضافة شكل بيضاوي java، وضبط تأخير الرسوم المتحركة، وحفظ العرض
  التقديمي كملف pptx.
og_image_alt: 'Developer guide: animate text by letter in Java with Aspose.Slides'
og_title: كيفية تحريك النص حرفًا بحرف في Java مع Aspose.Slides
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to animate text by letter in Java using Aspose.Slides. This
    guide covers setup, add oval shape java, set animation delay, and save presentation
    as pptx.
  headline: How to animate text by letter in Java using Aspose.Slides – A complete
    guide
  type: TechArticle
- questions:
  - answer: It’s a powerful API that lets developers create, edit, and render PowerPoint
      files without Microsoft Office.
    question: What is Aspose.Slides for Java?
  - answer: Call `setAnimateTextType(AnimateTextType.ByLetter)` on an `IEffect` attached
      to a shape containing text, then adjust the delay with `setDelayBetweenTextParts`.
    question: How do I animate text by letter using Aspose.Slides?
  - answer: Yes, use `setDelayBetweenTextParts(float)` to define the pause between
      each character; values can be negative for instant cascade or positive for slower
      effects.
    question: Can I customize animation timing in Aspose.Slides?
  - answer: Use `addAutoShape(ShapeType.Ellipse, x, y, width, height)` on the slide’s
      shape collection, then set its text frame.
    question: How do I add an oval shape in Java?
  - answer: A valid license is required for commercial deployments; a free trial suffices
      for development and testing.
    question: Do I need a license for production use?
  type: FAQPage
tags:
- animate text
- Aspose.Slides
- Java presentation automation
- PPTX animation
- Java tutorial
title: كيفية تحريك النص حرفًا بحرف في Java باستخدام Aspose.Slides – دليل كامل
url: /ar/java/animations-transitions/animate-text-by-letter-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# تحريك النص حرفًا بحرف في Java باستخدام Aspose.Slides

إنشاء عروض تقديمية جذابة أمر أساسي في بيئة الأعمال سريعة الخطى اليوم، و**كيفية تحريك النص** بفعالية يمكن أن تجعل شرائحك تبرز. في هذا البرنامج التعليمي ستكتشف كيفية تحريك النص حرفًا بحرف بحيث يظهر كل حرف بعد الآخر، مما يمنح عروضك مظهرًا مصقولًا واحترافيًا.

## إجابات سريعة
- **ما المكتبة المطلوبة؟** Aspose.Slides for Java  
- **هل يمكن إضافة شكل بيضاوي في Java؟** نعم – استخدم طريقة `addAutoShape`  
- **كيف أضبط تأخير الرسوم المتحركة؟** استدعِ `setDelayBetweenTextParts` على كائن التأثير  
- **هل أحتاج إلى ترخيص للإنتاج؟** الترخيص الدائم مطلوب؛ النسخة التجريبية المجانية تعمل للتطوير  
- **ما أدوات البناء المدعومة؟** Maven، Gradle، أو تحميل JAR يدويًا  
- **هل يمكن حفظ الملف كـ PPTX؟** نعم – استدعِ `presentation.save(..., SaveFormat.Pptx)`

## ما ستتعلمه
- **كيفية تحريك النص بحرف في شريحة PowerPoint** – جوهر *كيفية تحريك النص* في Java.  
- **إضافة شكل بيضاوي java** – إدراج إهليلج وإرفاق نص به.  
- **إعداد Aspose.Slides for Java** باستخدام Maven أو Gradle أو تحميل مباشر.  
- **تكوين توقيت الرسوم المتحركة java** للتحكم في سرعة تأثير الحرف‑بحرف.  
- **نصائح الأداء** لعروض تقديمية فعّالة من حيث الذاكرة.

## لماذا نُحرك النص حرفًا بحرف؟
تحريك كل حرف يجذب انتباه الجمهور، يعزز الرسائل الرئيسية، ويضيف عنصر سرد ديناميكي. يخلق كشفًا متدرجًا يحافظ على تفاعل المشاهدين، يبرز المصطلحات المهمة واحدةً تلو الأخرى، ويمنح المقدم تحكمًا دقيقًا في تدفق السرد، مما يجعل المعلومات المعقدة أسهل في الفهم.

## المتطلبات المسبقة
قبل أن نبدأ، تأكد من وجود ما يلي:

### المكتبات المطلوبة
- **Aspose.Slides for Java** – API الأساسي لإنشاء ومعالجة ملفات PowerPoint. يدعم **أكثر من 50 تنسيقًا للإدخال والإخراج** ويمكنه معالجة عروض تقديمية تصل إلى **1000 شريحة** دون تحميل الملف بالكامل في الذاكرة.  

### إعداد البيئة
- **IDE** – IntelliJ IDEA أو Eclipse (كلاهما يعملان بشكل ممتاز).  
- **أدوات البناء** – يُنصح باستخدام Maven أو Gradle لإدارة الاعتمادات.

### المتطلبات المعرفية
- مهارات برمجة Java أساسية.  
- إلمام بإضافة الاعتمادات في Maven/Gradle (مفيد لكن ليس إلزاميًا).

## إعداد Aspose.Slides for Java
يمكنك دمج Aspose.Slides في مشروعك بثلاث طرق. اختر ما يناسب سير عملك.

### Maven (اعتماد maven aspose slides)
أضف الاعتماد التالي إلى ملف `pom.xml` الخاص بك:
```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-slides</artifactId>
    <version>25.4</version>
    <classifier>jdk16</classifier>
</dependency>
```

### Gradle (اعتماد maven aspose slides)
أدرج هذا السطر في ملف `build.gradle` الخاص بك:
```gradle
implementation group: 'com.aspose', name: 'aspose-slides', version: '25.4', classifier: 'jdk16'
```

### تحميل مباشر
بدلاً من ذلك، يمكنك [تحميل أحدث نسخة](https://releases.aspose.com/slides/java/) مباشرةً من Aspose.

**الحصول على الترخيص** – لديك عدة خيارات:
- **تجربة مجانية** – تجربة لمدة 30 يومًا مع جميع الميزات. استخدم رابط **ابدأ التجربة المجانية**: [ابدأ التجربة المجانية](https://releases.aspose.com/slides/java/).  
- **ترخيص مؤقت** – اطلب ترخيص تقييم طويل الأمد عبر رابط **احصل على ترخيص مؤقت**: [احصل على ترخيص مؤقت](https://purchase.aspose.com/).  
- **شراء** – الاشتراك يفتح جميع إمكانيات الإنتاج: [شراء Aspose.Slides](https://purchase.aspose.com/buy).

بعد إضافة المكتبة، استورد الحزم المطلوبة في فئة Java الخاصة بك.

## دليل التنفيذ
فيما يلي نستعرض المهمتين الرئيسيتين: **تحريك النص حرفًا بحرف** و**إضافة شكل بيضاوي في Java**. كل خطوة تتضمن شرحًا مختصرًا يليه الكود الدقيق الذي يمكنك نسخه.

**التعريف:** `Presentation` هو الكائن الأعلى مستوى الذي يمثل ملف PowerPoint في الذاكرة.

### كيف تحرك النص حرفًا بحرف في Java؟
حمّل `Presentation` جديدًا، أدخل إهليلجًا، أرفق إطار نص، أنشئ تأثير “Appear”، اضبط `setDelayBetweenTextParts` على كائن التأثير، وأخيرًا احفظ الملف كـ PPTX. هذا التدفق الشامل يتطلب عددًا قليلًا من استدعاءات API ويعمل في أقل من ثانية لأحجام الشرائح النموذجية.

#### مرساة التعريف
`Presentation` هو كائن Aspose.Slides الأعلى مستوى الذي يمثل ملف PowerPoint في الذاكرة.

#### 1. إنشاء عرض تقديمي جديد
أولاً، أنشئ كائن `Presentation` جديد.
```java
Presentation presentation = new Presentation();
```

#### 2. إضافة شكل بيضاوي مع نص (add oval shape java)
`addAutoShape` يضيف شكلًا تلقائيًا جديدًا (مثل إهليلج) إلى الشريحة. `ShapeType.Ellipse` يحدد شكل إهليلج. بعد ذلك، ضع إهليلجًا على الشريحة الأولى وأعطه النص الذي تريد تحريكه.
```java
IAutoShape oval = presentation.getSlides().get_Item(0).getShapes().addAutoShape(
    ShapeType.Ellipse, 100, 100, 300, 150);
oval.getTextFrame().setText("The new animated text");
```

#### 3. الوصول إلى خط زمني للرسوم المتحركة
استرجع الخط الزمني للشريحة الأولى – هنا ستُرفق تأثير الرسوم المتحركة.
```java
IAnimationTimeLine timeline = presentation.getSlides().get_Item(0).getTimeline();
```

#### 4. إضافة تأثير ظهور
`IEffect` يمثل تأثيرًا متحركًا يُطبق على كائن شريحة. أنشئ تأثير “Appear” وأخبر Aspose.Slides بتحريك النص **بحرف**.
```java
IEffect effect = timeline.getMainSequence().addEffect(oval, 
    EffectType.Appear, EffectSubtype.None, EffectTriggerType.OnClick);
effect.setAnimateTextType(AnimateTextType.ByLetter);
```

**التعريف:** طريقة `setDelayBetweenTextParts` تحدد الفاصل الزمني بين الأحرف المتتالية في تحريك النص.

#### 5. ضبط توقيت تحريك النص
تحكم في سرعة ظهور كل حرف عن طريق ضبط الفاصل بين أجزاء النص.  
*(هنا نُحدد **تأخير الرسوم المتحركة**.)*
```java
effect.setDelayBetweenTextParts(-1.5f); // Adjust as needed
```

#### 6. حفظ العرض التقديمي (save as pptx)
`SaveFormat.Pptx` يشير إلى تنسيق ملف PPTX للحفظ. أخيرًا، اكتب الملف إلى القرص بتنسيق PPTX.
```java
String outFilePath = "YOUR_DOCUMENT_DIRECTORY/AnimateTextEffect_out.pptx";
presentation.save(outFilePath, SaveFormat.Pptx);
```

> **نصيحة احترافية:** استخدم تأخيرًا سالبًا (كما هو موضح) للحصول على تدفق فوري، أو قيمة موجبة لإبطاء الرسوم المتحركة.

### إضافة أشكال مع نص – شرح مفصل (add oval shape java)

#### مرساة التعريف
`IAutoShape` هو الواجهة التي تمثل أي شكل تلقائي، مثل إهليلج، يمكنه احتواء إطار نص.

#### 1. تهيئة عرض تقديمي جديد
```java
Presentation presentation = new Presentation();
```

#### 2. إدراج شكل بيضاوي وتعيين نصه
```java
IAutoShape oval = presentation.getSlides().get_Item(0).getShapes().addAutoShape(
    ShapeType.Ellipse, 100, 100, 300, 150);
oval.getTextFrame().setText("The new animated text");
```

#### 3. حفظ الملف الناتج (save as pptx)
```java
String outFilePath = "YOUR_DOCUMENT_DIRECTORY/ShapeWithText_out.pptx";
presentation.save(outFilePath, SaveFormat.Pptx);
```

## كيف تحرك النص حرفًا بحرف في Java؟
حمّل عرضًا تقديميًا، أضف شكلًا يحتوي على نص، أرفق تأثير “Appear”، اضبط خاصية `AnimateTextType` للتأثير إلى `ByLetter`، واختياريًا عدل التأخير. استدعاءات API هي `presentation.getSlides().get_Item(0).getShapes().addAutoShape(...)`، `slide.getTimeline().getMainSequence().addEffect(...)`، `effect.setAnimateTextType(AnimateTextType.ByLetter)`، و `effect.setDelayBetweenTextParts(value)`. ينتج عن هذه السلسلة كشفًا سلسًا حرفًا بحرف ببضع أسطر من الشيفرة.

## كيف تضيف شكلًا بيضاويًا في Java؟
استدعِ `slide.getShapes().addAutoShape(ShapeType.Ellipse, x, y, width, height)` لإنشاء إهليلج، ثم استخدم `shape.getTextFrame().setText("Your text")` لإدراج التسمية المطلوبة. يُعامل الإهليلج كأي شكل تلقائي آخر، لذا يمكنك تنسيقه بالتعبئات، الحدود، والدوران قبل إضافة الرسوم المتحركة. يتيح لك هذا النهج وضع رسومات معنونة في أي موضع على الشريحة دون الحاجة إلى ملفات صور خارجية.

## كيف تضبط تأخير الرسوم المتحركة للنص؟
استدعِ `effect.setDelayBetweenTextParts(delay)` حيث `delay` هو قيمة عائمة تمثل الثواني بين كل حرف. القيم الموجبة تبطئ التدفق، بينما القيم السالبة تجعل الأحرف تظهر فورًا في دفعة واحدة. تعديل هذه الخاصية يتيح لك ضبط الإيقاع ليتناسب مع إيقاع العرض أو لمزامنته مع إشارات صوتية.

## تطبيقات عملية
تحريك النص وإضافة الأشكال يمكن أن يرفع من جودة العديد من العروض:

| السيناريو | كيف يساعد |
|----------|-----------|
| **شرائح تعليمية** | يبرز المصطلحات الرئيسية واحدةً تلو الأخرى، مما يحافظ على تركيز الطلاب. |
| **عروض مقترحات الأعمال** | يجذب الانتباه إلى الأرقام أو المعالم الحرجة. |
| **عروض التسويق** | يخلق عروض منتجات ديناميكية تُبهِر العملاء. |

يمكنك أيضًا دمج هذه التقنيات مع توليد شرائح مدفوع بالبيانات، من خلال إمداد المحتوى من قواعد البيانات أو ملفات CSV.

## اعتبارات الأداء
- **اجعل الأشكال خفيفة** – تجنّب الهندسة المعقدة الزائدة.  
- **حرّر العروض** عند الانتهاء (مثلًا `presentation.dispose();`) لتحرير الذاكرة.  
- **استخدم التحسين المدمج** – Aspose.Slides يوفر `presentation.getSlides().optimizeResources();` لتقليل البصمة الذاكرية.

## المشكلات الشائعة والحلول
- **أخطاء مسار الملف** – تأكد من وجود `YOUR_DOCUMENT_DIRECTORY` وأنه قابل للكتابة.  
- **اعتمادات مفقودة** – تأكد من أن إحداثيات Maven/Gradle تتطابق مع إصدار JDK الخاص بك.  
- **الرسوم المتحركة غير مرئية** – تحقق من أن نوع مشغل التأثير يتطابق مع إعدادات انتقال الشريحة.

## الأسئلة المتكررة

**س: ما هو Aspose.Slides for Java؟**  
ج: هو API قوي يتيح للمطورين إنشاء وتحرير وعرض ملفات PowerPoint دون الحاجة إلى Microsoft Office.

**س: كيف أحرك النص حرفًا بحرف باستخدام Aspose.Slides؟**  
ج: استدعِ `setAnimateTextType(AnimateTextType.ByLetter)` على `IEffect` مرفقًا بشكل يحتوي على نص، ثم اضبط التأخير باستخدام `setDelayBetweenTextParts`.

**س: هل يمكنني تخصيص توقيت الرسوم المتحركة في Aspose.Slides؟**  
ج: نعم، استخدم `setDelayBetweenTextParts(float)` لتحديد الفاصل بين كل حرف؛ القيم السالبة لتدفق فوري والقيم الموجبة لتأثير أبطأ.

**س: كيف أضيف شكلًا بيضاويًا في Java؟**  
ج: استخدم `addAutoShape(ShapeType.Ellipse, x, y, width, height)` على مجموعة الأشكال في الشريحة، ثم عيّن إطار النص الخاص به.

**س: هل أحتاج إلى ترخيص للاستخدام الإنتاجي؟**  
ج: الترخيص الصالح مطلوب للنشر التجاري؛ التجربة المجانية تكفي للتطوير والاختبار.

**س: كيف أحفظ الملف كـ PPTX؟**  
ج: استدعِ `presentation.save("output.pptx", SaveFormat.Pptx);` كما هو موضح في أمثلة الشيفرة.

## موارد إضافية
- [Aspose.Slides Java Reference](https://reference.aspose.com/slides/java/)  
- [Aspose.Slides Releases](https://releases.aspose.com/slides/java/)  
- [Buy Aspose.Slides](https://purchase.aspose.com/buy)  
- [Start Free Trial](https://releases.aspose.com/slides/java/)  

---

**آخر تحديث:** 2026-12-18  
**تم الاختبار مع:** Aspose.Slides 25.4 (مصنف JDK 16)  
**المؤلف:** Aspose  

## دروس ذات صلة

- [Aspose Slides Maven Dependency – Animate PowerPoint with Java](/slides/java/animations-transitions/master-aspose-slides-java-powerpoint-animations/)
- [Save PowerPoint with Animation Using Aspose.Slides for Java](/slides/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/)
- [aspose slides maven - Master Advanced Slide Animations in Java](/slides/java/animations-transitions/advanced-slide-animations-aspose-slides-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}