---
title: 微积分：不定积分与积分方法
description: 系统整理原函数存在性与 Darboux 定理推论、基本积分表与性质、凑微分法（第一换元法）、常用无理函数变量代换公式与分部积分法例题。
tags: [微积分, 课程笔记]
draft: true
---

# **微积分：不定积分与积分方法**

> 本篇整理自 Goodnotes《微积分》原第 89–96 页。日期导出 `微积分11.30.pdf` 的第 4–11 页与配套手稿 `note_cacu_14.pdf` 的第 1–8 页依次对应这八页。

## **1. 原函数与不定积分（原第 89–90 页）**

### **1.1 定义与原函数存在性**

若 $F(x)$ 是 $f(x)$ 在区间 $I$ 上的一个原函数（即在 $I$ 上 $F'(x) = f(x)$），则 $f(x)$ 的全体原函数为 $F(x) + C$，记为

$$
\int f(x)\,dx = F(x) + C,
$$

其中 $f(x)\,dx$ 称为被积表达式，$C$ 为积分常数（**一定要写**）。

**定理：** 若 $F(x)$ 在区间 $I$ 上可导，其导函数 $f(x) = F'(x)$ 即使不连续，也**不可能出现第一类（可去或跳跃）间断点**。（由 $F'(x) = f(x)$ 可知 $F$ 在 $I$ 上处处可导、$f$ 在 $I$ 上处处有定义。）

**证明（反证法）。**

1. **排除可去间断点（原第 89 页）：**
   假设 $x_0 \in I$ 为 $f(x)$ 的可去间断点，记 $A = \lim_{x\to x_0} f(x)$。不妨设 $f(x_0) > A$，取 $\varepsilon = \frac{1}{2}\big(f(x_0) - A\big) > 0$。则 $\exists\,\delta > 0$，对 $\forall\,x \in \mathring{U}(x_0, \delta) \cap I$，有 $|f(x) - A| < \varepsilon$，即

   $$
   \frac{1}{2}\big(3A - f(x_0)\big) = A - \varepsilon < f(x) < A + \varepsilon = \frac{1}{2}\big(A + f(x_0)\big) < f(x_0).
   $$

   在 $U(x_0, \delta)$ 内（取含 $x_0$ 与去心邻域某点 $x_1$ 的闭区间，如 $[x_0, x_1]$ 或 $[x_1, x_0]$）应用 Darboux 定理（导函数介值定理），存在 $x^* \in \mathring{U}(x_0, \delta)$ 使得

   $$
   A + \varepsilon < f(x^*) < f(x_0).
   $$

   但 $x^* \in \mathring{U}(x_0, \delta)$ 必满足 $|f(x^*) - A| < \varepsilon$，即 $f(x^*) < A + \varepsilon$，矛盾。

2. **排除跳跃间断点（原第 90 页，整理补充完整）：**
   假设 $x_0 \in I$ 为 $f(x)$ 的跳跃间断点，记 $A = \lim_{x\to x_0^-} f(x)$，$B = \lim_{x\to x_0^+} f(x)$，不妨设 $B > A$。取 $\varepsilon = \frac{1}{3}(B - A) > 0$，则 $\exists\,\delta > 0$，使得

   $$
   \begin{aligned}
   &\forall\,t \in (x_0 - \delta, x_0),\qquad |f(t) - A| < \varepsilon \implies f(t) < A + \varepsilon = \frac{2A + B}{3}, \\
   &\forall\,s \in (x_0, x_0 + \delta),\qquad |f(s) - B| < \varepsilon \implies f(s) > B - \varepsilon = \frac{A + 2B}{3}.
   \end{aligned}
   $$

   任取 $x_1 \in (x_0 - \delta, x_0)$、$x_2 \in (x_0, x_0 + \delta)$，则 $f(x_1) < A + \varepsilon < \frac{A+B}{2} < B - \varepsilon < f(x_2)$。由于开区间 $(A + \varepsilon, B - \varepsilon)$ 内有无穷多个实数，必可选取 $c \in (A + \varepsilon, B - \varepsilon)$ 且 $c \neq f(x_0)$。在闭区间 $[x_1, x_2]$ 上对 $F'(x) = f(x)$ 应用 Darboux 定理，存在 $x^* \in (x_1, x_2)$ 使 $f(x^*) = c$。因 $c \neq f(x_0)$，必有 $x^* \neq x_0$，即 $x^* \in (x_0 - \delta, x_0) \cup (x_0, x_0 + \delta)$，这与上述左右去心邻域内的不等式矛盾。

