---
title: 微积分：定积分的概念、性质与变上限积分
description: 系统整理定积分定义、可积条件与原函数关系、基本性质与换元法、Cauchy-Schwarz 与 Kantorovich 不等式、积分中值定理、含参定积分极限及变上限积分求导与 Newton-Leibniz 公式。
tags: [微积分, 课程笔记]
pubDatetime: 2026-12-14T09:12:00+08:00
draft: false
featured: false
---

> 本篇整理自 Goodnotes《微积分》原第 100–106 页，对应日期导出 `微积分12.14.pdf` 第 1–7 页；配套手稿 `note_cacu_15.pdf` 共 7 页，按原页序排列。

## **1. 定积分的定义与可积性（原第 100–101 页）**

### **1.1 定积分定义与几何意义**

设函数 $f(x)$ 在闭区间 $[a, b]$ 上有定义。在 $[a, b]$ 中任意插入 $n - 1$ 个分点

$$
a = x_0 < x_1 < x_2 < \cdots < x_n = b,
$$

将 $[a, b]$ 分成 $n$ 个小区间 $[x_{i-1}, x_i]$，长度记为 $\Delta x_i = x_i - x_{i-1}$，并记分割细度 $\lambda = \max_{1 \leq i \leq n}\{\Delta x_i\}$。在每个小区间上任取一点 $\xi_i \in [x_{i-1}, x_i]$，作黎曼和

$$
\sum_{i=1}^{n} f(\xi_i)\Delta x_i = f(\xi_1)\Delta x_1 + \cdots + f(\xi_n)\Delta x_n.
$$

若当 $\lambda \to 0$ 时，上述和式的极限存在，且**与区间的分割方式及点 $\xi_i$ 的取法均无关**，则称 $f(x)$ 在 $[a, b]$ 上可积，记其极限为

$$
I = \int_a^b f(x)\,dx = \lim_{\lambda \to 0} \sum_{i=1}^{n} f(\xi_i)\Delta x_i.
$$

定积分构造的四个步骤：**① 分割、② 近似、③ 求和、④ 取极限**。

**常用等分极限公式：** 若 $f(x)$ 在 $[0, 1]$ 上可积，则

$$
\lim_{n \to \infty} \sum_{i=1}^{n} f\!\left(\frac{i}{n}\right)\frac{1}{n} = \int_0^1 f(x)\,dx.
$$

**几何意义示例（圆的面积，$a > 0$）：**

$$
\int_0^a \sqrt{a^2 - x^2}\,dx = \frac{\pi}{4}a^2, \qquad
\int_{-a}^a \sqrt{a^2 - x^2}\,dx = \frac{\pi}{2}a^2.
$$

（对应原第 100 页第一象限四分之一圆与上半圆示意图。）

---

### **1.2 不可积示例与可积的必要条件**

**例（Dirichlet 函数在 $[0, 1]$ 上不可积）：** 设

$$
D(x) = \begin{cases}
1, & x \in \mathbb{Q}, \\
0, & x \notin \mathbb{Q}.
\end{cases}
$$

将 $[0, 1]$ 等分为 $n$ 份（$x_i = \frac{i}{n}$），则黎曼和随 $\xi_i$ 的选取不同而取不同值：

$$
\lim_{n \to \infty} \sum_{i=1}^{n} D(\xi_i)\Delta x_i = \begin{cases}
1, & \text{所有 } \xi_i \in \mathbb{Q}, \\
0, & \text{所有 } \xi_i \notin \mathbb{Q}.
\end{cases}
$$

极限与 $\xi_i$ 的取法有关，故 $D(x)$ 在 $[0, 1]$ 上不可积。

**定理（可积的必要条件）：** 若 $f(x)$ 在 $[a, b]$ 上可积，则 $f(x)$ 在 $[a, b]$ 上**必有界**。（逆否命题：若 $f(x)$ 在 $[a, b]$ 上无界，则必不可积；但有界不一定可积，如 $D(x)$。）

**证明（反证法）：** 假设 $f(x)$ 在 $[a, b]$ 上无界。对任一分割 $T$，至少存在某个子区间 $[x_{k-1}, x_k]$ 使 $f(x)$ 在其上无界。先在其余 $i \neq k$ 的各子区间上任意固定选点 $\xi_i \in [x_{i-1}, x_i]$，并记

$$
G \triangleq \left|\sum_{i \neq k} f(\xi_i)\Delta x_i\right|.
$$

