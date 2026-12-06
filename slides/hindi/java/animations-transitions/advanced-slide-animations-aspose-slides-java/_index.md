---
date: '2026-12-06'
description: Java के लिए Aspose Slides Maven का उपयोग करके PowerPoint स्लाइड्स में
  animation कैसे जोड़ें – colors बदलें, click पर या animation के बाद objects को hide
  करें, और परिणाम को PPTX के रूप में सहेजें।
images:
- /java/animations-transitions/advanced-slide-animations-aspose-slides-java/og-image.png
keywords:
- how to add animation
- hide object after animation
- hide object on click
- aspose slides maven
- java slide animation
lastmod: '2026-12-06'
og_description: Java में Aspose Slides Maven के साथ animation कैसे जोड़ें। यह गाइड
  आपको दिखाता है कि animation colors कैसे बदलें, click पर या animation के बाद objects
  को hide करें, और एक fully animated PPTX फ़ाइल को export करें।
og_image_alt: Guide showing how to add advanced slide animations using Aspose.Slides
  Maven for Java
og_title: Java में Aspose Slides Maven के साथ animation कैसे जोड़ें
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
title: Java में Aspose Slides Maven के साथ animation कैसे जोड़ें
url: /hi/java/animations-transitions/advanced-slide-animations-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose Slides Maven: जावा में उन्नत स्लाइड एनीमेशन में महारत हासिल करें

आज की तेज़ गति वाली प्रस्तुति दुनिया में, Aspose Slides Maven के साथ **एनीमेशन कैसे जोड़ें** सीखना आपको लो‑लेवल APIs से जूझे बिना आकर्षक स्लाइड प्रभाव बनाने की शक्ति देता है। चाहे आप शैक्षिक व्याख्यान, उत्पाद डेमो, या उच्च‑स्तरीय निवेशक पिच बना रहे हों, सही एनीमेशन आपके दर्शकों को केंद्रित रखता है और संदेश की याददाश्त को बढ़ाता है। यह गाइड आपको **Aspose.Slides** for Java के साथ **Maven** का उपयोग करके उन्नत स्लाइड एनीमेशन को जल्दी और भरोसेमंद तरीके से बनाने, अनुकूलित करने और सहेजने के चरण दिखाता है।

## त्वरित उत्तर
- **Aspose.Slides को Java प्रोजेक्ट में जोड़ने का मुख्य तरीका क्या है?** Use the Maven dependency `com.aspose:aspose-slides`.
- **How can I hide an object after a mouse click?** Set `AfterAnimationType.HideOnNextMouseClick` on the effect.
- **Which method saves a presentation as PPTX?** `presentation.save(path, SaveFormat.Pptx)`.
- **Do I need a license for development?** A free trial works for evaluation; a license is required for production.
- **Can I change the after‑animation color?** Yes, by setting `AfterAnimationType.Color` and specifying the color.

## Aspose Slides Maven क्या है?
Aspose Slides Maven एकीकरण Maven के माध्यम से प्रदान किए गए जावा लाइब्रेरीज़ का सेट है जो आपको प्रोग्रामेटिक रूप से PowerPoint फ़ाइलें बनाने, संपादित करने और रेंडर करने की सुविधा देता है। यह PowerPoint फ़ाइल फ़ॉर्मेट को एब्स्ट्रैक्ट करता है ताकि आप साधारण जावा कोड का उपयोग करके स्लाइड्स, शेप्स और एनीमेशन को नियंत्रित कर सकें।

## उन्नत स्लाइड एनीमेशन क्यों महत्वपूर्ण हैं
उन्नत स्लाइड एनीमेशन आपको डेक के दृश्य प्रवाह को नियंत्रित करने, प्रमुख डेटा को उजागर करने और सही क्षण पर बाधाओं को छुपाने की अनुमति देते हैं। **Aspose.Slides 50+ इनपुट और आउटपुट फ़ॉर्मेट का समर्थन करता है** और पूरी फ़ाइल को मेमोरी में लोड किए बिना सैकड़ों पृष्ठों वाली प्रस्तुतियों को प्रोसेस कर सकता है, जिससे सीमित हार्डवेयर पर भी सुगम प्लेबैक मिलता है।

## स्लाइड में एनीमेशन कैसे जोड़ें
IEffect स्लाइड पर किसी शेप पर लागू एनीमेशन प्रभाव को दर्शाता है।  
AfterAnimationType निर्धारित करता है कि एनीमेशन समाप्त होने के बाद शेप के साथ क्या होता है।  
एक प्रस्तुति लोड करें, लक्ष्य स्लाइड खोजें, और उसके मुख्य क्रम में `IEffect` जोड़ें। फिर इच्छित `AfterAnimationType` सेट करें—जैसे `HideOnNextMouseClick`, `Color`, या `HideAfterAnimation`—और वैकल्पिक रूप से फ़िल रंग जैसी प्रॉपर्टी कॉन्फ़िगर करें। अंत में, सभी प्रभावों को संरक्षित रखने के लिए `SaveFormat.Pptx` के साथ प्रस्तुति सहेजें।