### **1.2 原函数存在性结论**

能作为被积函数的常见结论：
1. **连续函数一定有原函数**（连续是被积函数存在原函数的充分条件）；
2. **只有第二类间断点**的函数作为被积函数时，仍可能有原函数。

**例：**

$$
f(x) = \begin{cases}
2x\sin\dfrac{1}{x} - \cos\dfrac{1}{x}, & x \neq 0, \\[0.6em]
0, & x = 0,
\end{cases}
\qquad
F(x) = \begin{cases}
x^2\sin\dfrac{1}{x}, & x \neq 0, \\[0.6em]
0, & x = 0.
\end{cases}
$$

易验对任意 $x \in \mathbb{R}$ 均有 $F'(x) = f(x)$（$x = 0$ 处用导数定义得 $F'(0) = \lim_{x\to 0} x\sin\frac{1}{x} = 0$），而 $\lim_{x\to 0} f(x)$ 不存在，故 $x = 0$ 为 $f(x)$ 的第二类振荡间断点，但 $f(x)$ 仍有原函数 $F(x)$。

## **2. 基本积分表与不定积分性质（原第 91 页）**

### **2.1 基本积分公式**

$$
\begin{aligned}
\int 0\,dx &= C, & \int \sec^2 x\,dx &= \tan x + C, \\
\int 1\,dx &= x + C, & \int \csc^2 x\,dx &= -\cot x + C, \\
\int x^\alpha\,dx &= \frac{1}{\alpha + 1}x^{\alpha + 1} + C \quad (\alpha \neq -1), & \int \sec x\tan x\,dx &= \sec x + C, \\
\int \frac{1}{x}\,dx &= \ln|x| + C, & \int \csc x\cot x\,dx &= -\csc x + C, \\
\int e^x\,dx &= e^x + C, & \int \sinh x\,dx &= \cosh x + C, \\
\int a^x\,dx &= \frac{a^x}{\ln a} + C \quad (a > 0,\ a \neq 1), & \int \cosh x\,dx &= \sinh x + C, \\
\int \sin x\,dx &= -\cos x + C, & \int \cos x\,dx &= \sin x + C, \\
\int \frac{1}{1+x^2}\,dx &= \arctan x + C\ (\text{或 } -\operatorname{arccot} x + C), &
\int \frac{1}{\sqrt{1-x^2}}\,dx &= \arcsin x + C\ (\text{或 } -\arccos x + C).
\end{aligned}
$$

> 整理修正：原稿 $\int \csc^2 x\,dx$ 漏写负号（误作 $\cot x + C$），已修正为 $-\cot x + C$；并补齐条件 $\alpha \neq -1$ 与成对公式 $\int \cos x\,dx = \sin x + C$。

### **2.2 不定积分的基本性质**

- **性质 1**（互逆求导/微分，原稿漏写积分号 $\int$ 已补全）：

  $$
  \frac{d}{dx}\int f(x)\,dx = f(x) \qquad \text{或} \qquad d\int f(x)\,dx = f(x)\,dx.
  $$

- **性质 2**：

  $$
  \int \frac{d}{dx} f(x)\,dx = f(x) + C \qquad \text{或} \qquad \int df(x) = f(x) + C.
  $$

- **性质 3（线性性质）**：当 $\alpha, \beta$ 不全为零时（原稿蓝字线性组合右侧多写了 $+ C$，因右侧已含不定积分符号而删去）：

  $$
  \int [f(x) \pm g(x)]\,dx = \int f(x)\,dx \pm \int g(x)\,dx,
  \qquad
  \int \alpha f(x)\,dx = \alpha\int f(x)\,dx \quad (\alpha \neq 0),
  $$

  $$
  \int [\alpha f(x) \pm \beta g(x)]\,dx = \alpha\int f(x)\,dx \pm \beta\int g(x)\,dx.
  $$

