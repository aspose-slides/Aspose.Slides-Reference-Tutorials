---
date: '2026-12-06'
description: วิธีเพิ่มการเคลื่อนไหวให้กับสไลด์ PowerPoint โดยใช้ Aspose Slides Maven
  สำหรับ Java – เปลี่ยนสี, ซ่อนวัตถุเมื่อคลิกหรือหลังการเคลื่อนไหว, และบันทึกผลลัพธ์เป็น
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
og_description: วิธีเพิ่มการเคลื่อนไหวด้วย Aspose Slides Maven ใน Java คู่มือนี้จะแสดงวิธีเปลี่ยนสีของการเคลื่อนไหว,
  ซ่อนวัตถุเมื่อคลิกหรือหลังการเคลื่อนไหว, และส่งออกไฟล์ PPTX ที่มีการเคลื่อนไหวเต็มรูปแบบ.
og_image_alt: Guide showing how to add advanced slide animations using Aspose.Slides
  Maven for Java
og_title: วิธีเพิ่มการเคลื่อนไหวด้วย Aspose Slides Maven ใน Java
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
title: วิธีเพิ่มการเคลื่อนไหวด้วย Aspose Slides Maven ใน Java
url: /th/java/animations-transitions/advanced-slide-animations-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose Slides Maven: เชี่ยวชาญการเคลื่อนไหวสไลด์ขั้นสูงใน Java

ในโลกการนำเสนอที่เคลื่อนที่อย่างรวดเร็วในวันนี้ การเรียนรู้ **วิธีเพิ่มการเคลื่อนไหว** ด้วย Aspose Slides Maven ให้คุณมีพลังในการสร้างเอฟเฟกต์สไลด์ที่ดึงดูดสายตาโดยไม่ต้องต่อสู้กับ API ระดับต่ำ ไม่ว่าคุณจะสร้างการบรรยายเพื่อการศึกษา การสาธิตผลิตภัณฑ์ หรือการนำเสนอให้กับนักลงทุนระดับสูง การเคลื่อนไหวที่เหมาะสมจะทำให้ผู้ชมของคุณมีสมาธิและเพิ่มการจดจำข้อความ คู่มือนี้จะพาคุณผ่านการใช้ **Aspose.Slides** สำหรับ Java ร่วมกับ **Maven** เพื่อสร้าง ปรับแต่ง และบันทึกการเคลื่อนไหวสไลด์ขั้นสูงอย่างรวดเร็วและเชื่อถือได้

## คำตอบอย่างรวดเร็ว
- **วิธีหลักในการเพิ่ม Aspose.Slides ไปยังโครงการ Java คืออะไร?** ใช้การพึ่งพา Maven `com.aspose:aspose-slides`.
- **ฉันจะซ่อนวัตถุหลังจากคลิกเมาส์ได้อย่างไร?** ตั้งค่า `AfterAnimationType.HideOnNextMouseClick` บนเอฟเฟกต์
- **เมธอดใดที่บันทึกการนำเสนอเป็น PPTX?** `presentation.save(path, SaveFormat.Pptx)`.
- **ฉันต้องการใบอนุญาตสำหรับการพัฒนาหรือไม่?** การทดลองใช้ฟรีใช้ได้สำหรับการประเมิน; จำเป็นต้องมีใบอนุญาตสำหรับการใช้งานจริง.
- **ฉันสามารถเปลี่ยนสีหลังการเคลื่อนไหวได้หรือไม่?** ใช่ โดยตั้งค่า `AfterAnimationType.Color` และระบุสี

## Aspose Slides Maven คืออะไร?
การรวม Aspose Slides Maven คือชุดของไลบรารี Java ที่จัดส่งผ่าน Maven ซึ่งทำให้คุณสามารถสร้าง แก้ไข และแสดงไฟล์ PowerPoint ด้วยโปรแกรมได้ มันทำให้รูปแบบไฟล์ PowerPoint เป็นนามธรรมเพื่อให้คุณสามารถจัดการสไลด์ รูปร่าง และการเคลื่อนไหวโดยใช้โค้ด Java ธรรมดา

