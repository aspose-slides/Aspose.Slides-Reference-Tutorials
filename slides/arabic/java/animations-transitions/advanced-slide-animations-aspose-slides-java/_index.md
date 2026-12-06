---
date: '2026-12-06'
description: كيفية إضافة animation إلى شرائح PowerPoint باستخدام Aspose Slides Maven
  لـ Java – تغيير colors، إخفاء objects عند النقر أو بعد animation، وحفظ النتيجة كملف
  PPTX.
images:
- /java/animations-transitions/advanced-slide-animations-aspose-slides-java/og-image.png
keywords:
- how to add animation
- hide object after animation
- hide object on click
- aspose slides maven
- java slide animation
lastmod: '2026-12-06'
og_description: كيفية إضافة animation باستخدام Aspose Slides Maven في Java. يوضح هذا
  الدليل كيفية تغيير animation colors، إخفاء objects عند النقر أو بعد animation، وتصدير
  ملف PPTX fully animated.
og_image_alt: Guide showing how to add advanced slide animations using Aspose.Slides
  Maven for Java
og_title: كيفية إضافة animation باستخدام Aspose Slides Maven في Java
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to add slide animation, change animation color, hide objects
    on click or after animation, and save PPTX using Aspose.Slides Maven. This guide
    covers advanced slide animations for Java developers.
  headline: How to master advanced slide animations with aspose slides maven in Java
  type: TechArticle
- questions:
  - answer: After adding the shape to the slide, create an `IEffect` via `slide.getTimeline().getMainSequence().addEffect(shape,
      EffectType.Fade, EffectSubtype.None, 0);` and then set the desired `AfterAnimationType`.
    question: How do I add animation to a newly created shape?
  - answer: Absolutely – replace `Color.GREEN` with any `java.awt.Color` value, such
      as `Color.RED` or `new Color(255, 165, 0)` for orange.
    question: Can I change the after‑animation color to something other than green?
  - answer: Yes, any `IShape` that has an associated `IEffect` can use `AfterAnimationType.HideOnNextMouseClick`.
    question: Is “hide on click java” supported on all slide objects?
  - answer: A single license covers all environments (development, testing, production)
      as long as you comply with the licensing terms.
    question: Do I need a separate license for each deployment environment?
  - answer: The examples target Aspose.Slides 25.4 (jdk16) but earlier 24.x versions
      also support the shown APIs.
    question: What version of Aspose.Slides is required for these features?
  type: FAQPage
tags:
- aspose slides
- java animations
- powerpoint generation
- maven integration
title: كيفية إضافة animation باستخدام Aspose Slides Maven في Java
url: /ar/java/animations-transitions/advanced-slide-animations-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose Slides Maven: إتقان الرسوم المتحركة المتقدمة للشرائح في Java

في عالم العروض التقديمية سريع الحركة اليوم، تعلم **كيفية إضافة الرسوم المتحركة** باستخدام Aspose Slides Maven يمنحك القدرة على إنشاء تأثيرات شرائح جذابة دون التعامل مع واجهات برمجة التطبيقات منخفضة المستوى. سواء كنت تبني محاضرة تعليمية، أو عرضًا للمنتج، أو عرضًا تقديميًا عالي المخاطر للمستثمرين، فإن الرسوم المتحركة المناسبة تحافظ على تركيز الجمهور وتعزز استيعاب الرسالة. يشرح هذا الدليل كيفية استخدام **Aspose.Slides** للغة Java مع **Maven** لإنشاء وتخصيص وحفظ الرسوم المتحركة المتقدمة للشرائح بسرعة وموثوقية.

## الإجابات السريعة
- **ما هي الطريقة الأساسية لإضافة Aspose.Slides إلى مشروع Java؟** Use the Maven dependency `com.aspose:aspose-slides`.
- **كيف يمكنني إخفاء كائن بعد نقرة الفأرة؟** Set `AfterAnimationType.HideOnNextMouseClick` on the effect.
- **أي طريقة تحفظ العرض التقديمي كملف PPTX؟** `presentation.save(path, SaveFormat.Pptx)`.
- **هل أحتاج إلى ترخيص للتطوير؟** A free trial works for evaluation; a license is required for production.
- **هل يمكنني تغيير لون ما بعد الرسوم المتحركة؟** Yes, by setting `AfterAnimationType.Color` and specifying the color.