## आप क्या सीखेंगे
- **प्रस्तुति लोड करना** – मौजूदा फ़ाइलों को सहजता से लोड करें।  
- **स्लाइड्स को संभालना** – स्लाइड्स को क्लोन करें और उन्हें नई स्लाइड्स के रूप में जोड़ें।  
- **एनीमेशन को अनुकूलित करना** – एनीमेशन प्रभाव बदलें, क्लिक पर छुपाएँ, रंग बदलें, और एनीमेशन के बाद छुपाएँ।  
- **प्रस्तुति सहेजना** – संपादित डेक को PPTX के रूप में निर्यात करें।

## पूर्वापेक्षाएँ

### आवश्यक लाइब्रेरी और निर्भरताएँ
- Java Development Kit (JDK) 16 या उससे ऊपर
- **Aspose.Slides for Java** लाइब्रेरी (Maven, Gradle, या सीधे डाउनलोड द्वारा जोड़ी गई)

### पर्यावरण सेटअप आवश्यकताएँ
Aspose.Slides निर्भरता को प्रबंधित करने के लिए Maven या Gradle को कॉन्फ़िगर करें।

### ज्ञान पूर्वापेक्षाएँ
बुनियादी जावा प्रोग्रामिंग और फ़ाइल‑हैंडलिंग अवधारणाएँ।

## Aspose.Slides for Java सेटअप करना