## ทำไมการเคลื่อนไหวสไลด์ขั้นสูงจึงสำคัญ
การเคลื่อนไหวสไลด์ขั้นสูงช่วยให้คุณควบคุมการไหลของภาพในชุดสไลด์ เน้นข้อมูลสำคัญ และซ่อนสิ่งรบกวนในเวลาที่เหมาะสม **Aspose.Slides รองรับรูปแบบไฟล์เข้าและออกกว่า 50 รูปแบบ** และสามารถประมวลผลการนำเสนอหลายร้อยหน้าโดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ ทำให้การเล่นที่ราบรื่นแม้บนฮาร์ดแวร์ที่จำกัด

## วิธีเพิ่มการเคลื่อนไหวให้สไลด์
IEffect แสดงถึงเอฟเฟกต์การเคลื่อนไหวที่ใช้กับรูปร่างบนสไลด์  
AfterAnimationType ระบุสิ่งที่จะเกิดขึ้นกับรูปร่างหลังจากการเคลื่อนไหวเสร็จสิ้น  
โหลดการนำเสนอ ค้นหาสไลด์เป้าหมาย และเพิ่ม `IEffect` ไปยังลำดับหลักของมัน จากนั้นตั้งค่า `AfterAnimationType` ที่ต้องการ — เช่น `HideOnNextMouseClick`, `Color`, หรือ `HideAfterAnimation` — และอาจกำหนดคุณสมบัติเพิ่มเติมเช่นสีเติม สุดท้ายบันทึกการนำเสนอด้วย `SaveFormat.Pptx` เพื่อรักษาเอฟเฟกต์ทั้งหมด

## สิ่งที่คุณจะได้เรียนรู้
- **การโหลดการนำเสนอ** – โหลดไฟล์ที่มีอยู่อย่างราบรื่น.
- **การจัดการสไลด์** – คัดลอกสไลด์และเพิ่มเป็นสไลด์ใหม่.
- **การปรับแต่งการเคลื่อนไหว** – เปลี่ยนเอฟเฟกต์การเคลื่อนไหว, ซ่อนเมื่อคลิก, เปลี่ยนสี, และซ่อนหลังการเคลื่อนไหว.
- **การบันทึกการนำเสนอ** – ส่งออกเด็คที่แก้ไขเป็น PPTX.

## ข้อกำหนดเบื้องต้น

### ไลบรารีและการพึ่งพาที่จำเป็น
- Java Development Kit (JDK) 16 หรือสูงกว่า  
- **Aspose.Slides for Java** library (เพิ่มผ่าน Maven, Gradle หรือดาวน์โหลดโดยตรง)

### ข้อกำหนดการตั้งค่าสภาพแวดล้อม
กำหนดค่า Maven หรือ Gradle เพื่อจัดการการพึ่งพา Aspose.Slides

### ความรู้พื้นฐานที่จำเป็น
พื้นฐานการเขียนโปรแกรม Java และแนวคิดการจัดการไฟล์

## การตั้งค่า Aspose.Slides สำหรับ Java

