---
date: '2026-12-06'
description: Cách thêm hoạt ảnh vào các slide PowerPoint bằng Aspose Slides Maven
  cho Java – thay đổi màu sắc, ẩn đối tượng khi nhấp hoặc sau khi hoạt ảnh, và lưu
  kết quả dưới dạng PPTX.
images:
- /java/animations-transitions/advanced-slide-animations-aspose-slides-java/og-image.png
keywords:
- how to add animation
- hide object after animation
- hide object on click
- aspose slides maven
- java slide animation
lastmod: '2026-12-06'
og_description: Cách thêm hoạt ảnh với Aspose Slides Maven trong Java. Hướng dẫn này
  chỉ cho bạn cách thay đổi màu sắc hoạt ảnh, ẩn đối tượng khi nhấp hoặc sau khi hoạt
  ảnh, và xuất file PPTX hoàn toàn có hoạt ảnh.
og_image_alt: Guide showing how to add advanced slide animations using Aspose.Slides
  Maven for Java
og_title: Cách thêm hoạt ảnh với Aspose Slides Maven trong Java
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
title: Cách thêm hoạt ảnh với Aspose Slides Maven trong Java
url: /vi/java/animations-transitions/advanced-slide-animations-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose Slides Maven: làm chủ các hoạt ảnh slide nâng cao trong Java

Trong thế giới thuyết trình nhanh chóng ngày nay, việc học **cách thêm hoạt ảnh** với Aspose Slides Maven mang lại cho bạn khả năng tạo ra các hiệu ứng slide bắt mắt mà không phải vật lộn với các API cấp thấp. Dù bạn đang xây dựng một bài giảng giáo dục, một bản demo sản phẩm, hay một buổi thuyết trình đầu tư quan trọng, hoạt ảnh phù hợp sẽ giữ khán giả tập trung và tăng khả năng ghi nhớ thông điệp. Hướng dẫn này sẽ chỉ cho bạn cách sử dụng **Aspose.Slides** cho Java với **Maven** để tạo, tùy chỉnh và lưu các hoạt ảnh slide nâng cao một cách nhanh chóng và đáng tin cậy.

## Câu trả lời nhanh
- **Cách chính để thêm Aspose.Slides vào dự án Java là gì?** Use the Maven dependency `com.aspose:aspose-slides`.
- **Làm sao tôi có thể ẩn một đối tượng sau khi nhấp chuột?** Set `AfterAnimationType.HideOnNextMouseClick` on the effect.
- **Phương thức nào lưu bản trình chiếu dưới dạng PPTX?** `presentation.save(path, SaveFormat.Pptx)`.
- **Tôi có cần giấy phép cho việc phát triển không?** A free trial works for evaluation; a license is required for production.
- **Tôi có thể thay đổi màu sau hoạt ảnh không?** Yes, by setting `AfterAnimationType.Color` and specifying the color.

## Aspose Slides Maven là gì?
Aspose Slides Maven integration is a set of Java libraries delivered via Maven that lets you programmatically create, edit, and render PowerPoint files. It abstracts the PowerPoint file format so you can manipulate slides, shapes, and animations using plain Java code.

## Tại sao hoạt ảnh slide nâng cao lại quan trọng
Advanced slide animations let you control the visual flow of a deck, highlight key data, and hide distractions at the right moment. **Aspose.Slides supports 50+ input and output formats** and can process multi‑hundred‑page presentations without loading the entire file into memory, delivering smooth playback even on modest hardware.

## Cách thêm hoạt ảnh vào một slide
IEffect represents an animation effect applied to a shape on a slide.  
AfterAnimationType specifies what happens to a shape after its animation completes.  
Load a presentation, locate the target slide, and add an `IEffect` to its main sequence. Then set the desired `AfterAnimationType`—such as `HideOnNextMouseClick`, `Color`, or `HideAfterAnimation`—and optionally configure properties like fill color. Finally, save the presentation with `SaveFormat.Pptx` to preserve all effects.

## Những gì bạn sẽ học
- **Loading presentations** – Seamlessly load existing files.  
- **Manipulating slides** – Clone slides and add them as new ones.  
- **Customizing animations** – Change animation effects, hide on click, change colors, and hide after animation.  
- **Saving presentations** – Export the edited deck as PPTX.

## Yêu cầu trước

### Thư viện và phụ thuộc cần thiết
- Java Development Kit (JDK) 16 or higher  
- **Aspose.Slides for Java** library (added via Maven, Gradle, or direct download)

### Yêu cầu cấu hình môi trường
Configure Maven or Gradle to manage the Aspose.Slides dependency.

### Yêu cầu kiến thức
Basic Java programming and file‑handling concepts.

## Cài đặt Aspose.Slides cho Java

Below are the three supported ways to bring Aspose.Slides into your project.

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

