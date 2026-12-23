---
date: '2026-12-23'
description: เรียนรู้วิธีตั้งค่า transition effects ใน Java ด้วย Aspose Slides, เพิ่ม
  Maven dependency, และกำหนดค่า automatic slide advance และ timing สำหรับ dynamic
  presentations.
images:
- /java/animations-transitions/aspose-slides-java-dynamic-slide-transitions/og-image.png
keywords:
- how to set transition
- set automatic slide advance
- apply slide transition effect
- set slide advance time
lastmod: '2026-12-23'
og_description: เรียนรู้วิธีตั้งค่า transition effects ใน Java ด้วย Aspose Slides,
  เพิ่ม Maven dependency, และกำหนดค่า automatic slide advance และ timing สำหรับ dynamic
  presentations.
og_image_alt: Developer guide showing Java code that adds Aspose Slides Maven dependency
  and sets slide transition effects
og_title: วิธีตั้งค่า transition ด้วย Aspose Slides Maven ใน Java
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to set transition effects in Java with Aspose Slides, add
    the Maven dependency, and configure automatic slide advance and timing for dynamic
    presentations.
  headline: How to set transition with Aspose Slides Maven in Java
  type: TechArticle
- description: Learn how to set transition effects in Java with Aspose Slides, add
    the Maven dependency, and configure automatic slide advance and timing for dynamic
    presentations.
  name: How to set transition with Aspose Slides Maven in Java
  steps:
  - name: '**Load the presentation**'
    text: '**Load the presentation**'
  - name: '**Set transition type**'
    text: '**Set transition type**'
  - name: '**Configure transition timing**'
    text: '**Configure transition timing**'
  - name: '**Save the presentation**'
    text: '**Save the presentation**'
  - name: '**Clean up resources**'
    text: '**Clean up resources**'
  - name: '**Load the presentation**'
    text: '**Load the presentation**'
  - name: '**Set transition type**'
    text: '**Set transition type**'
  - name: '**Configure transition timing**'
    text: '**Configure transition timing**'
  - name: '**Save the presentation**'
    text: '**Save the presentation**'
  - name: '**Clean up resources**'
    text: '**Clean up resources**'
  type: HowTo