### **2.3 凑微分引例**

1. $\displaystyle \int \cos^3 x\,dx = \int \cos^2 x\cos x\,dx = \int (1 - \sin^2 x)\,d\sin x = \sin x - \frac{1}{3}\sin^3 x + C$.
2. $\displaystyle \int \frac{e^x}{1 + e^{2x}}\,dx = \int \frac{de^x}{1 + (e^x)^2} = \arctan e^x + C$.
3. $\displaystyle \int \frac{x}{1 + x^2}\,dx = \int \frac{\frac{1}{2}\,d(x^2)}{1 + x^2} = \int \frac{\frac{1}{2}\,d(x^2 + 1)}{x^2 + 1} = \frac{1}{2}\ln(x^2 + 1) + C$（原稿漏写 $+C$ 已补全）。
4. $\displaystyle \int (ax + b)^{20}\,dx = \int \frac{(ax + b)^{20}\,d(ax + b)}{a} = \frac{(ax + b)^{21}}{21a} + C \quad (a \neq 0)$（原稿漏写 $+C$ 已补全）。

## **3. 凑微分法（第一换元法）（原第 92 页）**

### **3.1 定理与常用凑微分公式**

设 $F'(u) = f(u)$，$u = \varphi(x)$ 可微。若 $g(x) = f(\varphi(x))\varphi'(x)$，则

$$
\int g(x)\,dx = \int f(\varphi(x))\varphi'(x)\,dx = \int f(\varphi(x))\,d\varphi(x) = F(\varphi(x)) + C.
$$

常用凑微分公式：

$$
\begin{aligned}
dx &= \frac{1}{a}\,d(ax + b) \quad (a \neq 0), & \cos x\,dx &= d\sin x, \\
x\,dx &= \frac{1}{2}\,d(x^2 \pm a^2), & \sin x\,dx &= -d\cos x, \\
\frac{1}{\sqrt{x}}\,dx &= 2\,d\sqrt{x}, & \frac{1}{\sqrt{1 - x^2}}\,dx &= d\arcsin x, \\
\frac{|x|}{x}\,dx &= d|x| \quad (x \neq 0), & \frac{1}{x|x|}\,dx &= -d\frac{1}{|x|} \quad (x \neq 0), \\
\frac{x}{\sqrt{a^2 \pm x^2}}\,dx &= \frac{d(x^2)}{2\sqrt{a^2 \pm x^2}} = \pm\,d\sqrt{a^2 \pm x^2}, & \frac{1}{x}\,dx &= d\ln|x|, \\
e^x\,dx &= de^x, & \int \frac{1}{1 - x^2}\,dx &= \frac{1}{2}\ln\left|\frac{1+x}{1-x}\right| + C.
\end{aligned}
$$

> 整理修正：原稿右上角 $\int \frac{1}{1-x^2}\,dx$ 漏写系数 $\frac{1}{2}$，已修正为 $\frac{1}{2}\ln\left|\frac{1+x}{1-x}\right| + C$（与本页末尾红字公式 $\frac{1}{1-x^2}\,dx = \frac{1}{2}\,d\ln\left|\frac{1+x}{1-x}\right|$ 一致）。

### **3.2 例题（原第 92 页）**

- **例 1（$a > 0$）：**

  $$
  \int \frac{1}{\sqrt{a^2 - x^2}}\,dx
  = \frac{1}{a}\int \frac{1}{\sqrt{1 - \left(\frac{x}{a}\right)^2}}\,d\left(\frac{x}{a}\right)\cdot a
  = \int \frac{d\left(\frac{x}{a}\right)}{\sqrt{1 - \left(\frac{x}{a}\right)^2}}
  = \arcsin\frac{x}{a} + C.
  $$