**Direct download:**  
Download the latest release from [Aspose.Slides for Java releases](https://releases.aspose.com/slides/java/).

### Cấp phép
Start with a free trial or obtain a temporary license for full feature access. A purchased license removes evaluation limitations.

### Khởi tạo và cấu hình cơ bản
```java
import com.aspose.slides.*;

// Load your presentation file into Aspose.Slides environment
String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

## Cách sử dụng Aspose Slides Maven cho các hoạt ảnh slide nâng cao
Load a `Presentation` object, locate the target slide, and add an `IEffect` to its main sequence. Then set the desired `AfterAnimationType`—such as `HideOnNextMouseClick`, `Color`, or `HideAfterAnimation`—and optionally configure properties like fill color. Finally, save the presentation with `SaveFormat.Pptx` to preserve all effects.

### Tính năng 1: tải một bản trình chiếu

#### Tổng quan
Loading an existing presentation is the first step for any manipulation.

#### Định nghĩa
Presentation is the core class that holds the entire PowerPoint file in memory.

#### Thực hiện từng bước
**Load presentation**  
```java
import com.aspose.slides.*;

String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

**Cleanup resources**  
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
*Why is this important?* Proper resource management prevents memory leaks, especially when handling large decks.

### Tính năng 2: thêm slide mới và sao chép slide hiện có (tạo slide mới java)

#### Tổng quan
Cloning slides lets you reuse content without rebuilding it from scratch, a common need when you want to **create new slide java** programmatically.

#### Định nghĩa
ISlide represents a single slide within a `Presentation`.

#### Thực hiện từng bước
**Clone slide**  
```java
import com.aspose.slides.*;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
try {
    ISlide clonedSlide = pres.getSlides().addClone(pres.getSlides().get_Item(0));
} finally {
    cleanup(pres);
}
```

### Tính năng 3: thay đổi loại hoạt ảnh sau thành “ẩn khi nhấp chuột tiếp theo” (hide on click java)

#### Tổng quan
Hide an object after the next mouse click to keep the audience’s focus on new content.

#### Định nghĩa
AfterAnimationType.HideOnNextMouseClick hides the shape when the next mouse click occurs.

#### Thực hiện từng bước
**Change animation effect**  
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

### Tính năng 4: thay đổi loại hoạt ảnh sau thành “màu” và thiết lập thuộc tính màu (change animation color java)

#### Tổng quan
Apply a color change after an animation finishes to draw attention.

#### Định nghĩa
AfterAnimationType.Color changes the shape’s fill color after the animation ends.

#### Thực hiện từng bước
**Set animation color**  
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

### Tính năng 5: thay đổi loại hoạt ảnh sau thành “ẩn sau hoạt ảnh”

#### Tổng quan
Automatically hide an object once its animation completes for a clean transition.

#### Định nghĩa
AfterAnimationType.HideAfterAnimation makes the shape invisible immediately after its animation finishes.

#### Thực hiện từng bước
**Implement hide after animation**  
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

### Tính năng 6: lưu bản trình chiếu

#### Tổng quan
Persist all changes by saving the file as a PPTX.

#### Định nghĩa
SaveFormat.Pptx is the enum value that writes the presentation as a PPTX file.

#### Thực hiện từng bước
**Save presentation**  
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

## Ứng dụng thực tế
- **Educational presentations** – Emphasize key concepts with color‑change animations.  
- **Business meetings** – Hide supporting graphics after a click to keep the focus on the speaker.  
- **Product launches** – Dynamically reveal features using hide‑after‑animation effects.

## Các cân nhắc về hiệu năng
- Dispose of `Presentation` objects promptly.  
- Use the latest Aspose.Slides version for performance improvements.  
- Monitor Java heap usage when processing large decks; Aspose.Slides can stream multi‑hundred‑page files without full memory consumption.

## Các vấn đề thường gặp và giải pháp
| Issue | Solution |
|-------|----------|
| **Memory leak after many slide operations** | Always call `presentation.dispose()` in a `finally` block (as shown). |
| **Animation type not applied** | Verify you are iterating over the correct `ISequence` (main sequence) and that the effect exists on the slide. |
| **Saved file is corrupted** | Ensure the output path directory exists and you have write permissions. |

## Câu hỏi thường gặp

**Q: How do I add animation to a newly created shape?**  
A: After adding the shape to the slide, create an `IEffect` via `slide.getTimeline().getMainSequence().addEffect(shape, EffectType.Fade, EffectSubtype.None, 0);` and then set the desired `AfterAnimationType`.

**Q: Can I change the after‑animation color to something other than green?**  
A: Absolutely – replace `Color.GREEN` with any `java.awt.Color` value, such as `Color.RED` or `new Color(255, 165, 0)` for orange.

**Q: Is “hide on click java” supported on all slide objects?**  
A: Yes, any `IShape` that has an associated `IEffect` can use `AfterAnimationType.HideOnNextMouseClick`.

**Q: Do I need a separate license for each deployment environment?**  
A: A single license covers all environments (development, testing, production) as long as you comply with the licensing terms.

**Q: What version of Aspose.Slides is required for these features?**  
A: The examples target Aspose.Slides 25.4 (jdk16) but earlier 24.x versions also support the shown APIs.

---

**Last updated:** 2026-12-06  
**Tested with:** Aspose.Slides 25.4 (jdk16)  
**Author:** Aspose

## Hướng dẫn liên quan

- [Add animation to PowerPoint chart using Aspose.Slides for Java – A Step‑by‑Step Guide](/slides/java/animations-transitions/animate-charts-pptx-aspose-slides-java/)
- [Add Fly Animation Powerpoint Aspose Slides Java](/slides/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/)
- [Create Dynamic Powerpoint Java – Aspose.Slides Animation Types Guide](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}