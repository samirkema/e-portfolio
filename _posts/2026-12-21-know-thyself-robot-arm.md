---
layout: post
title: "Know Thyself: a LEGO arm that learns its own body"
category: projet
---

<video width="640" controls playsinline preload="metadata" style="width:100%;max-width:640px;border-radius:12px;">
  <source src="{{ '/assets/video/know-thyself-arm.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support video playback.
</video>

*The arm learning its own body, then reaching targets and going round a box. Sped up.*  
*Le bras apprend son propre corps, puis atteint des cibles et contourne une boîte. Vidéo accélérée.*  
*机械臂先学习自己的身体，然后到达目标并绕过一个盒子。视频已加速。*

{% assign kt_titles = "Know Thyself|Self-modelling robots|Close your eyes and touch your nose|Twenty years of robot self-modelling|Why it is useful, and why we chose it|What we set out to do|The motors don't know where the arm is|One camera, one marker per link|How it learns its body|The maths behind the fit|How it uses that body|How it avoids obstacles|The maths behind motion planning|Distance to target, before and after correction|Live demonstration|Problems we ran into|Techniques and software we used|What self-modelling robots could bring to society|Thank you" | split: "|" %}

<div class="kt-deck" markdown="0">
  <div class="kt-track" tabindex="0" aria-label="Know Thyself, final presentation slides">
    {% for t in kt_titles %}{% assign n = forloop.index | prepend: '0' | slice: -2, 2 %}<figure class="kt-slide"><img src="{{ '/assets/img/know-thyself/slide-' | append: n | append: '.jpg' | relative_url }}" alt="Slide {{ forloop.index }}: {{ t }}" loading="lazy" width="1400" height="787"></figure>{% endfor %}
  </div>
  <div class="kt-controls">
    <button type="button" class="kt-prev" aria-label="Previous slide">←</button>
    <span class="kt-count" aria-live="polite">1 / {{ kt_titles.size }}</span>
    <button type="button" class="kt-next" aria-label="Next slide">→</button>
  </div>
</div>