对任意 $M > 0$，由于 $f(x)$ 在 $[x_{k-1}, x_k]$ 上无界，必存在 $\xi_k \in [x_{k-1}, x_k]$ 使得 $|f(\xi_k)| > \frac{M + G}{\Delta x_k}$，此时

$$
\left|\sum_{i=1}^{n} f(\xi_i)\Delta x_i\right|
\geq |f(\xi_k)|\Delta x_k - \left|\sum_{i \neq k} f(\xi_i)\Delta x_i\right|
> (M + G) - G = M.
$$

可见对任意细度 $\lambda$ 的分割，黎曼和均可任意大，故当 $\lambda \to 0$ 时黎曼和极限不存在，与可积矛盾。

---

### **1.3 原函数存在性与可积性的关系（原第 101 页）**

原函数存在与定积分可积**互不蕴含**：

1. **有原函数但不一定可积：** 考虑

   $$
   F(x) = \begin{cases}
   x^2\sin\dfrac{1}{x^2}, & x \neq 0, \\[0.5em]
   0, & x = 0,
   \end{cases}
   \qquad
   f(x) = F'(x) = \begin{cases}
   2x\sin\dfrac{1}{x^2} - \dfrac{2}{x}\cos\dfrac{1}{x^2}, & x \neq 0, \\[0.5em]
   0, & x = 0.
   \end{cases}
   $$

   易验 $F(x)$ 在 $x = 0$ 连续且 $F'(0) = \lim_{x \to 0} x\sin\frac{1}{x^2} = 0$，故对一切 $x \in [-1, 1]$ 均有 $F'(x) = f(x)$，$f(x)$ 存在原函数；但 $x = 0$ 为 $f(x)$ 的第二类间断点，且 $f(x)$ 在 $[-1, 1]$ 上振荡无界，因此 $f(x)$ 在 $[-1, 1]$ 上**不可积**。

2. **可积但不一定有原函数：** 考虑符号函数

   $$
   f(x) = \begin{cases}
   1, & x > 0, \\
   0, & x = 0, \\
   -1, & x < 0.
   \end{cases}
   $$

   $f(x)$ 在 $[-1, 1]$ 上有界且仅有有限个（1 个）第一类跳跃间断点，因而**可积**；但含第一类间断点的函数由 Darboux 定理推论知**必无原函数**。

**核心对比与可积充分条件：**
- **有原函数：** 连续，或仅含第二类间断点（可能存在原函数）；
- **可积的必要条件：** 在 $[a, b]$ 上有界（有界不一定可积，如 $D(x)$）；
- **可积的三大充分条件（三大可积函数类）：**
  1. 在闭区间 $[a, b]$ 上连续；
  2. 在闭区间 $[a, b]$ 上有界且只有有限个间断点；
  3. 在闭区间 $[a, b]$ 上单调。

---

## **2. 定积分的基本性质与换元法（原第 101–103 页）**

### **2.1 基本性质（性质 1–5、性质 7–8）**

以下假定所涉及函数均在相应区间上可积，且涉及不等式比较时默认 $a < b$：

- **性质 1（区间长度）：** $\displaystyle \int_a^b 1\,dx = \int_a^b dx = b - a$。
- **性质 2（线性性）：** $\displaystyle \int_a^b [\alpha f(x) + \beta g(x)]\,dx = \alpha\int_a^b f(x)\,dx + \beta\int_a^b g(x)\,dx$。
- **性质 3（区间可加性）：** 对任意 $c$（不论 $c$ 是否在 $a, b$ 之间，只要所涉积分均存在），有

  $$
  \int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx.
  $$

- **性质 4（保号性）：** 若在 $[a, b]$ 上 $f(x) \geq 0$，则 $\int_a^b f(x)\,dx \geq 0$；进一步，若 $f(x)$ 在 $[a, b]$ 上**连续**且 $f(x) \not\equiv 0$，则 $\int_a^b f(x)\,dx > 0$。
- **性质 5（比较性）：** 若在 $[a, b]$ 上 $f(x) \geq g(x)$，则 $\int_a^b f(x)\,dx \geq \int_a^b g(x)\,dx$；进一步，若 $f(x), g(x)$ 在 $[a, b]$ 上**连续**且 $f(x) \not\equiv g(x)$，则 $\int_a^b f(x)\,dx > \int_a^b g(x)\,dx$。
- **性质 7（绝对值不等式）：** $\displaystyle \left|\int_a^b f(x)\,dx\right| \leq \int_a^b |f(x)|\,dx$（由 $-|f(x)| \leq f(x) \leq |f(x)|$ 及性质 5 即得）。
- **性质 8（估值定理）：** 若 $f(x)$ 在 $[a, b]$ 上连续，$m, M$ 分别为 $f(x)$ 在 $[a, b]$ 上的最小值与最大值，则

  $$
  m(b - a) \leq \int_a^b f(x)\,dx \leq M(b - a).
  $$

