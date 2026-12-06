---
date: '2026-12-06'
description: Comment ajouter une animation aux diapositives PowerPoint en utilisant
  Aspose Slides Maven pour Java – changer les couleurs, masquer les objets au clic
  ou après l'animation, et enregistrer le résultat au format PPTX.
images:
- /java/animations-transitions/advanced-slide-animations-aspose-slides-java/og-image.png
keywords:
- how to add animation
- hide object after animation
- hide object on click
- aspose slides maven
- java slide animation
lastmod: '2026-12-06'
og_description: Comment ajouter une animation avec Aspose Slides Maven en Java. Ce
  guide vous montre comment changer les couleurs d'animation, masquer les objets au
  clic ou après l'animation, et exporter un fichier PPTX entièrement animé.
og_image_alt: Guide showing how to add advanced slide animations using Aspose.Slides
  Maven for Java
og_title: Comment ajouter une animation avec Aspose Slides Maven en Java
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
title: Comment ajouter une animation avec Aspose Slides Maven en Java
url: /fr/java/animations-transitions/advanced-slide-animations-aspose-slides-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose Slides Maven : maîtrisez les animations de diapositives avancées en Java

Dans le monde des présentations en évolution rapide d’aujourd’hui, apprendre **comment ajouter des animations** avec Aspose Slides Maven vous donne le pouvoir de créer des effets de diapositives accrocheurs sans vous battre avec des API de bas niveau. Que vous construisiez une conférence éducative, une démonstration de produit ou un pitch d’investisseur à enjeux élevés, la bonne animation maintient votre audience concentrée et renforce la rétention du message. Ce guide vous montre comment utiliser **Aspose.Slides** pour Java avec **Maven** afin de créer, personnaliser et enregistrer rapidement et de façon fiable des animations de diapositives avancées.

## Réponses rapides
- **Quelle est la façon principale d’ajouter Aspose.Slides à un projet Java ?** Utilisez la dépendance Maven `com.aspose:aspose-slides`.
- **Comment masquer un objet après un clic de souris ?** Définissez `AfterAnimationType.HideOnNextMouseClick` sur l’effet.
- **Quelle méthode enregistre une présentation au format PPTX ?** `presentation.save(path, SaveFormat.Pptx)`.
- **Ai‑je besoin d’une licence pour le développement ?** Un essai gratuit suffit pour l’évaluation ; une licence est requise pour la production.
- **Puis‑je changer la couleur après l’animation ?** Oui, en définissant `AfterAnimationType.Color` et en spécifiant la couleur.

## Qu’est‑ce que Aspose Slides Maven ?
L’intégration Aspose Slides Maven est un ensemble de bibliothèques Java distribuées via Maven qui vous permet de créer, modifier et rendre des fichiers PowerPoint de façon programmatique. Elle abstrait le format de fichier PowerPoint afin que vous puissiez manipuler diapositives, formes et animations avec du simple code Java.

## Pourquoi les animations de diapositives avancées sont importantes
Les animations de diapositives avancées vous permettent de contrôler le flux visuel d’une présentation, de mettre en avant des données clés et de masquer les distractions au bon moment. **Aspose.Slides prend en charge plus de 50 formats d’entrée et de sortie** et peut traiter des présentations de plusieurs centaines de pages sans charger le fichier complet en mémoire, offrant une lecture fluide même sur du matériel modeste.

## Comment ajouter une animation à une diapositive
IEffect représente un effet d’animation appliqué à une forme sur une diapositive.  
AfterAnimationType spécifie ce qui arrive à une forme après la fin de son animation.  
Chargez une présentation, localisez la diapositive cible et ajoutez un `IEffect` à sa séquence principale. Puis définissez le `AfterAnimationType` souhaité — tel que `HideOnNextMouseClick`, `Color` ou `HideAfterAnimation` — et configurez éventuellement des propriétés comme la couleur de remplissage. Enfin, enregistrez la présentation avec `SaveFormat.Pptx` pour conserver tous les effets.

## Ce que vous apprendrez
- **Chargement de présentations** – Chargez sans effort des fichiers existants.  
- **Manipulation de diapositives** – Clonez des diapositives et ajoutez‑les comme nouvelles.  
- **Personnalisation des animations** – Modifiez les effets d’animation, masquez au clic, changez les couleurs et masquez après l’animation.  
- **Enregistrement de présentations** – Exportez le deck modifié au format PPTX.

