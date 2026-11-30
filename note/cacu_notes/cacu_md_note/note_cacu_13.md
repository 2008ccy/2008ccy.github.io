---
title: 微积分：凹凸性、渐近线与曲率
description: 梳理曲线的凹凸性判别、渐近线（含斜渐近线）的距离定义与求法，以及平面曲线的曲率公式、参数方程曲率、曲率圆与渐屈线。
tags: [微积分, 课程笔记]
draft: true
---

# **微积分：凹凸性、渐近线与曲率**

> 本篇整理自 Goodnotes《微积分》原第 86–88 页。日期导出 `微积分11.30.pdf` 和配套手稿 `note_cacu_13.pdf` 的第 1–3 页依次对应这三页。

## **1. 曲线的凹凸性与渐近线（原第 86 页）**

### **1.1 凹凸性判别**

按课堂与手稿记法，设函数 $f$ 在区间内二阶可导：

- 曲线在切线上方时称为**凹**，对应判定条件 $f''(x) > 0$；
- 曲线在切线下方时称为**凸**，对应判定条件 $f''(x) < 0$。

### **1.2 渐近线与斜渐近线**

- 渐近线与曲线**可以相交（碰到）**。
- **定义**：在指定的极限过程（$x \to \infty$ 或 $x \to$ 间断点）中，若曲线上的动点到某直线的距离 $d \to 0$，则该直线称为曲线的一条渐近线。
  - **注**：函数 $y = x + \sin x$ 没有渐近线。虽然直观上围绕直线 $y = x$ 振荡，但曲线到直线 $y = x$ 的距离 $d = \frac{|\sin x|}{\sqrt{2}}$ 在 $x \to \infty$ 时不趋于 $0$。

若渐近线方程为 $y = kx + b$，则称其为**斜渐近线**。设曲线上点 $(x, y)$ 到直线 $kx - y + b = 0$ 的距离为

$$
d = \frac{|kx - y + b|}{\sqrt{k^2 + 1}},
$$

（整理补明点到直线距离公式分母 $\sqrt{k^2+1}$，因 $\sqrt{k^2+1}$ 为正常数，极限为零与分子极限为零等价。）于是

$$
\begin{aligned}
\lim_{x\to\infty} d = 0
&\Longleftrightarrow \lim_{x\to\infty} |kx - y + b| = 0 \\
&\Longleftrightarrow \lim_{x\to\infty} \left|\left(k - \frac{y}{x}\right)x + b\right| = 0.
\end{aligned}
$$

由此可得斜率与截距：

$$
k = \lim_{x\to\infty} \frac{y}{x}, \qquad b = \lim_{x\to\infty} (y - kx),
$$

且上述两个极限必须**同时存在**（实际求解时分别考察 $x \to +\infty$ 与 $x \to -\infty$）。

- **垂直渐近线提醒**：不能仅凭分母为 $0$ 就判断存在垂直渐近线。例如

  $$
  f(x) = \frac{x^2 - 1}{x - 1},
  $$

  在 $x = 1$ 处虽然分母为 $0$，但 $\lim_{x\to 1} f(x) = 2$，$x = 1$ 为可去间断点，并非垂直渐近线。

## **2. 曲率及其计算公式（原第 87 页）**

### **2.1 曲率的定义**

设曲线上两点 $M$ 与 $N$ 处切线夹角（切线倾角变化量的大小，即转角）记为 $\theta$，弧 $\widehat{MN}$ 的长度为 $l$。

- 比值 $\frac{\theta}{l}$ 称为弧 $\widehat{MN}$ 的**平均曲率**，平均曲率越大表示曲线弯曲得越厉害。
- 若极限 $\lim_{l\to 0}\frac{\theta}{l}$ 存在，则称该极限值为曲线在点 $M$ 处的**曲率**，记为

  $$
  k = \lim_{l\to 0} \frac{\theta}{l}.
  $$

  曲率用来描述曲线在局部的弯曲程度。

常见情形：
- 半径为 $R$ 的圆上，转角 $\theta$ 对应的弧长 $l = R\theta$，故 $\frac{\theta}{l} = \frac{1}{R}$，圆上各点曲率恒为 $\frac{1}{R}$；半径越大，曲率越小。
- 直线的切线方向不变，故直线曲率为 $0$。

### **2.2 参数方程下的曲率推导**

> 整理说明：原稿此处小标题误写为“极坐标下的曲率”，实际所给方程、图示与推导均为参数方程下的曲率，已按数学内容修正。