---

### **2.2 定积分换元法（原第 102 页）**

若 $f(x)$ 在 $[a, b]$ 上连续，作变换 $x = \varphi(t)$，满足：
1. $\varphi(\alpha) = a,\ \varphi(\beta) = b$；
2. 当 $t$ 介于 $\alpha$ 与 $\beta$ 之间时，$\varphi(t) \in [a, b]$，且 $\varphi'(t)$ 连续（实际使用时常在 $[\alpha, \beta]$ 或 $[\beta, \alpha]$ 上单调）；

则有**定积分换元公式**：

$$
\int_a^b f(x)\,dx = \int_\alpha^\beta f\big(\varphi(t)\big)\varphi'(t)\,dt.
$$

**要点：**
1. 对应下限 $a$ 的 $\alpha$ 为新下限，对应上限 $b$ 的 $\beta$ 为新上限（**换元必换限，不用回代**）；
2. 新上下限 $\alpha, \beta$ 的大小顺序无所谓。

**例（保号性与换元法结合）：** 证明 $\displaystyle \int_0^{2\pi} \frac{\sin x}{x}\,dx > 0$。

**证明：** 拆分积分并对后半段作平移代换 $x = t + \pi$（再记回 $x$）：

$$
\begin{aligned}
\int_0^{2\pi} \frac{\sin x}{x}\,dx
&= \int_0^\pi \frac{\sin x}{x}\,dx + \int_\pi^{2\pi} \frac{\sin x}{x}\,dx \\
&= \int_0^\pi \frac{\sin x}{x}\,dx + \int_0^\pi \frac{\sin(x + \pi)}{x + \pi}\,dx \\
&= \int_0^\pi \sin x\left(\frac{1}{x} - \frac{1}{x + \pi}\right)\,dx > 0,
\end{aligned}
$$

因为被积函数在 $(0, \pi)$ 上恒正且在 $[0, \pi]$ 上可连续延拓（$x = 0$ 处极限为 $1$），由严格保号性即得积分大于 $0$。

---

### **2.3 Cauchy-Schwarz 不等式与 Kantorovich 不等式（原第 102–103 页）**

**柯西-施瓦茨（Cauchy-Schwarz）不等式：** 若 $f(x), g(x)$ 在 $[a, b]$（$a < b$）上连续，则

$$
\left(\int_a^b f(x)g(x)\,dx\right)^2 \leq \left(\int_a^b f^2(x)\,dx\right)\left(\int_a^b g^2(x)\,dx\right).
$$

**证明：** 对任意 $t \in \mathbb{R}$，有

$$
\int_a^b [tf(x) + g(x)]^2\,dx = t^2\int_a^b f^2(x)\,dx + 2t\int_a^b f(x)g(x)\,dx + \int_a^b g^2(x)\,dx \geq 0.
$$

若 $\int_a^b f^2(x)\,dx = 0$，则 $f(x) \equiv 0$，结论平凡成立；若 $\int_a^b f^2(x)\,dx > 0$，则该关于 $t$ 的二次多项式恒非负，其判别式非正：

$$
\Delta = 4\left(\int_a^b f(x)g(x)\,dx\right)^2 - 4\left(\int_a^b f^2(x)\,dx\right)\left(\int_a^b g^2(x)\,dx\right) \leq 0,
$$

整理即得证。

---

**反向柯西-施瓦茨不等式（Kantorovich 不等式，原第 103 页）：** 设 $f(x)$ 在 $[0, 1]$ 上连续，且满足 $0 < m \leq f(x) \leq M$，则

$$
1 \leq \left(\int_0^1 f(x)\,dx\right)\left(\int_0^1 \frac{dx}{f(x)}\right) \leq \frac{(M + m)^2}{4Mm}.
$$