- **例 2（$a \neq 0$）：**

  $$
  \int \frac{1}{a^2 + x^2}\,dx
  = \frac{1}{a}\int \frac{d\left(\frac{x}{a}\right)}{1 + \left(\frac{x}{a}\right)^2}
  = \frac{1}{a}\arctan\frac{x}{a} + C.
  $$

- **例 3：**

  $$
  \int \tan x\,dx = \int \frac{\sin x}{\cos x}\,dx = \int \frac{-d\cos x}{\cos x} = -\ln|\cos x| + C.
  $$

- **例 4：**

  $$
  \int \frac{\sqrt{1 + \ln x}}{x}\,dx = \int \sqrt{1 + \ln x}\,d(\ln x + 1) = \frac{2}{3}(1 + \ln x)^{\frac{3}{2}} + C.
  $$

- **例 5：** 求 $\displaystyle \int \csc x\,dx$。

  **法一：**

  $$
  \begin{aligned}
  \int \frac{1}{\sin x}\,dx
  &= \int \frac{1}{2\sin\frac{x}{2}\cos\frac{x}{2}}\,dx
  = \int \frac{1}{\tan\frac{x}{2}\cos^2\frac{x}{2}}\,d\left(\frac{x}{2}\right) \\
  &= \int \frac{\sec^2\frac{x}{2}}{\tan\frac{x}{2}}\,d\left(\frac{x}{2}\right)
  = \int \frac{1}{\tan\frac{x}{2}}\,d\tan\frac{x}{2} \\
  &= \ln\left|\tan\frac{x}{2}\right| + C
  = \ln\left|\frac{1 - \cos x}{\sin x}\right| + C
  = \ln|\csc x - \cot x| + C.
  \end{aligned}
  $$

  **法二：**

  $$
  \begin{aligned}
  \int \frac{1}{\sin x}\,dx
  &= \int \frac{\sin^2\frac{x}{2} + \cos^2\frac{x}{2}}{2\sin\frac{x}{2}\cos\frac{x}{2}}\,dx
  = \int \frac{\sin\frac{x}{2}}{2\cos\frac{x}{2}}\,dx + \int \frac{\cos\frac{x}{2}}{2\sin\frac{x}{2}}\,dx \\
  &= \int \frac{-d\cos\frac{x}{2}}{\cos\frac{x}{2}} + \int \frac{d\sin\frac{x}{2}}{\sin\frac{x}{2}}
  = -\ln\left|\cos\frac{x}{2}\right| + \ln\left|\sin\frac{x}{2}\right| + C
  = \ln\left|\tan\frac{x}{2}\right| + C.
  \end{aligned}
  $$

- **例 6（$|x| < 1$）：**

  $$
  \int \frac{1}{1 - x^2}\ln\frac{1+x}{1-x}\,dx
  = \frac{1}{2}\int \ln\frac{1+x}{1-x}\,d\ln\frac{1+x}{1-x}
  = \frac{1}{4}\left(\ln\frac{1+x}{1-x}\right)^2 + C,
  $$

  （利用 $\frac{1}{1-x^2}\,dx = \frac{1}{2}\,d\ln\left|\frac{1+x}{1-x}\right|$；原稿末尾漏写 $+C$ 已补全。）

- **常用三角幂策略：** 对于 $\displaystyle \int \cos^n x\,dx$：
  - 若 $n = 2m$（偶数），利用降幂倍角公式；
  - 若 $n = 2m + 1$（奇数），凑微分 $\displaystyle \int \cos^{2m+1} x\,dx = \int (1 - \sin^2 x)^m\,d\sin x$。

## **4. 课堂凑微分补充例题（原第 94 页，11 月 30 日）**