## ما هو Aspose Slides Maven؟
تكامل Aspose Slides Maven هو مجموعة من مكتبات Java تُوزَّع عبر Maven وتتيح لك إنشاء وتحرير وعرض ملفات PowerPoint برمجيًا. فهو يُجرد تنسيق ملف PowerPoint بحيث يمكنك التعامل مع الشرائح والأشكال والرسوم المتحركة باستخدام كود Java بسيط.

## لماذا تُعد الرسوم المتحركة المتقدمة للشرائح مهمة
تتيح لك الرسوم المتحركة المتقدمة للشرائح التحكم في التدفق البصري للعرض، وتبرز البيانات الرئيسية، وتخفي المشتتات في اللحظة المناسبة. **Aspose.Slides يدعم أكثر من 50 تنسيقًا للإدخال والإخراج** ويمكنه معالجة عروض تقديمية مكونة من مئات الصفحات دون تحميل الملف بالكامل في الذاكرة، مما يوفر تشغيلًا سلسًا حتى على الأجهزة ذات الموارد المحدودة.

## كيفية إضافة رسوم متحركة إلى شريحة
IEffect يمثل تأثيرًا متحركًا يُطبق على شكل في شريحة.  
AfterAnimationType يحدد ما يحدث للشكل بعد اكتمال الرسوم المتحركة.  
قم بتحميل عرض تقديمي، حدد الشريحة المستهدفة، وأضف `IEffect` إلى التسلسل الرئيسي لها. ثم اضبط `AfterAnimationType` المطلوب — مثل `HideOnNextMouseClick` أو `Color` أو `HideAfterAnimation` — ويمكنك اختيارياً تكوين خصائص مثل لون التعبئة. أخيرًا، احفظ العرض باستخدام `SaveFormat.Pptx` للحفاظ على جميع التأثيرات.

## ما ستتعلمه
- **تحميل العروض التقديمية** – تحميل الملفات الموجودة بسلاسة.  
- **معالجة الشرائح** – استنساخ الشرائح وإضافتها كجديدة.  
- **تخصيص الرسوم المتحركة** – تغيير تأثيرات الرسوم المتحركة، الإخفاء عند النقر، تغيير الألوان، والإخفاء بعد الرسوم المتحركة.  
- **حفظ العروض التقديمية** – تصدير المجموعة المعدلة كملف PPTX.

## المتطلبات المسبقة

### المكتبات والاعتمادات المطلوبة
- Java Development Kit (JDK) 16 أو أعلى  
- **Aspose.Slides for Java** المكتبة (مضافة عبر Maven أو Gradle أو التحميل المباشر)

### متطلبات إعداد البيئة
قم بتهيئة Maven أو Gradle لإدارة اعتماد Aspose.Slides.

### المتطلبات المعرفية
مفاهيم برمجة Java الأساسية ومفاهيم التعامل مع الملفات.

## إعداد Aspose.Slides للغة Java

فيما يلي الطرق الثلاث المدعومة لإدخال Aspose.Slides إلى مشروعك.

**Maven:**  
```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-slides</artifactId>
    <version>25.4</version>
    <classifier>jdk16</classifier>
</dependency>
```

**Gradle:**  
```gradle
implementation group: 'com.aspose', name: 'aspose-slides', version: '25.4', classifier: 'jdk16'
```

