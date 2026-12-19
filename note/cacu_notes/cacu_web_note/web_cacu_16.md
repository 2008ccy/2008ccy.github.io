---
title: 微积分：定积分不等式、极限与计算技巧
description: 整理利用微分中值定理与泰勒展开证明定积分不等式、含参定积分与黎曼和极限、变上限积分与分部积分求定积分，以及对称区间与周期函数积分公式。
tags: [微积分, 课程笔记]
pubDatetime: 2026-12-19T21:35:00+08:00
draft: false
featured: false
---

> 本篇整理自 Goodnotes《微积分》原第 107–109 页，对应日期导出 `微积分12.19.pdf` 第 1–3 页；配套手稿 `note_cacu_16.pdf` 共 3 页，按原页序排列。

## **1. 定积分不等式与中值证明（原第 107 页）**

### **例 1（拉格朗日中值定理分段估计）**

设 $f(x)$ 在 $[a, b]$ 上具有连续导数，且 $f(a) = f(b) = 0$，试证：

$$
\max_{a \leq x \leq b} |f'(x)| \geq \frac{4}{(b - a)^2} \int_a^b |f(x)|\,dx.
$$

**证明：** 记 $M = \max_{a \leq x \leq b} |f'(x)|$。以中点 $\frac{a + b}{2}$ 分段，利用 $f(a) = f(b) = 0$ 与拉格朗日微分中值定理（对各 $x$ 分别取 $\xi_1 \in (a, x)$、$\xi_2 \in (x, b)$）：

$$
\begin{aligned}
\int_a^b |f(x)|\,dx
&= \int_a^{\frac{a+b}{2}} |f(x)|\,dx + \int_{\frac{a+b}{2}}^b |f(x)|\,dx \\
&= \int_a^{\frac{a+b}{2}} |f(x) - f(a)|\,dx + \int_{\frac{a+b}{2}}^b |f(b) - f(x)|\,dx \\
&= \int_a^{\frac{a+b}{2}} |f'(\xi_1)|(x - a)\,dx + \int_{\frac{a+b}{2}}^b |f'(\xi_2)|(b - x)\,dx \\
&\leq M\left[\int_a^{\frac{a+b}{2}} (x - a)\,dx + \int_{\frac{a+b}{2}}^b (b - x)\,dx\right]
= \frac{M}{4}(b - a)^2.
\end{aligned}
$$

整理即得 $M \geq \frac{4}{(b - a)^2}\int_a^b |f(x)|\,dx$。

---

### **升级版（中点泰勒展开消去一次项）**

设 $f(x)$ 在 $[a, b]$ 上二阶连续可导，$f\!\left(\frac{a + b}{2}\right) = 0$，记 $M \triangleq \max_{a \leq x \leq b} |f''(x)|$，证明：

$$
\left|\int_a^b f(x)\,dx\right| \leq \frac{M}{24}(b - a)^3.
$$

**证明：** 记中点 $x_0 = \frac{a + b}{2}$。对 $f(x)$ 在 $x_0$ 处作带拉格朗日余项的一阶泰勒展开（展开至二阶余项）：

$$
f(x) = f(x_0) + f'(x_0)(x - x_0) + \frac{f''(\xi_x)}{2}(x - x_0)^2
= f'(x_0)(x - x_0) + \frac{f''(\xi_x)}{2}(x - x_0)^2.
$$

由于 $\int_a^b (x - x_0)\,dx = \left.\frac{1}{2}(x - x_0)^2\right|_a^b = 0$（作平移 $t = x - \frac{a+b}{2}$ 化为对称区间奇函数积分 $\int_{-\frac{b-a}{2}}^{\frac{b-a}{2}} t\,dt = 0$，中点处一次项积分自动消掉），两边在 $[a, b]$ 上积分得

$$
\int_a^b f(x)\,dx = \frac{1}{2}\int_a^b f''(\xi_x)(x - x_0)^2\,dx.
$$

取绝对值放缩：

$$
\left|\int_a^b f(x)\,dx\right|
\leq \frac{M}{2}\int_a^b (x - x_0)^2\,dx
= \frac{M}{2}\cdot\left.\frac{(x - x_0)^3}{3}\right|_a^b
= \frac{M}{24}(b - a)^3.
$$