- questions:
  - answer: It’s a robust API that lets you create, modify, and convert PowerPoint
      files programmatically from Java applications.
    question: What is Aspose.Slides for Java?
  - answer: Access the slide with `presentation.getSlides().get_Item(index)` and set
      its transition type using `getSlideShowTransition().setType(...)`. `getSlideShowTransition()`
      returns the transition settings object for a slide.
    question: How do I apply a transition to a specific slide?
  - answer: Yes. Use `setAdvanceAfterTime(milliseconds)` to define how long the slide
      stays before advancing. `setAdvanceAfterTime` is a method of the slide’s transition
      object that sets the duration in milliseconds before the slide automatically
      advances.
    question: Can I customize the duration of transitions?
  - answer: Dispose of each `Presentation` object as soon as you’re done, avoid loading
      many large files at once, and monitor the JVM heap.
    question: What are the best practices for memory management?
  - answer: Check the official [Aspose.Slides for Java documentation](https://docs.aspose.com/slides/java/)
      for a comprehensive list.
    question: Where can I find a full list of supported transition types?
  type: FAQPage
tags:
- aspose slides
- maven dependency
- java slide transitions
- presentation automation
title: วิธีตั้งค่า transition ด้วย Aspose Slides Maven ใน Java
url: /th/java/animations-transitions/aspose-slides-java-dynamic-slide-transitions/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีตั้งค่าเอฟเฟกต์การเปลี่ยนสไลด์ใน Java ด้วย Aspose.Slides

## บทนำ
การสร้างงานนำเสนอที่น่าสนใจเป็นสิ่งสำคัญไม่ว่าจะเป็นการนำเสนอธุรกิจหรือการสอนในชั้นเรียน ในคู่มือนี้คุณจะได้เรียนรู้ **วิธีตั้งค่าเอฟเฟกต์การเปลี่ยนสไลด์** ที่เพิ่มความสวยงามให้กับภาพ, ปรับปรุงการไหลของเนื้อหา, และทำให้ผู้ชมของคุณสนใจ เราจะยังแสดงให้คุณ **วิธีเพิ่มการพึ่งพา Aspose Slides Maven** เพื่อให้คุณเริ่มใช้งาน Aspose.Slides for Java ได้ทันที เมื่อเสร็จสิ้นคุณจะมีชุดสไลด์ที่ดูเป็นมืออาชีพพร้อมสร้างความประทับใจ

## คำตอบเร็ว
- **ไลบรารีที่เพิ่มการเปลี่ยนสไลด์ใน Java คืออะไร?** Aspose.Slides for Java  
- **การเปลี่ยนสไลด์แบบใดให้เอฟเฟกต์วนลูปอย่างราบรื่น?** Circle transition  
- **ฉันจะตั้งให้สไลด์เลื่อนไปหลังจาก 5 วินาทีอย่างไร?** Use `setAdvanceAfterTime(5000)`  
- **ฉันสามารถใช้ Maven หรือ Gradle เพื่อเพิ่ม Aspose.Slides ได้หรือไม่?** Yes, both are supported – just add the Aspose Slides Maven dependency  
- **ฉันต้องการใบอนุญาตสำหรับการใช้งานในผลิตภัณฑ์หรือไม่?** A commercial license is required  

## วิธีตั้งค่าเอฟเฟกต์การเปลี่ยนสไลด์?
โหลดงานนำเสนอของคุณ, เลือกประเภทการเปลี่ยนสไลด์, กำหนดเวลาการเปลี่ยน, แล้วบันทึก วิธี `setAdvanceAfterTime` กำหนดระยะเวลาที่สไลด์แต่ละหน้าจะค้างอยู่ก่อนที่จะเลื่อนไปโดยอัตโนมัติ ทำให้สามารถเล่นแบบไม่มีการควบคุมด้วยมือได้ คุณสามารถรวมการเปลี่ยนสไลด์ในตัวที่มีมากกว่า 30 แบบพร้อมการตั้งเวลาอย่างแม่นยำเพื่อให้ตรงกับการบรรยายเสียงหรือการรายงานอัตโนมัติ

## Aspose Slides Maven dependency คืออะไร?
Aspose Slides Maven dependency คือพิกัดของ Maven ที่บอก Maven ให้ดาวน์โหลดไลบรารี Aspose.Slides และการพึ่งพาที่ตามมาจากคลังกลาง การเพิ่มการพึ่งพานี้ทำให้ API การสร้างสไลด์, การเคลื่อนไหว, และการแปลงทั้งหมดพร้อมใช้งานในช่วงคอมไพล์, ลดการจัดการไฟล์ JAR ด้วยตนเอง สำหรับรายละเอียดเพิ่มเติมดูที่ [Aspose.Slides for Java documentation](https://docs.aspose.com/slides/java/)

## ทำไมต้องใช้ Aspose Slides Maven dependency?
การใช้ Maven รับประกันว่าคุณจะได้เวอร์ชันที่เสถียรล่าสุดเสมอ พร้อมการตรวจสอบ checksum อัตโนมัติและการจัดการต้นไม้การพึ่งพา Aspose.Slides รองรับ **รูปแบบเข้าและออกกว่า 70 รูปแบบ** และสามารถประมวลผลงานนำเสนอที่มี **สูงสุด 500 สไลด์** โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ ซึ่งช่วยลดภาระ heap ของ JVM

## การเปลี่ยนสไลด์แบบไดนามิกคืออะไร?
การเปลี่ยนสไลด์แบบไดนามิกคือเอฟเฟกต์แอนิเมชันที่เล่นอัตโนมัติเมื่อย้ายจากสไลด์หนึ่งไปยังสไลด์ถัดไป พวกมันช่วยให้คุณเน้นจุดสำคัญ, ชี้นำสายตาผู้ชม, และทำให้การนำเสนอรู้สึกเป็นมืออาชีพมากขึ้น Aspose.Slides มีประเภทการเปลี่ยนสไลด์ในตัวกว่า **30 แบบ**, แต่ละแบบสามารถตั้งค่าความเร็วและทิศทางได้

## ทำไมต้องตั้งเวลาเลื่อนสไลด์อัตโนมัติ?
การตั้งเวลาเลื่อนสไลด์อัตโนมัติช่วยให้คุณซิงโครไนซ์การเปลี่ยนสไลด์กับการบรรยายเสียงหรือการทำงานอัตโนมัติตามเวลา โดยใช้ `setAdvanceAfterTime` คุณสามารถทำให้แต่ละสไลด์แสดงเป็นจำนวนมิลลิวินาทีที่แม่นยำ สร้างสไลด์โชว์แบบไม่มีการควบคุมด้วยมือที่ทำงานตามที่ต้องการ `setAdvanceAfterTime` เป็นเมธอดของออบเจ็กต์การเปลี่ยนสไลด์ที่กำหนดระยะเวลาเป็นมิลลิวินาทีก่อนสไลด์จะเลื่อนไปโดยอัตโนมัติ

## สิ่งที่คุณจะได้เรียนรู้
- วิธีตั้งค่า Aspose.Slides for Java ในโปรเจกต์ของคุณ.  
- คำแนะนำขั้นตอนต่อขั้นตอนเพื่อ **ใช้การเปลี่ยนสไลด์ที่แตกต่างกัน**.  
- เคล็ดลับเชิงปฏิบัติเพื่อ **ตั้งเวลาเลื่อนสไลด์** และ **กำหนดเวลาสไลด์**.  
- ข้อควรพิจารณาด้านประสิทธิภาพและแนวปฏิบัติที่ดีที่สุดสำหรับงานนำเสนอขนาดใหญ่.

พร้อมที่จะเปลี่ยนสไลด์ของคุณหรือยัง? มาเริ่มต้นด้วยข้อกำหนดเบื้องต้นกัน.

## ข้อกำหนดเบื้องต้น
- **ไลบรารีและการพึ่งพา** – Aspose.Slides for Java (เวอร์ชันล่าสุด, รองรับ JDK 16+).  
- **สภาพแวดล้อมการพัฒนา** – JDK ล่าสุดที่ติดตั้งและเครื่องมือสร้าง (Maven หรือ Gradle).  
- **ความรู้พื้นฐาน** – ความคุ้นเคยกับ Java, Maven/Gradle, และแนวคิดของการนำเสนอ.

## การตั้งค่า Aspose.Slides for Java
### คำแนะนำการติดตั้ง

**Maven:**  
เพิ่มการพึ่งพาต่อไปนี้ในไฟล์ `pom.xml` ของคุณ:
```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-slides</artifactId>
    <version>25.4</version>
    <classifier>jdk16</classifier>
</dependency>
```

**Gradle:**  
ใส่บรรทัดนี้ในไฟล์ `build.gradle` ของคุณ:
```gradle
implementation group: 'com.aspose', name: 'aspose-slides', version: '25.4', classifier: 'jdk16'
```

**ดาวน์โหลดโดยตรง:**  
คุณสามารถดาวน์โหลด JAR ล่าสุดจากหน้าปล่อยอย่างเป็นทางการ: [Aspose.Slides for Java releases](https://releases.aspose.com/slides/java/).

### การรับใบอนุญาต
- **ทดลองใช้ฟรี** – ทดลองใช้ API โดยไม่มีใบอนุญาตในช่วงเวลาจำกัด.  
- **ใบอนุญาตชั่วคราว** – รับคีย์ที่มีเวลาจำกัดสำหรับการประเมินผลต่อเนื่อง.  
- **ใบอนุญาตเชิงพาณิชย์** – จำเป็นสำหรับการใช้งานในผลิตภัณฑ์.

### การเริ่มต้นพื้นฐาน
`Presentation` class เป็นออบเจ็กต์หลักที่แทนไฟล์ PowerPoint ในหน่วยความจำ หลังจากคุณสร้างอินสแตนซ์ของ `Presentation` คุณสามารถโหลด, แก้ไข, และบันทึกสไลด์ได้ นี่คือตัวอย่างการโหลดงานนำเสนอที่มีอยู่เพื่อเริ่มเพิ่มการเปลี่ยนสไลด์:
```java
import com.aspose.slides.Presentation;

String dataDir = "YOUR_DOCUMENT_DIRECTORY";
Presentation pres = new Presentation(dataDir + "/YourPresentation.pptx");
```

## วิธีสร้างการเปลี่ยนสไลด์ในงานนำเสนอด้วย Aspose.Slides
ต่อไปนี้เราจะใช้การเปลี่ยนสไลด์สามประเภทที่แตกต่างกัน ตัวอย่างแต่ละอันจะทำตามขั้นตอนเดียวกัน: โหลดไฟล์, ตั้งค่าการเปลี่ยนสไลด์, กำหนดเวลา, บันทึกผลลัพธ์, และทำความสะอาดทรัพยากร.

### ใช้การเปลี่ยน Circle
#### ภาพรวม
การเปลี่ยน Circle สร้างการเคลื่อนที่วนลูปที่ราบรื่น เหมาะสำหรับการนำเสนออย่างเป็นทางการ.

**ขั้นตอนต่อขั้นตอน:**
1. **โหลดงานนำเสนอ**  
   ```java
   String dataDir = "YOUR_DOCUMENT_DIRECTORY";
   Presentation presCircle = new Presentation(dataDir + "/BetterSlideTransitions.pptx");
   ```
2. **ตั้งค่าประเภทการเปลี่ยนสไลด์**  
   ```java
   presCircle.getSlides().get_Item(0).getSlideShowTransition().setType(com.aspose.slides.TransitionType.Circle);
   ```
3. **กำหนดเวลาการเปลี่ยนสไลด์**  
   ```java
   presCircle.getSlides().get_Item(0).getSlideShowTransition().setAdvanceOnClick(true);
   presCircle.getSlides().get_Item(0).getSlideShowTransition().setAdvanceAfterTime(3000);
   ```
4. **บันทึกงานนำเสนอ**  
   ```java
   presCircle.save(dataDir + "/SampleCircleTransition_out.pptx", com.aspose.slides.SaveFormat.Pptx);
   ```
5. **ทำความสะอาดทรัพยากร**  
   ```java
   if (presCircle != null) presCircle.dispose();
   ```

### ใช้การเปลี่ยน Comb
#### ภาพรวม
การเปลี่ยน Comb แบ่งสไลด์เป็นแถบ—เหมาะสำหรับชุดสไลด์ที่มีโครงสร้างและองค์กร.

**ขั้นตอนต่อขั้นตอน:**
1. **โหลดงานนำเสนอ**  
   ```java
   String dataDir = "YOUR_DOCUMENT_DIRECTORY";
   Presentation presComb = new Presentation(dataDir + "/BetterSlideTransitions.pptx");
   ```
2. **ตั้งค่าประเภทการเปลี่ยนสไลด์**  
   ```java
   presComb.getSlides().get_Item(1).getSlideShowTransition().setType(com.aspose.slides.TransitionType.Comb);
   ```
3. **กำหนดเวลาการเปลี่ยนสไลด์**  
   ```java
   presComb.getSlides().get_Item(1).getSlideShowTransition().setAdvanceOnClick(true);
   presComb.getSlides().get_Item(1).getSlideShowTransition().setAdvanceAfterTime(5000);
   ```
4. **บันทึกงานนำเสนอ**  
   ```java
   presComb.save(dataDir + "/SampleCombTransition_out.pptx", com.aspose.slides.SaveFormat.Pptx);
   ```
5. **ทำความสะอาดทรัพยากร**  
   ```java
   if (presComb != null) presComb.dispose();
   ```

### ใช้การเปลี่ยน Zoom
#### ภาพรวม
Zoom เน้นพื้นที่เฉพาะของสไลด์, สร้างเอฟเฟกต์การเข้าสู่ที่น่าสนใจ.

**ขั้นตอนต่อขั้นตอน:**
1. **โหลดงานนำเสนอ**  
   ```java
   String dataDir = "YOUR_DOCUMENT_DIRECTORY";
   Presentation presZoom = new Presentation(dataDir + "/BetterSlideTransitions.pptx");
   ```
2. **ตั้งค่าประเภทการเปลี่ยนสไลด์**  
   ```java
   presZoom.getSlides().get_Item(2).getSlideShowTransition().setType(com.aspose.slides.TransitionType.Zoom);
   ```
3. **กำหนดเวลาการเปลี่ยนสไลด์**  
   ```java
   presZoom.getSlides().get_Item(2).getSlideShowTransition().setAdvanceOnClick(true);
   presZoom.getSlides().get_Item(2).getSlideShowTransition().setAdvanceAfterTime(7000);
   ```
4. **บันทึกงานนำเสนอ**  
   ```java
   presZoom.save(dataDir + "/SampleZoomTransition_out.pptx", com.aspose.slides.SaveFormat.Pptx);
   ```
5. **ทำความสะอาดทรัพยากร**  
   ```java
   if (presZoom != null) presZoom.dispose();
   ```

## การประยุกต์ใช้งานจริง
- **การนำเสนอธุรกิจ:** ใช้การเปลี่ยน Circle เพื่อการเปลี่ยนที่ราบรื่นและเป็นมืออาชีพระหว่างหัวข้อในวาระ.  
- **เนื้อหาการศึกษา:** ใช้ Zoom เพื่อเน้นแผนภาพหรือสูตรสำคัญระหว่างการบรรยาย.  
- **การนำเสนอการตลาด:** เอฟเฟกต์ Comb ให้ความรู้สึกสะอาดและเป็นระเบียบสำหรับการแยกรายละเอียดคุณลักษณะของผลิตภัณฑ์.  

คุณสามารถอัตโนมัติกระบวนการเหล่านี้ใน pipeline CI/CD เพื่อสร้างชุดสไลด์แบบอัตโนมัติได้.

## ข้อควรพิจารณาด้านประสิทธิภาพ
- **ทำลายงานนำเสนอ:** เรียก `dispose()` เสมอเพื่อปล่อยทรัพยากรเนทีฟ.  
- **หลีกเลี่ยงการเปิดไฟล์ขนาดใหญ่พร้อมกัน:** ประมวลผลงานนำเสนอหนึ่งครั้งเพื่อรักษาการใช้หน่วยความจำให้ต่ำ.  
- **ตรวจสอบ heap:** ใช้เครื่องมือ JVM เพื่อตรวจสอบการเพิ่มขึ้นของหน่วยความจำเมื่อจัดการชุดสไลด์ขนาดใหญ่มาก.

## ปัญหาทั่วไปและวิธีแก้
The `License` class loads a license file to unlock the full Aspose.Slides features.

| ปัญหา | วิธีแก้ |
|-------|----------|
| **OutOfMemoryError** เมื่อโหลด PPTX ขนาดใหญ่ | ประมวลผลสไลด์เป็นชุดหรือเพิ่ม heap ของ JVM (`-Xmx`). |
| การเปลี่ยนสไลด์ไม่แสดงใน PowerPoint | ตรวจสอบว่าคุณบันทึกเป็นรูปแบบ PPTX และเปิดในเวอร์ชัน PowerPoint ล่าสุด. |
| ไม่ได้ใช้ใบอนุญาต | เรียก `License license = new License(); license.setLicense("path/to/license.xml");` ก่อนสร้าง `Presentation`. |

## คำถามที่พบบ่อย

**ถาม: Aspose.Slides for Java คืออะไร?**  
ตอบ: เป็น API ที่แข็งแกร่งที่ให้คุณสร้าง, แก้ไข, และแปลงไฟล์ PowerPoint อย่างโปรแกรมเมติกจากแอปพลิเคชัน Java.

**ถาม: ฉันจะใช้การเปลี่ยนสไลด์กับสไลด์เฉพาะอย่างไร?**  
ตอบ: เข้าถึงสไลด์ด้วย `presentation.getSlides().get_Item(index)` และตั้งค่าประเภทการเปลี่ยนสไลด์โดยใช้ `getSlideShowTransition().setType(...)`. `getSlideShowTransition()` คืนค่าออบเจ็กต์การตั้งค่าการเปลี่ยนสไลด์สำหรับสไลด์นั้น.

**ถาม: ฉันสามารถปรับระยะเวลาของการเปลี่ยนสไลด์ได้หรือไม่?**  
ตอบ: ได้. ใช้ `setAdvanceAfterTime(milliseconds)` เพื่อกำหนดระยะเวลาที่สไลด์ค้างอยู่ก่อนที่จะเลื่อนไป `setAdvanceAfterTime` เป็นเมธอดของออบเจ็กต์การเปลี่ยนสไลด์ที่ตั้งค่าระยะเวลาเป็นมิลลิวินาทีก่อนสไลด์จะเลื่อนไปโดยอัตโนมัติ.

**ถาม: แนวปฏิบัติที่ดีที่สุดสำหรับการจัดการหน่วยความจำคืออะไร?**  
ตอบ: ทำลายออบเจ็กต์ `Presentation` แต่ละอันทันทีที่เสร็จ, หลีกเลี่ยงการโหลดไฟล์ขนาดใหญ่หลายไฟล์พร้อมกัน, และตรวจสอบ heap ของ JVM.

**ถาม: ฉันสามารถหา รายการเต็มของประเภทการเปลี่ยนสไลด์ที่รองรับได้จากที่ไหน?**  
ตอบ: ดูที่ [Aspose.Slides for Java documentation](https://docs.aspose.com/slides/java/) อย่างเป็นทางการสำหรับรายการที่ครบถ้วน.

## สรุป
ตอนนี้คุณรู้วิธี **เพิ่ม Aspose Slides Maven dependency**, **สร้างการเปลี่ยนสไลด์ในงานนำเสนอ** ด้วย Java, ตั้งเวลาเลื่อนสไลด์ที่แม่นยำ, และกำหนดเวลาสำหรับประสบการณ์การชมที่ราบรื่นขึ้น ทดลองใช้เอฟเฟกต์ต่าง ๆ, ผสานกับแอนิเมชันแบบกำหนดเอง, และรวมตรรกะนี้เข้าสู่ระบบรายงานหรือแพลตฟอร์ม e‑learning ที่ใหญ่ขึ้น.

---

**อัปเดตล่าสุด:** 2026-12-23  
**ทดสอบด้วย:** Aspose.Slides 25.12 (JDK 17 classifier)  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [ไลบรารี Java PowerPoint: การเปลี่ยนสไลด์ด้วย Aspose.Slides](/slides/java/animations-transitions/aspose-slides-java-presentation-automation/)
- [แอนิเมชันสไลด์ขั้นสูง Aspose Slides Java](/slides/java/animations-transitions/advanced-slide-animations-aspose-slides-java/)
- [วิธีตั้งค่าการเปลี่ยนสไลด์ใน PowerPoint ด้วย Aspose.Slides for Java](/slides/java/animations-transitions/master-slide-transitions-aspose-slides-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}

{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}