नीचे आपके प्रोजेक्ट में Aspose.Slides लाने के तीन समर्थित तरीके दिए गए हैं।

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
नवीनतम रिलीज़ को [Aspose.Slides for Java releases](https://releases.aspose.com/slides/java/) से डाउनलोड करें।

### लाइसेंसिंग
पहले एक मुफ्त ट्रायल से शुरू करें या पूर्ण फीचर एक्सेस के लिए एक अस्थायी लाइसेंस प्राप्त करें। खरीदा गया लाइसेंस मूल्यांकन सीमाओं को हटा देता है।

### बुनियादी आरंभिककरण और सेटअप
```java
import com.aspose.slides.*;

// Load your presentation file into Aspose.Slides environment
String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

## उन्नत स्लाइड एनीमेशन के लिए Aspose Slides Maven का उपयोग कैसे करें
`Presentation` ऑब्जेक्ट लोड करें, लक्ष्य स्लाइड खोजें, और उसके मुख्य क्रम में `IEffect` जोड़ें। फिर इच्छित `AfterAnimationType` सेट करें—जैसे `HideOnNextMouseClick`, `Color`, या `HideAfterAnimation`—और वैकल्पिक रूप से फ़िल रंग जैसी प्रॉपर्टी कॉन्फ़िगर करें। अंत में, सभी प्रभावों को संरक्षित रखने के लिए `SaveFormat.Pptx` के साथ प्रस्तुति सहेजें।

### फ़ीचर 1: प्रस्तुति लोड करना

#### सारांश
मौजूदा प्रस्तुति को लोड करना किसी भी हेरफेर का पहला कदम है।

#### परिभाषा एंकर
`Presentation` वह मुख्य क्लास है जो पूरी PowerPoint फ़ाइल को मेमोरी में रखता है।

#### स्टेप‑बाय‑स्टेप कार्यान्वयन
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
*यह क्यों महत्वपूर्ण है?* उचित संसाधन प्रबंधन मेमोरी लीक को रोकता है, विशेष रूप से बड़े डेक्स को संभालते समय।

### फ़ीचर 2: नई स्लाइड जोड़ना और मौजूदा को क्लोन करना (create new slide java)

#### सारांश
स्लाइड्स को क्लोन करने से आप सामग्री को पुनः उपयोग कर सकते हैं बिना इसे शून्य से बनाये, यह आम आवश्यकता है जब आप प्रोग्रामेटिक रूप से **create new slide java** बनाना चाहते हैं।

#### परिभाषा एंकर
`ISlide` एक `Presentation` के भीतर एकल स्लाइड को दर्शाता है।

#### स्टेप‑बाय‑स्टेप कार्यान्वयन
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

### फ़ीचर 3: after animation type को “hide on next mouse click” में बदलना (hide on click java)

#### सारांश
अगले माउस क्लिक के बाद किसी ऑब्जेक्ट को छुपाएँ ताकि दर्शकों का ध्यान नई सामग्री पर बना रहे।

#### परिभाषा एंकर
`AfterAnimationType.HideOnNextMouseClick` अगले माउस क्लिक पर शेप को छुपा देता है।

#### स्टेप‑बाय‑स्टेप कार्यान्वयन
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

### फ़ीचर 4: after animation type को “color” में बदलना और रंग प्रॉपर्टी सेट करना (change animation color java)

#### सारांश
एनीमेशन समाप्त होने के बाद रंग परिवर्तन लागू करें ताकि ध्यान आकर्षित हो।

#### परिभाषा एंकर
`AfterAnimationType.Color` एनीमेशन समाप्त होने के बाद शेप के फ़िल रंग को बदलता है।

#### स्टेप‑बाय‑स्टेप कार्यान्वयन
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

### फ़ीचर 5: after animation type को “hide after animation” में बदलना

#### सारांश
एनीमेशन समाप्त होते ही ऑब्जेक्ट को स्वचालित रूप से छुपाएँ ताकि साफ़ ट्रांज़िशन हो।

#### परिभाषा एंकर
`AfterAnimationType.HideAfterAnimation` एनीमेशन समाप्त होते ही शेप को तुरंत अदृश्य बना देता है।

#### स्टेप‑बाय‑स्टेप कार्यान्वयन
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

### फ़ीचर 6: प्रस्तुति सहेजना

#### सारांश
फ़ाइल को PPTX के रूप में सहेजकर सभी परिवर्तन स्थायी बनाएं।

#### परिभाषा एंकर
`SaveFormat.Pptx` वह enum मान है जो प्रस्तुति को PPTX फ़ाइल के रूप में लिखता है।

#### स्टेप‑बाय‑स्टेप कार्यान्वयन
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

## व्यावहारिक अनुप्रयोग
- **शैक्षिक प्रस्तुतियाँ** – रंग‑परिवर्तन एनीमेशन के साथ प्रमुख अवधारणाओं को उजागर करें।
- **व्यावसायिक मीटिंग्स** – क्लिक के बाद सहायक ग्राफिक्स को छुपाएँ ताकि वक्ता पर ध्यान बना रहे।
- **उत्पाद लॉन्च** – hide‑after‑animation प्रभावों का उपयोग करके फीचर्स को गतिशील रूप से उजागर करें।

## प्रदर्शन संबंधी विचार
- `Presentation` ऑब्जेक्ट्स को तुरंत डिस्पोज़ करें।  
- प्रदर्शन सुधार के लिए नवीनतम Aspose.Slides संस्करण का उपयोग करें।  
- बड़े डेक्स को प्रोसेस करते समय जावा हीप उपयोग की निगरानी करें; Aspose.Slides पूरी मेमोरी उपयोग किए बिना सैकड़ों पृष्ठों वाली फ़ाइलों को स्ट्रीम कर सकता है।

## सामान्य समस्याएँ और समाधान
| समस्या | समाधान |
|-------|----------|
| **Memory leak after many slide operations** | Always call `presentation.dispose()` in a `finally` block (as shown). |
| **Animation type not applied** | Verify you are iterating over the correct `ISequence` (main sequence) and that the effect exists on the slide. |
| **Saved file is corrupted** | Ensure the output path directory exists and you have write permissions. |

## अक्सर पूछे जाने वाले प्रश्न

**Q: मैं एक नई बनाई गई शेप में एनीमेशन कैसे जोड़ूँ?**  
A: शेप को स्लाइड में जोड़ने के बाद, `slide.getTimeline().getMainSequence().addEffect(shape, EffectType.Fade, EffectSubtype.None, 0);` के माध्यम से एक `IEffect` बनाएं और फिर इच्छित `AfterAnimationType` सेट करें।

**Q: क्या मैं एनीमेशन के बाद का रंग हरे के अलावा किसी अन्य रंग में बदल सकता हूँ?**  
A: बिल्कुल – `Color.GREEN` को किसी भी `java.awt.Color` मान से बदलें, जैसे `Color.RED` या नारंगी के लिए `new Color(255, 165, 0)`।

**Q: क्या “hide on click java” सभी स्लाइड ऑब्जेक्ट्स पर समर्थित है?**  
A: हाँ, कोई भी `IShape` जिसके पास संबंधित `IEffect` है, `AfterAnimationType.HideOnNextMouseClick` का उपयोग कर सकता है।

**Q: क्या मुझे प्रत्येक डिप्लॉयमेंट वातावरण के लिए अलग लाइसेंस चाहिए?**  
A: एकल लाइसेंस सभी वातावरणों (विकास, परीक्षण, उत्पादन) को कवर करता है जब तक आप लाइसेंस शर्तों का पालन करते हैं।

**Q: इन सुविधाओं के लिए Aspose.Slides का कौन सा संस्करण आवश्यक है?**  
A: उदाहरण Aspose.Slides 25.4 (jdk16) को लक्षित करते हैं, लेकिन पहले के 24.x संस्करण भी दिखाए गए API का समर्थन करते हैं।

---

**अंतिम अपडेट:** 2026-12-06  
**परीक्षण किया गया:** Aspose.Slides 25.4 (jdk16)  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल

- [Aspose.Slides for Java का उपयोग करके PowerPoint चार्ट में एनीमेशन जोड़ें – चरण‑दर‑चरण गाइड](/slides/java/animations-transitions/animate-charts-pptx-aspose-slides-java/)
- [Powerpoint में Fly एनीमेशन जोड़ें – Aspose Slides Java](/slides/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/)
- [डायनामिक Powerpoint Java बनाएं – Aspose.Slides एनीमेशन प्रकार गाइड](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}