> **附注（对称分解与对称区间拆分）：**
> 1. 任意函数可拆为偶部与奇部之和：$f(x) = \frac{f(x) + f(-x)}{2} + \frac{f(x) - f(-x)}{2}$；
> 2. 对称区间拆分（左段令 $x = -t$）：$\displaystyle \int_{-a}^a f(x)\,dx = \int_0^a f(-t)\,dt + \int_0^a f(x)\,dx$。

---

### **例 15（对称区间泰勒展开结合介值定理）**

设 $f(x)$ 在 $[-a, a]$（$a > 0$）上具有连续二阶导数，$f(0) = 0$，证明至少存在一点 $\xi \in [-a, a]$，使得

$$
f''(\xi) = \frac{3}{a^3}\int_{-a}^a f(x)\,dx.
$$

**证明（含末步整理补充）：** 在 $x = 0$ 处作泰勒展开：

$$
f(x) = f(0) + f'(0)x + \frac{f''(\xi_x)}{2!}x^2 = f'(0)x + \frac{f''(\xi_x)}{2}x^2.
$$

两边在 $[-a, a]$ 上积分（因 $\int_{-a}^a x\,dx = 0$，且 $f''(\xi_x)x^2 = 2\big(f(x) - f'(0)x\big)$ 连续从而可积）：

$$
\int_{-a}^a f(x)\,dx = \frac{1}{2}\int_{-a}^a f''(\xi_x)x^2\,dx
\implies \int_{-a}^a f''(\xi_x)x^2\,dx = 2\int_{-a}^a f(x)\,dx.
$$

记 $m = \min_{[-a,a]} f''(x)$，$M = \max_{[-a,a]} f''(x)$。因 $x^2 \geq 0$，有

$$
m\int_{-a}^a x^2\,dx \leq \int_{-a}^a f''(\xi_x)x^2\,dx \leq M\int_{-a}^a x^2\,dx,
$$

即

$$
\frac{2}{3}a^3 m \leq 2\int_{-a}^a f(x)\,dx \leq \frac{2}{3}a^3 M
\implies m \leq \frac{3}{a^3}\int_{-a}^a f(x)\,dx \leq M.
$$

由闭区间连续函数 $f''(x)$ 的介值定理，至少存在一点 $\xi \in [-a, a]$ 使 $f''(\xi) = \frac{3}{a^3}\int_{-a}^a f(x)\,dx$。

---

## **2. 定积分与黎曼和的极限（原第 107–108 页）**

### **例 10（夹逼准则与积分中值定理）**

1. 证明 $\displaystyle \lim_{n \to \infty} \int_0^1 \frac{x^n}{1 + x + x^3}\,dx = 0$：
   在 $[0, 1]$ 上有 $0 \leq \frac{x^n}{1 + x + x^3} \leq x^n$，而 $\int_0^1 x^n\,dx = \frac{1}{n + 1} \to 0$，由夹逼准则得证。

2. 证明 $\displaystyle \lim_{n \to \infty} \int_n^{n+p} \frac{\sin^2 x}{x}\,dx = 0$（$p$ 为常数）：
   对充分大的 $n$，由积分中值定理存在 $\xi$ 介于 $n$ 与 $n + p$ 之间，使得

   $$
   \int_n^{n+p} \frac{\sin^2 x}{x}\,dx = \frac{\sin^2 \xi}{\xi}\cdot p.
   $$

   当 $n \to \infty$ 时，$\xi \to \infty$，故 $\frac{p}{\xi} \to 0$，而 $0 \leq \sin^2 \xi \leq 1$ 有界，无穷小乘有界量极限为 $0$。

---

### **例（放缩拆分求黎曼和极限，原第 108 页）**

计算 $\displaystyle \lim_{n \to \infty}\left(\frac{1^2}{n^3 + 1^3 + 1} + \cdots + \frac{n^2}{n^3 + n^3 + n}\right)$。

**解：** 记和式为 $\sum_{k=1}^n \frac{k^2}{n^3 + k^3 + k}$，按分母尾部放缩：

$$
\sum_{k=1}^n \frac{k^2}{n^3 + k^3 + n}
\leq \sum_{k=1}^n \frac{k^2}{n^3 + k^3 + k}
\leq \sum_{k=1}^n \frac{k^2}{n^3 + k^3}.
$$

估计两端之差：

$$
0 \leq \sum_{k=1}^n \left(\frac{k^2}{n^3 + k^3} - \frac{k^2}{n^3 + k^3 + n}\right)
= \sum_{k=1}^n \frac{n k^2}{(n^3 + k^3 + n)(n^3 + k^3)}
\leq \frac{n}{n^6}\sum_{k=1}^n k^2
= \frac{n^2(n + 1)(2n + 1)}{6n^6} \xrightarrow{n \to \infty} 0.
$$

而上界为定积分的黎曼和：

$$
\lim_{n \to \infty}\sum_{k=1}^n \frac{k^2}{n^3 + k^3}
= \lim_{n \to \infty}\frac{1}{n}\sum_{k=1}^n \frac{(k/n)^2}{1 + (k/n)^3}
= \int_0^1 \frac{x^2}{1 + x^3}\,dx
= \left.\frac{1}{3}\ln(1 + x^3)\right|_0^1 = \frac{1}{3}\ln 2.
$$

由夹逼准则，原极限 $= \dfrac{1}{3}\ln 2$。

---

### **例 11（变上限积分换元求极限，原第 108 页）**

设 $f(x)$ 可导，$f(0) = 0$，$F(x) = \int_0^x t^{n-1} f(x^n - t^n)\,dt$（$n \in \mathbb{N}^+$），证明：

$$
\lim_{x \to 0} \frac{F(x)}{x^{2n}} = \frac{1}{2n} f'(0).
$$

**证明：** 令 $u = x^n - t^n$，则 $du = -n t^{n-1}\,dt$；当 $t = 0$ 时 $u = x^n$，当 $t = x$ 时 $u = 0$。于是

$$
F(x) = -\frac{1}{n}\int_0^x f(x^n - t^n)\,d(x^n - t^n)
= -\frac{1}{n}\int_{x^n}^0 f(u)\,du
= \frac{1}{n}\int_0^{x^n} f(u)\,du.
$$

应用洛必达法则与导数定义（记 $y = x^n \to 0$）：

$$
\lim_{x \to 0}\frac{F(x)}{x^{2n}}
= \lim_{x \to 0}\frac{\frac{1}{n}\int_0^{x^n} f(u)\,du}{x^{2n}}
= \lim_{x \to 0}\frac{\frac{1}{n} f(x^n)\cdot n x^{n-1}}{2n x^{2n-1}}
= \frac{1}{2n}\lim_{x \to 0}\frac{f(x^n) - f(0)}{x^n}
= \frac{1}{2n} f'(0).
$$

---

## **3. 分部积分与函数方程求定积分（原第 108 页）**

### **例 8（变上限被积函数用分部积分）**

设 $f(x) = \int_1^x \frac{t^2}{\sqrt{1 + t^4}}\,dt$，求 $\displaystyle \int_0^1 f(x)\,dx$。

**解（含末步计算补充）：** 使用定积分分部积分公式（注意 $f(1) = 0$ 且 $f'(x) = \frac{x^2}{\sqrt{1 + x^4}}$）：

$$
\begin{aligned}
\int_0^1 f(x)\,dx
&= \left.x f(x)\right|_0^1 - \int_0^1 x f'(x)\,dx \\
&= \big(1\cdot f(1) - 0\big) - \int_0^1 \frac{x^3}{\sqrt{1 + x^4}}\,dx \\
&= -\frac{1}{4}\int_0^1 \frac{d(1 + x^4)}{\sqrt{1 + x^4}}
= -\left.\frac{1}{2}\sqrt{1 + x^4}\right|_0^1
= \frac{1 - \sqrt{2}}{2}.
\end{aligned}
$$

---

### **例（含定积分常数的函数方程，原第 108 页）**

设 $f(x) = e^x + x\int_0^1 f(\sqrt{t})\,dt$，求 $f(x)$。

**解：** 对定积分作换元 $u = \sqrt{t}$（$t = u^2,\ dt = 2u\,du$）：

$$
\int_0^1 f(\sqrt{t})\,dt = 2\int_0^1 u f(u)\,du.
$$

令常数 $k \triangleq \int_0^1 u f(u)\,du$，则 $f(x) = e^x + 2k x$。两边同乘 $x$ 并在 $[0, 1]$ 上积分：

$$
k = \int_0^1 x f(x)\,dx
= \int_0^1 x e^x\,dx + 2k\int_0^1 x^2\,dx
= \left(\left.x e^x\right|_0^1 - \int_0^1 e^x\,dx\right) + \frac{2}{3}k
= 1 + \frac{2}{3}k.
$$

解得 $k = 3$，故

$$
f(x) = e^x + 6x.
$$

---

## **4. 对称区间与周期函数的定积分（原第 109 页）**

### **4.1 对称区间积分与倒加公式**

对任意可积函数 $f(x)$，在对称区间 $[-a, a]$ 上：
1. 若为奇偶函数组合，可拆分消去奇部、偶部取半区间两倍；
2. **对称区间倒加公式（特别适用于含指数或反三角函数的对称区间积分）：**

   $$
   \int_{-a}^a f(x)\,dx = \int_0^a \big(f(x) + f(-x)\big)\,dx.
   $$

---

### **例 9（原第 109 页）**

求 $\displaystyle \int_{-2}^2 (|x| + x)e^{-|x|}\,dx$。

**解（含末步计算补充）：** $x e^{-|x|}$ 为奇函数、$|x|e^{-|x|}$ 为偶函数，故

$$
\begin{aligned}
\int_{-2}^2 (|x| + x)e^{-|x|}\,dx
&= 2\int_0^2 x e^{-x}\,dx
= 2\int_0^2 x\,d(-e^{-x}) \\
&= 2\left(\left.-x e^{-x}\right|_0^2 + \int_0^2 e^{-x}\,dx\right)
= 2\big(-2e^{-2} + 1 - e^{-2}\big)
= 2 - 6e^{-2}.
\end{aligned}
$$

---

### **例 11（原第 109 页）**

求 $\displaystyle \int_{-1}^1 \frac{|x|^{2026} + 1}{2026^x + 1}\,dx$。

**解：** 记被积函数为 $f(x)$，利用对称区间倒加公式，注意到 $\frac{1}{2026^x + 1} + \frac{1}{2026^{-x} + 1} = 1$：

$$
f(x) + f(-x) = |x|^{2026} + 1.
$$

因此

$$
\int_{-1}^1 \frac{|x|^{2026} + 1}{2026^x + 1}\,dx
= \int_0^1 \big(x^{2026} + 1\big)\,dx
= \left.\left(\frac{x^{2027}}{2027} + x\right)\right|_0^1
= \frac{2028}{2027}.
$$

---

### **例 12（原第 109 页）**

求 $\displaystyle \int_{-1}^1 x^2 \arctan(2^x)\,dx$。

**解：** 由对称区间倒加公式及恒等式 $\arctan(2^x) + \arctan(2^{-x}) = \frac{\pi}{2}$（因 $2^x > 0$ 且 $2^x \cdot 2^{-x} = 1$）：

$$
\begin{aligned}
\int_{-1}^1 x^2 \arctan(2^x)\,dx
&= \int_0^1 \big(x^2 \arctan(2^x) + x^2 \arctan(2^{-x})\big)\,dx \\
&= \int_0^1 \frac{\pi}{2} x^2\,dx
= \left.\frac{\pi}{6}x^3\right|_0^1
= \frac{\pi}{6}.
\end{aligned}
$$

---

### **4.2 周期函数的定积分（原第 109 页）**

若函数 $f(x)$ 以 $T$ 为周期且在任意有限区间上可积，则对任意 $a \in \mathbb{R}$ 有

$$
\int_a^{a+T} f(x)\,dx = \int_0^T f(x)\,dx.
$$

## **手写原稿**

[在本站阅读第 107–109 页手稿（共 3 页）](/notes/read/cacu_notes/cacu_hand_note/note_cacu_16/)