**证明：**
- **下界（Cauchy-Schwarz）：**

  $$
  \left(\int_0^1 f(x)\,dx\right)\left(\int_0^1 \frac{dx}{f(x)}\right)
  \geq \left(\int_0^1 \sqrt{f(x)} \cdot \frac{1}{\sqrt{f(x)}}\,dx\right)^2 = 1.
  $$

- **上界（Kantorovich）：** 对 $\forall\, x \in [0, 1]$，有

  $$
  \frac{(f(x) - m)(M - f(x))}{f(x)} \geq 0
  \iff \frac{-f^2(x) + (M + m)f(x) - mM}{f(x)} \geq 0
  \iff f(x) + \frac{mM}{f(x)} \leq M + m.
  $$

  两边在 $[0, 1]$ 上积分并应用均值不等式（AM-GM）：

  $$
  M + m
  \geq \int_0^1 f(x)\,dx + mM\int_0^1 \frac{dx}{f(x)}
  \geq 2\sqrt{mM\left(\int_0^1 f(x)\,dx\right)\left(\int_0^1 \frac{dx}{f(x)}\right)},
  $$

  两边平方除以 $4Mm$ 即得

  $$
  \left(\int_0^1 f(x)\,dx\right)\left(\int_0^1 \frac{dx}{f(x)}\right) \leq \frac{(M + m)^2}{4Mm}.
  $$

---

### **2.4 积分中值定理及其推广（原第 102–103 页）**

**性质 9（积分中值定理及开区间加强版）：** 若 $f(x)$ 在闭区间 $[a, b]$（$a < b$）上连续，则至少存在一点 $\xi \in (a, b)$，使得

$$
\int_a^b f(x)\,dx = f(\xi)(b - a).
$$

**证明：** 由性质 8 知 $m(b - a) \leq \int_a^b f(x)\,dx \leq M(b - a)$。
1. 若 $f(x)$ 为常值函数，任取 $\xi \in (a, b)$ 结论均成立。
2. 若 $f(x)$ 不为常值函数，则 $m < M$，取最值点 $x_1, x_2 \in [a, b]$ 使 $f(x_1) = m,\ f(x_2) = M$。因 $M - f(x) \geq 0$、$f(x) - m \geq 0$ 连续且均不恒为零，由严格保号性得

   $$
   \int_a^b (M - f(x))\,dx > 0 \quad \text{且} \quad \int_a^b (f(x) - m)\,dx > 0
   \implies m < \frac{1}{b - a}\int_a^b f(x)\,dx < M.
   $$

   由连续函数介值定理，存在严格介于 $x_1, x_2$ 之间的点 $\xi \in (a, b)$，使得 $f(\xi) = \frac{1}{b - a}\int_a^b f(x)\,dx$，即 $\int_a^b f(x)\,dx = f(\xi)(b - a)$。

---

**例（原第 103 页）：** 设 $f(x)$ 在 $[0, 3]$ 上连续，在 $(0, 3)$ 内可导，$f(0) \neq f(2)$，且 $f(0) + f(2) = 2\int_2^3 f(x)\,dx$。证明：$\exists\, \xi \in (0, 3)$，使得 $f'(\xi) = 0$。

**证明：** 由已知得 $\frac{f(0) + f(2)}{2} = \int_2^3 f(x)\,dx$。
- 因 $f(0) \neq f(2)$，$\frac{f(0) + f(2)}{2}$ 严格介于 $f(0)$ 与 $f(2)$ 之间，由连续函数介值定理，$\exists\, x_1 \in (0, 2)$ 使 $f(x_1) = \frac{f(0) + f(2)}{2}$；
- 由加强版积分中值定理（开区间形式），$\exists\, x_2 \in (2, 3)$ 使 $\int_2^3 f(x)\,dx = f(x_2)\cdot(3 - 2) = f(x_2)$。

于是 $f(x_1) = f(x_2)$ 且 $0 < x_1 < 2 < x_2 < 3$，$[x_1, x_2] \subset (0, 3)$。在 $[x_1, x_2]$ 上应用 Rolle 定理，即存在 $\xi \in (x_1, x_2) \subset (0, 3)$ 使得 $f'(\xi) = 0$。

---

**性质 9 推广（第一积分中值定理）：** 若 $f(x)$ 与 $g(x)$ 在 $[a, b]$ 上连续，且 $g(x)$ 在 $[a, b]$ 上不变号（恒非负或恒非正），则在 $[a, b]$ 上至少存在一点 $\xi$，使得