设曲线由参数方程给出：

$$
\begin{cases}
x = x(t), \\
y = y(t),
\end{cases}
$$

取点 $M(x(t), y(t))$ 与邻近点 $N(x(t+\Delta t), y(t+\Delta t))$。设切线倾角为 $\alpha$，弧长函数为 $s(t)$（令弧 $\widehat{AN}$ 长为 $s(t+\Delta t)$），则

$$
\tan\alpha = \frac{dy}{dx} = \frac{y'(t)}{x'(t)}, \qquad \alpha = \arctan\frac{y'(t)}{x'(t)},
$$

$$
\theta = |\alpha(t+\Delta t) - \alpha(t)| = |\Delta\alpha|, \qquad l = |s(t+\Delta t) - s(t)| = |\Delta s|.
$$

因此

$$
k = \lim_{l\to 0}\frac{\theta}{l}
= \lim_{\Delta s \to 0}\left|\frac{\Delta\alpha}{\Delta s}\right|
= \left|\frac{d\alpha / dt}{ds / dt}\right|.
$$

分别求导得

$$
\frac{d\alpha}{dt}
= \frac{1}{1 + \left(\frac{y'}{x'}\right)^2} \cdot \frac{y''x' - x''y'}{x'^2}
= \frac{y''x' - x''y'}{x'^2 + y'^2},
\qquad
\frac{ds}{dt} = \sqrt{x'^2 + y'^2},
$$

代入即得参数方程的曲率公式：

$$
k = \frac{|y''x' - x''y'|}{(x'^2 + y'^2)^{\frac{3}{2}}}.
$$

## **3. 曲率公式总结与曲率圆（原第 88 页）**

### **3.1 常用曲率公式**

- 对于显函数 $y = f(x)$（取参数 $x = t$）：

  $$
  k = \frac{|y''|}{(1 + y'^2)^{\frac{3}{2}}}.
  $$

- 对于参数方程 $\begin{cases}x = x(t),\\ y = y(t)\end{cases}$：

  $$
  k = \frac{|y''x' - x''y'|}{(x'^2 + y'^2)^{\frac{3}{2}}}.
  $$

### **3.2 曲率圆、曲率中心与渐屈线**

设曲线 $y = f(x)$ 在点 $M(x_0, y_0)$ 处的曲率 $k \neq 0$。过点 $M$ 作曲线的法线，并在法线位于曲线**凹向**的那一侧取一点 $A(\xi, \eta)$，使 $|AM| = R = \frac{1}{k}$。以 $A$ 为圆心、$R$ 为半径作圆，称为曲线在点 $M$ 处的**曲率圆**。

曲率圆具有三条性质：
1. 过点 $M$，且在点 $M$ 处与曲线有相同的切线（公切线）；
2. 在点 $M$ 处与曲线具有相同的凹凸方向；
3. 在点 $M$ 处与曲线具有相同的曲率。

由 $A(\xi, \eta)$ 在法线上（整理补明法线条件 $\xi - x_0 = -y'(\eta - y_0)$）且 $|AM|^2 = R^2$，有

$$
(1 + y'^2)(\eta - y_0)^2 = \frac{(1 + y'^2)^3}{y''^2}
\implies (\eta - y_0)^2 = \frac{(1 + y'^2)^2}{y''^2},
$$

从而 $\eta - y_0 = \frac{1 + y'^2}{y''}$ 或 $\eta - y_0 = -\frac{1 + y'^2}{y''}$。因为曲率中心 $A$ 位于曲线凹向一侧，即 $y'' > 0$ 时 $\eta > y_0$、$y'' < 0$ 时 $\eta < y_0$，故 $\eta - y_0$ 与 $y''$ 恒同号，取正号分支即得**曲率中心坐标**（详细证明见教材 P179）：

$$
\begin{cases}
\xi = x - \dfrac{y'(1 + y'^2)}{y''}, \\[0.8em]
\eta = y + \dfrac{1 + y'^2}{y''}.
\end{cases}
$$

当点 $M$ 沿曲线 $C$ 运动时，曲率中心 $A$ 的轨迹 $G$ 称为曲线 $C$ 的**渐屈线**，而曲线 $C$ 称为曲线 $G$ 的**渐伸线**。

## **手写原稿**

[在本站阅读第 86–88 页手稿（共 3 页）](/notes/read/cacu_notes/cacu_hand_note/note_cacu_13/)
