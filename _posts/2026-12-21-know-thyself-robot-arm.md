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

*Our final presentation · Notre présentation finale · 我们的期末报告*

## English

Close your eyes and touch your nose. You don't think about it: your brain keeps a model of your own body and updates it all the time. 🤖

Most robots don't have that. An engineer measures them, writes their dimensions into the code, and the robot trusts those numbers forever. If a part bends or gets replaced, it keeps believing in a body it no longer has.

For our final project in the NTU Robotics course, with Vincent, Victor, Iain, Harshil and Oliver, we wanted to see if a robot could do what we do without thinking: **find out what its own body looks like, alone, just by moving and watching itself.**

**A LEGO arm that knows nothing**

We chose a LEGO Mindstorms arm on purpose. It can be rebuilt in minutes, so its body really changes. And it is imprecise: between a motor and the link it drives there can be 17 to 19 degrees of play. The motor thinks the arm is in one place, the arm is somewhere else.

At the start we tell it nothing. Not how many joints it has, not their order, not how long its links are. A camera above the table and one small marker on each link: that's all it has to discover itself.

So it moves a little, watches which marker reacts, turns each joint as far as it can, and from the circles its markers draw, works out where its joints are and how long it is. No neural network, no training data: some geometry and least squares. About six minutes, and it has a model of itself.

**What surprised me**

The moment I liked best was not when the arm reached a target. It was when we put a box in its way. The arm imagines itself a bit fatter than it is, looks for a path where no part of it touches the box, and goes round it. And when there is no safe path, **it refuses**. A robot that knows its limits is, to me, more impressive than a robot that just obeys.

Then the same code, unchanged, learned an arm with three joints instead of two. That is when I really understood the point of self-modelling: we didn't have to tell it anything new.

**LEGO is not kind**

Not everything went well. The cables were too short, the links hid their own markers from the camera, the arm dragged on the table until we bought wheels, and with three joints it started to bend under its own weight. Most of our time went into making the system live with these flaws rather than removing them. In the end, the arm placed objects within about 1 cm of the target.

**What I keep from it**

A robot that knows its own body can notice when that body changes, and adapt without anyone coming to fix it. In a reactor, under rubble or on the Moon, nobody can come. Ours is small and made of LEGO, but the idea is the same.

And personally, it is the project where I felt the most clearly what I love: taking a simple question, almost a childish one, and turning it into something that moves on a table. 🚀

*Python · OpenCV · NumPy · ev3dev · A\**

---

## Français

Fermez les yeux et touchez-vous le nez. Vous n'y pensez même pas : votre cerveau garde un modèle de votre corps et le met à jour en permanence. 🤖

La plupart des robots n'ont pas ça. Un ingénieur les mesure, écrit leurs dimensions dans le code, et le robot fait confiance à ces chiffres pour toujours. Si une pièce se tord ou est remplacée, il continue de croire en un corps qu'il n'a plus.

Pour notre projet final du cours de robotique de la NTU, avec Vincent, Victor, Iain, Harshil et Oliver, on a voulu voir si un robot pouvait faire ce qu'on fait sans y penser : **découvrir à quoi ressemble son propre corps, seul, simplement en bougeant et en se regardant.**

**Un bras LEGO qui ne sait rien**

On a choisi un bras LEGO Mindstorms exprès. Il se reconstruit en quelques minutes, donc son corps change vraiment. Et il est imprécis : entre un moteur et le segment qu'il entraîne, il peut y avoir 17 à 19 degrés de jeu. Le moteur croit que le bras est à un endroit, le bras est ailleurs.

Au départ, on ne lui dit rien. Ni combien d'articulations il a, ni dans quel ordre, ni la longueur de ses segments. Une caméra au-dessus de la table et un petit marqueur sur chaque segment : c'est tout ce qu'il a pour se découvrir.

Alors il bouge un peu, regarde quel marqueur réagit, tourne chaque articulation aussi loin qu'il peut, et à partir des cercles que tracent ses marqueurs, il déduit où sont ses articulations et quelle taille il fait. Pas de réseau de neurones, pas de données d'entraînement : de la géométrie et des moindres carrés. Environ six minutes, et il a un modèle de lui-même.

**Ce qui m'a surpris**

Le moment que j'ai préféré, ce n'est pas quand le bras atteint une cible. C'est quand on a posé une boîte sur son chemin. Le bras s'imagine un peu plus gros qu'il ne l'est, cherche un chemin où aucune partie de lui ne touche la boîte, et la contourne. Et quand il n'existe aucun chemin sûr, **il refuse**. Un robot qui connaît ses limites, je trouve ça plus impressionnant qu'un robot qui obéit.

