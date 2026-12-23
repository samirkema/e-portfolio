---
layout: post
title: "Following the bottleneck: our paper on real-time drone perception"
category: recherche
---

📄 **[Toward Real-Time Drone Perception: Following the Bottleneck in a Foundation-Model 6D Pose Estimator](https://openreview.net/pdf?id=xvkNuEUN69)**  
*Samir Tamboura, Harshil Jain, Ching-En Kung · Parallel Programming, National Taiwan University, Fall 2026*

[Paper (PDF)](https://openreview.net/pdf?id=xvkNuEUN69) · [OpenReview](https://openreview.net/forum?id=xvkNuEUN69) · [Code](https://github.com/samirkema/energy-aware-edge-perception)

## English

At 10 metres per second, a drone that thinks for a tenth of a second has already flown one metre. 🚁

That is the starting point of the paper I wrote with Harshil Jain and Ching-En Kung for the **Parallel Programming** course at NTU. The course runs its project like a small conference: you submit a paper on OpenReview, reviewers comment on it, you answer them, then you hand in a final version.

**The problem**

To land on a pad or grasp an object, a drone needs more than a box drawn around it: it needs the object's position, orientation and size in 3D. Recent AI models can do this, but they are heavy. We took one of them, F2G-Pose, and asked how far parallel programming could speed it up on a laptop GPU.

**Chasing the bottleneck**

Our method fits in one sentence: measure, fix the slowest part, measure again. Each time, the bottleneck moves somewhere else.

We compiled the largest network, removed needless waiting between CPU and GPU, processed all the objects of an image together, and let the CPU prepare the next image while the GPU worked on the current one. That made it **2.7 times faster**. Then the profile showed that those techniques had given all they could: the GPU was simply busy computing. The remaining lever was numerical precision, and it took us to **7.3 times the original speed**, with the same accuracy on our test set of 186 objects.

Part of that gain comes from using lighter numbers. Compared with the original model already running in reduced precision, we are 4.1 times faster.

**What I learned**

Order matters. Processing objects together gained nothing until the main network was compiled. The same idea, applied too early, is useless.

And a plausible culprit is not always the right one. At one point accuracy collapsed and we blamed reduced precision. The real cause was the way one operation was exported.

**What is still missing**

The system keeps up with a camera at 10 images per second, but each answer takes about 125 ms, above the 100 ms we were aiming for. And we tested on a laptop, not on the small 5 to 15 W boards a drone can carry. That is the next step.

---

## Français

À 10 mètres par seconde, un drone qui réfléchit pendant un dixième de seconde a déjà parcouru un mètre. 🚁

C'est le point de départ du papier que j'ai écrit avec Harshil Jain et Ching-En Kung pour le cours de **Parallel Programming** de la NTU. Le projet s'y déroule comme une petite conférence : on soumet un papier sur OpenReview, des relecteurs le commentent, on leur répond, puis on rend une version finale.

**Le problème**

Pour se poser sur une plateforme ou saisir un objet, un drone a besoin de plus qu'un cadre dessiné autour : il lui faut la position, l'orientation et la taille de l'objet en 3D. Des modèles d'IA récents savent le faire, mais ils sont lourds. Nous en avons pris un, F2G-Pose, et cherché jusqu'où la programmation parallèle pouvait l'accélérer sur le GPU d'un ordinateur portable.

**À la poursuite du goulot d'étranglement**

Notre méthode tient en une phrase : mesurer, corriger la partie la plus lente, mesurer à nouveau. À chaque fois, le goulot se déplace ailleurs.

Nous avons compilé le plus gros réseau, supprimé des attentes inutiles entre le CPU et le GPU, traité ensemble tous les objets d'une image, et laissé le CPU préparer l'image suivante pendant que le GPU travaillait sur l'image en cours. Résultat : **2,7 fois plus rapide**. Les mesures ont ensuite montré que ces techniques avaient donné tout ce qu'elles pouvaient : le GPU était simplement occupé à calculer. Il restait un levier, la précision numérique, qui nous a menés à **7,3 fois la vitesse d'origine**, avec la même exactitude sur notre jeu de test de 186 objets.

Une partie de ce gain vient de l'utilisation de nombres plus légers. Face au modèle d'origine déjà exécuté en précision réduite, nous sommes 4,1 fois plus rapides.

**Ce que j'ai appris**

L'ordre compte. Traiter les objets ensemble n'apportait rien tant que le réseau principal n'était pas compilé. La même idée, appliquée trop tôt, ne sert à rien.

Et le coupable plausible n'est pas toujours le bon. À un moment, l'exactitude s'est effondrée et nous avons accusé la précision réduite. La vraie cause était la façon dont une opération était exportée.

**Ce qui manque encore**

Le système suit une caméra à 10 images par seconde, mais chaque réponse prend environ 125 ms, au-dessus des 100 ms visées. Et nous avons testé sur un ordinateur portable, pas sur les petites cartes de 5 à 15 W qu'un drone peut embarquer. C'est la prochaine étape.

---

## 中文

一架以每秒 10 米飞行的无人机，只要思考十分之一秒，就已经飞出了一米。🚁

这就是我与 Harshil Jain、Ching-En Kung 在台大**并行编程**（Parallel Programming）课程中所写论文的出发点。这门课的项目像一场小型学术会议：在 OpenReview 上提交论文，审稿人提出意见，我们作出回应，最后提交终稿。

**问题**

要降落在平台上或抓取物体，无人机需要的不只是物体周围的一个方框，还需要知道物体在三维空间中的位置、朝向和大小。最新的 AI 模型可以做到这一点，但它们非常庞大。我们选择了其中的 F2G-Pose，想看看并行编程能让它在笔记本电脑的 GPU 上快多少。

**追踪瓶颈**

我们的方法一句话就能说清：测量，改进最慢的部分，再测量。每一次，瓶颈都会转移到别处。

我们编译了最大的网络，去掉了 CPU 与 GPU 之间不必要的等待，把一张图像中的所有物体放在一起处理，并让 CPU 在 GPU 处理当前图像时准备下一张。结果是**速度达到原来的 2.7 倍**。随后的测量显示，这些技术已经发挥到极限：GPU 确实一直在忙于计算。剩下的办法是调整数值精度，这让我们达到了**原始速度的 7.3 倍**，而在包含 186 个物体的测试集上准确度保持不变。

这一提升有一部分来自更轻量的数值格式。与已经使用低精度运行的原始模型相比，我们的速度是它的 4.1 倍。

**我学到了什么**

顺序很重要。在主网络编译之前，把物体放在一起处理毫无收益。同一个想法，用得太早就没有用。

而且，看似合理的原因不一定是真正的原因。有一次准确度大幅下降，我们归咎于低精度，真正的原因却是某个运算的导出方式。

**还缺少什么**

系统能跟上每秒 10 张图像的摄像头，但每次给出结果约需 125 毫秒，仍高于我们 100 毫秒的目标。而且我们是在笔记本电脑上测试的，而不是在无人机能搭载的 5 到 15 瓦小型计算板上。这就是下一步。

---

`#ParallelProgramming` `#GPU` `#Drones` `#ComputerVision` `#Research` `#NTU`