## Prérequis

### Bibliothèques et dépendances requises
- Java Development Kit (JDK) 16 ou supérieur  
- Bibliothèque **Aspose.Slides for Java** (ajoutée via Maven, Gradle ou téléchargement direct)

### Exigences de configuration de l’environnement
Configurez Maven ou Gradle pour gérer la dépendance Aspose.Slides.

### Prérequis de connaissances
Concepts de base de la programmation Java et de la gestion de fichiers.

## Configuration d’Aspose.Slides pour Java

Voici les trois méthodes prises en charge pour intégrer Aspose.Slides à votre projet.

**Maven :**  
```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-slides</artifactId>
    <version>25.4</version>
    <classifier>jdk16</classifier>
</dependency>
```

**Gradle :**  
```gradle
implementation group: 'com.aspose', name: 'aspose-slides', version: '25.4', classifier: 'jdk16'
```

**Téléchargement direct :**  
Téléchargez la dernière version depuis [Aspose.Slides for Java releases](https://releases.aspose.com/slides/java/).

### Licence
Commencez avec un essai gratuit ou obtenez une licence temporaire pour un accès complet aux fonctionnalités. Une licence achetée supprime les limitations d’évaluation.

### Initialisation et configuration de base
```java
import com.aspose.slides.*;

// Load your presentation file into Aspose.Slides environment
String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

## Comment utiliser Aspose Slides Maven pour des animations de diapositives avancées
Chargez un objet `Presentation`, localisez la diapositive cible et ajoutez un `IEffect` à sa séquence principale. Puis définissez le `AfterAnimationType` souhaité — tel que `HideOnNextMouseClick`, `Color` ou `HideAfterAnimation` — et configurez éventuellement des propriétés comme la couleur de remplissage. Enfin, enregistrez la présentation avec `SaveFormat.Pptx` pour conserver tous les effets.

### Fonctionnalité 1 : charger une présentation

#### Vue d’ensemble
Charger une présentation existante est la première étape de toute manipulation.

#### Ancre de définition
`Presentation` est la classe centrale qui contient l’ensemble du fichier PowerPoint en mémoire.

#### Implémentation pas à pas
**Charger la présentation**  
```java
import com.aspose.slides.*;

String presentationPath = "YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx";
Presentation pres = new Presentation(presentationPath);
```

**Nettoyer les ressources**  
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
*Pourquoi est‑ce important ?* Une gestion correcte des ressources évite les fuites de mémoire, surtout lors du traitement de gros decks.

### Fonctionnalité 2 : ajouter une nouvelle diapositive et cloner une existante (create new slide java)

#### Vue d’ensemble
Cloner des diapositives vous permet de réutiliser du contenu sans le reconstruire à partir de zéro, un besoin fréquent lorsque vous voulez **create new slide java** de façon programmatique.

#### Ancre de définition
`ISlide` représente une diapositive unique au sein d’une `Presentation`.

#### Implémentation pas à pas
**Cloner la diapositive**  
```java
import com.aspose.slides.*;

Presentation pres = new Presentation("YOUR_DOCUMENT_DIRECTORY/AnimationAfterEffect.pptx");
try {
    ISlide clonedSlide = pres.getSlides().addClone(pres.getSlides().get_Item(0));
} finally {
    cleanup(pres);
}
```

### Fonctionnalité 3 : changer le type d’animation après en “hide on next mouse click” (hide on click java)

#### Vue d’ensemble
Masquez un objet après le prochain clic de souris pour garder l’attention de l’audience sur le nouveau contenu.

#### Ancre de définition
`AfterAnimationType.HideOnNextMouseClick` masque la forme lors du prochain clic de souris.

#### Implémentation pas à pas
**Modifier l’effet d’animation**  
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

### Fonctionnalité 4 : changer le type d’animation après en “color” et définir la propriété couleur (change animation color java)

#### Vue d’ensemble
Appliquez un changement de couleur après la fin d’une animation pour attirer l’attention.

#### Ancre de définition
`AfterAnimationType.Color` change la couleur de remplissage de la forme après la fin de l’animation.

#### Implémentation pas à pas
**Définir la couleur d’animation**  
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

### Fonctionnalité 5 : changer le type d’animation après en “hide after animation”

#### Vue d’ensemble
Masquez automatiquement un objet dès que son animation se termine pour une transition propre.

#### Ancre de définition
`AfterAnimationType.HideAfterAnimation` rend la forme invisible immédiatement après la fin de son animation.

#### Implémentation pas à pas
**Implémenter le masquage après animation**  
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

### Fonctionnalité 6 : enregistrer la présentation

#### Vue d’ensemble
Persistez toutes les modifications en enregistrant le fichier au format PPTX.

#### Ancre de définition
`SaveFormat.Pptx` est la valeur d’énumération qui écrit la présentation sous forme de fichier PPTX.

#### Implémentation pas à pas
**Enregistrer la présentation**  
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

## Applications pratiques
- **Présentations éducatives** – Mettez en avant les concepts clés avec des animations de changement de couleur.  
- **Réunions d’affaires** – Masquez les graphiques d’accompagnement après un clic pour garder le focus sur l’orateur.  
- **Lancements de produits** – Révélez dynamiquement les fonctionnalités à l’aide d’effets de masquage après animation.

## Considérations de performance
- Libérez rapidement les objets `Presentation`.  
- Utilisez la dernière version d’Aspose.Slides pour bénéficier des améliorations de performance.  
- Surveillez l’utilisation du heap Java lors du traitement de gros decks ; Aspose.Slides peut diffuser des fichiers de plusieurs centaines de pages sans consommer toute la mémoire.

## Problèmes courants et solutions
| Problème | Solution |
|----------|----------|
| **Fuite de mémoire après de nombreuses opérations sur les diapositives** | Appelez toujours `presentation.dispose()` dans un bloc `finally` (comme montré). |
| **Le type d’animation n’est pas appliqué** | Vérifiez que vous itérez sur la bonne `ISequence` (séquence principale) et que l’effet existe sur la diapositive. |
| **Le fichier enregistré est corrompu** | Assurez‑vous que le répertoire du chemin de sortie existe et que vous disposez des droits d’écriture. |

## Questions fréquemment posées

**Q : Comment ajouter une animation à une forme nouvellement créée ?**  
R : Après avoir ajouté la forme à la diapositive, créez un `IEffect` via `slide.getTimeline().getMainSequence().addEffect(shape, EffectType.Fade, EffectSubtype.None, 0);` puis définissez le `AfterAnimationType` souhaité.

**Q : Puis‑je changer la couleur après l’animation en autre chose que le vert ?**  
R : Absolument – remplacez `Color.GREEN` par n’importe quelle valeur `java.awt.Color`, comme `Color.RED` ou `new Color(255, 165, 0)` pour l’orange.

**Q : Le “hide on click java” est‑il pris en charge sur tous les objets de diapositive ?**  
R : Oui, toute `IShape` disposant d’un `IEffect` associé peut utiliser `AfterAnimationType.HideOnNextMouseClick`.

**Q : Ai‑je besoin d’une licence distincte pour chaque environnement de déploiement ?**  
R : Une licence unique couvre tous les environnements (développement, test, production) tant que vous respectez les conditions de licence.

**Q : Quelle version d’Aspose.Slides est requise pour ces fonctionnalités ?**  
R : Les exemples ciblent Aspose.Slides 25.4 (jdk16) mais les versions antérieures 24.x supportent également les API présentées.

---

**Dernière mise à jour :** 2026-12-06  
**Testé avec :** Aspose.Slides 25.4 (jdk16)  
**Auteur :** Aspose

## Tutoriels associés

- [Add animation to PowerPoint chart using Aspose.Slides for Java – A Step‑by‑Step Guide](/slides/java/animations-transitions/animate-charts-pptx-aspose-slides-java/)
- [Add Fly Animation Powerpoint Aspose Slides Java](/slides/java/animations-transitions/add-fly-animation-powerpoint-aspose-slides-java/)
- [Create Dynamic Powerpoint Java – Aspose.Slides Animation Types Guide](/slides/java/animations-transitions/aspose-slides-java-animation-comparison-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}