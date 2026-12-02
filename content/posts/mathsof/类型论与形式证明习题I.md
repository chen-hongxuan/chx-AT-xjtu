---
title: "类型论与形式证明习题I"
date: 2026-12-02T00:00:00+08:00
tags:
  - TypeThry
math: true
draft: false
---

## Chapter 1 - Untyped lambda calculus

习题编号对应 *Type Theory and Formal Proof: An Introduction* 第一章.

以下用 $\to_\beta$ 表示单步收缩, $\twoheadrightarrow_\beta$ 表示零步或多步收缩, $=_\beta$ 表示 $\beta$-可转换, $\equiv$ 表示模 $\alpha$-等价的语法相同. 涉及代换时默认先对束缚变量进行必要的改名, 避免变量捕获.

#### 1.1

(a)
$$
\lambda x.(xzy)(xx)\equiv\lambda x.xzy(xx).
$$

(b)
$$
(\lambda xyz.z(xyz))(\lambda u.u).
$$

#### 1.2

(a) yes.

(b) no.

(c) no.

#### 1.3

略.

#### 1.4 ~ 1.7

略.

#### 1.8

我们有
$$
(\lambda x.xx)y\to_\beta yy,
$$
以及
$$
(\lambda xy.yx)xx
\to_\beta(\lambda y.yx)x
\to_\beta xx.
$$

而 $yy$ 和 $xx$ 均为 $\beta$-nf, 且 $yy\not\equiv xx$. 如果原来的两个项 $\beta$-可转换, 那么由 CR 及正规式的唯一性, 它们应有相同的正规式, 矛盾. 因此
$$
(\lambda x.xx)y\ne_\beta(\lambda xy.yx)xx.
$$

#### 1.9

记
$$
\mathrm{K}:=\lambda xy.x,\qquad
\mathrm{S}:=\lambda xyz.xz(yz),\qquad
\mathrm{I}:=\lambda x.x.
$$

(a)
$$
\mathrm{K}PQ
\equiv(\mathrm{K}P)Q
\to_\beta(\lambda y.P)Q
\to_\beta P.
$$

对于 $\mathrm{S}$ 同理, 有
$$
\begin{aligned}
\mathrm{S}PQR
&\equiv((\mathrm{S}P)Q)R\\
&\to_\beta(\lambda yz.Pz(yz))QR\\
&\to_\beta(\lambda z.Pz(Qz))R\\
&\to_\beta PR(QR).
\end{aligned}
$$

(b)
$$
\mathrm{S}\mathrm{K}\mathrm{K}
\twoheadrightarrow_\beta\lambda z.\mathrm{K}z(\mathrm{K}z)
\twoheadrightarrow_\beta\lambda z.z
\equiv\mathrm{I}.
$$

(c) 令 $\mathrm{B}:=\mathrm{S}(\mathrm{K}\mathrm{S})\mathrm{K}$, 则
$$
\begin{aligned}
\mathrm{B}UVW
&\equiv\mathrm{S}(\mathrm{K}\mathrm{S})\mathrm{K}UVW\\
&\twoheadrightarrow_\beta(\mathrm{K}\mathrm{S})U(\mathrm{K}U)VW\\
&\twoheadrightarrow_\beta\mathrm{S}(\mathrm{K}U)VW\\
&\twoheadrightarrow_\beta(\mathrm{K}U)W(VW)\\
&\twoheadrightarrow_\beta U(VW).
\end{aligned}
$$

(d) 两边均可以收缩到 $\mathrm{K}$:
$$
\begin{aligned}
\mathrm{S}\mathrm{S}\mathrm{S}\mathrm{K}\mathrm{K}
&\twoheadrightarrow_\beta\mathrm{S}\mathrm{K}(\mathrm{S}\mathrm{K})\mathrm{K}\\
&\twoheadrightarrow_\beta\mathrm{K}\mathrm{K}((\mathrm{S}\mathrm{K})\mathrm{K})\\
&\twoheadrightarrow_\beta\mathrm{K}\mathrm{K}\mathrm{I}\\
&\twoheadrightarrow_\beta\mathrm{K},\\
\mathrm{S}\mathrm{K}\mathrm{K}\mathrm{K}
&\twoheadrightarrow_\beta\mathrm{I}\mathrm{K}
\to_\beta\mathrm{K}.
\end{aligned}
$$

因此
$$
\mathrm{S}\mathrm{S}\mathrm{S}\mathrm{K}\mathrm{K}
=_\beta\mathrm{S}\mathrm{K}\mathrm{K}\mathrm{K}.
$$

#### 1.10