$$
\int_a^b f(x)g(x)\,dx = f(\xi)\int_a^b g(x)\,dx.
$$

---

## **3. 含参定积分的极限例题（原第 104 页）**

### **例 1**

设 $f \in C[0, 1]$，证明：$\displaystyle \lim_{n \to \infty} \int_0^1 x^n f(x)\,dx = 0$。

**证明：** 因 $f \in C[0, 1]$，故 $f$ 在 $[0, 1]$ 上有界，记 $M = \max_{x \in [0, 1]} |f(x)|$。于是 $0 \leq x^n |f(x)| \leq M x^n$，进而

$$
0 \leq \left|\int_0^1 x^n f(x)\,dx\right|
\leq \int_0^1 x^n |f(x)|\,dx
\leq M\int_0^1 x^n\,dx
= \frac{M}{n + 1} \xrightarrow{n \to \infty} 0.
$$

由夹逼准则即得 $\lim_{n \to \infty} \int_0^1 x^n f(x)\,dx = 0$。

---

### **例 2**

设 $f \in C[0, 1]$，求 $\displaystyle \lim_{n \to \infty} \int_0^1 f(\sqrt[n]{x})\,dx$。

**解：** 极限值为 **$f(1)$**。证明如下：

令 $M \triangleq \max_{x \in [0, 1]} |f(x)|$。注意到当 $x \in (0, 1]$ 固定时 $\sqrt[n]{x} \to 1$（$n \to \infty$），且 $\lim_{n \to \infty} \frac{1}{\sqrt[n]{n}} = 1$。将积分在 $x = \frac{1}{n}$ 处拆分：

$$
\begin{aligned}
\left|\int_0^1 f(\sqrt[n]{x})\,dx - f(1)\right|
&= \left|\int_0^1 \big(f(\sqrt[n]{x}) - f(1)\big)\,dx\right| \\
&\leq \left|\int_0^{1/n} \big(f(\sqrt[n]{x}) - f(1)\big)\,dx\right| + \left|\int_{1/n}^1 \big(f(\sqrt[n]{x}) - f(1)\big)\,dx\right|.
\end{aligned}
$$

对任意给定的 $\varepsilon > 0$：
1. **第二段估计：** 因 $f(x)$ 在 $x = 1$ 处连续，$\exists\, \delta > 0$，当 $|t - 1| < \delta$ 时有 $|f(t) - f(1)| < \varepsilon$。又因 $\lim_{n \to \infty} \frac{1}{\sqrt[n]{n}} = 1$，$\exists\, N_1 > 0$，当 $n > N_1$ 时有 $\left|\frac{1}{\sqrt[n]{n}} - 1\right| < \delta$。对任意 $x \in \left[\frac{1}{n}, 1\right]$，均有

   $$
   1 - \delta < \frac{1}{\sqrt[n]{n}} \leq \sqrt[n]{x} \leq 1 < 1 + \delta,
   $$

   从而 $|f(\sqrt[n]{x}) - f(1)| < \varepsilon$，于是

   $$
   \left|\int_{1/n}^1 \big(f(\sqrt[n]{x}) - f(1)\big)\,dx\right| \leq \varepsilon\left(1 - \frac{1}{n}\right) < \varepsilon.
   $$

2. **第一段估计：**

   $$
   \left|\int_0^{1/n} \big(f(\sqrt[n]{x}) - f(1)\big)\,dx\right|
   \leq \int_0^{1/n} |f(\sqrt[n]{x})|\,dx + \int_0^{1/n} |f(1)|\,dx
   \leq \frac{M}{n} + \frac{M}{n} = \frac{2M}{n}.
   $$

取 $N = \max\left\{N_1,\ \frac{2M}{\varepsilon}\right\}$，则当 $n > N$ 时，有

$$
\left|\int_0^1 f(\sqrt[n]{x})\,dx - f(1)\right| < \frac{2M}{n} + \varepsilon < 2\varepsilon.
$$

因此 $\displaystyle \lim_{n \to \infty} \int_0^1 f(\sqrt[n]{x})\,dx = f(1)$。

---

## **4. 变上限积分与 Newton-Leibniz 公式（原第 105–106 页）**

### **4.1 变上限与变上下限积分求导**

1. **变上限积分函数：** 设 $f$ 在区间上连续，定义 $G(x) = \int_a^x f(t)\,dt$，则

   $$
   G'(x) = f(x).
   $$