- **例 1：** 求 $\displaystyle \int \frac{1}{\sin(x + 2026\pi)\cos(x + 2027\pi)}\,dx$。

  **解：** 注意 $-1 = \cos(-\pi) = \cos\big((x + 2026\pi) - (x + 2027\pi)\big)$（原稿第 2 行误写 `1 = cos(-π)` 应为 `-1 = cos(-π)`，第 3 行括号内第一项符号已修正），从而

  $$
  \begin{aligned}
  \int \frac{1}{\sin(x+2026\pi)\cos(x+2027\pi)}\,dx
  &= \frac{1}{\cos(-\pi)}\int \frac{\cos\big((x+2026\pi) - (x+2027\pi)\big)}{\sin(x+2026\pi)\cos(x+2027\pi)}\,dx \\
  &= -\int \left[\frac{\cos(x+2026\pi)}{\sin(x+2026\pi)} + \frac{\sin(x+2027\pi)}{\cos(x+2027\pi)}\right] dx \\
  &= -\ln\left|\frac{\sin(x+2026\pi)}{\cos(x+2027\pi)}\right| + C
  = \ln\left|\frac{\cos(x+2027\pi)}{\sin(x+2026\pi)}\right| + C.
  \end{aligned}
  $$

- **例 2（$\cos(a - b) \neq 0$）：**

  $$
  \begin{aligned}
  \int \frac{1}{\sin(x+a)\cos(x+b)}\,dx
  &= \frac{1}{\cos(a-b)}\int \frac{\cos\big((x+a) - (x+b)\big)}{\sin(x+a)\cos(x+b)}\,dx \\
  &= \frac{1}{\cos(a-b)}\ln\left|\frac{\sin(x+a)}{\cos(x+b)}\right| + C.
  \end{aligned}
  $$

- **例 3（$a^2 \neq b^2$）：**

  $$
  \begin{aligned}
  \int \frac{\sin x\cos x}{\sqrt{a^2\sin^2 x + b^2\cos^2 x}}\,dx
  &= \frac{1}{2(a^2 - b^2)}\int \frac{1}{\sqrt{a^2\sin^2 x + b^2\cos^2 x}}\,d(a^2\sin^2 x + b^2\cos^2 x) \\
  &= \frac{\sqrt{a^2\sin^2 x + b^2\cos^2 x}}{a^2 - b^2} + C.
  \end{aligned}
  $$

## **5. 变量代换法与常用积分公式（原第 93、95 页）**

使用第二换元法（变量代换法）时，**必须写清楚变量代换范围**，保证代换函数单调可导，且积分完成后**一定要回代**。

当遇到 $\sqrt{a^2 - x^2}$、$\sqrt{a^2 + x^2}$、$\sqrt{x^2 - a^2}$、$\sqrt[n]{\frac{ax+b}{cx+d}}$ 等无理函数且无法用凑微分法直接求解时，可考虑使用变量代换。

### **5.1 例 12：$\int \frac{dx}{\sqrt{x^2 - a^2}}$ 的分类讨论（原第 93 页）**

设 $a > 0$，被积函数定义域为 $|x| > a$，分两段讨论：

1. **当 $x > a$ 时**：令 $x = a\sec t$，$t \in \left(0, \frac{\pi}{2}\right)$，则 $dx = a\sec t\tan t\,dt$ 且 $\sqrt{x^2 - a^2} = a\tan t > 0$。于是

   $$
   \begin{aligned}
   \int \frac{dx}{\sqrt{x^2 - a^2}}
   &= \int \frac{a\sec t\tan t\,dt}{a\tan t}
   = \int \sec t\,dt \\
   &= \ln|\sec t + \tan t| + C
   = \ln\left|\frac{x}{a} + \frac{\sqrt{x^2 - a^2}}{a}\right| + C.
   \end{aligned}
   $$

   （将 $-\ln a$ 并入常数 $C$，可记作 $\ln\left|x + \sqrt{x^2 - a^2}\right| + C_1$。）

2. **当 $x < -a$ 时（整理补充）**：令 $x = a\sec t$，$t \in \left(\frac{\pi}{2}, \pi\right)$，此时 $\tan t < 0$，故 $\sqrt{x^2 - a^2} = -a\tan t$，可得 $-\int \sec t\,dt = -\ln|\sec t + \tan t| + C = -\ln\left|\frac{x - \sqrt{x^2 - a^2}}{a}\right| + C = \ln\left|x + \sqrt{x^2 - a^2}\right| + C_1$。

### **5.2 四个常用积分公式（原第 95 页）**