记
$$
\begin{aligned}
\mathrm{zero}&:=\lambda fx.x,\\
\mathrm{one}&:=\lambda fx.fx,\\
\mathrm{two}&:=\lambda fx.f(fx),\\
\mathrm{add}&:=\lambda mnfx.mf(nfx),\\
\mathrm{mult}&:=\lambda mnfx.m(nf)x.
\end{aligned}
$$

(a)
$$
\begin{aligned}
\mathrm{add}\ \mathrm{one}\ \mathrm{one}
&\twoheadrightarrow_\beta\lambda fx.\mathrm{one}\ f(\mathrm{one}\ fx)\\
&\twoheadrightarrow_\beta\lambda fx.f(\mathrm{one}\ fx)\\
&\twoheadrightarrow_\beta\lambda fx.f(fx)\\
&\equiv\mathrm{two}.
\end{aligned}
$$

(b) 由 (a), $\mathrm{add}\ \mathrm{one}\ \mathrm{one}$ 的正规式为 $\mathrm{two}$. 另一方面,
$$
\begin{aligned}
\mathrm{mult}\ \mathrm{one}\ \mathrm{zero}
&\twoheadrightarrow_\beta\lambda fx.\mathrm{one}(\mathrm{zero}\ f)x\\
&\twoheadrightarrow_\beta\lambda fx.\mathrm{zero}\ fx\\
&\twoheadrightarrow_\beta\lambda fx.x\\
&\equiv\mathrm{zero}.
\end{aligned}
$$

而 $\mathrm{two}$ 与 $\mathrm{zero}$ 均为正规式, 且不模 $\alpha$-等价. 由正规式唯一性可得
$$
\mathrm{add}\ \mathrm{one}\ \mathrm{one}
\ne_\beta\mathrm{mult}\ \mathrm{one}\ \mathrm{zero}.
$$

#### 1.11

令 $\mathrm{suc}:=\lambda mfx.f(mfx)$.

(a)
$$
\mathrm{suc}\ \mathrm{zero}
\to_\beta\lambda fx.f(\mathrm{zero}\ fx)
\twoheadrightarrow_\beta\lambda fx.fx
\equiv\mathrm{one}.
$$

(b)
$$
\mathrm{suc}\ \mathrm{one}
\to_\beta\lambda fx.f(\mathrm{one}\ fx)
\twoheadrightarrow_\beta\lambda fx.f(fx)
\equiv\mathrm{two}.
$$

#### 1.12

记
$$
\mathrm{true}:=\lambda xy.x,\qquad
\mathrm{false}:=\lambda xy.y,\qquad
\mathrm{not}:=\lambda z.z\ \mathrm{false}\ \mathrm{true}.
$$

若 $p\twoheadrightarrow_\beta\mathrm{true}$, 则
$$
\mathrm{not}\ p
\twoheadrightarrow_\beta\mathrm{true}\ \mathrm{false}\ \mathrm{true}
\twoheadrightarrow_\beta\mathrm{false}.
$$

若 $p\twoheadrightarrow_\beta\mathrm{false}$, 则
$$
\mathrm{not}\ p
\twoheadrightarrow_\beta\mathrm{false}\ \mathrm{false}\ \mathrm{true}
\twoheadrightarrow_\beta\mathrm{true}.
$$

因此对于前一种情况,
$$
\mathrm{not}(\mathrm{not}\ p)
\twoheadrightarrow_\beta\mathrm{not}\ \mathrm{false}
\twoheadrightarrow_\beta\mathrm{true},
$$
而后一种情况有
$$
\mathrm{not}(\mathrm{not}\ p)
\twoheadrightarrow_\beta\mathrm{not}\ \mathrm{true}
\twoheadrightarrow_\beta\mathrm{false}.
$$

两种情况下, $\mathrm{not}(\mathrm{not}\ p)$ 都与 $p$ 有共同的后继, 所以均有
$$
\mathrm{not}(\mathrm{not}\ p)=_\beta p.
$$

#### 1.13

令 $\mathrm{iszero}:=\lambda z.z(\lambda x.\mathrm{false})\mathrm{true}$.

(a)
$$
\mathrm{iszero}\ \mathrm{zero}
\to_\beta\mathrm{zero}(\lambda x.\mathrm{false})\mathrm{true}
\twoheadrightarrow_\beta\mathrm{true}.
$$

(b) 令 $\overline n$ 表示自然数 $n$ 的 Church 数, 并记 $F:=\lambda x.\mathrm{false}$. 当 $n\ge 1$ 时,
$$
\mathrm{iszero}\ \overline n
\to_\beta\overline nF\ \mathrm{true}
\twoheadrightarrow_\beta
\underbrace{F(F(\cdots F(\mathrm{true})\cdots))}_{n\text{ 次应用 }F}
\to_\beta\mathrm{false}.
$$