**التحميل المباشر:**  
Download the latest release from [إصدارات Aspose.Slides للغة Java](https://releases.aspose.com/slides/java/).

### الترخيص
ابدأ بتجربة مجانية أو احصل على ترخيص مؤقت للوصول إلى جميع الميزات. الترخيص المشتري يزيل قيود التقييم.

### التهيئة الأساسية والإعداد
```java
import com.aspose.slides.*;

// Load your presentation file into Aspose.Slides environment
String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

## كيفية استخدام Aspose Slides Maven للرسوم المتحركة المتقدمة للشرائح
قم بتحميل كائن `Presentation`، حدد الشريحة المستهدفة، وأضف `IEffect` إلى تسلسلها الرئيسي. ثم اضبط `AfterAnimationType` المطلوب — مثل `HideOnNextMouseClick` أو `Color` أو `HideAfterAnimation` — ويمكنك اختيارياً تكوين خصائص مثل لون التعبئة. أخيرًا، احفظ العرض باستخدام `SaveFormat.Pptx` للحفاظ على جميع التأثيرات.

### الميزة 1: تحميل عرض تقديمي

#### نظرة عامة
تحميل عرض تقديمي موجود هو الخطوة الأولى لأي تعديل.

#### تعريف العنصر
Presentation هي الفئة الأساسية التي تحتفظ بملف PowerPoint بالكامل في الذاكرة.

#### تنفيذ خطوة بخطوة
**تحميل العرض**  
```java
import com.aspose.slides.*;

String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

**تنظيف الموارد**  
```java
void cleanup(Presentation pres) {
    if (pres != null) pres.dispose();
}

try {
    // Proceed with additional operations...
} finally {
    cleanup(pres);
}
```  
*لماذا هذا مهم؟* إدارة الموارد بشكل صحيح تمنع تسرب الذاكرة، خاصة عند التعامل مع عروض تقديمية كبيرة.

### الميزة 2: إضافة شريحة جديدة واستنساخ شريحة موجودة (create new slide java)

#### نظرة عامة
استنساخ الشرائح يتيح لك إعادة استخدام المحتوى دون إعادة بنائه من الصفر، وهو احتياج شائع عندما تريد **إنشاء شريحة جديدة java** برمجيًا.

#### تعريف العنصر
ISlide تمثل شريحة واحدة داخل `Presentation`.

#### تنفيذ خطوة بخطوة
**استنساخ الشريحة**  
```java
import com.aspose.slides.*;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
try {
    ISlide clonedSlide = pres.getSlides().addClone(pres.getSlides().get_Item(0));
} finally {
    cleanup(pres);
}
```

### الميزة 3: تغيير نوع ما بعد الرسوم المتحركة إلى “إخفاء عند النقر التالي للماوس” (hide on click java)

#### نظرة عامة
إخفاء كائن بعد النقر التالي للماوس للحفاظ على تركيز الجمهور على المحتوى الجديد.

#### تعريف العنصر
AfterAnimationType.HideOnNextMouseClick يخفي الشكل عند حدوث النقر التالي للماوس.

#### تنفيذ خطوة بخطوة
**تغيير تأثير الرسوم المتحركة**  
```java
import com.aspose.slides.*;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
try {
    ISlide slide1 = pres.getSlides().addClone(pres.getSlides().get_Item(0));
    ISequence seq = slide1.getTimeline().getMainSequence();

    for (IEffect effect : seq) {
        effect.setAfterAnimationType(AfterAnimationType.HideOnNextMouseClick);
    }
} finally {
    cleanup(pres);
}
```

### الميزة 4: تغيير نوع ما بعد الرسوم المتحركة إلى “لون” وتعيين خاصية اللون (change animation color java)

#### نظرة عامة
تطبيق تغيير اللون بعد انتهاء الرسوم المتحركة لجذب الانتباه.

#### تعريف العنصر
AfterAnimationType.Color يغيّر لون تعبئة الشكل بعد انتهاء الرسوم المتحركة.

#### تنفيذ خطوة بخطوة
**تعيين لون الرسوم المتحركة**  
```java
import com.aspose.slides.*;
import java.awt.Color;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
try {
    ISlide slide2 = pres.getSlides().addClone(pres.getSlides().get_Item(0));
    ISequence seq = slide2.getTimeline().getMainSequence();

    for (IEffect effect : seq) {
        effect.setAfterAnimationType(AfterAnimationType.Color);
        effect.getAfterAnimationColor().setColor(Color.GREEN); // Set to green color
    }
} finally {
    cleanup(pres);
}
```

### الميزة 5: تغيير نوع ما بعد الرسوم المتحركة إلى “إخفاء بعد الرسوم المتحركة”

#### نظرة عامة
إخفاء الكائن تلقائيًا بمجرد اكتمال الرسوم المتحركة للحصول على انتقال نظيف.

#### تعريف العنصر
AfterAnimationType.HideAfterAnimation يجعل الشكل غير مرئي فور انتهاء الرسوم المتحركة.

#### تنفيذ خطوة بخطوة
**تنفيذ الإخفاء بعد الرسوم المتحركة**  
```java
import com.aspose.slides.*;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
try {
    ISlide slide3 = pres.getSlides().addClone(pres.getSlides().get_Item(0));
    ISequence seq = slide3.getTimeline().getMainSequence();

    for (IEffect effect : seq) {
        effect.setAfterAnimationType(AfterAnimationType.HideAfterAnimation);
    }
} finally {
    cleanup(pres);
}
```

### الميزة 6: حفظ العرض التقديمي

#### نظرة عامة
حفظ جميع التغييرات عن طريق حفظ الملف كملف PPTX.

#### تعريف العنصر
SaveFormat.Pptx هو قيمة التعداد التي تكتب العرض التقديمي كملف PPTX.

#### تنفيذ خطوة بخطوة
**حفظ العرض**  
```java
import com.aspose.slides.*;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
String outputPath = "YOUR_OUTPUT_DIRECTORY/AnimationAfterEffect-out.pptx";
try {
    // Make necessary modifications to the presentation
    pres.save(outputPath, SaveFormat.Pptx);
} finally {
    cleanup(pres);
}
```

## تطبيقات عملية
- **العروض التعليمية** – إبراز المفاهيم الرئيسية باستخدام رسوم متحركة لتغيير اللون.  
- **اجتماعات الأعمال** – إخفاء الرسومات الداعمة بعد النقر للحفاظ على التركيز على المتحدث.  
- **إطلاق المنتجات** – كشف الميزات ديناميكيًا باستخدام تأثيرات الإخفاء بعد الرسوم المتحركة.

## اعتبارات الأداء
- تخلص من كائنات `Presentation` بسرعة.  
- استخدم أحدث نسخة من Aspose.Slides لتحسين الأداء.  
- راقب استخدام ذاكرة Java heap عند معالجة عروض تقديمية كبيرة؛ يمكن لـ Aspose.Slides بث ملفات مئات الصفحات دون استهلاك كامل للذاكرة.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **تسرب الذاكرة بعد عمليات كثيرة على الشرائح** | دائمًا استدعِ `presentation.dispose()` داخل كتلة `finally` (كما هو موضح). |
| **نوع الرسوم المتحركة غير مطبق** | تحقق من أنك تت iterates over الـ `ISequence` الصحيح (التسلسل الرئيسي) وأن التأثير موجود على الشريحة. |
| **الملف المحفوظ تالف** | تأكد من وجود دليل مسار الإخراج ولديك أذونات كتابة. |

## الأسئلة المتكررة

**Q: كيف أضيف رسومًا متحركة إلى شكل تم إنشاؤه حديثًا؟**  
A: بعد إضافة الشكل إلى الشريحة، أنشئ `IEffect` عبر `slide.getTimeline().getMainSequence().addEffect(shape, EffectType.Fade, EffectSubtype.None, 0);` ثم اضبط `AfterAnimationType` المطلوب.

**Q: هل يمكنني تغيير لون ما بعد الرسوم المتحركة إلى شيء غير الأخضر؟**  
A: بالطبع – استبدل `Color.GREEN` بأي قيمة `java.awt.Color`، مثل `Color.RED` أو `new Color(255, 165, 0)` للبرتقالي.

**Q: هل “hide on click java” مدعوم على جميع كائنات الشريحة؟**  
A: نعم، أي `IShape` لديها `IEffect` مرتبط يمكنه استخدام `AfterAnimationType.HideOnNextMouseClick`.

**Q: هل أحتاج إلى ترخيص منفصل لكل بيئة نشر؟**  
A: ترخيص واحد يغطي جميع البيئات (التطوير، الاختبار، الإنتاج) طالما أنك تلتزم بشروط الترخيص.

**Q: ما إصدار Aspose.Slides المطلوب لهذه الميزات؟**  
A: الأمثلة تستهدف Aspose.Slides 25.4 (jdk16) لكن الإصدارات السابقة 24.x تدعم أيضًا واجهات برمجة التطبيقات المعروضة.

---

**آخر تحديث:** 2026-12-06  
**تم الاختبار مع:** Aspose.Slides 25.4 (jdk16)  
**المؤلف:** Aspose

## دروس ذات صلة

- [إضافة رسوم متحركة إلى مخطط PowerPoint باستخدام Aspose.Slides للغة Java – دليل خطوة بخطوة](/slides/java/animations-transitions/animate-charts-pptx-aspose-slides-java/)
- [إضافة حركة طيران إلى PowerPoint باستخدام Aspose Slides Java](/slides/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/)
- [إنشاء PowerPoint ديناميكي Java – دليل أنواع الرسوم المتحركة في Aspose.Slides](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}