1. **$\displaystyle \int \sqrt{a^2 - x^2}\,dx$（$a > 0$）：**
   令 $x = a\sin t$，$t \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$（原稿第一步 $d(a\sin t)$ 漏写系数 $a$，下一步已包含），则

   $$
   \begin{aligned}
   \int \sqrt{a^2 - x^2}\,dx
   &= \int \sqrt{a^2 - a^2\sin^2 t}\,d(a\sin t)
   = \int a|\cos t|\cdot a\cos t\,dt \\
   &= \frac{1}{2}a^2\int (1 + \cos 2t)\,dt
   = \frac{1}{2}a^2\arcsin\frac{x}{a} + \frac{1}{2}x\sqrt{a^2 - x^2} + C.
   \end{aligned}
   $$

2. **$\displaystyle \int \frac{1}{\sqrt{x^2 - a^2}}\,dx$（$a > 0$）：**

   $$
   \int \frac{1}{\sqrt{x^2 - a^2}}\,dx = \ln\left|x + \sqrt{x^2 - a^2}\right| + C.
   $$

3. **$\displaystyle \int \frac{1}{\sqrt{x^2 + a^2}}\,dx$：**

   $$
   \int \frac{1}{\sqrt{x^2 + a^2}}\,dx = \ln\left|x + \sqrt{x^2 + a^2}\right| + C.
   $$

4. **$\displaystyle \int \frac{dx}{\sqrt{(x - a)(b - x)}}$（$b > a$，$a < x < b$）：**
   （原稿条件写作 $b \geq a$，分母有意义需严格 $b > a$；末行中间步 $2t+C$ 原稿漏写系数 $2$ 已修正。）

   注意到 $(x - a) + (b - x) = b - a$，令

   $$
   x - a = (b - a)\sin^2 t \quad \left(t \in \left(0, \frac{\pi}{2}\right)\right),
   \qquad b - x = (b - a)\cos^2 t,
   $$

   则 $dx = 2(b - a)\sin t\cos t\,dt$，于是

   $$
   \int \frac{dx}{\sqrt{(x - a)(b - x)}}
   = \int \frac{2(b - a)\sin t\cos t\,dt}{(b - a)\sin t\cos t}
   = 2t + C
   = 2\arcsin\sqrt{\frac{x - a}{b - a}} + C.
   $$

## **6. 分部积分法（原第 96 页）**

分部积分公式：

$$
\int u\,dv = uv - \int v\,du.
$$

**例：** 设 $F(x) = \dfrac{e^{-2x}}{x}$ 是 $f(x)$ 的一个原函数，求 $\displaystyle \int x^3 f'(x)\,dx$。

**解：** 先求一次导数得

$$
f(x) = F'(x) = \left(\frac{e^{-2x}}{x}\right)' = \frac{-2xe^{-2x} - e^{-2x}}{x^2},
$$

而 **$f'(x)$ 不需要求**，直接连续两次分部积分：

$$
\begin{aligned}
\int x^3 f'(x)\,dx
&= \int x^3\,df(x) \\
&= x^3 f(x) - \int f(x)\,d(x^3) \\
&= x^3 f(x) - 3\int x^2 f(x)\,dx \\
&= x^3 f(x) - 3\int x^2\,dF(x) \\
&= x^3 f(x) - 3\left(x^2 F(x) - \int F(x)\,d(x^2)\right) \\
&= x^3 f(x) - 3x^2 F(x) + 6\int x F(x)\,dx \\
&= (-2x^2 - x)e^{-2x} - 3xe^{-2x} + 6\int e^{-2x}\,dx \\
&= -(2x^2 + 4x + 3)e^{-2x} + C.
\end{aligned}
$$

> 整理修正：原稿首行写为 $x^3 f(x) - 3\int f(x)\,dx^3$ 多写了一个系数 $3$，后续已按正确系数 $3\int x^2 f(x)\,dx$ 推进并得出正确结果 $-(2x^2 + 4x + 3)e^{-2x} + C$。

## **手写原稿**

[在本站阅读第 89–96 页手稿（共 8 页）](/notes/read/cacu_notes/cacu_hand_note/note_cacu_14/)