Ensuite, le même code, sans rien changer, a appris un bras à trois articulations au lieu de deux. C'est là que j'ai vraiment compris l'intérêt de l'auto-modélisation : on n'a rien eu à lui réexpliquer.

**Le LEGO ne fait pas de cadeaux**

Tout ne s'est pas bien passé. Les câbles étaient trop courts, les segments cachaient leurs propres marqueurs à la caméra, le bras frottait sur la table jusqu'à ce qu'on achète des roues, et avec trois articulations il commençait à plier sous son propre poids. L'essentiel de notre temps a servi à faire vivre le système avec ces défauts plutôt qu'à les supprimer. Au final, le bras posait les objets à environ 1 cm de la cible.

**Ce que j'en retiens**

Un robot qui connaît son corps peut remarquer quand ce corps change, et s'adapter sans que personne ne vienne le réparer. Dans un réacteur, sous des décombres ou sur la Lune, personne ne peut venir. Le nôtre est petit et en LEGO, mais l'idée est la même.

Et personnellement, c'est le projet où j'ai ressenti le plus clairement ce que j'aime : prendre une question simple, presque enfantine, et en faire quelque chose qui bouge sur une table. 🚀

*Python · OpenCV · NumPy · ev3dev · A\**

---

## 中文

闭上眼睛，摸一下你的鼻子。你根本不用想：你的大脑一直保存着一个关于自己身体的模型，并不断更新它。🤖

大多数机器人没有这种能力。工程师测量它们，把尺寸写进代码，机器人便永远相信这些数字。一旦某个零件弯曲或被更换，它仍会相信一个已经不存在的身体。

在台大机器人学课程的期末项目中，我和 Vincent、Victor、Iain、Harshil、Oliver 想看看，机器人能否做到我们不假思索就能做到的事：**仅靠运动和观察自己，独自弄清楚自己的身体是什么样子。**

**一只一无所知的 LEGO 机械臂**

我们特意选择了 LEGO Mindstorms 机械臂。它几分钟就能重新搭建，所以它的身体是真的会改变的。而且它并不精确：电机和它驱动的连杆之间可能有 17 到 19 度的间隙。电机以为手臂在某个位置，手臂其实在别处。

一开始，我们什么都不告诉它。不告诉它有几个关节、顺序如何、连杆多长。桌子上方一台摄像头，每个连杆上一个小标记：这就是它认识自己的全部工具。

于是它轻轻移动，观察哪个标记有反应，把每个关节转到极限，再根据标记画出的圆，推算出关节在哪里、自己有多长。没有神经网络，没有训练数据：只有几何和最小二乘法。大约六分钟，它就有了一个关于自己的模型。

**让我惊喜的时刻**

我最喜欢的时刻，不是机械臂到达目标的那一刻，而是我们在它面前放了一个盒子的时候。机械臂把自己想象得比实际更“胖”一点，寻找一条身体任何部分都不会碰到盒子的路径，然后绕过去。而当找不到安全路径时，**它会拒绝**。在我看来，一个知道自己极限的机器人，比一个只会服从的机器人更令人佩服。

后来，同一套代码，一行都没改，就学会了一只有三个关节而不是两个关节的机械臂。那一刻我才真正明白自我建模的意义：我们不需要再告诉它任何新东西。

**LEGO 可不留情面**

并不是一切都顺利。线缆太短，连杆挡住了自己的标记，机械臂在桌上拖行，直到我们买了轮子；到了三个关节时，它开始被自身的重量压弯。我们大部分时间都花在让系统与这些缺陷共存，而不是消除它们。最终，机械臂能把物体放到距离目标约 1 厘米的位置。

**我的收获**

一个了解自己身体的机器人，能在身体改变时察觉到，并在无人维修的情况下自行适应。在核反应堆里、在废墟下、在月球上，没有人能赶来。我们的机器人很小，而且是用 LEGO 搭的，但理念是一样的。

对我个人来说，这是让我最清楚感受到自己热爱什么的项目：把一个简单、几乎有点孩子气的问题，变成桌子上真正会动的东西。🚀

*Python · OpenCV · NumPy · ev3dev · A\**

---

`#Robotics` `#SelfModelling` `#ComputerVision` `#LEGO` `#NTU`