2. **变上下限积分求导公式（原第 106 页）：** 设 $f$ 连续，$u(x), v(x)$ 可导，定义 $F(x) = \int_{u(x)}^{v(x)} f(t)\,dt$，则

   $$
   F'(x) = f\big(v(x)\big)v'(x) - f\big(u(x)\big)u'(x).
   $$

3. **牛顿-莱布尼茨（Newton-Leibniz）公式（原第 105 页）：** 若 $f(x)$ 在 $[a, b]$ 上连续，$F(x)$ 是 $f(x)$ 在 $[a, b]$ 上的一个原函数，则

   $$
   \int_a^b f(x)\,dx = F(b) - F(a).
   $$

---

### **4.2 典型例题（原第 105 页）**

**例 1：** 设 $f(x)$ 在 $(-\infty, +\infty)$ 上连续且单调递增，证明函数

$$
F(x) = \frac{\int_0^x f(x - t)\,dt}{x}
$$

在 $(-\infty, 0)$ 和 $(0, +\infty)$ 上均单调递增。

**证明：** 对分子作换元 $u = x - t$：

$$
g(x) \triangleq \int_0^x f(x - t)\,dt = \int_x^0 f(u)\,d(-u) = \int_0^x f(u)\,du,
$$

故 $g'(x) = f(x)$，$F(x) = \frac{\int_0^x f(u)\,du}{x}$。对 $x \neq 0$ 求导得

$$
F'(x) = \frac{xf(x) - \int_0^x f(u)\,du}{x^2}
= \frac{\int_0^x f(x)\,du - \int_0^x f(u)\,du}{x^2}
= \frac{\int_0^x \big(f(x) - f(u)\big)\,du}{x^2}.
$$

分两种情形讨论：
- 当 $x > 0$ 时，对 $u \in (0, x)$ 有 $x > u$，由 $f$ 单调递增知 $f(x) - f(u) \geq 0$，故 $F'(x) \geq 0$；
- 当 $x < 0$ 时，翻转上下限写成

  $$
  F'(x) = \frac{-\int_x^0 \big(f(x) - f(u)\big)\,du}{x^2} = \frac{\int_x^0 \big(f(u) - f(x)\big)\,du}{x^2}.
  $$

  对 $u \in (x, 0)$ 有 $x < u$，故 $f(u) - f(x) \geq 0$，因此仍有 $F'(x) \geq 0$。

综上，$F(x)$ 在 $(-\infty, 0)$ 和 $(0, +\infty)$ 上均单调递增（若 $f$ 严格递增，则 $F'(x) > 0$，$F$ 严格递增）。

---

**例 2：** 设 $f(x)$ 在 $x = 0$ 的某邻域内连续，$f(0) = 0$，$f'(0) = 2$，计算

$$
\lim_{x \to 0} \frac{\int_0^x t f(x - t)\,dt}{x - \arctan x}.
$$

**解：** 记分子为 $F(x) = \int_0^x t f(x - t)\,dt$，作换元 $u = x - t$（原上限 $t = x \mapsto u = 0$，原下限 $t = 0 \mapsto u = x$）：

$$
F(x) = \int_x^0 (x - u)f(u)\,d(-u) = x\int_0^x f(u)\,du - \int_0^x u f(u)\,du.
$$

求导得

$$
F'(x) = \int_0^x f(u)\,du + x f(x) - x f(x) = \int_0^x f(u)\,du, \qquad F''(x) = f(x).
$$

对原极限使用洛必达法则与等价无穷小替换（$1 - \frac{1}{1+x^2} = \frac{x^2}{1+x^2} \sim x^2$）：

$$
\begin{aligned}
\lim_{x \to 0} \frac{\int_0^x t f(x - t)\,dt}{x - \arctan x}
&= \lim_{x \to 0} \frac{\int_0^x f(u)\,du}{1 - \frac{1}{1 + x^2}}
= \lim_{x \to 0} \frac{\int_0^x f(u)\,du}{x^2} \\
&= \lim_{x \to 0} \frac{f(x)}{2x}
= \frac{1}{2}\lim_{x \to 0} \frac{f(x) - f(0)}{x}
= \frac{1}{2} f'(0) = 1.
\end{aligned}
$$

## **手写原稿**

[在本站阅读第 100–106 页手稿（共 7 页）](/notes/read/cacu_notes/cacu_hand_note/note_cacu_15/)
