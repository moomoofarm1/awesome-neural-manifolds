# Zermelo Navigation Problem in Geometry
# 几何学中的泽梅洛（Zermelo）导航问题

**Author / 作者：** Zdeněk Dušek

Institute of Technology and Business in České Budějovice, Faculty of Technology, Department of Informatics and Natural Sciences, Czech Republic  
捷克共和国布杰约维采技术与商业学院，技术学部，信息学与自然科学系

  
**DOI：** [10.17818/NM/2018/4SI.16](https://doi.org/10.17818/NM/2018/4SI.16)  
**UDK：** 514:656.61  
**Article type / 文章类型：** Preliminary communication / 初步研究报告  
**Paper accepted / 论文接受日期：** 28. 8. 2018 / 2018 年 8 月 28 日  
**Journal / 期刊：** *Naše more*, 65(4), 2018, pp. 250–253.

> 阅读说明：每个原文段落后紧接简体中文翻译，保持原文的章节和段落顺序。中文尽量使用容易理解的表达，同时保留必要的数学术语和公式。公式使用 LaTeX 格式，编号与原文一致；图注保留中英双语，原图请参照 PDF。参考文献保留原文，不翻译。

## Summary / 摘要

**English**

One of the long standing problems in navigation is explained and the mathematical formulation using Riemannian and Finsler geometry is introduced. Randers norms and Randers metrics used for the description of the influence of the wind or of the current on the cruising boat are explained. The explicit formulas relating the vector field representing the wind or the current with the corresponding Randers metric are given. Special situations with complete mathematical solution of the problem are mentioned, namely the case of the Riemannian manifold with constant sectional curvature, Finsler spaces with constant flag curvature, some special manifolds in dimension 3 and other. Some possibilities for different mathematical approach to the problem and also for further research are indicated.

**中文**

本文解释了导航领域一个长期存在的问题，并介绍如何用黎曼几何（Riemannian geometry）和芬斯勒几何（Finsler geometry）来建立这个问题的数学模型。文章解释了如何利用 Randers 范数和 Randers 度量描述风或水流对航行船只的影响，并给出明确的数学公式，将表示风或水流的向量场与相应的 Randers 度量联系起来。文章还介绍了几种已经获得完整数学解答的特殊情况，例如具有恒定截面曲率的黎曼流形、具有恒定旗曲率的芬斯勒空间，以及某些特殊的三维流形等。最后，文章指出了用其他数学方法处理这一问题的可能性，以及未来可以进一步研究的方向。

**KEY WORDS / 关键词**

- Riemannian manifold — 黎曼流形
- Finsler space — 芬斯勒空间
- Geodesic — 测地线
- Zermelo navigation problem — 泽梅洛导航问题

## 1. INTRODUCTION / 引言

**English**

It is well known that the shortest path in the Euclidean space $E^n$ with the standard norm, which induces the distance function, is the straight line. On the sphere $S^n$, again with the natural distance function induced by the norm defined on tangent vectors and inherited from the standard norm on the ambient space $E^{n+1}$, locally, the shortest path is a part of the main circle. On a general Riemannian manifold, this is the property of geodesic curves. However, in a more general context, the norm does not have to come from the Euclidean scalar product. In the more general setting, a Minkowski norm on a vector space is not symmetric, hence the length of a vector may be different than the length of the opposite vector. Consequently, in a Finsler space, the length of a curve travelled in one direction may be different than the length of the same trajectory travelled in the opposite direction. However, geodesics are still well defined as shortest curves connecting their points that are close enough.

**中文**

我们知道，在采用标准范数的欧几里得空间 $E^n$（即通常所说的欧氏空间）中，标准范数决定了如何计算距离，两点之间的最短路径是一条直线。在球面 $S^n$ 上，也可以定义一种自然的距离：先利用球面所在的外部欧氏空间 $E^{n+1}$ 的标准范数来计算切向量的长度，再由此定义球面上的距离。在局部范围内，球面上的最短路径是大圆的一段弧线。在一般的黎曼流形上，测地线也具有这种局部最短路径的性质。不过，在更一般的情况下，范数不一定由欧氏内积决定。向量空间中的闵可夫斯基范数（Minkowski norm）一般并不具有对称性，因此，一个向量的长度可能与其反方向向量的长度不同。这样一来，在芬斯勒空间中，沿着一条曲线正向移动所计算出的长度，可能与沿着同一条曲线反向移动所计算出的长度不同。尽管如此，我们仍然可以定义测地线：对于测地线上距离足够近的两个点，测地线就是连接这两个点的最短曲线。

**English**

Imagine a ship sailing in a sea without any current and without any wind. The situation can be well described by the tools of Riemannian geometry, where shortest curves (fastest trajectories) are geodesics. However, if a wind or a current is present, then obviously the time required to travel some distance in one direction is different than the time necessary to travel the same distance in the opposite direction. There are various geometrical techniques how to describe this situation. One of them is the mentioned Finsler geometry, where the wind or the current modify the Riemannian metric to a general Finsler metric. We shall introduce this description and some interesting related phenomena.

**中文**

想象一艘船在既没有水流也没有风的海面上航行。我们可以很好地用黎曼几何来描述这种情况，其中最短曲线（也就是耗时最少的航行路线）就是测地线。但是，如果存在风或水流，那么沿某个方向航行一段距离所需要的时间，显然可能与沿反方向航行同样距离所需要的时间不同。我们可以用多种几何方法来描述这种情况，其中一种就是前面提到的芬斯勒几何。在这种几何模型中，风或水流的影响会使原本的黎曼度量变成更一般的芬斯勒度量。接下来，我们将介绍这种描述方法，以及一些与之相关的有趣现象。

## 2. ELEMENTARY RIEMANNIAN AND FINSLER GEOMETRY / 黎曼几何与芬斯勒几何的基础知识

**English**

Let us recall that the Euclidean vector space is a vector space with a symmetric and positively definite bilinear form. This bilinear form induces the norm (length) of vectors by the formula

$$
|v|=\sqrt{g(v,v)}.\tag{1}
$$

**中文**

首先回顾一下：欧氏向量空间是一个具有对称、正定的双线性形式的向量空间。这个双线性形式可以理解为一种内积规则。通过下面的公式，它决定了向量的范数（即长度）：

$$
|v|=\sqrt{g(v,v)}.\qquad (1)
$$

这里，$v$ 是向量，$g(v,v)$ 是该向量与自身的内积。

**English**

Given a Riemannian manifold $(M,g)$ we have a bilinear form $g_x$ on the tangent space of each point $x$ of $M$. For example, let $(M,g)$ be the two-dimensional sphere in the three-dimensional space $E^3$. The tangent space at any point $x$ of $M$ is the tangent plane, as we naturally imagine it. Another example of a two-dimensional manifold is the torus.

**中文**

给定一个黎曼流形 $(M,g)$，在流形 $M$ 的每一个点 $x$ 的切空间上，都有一个双线性形式 $g_x$。例如，假设 $(M,g)$ 是三维欧氏空间 $E^3$ 中的一个二维球面。那么，球面上任意一点 $x$ 的切空间，就是我们通常所理解的、在这一点与球面相切的平面。另一个二维流形的例子是环面，也就是类似甜甜圈表面的形状。

*Figure 1. The tangent plane of the sphere and the tangent plane of the torus at a point. Source: author.*

*图 1. 球面上一点的切平面，以及环面上一点的切平面。来源：作者。*

**English**

The bilinear form $g_x$ is the restriction of the ordinary scalar product defined on the Euclidean space $E^3$ to this tangent plane. The induced lengths of vectors in these tangent planes are, in this situation, also the ordinary lengths as we naturally imagine it.

**中文**

双线性形式 $g_x$，就是把三维欧氏空间 $E^3$ 中通常使用的内积限制在这个切平面上。在这种情况下，利用这个内积计算切平面中的向量长度，得到的也就是我们平常所理解的普通长度。

**English**

Now, let us consider a curve $\gamma(t)$ in the Riemannian manifold defined on the interval $(a,b)$. At each point $x$ on the curve, there is the bilinear form $g_x$ on the tangent space of the manifold $M$ at $x$. This bilinear form gives the length of the tangent vector $\gamma'(t)$ at the point $\gamma(t)$. We naturally define the length of the curve as the integral of lengths of tangent vectors along this curve, hence

$$
L(\gamma)=\int_a^b |\gamma'(t)|\,dt.\tag{2}
$$

**中文**

现在，考虑黎曼流形中的一条曲线 $\gamma(t)$，其中参数 $t$ 的取值范围是 $(a,b)$。曲线上的每一个点 $x$，都有一个定义在该点切空间上的双线性形式 $g_x$。利用它，我们可以计算曲线在位置 $\gamma(t)$ 处的切向量 $\gamma'(t)$ 的长度。自然地，我们可以把整条曲线的长度定义为沿曲线对这些切向量的长度做积分，也就是把每一小段的长度累加起来。因此：

$$
L(\gamma)=\int_a^b |\gamma'(t)|\,dt.\qquad (2)
$$

**English**

This integral does not depend on the parametrization of the curve. If we reparametrize the curve in a way that the norm of the tangent vector is equal to one, then $L(\gamma)=b-a$ and the length of the curve is the time necessary for traveling along the curve with the unit speed. Using the length of curves, we can define the distance of two points $x$ and $y$ of $M$ as the infimum of lengths of all curves connecting and $y$. For any two points $x$ and $y$ in a Riemannian manifold, the distance from $x$ to $y$ is the same as the distance from $y$ to $x$.

**中文**

这个积分的结果不取决于我们怎样给曲线设置参数。如果我们重新设置曲线的参数，使得切向量的范数始终等于 1，也就是以单位速度沿曲线移动，那么曲线长度就是 $L(\gamma)=b-a$。此时，曲线的长度等于以单位速度走完整条曲线所需要的时间。有了曲线长度的定义，我们就可以定义流形 $M$ 上两点 $x$ 和 $y$ 之间的距离：考虑连接这两点的所有可能曲线，取这些曲线长度的下确界（可以直观地理解为所有可能路径长度能够达到或无限接近的最小值）。在黎曼流形上，对于任意两个点 $x$ 和 $y$，从 $x$ 到 $y$ 的距离等于从 $y$ 到 $x$ 的距离。

**English**

Geodesics in the Riemannian manifold $(M,g)$ are curves which are extremals of the length functional and they are the best possible analogues of lines in the Euclidean space. The important property of a geodesic $\gamma$ is that for any two points on $\gamma$ which are close enough, $\gamma$ is the shortest curve connecting these two points. Hence, the distance of these two points is realized by this geodesic $\gamma$. Geodesics are obtained as solutions of a system of differential equations. Another important property is that, given a point $x$ in $M$ and a tangent vector $v$ in the tangent space of $M$ at $x$, there exist a unique local geodesic $\gamma(t)$ such that $\gamma(0)=x$ and $\gamma'(0)=v$ in other words, the position at the beginning is $x$ and the velocity at the beginning is $v$. If the Riemannian manifold $(M,g)$ is complete, then for any $x$ of $M$ there is a neighbourhood $U$ of $x$ such that any point $y$ of $U$ can be joined with $x$ by the unique minimizing geodesic lying in $U$. In the Euclidean space with the standard norm, geodesics are the straight lines. In the sphere with the natural Riemannian metric, geodesics are the main circles. The above mentioned properties of geodesics allow us to consider geodesics as the most natural trajectories in general Riemannian manifolds.

**中文**

在黎曼流形 $(M,g)$ 中，测地线是使长度泛函取得驻值的曲线。长度泛函就是一种以整条曲线作为输入、以曲线长度作为输出的函数。测地线可以看作欧氏空间中直线的最佳推广。测地线 $\gamma$ 的一个重要性质是：对于这条测地线上足够接近的任意两个点，连接它们的这一段测地线就是最短曲线。因此，两点之间的距离恰好等于这一段测地线的长度。我们可以通过求解一组微分方程得到测地线。它还有另一个重要性质：如果给定流形 $M$ 上的一个点 $x$，以及这一点切空间中的一个切向量 $v$，那么在局部范围内，存在唯一一条测地线 $\gamma(t)$，满足 $\gamma(0)=x$ 和 $\gamma'(0)=v$。换句话说，初始位置是 $x$，初始速度是 $v$。如果黎曼流形 $(M,g)$ 是完备的，那么对于流形上的任意一点 $x$，都存在一个邻域 $U$（即该点周围的某个范围），使得这个邻域中的任意一点 $y$ 都可以通过一条完全位于 $U$ 内的、唯一的最短测地线与 $x$ 相连。在采用标准范数的欧氏空间中，测地线是直线；在采用自然黎曼度量的球面上，测地线是大圆。由于测地线具有这些性质，我们可以把它看作一般黎曼流形中最自然的运动轨迹。

*Figure 2. Some lines in the tangent space and corresponding geodesics in the sphere. Source: author.*

*图 2. 切空间中的若干直线，以及球面上相应的测地线。来源：作者。*

**English**

A generalization of the Euclidean space is the Minkowski space, which is a vector space equipped with a norm function $F$. Of course, $F$ may be the above norm induced by the scalar product, but there are more general norms. It is natural to require that the norm is positively homogeneous and strictly convex. Simplest examples are Randers norms, which are determined by a symmetric positively definite bilinear form $a$ and a one-form $b$ whose length with respect to $a$ is smaller than one. For any vector $v$, its norm is given by the formula

$$
F(v)=\sqrt{a(v,v)}+b(v).\tag{3}
$$

**中文**

闵可夫斯基空间（Minkowski space）是欧氏空间的一种推广，它是一个配备了范数函数 $F$ 的向量空间。当然，$F$ 可以是前面介绍的由内积决定的范数，但也可以是更一般的范数。我们自然地要求这个范数满足正齐次性和严格凸性。正齐次性意味着，如果一个向量被乘以一个正数，那么它的范数也按相同的比例增加；严格凸性则是对范数单位球的形状提出的要求。最简单的例子之一是 Randers 范数。它由两个部分决定：一个对称、正定的双线性形式 $a$，以及一个一形式（one-form）$b$，其中 $b$ 在 $a$ 所决定的度量下的长度必须小于 1。一形式可以理解为一种把向量线性地转换为数值的函数。对于任意向量 $v$，其范数由以下公式给出：

$$
F(v)=\sqrt{a(v,v)}+b(v).\qquad (3)
$$

**English**

The set of unit vectors with respect to a Randers norm is not the circle anymore (or the sphere, in general), but the ellipse (or ellipsoid, in general) which is not centered at the origin. Because the norm of the one-form $b$ with respect to the bilinear form $a$ is smaller than one, the origin $o$ of the vector space is inside this ellipse. For example, if $a$ is the standard bilinear form in dimension 2 with components given by the unit matrix and $b$ is the one form such that $b_1=0$ and $b_2=\frac12$, then the ellipse of unit vectors is indicated on the picture below.

**中文**

如果使用 Randers 范数，所有范数等于 1 的向量的端点所组成的形状，就不再是通常的圆（在更高维的情况下是球面），而是一个中心不在原点的椭圆（更一般地说，是椭球面）。由于一形式 $b$ 在双线性形式 $a$ 所决定的度量下的范数小于 1，向量空间的原点 $o$ 一定在这个椭圆内部。例如，假设 $a$ 是二维空间中的标准双线性形式，其矩阵是单位矩阵，并且一形式 $b$ 的两个分量分别为 $b_1=0$ 和 $b_2=\frac12$，那么所有范数为 1 的向量就会形成下图所示的椭圆。

*Figure 3. Unit vectors with respect to a Randers norm. Source: author.*

*图 3. Randers 范数下的单位向量。来源：作者。*

**English**

Now, a Finsler space $(M,F)$ is a smooth manifold $M$ and the Finsler function $F$, which gives a Minkowski norm on the tangent space at any point $x$ of $M$. If these Minkowski norms are Randers norms, the Finsler space $(M,F)$ is called Randers space. In the similar way as for the Riemannian manifold, in the Finsler space $(M,F)$, we naturally define the length of a curve $\sigma$ defined on the interval $(a,b)$ as the integral of norms of tangent vectors $\sigma'(t)$ at points $\sigma(t)$ along this curve, hence

$$
L(\sigma)=\int_a^b F(\sigma(t),\sigma'(t))\,dt.\tag{4}
$$

**中文**

芬斯勒空间 $(M,F)$ 由一个光滑流形 $M$ 和一个芬斯勒函数 $F$ 组成。对于流形 $M$ 上的任意一点 $x$，函数 $F$ 都在该点的切空间上定义了一个闵可夫斯基范数。如果这些闵可夫斯基范数都是 Randers 范数，那么这个芬斯勒空间 $(M,F)$ 就被称为 Randers 空间。和黎曼流形的情况类似，在芬斯勒空间 $(M,F)$ 中，我们可以自然地定义一条曲线 $\sigma$ 的长度。假设参数的取值范围是 $(a,b)$，那么曲线长度就是沿着曲线，对每个位置 $\sigma(t)$ 的切向量 $\sigma'(t)$ 的范数做积分。因此：

$$
L(\sigma)=\int_a^b F(\sigma(t),\sigma'(t))\,dt.\qquad (4)
$$

**English**

However, in a Finsler space $(M,F)$, there are strong differences compared with a Riemannian manifold $(M,g)$. First, the Minkowski norm is not symmetric in general and hence $F(v)\neq F(-v)$ in general. Because of this, the length of a curve $\sigma$ travelled in one direction may be different that the length of the same trajectory travelled in the opposite direction. Also a curve may be a geodesic if we parametrize it in one direction and the same trajectory may not be a geodesic if we parametrize it in the opposite direction. But it remains true in the complete Finsler space $(M,F)$ that for any $x$ of $M$ there exist a neighbourhood $U$ of $x$ such that any $y$ of $U$ can be joined with $x$ by the unique minimizing geodesic lying in $U$. See for example the monographs [5] by D. Bao, S.S. Chern and Z. Shen or [7] by S. Deng for more details about Finsler geometry.

**中文**

然而，与黎曼流形 $(M,g)$ 相比，芬斯勒空间 $(M,F)$ 存在很大的区别。首先，闵可夫斯基范数通常不是对称的，因此一般来说，$F(v)\neq F(-v)$。也就是说，一个向量的范数可能不等于其反方向向量的范数。因此，沿着一条曲线 $\sigma$ 正向移动时计算出的长度，可能与沿着同一条曲线反向移动时计算出的长度不同。另外，如果我们按某个方向给一条曲线设置参数，它可能是一条测地线；但如果按反方向给同一条曲线设置参数，它就可能不再是测地线。不过，在完备的芬斯勒空间 $(M,F)$ 中，下面的性质仍然成立：对于流形 $M$ 上的任意一点 $x$，都存在一个邻域 $U$，使得邻域中的任意一点 $y$ 都可以通过一条完全位于 $U$ 内的、唯一的最短测地线与 $x$ 相连。有关芬斯勒几何的更多细节，可以参阅 D. Bao、S.S. Chern 和 Z. Shen 的专著 [5]，或者 S. Deng 的专著 [7]。

## 3. NAVIGATION DATA AND RELATED RANDERS METRIC / 导航数据及其对应的 Randers 度量

**English**

Let us now return to the real problem of the ship on the sea. In the simplest case, the surface of the sea can be considered to be the two-dimensional space $E^2$ equipped with the standard norm as in the Introduction. In the more general case, the sea can be modelled by the two-dimensional sphere with the natural Riemannian metric. However, in full mathematical generality, the sea can be any Riemannian manifold of arbitrary dimension. The possible tracks of the ship are curves on the manifold and it is natural to aim at the destination in the shortest possible time. To measure the length of particular trajectories, or the time necessary for travelling these particular trajectories, respectively, we use the Riemannian metric $h$ on $M$ and the integral above. Naturally, the curves of interest are geodesics with respect to this metric.

**中文**

现在，让我们回到船只在海面上航行的实际问题。最简单的情况下，可以把海面看成一个采用标准范数的二维欧氏空间 $E^2$，就像引言中所介绍的那样。在更一般的情况下，可以用一个采用自然黎曼度量的二维球面来模拟海面。不过，如果从最一般的数学角度来看，海面可以被抽象成任意维度的黎曼流形。船只可能经过的路线，就是这个流形上的各种曲线。我们的自然目标是尽可能快地到达目的地。为了计算某条具体路线的长度，或者走完这条路线所需要的时间，我们可以使用流形 $M$ 上的黎曼度量 $h$ 以及前面介绍的积分公式。自然地，我们所关心的曲线就是在这个度量下的测地线。

**English**

Now consider the same situation with the wind or with the current. This problem was originally formulated by Zermelo in [16] for the manifold $M=E^2$ and later it was generalized for arbitrary manifold $M$. See also the book [6] by C. Carathéodory for a modern formulation using partial differential equations and the corresponding variational problems. The direction and the strength of the wind or of the current are represented by the vector $W_x$ at each point of the sea. We assume that the wind is not too strong, more precisely, at any point $x$, it holds $h(W_x,W_x)<1$. We further assume that the wind is not changing in time, however, at different points it may have different strength and different direction. At any point $x$ of the manifold $M$, the wind or the current is represented by the vector from the tangent space at $x$. We shall consider just one point and its tangent space, which is the Euclidean space. The wind at this point is represented by just one vector $W$. If a ship is navigated to go in direction of a vector $v$ (representing the velocity, which has the direction and the value), the real direction of the ship is $v+W$. Hence, $v+W$ is the real movement of the ship in the unit time. The Riemannian metric $h$ (which gives the scalar product $h_x$ and consequently the norm at each point $x$ of $M$) and the vector field $W$ (which gives the vector $W_x$ at each point $x$ of $M$) are called Zermelo navigation data.

**中文**

现在，考虑同样的航行问题，但加入风或水流的影响。泽梅洛（Zermelo）最早在文献 [16] 中针对二维欧氏空间 $M=E^2$ 提出了这一问题，后来这一问题被推广到了任意流形 $M$。C. Carathéodory 的著作 [6] 还介绍了用偏微分方程和相应的变分问题来建立这一数学模型的现代方法。我们用海面上每个点处的向量 $W_x$ 表示该处风或水流的方向和强度。我们假设风力不会太强，更准确地说，在任意一点 $x$ 都满足 $h(W_x,W_x)<1$。我们还假设风不随时间变化，但在不同的空间位置，风的强度和方向可以不同。在流形 $M$ 的任意一点 $x$，风或水流都可以用该点切空间中的一个向量来表示。现在，我们只考虑一个点及其切空间，这个切空间是欧氏空间。该点的风可以用一个向量 $W$ 表示。如果船只按照向量 $v$ 所表示的方向和速度航行（速度向量同时具有方向和大小），那么船只实际的运动向量就是 $v+W$。因此，$v+W$ 代表船只在单位时间内实际发生的位移。黎曼度量 $h$ 与向量场 $W$ 一起被称为泽梅洛导航数据（Zermelo navigation data）。其中，$h$ 在流形 $M$ 的每个点 $x$ 上定义内积 $h_x$，进而定义该点的向量范数；而向量场 $W$ 为每个点 $x$ 指定一个风或水流向量 $W_x$。

*Figure 4. Distance travelled in unit time with the influence of $W$. Source: author.*

*图 4. 在向量场 $W$ 的影响下，单位时间内能够航行的距离。来源：作者。*

**English**

We are going to show that the navigation data (a Riemannian metric $h$ and a vector field $W$) determine a unique Randers metric $F$. The details can be found for example in the paper [3] by D. Bao, C. Robles and Z. Shen or the paper [13] by C. Robles. We shall work locally on a neighbourhood of a point $x$ of $M$. The components of the Riemannian metric $h$ with respect to some coordinate system are $h_{ij}$ and the components of the vector field $W$ are $W^j$. We further denote by $\lambda$ the function

$$
\lambda=1-|W|^2=1-h_{ij}W^iW^j.\tag{5}
$$

and we denote by $W_i$ the components of the dual one-forms, hence $W_i=h_{ij}W^j$. Then the functions

$$
a_{ij}=\frac{h_{ij}}{\lambda}+\frac{W_i}{\lambda}\cdot\frac{W_j}{\lambda}\tag{6}
$$

are components of the symmetric bilinear form $a$ and functions

$$
b_i=-\frac{W_i}{\lambda}\tag{7}
$$

are components of the one-form $b$. Using these forms, we obtain a Randers norm $F$, by the formula

$$
F(v)=\sqrt{a(v,v)}+b(v)\tag{8}
$$

which holds for arbitrary vector $v$. From the assumption $h(W,W)<1$, we obtain the necessary property $a(b,b)<1$. The relation of the most effective trajectories on the original Riemannian manifold $(M,h)$ under the influence of the wind or the current $W$ with geodesics of the Randers norm $F$ was investigated in several works, originally for the Riemannian manifold $M=E^2$ and later in full generality. It was proved by Z. Shen in the paper [14] that the most effective trajectories on $(M,h)$ under the influence of the wind or the current $W$ are geodesics of the Randers metric $F$ constructed above.

**中文**

接下来，我们将说明，导航数据（即黎曼度量 $h$ 和向量场 $W$）能够唯一地决定一个 Randers 度量 $F$。有关详细推导，可以参阅 D. Bao、C. Robles 和 Z. Shen 的论文 [3]，或者 C. Robles 的论文 [13]。我们只考虑流形 $M$ 上某个点 $x$ 附近的局部范围。在某个坐标系中，用 $h_{ij}$ 表示黎曼度量 $h$ 的各个分量，用 $W^j$ 表示向量场 $W$ 的各个分量。进一步，我们定义函数 $\lambda$：

$$
\lambda=1-|W|^2=1-h_{ij}W^iW^j.\qquad (5)
$$

我们再用 $W_i$ 表示与向量 $W$ 对偶的一形式的各个分量，因此 $W_i=h_{ij}W^j$。接着，用以下公式计算：

$$
a_{ij}=\frac{h_{ij}}{\lambda}+\frac{W_i}{\lambda}\cdot\frac{W_j}{\lambda}.\qquad (6)
$$

这里的 $a_{ij}$ 就是对称双线性形式 $a$ 的各个分量。我们再用下面的公式计算：

$$
b_i=-\frac{W_i}{\lambda}.\qquad (7)
$$

这里的 $b_i$ 就是一形式 $b$ 的各个分量。利用这两个形式，我们就可以通过下面的公式得到 Randers 范数 $F$：

$$
F(v)=\sqrt{a(v,v)}+b(v).\qquad (8)
$$

这个公式适用于任意向量 $v$。由之前的假设 $h(W,W)<1$，可以得到 Randers 范数所需要的条件 $a(b,b)<1$（即 $b$ 在 $a$ 所决定的度量下的长度小于 1）。许多研究都探讨了这样一种关系：在原来的黎曼流形 $(M,h)$ 上，受到风或水流 $W$ 影响时，耗时最少的运动轨迹，与 Randers 范数 $F$ 下的测地线之间有什么联系。最初，研究者只考虑二维欧氏空间 $M=E^2$，后来这一研究被推广到了最一般的情况。Z. Shen 在论文 [14] 中证明，在黎曼流形 $(M,h)$ 上受到风或水流 $W$ 影响时，耗时最少的运动轨迹，就是按照上述方法构造出来的 Randers 度量 $F$ 下的测地线。

**English**

It is also interesting to consider the inverse problem, namely start with a Randers metric $F$ and construct a Riemannian metric $h$ and the wind $W$ such that geodesics of $F$ are the effective trajectories on the Riemannian manifold $(M,h)$ under the influence of $W$. To this account, denote by $a_{ij}$ and $b_i$ the components of the Randers metric $F$. Denote by $a^{ij}$ the inverse matrix to $a_{ij}$ and by $b_i$ the components of the dual forms, namely $b^j=a^{jk}b_k$ and put

$$
\varepsilon=1-a^{jk}b_jb_k.\tag{9}
$$

Now put

$$
h_{ij}=\varepsilon(a_{ij}-b_ib_j)\tag{10}
$$

and

$$
W^j=-\frac{b^j}{\varepsilon}.\tag{11}
$$

**中文**

反过来考虑这个问题也很有意思：如果一开始给定的是 Randers 度量 $F$，我们能否反推出一个黎曼度量 $h$ 和一个表示风的向量场 $W$，使得 $F$ 下的测地线，恰好就是在黎曼流形 $(M,h)$ 上受到 $W$ 影响时的最有效运动轨迹呢？为此，用 $a_{ij}$ 和 $b_i$ 表示 Randers 度量 $F$ 的各个分量。用 $a^{ij}$ 表示矩阵 $a_{ij}$ 的逆矩阵，并利用 $b^j=a^{jk}b_k$ 计算与 $b$ 对偶的向量的各个分量。接着，定义：

$$
\varepsilon=1-a^{jk}b_jb_k.\qquad (9)
$$

然后，用下面的公式计算黎曼度量 $h$ 的各个分量：

$$
h_{ij}=\varepsilon(a_{ij}-b_ib_j).\qquad (10)
$$

再用下面的公式计算向量场 $W$ 的各个分量：

$$
W^j=-\frac{b^j}{\varepsilon}.\qquad (11)
$$

**English**

We have obtained the components of the Riemannian metric $h$ and the components of the vector field $W$. Now, the assumption $a(b,b)<1$ implies $h(W,W)<1$. It can be checked by the direct calculations that the application of the procedure above to the pair $(h,W)$ gives back the original Randers norm $F$.

**中文**

这样，我们就得到了黎曼度量 $h$ 和向量场 $W$ 的各个分量。现在，根据假设 $a(b,b)<1$，可以推出 $h(W,W)<1$。通过直接进行数学计算可以验证，如果把刚刚得到的 $(h,W)$ 再代入前面介绍的、从导航数据构造 Randers 范数的方法中，就会重新得到最初给定的 Randers 范数 $F$。

**English**

We can conclude that the formulation of the problem using the Randers norm $F$ or using the Riemannian metric $h$ and the vector field $W$ are equivalent. For more details about this relation, see for example the paper [4] by D. Bao and C. Robles.

**中文**

因此，我们可以得出结论：使用 Randers 范数 $F$ 来描述这一问题，与使用黎曼度量 $h$ 加上向量场 $W$ 来描述同一个问题，在数学上是等价的。关于这一关系的更多细节，可以参阅 D. Bao 和 C. Robles 的论文 [4]。

## 4. SPECIAL SITUATIONS / 特殊情况

**English**

In mathematics and applications, the objects with many symmetries attract much attention. In the case of Riemannian geometry, these are Riemannian manifolds with constant sectional curvature, namely the Euclidean plane, the sphere and the hyperbolic space (any of these, in arbitrary dimension). Geodesics in these spaces are easily described. In the Euclidean plane they are straight lines, in the sphere they are the main circles. In the hyperbolic space the description depends on the model. The generalization of manifolds of constant sectional curvature to Finsler geometry are Finsler spaces with constant flag curvature, see for example [4] for details.

**中文**

在数学及其应用领域，具有较多对称性的数学对象往往受到很多关注。在黎曼几何中，这类对象包括具有恒定截面曲率的黎曼流形，例如欧氏平面、球面和双曲空间（这些空间都可以推广到任意适用的维度）。在这些空间中，测地线比较容易描述。在欧氏平面中，测地线是直线；在球面上，测地线是大圆；而在双曲空间中，测地线的具体描述取决于所使用的模型。如果将具有恒定截面曲率的流形推广到芬斯勒几何中，那么对应的就是具有恒定旗曲率（flag curvature）的芬斯勒空间。有关细节，可以参阅文献 [4]。

**English**

In the paper [13], the relation of the Randers metrics which arise from the Zermelo navigation data $(M,h,W)$, where the vector field $W$ is an infinitesimal homothety were studied and geodesics of these Randers metrics were described. If, moreover, the Riemannian manifold $(M,g)$ has constant curvature, it was proved in [3] that the Randers metric obtained this way has constant flag curvature. Conversely, any Randers metric with constant flag curvature arise as the solution of Zermelo navigation problem on the Riemannian manifold $(M,g)$ with the influence of an infinitesimal homothety $W$. As a corollary, the trajectories of the Zermelo navigation problem in this situation are described.

**中文**

文献 [13] 研究了一类由泽梅洛导航数据 $(M,h,W)$ 产生的 Randers 度量，其中向量场 $W$ 是一种无穷小位似变换（infinitesimal homothety，即它所产生的局部流会按统一的比例改变度量）。该文献还描述了这些 Randers 度量下的测地线。如果进一步假设黎曼流形 $(M,g)$ 具有恒定曲率，那么文献 [3] 已经证明，以这种方式得到的 Randers 度量具有恒定旗曲率。反过来，任何具有恒定旗曲率的 Randers 度量，都可以看作这样一个泽梅洛导航问题的解：在黎曼流形 $(M,g)$ 上，受到一个无穷小位似向量场 $W$ 的影响。由此，可以进一步描述这种情况下泽梅洛导航问题的运动轨迹。

**English**

Other special situations have recently been studied. For example, Zermelo navigation problem on special manifolds in dimension 3 and simulations in this situation were presented by p. Kopacz in [8]. Zermelo navigation problem on manifolds with special metrics was investigated for example in recent papers [1] and [2] by N. Aldea and P. Kopacz. It is also possible to study the problem using the calculus of variations, see for example the paper [10] by E. J. McShane. We mention also a recent paper [12] by R. Paláček and O. Krupková with the approach using the Euler-Lagrange equations and simple simulations. For other aspects of the Zermelo problem related to variational geometry see the recent paper [15] by Z. Urban and D. Krupka. The numerical approach to the Zermelo navigation problem using mathematical software was presented for example in the paper [11] by M. Mureşan. For possible generalizations of the problem, with fixed or moving obstacles, see the paper [9] by B. Li, Ch. Xu, K. L. Teo and J. Chu.

**中文**

近年来（截至本文发表时），研究者还研究了其他特殊情况。例如，P. Kopacz 在文献 [8] 中介绍了特殊三维流形上的泽梅洛导航问题，并进行了相应的模拟。N. Aldea 和 P. Kopacz 在文献 [1] 和 [2] 中研究了具有特殊度量的流形上的泽梅洛导航问题。我们也可以利用变分法（calculus of variations）来研究这一问题，例如 E. J. McShane 的论文 [10]。R. Paláček 和 O. Krupková 的论文 [12] 则使用欧拉–拉格朗日方程（Euler–Lagrange equations）来处理这一问题，并进行了简单的模拟。关于泽梅洛问题与变分几何有关的其他方面，可以参阅 Z. Urban 和 D. Krupka 的论文 [15]。M. Mureşan 在论文 [11] 中介绍了如何使用数学软件，通过数值计算的方法研究泽梅洛导航问题。如果想进一步推广这一问题，例如考虑存在固定障碍物或移动障碍物的情况，则可以参阅 B. Li、Ch. Xu、K. L. Teo 和 J. Chu 的论文 [9]。

## 5. CONCLUSION / 结论

**English**

The mathematical formulation of the Zermelo navigation problem using Riemannian and Finsler geometry was introduced. Some basic ideas were illustrated and important relations were given. Some special situations with the complete solution of the problem were mentioned. The research in other special situations and other possible ways of the description of the problem were indicated. The potential for further study is huge, because the problem is too complex to be solved explicitly in full generality.

**中文**

本文介绍了如何利用黎曼几何和芬斯勒几何来建立泽梅洛导航问题的数学模型，解释了其中的一些基本思想，并给出了重要的数学关系。文章还介绍了几种已经获得完整解答的特殊情况，同时指出了其他特殊情况的研究，以及使用其他方式描述这一问题的可能性。由于泽梅洛导航问题非常复杂，在最一般的情况下难以得到明确的解析解，因此这一领域仍然具有很大的进一步研究空间。

## REFERENCES / 参考文献（原文保留）

[1] Aldea, N., Kopacz, P. Generalized Zermelo navigation on Hermitian manifolds under mild wind, Differ. Geom. Appl., 2017, Vol. 54, pp. 325-343. https://doi.org/10.1016/j.difgeo.2017.05.007

[2] Aldea, N., Kopacz, P. Generalized Zermelo navigation on Hermitian manifolds with a critical wind, Results in Math., 2017, Vol. 72, pp. 2165-2180. https://doi.org/10.1007/s00025-017-0757-6

[3] Bao, D., Robles, C., Shen, Z. Zermelo navigation on Riemannian manifolds, J. Differ. Geom., 2004, Vol. 66, pp. 377-435. https://doi.org/10.4310/jdg/1098137838

[4] Bao, D., Robles, C. Ricci and flag curvatures in Finsler geometry, in: Some Perspectives of Finsler Geometry, MSRI Publications 50, Cambridge University Press, 2004.

[5] Bao, D., Chern, S.S., Shen, Z. An introduction to Riemann-Finsler geometry, Springer Science+Business Media, New York, 2000.

[6] Carathéodory, C. Calculus of Variations and Partial Differential Equations of the First Order, AMS Chelsea Publishing, 1999.

[7] Deng, S. Homogeneous Finsler spaces, Springer Science+Business Media, New York, 2012.

[8] Kopacz, P. Simulation of Zermelo Navitation on Riemannian Manifolds for dim(RxM)=3, In: Navigational Problems – Marine Navigation and Safety of Sea Transportation, 2013, A Balkema Book, CRC Press, Taylor & Francis Group, Boca Raton – London – New York – Leiden, A. Weintrit, Ed., pp. 333-337.

[9] Li, B., Xu, Ch., Teo, K. L., Chu, J. Time optimal Zermelo’s navigation problem with moving and fixed obstacles, Applied Mathematics and Computation, 2013, Vol. 224, No. 1, pp. 866-875. https://doi.org/10.1016/j.amc.2013.08.092

[10] McShane, E. J. A Navigation Problem in the Calculus of Variations, American Journal of Mathematics, 1937, Vol. 59, No. 2, pp. 327-334. https://doi.org/10.2307/2371415

[11] Mureşan, M. On Zermelo’s navigation problem with Mathematica, Journal of Applied Functional Analysis, 2014, Vol. 9, No. 3-4, pp. 349-355.

[12] Paláček, R., Krupková, O. On the Zermelo problem in Riemannian manifolds, Balkan Journal of Geometry and Its Applications, 2012, Vol. 17, pp. 77-81.

[13] Robles, C. Geodesics in Randers spaces of constant curvature, Trans. Am. Math. Soc., 2007, Vol. 359, pp. 1633-1651. https://doi.org/10.1090/S0002-9947-06-04051-7

[14] Shen, Z. Finsler metrics with K=0 and S=0, Canadian J. Math., 2003, Vol. 55, pp. 112-132. https://doi.org/10.4153/CJM-2003-005-6

[15] Urban, Z., Krupka, D. The Zermelo conditions and higher order homogeneous functions, Publ. Math. Debrecen, 2013, Vol. 82, pp. 59-76. https://doi.org/10.5486/PMD.2013.5265

[16] Zermelo, E. Űber das Navigationsproblem bei ruhender oder veränderlicher Windverteilung, Z. Angew. Math. Mech., 1931, Vol. 11, pp. 114-124. https://doi.org/10.1002/zamm.19310110205

---

**译注（非原文）：** 英文保留原文措辞，包括少数明显的拼写、语法和符号问题；仅调整断行、公式排版等格式。第二节关于距离定义的英文原文在 “connecting and y” 处漏写了 $x$，中文按上下文译为连接 $x$ 和 $y$。第三节反向推导段落原文把对偶分量写为 $b_i$，但随后公式使用 $b^j=a^{jk}b_k$，中文按公式解释为对偶向量的分量。中文中的少量术语解释是为方便阅读而增加的直观解释，不属于英文原文中的额外结论。公式中的 $a(b,b)$ 保留原文记法，表示一形式 $b$ 的对偶度量平方范数。第四节的 $(M,g)$ 同样保留原文记法。