最后一步只需要收缩最外层的 $F$ 即可.

#### 1.14

$$
(\lambda x.xuv)\mathrm{true}
\to_\beta\mathrm{true}\ uv
\twoheadrightarrow_\beta u,
$$
$$
(\lambda x.xuv)\mathrm{false}
\to_\beta\mathrm{false}\ uv
\twoheadrightarrow_\beta v.
$$

#### 1.15

教材中的记号为
$$
\Omega:=(\lambda x.xx)(\lambda x.xx),\qquad
\Delta:=\lambda x.xxx.
$$

题面这里有一个笔误: $\Delta$ 本身就是 $\beta$-nf, 实际需要讨论的是 $\Omega$ 与 $\Delta\Delta$.

$\Omega$ 以及左结合的
$$
\underbrace{\Delta\Delta\cdots\Delta}_{k\ge 2\text{ 个}}
$$
中均恰有一处 redex. 前者只能收缩到自身, 后者只能从 $k$ 个 $\Delta$ 变成 $k+1$ 个 $\Delta$. 因此它们均无法通过收缩到达正规式.

再由 CR, 如果存在正规式 $N$ 使得 $\Omega=_\beta N$, 那么必有 $\Omega\twoheadrightarrow_\beta N$, 与上面的结论矛盾. 对 $\Delta\Delta$ 同理, 因此它们都没有 $\beta$-正规式.

#### 1.16

(a) 对 $i$ 归纳. $M_0\equiv M$ 有正规式. 若 $M_{i-1}$ 有正规式 $N$, 则
$$
M_i=_\beta M_{i-1}=_\beta N,
$$
所以 $M_i$ 也有正规式. 事实上, 所有 $M_i$ 都有与 $M$ 相同的正规式.

(b) 取
$$
M:=(\lambda x.y)\Omega.
$$

一方面, $M\to_\beta y$, 所以它有正规式. 另一方面, 每次只收缩实参中的 $\Omega$, 就得到无穷收缩路径
$$
(\lambda x.y)\Omega
\to_\beta(\lambda x.y)\Omega
\to_\beta(\lambda x.y)\Omega
\to_\beta\cdots.
$$

#### 1.17

我们证明其逆否命题. 若 $M$ 不是强正规化的, 则存在无穷收缩路径
$$
M_0\equiv M,\qquad M_i\to_\beta M_{i+1}.
$$

令 $K_i:=M_iN$, 就有
$$
K_0\equiv MN,\qquad K_i\to_\beta K_{i+1}.
$$

因此 $MN$ 也不是强正规化的. 对于 $N$ 同理: 若 $N_i\to_\beta N_{i+1}$ 是从 $N$ 出发的无穷路径, 则 $MN_i\to_\beta MN_{i+1}$ 给出从 $MN$ 出发的无穷路径.

所以若 $MN$ 强正规化, 则 $M,N$ 均强正规化.

#### 1.18

由 $L=_\beta M$ 及 $L\twoheadrightarrow_\beta N$, 可得 $M=_\beta N$. 而 $N$ 已是正规式, 所以由 Lemma 1.9.10 (1) 有
$$
M\twoheadrightarrow_\beta N.
$$

#### 1.19

令 $U:=\lambda zx.x(zzx)$, $\mathrm{Z}:=UU$, 则
$$
\begin{aligned}
\mathrm{Z}M
&\equiv UUM\\
&\to_\beta(\lambda x.x(UUx))M\\
&\to_\beta M(UUM)\\
&\equiv M(\mathrm{Z}M).
\end{aligned}
$$

因此 $\mathrm{Z}M$ 是 $M$ 的不动点, 并且确实有
$$
\mathrm{Z}M\twoheadrightarrow_\beta M(\mathrm{Z}M).
$$

#### 1.20

(a) 令
$$
L:=\lambda z.(\lambda xy.xzy),\qquad M:=\mathrm{Y}L.
$$

由不动点组合子 $\mathrm{Y}$ 的性质, 我们有
$$
M=_\beta LM
\to_\beta\lambda xy.xMy,
$$
因此 $M$ 即为所求.

(b) 令
$$
L:=\lambda t.(\lambda xyz.xyzt),\qquad M:=\mathrm{Y}L.
$$

同理 $M=_\beta LM$, 因而
$$
\begin{aligned}
Mxyz
&=_\beta(LM)xyz\\
&\to_\beta(\lambda xyz.xyzM)xyz\\
&\twoheadrightarrow_\beta xyzM.
\end{aligned}
$$