ด้านล่างเป็นสามวิธีที่รองรับในการนำ Aspose.Slides เข้าสู่โครงการของคุณ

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
ดาวน์โหลดเวอร์ชันล่าสุดจาก [Aspose.Slides for Java releases](https://releases.aspose.com/slides/java/).

### การให้ลิขสิทธิ์
เริ่มต้นด้วยการทดลองใช้ฟรีหรือรับใบอนุญาตชั่วคราวเพื่อเข้าถึงคุณสมบัติทั้งหมด ใบอนุญาตที่ซื้อจะลบข้อจำกัดการประเมินผล

### การเริ่มต้นและตั้งค่าพื้นฐาน
```java
import com.aspose.slides.*;

// Load your presentation file into Aspose.Slides environment
String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

## วิธีใช้ Aspose Slides Maven สำหรับการเคลื่อนไหวสไลด์ขั้นสูง
โหลดออบเจ็กต์ `Presentation` ค้นหาสไลด์เป้าหมาย และเพิ่ม `IEffect` ไปยังลำดับหลักของมัน จากนั้นตั้งค่า `AfterAnimationType` ที่ต้องการ — เช่น `HideOnNextMouseClick`, `Color`, หรือ `HideAfterAnimation` — และอาจกำหนดคุณสมบัติเพิ่มเติมเช่นสีเติม สุดท้ายบันทึกการนำเสนอด้วย `SaveFormat.Pptx` เพื่อรักษาเอฟเฟกต์ทั้งหมด

### ฟีเจอร์ 1: การโหลดการนำเสนอ

#### ภาพรวม
การโหลดการนำเสนอที่มีอยู่เป็นขั้นตอนแรกสำหรับการจัดการใด ๆ

#### คำอธิบาย
Presentation คือคลาสหลักที่เก็บไฟล์ PowerPoint ทั้งหมดในหน่วยความจำ

#### การดำเนินการแบบขั้นตอน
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
*ทำไมจึงสำคัญ?* การจัดการทรัพยากรอย่างเหมาะสมป้องกันการรั่วของหน่วยความจำ โดยเฉพาะเมื่อจัดการกับเด็คขนาดใหญ่

### ฟีเจอร์ 2: การเพิ่มสไลด์ใหม่และคัดลอกสไลด์ที่มีอยู่ (create new slide java)

#### ภาพรวม
การคัดลอกสไลด์ทำให้คุณสามารถใช้เนื้อหาเดิมซ้ำได้โดยไม่ต้องสร้างใหม่จากศูนย์ ซึ่งเป็นความต้องการทั่วไปเมื่อคุณต้องการ **create new slide java** ด้วยโปรแกรม

#### คำอธิบาย
ISlide แสดงถึงสไลด์เดียวภายใน `Presentation`.

#### การดำเนินการแบบขั้นตอน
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

### ฟีเจอร์ 3: การเปลี่ยนประเภทการเคลื่อนไหวหลังเป็น “hide on next mouse click” (hide on click java)

#### ภาพรวม
ซ่อนวัตถุหลังจากคลิกเมาส์ครั้งต่อไปเพื่อให้ผู้ชมมุ่งเน้นไปที่เนื้อหาใหม่

#### คำอธิบาย
AfterAnimationType.HideOnNextMouseClick ซ่อนรูปร่างเมื่อเกิดการคลิกเมาส์ครั้งต่อไป

#### การดำเนินการแบบขั้นตอน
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

### ฟีเจอร์ 4: การเปลี่ยนประเภทการเคลื่อนไหวหลังเป็น “color” และตั้งค่าคุณสมบัติสี (change animation color java)

#### ภาพรวม
ใช้การเปลี่ยนสีหลังจากการเคลื่อนไหวเสร็จสิ้นเพื่อดึงดูดความสนใจ

#### คำอธิบาย
AfterAnimationType.Color เปลี่ยนสีเติมของรูปร่างหลังจากการเคลื่อนไหวสิ้นสุด

#### การดำเนินการแบบขั้นตอน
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

### ฟีเจอร์ 5: การเปลี่ยนประเภทการเคลื่อนไหวหลังเป็น “hide after animation”

#### ภาพรวม
ซ่อนวัตถุโดยอัตโนมัติเมื่อการเคลื่อนไหวเสร็จสิ้นเพื่อการเปลี่ยนผ่านที่เรียบร้อย

#### คำอธิบาย
AfterAnimationType.HideAfterAnimation ทำให้รูปร่างหายไปทันทีหลังจากการเคลื่อนไหวเสร็จสิ้น

#### การดำเนินการแบบขั้นตอน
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

### ฟีเจอร์ 6: การบันทึกการนำเสนอ

#### ภาพรวม
บันทึกการเปลี่ยนแปลงทั้งหมดโดยบันทึกไฟล์เป็น PPTX

#### คำอธิบาย
SaveFormat.Pptx คือค่า enum ที่เขียนการนำเสนอเป็นไฟล์ PPTX

#### การดำเนินการแบบขั้นตอน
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

## การประยุกต์ใช้งานจริง
- **การนำเสนอเพื่อการศึกษา** – เน้นแนวคิดสำคัญด้วยการเคลื่อนไหวเปลี่ยนสี.  
- **การประชุมธุรกิจ** – ซ่อนกราฟิกสนับสนุนหลังจากคลิกเพื่อให้ผู้พูดเป็นจุดสนใจ.  
- **การเปิดตัวผลิตภัณฑ์** – เปิดเผยคุณลักษณะอย่างไดนามิกโดยใช้เอฟเฟกต์ hide‑after‑animation.

## ข้อควรพิจารณาด้านประสิทธิภาพ
- ทำลายออบเจ็กต์ `Presentation` อย่างทันท่วงที.  
- ใช้เวอร์ชันล่าสุดของ Aspose.Slides เพื่อปรับปรุงประสิทธิภาพ.  
- ตรวจสอบการใช้ heap ของ Java เมื่อประมวลผลเด็คขนาดใหญ่; Aspose.Slides สามารถสตรีมไฟล์หลายร้อยหน้าโดยไม่ต้องใช้หน่วยความจำเต็ม.

## ปัญหาทั่วไปและวิธีแก้

| ปัญหา | วิธีแก้ |
|-------|----------|
| **การรั่วของหน่วยความจำหลังจากการดำเนินการสไลด์หลายครั้ง** | ควรเรียก `presentation.dispose()` เสมอในบล็อก `finally` (ตามที่แสดง). |
| **ประเภทการเคลื่อนไหวไม่ถูกนำไปใช้** | ตรวจสอบว่าคุณกำลังวนลูปผ่าน `ISequence` ที่ถูกต้อง (ลำดับหลัก) และว่าเอฟเฟกต์มีอยู่บนสไลด์. |
| **ไฟล์ที่บันทึกเสียหาย** | ตรวจสอบว่าไดเรกทอรีของเส้นทางออกมีอยู่และคุณมีสิทธิ์เขียน. |

## คำถามที่พบบ่อย

**Q: ฉันจะเพิ่มการเคลื่อนไหวให้กับรูปร่างที่สร้างใหม่ได้อย่างไร?**  
A: หลังจากเพิ่มรูปร่างลงในสไลด์ ให้สร้าง `IEffect` ผ่าน `slide.getTimeline().getMainSequence().addEffect(shape, EffectType.Fade, EffectSubtype.None, 0);` แล้วตั้งค่า `AfterAnimationType` ที่ต้องการ

**Q: ฉันสามารถเปลี่ยนสีหลังการเคลื่อนไหวเป็นสีอื่นที่ไม่ใช่สีเขียวได้หรือไม่?**  
A: แน่นอน – แทนที่ `Color.GREEN` ด้วยค่า `java.awt.Color` ใด ๆ เช่น `Color.RED` หรือ `new Color(255, 165, 0)` สำหรับสีส้ม.

**Q: “hide on click java” รองรับบนวัตถุสไลด์ทั้งหมดหรือไม่?**  
A: ใช่, `IShape` ใด ๆ ที่มี `IEffect` เชื่อมโยงสามารถใช้ `AfterAnimationType.HideOnNextMouseClick` ได้.

**Q: ฉันต้องการใบอนุญาตแยกต่างหากสำหรับแต่ละสภาพแวดล้อมการปรับใช้หรือไม่?**  
A: ใบอนุญาตเดียวครอบคลุมทุกสภาพแวดล้อม (การพัฒนา, การทดสอบ, การผลิต) ตราบใดที่คุณปฏิบัติตามเงื่อนไขการให้ลิขสิทธิ์.

**Q: เวอร์ชันของ Aspose.Slides ที่จำเป็นสำหรับคุณลักษณะเหล่านี้คืออะไร?**  
A: ตัวอย่างนี้มุ่งเน้นที่ Aspose.Slides 25.4 (jdk16) แต่เวอร์ชัน 24.x ก่อนหน้านี้ก็รองรับ API ที่แสดงเช่นกัน.

---

**อัปเดตล่าสุด:** 2026-12-06  
**ทดสอบกับ:** Aspose.Slides 25.4 (jdk16)  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [เพิ่มการเคลื่อนไหวให้แผนภูมิ PowerPoint ด้วย Aspose.Slides for Java – คู่มือขั้นตอนโดยละเอียด](/slides/java/animations-transitions/animate-charts-pptx-aspose-slides-java/)
- [เพิ่ม Fly Animation Powerpoint ด้วย Aspose Slides Java](/slides/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/)
- [สร้าง Powerpoint แบบไดนามิกด้วย Java – คู่มือประเภทการเคลื่อนไหวของ Aspose.Slides](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}