<style>
.kt-deck { margin: 1.5rem 0 0.5rem; }
.kt-track { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scroll-behavior: smooth; border-radius: 10px; border: 1px solid var(--rule, #dcdcdc); scrollbar-width: none; }
.kt-track::-webkit-scrollbar { display: none; }
.kt-slide { flex: 0 0 100%; margin: 0; scroll-snap-align: center; }
.kt-slide img { display: block; width: 100%; height: auto; margin: 0 !important; border-radius: 0 !important; }
.kt-controls { display: flex; align-items: center; justify-content: center; gap: 1rem; margin-top: 0.7rem; }
.kt-controls button { width: 38px; height: 38px; border-radius: 50%; border: 1px solid var(--rule, #dcdcdc); background: var(--bg, #fff); color: var(--ink, #121212); font-size: 1rem; cursor: pointer; }
.kt-controls button:disabled { opacity: .3; cursor: default; }
.kt-count { font-size: .78rem; font-weight: 700; color: var(--ink-3, #8a8a8a); font-variant-numeric: tabular-nums; min-width: 3.5rem; text-align: center; }
</style>

<script>
(function () {
  var deck = document.querySelector('.kt-deck');
  if (!deck) return;
  var track = deck.querySelector('.kt-track');
  var count = deck.querySelector('.kt-count');
  var prev = deck.querySelector('.kt-prev');
  var next = deck.querySelector('.kt-next');
  var total = track.children.length;
  function index() { return Math.round(track.scrollLeft / track.clientWidth); }
  function update() {
    var i = index();
    cur = i;
    count.textContent = (i + 1) + ' / ' + total;
    prev.disabled = i === 0;
    next.disabled = i === total - 1;
  }
  var cur = 0;
  function go(i) {
    cur = Math.max(0, Math.min(total - 1, i));
    track.scrollTo({ left: cur * track.clientWidth });
    count.textContent = (cur + 1) + ' / ' + total;
    prev.disabled = cur === 0;
    next.disabled = cur === total - 1;
  }
  prev.addEventListener('click', function () { go(cur - 1); });
  next.addEventListener('click', function () { go(cur + 1); });
  track.addEventListener('keydown', function (e) {
    if (e.key === 'ArrowRight') { e.preventDefault(); go(cur + 1); }
    if (e.key === 'ArrowLeft') { e.preventDefault(); go(cur - 1); }
  });
  var t;
  track.addEventListener('scroll', function () { clearTimeout(t); t = setTimeout(update, 60); }, { passive: true });
  update();
})();
</script>

*Our final presentation, slide by slide: the research behind self-modelling robots, how our arm learns its body, the maths behind the fit and the motion planning, our results and what we ran into.*  
*Notre présentation finale, slide par slide : la recherche sur les robots qui se modélisent eux-mêmes, comment notre bras apprend son corps, les maths derrière l'ajustement et la planification de mouvement, nos résultats et les difficultés rencontrées.*  
*我们的期末报告，逐页呈现：机器人自我建模的相关研究、我们的机械臂如何学习自己的身体、拟合与运动规划背后的数学、我们的结果以及遇到的困难。*

## English

*NTU Robotics, Fall 2026 final project, with Vincent, Victor, Iain, Harshil and Oliver.*

Most robots are told exactly what they look like: link lengths, joint positions, motor gearing, all measured by hand and written into the code. If a part bends, slips or gets replaced, the robot keeps trusting a body it no longer has.

For our final project we asked a simple question: **can a robot work out its own body by itself, just by moving and watching?**

### What we built

A LEGO Mindstorms EV3 arm, a webcam above the table, and one small ArUco marker on each link. All the computing runs on a laptop that talks to the EV3 brick.

The arm starts knowing nothing about its shape. It does not even know which motor moves which link.

1. **It wiggles.** It moves each motor a little and watches which marker moves. That tells it how its motors and links are connected.
2. **It explores.** It moves each joint through its range. Each marker traces a circle around its joint.
3. **It fits.** Linear least squares finds the centre of each circle, which is the joint, and the length of each link. A second fit links motor angles to the real joint angles, play included. It needs no training data and no starting guess, only a few poses and some geometry.
4. **It uses its body.** With this self-model, the arm computes the joint angles that reach a target. The camera then corrects the small errors left over.

### Avoiding obstacles

When a box is put on the table, the camera finds it from two markers. The arm then imagines itself fatter than it really is: each link becomes a tube with a safety margin. An **A\*** search over joint angles keeps only the poses where no tube touches the box and finds a short path around it. While the arm moves, the camera keeps watching. If a link gets too close, the arm plans again, and if no safe path exists, it **refuses** instead of crashing.

### Results

- With two joints, the arm reached its targets within 0.1 to 1.5 cm.
- The same code, unchanged, learned and controlled a three-joint arm. Most targets were within about 1.5 cm, and the arm correctly refused one target it could not reach safely.
- Learning the whole body takes about six minutes, starting from nothing.

### What was hard

LEGO is cheap and easy to change, but far from perfect:

- The motors have 17 to 19 degrees of play between the motor and the link.
- The cables were too short.
- The links sometimes hid their own markers from the camera.
- The arm dragged on the table until we added wheels.
- With three joints, the weight started to bend the structure.

Most of our work went into making the system cope with these imperfections, not into avoiding them.

### What I take away

A robot that models itself can notice when it changes, after damage, wear or a new part, and adapt without a human recalibrating it. That matters for robots working far away, on other planets for example, and for prostheses or machines that wear over time. Our version is small and made of LEGO, but the idea behind it is the same: **a robot that knows its own body is a robot that can keep working when that body changes.**

*Tools: Python, OpenCV (ArUco), NumPy, ev3dev, A\* path planning, least-squares fitting.*

---

## Français

*Projet final du cours de robotique de la NTU, automne 2026, avec Vincent, Victor, Iain, Harshil et Oliver.*

La plupart des robots savent exactement à quoi ils ressemblent parce qu'on le leur dit : longueur des segments, position des articulations, démultiplication des moteurs, tout est mesuré à la main et écrit dans le code. Si une pièce se tord, glisse ou est remplacée, le robot continue de se fier à un corps qu'il n'a plus.

Pour notre projet final, nous avons posé une question simple : **un robot peut-il découvrir son propre corps tout seul, simplement en bougeant et en se regardant ?**

### Ce que nous avons construit

Un bras LEGO Mindstorms EV3, une webcam au-dessus de la table et un petit marqueur ArUco sur chaque segment. Tous les calculs tournent sur un ordinateur portable qui pilote la brique EV3.

Au départ, le bras ne sait rien de sa forme. Il ne sait même pas quel moteur fait bouger quel segment.

1. **Il gigote.** Il fait bouger chaque moteur un peu et regarde quel marqueur bouge. Il en déduit comment ses moteurs et ses segments sont reliés.
2. **Il explore.** Il fait parcourir à chaque articulation toute son amplitude. Chaque marqueur trace alors un cercle autour de son articulation.
3. **Il ajuste.** Des moindres carrés linéaires trouvent le centre de chaque cercle, c'est-à-dire l'articulation, et la longueur de chaque segment. Un second ajustement relie les angles des moteurs aux vrais angles des articulations, jeu compris. Aucune donnée d'entraînement ni estimation de départ : quelques poses et un peu de géométrie suffisent.
4. **Il se sert de son corps.** Avec ce modèle de lui-même, le bras calcule les angles qui lui permettent d'atteindre une cible. La caméra corrige ensuite les petites erreurs qui restent.

### Éviter les obstacles

Quand on pose une boîte sur la table, la caméra la repère grâce à deux marqueurs. Le bras s'imagine alors plus gros qu'il ne l'est : chaque segment devient un tube avec une marge de sécurité. Une recherche **A\*** sur les angles des articulations ne garde que les poses où aucun tube ne touche la boîte, et trouve un chemin court pour la contourner. Pendant le mouvement, la caméra continue de surveiller. Si un segment s'approche trop, le bras replanifie, et s'il n'existe aucun chemin sûr, il **refuse** au lieu de percuter.

### Résultats

- Avec deux articulations, le bras a atteint ses cibles à 0,1 à 1,5 cm près.
- Le même code, sans aucune modification, a appris et piloté un bras à trois articulations. La plupart des cibles ont été atteintes à environ 1,5 cm près, et le bras a refusé à juste titre une cible qu'il ne pouvait pas atteindre en sécurité.
- Apprendre tout son corps, en partant de rien, prend environ six minutes.

### Ce qui a été difficile

Le LEGO ne coûte pas cher et se modifie facilement, mais il est loin d'être parfait :

- Les moteurs ont 17 à 19 degrés de jeu entre le moteur et le segment.
- Les câbles étaient trop courts.
- Les segments cachaient parfois leurs propres marqueurs à la caméra.
- Le bras frottait sur la table jusqu'à ce qu'on ajoute des roues.
- Avec trois articulations, le poids commençait à faire plier la structure.

L'essentiel de notre travail a consisté à faire en sorte que le système s'accommode de ces imperfections, pas à les éviter.

### Ce que j'en retiens

Un robot qui se modélise lui-même peut remarquer qu'il a changé, après un choc, de l'usure ou une nouvelle pièce, et s'adapter sans qu'un humain doive le recalibrer. C'est essentiel pour les robots qui travaillent loin de nous, sur d'autres planètes par exemple, mais aussi pour les prothèses ou les machines qui s'usent avec le temps. Notre version est petite et en LEGO, mais l'idée est la même : **un robot qui connaît son propre corps est un robot qui peut continuer à fonctionner quand ce corps change.**

*Outils : Python, OpenCV (ArUco), NumPy, ev3dev, planification de chemin A\*, ajustement par moindres carrés.*

---

## 中文

*台大（NTU）机器人学课程 2026 年秋季期末项目，与 Vincent、Victor、Iain、Harshil 和 Oliver 共同完成。*

大多数机器人的外形都是被“告知”的：连杆长度、关节位置、电机齿轮比，全部由人工测量后写进代码。一旦某个零件弯曲、打滑或被更换，机器人仍会继续相信一个已经不存在的身体。

在期末项目中，我们提出了一个简单的问题：**机器人能否仅靠运动和观察，自己弄清楚自己的身体？**

### 我们做了什么

一只 LEGO Mindstorms EV3 机械臂、一台架在桌子上方的网络摄像头，以及每个连杆上一个小小的 ArUco 标记。所有计算都在一台笔记本电脑上运行，由它控制 EV3 主机。

一开始，机械臂对自己的形状一无所知，甚至不知道哪个电机驱动哪个连杆。

1. **它先晃动。** 每个电机轻轻转动一下，观察是哪个标记在动，由此得知电机与连杆之间的对应关系。
2. **它去探索。** 让每个关节转过整个活动范围，每个标记都会绕着自己的关节画出一个圆。
3. **它做拟合。** 用线性最小二乘法求出每个圆的圆心（也就是关节）以及每个连杆的长度。第二次拟合把电机角度与真实关节角度对应起来，连间隙也考虑在内。它不需要训练数据，也不需要初始猜测，只需要几个姿态和一些几何知识。
4. **它运用自己的身体。** 有了这个自我模型，机械臂就能计算出到达目标所需的关节角度，再由摄像头修正剩下的小误差。

### 避开障碍物

当桌上放了一个盒子，摄像头会通过两个标记找到它。接着，机械臂会把自己想象得比实际更“胖”：每个连杆都变成一根带安全余量的管子。在关节角度空间中进行 **A\*** 搜索，只保留没有任何管子碰到盒子的姿态，并找出一条绕过它的短路径。运动过程中，摄像头持续监控。如果某个连杆靠得太近，机械臂会重新规划；如果找不到安全路径，它会**拒绝执行**，而不是撞上去。

### 结果

- 两个关节时，机械臂到达目标的误差在 0.1 到 1.5 厘米之间。
- 同一套代码，不做任何修改，就学会并控制了一只三关节机械臂。大多数目标的误差约在 1.5 厘米以内，而且机械臂正确地拒绝了一个无法安全到达的目标。
- 从零开始学习整个身体，大约需要六分钟。

### 遇到的困难

LEGO 便宜、易于修改，但远非完美：

- 电机与连杆之间有 17 到 19 度的间隙。
- 线缆太短。
- 连杆有时会挡住自己的标记，让摄像头看不到。
- 在加装轮子之前，机械臂会在桌面上拖动。
- 到了三个关节时，重量开始让结构弯曲。

我们大部分的工作，都是让系统去适应这些不完美，而不是回避它们。

### 我的收获

能够自我建模的机器人，可以在受损、磨损或更换零件后察觉自己的变化，并在无需人工重新校准的情况下自行适应。这对于在远方工作的机器人（例如在其他星球上）、对于假肢或会随时间磨损的机器都非常重要。我们的版本很小，而且是用 LEGO 搭的，但背后的理念是一样的：**一个了解自己身体的机器人，就是一个在身体改变后仍能继续工作的机器人。**

*工具：Python、OpenCV（ArUco）、NumPy、ev3dev、A\* 路径规划、最小二乘拟合。*

---

`#Robotics` `#SelfModelling` `#ComputerVision` `#LEGO` `#EV3` `#OpenCV` `#NTU`
