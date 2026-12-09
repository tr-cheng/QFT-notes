# QFT

> Read in parts: [1](QFT-en-part-01.md) · [2](QFT-en-part-02.md) · [3](QFT-en-part-03.md) · [4](QFT-en-part-04.md) · [5](QFT-en-part-05.md) · [6](QFT-en-part-06.md)


## Contents

- [0. Mathematical Foundations](#qft-ch0)
  - [0.1 Fourier Transform](#fourier-transform)
  - [0.2 $`\gamma`$ Matrices: Weyl Representation](#gamma-matrices)
  - [0.3 IO(1,3) Group](#classical-poincare)
  - [0.4 Green's Functions](#greens-functions)
- [1. Classical Field Theory](#qft-ch1)
  - [1.1 Lagrangian Formalism](#lagrangian-formalism)
    - [Lagrangian](#mechanics-lagrangian)
    - [Symmetry Transformations and Noether's Theorem](#lagrangian-symmetry)
  - [1.2 Hamiltonian Formalism](#hamiltonian-formalism)
    - [Dynamical Systems](#dynamical-systems)
    - [Hamiltonian Formalism](#hamiltonian-mechanics)
    - [Symmetries and Noether's Theorem](#hamiltonian-symmetry)
  - [1.3 Definition of Classical Fields](#classical-field)
    - [Finite-Dimensional Representations of $`SO(1,3)^+`$ ](#lorentz-finite-representations)
    - [Definition of Fields](#field-definition)
  - [1.4 Dynamics of Classical Fields](#classical-dynamics)
    - [Lagrangian](#field-theory-lagrangian)
    - [Symmetry Transformations and Noether's Theorem](#classical-noether)
  - [1.5 Dirac Constraint](#dirac-constraint)
    - [Singular Lagrangians](#singular-lagrangian)
  - [1.6 The Scalar Field](#scalar-field)
    - [Lagrangian](#scalar-lagrangian)
    - [Solutions of the Klein–Gordon Equation](#scalar-field-solutions)
  - [1.7 The Dirac Field $`\psi`$ ](#dirac-field)
    - [Spinor Representation of the Lorentz Group](#lorentz-spinor-representation)
    - [Lagrangian](#dirac-lagrangian)
    - [Solutions of the Dirac Equation in the Weyl Representation](#weyl-spinor-solutions)
    - [Choice of Index $`s`$ ](#choice-of-index-s)
    - [Dirac Bilinears](#dirac-bilinears)
  - [1.8 The Proca Field](#proca-field)
    - [Lagrangian](#proca-lagrangian)
    - [Solutions of the Proca Equation](#proca-field-solutions)
  - [1.9 The Vector Field](#vector-field)
    - [Lagrangian](#maxwell-lagrangian)
    - [Solutions of the Maxwell Equations](#maxwell-field-solutions)
- [2. Operator Quantization](#qft-ch2)
  - [2.1 Pictures of Time Evolution](#pictures-of-time-evolution)
    - [Schrödinger Picture](#schrodinger-picture)
    - [Heisenberg Picture](#heisenberg-picture)
  - [2.2 Canonical Quantization](#canonical-quantization)
    - [Quantization of the Free Real Scalar Field](#free-real-scalar-field-quantization)
  - [2.3 Quantization with Dirac Brackets](#quantization-with-dirac-brackets)
    - [Quantization of the Complex Scalar Field](#complex-scalar-field-quantization)
    - [Quantization of the Dirac Field](#dirac-field-quantization)
    - [Quantization of the Proca Field](#proca-field-quantization)
  - [2.4 Gupta–Bleuler Quantization](#gupta-bleuler-quantization)
  - [2.5 Symmetry](#symmetry)
    - [Ward Identity](#ward-identity)
- [3. Path Integrals](#qft-ch3)
  - [3.1 Path Integrals in Quantum Mechanics](#path-integrals-in-quantum-mechanics)
  - [3.2 Path Integrals in Quantum Field Theory](#path-integrals-in-field-theory)
  - [3.3 $`\phi^3`$ Theory](#phi-cubed-theory)
  - [3.4 Gauge Fixing and Faddeev–Popov Ghosts](#gauge-fixing-and-faddeev-popov-ghosts)
    - [Path Integrals with Second-Class Constraints: The Proca Field](#path-integral-second-class)
    - [Path Integrals with First-Class Constraints: The $`SU(3)`$ Gauge Field](#path-integral-first-class)
  - [3.5 Path Integrals for Fermion Fields](#path-integrals-for-fermion-fields)
    - [Grassmann Algebra](#grassmann-algebra)
    - [Calculus on the Grassmann Algebra](#grassmann-calculus)
  - [3.6 Symmetry in Path Integrals](#symmetry-in-path-integrals)
  - [3.7 Scattering Theory in Path Integrals](#scattering-theory-in-path-integrals)
- [4. Scattering Theory](#qft-ch4)
  - [4.1 Interaction Picture](#interaction-picture)
  - [4.2 The S-Matrix and Wick's Theorem](#s-matrix-and-wick-theorem)
  - [4.3 Feynman Diagrams and Feynman Rules](#feynman-diagrams)
  - [4.4 Correlation Functions](#correlation-functions)
    - [Perturbative Vacuum Correlation Functions](#perturbative-correlation-functions)
    - [Nonperturbative Vacuum Correlation Functions](#nonperturbative-correlation-functions)
  - [4.5 LSZ Reduction Formula](#lsz-reduction)
  - [4.6 Cross Sections and Decay Rates](#cross-sections-and-decay-rates)
- [5. The Standard Model](#qft-ch5)
  - [5.1 Yang–Mills Theory](#yang-mills)
    - [Lie Group](#lie-group)
    - [Local Gauge Symmetry](#local-gauge-symmetry)
  - [5.2 Higgs Boson](#higgs-boson)
    - [General Higgs Lagrangian](#higgs-lagrangian)
  - [5.3 Fermions and Bosons in the Standard Model](#sm-fermions)
    - [Basis of the Gauge-Index Space](#gauge-index-basis)
    - [Basis of the Generation-Index Space](#generation-index-basis)
    - [Flavor Gauge Symmetry](#flavor-gauge-symmetry)
  - [5.4 $`W^\pm`$, $`Z^0`$, $`\gamma`$: Electroweak Theory](#electroweak-theory)
    - [Gauge Symmetry $`SU(2)_L\times U(1)_Y`$ ](#electroweak-gauge-symmetry)
    - [Interaction](#electroweak-interaction)
  - [5.5 Gluon $`g`$: Quantum Chromodynamics](#qcd)
    - [Gauge Symmetry $`SU(3)_c`$ ](#qcd-gauge-symmetry)
- [6. New Physics Beyond the Standard Model](#qft-ch6)
  - [6.1 Seesaw Mechanism](#seesaw-mechanism)
    - [Type-I Seesaw](#type-i-seesaw)
    - [Type-II Seesaw](#type-ii-seesaw)
    - [Type-III Seesaw](#type-iii-seesaw)
    - [Leptogenesis](#leptogenesis)
  - [6.2 $`U(1)_{L_\mu-L_\tau}`$ Gauge Symmetry](#lmu-ltau-gauge-symmetry)
- [7. Renormalization](#qft-ch7)
  - [7.1 Forest Formula](#forest-formula)
    - [Basic Definitions of Graphs](#graph-definitions)
    - [$`\mathcal{L}_{CT}`$ and R-Operation Recursion Formula](#r-operation-recursion)
  - [7.2 QED Renormalization](#qed-renormalization)
- [8. Cosmology](#qft-ch8)
  - [8.1 Geometry of the Universe](#geometry-of-the-universe)
    - [Experimental Facts](#cosmology-experimental-facts)
    - [FLRW Metric](#flrw-metric)
  - [8.2 Evolution of the Universe](#evolution-of-the-universe)
    - [Dynamics](#cosmology-dynamics)
    - [Dark Matter](#dark-matter)
    - [Dark Energy](#dark-energy)
    - [Cosmic Evolution](#cosmic-evolution)
  - [8.3 Boltzmann Equation](#boltzmann-equation)

---

<a id="qft-ch0"></a>
## 0. Mathematical Foundations

<a id="fourier-transform"></a>
### 0.1 Fourier Transform

We use the following convention for the four-dimensional Fourier transform, with the factor $`(2\pi)^{-4}`$ included in the inverse transform:

```math
\left.
\begin{aligned}
\widetilde f(p)&=\int d^4x\,e^{+ip\cdot x}f(x),\\
f(x)&=\int\frac{d^4p}{(2\pi)^4}\,e^{-ip\cdot x}\widetilde f(p).
\end{aligned}
\right.
\tag{0.1}
```

Here $`x^\mu=(t,\mathbf x)`$ and $`p^\mu=(p^0,\mathbf p)`$, and the phase is given by

```math
\left.
p\cdot x=p_\mu x^\mu=p^0t-\mathbf p\cdot\mathbf x.
\right.
\tag{0.2}
```

The Fourier representations of the Dirac $`\delta`$ function are

```math
\left.
\begin{aligned}
\int\frac{d^4p}{(2\pi)^4}\,e^{-ip\cdot(x-y)}&=\delta^{(4)}(x-y),\\[6pt]
\int d^4x\,e^{i(p-q)\cdot x}&=(2\pi)^4\delta^{(4)}(p-q).
\end{aligned}
\right.
\tag{0.3}
```


<br><br>

<a id="gamma-matrices"></a>
### 0.2 $`\gamma`$ Matrices: Weyl Representation

The Pauli matrices are

```math
\left.
\sigma^1=\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad
\sigma^2=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\qquad
\sigma^3=\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
\right.
\tag{0.4}
```

**Properties of the Pauli Matrices**

For each $`i=1,2,3`$,

```math
\left.
(\sigma^i)^\dagger=\sigma^i,
\qquad
(\sigma^i)^2=I_2,
\qquad
(\sigma^i)^{-1}=\sigma^i.
\right.
\tag{0.5}
```

```math
\left.
\mathop{\rm tr}\nolimits\,\sigma^i=0,
\qquad
\det\sigma^i=-1.
\right.
\tag{0.6}
```

Thus, each Pauli matrix is both Hermitian and unitary, with eigenvalues $`+1`$ and $`-1`$.

The product identity is

```math
\left.
\sigma^i\sigma^j=\delta^{ij}I_2+i\epsilon^{ijk}\sigma^k.
\right.
\tag{0.7}
```

This gives the commutation and anticommutation relations, as well as the trace orthogonality relation:

```math
\left.
[\sigma^i,\sigma^j]=2i\epsilon^{ijk}\sigma^k,
\qquad
\{\sigma^i,\sigma^j\}=2\delta^{ij}I_2.
\right.
\tag{0.8}
```

The trace inner product gives

```math
\left.
\mathop{\rm tr}\nolimits (\sigma^i\sigma^j)=2\delta^{ij}.
\right.
\tag{0.9}
```

For any $`\mathbf a,\mathbf b\in\mathbb R^3`$, the product identity can also be written as

```math
\left.
(\mathbf a\cdot\boldsymbol\sigma)(\mathbf b\cdot\boldsymbol\sigma)
=(\mathbf a\cdot\mathbf b)I_2
+i(\mathbf a\times\mathbf b)\cdot\boldsymbol\sigma,
\qquad \boldsymbol\sigma=(\sigma^1,\sigma^2,\sigma^3).
\right.
\tag{0.10}
```

**$`\gamma`$ matrices**

Pauli four-vectors

```math
\left.
\sigma^\mu:=(I_2,\boldsymbol\sigma),\qquad
\bar\sigma^\mu:=(I_2,-\boldsymbol\sigma),\qquad \mu=0,1,2,3.
\right.
\tag{0.11}
```

Using them, the $`\gamma`$ matrices in the Weyl representation are defined as:

```math
\left.
\gamma^\mu:=
\begin{pmatrix}
0&\sigma^\mu\\
\bar\sigma^\mu&0
\end{pmatrix}_{4\times4}.
\right.
\tag{0.12}
```

These matrices satisfy 

```math
\left.
\{\gamma^\mu,\gamma^\nu\}=2\eta^{\mu\nu}I_4.
\right.
\tag{0.13}
```

```math
\left.
(\gamma^0)^2=I_4,\qquad
(\gamma^i)^2=-I_4.
\right.
\tag{0.14}
```

Their Hermitian conjugates are

```math
\left.
(\gamma^0)^\dagger=\gamma^0,\qquad
(\gamma^i)^\dagger=-\gamma^i.
\right.
\tag{0.15}
```

Hence each $`\gamma^\mu`$ is unitary:

```math
\left.
(\gamma^\mu)^\dagger\gamma^\mu=I_4.
\right.
\tag{0.16}
```

Define

```math
\left.
\gamma^5:=i\gamma^0\gamma^1\gamma^2\gamma^3
=\begin{pmatrix}-I_2&0\\0&I_2\end{pmatrix}
.
\right.
\tag{0.17}
```

It satisfies

```math
\left.
\begin{aligned}
(\gamma^5)^2&=I_4,\\
\{\gamma^5,\gamma^\mu\}&=0,\\
(\gamma^5)^\dagger&=\gamma^5.
\end{aligned}
\right.
\tag{0.18}
```

<br><br>

<a id="classical-poincare"></a>
### 0.3 IO(1,3) Group

**The Group O(1,3)** 

To distinguish a matrix $`\Lambda`$ from the corresponding tensor $`\Lambda`$ of coordinate transformation, we denote the matrix by $`[\Lambda]`$ and the tensor simply by $`\Lambda`$. We use the same notation for $`\eta`$.

The matrix $`[\Lambda]`$

```math
\left.
O(1,3):=\{[\Lambda]\in GL(4,\mathbb R)\mid [\Lambda]^T[\eta][\Lambda]=[\eta]\}.
\right.
\tag{0.19}
```

where $`[\eta]=\mathop{\rm diag}\nolimits (1,-1,-1,-1)`$. 

The tensor $`\Lambda`$ 

Given a specific diffeomorphism of Minkowskispacetime $`\phi:x\mapsto x'`$, we obtain a tensor

```math
\left.
\Lambda^\mu{}_\nu:=\frac{\partial x'^\mu}{\partial x^\nu}.
\right.
\tag{0.20}
```

By the way, we can prove that the isometries of Minkowski spacetime must be linear up to a translation.

The entry of $`[\Lambda]`$ in row $`\mu`$ and column $`\nu`$ is the corresponding component of the tensor $`\Lambda`$:

```math
\left.
[\Lambda]_{\mu\nu}=\Lambda^\mu{}_\nu.
\right.
\tag{0.21}
```

Similarly,

```math
\left.
[\eta]_{\mu\nu}=\eta_{\mu\nu}.
\right.
\tag{0.22}
```

Therefore, equivalently, we obtain the following relationship:

```math
\left.
\eta_{\mu\nu}\Lambda^\mu{}_\rho\Lambda^\nu{}_\sigma=\eta_{\rho\sigma}.
\right.
\tag{0.23}
```

where we have used the relation $`([\Lambda]^T)_{\mu\nu}=\Lambda^\nu{}_\mu`$. This is exactly the condition for $`\phi`$ to be an isometry of Minkowski spacetime.


The inverse and transpose of $`[\Lambda]`$ satisfy

```math
\left.
[\Lambda]^{-1}=[\eta][\Lambda]^T[\eta],\qquad
[\Lambda][\eta][\Lambda]^T=[\eta],
\right.
\tag{0.24}
```

so $`[\Lambda]^{-1}`$ and $`[\Lambda]^T`$ also belong to $`O(1,3)`$. 

In components, the first relation reads

```math
\left.
(\Lambda^{-1})^\mu{}_\nu=\Lambda_\nu{}^\mu.
\right.
\tag{0.25}
```

**Connectedness**

Taking the determinant of $`[\Lambda]^T[\eta][\Lambda]=[\eta]`$ gives

```math
\left.
(\det[\Lambda])^2=1\quad\Longrightarrow\quad\det[\Lambda]=\pm1.
\right.
\tag{0.26}
```

Setting $`\rho=\sigma=0`$ in $`\eta_{\mu\nu}\Lambda^\mu{}_\rho\Lambda^\nu{}_\sigma=\eta_{\rho\sigma}`$ gives

```math
\left.
(\Lambda^0{}_0)^2=1+\sum_i(\Lambda^i{}_0)^2\ge1\quad\Longrightarrow\quad\Lambda^0{}_0\ge1\ \text{or}\ \Lambda^0{}_0\le-1.
\right.
\tag{0.27}
```

We can prove that $`O(1,3)`$ has exactly these four connected components.

Define the time reversal $`T`$ and the space inversion $`P`$ by

```math
\left.
T:(t,\mathbf x)\mapsto(-t,\mathbf x),\qquad
P:(t,\mathbf x)\mapsto(t,-\mathbf x),
\right.
\tag{0.28}
```

whose matrices are

```math
\left.
[T]=\mathop{\rm diag}\nolimits (-1,1,1,1),\qquad
[P]=\mathop{\rm diag}\nolimits (1,-1,-1,-1).
\right.
\tag{0.29}
```

The corresponding tensors are

```math
\left.
T^\mu{}_\nu=\delta^\mu{}_\nu-2\delta^\mu{}_0\delta^0{}_\nu,\qquad
P^\mu{}_\nu=-\delta^\mu{}_\nu+2\delta^\mu{}_0\delta^0{}_\nu.
\right.
\tag{0.30}
```

<div style="display: flex; justify-content: center;">

| Connected component | $`\det[\Lambda]`$ | $`\Lambda^0{}_0`$ | Representative |
|:---:|:---:|:---:|:---:|
| $`\mathcal L^\uparrow_+`$ | $`+1`$ | $`\ge1`$ | $`I`$ |
| $`\mathcal L^\downarrow_+`$ | $`+1`$ | $`\le-1`$ | $`[PT]`$ |
| $`\mathcal L^\uparrow_-`$ | $`-1`$ | $`\ge1`$ | $`[P]`$ |
| $`\mathcal L^\downarrow_-`$ | $`-1`$ | $`\le-1`$ | $`[T]`$ |

</div>

$`SO(1,3)`$ consists of the two classes with $`\det[\Lambda]=+1`$:

```math
\left.
SO(1,3)=\mathcal L^\uparrow_+\cup\mathcal L^\downarrow_+.
\right.
\tag{0.31}
```

Furthermore, $`SO(1,3)^+=\mathcal L^\uparrow_+`$ is a subgroup of $`O(1,3)`$.

Physically, $`T`$ and $`P`$ correspond to time-reversal symmetry and parity symmetry, respectively. What is usually called Lorentz symmetry is invariance under $`SO(1,3)^+`$ only. The distinction matters: no violation of Lorentz symmetry has ever been observed, so it is regarded as a fundamental symmetry. Parity, in contrast, is violated in the weak interaction, as proposed by Lee and Yang and confirmed experimentally by Wu et al.; time-reversal symmetry is violated as well.

**Lie Algebra of O(1,3)**

Consider a one-parameter subgroup $`e^{tX}`$, $`t\in\mathbb R`$, of $`O(1,3)`$. It satisfies

```math
\left.
(e^{tX})^T[\eta]\,e^{tX}=[\eta].
\right.
\tag{0.32}
```

Expanding the left-hand side to first order in $`t`$ gives

```math
\left.
(I+tX^T)[\eta](I+tX)+O(t^2)=[\eta]+t\left(X^T[\eta]+[\eta]X\right)+O(t^2),
\right.
\tag{0.33}
```

so the first-order term must vanish:

```math
\left.
X^T[\eta]+[\eta]X=0.
\right.
\tag{0.34}
```

Therefore,

```math
\left.
\mathfrak o(1,3):=\{X\in M_4(\mathbb R)\mid X^T[\eta]+[\eta]X=0\}.
\right.
\tag{0.35}
```

Furthermore, this relation can be written more explicitly as

```math
\left.
[\eta]X=-X^T[\eta]=-([\eta]X)^T,
\right.
\tag{0.36}
```

which means that the matrix $`[\eta]X`$ is antisymmetric. 

An antisymmetric $`4\times4`$ matrix has $`4\times3/2=6`$ independent real parameters. Hence the general form of $`X`$ is

```math
\left.
X=\begin{pmatrix}
0&b^1&b^2&b^3\\
b^1&0&-\theta^3&\theta^2\\
b^2&\theta^3&0&-\theta^1\\
b^3&-\theta^2&\theta^1&0
\end{pmatrix}
=\sum_i\theta^iJ^i+\sum_ib^iK^i
\right.
\tag{0.37}
```

In physics, the following notation is commonly used:

```math
\left.
e^{-\frac i2\omega_{\mu\nu}J^{\mu\nu}}
\right.
\tag{0.38}
```

where $`\omega_{\mu\nu}`$ is antisymmetric in its indices, and

```math
\left.
-iJ^{ij}=\epsilon_{ijk}J^k,\qquad -iJ^{0i}=K^i.
\right.
\tag{0.39}
```

Each $`J^{\mu\nu}`$ is simply a $`4\times4`$ matrix, with $`\alpha,\beta`$ labelling its rows and columns. Its entries are

```math
\left.
(J^{\mu\nu})_{\alpha\beta}=i\left(\eta^{\mu\alpha}\delta^{\nu\beta}-\eta^{\nu\alpha}\delta^{\mu\beta}\right).
\right.
\tag{0.40}
```

Explicitly (row index $`\alpha`$, column index $`\beta`$; the remaining components follow from $`J^{\nu\mu}=-J^{\mu\nu}`$), the rotation generators $`J^{ij}=i\epsilon_{ijk}J^k`$ are Hermitian:

```math
\left.
J^{23}=\begin{pmatrix}0&0&0&0\\0&0&0&0\\0&0&0&-i\\0&0&i&0\end{pmatrix},\quad
J^{31}=\begin{pmatrix}0&0&0&0\\0&0&0&i\\0&0&0&0\\0&-i&0&0\end{pmatrix},\quad
J^{12}=\begin{pmatrix}0&0&0&0\\0&0&-i&0\\0&i&0&0\\0&0&0&0\end{pmatrix},
\right.
\tag{0.41}
```

and the boost generators $`J^{0i}=iK^i`$ are anti-Hermitian:

```math
\left.
J^{01}=\begin{pmatrix}0&i&0&0\\i&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix},\quad
J^{02}=\begin{pmatrix}0&0&i&0\\0&0&0&0\\i&0&0&0\\0&0&0&0\end{pmatrix},\quad
J^{03}=\begin{pmatrix}0&0&0&i\\0&0&0&0\\0&0&0&0\\i&0&0&0\end{pmatrix}.
\right.
\tag{0.42}
```


<br><br>

<a id="greens-functions"></a>
### 0.4 Green's Functions

**Definition and Integral Solution**

In the general construction below, $`x,y`$ denote $`d`$ independent variables. Let $`\mathcal K_x`$ be a linear differential operator on $`\Omega\subseteq\mathbb R^d`$, and let $`\mathcal B`$ specify linear boundary or initial data:

```math
\left.
\mathcal K_xu(x)=f(x),\qquad \mathcal Bu=b.
\right.
\tag{0.43}
```

Assume the data are sufficiently regular and the integrals below exist. Equations involving $`\delta`$ functions are understood in the sense of distributions.

- **Green's function**: A kernel satisfying the differential equation and homogeneous boundary or initial conditions,

```math
\left.
\mathcal K_xG(x,y)=\delta^{(d)}(x-y),\qquad \mathcal B_xG(x,y)=0.
\right.
\tag{0.44}
```

The subscript $`x`$ specifies the variable on which the operator acts. The choice of boundary or initial conditions is part of the definition of $`G`$.

- **Integral solution**: If $`u_{\mathrm h}`$ solves the homogeneous equation with the prescribed data, then

```math
\left.
u(x)=u_{\mathrm h}(x)+\int_\Omega d^dy\,G(x,y)f(y).
\right.
\tag{0.45}
```

Here the homogeneous solution satisfies

```math
\left.
\mathcal K_xu_{\mathrm h}(x)=0,\qquad \mathcal Bu_{\mathrm h}=b.
\right.
\tag{0.46}
```

Indeed,

```math
\left.
\begin{aligned}
\mathcal K_xu(x)
&=\int_\Omega d^dy\,[\mathcal K_xG(x,y)]f(y)
=\int_\Omega d^dy\,\delta^{(d)}(x-y)f(y)=f(x),\\
\mathcal Bu&=\mathcal Bu_{\mathrm h}
+\int_\Omega d^dy\,[\mathcal B_xG(x,y)]f(y)=b.
\end{aligned}
\right.
\tag{0.47}
```

The solution is unique if $`\mathcal Ku=0`$, $`\mathcal Bu=0`$ has only the zero solution in the chosen function space. With nontrivial zero modes, uniqueness fails and solvability may impose compatibility conditions; an inverse on arbitrary sources cannot be assumed. Without boundary or initial conditions, two kernels satisfying the first equation in (0.44) can differ by a solution of the homogeneous equation in $`x`$.

**Construction by Fourier Transform**

For a constant-coefficient operator on Minkowski spacetime, return to $`x^\mu=(t,\mathbf x)`$ and the Fourier convention (0.1). If the chosen conditions are also translation invariant, $`G(x,y)=G(x-y)`$, and

```math
\left.
\mathcal K(-ip)\widetilde G(p)=1.
\right.
\tag{0.48}
```

The position-space Green function is its inverse Fourier transform,

```math
\left.
G(x-y)=\int\frac{d^4p}{(2\pi)^4}\,
e^{-ip\cdot(x-y)}\widetilde G(p).
\right.
\tag{0.49}
```

The pole prescription fixes the inverse in momentum space,

```math
\left.
\widetilde G(p)=\left[\frac{1}{\mathcal K(-ip)}\right]_{\mathrm{prescription}}.
\right.
\tag{0.50}
```

Here $`\mathcal K(-ip)`$ is obtained by replacing each $`\partial_\mu`$ with $`-ip_\mu`$. At zeros of $`\mathcal K(-ip)`$, the reciprocal requires a distributional prescription fixed by the chosen conditions; the algebraic equation alone does not select it.

**Poisson Equation and Boundary Data**

First consider a smooth source of compact support in $`\mathbb R^3`$:

```math
\left.
-\nabla^2u(\mathbf x)=f(\mathbf x),\qquad
u(\mathbf x)\to0\quad\text{as }|\mathbf x|\to\infty.
\right.
\tag{0.51}
```

For $`r:=|\mathbf x-\mathbf y|>0`$, a rotationally invariant kernel that vanishes at infinity obeys

```math
\left.
\nabla^2G_0(r)=\frac{1}{r^2}\frac{d}{dr}\left(r^2\frac{dG_0}{dr}\right)=0
\quad\Longrightarrow\quad G_0(r)=\frac{A}{r}.
\right.
\tag{0.52}
```

Integrating $`-\nabla^2G_0=\delta^{(3)}`$ over a ball $`B_\epsilon`$ centred at the source fixes $`A`$:

```math
\left.
\begin{aligned}
1&=-\int_{B_\epsilon}d^3x\,\nabla^2G_0
=-4\pi\epsilon^2\left.\frac{dG_0}{dr}\right|_{r=\epsilon}
=4\pi A,\\
G_0(\mathbf x,\mathbf y)&=\frac{1}{4\pi|\mathbf x-\mathbf y|}.
\end{aligned}
\right.
\tag{0.53}
```

Hence

```math
\left.
u(\mathbf x)=\int_{\mathbb R^3}d^3y\,
\frac{f(\mathbf y)}{4\pi|\mathbf x-\mathbf y|}.
\right.
\tag{0.54}
```

Now let $`\Omega\subset\mathbb R^3`$ be bounded with smooth boundary, and prescribe $`u=b`$ on $`\partial\Omega`$. The Dirichlet Green's function for $`-\nabla^2`$ is symmetric in its arguments and satisfies

```math
\left.
\begin{aligned}
-\nabla_{\mathbf y}^2G_D(\mathbf x,\mathbf y)
&=\delta^{(3)}(\mathbf y-\mathbf x),\qquad \mathbf y\in\Omega,\\
G_D(\mathbf x,\mathbf y)&=0,\qquad \mathbf y\in\partial\Omega.
\end{aligned}
\right.
\tag{0.55}
```

Let $`\mathbf n_y`$ be the outward unit normal and $`\partial_{n_y}:=\mathbf n_y\cdot\nabla_{\mathbf y}`$. Green's second identity is

```math
\left.
\int_\Omega d^3y\,(v\nabla^2w-w\nabla^2v)
=\int_{\partial\Omega}dS_y\,(v\partial_{n_y}w-w\partial_{n_y}v).
\right.
\tag{0.56}
```

Apply (0.56) to $`v=u`$, $`w=G_D(\mathbf x,\cdot)`$ on $`\Omega\setminus B_\epsilon(\mathbf x)`$ and take $`\epsilon\to0^+`$. For $`\mathbf x\in\Omega`$,

```math
\left.
\begin{aligned}
u(\mathbf x)&=\int_\Omega d^3y\,G_D(\mathbf x,\mathbf y)f(\mathbf y)\\
&\quad-\int_{\partial\Omega}dS_y\,b(\mathbf y)\partial_{n_y}G_D(\mathbf x,\mathbf y).
\end{aligned}
\right.
\tag{0.57}
```

The second term supplies the nonzero boundary data. The free-space kernel $`G_0`$ in (0.53) generally does not satisfy the boundary condition in (0.55).

**Klein–Gordon Equation and Initial Data**

With $`m\geq0`$ and the mostly-minus metric, consider

```math
\left.
(\Box+m^2)u(x)=f(x),\qquad
\Box:=\partial_\mu\partial^\mu=\partial_t^2-\nabla^2.
\right.
\tag{0.58}
```

- **Retarded Green's function**: The translation-invariant kernel with support only at nonnegative time differences,

```math
\left.
(\Box+m^2)G_{\mathrm{ret}}(t,\mathbf x)
=\delta(t)\delta^{(3)}(\mathbf x),\qquad
G_{\mathrm{ret}}(t,\mathbf x)=0\quad(t<0).
\right.
\tag{0.59}
```

Here the source point has been translated to the origin. Since $`\mathcal K(-ip)=m^2-p^2`$, the retarded prescription is

```math
\left.
\widetilde G_{\mathrm{ret}}(p)
=-\lim_{\epsilon\to0^+}\frac{1}{(p^0+i\epsilon)^2-E_{\mathbf p}^2},\qquad
E_{\mathbf p}:=\sqrt{\mathbf p^2+m^2}.
\right.
\tag{0.60}
```

Both poles lie below the real $`p^0`$ axis. Closing the contour in the lower half-plane for $`t>0`$ and the upper half-plane for $`t<0`$ gives

```math
\left.
G_{\mathrm{ret}}(t,\mathbf x)
=\theta(t)\int\frac{d^3p}{(2\pi)^3}\,
e^{i\mathbf p\cdot\mathbf x}\frac{\sin(E_{\mathbf p}t)}{E_{\mathbf p}}.
\right.
\tag{0.61}
```

Here $`\theta(t)`$ is the Heaviside function, and the value at $`E_{\mathbf p}=0`$ is understood by continuity. The equal-time limits are

```math
\left.
G_{\mathrm{ret}}(0^+,\mathbf x)=0,\qquad
\partial_tG_{\mathrm{ret}}(0^+,\mathbf x)=\delta^{(3)}(\mathbf x).
\right.
\tag{0.62}
```

For prescribed initial data $`u(t_0,\mathbf x)=u_0(\mathbf x)`$ and $`\partial_tu(t_0,\mathbf x)=u_1(\mathbf x)`$, (0.62) yields, for $`t>t_0`$,

```math
\left.
\begin{aligned}
u(t,\mathbf x)
&=\int d^3y\,\bigl[
\partial_tG_{\mathrm{ret}}(t-t_0,\mathbf x-\mathbf y)u_0(\mathbf y)\\
&\hspace{4.5em}+G_{\mathrm{ret}}(t-t_0,\mathbf x-\mathbf y)u_1(\mathbf y)\bigr]\\
&\quad+\int_{t_0}^{t}dt'\int d^3y\,
G_{\mathrm{ret}}(t-t',\mathbf x-\mathbf y)f(t',\mathbf y).
\end{aligned}
\right.
\tag{0.63}
```

For $`m=0`$, the spatial integral in (0.61) gives the wave-equation kernel. Writing $`r:=|\mathbf x|`$,

```math
\left.
\begin{aligned}
G_{\mathrm{ret}}(t,\mathbf x)\big|_{m=0}
&=\frac{\theta(t)}{2\pi^2r}\int_0^\infty dp\,\sin(pr)\sin(pt)\\
&=\frac{\delta(t-r)}{4\pi r}.
\end{aligned}
\right.
\tag{0.64}
```

With zero initial data, extend $`f(t',\mathbf y)`$ by zero for $`t'<t_0`$. Then (0.63) reduces to

```math
\left.
u(t,\mathbf x)=\int d^3y\,
\frac{f(t-|\mathbf x-\mathbf y|,\mathbf y)}{4\pi|\mathbf x-\mathbf y|}.
\right.
\tag{0.65}
```

For comparison with the scalar Feynman propagator defined in (4.15), the Feynman prescription for the same normalization $`\mathcal KG_F=\delta^{(4)}`$ gives

```math
\left.
G_F(x-y)=-\lim_{\varepsilon\to0^+}\int\frac{d^4p}{(2\pi)^4}\,
\frac{e^{-ip\cdot(x-y)}}{p^2-m^2+i\varepsilon}
=i\Delta_F(x-y).
\right.
\tag{0.66}
```

The scalar Feynman propagator therefore satisfies

```math
\left.
(\Box_x+m^2)\Delta_F(x-y)=-i\delta^{(4)}(x-y).
\right.
\tag{0.67}
```


---

<a id="qft-ch1"></a>
## 1. Classical Field Theory

<a id="lagrangian-formalism"></a>
### 1.1 Lagrangian Formalism

<a id="mechanics-lagrangian"></a>
#### Lagrangian

**Definition**

Consider a system with $`n`$ degrees of freedom.

- **Configuration space**: an open set $`\mathrm{Conf}\subset\mathbb R^n`$.
  - A configuration is a point $`q=(q_1,\ldots,q_n)\in\mathrm{Conf}`$.
  - The $`q_a`$ are the generalized coordinates.
- **Paths**: smooth curves, for any $`t_0<t_f`$,

```math
\left.
\begin{aligned}
C:[t_0,t_f]&\to\mathrm{Conf},\\
t&\mapsto C(t),
\end{aligned}
\right.
\tag{1.1}
```

with velocity $`\dot C(t):=dC/dt`$.

- **Dynamical structure**: the Lagrangian, a smooth function

```math
\left.
\begin{aligned}
L:\mathbb R^n\times\mathbb R^n\times\mathbb R&\to\mathbb R,\\
(x,y,t)&\mapsto L(x,y,t).
\end{aligned}
\right.
\tag{1.2}
```

- **Action**: the functional on paths

```math
\left.
\begin{aligned}
S:\{\text{paths}\}&\to\mathbb R,\\
C&\mapsto S[C]:=\int_{t_0}^{t_f}dt\,L\bigl(C(t),\dot C(t),t\bigr).
\end{aligned}
\right.
\tag{1.3}
```

- **Solutions**: paths $`\bar C`$ at which $`S`$ is stationary under variations with fixed endpoints,

```math
\left.
\frac{d}{ds}S[\bar C+s\eta]\Big|_{s=0}=0,
\right.
\tag{1.4}
```

for every smooth $`\eta:[t_0,t_f]\to\mathbb R^n`$ with $`\eta(t_0)=\eta(t_f)=0`$.

**Euler–Lagrange Equations**

Write $`\frac{\partial L}{\partial x_a}\big|_C`$ and $`\frac{\partial L}{\partial y_a}\big|_C`$ for the partial derivatives of $`L`$ evaluated at $`\bigl(C(t),\dot C(t),t\bigr)`$.

The correspondence with the usual notation $`q_a,\dot q_a`$ is

```math
\left.
\begin{aligned}
\frac{\partial L}{\partial \dot q_a}&=\frac{\partial L}{\partial y_a}\Big|_C,\\
\frac{\partial L}{\partial q_a}&=\frac{\partial L}{\partial x_a}\Big|_C.
\end{aligned}
\right.
\tag{1.5}
```

Then

```math
\left.
\begin{aligned}
\frac{d}{ds}S[C+s\eta]\Big|_{s=0}
&=\int_{t_0}^{t_f}dt\sum_{a=1}^n\Bigl(\frac{\partial L}{\partial x_a}\Big|_C\,\eta_a+\frac{\partial L}{\partial y_a}\Big|_C\,\dot\eta_a\Bigr)\\
&=\int_{t_0}^{t_f}dt\sum_{a=1}^n\biggl[\frac{\partial L}{\partial x_a}\Big|_C-\frac{d}{dt}\Bigl(\frac{\partial L}{\partial y_a}\Big|_C\Bigr)\biggr]\eta_a\\
&\quad+\biggl[\sum_{a=1}^n\frac{\partial L}{\partial y_a}\Big|_C\,\eta_a\biggr]_{t_0}^{t_f}.
\end{aligned}
\right.
\tag{1.6}
```

The boundary term vanishes because $`\eta(t_0)=\eta(t_f)=0`$. 

Since $`\eta`$ is arbitrary, the solutions are the paths $`\bar C`$ with

```math
\left.
\frac{d}{dt}\Bigl(\frac{\partial L}{\partial y_a}\Big|_{\bar C}\Bigr)-\frac{\partial L}{\partial x_a}\Big|_{\bar C}=0,\qquad a=1,\ldots,n.
\right.
\tag{1.7}
```







<br><br>

<a id="lagrangian-symmetry"></a>
#### Symmetry Transformations and Noether's Theorem

A general transformation is a map on paths, $`C\mapsto C'`$, where $`C'(t')`$ may depend on the entire path $`C`$. Here we restrict to pointwise transformations of the form (1.8)–(1.9). Within this class, the correspondence between $`\Phi=(\phi,\theta)`$ and the induced map $`C\mapsto C'`$ is one-to-one: since $`\dot\theta>0`$, the domains $`[\theta(t_0),\theta(t_f)]`$ of the transformed paths determine $`\theta`$, and evaluating on the constant path $`C_q(t)=q`$ recovers $`\phi(q,t)=C_q'\bigl(\theta(t)\bigr)`$.

**Transformations**

- **Transformation**: a smooth map $`\Phi=(\phi,\theta)`$,

```math
\left.
\begin{aligned}
\Phi:\mathrm{Conf}\times\mathbb R&\to\mathrm{Conf}\times\mathbb R,\\
(q,t)&\mapsto\bigl(\phi(q,t),\,\theta(t)\bigr),
\end{aligned}
\right.
\tag{1.8}
```

where $`\theta:\mathbb R\to\mathbb R`$ is a diffeomorphism with $`\dot\theta(t)>0`$ for all $`t\in\mathbb R`$, $`q\mapsto\phi(q,t)`$ is a diffeomorphism $`\mathrm{Conf}\to\mathrm{Conf}`$ for every $`t\in\mathbb R`$, and $`\phi_a(q,t)`$ denotes the $`a`$-th coordinate of $`\phi(q,t)`$.

- **Action on paths**: a path $`C:[t_0,t_f]\to\mathrm{Conf}`$ is mapped to the path

```math
\left.
\begin{aligned}
C':\bigl[\theta(t_0),\theta(t_f)\bigr]&\to\mathrm{Conf},\\
t'&\mapsto\phi\bigl(C(\theta^{-1}(t')),\,\theta^{-1}(t')\bigr),
\end{aligned}
\right.
\tag{1.9}
```

with velocity $`\dot C'(t'):=dC'/dt'`$. Equivalently, $`C'\bigl(\theta(t)\bigr)=\phi\bigl(C(t),t\bigr)`$ for $`t\in[t_0,t_f]`$, with $`\dot C'_a\bigl(\theta(t)\bigr)=\frac{1}{\dot\theta(t)}\bigl(\sum_{b=1}^n\frac{\partial\phi_a}{\partial q_b}\bigl(C(t),t\bigr)\,\dot C_b(t)+\frac{\partial\phi_a}{\partial t}\bigl(C(t),t\bigr)\bigr)`$.

**Symmetry Transformations**

- **Symmetry transformation**: a transformation $`\Phi=(\phi,\theta)`$ for which there exists a smooth function $`F:\mathrm{Conf}\times\mathbb R\to\mathbb R`$ such that

```math
\left.
S[C']=S[C]+F\bigl(C(t_f),t_f\bigr)-F\bigl(C(t_0),t_0\bigr)\quad\text{for every path }C,
\right.
\tag{1.10}
```

with $`C'`$ given by (1.9).

Write $`\frac{\partial\phi}{\partial q}(q,t)`$ for the Jacobian matrix with entries $`\frac{\partial\phi_a}{\partial q_b}(q,t)`$, so that $`\dot C'\bigl(\theta(t)\bigr)=\frac{1}{\dot\theta(t)}\bigl(\frac{\partial\phi}{\partial q}\bigl(C(t),t\bigr)\,\dot C(t)+\frac{\partial\phi}{\partial t}\bigl(C(t),t\bigr)\bigr)`$. Substituting (1.9) into (1.3) and changing variable $`t'=\theta(t)`$,

```math
\left.
\begin{aligned}
S[C']
&=\int_{\theta(t_0)}^{\theta(t_f)}dt'\,L\bigl(C'(t'),\dot C'(t'),t'\bigr)\\
&=\int_{t_0}^{t_f}dt\,\dot\theta(t)\,L\biggl(\phi\bigl(C(t),t\bigr),\ \frac{1}{\dot\theta(t)}\Bigl(\frac{\partial\phi}{\partial q}\bigl(C(t),t\bigr)\,\dot C(t)+\frac{\partial\phi}{\partial t}\bigl(C(t),t\bigr)\Bigr),\ \theta(t)\biggr),
\end{aligned}
\right.
\tag{1.11}
```

while $`F\bigl(C(t_f),t_f\bigr)-F\bigl(C(t_0),t_0\bigr)=\int_{t_0}^{t_f}dt\,\bigl(\sum_{a=1}^n\frac{\partial F}{\partial q_a}\bigl(C(t),t\bigr)\,\dot C_a(t)+\frac{\partial F}{\partial t}\bigl(C(t),t\bigr)\bigr)`$. 

Hence $`\Phi=(\phi,\theta)`$ is a symmetry transformation with boundary function $`F`$ if and only if

```math
\left.
\dot\theta(t)\,L\biggl(\phi(x,t),\ \frac{1}{\dot\theta(t)}\Bigl(\frac{\partial\phi}{\partial q}(x,t)\,y+\frac{\partial\phi}{\partial t}(x,t)\Bigr),\ \theta(t)\biggr)
=L(x,y,t)+\frac{d}{dt}F(x,t)
\right.
\tag{1.12}
```

for all $`(x,y,t)\in\mathrm{Conf}\times\mathbb R^n\times\mathbb R`$, where $`\frac{d}{dt}F(x,t):=\sum_{a=1}^n\frac{\partial F}{\partial q_a}(x,t)\,y_a+\frac{\partial F}{\partial t}(x,t)`$.

**Conserved Quantities**

- **Conserved quantity**: a smooth function

```math
\left.
\begin{aligned}
\mathcal Q:\mathrm{Conf}\times\mathbb R^n\times\mathbb R&\to\mathbb R,\\
(x,y,t)&\mapsto\mathcal Q(x,y,t),
\end{aligned}
\right.
\tag{1.13}
```

such that $`\mathcal Q\bigl(\bar C(t),\dot{\bar C}(t),t\bigr)`$ is independent of $`t`$ for every solution $`\bar C`$.

**Noether's Theorem**

Let $`\Phi_\lambda=(\phi_\lambda,\theta_\lambda)`$, $`\lambda\in\mathbb R`$, be a one-parameter subgroup of symmetry transformations with boundary functions $`F_\lambda`$:

- $`\Phi_\lambda\circ\Phi_\mu=\Phi_{\lambda+\mu}`$ for all $`\lambda,\mu\in\mathbb R`$; in particular $`\Phi_0=\mathrm{id}`$, i.e. $`\phi_0(q,t)=q`$ and $`\theta_0(t)=t`$;
- $`(\lambda,q,t)\mapsto\Phi_\lambda(q,t)`$ and $`(\lambda,q,t)\mapsto F_\lambda(q,t)`$ are smooth.

Define

```math
\left.
\begin{aligned}
X:\mathrm{Conf}\times\mathbb R&\to\mathbb R^n,\\
(q,t)&\mapsto\frac{\partial\phi_\lambda(q,t)}{\partial\lambda}\Big|_{\lambda=0},
\end{aligned}
\qquad
\begin{aligned}
\zeta:\mathbb R&\to\mathbb R,\\
t&\mapsto\frac{\partial\theta_\lambda(t)}{\partial\lambda}\Big|_{\lambda=0},
\end{aligned}
\qquad
\begin{aligned}
K:\mathrm{Conf}\times\mathbb R&\to\mathbb R,\\
(q,t)&\mapsto\frac{\partial F_\lambda(q,t)}{\partial\lambda}\Big|_{\lambda=0}.
\end{aligned}
\right.
\tag{1.14}
```

$`(X,\zeta)`$ is the generator of the subgroup, with $`\Phi_\lambda`$ its flow:

- $`\partial_\lambda\phi_\lambda(q,t)=X\bigl(\phi_\lambda(q,t),\,\theta_\lambda(t)\bigr)`$;
- $`\partial_\lambda\theta_\lambda(t)=\zeta\bigl(\theta_\lambda(t)\bigr)`$.

Then

```math
\left.
\mathcal Q(x,y,t):=\sum_{a=1}^n\frac{\partial L}{\partial y_a}(x,y,t)\,X_a(x,t)
-\zeta(t)\Bigl(\sum_{a=1}^n\frac{\partial L}{\partial y_a}(x,y,t)\,y_a-L(x,y,t)\Bigr)
-K(x,t)
\right.
\tag{1.15}
```

is a conserved quantity.

**Proof**

Each $`(\phi_\lambda,\theta_\lambda)`$ satisfies (1.12) with $`F_\lambda`$. Differentiating (1.12) with respect to $`\lambda`$ at $`\lambda=0`$ gives, for all $`(x,y,t)`$,

```math
\left.
\sum_{a=1}^n\biggl[\frac{\partial L}{\partial x_a}\,X_a
+\frac{\partial L}{\partial y_a}\Bigl(\sum_{b=1}^n\frac{\partial X_a}{\partial q_b}\,y_b+\frac{\partial X_a}{\partial t}\Bigr)\biggr]
-\dot\zeta\Bigl(\sum_{a=1}^n\frac{\partial L}{\partial y_a}\,y_a-L\Bigr)
+\frac{\partial L}{\partial t}\,\zeta
=\sum_{a=1}^n\frac{\partial K}{\partial q_a}\,y_a+\frac{\partial K}{\partial t},
\right.
\tag{1.16}
```

with $`L`$ and its partial derivatives evaluated at $`(x,y,t)`$, $`X,K`$ at $`(x,t)`$, and $`\zeta`$ at $`t`$. Let $`\bar C`$ be a solution and write $`L\big|_{\bar C}:=L\bigl(\bar C(t),\dot{\bar C}(t),t\bigr)`$, and likewise $`\frac{\partial L}{\partial t}\big|_{\bar C}`$. Evaluating (1.16) at $`\bigl(\bar C(t),\dot{\bar C}(t),t\bigr)`$, and applying the chain rule and (1.7) also to $`L\big|_{\bar C}`$,

```math
\left.
\begin{aligned}
\frac{d}{dt}\Bigl(\sum_{a=1}^n\frac{\partial L}{\partial y_a}\Big|_{\bar C}\,X_a\bigl(\bar C(t),t\bigr)-K\bigl(\bar C(t),t\bigr)\Bigr)
&=\dot\zeta(t)\Bigl(\sum_{a=1}^n\frac{\partial L}{\partial y_a}\Big|_{\bar C}\,\dot{\bar C}_a(t)-L\big|_{\bar C}\Bigr)-\zeta(t)\,\frac{\partial L}{\partial t}\Big|_{\bar C},\\
\frac{d}{dt}\Bigl(\sum_{a=1}^n\frac{\partial L}{\partial y_a}\Big|_{\bar C}\,\dot{\bar C}_a(t)-L\big|_{\bar C}\Bigr)
&=-\frac{\partial L}{\partial t}\Big|_{\bar C}.
\end{aligned}
\right.
\tag{1.17}
```

Substituting the second line into the first gives $`\frac{d}{dt}\mathcal Q\bigl(\bar C(t),\dot{\bar C}(t),t\bigr)=0`$. $`\square`$

**(1) Time Translation and Energy**

Take $`\phi_\lambda(q,t)=q`$ and $`\theta_\lambda(t)=t+\lambda`$, so that $`X=0`$ and $`\zeta=1`$. If $`\partial L/\partial t=0`$, then (1.12) holds with $`F_\lambda=0`$ (hence $`K=0`$), and (1.15) gives $`\mathcal Q=-E`$, with the energy

```math
\left.
E(x,y,t):=\sum_{a=1}^n\frac{\partial L}{\partial y_a}(x,y,t)\,y_a-L(x,y,t),
\right.
\tag{1.18}
```

so $`E`$ is a conserved quantity. More generally, by the second line of (1.17), $`\frac{d}{dt}E\bigl(\bar C(t),\dot{\bar C}(t),t\bigr)=-\frac{\partial L}{\partial t}\big|_{\bar C}`$ along every solution $`\bar C`$.

**(2) Translations and Momentum**

Let $`\mathrm{Conf}=\mathbb R^n`$ and fix $`k\in\mathbb R^n`$. Take $`\phi_\lambda(q,t)=q+\lambda k`$ and $`\theta_\lambda(t)=t`$, so that $`X=k`$ and $`\zeta=0`$. If $`\sum_ak_a\,\partial L/\partial x_a=0`$, then (1.12) holds with $`F_\lambda=0`$ (hence $`K=0`$), and (1.15) gives the conserved quantity

```math
\left.
\mathcal Q(x,y,t)=\sum_{a=1}^nk_a\,\frac{\partial L}{\partial y_a}(x,y,t).
\right.
\tag{1.19}
```

- For $`k`$ the $`b`$-th unit vector, the condition is $`\partial L/\partial x_b=0`$, and $`\partial L/\partial y_b`$ is conserved.
- For $`N`$ particles in space, $`q=(\mathbf x_1,\ldots,\mathbf x_N)`$ with $`\mathbf x_A\in\mathbb R^3`$, and correspondingly $`y=(\mathbf y_1,\ldots,\mathbf y_N)`$, take $`k=(\mathbf e,\ldots,\mathbf e)`$ for a fixed $`\mathbf e\in\mathbb R^3`$. Then $`\phi_\lambda`$ translates every particle by $`\lambda\mathbf e`$, and the conserved quantity is $`\sum_{A=1}^N\mathbf e\cdot\frac{\partial L}{\partial\mathbf y_A}`$, the component of the total momentum along $`\mathbf e`$.

**(3) Galilean Boosts**

Let $`\mathrm{Conf}=\mathbb R^n`$, $`L(x,y,t)=\frac m2\sum_{a=1}^ny_a^2`$ ($`m>0`$), and fix $`k\in\mathbb R^n`$. Take $`\phi_\lambda(q,t)=q+\lambda t\,k`$ and $`\theta_\lambda(t)=t`$, so that $`X(q,t)=t\,k`$ and $`\zeta=0`$. Expanding the left side of (1.12) gives $`\frac m2\sum_{a=1}^n(y_a+\lambda k_a)^2=L(x,y,t)+m\lambda\sum_{a=1}^nk_a\,y_a+\frac m2\lambda^2\sum_{a=1}^nk_a^2`$, so (1.12) holds with $`F_\lambda`$ below, and (1.15) gives the conserved quantity $`\mathcal Q`$:

```math
\left.
\begin{aligned}
F_\lambda(q,t)&=m\lambda\sum_{a=1}^nk_a\,q_a+\frac m2\lambda^2t\sum_{a=1}^nk_a^2,\qquad
K(q,t)=m\sum_{a=1}^nk_a\,q_a,\\
\mathcal Q(x,y,t)&=m\sum_{a=1}^nk_a\,(t\,y_a-x_a).
\end{aligned}
\right.
\tag{1.20}
```

Here $`F_\lambda\neq0`$, and $`\mathcal Q`$ depends explicitly on $`t`$. Along a solution $`\bar C`$, $`\sum_ak_a\,\dot{\bar C}_a`$ is constant by (2), and conservation of $`\mathcal Q`$ reads $`\sum_ak_a\,\bar C_a(t)=\sum_ak_a\,\bar C_a(0)+t\sum_ak_a\,\dot{\bar C}_a(0)`$.

<br><br>

<a id="hamiltonian-formalism"></a>
### 1.2 Hamiltonian Formalism


<a id="dynamical-systems"></a>
#### Dynamical Systems



**Definition**

- **State space**: an open set $`M\subset\mathbb R^N`$.
  - A state is a point $`z=(z_1,\ldots,z_N)\in M`$.
  - The $`z_i`$ are the state variables.
- **State transition function**: a smooth function

```math
\left.
\begin{aligned}
F:M&\to\mathbb R^N,\\
z&\mapsto F(z).
\end{aligned}
\right.
\tag{1.21}
```

- **Solutions**: smooth curves $`C:I\to M`$, with $`I\subset\mathbb R`$ an open interval, such that

```math
\left.
\dot C_A(t)=F_A\bigl(C(t)\bigr),\qquad A=1,\ldots,N.
\right.
\tag{1.22}
```

**(1) Determinism**

Since $`F`$ is smooth, for every $`t_0\in\mathbb R`$ and $`z^{(0)}\in M`$ there is a unique maximal solution $`C`$ with $`C(t_0)=z^{(0)}`$. The state at one time therefore determines the state at every later and every earlier time on its interval, and through each point of $`M`$ passes exactly one solution curve.

Assume every maximal solution is defined on all of $`\mathbb R`$. The flow of $`F`$ is

```math
\left.
\begin{aligned}
\Phi_t:M&\to M,\\
z^{(0)}&\mapsto C(t),
\end{aligned}
\right.
\tag{1.23}
```

where $`C`$ is the solution with $`C(0)=z^{(0)}`$. It satisfies

- $`\partial_t\Phi_t(z)=F\bigl(\Phi_t(z)\bigr)`$ and $`\Phi_0=\mathrm{id}`$;
- $`\Phi_t\circ\Phi_s=\Phi_{t+s}`$, since $`F`$ does not depend on $`t`$, so each $`\Phi_t`$ is a diffeomorphism with inverse $`\Phi_{-t}`$.

**(2) Volume in State Space**

For a region $`D\subset M`$, write $`\mathrm{vol}(D):=\int_Dd^Nz`$ and $`J_t:=\frac{\partial\Phi_t}{\partial z}`$ for the Jacobian matrix of $`\Phi_t`$. Differentiating $`\partial_t\Phi_t=F\circ\Phi_t`$ with respect to $`z`$ and using Jacobi's formula $`d\det J=\det J\,\mathop{\rm tr}\nolimits (J^{-1}dJ)`$,

```math
\left.
\partial_tJ_t=\Bigl(\frac{\partial F}{\partial z}\circ\Phi_t\Bigr)J_t,
\qquad
\partial_t\det J_t=\Bigl(\sum_{A=1}^N\frac{\partial F_A}{\partial z_A}\circ\Phi_t\Bigr)\det J_t.
\right.
\tag{1.24}
```

The volume of the image evolves according to

```math
\left.
\frac{d}{dt}\mathrm{vol}\bigl(\Phi_t(D)\bigr)
=\frac{d}{dt}\int_Dd^Nz\,\det J_t
=\int_{\Phi_t(D)}d^Nz\,\sum_{A=1}^N\frac{\partial F_A}{\partial z_A}.
\right.
\tag{1.25}
```

Hence $`\mathrm{vol}(\Phi_t(D))`$ is constant for every $`D`$ if and only if $`\sum_A\partial F_A/\partial z_A=0`$.

<br><br>

<a id="hamiltonian-mechanics"></a>
#### Hamiltonian Formalism

**Definition**

Consider a system with $`n`$ degrees of freedom.

- **Phase space**: an open set $`M\subset\mathbb R^{2n}`$.
  - A state is a point $`z=(q_1,\ldots,q_n,p_1,\ldots,p_n)\in M`$.
  - The $`q_a`$ are the generalized coordinates and the $`p_a`$ the momenta.

- **Observables**: smooth functions

```math
\left.
\begin{aligned}
f:M\times\mathbb R&\to\mathbb R,\\
(z,t)&\mapsto f(z,t).
\end{aligned}
\right.
\tag{1.26}
```

The canonical coordinates $`q_a,p_a`$ are observables with no explicit time dependence.

- **Dynamical structure**:
  - The Poisson bracket of two observables $`f,g`$ at fixed $`t`$ is

```math
\left.
\{f,g\}_{\mathrm{PB}}:=\sum_{a=1}^n\left(
\frac{\partial f}{\partial q_a}\frac{\partial g}{\partial p_a}
-\frac{\partial f}{\partial p_a}\frac{\partial g}{\partial q_a}\right).
\right.
\tag{1.27}
```

  - The Hamiltonian is a smooth function

```math
\left.
\begin{aligned}
H:M\times\mathbb R&\to\mathbb R,\\
(z,t)&\mapsto H(z,t).
\end{aligned}
\right.
\tag{1.28}
```

- **Solutions**: smooth curves $`C:I\to M`$, with $`I\subset\mathbb R`$ an open interval, satisfying Hamilton's equations,

```math
\left.
\begin{gathered}
\frac{d}{dt}q_a\bigl(C(t)\bigr)=\frac{\partial H}{\partial p_a}\bigl(C(t),t\bigr),\qquad
\frac{d}{dt}p_a\bigl(C(t)\bigr)=-\frac{\partial H}{\partial q_a}\bigl(C(t),t\bigr),\\
\Longleftrightarrow\qquad
\frac{d}{dt}f\bigl(C(t),t\bigr)=\frac{\partial f}{\partial t}\bigl(C(t),t\bigr)
+\{f,H\}_{\mathrm{PB}}\bigl(C(t),t\bigr)\quad\text{for every observable }f.
\end{gathered}
\right.
\tag{1.29}
```

The chain rule gives the second line, and taking $`f=q_a,p_a`$ recovers the first. The right-hand sides of (1.29) are smooth, so for every $`t_0\in\mathbb R`$ and $`z^{(0)}\in M`$ there is a unique maximal solution with $`C(t_0)=z^{(0)}`$. If $`H`$ has no explicit time dependence, (1.29) is (1.22) with $`N=2n`$ and $`F_A=\{z_A,H\}_{\mathrm{PB}}`$. Under the completeness assumption of (1.23), $`C(t)=\Phi_{t-t_0}(z^{(0)})`$.

<br><br>

<a id="hamiltonian-symmetry"></a>
#### Symmetries and Noether's Theorem

**Transformations**

- **Transformation**: a pair $`(\phi_t,\sigma)`$ with $`\sigma\in\{+1,-1\}`$ and

```math
\left.
\begin{aligned}
\phi_t:M&\to M,\\
z&\mapsto\phi_t(z).
\end{aligned}
\right.
\tag{1.30}
```

Each $`\phi_t`$ is a diffeomorphism and $`(z,t)\mapsto\phi_t(z)`$ is smooth. The transformation has no explicit time dependence if $`\phi_t`$ is independent of $`t`$.

- **Action on curves**: the image of $`C:I\to M`$ is

```math
\left.
\begin{aligned}
C':\sigma I&\to M,\\
t&\mapsto C'(t):=\phi_t\bigl(C(\sigma t)\bigr),
\end{aligned}
\qquad \sigma I:=\{\sigma t\mid t\in I\}.
\right.
\tag{1.31}
```

The sign $`\sigma=+1`$ preserves the direction of time and $`\sigma=-1`$ reverses it. At each $`t`$ the transformed canonical coordinates are

```math
\left.
Q_a:=q_a\circ\phi_t,\qquad P_a:=p_a\circ\phi_t.
\right.
\tag{1.32}
```

For an observable $`f`$ write $`f\circ\phi_t`$ for composition in the state variable at fixed $`t`$. Its value at the transformed state is

```math
\left.
(f\circ\phi_t)(z,t)=f\bigl(\phi_t(z),t\bigr)
=f\bigl(Q_1(z),\ldots,Q_n(z),P_1(z),\ldots,P_n(z),t\bigr),
\right.
\tag{1.33}
```

where $`Q_a,P_a`$ on the right are taken at this $`t`$.

- **Canonical and anticanonical transformations**: a transformation satisfying

```math
\left.
\text{(i)}\qquad
\{f\circ\phi_t,\,g\circ\phi_t\}_{\mathrm{PB}}
=\sigma\,\{f,g\}_{\mathrm{PB}}\circ\phi_t
\right.
\tag{1.34}
```

for each $`t`$ and all time-independent $`f,g`$ is called canonical for $`\sigma=+1`$ and anticanonical for $`\sigma=-1`$.

Write $`z_A`$, $`A=1,\ldots,2n`$, for all phase-space coordinates, $`Z_A:=z_A\circ\phi_t`$, and $`\omega_{AB}:=\{z_A,z_B\}_{\mathrm{PB}}`$. The matrix $`\omega`$ is constant, antisymmetric and invertible by (1.27). The chain rule gives

```math
\left.
\begin{aligned}
\{f\circ\phi_t,\,g\circ\phi_t\}_{\mathrm{PB}}
&=\sum_{A,B}\Bigl(\frac{\partial f}{\partial z_A}\circ\phi_t\Bigr)
\Bigl(\frac{\partial g}{\partial z_B}\circ\phi_t\Bigr)\{Z_A,Z_B\}_{\mathrm{PB}},\\
\{f,g\}_{\mathrm{PB}}\circ\phi_t
&=\sum_{A,B}\Bigl(\frac{\partial f}{\partial z_A}\circ\phi_t\Bigr)
\Bigl(\frac{\partial g}{\partial z_B}\circ\phi_t\Bigr)\omega_{AB}.
\end{aligned}
\right.
\tag{1.35}
```

Taking $`f=z_A`$, $`g=z_B`$ gives the necessary coordinate conditions. By (1.35) these also suffice,

```math
\left.
\begin{aligned}
\{Q_a,Q_b\}_{\mathrm{PB}}=\{P_a,P_b\}_{\mathrm{PB}}=0,\qquad
\{Q_a,P_b\}_{\mathrm{PB}}=\sigma\delta_{ab}
\quad\Longleftrightarrow\quad
\{Z_A,Z_B\}_{\mathrm{PB}}=\sigma\omega_{AB}.
\end{aligned}
\right.
\tag{1.36}
```

- **Compensating function**: for a transformation satisfying (i), let $`v`$ denote its drift. A compensating function is a smooth function $`K`$ satisfying

```math
\left.
\begin{aligned}
K:M\times\mathbb R&\to\mathbb R,\\
(z,t)&\mapsto K(z,t),
\end{aligned}
\qquad
\begin{aligned}
v_A(z,t)&:=\left(\frac{\partial(\phi_t)_A}{\partial t}\right)\bigl(\phi_t^{-1}(z)\bigr),\\
v_A(z,t)&=\{z_A,K\}_{\mathrm{PB}}(z,t),\qquad A=1,\ldots,2n.
\end{aligned}
\right.
\tag{1.37}
```

Two such functions have the same gradient in $`z`$. On connected $`M`$ they therefore differ by a function of $`t`$ alone. For a time-independent transformation $`v=0`$ and one can take $`K=0`$.

If $`M`$ is simply connected, every transformation satisfying (i) has a compensating function. Fix $`t_0`$ and set $`\psi_s:=\phi_{t_0+s}\circ\phi_{t_0}^{-1}`$. Substitution of $`f\circ\phi_{t_0}^{-1},g\circ\phi_{t_0}^{-1}`$ in (i) gives the same sign $`\sigma`$ for the inverse, so $`\psi_s`$ has sign $`\sigma^2=1`$. Also $`\psi_0=\mathrm{id}`$ and $`\partial_s\psi_s|_{s=0}=v(\cdot,t_0)`$. Write $`v_A=\sum_B\omega_{AB}Y_B`$. Differentiation of $`\{(\psi_s)_A,(\psi_s)_B\}_{\mathrm{PB}}=\omega_{AB}`$ at $`s=0`$ gives

```math
\left.
0=\{v_A,z_B\}_{\mathrm{PB}}+\{z_A,v_B\}_{\mathrm{PB}}
=\sum_{C,D}\omega_{AC}\omega_{BD}
\left(\frac{\partial Y_D}{\partial z_C}-\frac{\partial Y_C}{\partial z_D}\right).
\right.
\tag{1.38}
```

Since $`\omega`$ is invertible, $`\partial Y_D/\partial z_C=\partial Y_C/\partial z_D`$. On simply connected $`M`$, the integral $`\int_0^1\sum_B Y_B(\gamma(u),t_0)\dot\gamma_B(u)\,du`$ has the same value for every piecewise smooth path $`\gamma`$ from a fixed $`z_0`$ to $`z`$. Its value $`K(z,t_0)`$ has $`\partial K/\partial z_B=Y_B`$. Normalize $`K(z_0,t)=0`$ for all $`t`$. Near any endpoint the integral may be taken along a fixed path followed by a straight segment to $`z`$, so it is smooth in $`(z,t)`$. This proves (1.37). On a multiply connected $`M`$ a global $`K`$ can fail to exist.

**Symmetry Transformations**

- **Symmetry transformation**: a transformation satisfying (i) for which there exist a compensating function $`K`$ and a function $`c`$ of $`t`$ alone such that

```math
\left.
\text{(ii)}\qquad
H\bigl(\phi_t^{-1}(z),\sigma t\bigr)+K(z,t)=H(z,t)+c(t)
\qquad\text{for all }(z,t)\in M\times\mathbb R.
\right.
\tag{1.39}
```

The freedom to add a function of $`t`$ to $`K`$ shifts $`c`$ by the same function. Thus (ii) is independent of this choice, and replacing $`K`$ by $`K-c`$ sets $`c=0`$.

Let $`(\phi_t,\sigma)`$ satisfy (i), $`C`$ be a solution, and $`f`$ have no explicit time dependence. Write $`x=C(\sigma t)`$, $`z=C'(t)=\phi_t(x)`$ for this calculation. Differentiation of (1.31) gives

```math
\left.
\begin{aligned}
\frac{d}{dt}f(C'(t))
&=\sum_A\frac{\partial f}{\partial z_A}(z)v_A(z,t)
+\sigma\{f\circ\phi_t,H(\cdot,\sigma t)\}_{\mathrm{PB}}(x)\\
&=\sum_A\frac{\partial f}{\partial z_A}(z)v_A(z,t)
+\{f,H(\phi_t^{-1}(\cdot),\sigma t)\}_{\mathrm{PB}}(z),
\end{aligned}
\right.
\tag{1.40}
```

where the second line uses (i) and $`\sigma^2=1`$. If $`K`$ exists, (1.37) then gives

```math
\left.
\frac{d}{dt}f(C'(t))
=\bigl\{f,H(\phi_t^{-1}(\cdot),\sigma t)+K(\cdot,t)\bigr\}_{\mathrm{PB}}(C'(t)).
\right.
\tag{1.41}
```

Under (ii), taking $`f=z_A`$ gives Hamilton's equations for $`C'`$. Conversely, suppose every solution maps to a solution. For any $`(z,t)`$ there is a solution through $`\phi_t^{-1}(z)`$ at time $`\sigma t`$. Taking $`f=z_A`$ in (1.40) on this solution gives

```math
\left.
v_A(z,t)=\bigl\{z_A,H(\cdot,t)-H(\phi_t^{-1}(\cdot),\sigma t)\bigr\}_{\mathrm{PB}}(z).
\right.
\tag{1.42}
```

The difference of the two Hamiltonians is itself a compensating function with $`c=0`$, on any $`M`$. In particular, on connected $`M`$ a transformation satisfying (i) maps every solution to a solution if and only if (ii) holds, with any compensating function and the corresponding $`c(t)`$.

For a time-independent transformation take $`K=0`$. If $`\sigma=+1`$ and $`c=0`$, (ii) reduces to $`H\circ\phi=H`$ at fixed $`t`$. If $`\sigma=-1`$, it reads $`H(\phi^{-1}(z),-t)=H(z,t)+c(t)`$. Example (4) gives a time-dependent transformation with $`\sigma=+1`$.

**Conserved Quantities**

- **Conserved quantity**: an observable $`f`$ such that $`f(C(t),t)`$ is independent of $`t`$ for every solution $`C`$.

By (1.29) and existence of a solution through each $`(z,t)`$, this is equivalent to

```math
\left.
\frac{\partial f}{\partial t}+\{f,H\}_{\mathrm{PB}}=0.
\right.
\tag{1.43}
```

**Noether's Theorem**

Let $`(\phi_{\lambda,t},+1)`$, $`\lambda\in\mathbb R`$, be a one-parameter subgroup of symmetry transformations. The sign is $`+1`$ throughout since $`\sigma_\lambda`$ is continuous and $`\sigma_0=+1`$. Assume that

- $`\phi_{\lambda,t}\circ\phi_{\mu,t}=\phi_{\lambda+\mu,t}`$ and $`\phi_{0,t}=\mathrm{id}`$ for each $`t`$;
- $`(\lambda,z,t)\mapsto\phi_{\lambda,t}(z)`$ is smooth, and the compensating functions $`K_\lambda`$ and shifts $`c_\lambda`$ in (ii) depend smoothly on $`\lambda`$.

The generator is

```math
\left.
\begin{aligned}
X:M\times\mathbb R&\to\mathbb R^{2n},\\
(z,t)&\mapsto X(z,t):=\left.\frac{\partial\phi_{\lambda,t}(z)}{\partial\lambda}\right|_{\lambda=0}.
\end{aligned}
\right.
\tag{1.44}
```

For fixed $`t`$ the subgroup law gives $`\partial_\lambda\phi_{\lambda,t}=X(\cdot,t)\circ\phi_{\lambda,t}`$.

If $`M`$ is simply connected, there is a smooth $`G:M\times\mathbb R\to\mathbb R`$, unique up to addition of a function of $`t`$, such that

```math
\left.
X_A=\{z_A,G\}_{\mathrm{PB}},\qquad A=1,\ldots,2n.
\right.
\tag{1.45}
```

The function of $`t`$ may be chosen so that $`G`$ is conserved,

```math
\left.
\frac{\partial G}{\partial t}+\{G,H\}_{\mathrm{PB}}=0.
\right.
\tag{1.46}
```

Together (1.45) and (1.46) determine $`G`$ up to an additive constant.

**Proof**

At fixed $`t`$, differentiate (i) at $`\lambda=0`$. The calculation (1.38) with $`X`$ in place of $`v`$ shows that $`Y=\omega^{-1}X`$ is a gradient. The same base-point normalization gives a smooth $`G(z,t)`$ satisfying (1.45). Its gradient in $`z`$ fixes it up to a function of $`t`$.

Since $`\phi_{0,t}=\mathrm{id}`$, the derivatives of $`\phi_{\lambda,t}`$ and $`\phi_{\lambda,t}^{-1}`$ at $`\lambda=0`$ are $`X`$ and $`-X`$, respectively. The drift of $`\phi_{\lambda,t}`$ and its compensating function satisfy

```math
\left.
\begin{aligned}
v^{(\lambda)}_A(z,t)
&=\left(\partial_t(\phi_{\lambda,t})_A\right)(\phi_{\lambda,t}^{-1}(z))
=\lambda\,\partial_t X_A(z,t)+O(\lambda^2),\\
\left\{z_A,\left.\partial_\lambda K_\lambda\right|_{\lambda=0}\right\}_{\mathrm{PB}}
&=\partial_t X_A=\{z_A,\partial_t G\}_{\mathrm{PB}}.
\end{aligned}
\right.
\tag{1.47}
```

Thus $`\left.\partial_\lambda K_\lambda\right|_{\lambda=0}-\partial_t G`$ depends only on $`t`$. Differentiating (ii) at $`\lambda=0`$ gives

```math
\left.
-\sum_A\frac{\partial H}{\partial z_A}X_A
+\left.\partial_\lambda K_\lambda\right|_{\lambda=0}
=\{G,H\}_{\mathrm{PB}}+\left.\partial_\lambda K_\lambda\right|_{\lambda=0}
=\left.\partial_\lambda c_\lambda\right|_{\lambda=0}.
\right.
\tag{1.48}
```

Hence $`\partial_tG+\{G,H\}_{\mathrm{PB}}`$ depends only on $`t`$. Subtracting its time integral from $`G`$ gives (1.46) and leaves (1.45) intact. Two conserved choices differ by a function of $`t`$ with zero derivative. $`\square`$

For a time-independent family take $`K_\lambda=0`$. If $`H`$ is also time independent and $`c_\lambda=0`$, the base-point normalized $`G`$ is time independent and (1.46) reduces to $`\{G,H\}_{\mathrm{PB}}=0`$. With nonzero $`c_\lambda`$ the conserved $`G`$ can depend explicitly on $`t`$.

**Lemma** (Hamiltonian flows are canonical). Let $`G`$ be smooth on $`M\times\mathbb R`$. If at each fixed $`t`$ the flow $`\phi_{\lambda,t}`$ of $`X_A=\{z_A,G\}_{\mathrm{PB}}`$ exists for all $`\lambda`$, then $`(\phi_{\lambda,t},+1)`$ satisfies (i).

**Proof**

Set $`J_\lambda:=\partial\phi_{\lambda,t}/\partial z`$ and $`(\partial^2G)_{AB}:=\partial^2G/\partial z_A\partial z_B`$. At fixed $`t`$, differentiating the flow equation in $`z`$ gives

```math
\left.
\begin{aligned}
\partial_\lambda J_\lambda
&=\omega\bigl(\partial^2G\circ\phi_{\lambda,t}\bigr)J_\lambda,\qquad J_0=I_{2n},\\
\partial_\lambda(J_\lambda^T\omega^{-1}J_\lambda)
&=J_\lambda^T\left[
  \bigl(\omega(\partial^2G\circ\phi_{\lambda,t})\bigr)^T\omega^{-1}
  +\omega^{-1}\omega(\partial^2G\circ\phi_{\lambda,t})\right]J_\lambda=0.
\end{aligned}
\right.
\tag{1.49}
```

The Hessian is symmetric and $`\omega^T=-\omega`$, so $`J_\lambda^T\omega^{-1}J_\lambda=\omega^{-1}`$. Inverting gives $`J_\lambda\omega J_\lambda^T=\omega`$, which is (1.36) with $`\sigma=+1`$. Also $`\sum_A\partial X_A/\partial z_A=\sum_{A,B}\omega_{AB}(\partial^2G)_{AB}=0`$, so (1.25) gives preservation of phase-space volume. $`\square`$

**Converse**. Let $`G`$ satisfy (1.46). If at each fixed $`t`$ the flow of $`X_A=\{z_A,G\}_{\mathrm{PB}}`$ exists for every $`\lambda`$, it forms a one-parameter subgroup of symmetry transformations $`(\phi_{\lambda,t},+1)`$ with generator $`X`$ and

```math
\left.
K_\lambda(z,t)=H(z,t)-H(\phi_{\lambda,t}^{-1}(z),t),\qquad c_\lambda(t)=0.
\right.
\tag{1.50}
```

This implication holds without a simple-connectivity assumption.

**Proof**

The lemma gives (i). Let $`C`$ be a solution, put $`C_\lambda(t):=\phi_{\lambda,t}(C(t))`$ and write $`X^H_A:=\{z_A,H\}_{\mathrm{PB}}`$. Define $`D_\lambda(t):=\partial_t C_\lambda(t)-X^H(C_\lambda(t),t)`$. Differentiating $`\partial_\lambda C_\lambda=X(C_\lambda,t)`$ gives

```math
\left.
\partial_\lambda D_{\lambda,A}=\sum_B\frac{\partial X_A}{\partial z_B}D_{\lambda,B}
+\left[\frac{\partial X_A}{\partial t}
+\sum_B\left(X^H_B\frac{\partial X_A}{\partial z_B}
-X_B\frac{\partial X^H_A}{\partial z_B}\right)\right],
\right.
\tag{1.51}
```

where the fields and their derivatives are evaluated at $`(C_\lambda(t),t)`$. Write $`\partial_B:=\partial/\partial z_B`$. Since $`\omega`$ is constant, $`\omega_{BD}=-\omega_{DB}`$ and the partial derivatives in $`z`$ commute,

```math
\left.
\begin{aligned}
\sum_B\left(X^H_B\,\partial_B X_A-X_B\,\partial_B X^H_A\right)
&=\sum_{B,C,D}\omega_{AC}\omega_{BD}
\left[(\partial_D H)\,\partial_B\partial_C G-(\partial_D G)\,\partial_B\partial_C H\right]\\
&=\sum_C\omega_{AC}\partial_C
\left(\sum_{B,D}\omega_{BD}(\partial_B G)(\partial_D H)\right)
=\{z_A,\{G,H\}_{\mathrm{PB}}\}_{\mathrm{PB}}.
\end{aligned}
\right.
\tag{1.52}
```

The square bracket in (1.51) is therefore $`\{z_A,\partial_tG+\{G,H\}_{\mathrm{PB}}\}_{\mathrm{PB}}=0`$. At each $`t`$, (1.51) is a homogeneous linear equation in $`\lambda`$ with $`D_0(t)=0`$, hence $`D_\lambda(t)=0`$. Each $`C_\lambda`$ solves Hamilton's equations, and (1.42) gives (ii) with (1.50). The subgroup law and generator follow from the flow equation. $`\square`$

**(1) Time Evolution and Energy**

If $`H`$ has no explicit time dependence, then $`G=H`$ satisfies (1.46), and $`X_A=\{z_A,H\}_{\mathrm{PB}}=F_A`$. If its flow is complete as in (1.23), it is $`\Phi_\lambda`$, independent of $`t`$, and the lemma and the converse give a symmetry transformation for every $`\lambda`$. For general $`H`$, (1.29) gives

```math
\left.
\frac{d}{dt}H(C(t),t)=\frac{\partial H}{\partial t}(C(t),t).
\right.
\tag{1.53}
```

**(2) Translations and Momentum**

Let $`M=\mathbb R^{2n}`$ and fix $`k\in\mathbb R^n`$. The time-independent translation $`\phi_\lambda(q,p)=(q+\lambda k,p)`$ satisfies (1.36) with $`\sigma=+1`$, and we take $`K_\lambda=0`$. If $`\sum_ak_a\,\partial H/\partial q_a=0`$ everywhere, then $`H(q-\lambda k,p,t)=H(q,p,t)`$ for all $`\lambda`$, so (ii) holds with $`c_\lambda=0`$. The generator is $`X=(k,0)`$ and the conserved quantity is

```math
\left.
G=\sum_{a=1}^nk_a\,p_a.
\right.
\tag{1.54}
```

- For $`k`$ the $`b`$-th unit vector, the condition is $`\partial H/\partial q_b=0`$, and $`p_b`$ is conserved. For example, for $`H=\sum_ap_a^2/2m`$ every $`p_a`$ is conserved.
- For $`N`$ particles, $`q=(\mathbf x_1,\ldots,\mathbf x_N)`$ and $`p=(\mathbf p_1,\ldots,\mathbf p_N)`$, take $`k=(\mathbf e,\ldots,\mathbf e)`$. The conserved quantity is then $`\sum_{A=1}^N\mathbf e\cdot\mathbf p_A`$, the component of the total momentum along $`\mathbf e`$.

**(3) Time Reversal**

Let $`M=\mathbb R^{2n}`$. Take $`\phi_T(q,p):=(q,-p)`$, where the fixed label $`T`$ stands for time reversal. The transformation is time independent with $`\sigma=-1`$. Its coordinate brackets satisfy (1.36), with $`\{Q_a,P_b\}_{\mathrm{PB}}=-\delta_{ab}`$, so it is anticanonical. Taking $`K=0`$, (ii) reads

```math
\left.
H(q,-p,-t)=H(q,p,t)+c(t).
\right.
\tag{1.55}
```

If $`H`$ is time independent, the difference in (1.55) is constant. Applying $`\phi_T`$ twice gives $`2c=0`$. If $`H(q,-p)=H(q,p)`$, as for $`H=\sum_ap_a^2/2m+V(q)`$, then time reversal maps each solution to $`C'(t)=\phi_T(C(-t))`$.

**(4) Galilean Boosts**

Let $`M=\mathbb R^{2n}`$, $`H=\sum_ap_a^2/2m`$ with $`m>0`$, and fix $`k\in\mathbb R^n`$. Take $`\phi_{\lambda,t}(q,p):=(q+\lambda t\,k,p+m\lambda k)`$ and $`\sigma=+1`$. At fixed $`t`$ this translation satisfies (1.36). Its drift and the two sides of (ii) are related by

```math
\left.
\begin{aligned}
v&=(\lambda k,0),\qquad K_\lambda(q,p,t)=\lambda\sum_a k_a p_a,\\
H(\phi_{\lambda,t}^{-1}(z))+K_\lambda(z,t)
&=\sum_a\frac{(p_a-m\lambda k_a)^2}{2m}+\lambda\sum_a k_a p_a
=H(z)+\frac{m}{2}\lambda^2\sum_a k_a^2 .
\end{aligned}
\right.
\tag{1.56}
```

Thus (ii) holds with $`c_\lambda=\frac m2\lambda^2\sum_a k_a^2`$. The generator is $`X=(t\,k,m\,k)`$, with conserved quantity

```math
\left.
G(q,p,t)=\sum_a k_a(t\,p_a-m\,q_a),\qquad
\frac{\partial G}{\partial t}+\{G,H\}_{\mathrm{PB}}
=\sum_a k_a p_a-\sum_a k_a p_a=0.
\right.
\tag{1.57}
```

With $`p_a=my_a`$, this $`G`$ agrees with $`\mathcal Q`$ in (1.20).

<br><br>

<a id="classical-field"></a>
### 1.3 Definition of Classical Fields

<a id="lorentz-finite-representations"></a>
#### Finite-Dimensional Representations of $`SO(1,3)^+`$

A field transforms through a finite-dimensional representation $`D`$ ([Definition of Fields](#field-definition)); these representations are classified first.

- **Representation of $`SO(1,3)^+`$**: a smooth map

```math
\left.
\begin{aligned}
D:SO(1,3)^+&\to GL(n,\mathbb C),\\
\Lambda&\mapsto D(\Lambda),
\end{aligned}
\right.
\tag{1.58}
```

with $`D(\Lambda_1)D(\Lambda_2)=D(\Lambda_1\Lambda_2)`$ for all $`\Lambda_1,\Lambda_2\in SO(1,3)^+`$.

**Lie Algebra Representations**

For $`X,Y\in\mathfrak o(1,3)`$,

```math
\left.
\rho(X):=\frac{d}{dt}D(e^{tX})\Big|_{t=0}.
\right.
\tag{1.59}
```

Exponentiating gives

```math
\left.
D(e^{X})=e^{\rho(X)}.
\right.
\tag{1.60}
```

The differential preserves the Lie bracket,

```math
\left.
\rho([X,Y])=[\rho(X),\rho(Y)].
\right.
\tag{1.61}
```

(1.59)–(1.61) hold with any Lie group $`G`$ and its Lie algebra $`\mathfrak g`$ in place of $`SO(1,3)^+`$ and $`\mathfrak o(1,3)`$: a representation $`D`$ of $`G`$ induces a representation $`\rho`$ of $`\mathfrak g`$, a linear map $`\rho:\mathfrak g\to M_n(\mathbb C)`$ satisfying (1.61). This defines a map $`D\mapsto\rho`$ from the representations of $`G`$ to the representations of $`\mathfrak g`$.

- If $`G`$ is connected, the map is injective: every element of $`G`$ is a finite product of exponentials $`e^X`$, $`X\in\mathfrak g`$, so by (1.60) $`D`$ is determined by $`\rho`$.
- If $`G`$ is simply connected, the map is bijective: every representation of $`\mathfrak g`$ is induced by exactly one representation of $`G`$.

**Representations of $`\mathfrak o(1,3)`$**

By (0.37), $`J^i`$ and $`K^i`$ form a basis of $`\mathfrak o(1,3)`$, with commutators

```math
\left.
[J^i,J^j]=\epsilon_{ijk}J^k,\qquad
[J^i,K^j]=\epsilon_{ijk}K^k,\qquad
[K^i,K^j]=-\epsilon_{ijk}J^k.
\right.
\tag{1.62}
```

Let $`\rho`$ be a representation of $`\mathfrak o(1,3)`$, and define

```math
\left.
\begin{aligned}
A^i&:=\frac i2\bigl(\rho(J^i)+i\rho(K^i)\bigr),\\
B^i&:=\frac i2\bigl(\rho(J^i)-i\rho(K^i)\bigr).
\end{aligned}
\right.
\tag{1.63}
```

By (1.61) and (1.62),

```math
\left.
[A^i,A^j]=i\epsilon_{ijk}A^k,\qquad
[B^i,B^j]=i\epsilon_{ijk}B^k,\qquad
[A^i,B^j]=0.
\right.
\tag{1.64}
```

Conversely, (1.63) gives

```math
\left.
\rho(J^i)=-i\bigl(A^i+B^i\bigr),\qquad
\rho(K^i)=B^i-A^i,
\right.
\tag{1.65}
```

and for any matrices $`A^i`$, $`B^i`$ satisfying (1.64), (1.65) defines a representation $`\rho`$ of $`\mathfrak o(1,3)`$. 

By (1.64), $`-iA^i`$ and $`-iB^i`$ are two commuting representations of $`\mathfrak o(3)\cong\mathfrak{su}(2)`$, the Lie algebra spanned by the $`J^i`$ with the first relation in (1.62). A representation of $`\mathfrak o(1,3)`$ is therefore the same as two commuting representations of $`\mathfrak{su}(2)`$ on the same space.

The irreducible representations of $`\mathfrak{su}(2)`$ are $`V_j`$, $`j=0,\tfrac12,1,\ldots`$, with $`\dim V_j=2j+1`$ and basis $`|j,m\rangle`$, $`m=-j,\ldots,j`$. Let $`-iS^i_{(j)}`$ be the representation on $`V_j`$, so that $`S^3_{(j)}|j,m\rangle=m|j,m\rangle`$. Up to a change of basis, every finite-dimensional irreducible representation of $`\mathfrak o(1,3)`$ is $`V_{j_1}\otimes V_{j_2}`$ with

```math
\left.
A^i=S^i_{(j_1)}\otimes I_{2j_2+1},\qquad
B^i=I_{2j_1+1}\otimes S^i_{(j_2)},
\right.
\tag{1.66}
```

and every finite-dimensional representation is a direct sum of these. For $`X=\sum_i\theta^iJ^i+\sum_ib^iK^i`$ as in (0.37), (1.65) gives $`\rho(X)=-\sum_i(b^i+i\theta^i)A^i+\sum_i(b^i-i\theta^i)B^i`$, where the two sums commute, so by (1.66)

```math
\left.
e^{\rho(X)}=e^{-\sum_i(b^i+i\theta^i)S^i_{(j_1)}}\otimes e^{\sum_i(b^i-i\theta^i)S^i_{(j_2)}}.
\right.
\tag{1.67}
```

The irreducible representation (1.66) is denoted

```math
\left.
(j_1,j_2),\qquad j_1,j_2\in\{0,\tfrac12,1,\tfrac32,\ldots\},\qquad\dim=(2j_1+1)(2j_2+1).
\right.
\tag{1.68}
```

**Rotation by $`2\pi`$**

By (1.65), $`\rho(J^3)=-i(A^3+B^3)`$, so on $`(j_1,j_2)`$

```math
\left.
e^{2\pi J^3}=I_4,\qquad
e^{2\pi\rho(J^3)}=e^{-2\pi i(A^3+B^3)}=(-1)^{2(j_1+j_2)}I_n.
\right.
\tag{1.69}
```

So $`D(e^X):=e^{\rho(X)}`$ is a representation of $`SO(1,3)^+`$ only for integer $`j_1+j_2`$. For half-integer $`j_1+j_2`$ it is defined only up to sign; for the Dirac field, $`\Lambda_{\frac12}=-I_4`$ at $`\theta^3=2\pi`$.

**Projective Representations**

- **Projective representation of $`SO(1,3)^+`$**: a map $`D:SO(1,3)^+\to GL(n,\mathbb C)`$ with

```math
\left.
D(\Lambda_1)D(\Lambda_2)=c(\Lambda_1,\Lambda_2)\,D(\Lambda_1\Lambda_2),\qquad
c(\Lambda_1,\Lambda_2)\in\mathbb C\setminus\{0\}.
\right.
\tag{1.70}
```

On $`(j_1,j_2)`$ with half-integer $`j_1+j_2`$, choose for each $`\Lambda`$ one $`X`$ with $`e^X=\Lambda`$ and let $`D(\Lambda):=e^{\rho(X)}`$. Then

```math
\left.
D(\Lambda_1)D(\Lambda_2)=\pm D(\Lambda_1\Lambda_2),
\right.
\tag{1.71}
```

as shown after (1.78), so $`D`$ is a projective representation of $`SO(1,3)^+`$. No rescaling $`D(\Lambda)\to c(\Lambda)D(\Lambda)`$ with $`c(\Lambda)\in\mathbb C\setminus\{0\}`$ makes it a representation: $`e^{\pi J^1}`$ and $`e^{\pi J^2}`$ commute, while their images $`\pm e^{\pi\rho(J^1)}`$ and $`\pm e^{\pi\rho(J^2)}`$ anticommute,

```math
\left.
e^{\pi\rho(J^1)}e^{\pi\rho(J^2)}=-\,e^{\pi\rho(J^2)}e^{\pi\rho(J^1)},
\right.
\tag{1.72}
```

which follows from $`e^{\pi J^1}J^2e^{-\pi J^1}=-J^2`$, (1.61), and (1.69) with $`J^3`$ replaced by $`J^2`$.

**The Group $`SL(2,\mathbb C)`$**

```math
\left.
SL(2,\mathbb C):=\{g\in GL(2,\mathbb C)\mid\det g=1\}.
\right.
\tag{1.73}
```

For $`x\in\mathbb R^4`$, the matrix $`x\cdot\sigma:=x_\mu\sigma^\mu=x^0I_2-\mathbf x\cdot\boldsymbol\sigma`$ is Hermitian with $`\det(x\cdot\sigma)=x_\mu x^\mu`$, and every Hermitian $`2\times2`$ matrix has this form. For $`g\in SL(2,\mathbb C)`$, the matrix $`g\,(x\cdot\sigma)\,g^\dagger`$ is Hermitian, linear in $`x`$, and has the same determinant, so

```math
\left.
g\,(x\cdot\sigma)\,g^\dagger=:\bigl(\Lambda(g)x\bigr)\cdot\sigma
\right.
\tag{1.74}
```

defines $`\Lambda(g)\in O(1,3)`$. It satisfies

```math
\left.
\Lambda(g_1g_2)=\Lambda(g_1)\Lambda(g_2),\qquad
\Lambda(g_1)=\Lambda(g_2)\iff g_1=\pm g_2;
\right.
\tag{1.75}
```

the second relation holds because $`\Lambda(g)=I_4`$ requires $`gg^\dagger=I_2`$ and $`g\sigma^i=\sigma^ig`$, so $`g=\pm I_2`$.

On $`(\tfrac12,0)`$, $`A^i=\sigma^i/2`$ and $`B^i=0`$, so by (1.65), for $`X=\sum_i\theta^iJ^i+\sum_ib^iK^i`$ as in (0.37), $`\rho(X)=-\tfrac12(\mathbf b+i\boldsymbol\theta)\cdot\boldsymbol\sigma`$. These are all the traceless matrices in $`M_2(\mathbb C)`$. By (0.10), $`\rho(X)\,(x\cdot\sigma)+(x\cdot\sigma)\,\rho(X)^\dagger=(Xx)\cdot\sigma`$, so

```math
\left.
\Lambda\bigl(e^{-\frac12(\mathbf b+i\boldsymbol\theta)\cdot\boldsymbol\sigma}\bigr)=e^{X}.
\right.
\tag{1.76}
```

Since $`SL(2,\mathbb C)`$ and $`SO(1,3)^+`$ are connected, $`g\mapsto\Lambda(g)`$ maps $`SL(2,\mathbb C)`$ onto $`SO(1,3)^+`$, and by (1.75) it is two-to-one.

$`SL(2,\mathbb C)`$ is simply connected, so every representation $`\rho`$ of $`\mathfrak o(1,3)`$ gives a representation $`D`$ of $`SL(2,\mathbb C)`$ with

```math
\left.
D\bigl(e^{-\frac12(\mathbf b+i\boldsymbol\theta)\cdot\boldsymbol\sigma}\bigr)=e^{\rho(X)}.
\right.
\tag{1.77}
```

On $`(\tfrac12,0)`$, $`D(g)=g`$. On $`(j_1,j_2)`$, since $`-I_2=e^{-i\pi\sigma^3}`$, (1.69) gives

```math
\left.
D(-I_2)=(-1)^{2(j_1+j_2)}I_n.
\right.
\tag{1.78}
```

For integer $`j_1+j_2`$, $`D(g)`$ depends only on $`\Lambda(g)`$, and $`D(\Lambda(g)):=D(g)`$ is a representation of $`SO(1,3)^+`$. For half-integer $`j_1+j_2`$, the $`D(\Lambda)`$ of (1.71) is $`D(g)`$ for one of the two $`g`$ with $`\Lambda(g)=\Lambda`$, and $`D(-g)=-D(g)`$, so $`D(\Lambda_1)D(\Lambda_2)=D(g_1g_2)=\pm D(\Lambda_1\Lambda_2)`$, which is (1.71).

<br><br>

<a id="field-definition"></a>
#### Definition of Fields

**Definition**

```math
\left.
\text{Field}:\text{Spacetime}\longrightarrow\text{Vector Space},
\right.
\tag{1.79}
```

```math
\left.
\Psi:\mathbb R^4\longrightarrow\mathbb R^n\ \text{or}\ \mathbb C^n
\right.
\tag{1.80}
```

Additional regularity conditions, such as $`C^\infty`$ smoothness, may be imposed.

Let $`D`$ be an $`n`$-dimensional representation of $`SL(2,\mathbb C)`$. For $`g\in SL(2,\mathbb C)`$ and $`a\in\mathbb R^4`$, write $`\Lambda:=\Lambda(g)`$, so that $`(\Lambda,a)\in ISO(1,3)^+`$. The space of fields $`\{\Psi\}`$ carries the representation

```math
\left.
\Psi\xrightarrow{\;(g,a)\;}U(g,a)\Psi,
\right.
\tag{1.81}
```

where $`U`$ is an infinite-dimensional representation that can be constructed from the finite-dimensional representation $`D`$:

```math
\left.
\begin{aligned}
[U(g,a)\Psi]_\alpha(x)
&:=D_{\alpha\beta}(g)
[(\Lambda,a)_*\Psi]_\beta(x)\\
&=D_{\alpha\beta}(g)
\Psi_\beta(\Lambda^{-1}x-\Lambda^{-1}a).
\end{aligned}
\right.
\tag{1.82}
```

It satisfies $`U(g_1,a_1)U(g_2,a_2)=U(g_1g_2,\Lambda(g_1)a_2+a_1)`$.

If $`D(-I_2)=I_n`$, then $`D(g)`$ and $`U(g,a)`$ depend on $`g`$ only through $`\Lambda`$; they are written $`D(\Lambda)`$ and $`U(\Lambda,a)`$, and $`U`$ is a representation of $`ISO(1,3)^+`$. In general, $`D(\Lambda)`$ and $`U(\Lambda,a)`$ stand for $`D(g)`$ and $`U(g,a)`$ with either of the two $`g`$ such that $`\Lambda(g)=\Lambda`$; by (1.78), they are defined up to sign on the components with half-integer $`j_1+j_2`$.

$`D`$ is recovered from $`U`$ through $`[U(g,0)\Psi](0)=D(g)\Psi(0)`$. Hence

```math
\left.
\begin{aligned}
\Psi_\alpha(x),\ \alpha=1,\ldots,n
&\quad\Longleftrightarrow\quad\text{infinite-dimensional representation }U(g,a)\\
&\quad\Longleftrightarrow\quad n\text{-dimensional representation }D(g)\text{ of }SL(2,\mathbb C).
\end{aligned}
\right.
\tag{1.83}
```

By (1.68) and (1.77), $`D`$ is a direct sum of representations $`(j_1,j_2)`$.

<br><br>

<a id="classical-dynamics"></a>
### 1.4 Dynamics of Classical Fields

<a id="field-theory-lagrangian"></a>
#### Lagrangian

Having defined classical fields, we now turn to their dynamics. In the Lagrangian formalism, this amounts to constructing a Lagrangian density for the fields.
In classical mechanics, the dynamical variables are the generalized coordinates $`q_a(t)`$, which depend only on time. In field theory, the dynamical variables are the field components $`\Psi_\alpha(x)`$, which depend on the spacetime point $`x=(t,\mathbf x)`$.

There are two ways to interpret $`x`$:

1. At fixed time $`t`$, the pair $`(\alpha,\mathbf x)`$ plays the role of the label $`a`$ in $`q_a(t)`$, so $`\Psi_\alpha(t,\mathbf x)`$ corresponds to $`q_a(t)`$.
2. More physically, the whole spacetime point $`x`$ plays the role of $`t`$ in classical mechanics, so $`\Psi_\alpha(x)`$ corresponds to $`q_a(t)`$.

**Definition**

- **Configuration space**: the fields $`\Psi`$, with $`\Psi(x)\in\mathbb R^n`$ or $`\mathbb C^n`$ at each $`x`$.
- **Dynamical structure**: the Lagrangian density, a smooth function

```math
\left.
\begin{aligned}
\mathcal L:(\mathbb R^n\ \text{or}\ \mathbb C^n)\times(\mathbb R^n\ \text{or}\ \mathbb C^n)^4&\to\mathbb R,\\
(\Psi_\alpha,\partial_\mu\Psi_\alpha)&\mapsto\mathcal L(\Psi_\alpha,\partial_\mu\Psi_\alpha),
\end{aligned}
\right.
\tag{1.84}
```

in which $`\partial_\mu\Psi_\alpha`$ are independent variables, with no explicit dependence on $`x`$.

- **Action**: the functional on fields, for any bounded region $`\Omega\subset\mathbb R^4`$,

```math
\left.
S[\Psi]:=\int_\Omega d^4x\,\mathcal L\bigl(\Psi_\alpha(x),\partial_\mu\Psi_\alpha(x)\bigr).
\right.
\tag{1.85}
```

- **Solutions**: fields $`\Psi`$ at which $`S`$ is stationary under variations vanishing on $`\partial\Omega`$,

```math
\left.
\frac{d}{ds}S[\Psi+s\eta]\Big|_{s=0}=0,
\right.
\tag{1.86}
```

for every smooth $`\eta`$ with $`\eta|_{\partial\Omega}=0`$ and every $`\Omega`$.

**Conditions on the Lagrangian Density**

For the local relativistic field theories considered here, we require:

- **Lorentz invariance:** the action constructed from $`\mathcal L`$ is a Lorentz scalar.
- **Reality:** the Lagrangian density $`\mathcal L`$ is real.
- **Locality:** $`\mathcal L`$ depends only on the fields and finitely many of their derivatives at the same spacetime point.

Further mathematical restrictions may be imposed as conventional choices rather than universal axioms; ultimately, the essential requirement is agreement with physical reality, so that the Lagrangian describes or explains at least part of the real world.




**Euler–Lagrange Equations**

As in (1.6), integrating by parts in (1.86) and using $`\eta|_{\partial\Omega}=0`$, $`\Psi`$ is a solution if and only if

```math
\left.
\partial_\mu\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}
-\frac{\partial\mathcal L}{\partial\Psi_\alpha}=0.
\right.
\tag{1.87}
```

**Hamiltonian Formulation**

For a regular Legendre transformation,

```math
\left.
\pi_\alpha:=\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}.
\right.
\tag{1.88}
```

The Hamiltonian density and Hamiltonian are

```math
\left.
\mathcal H:=\pi_\alpha\dot\Psi_\alpha-\mathcal L,\qquad H=\int d^3x\,\mathcal H.
\right.
\tag{1.89}
```

Hamilton’s equations read

```math
\left.
\dot\Psi_\alpha(t,\mathbf x)=\frac{\delta H}{\delta\pi_\alpha(t,\mathbf x)}, \qquad
\dot\pi_\alpha(t,\mathbf x)=-\frac{\delta H}{\delta\Psi_\alpha(t,\mathbf x)}.
\right.
\tag{1.90}
```

<br><br>

<a id="classical-noether"></a>
#### Symmetry Transformations and Noether's Theorem

**Transformations**

- **Transformation**: a one-parameter family $`\phi_\lambda`$ with $`\phi_0=\mathrm{id}`$, acting on spacetime and on the field,

```math
\left.
\begin{aligned}
\phi_\lambda:\mathbb R^4&\to\mathbb R^4,\\
x&\mapsto x'=\phi_\lambda(x),
\end{aligned}
\qquad
x'^\mu=:x^\mu+\delta x^\mu,\qquad
\Psi\mapsto\Psi',
\right.
\tag{1.91}
```

where the form of $`\Psi'`$ is given in (1.94) and (1.104): for $`\phi_\lambda=(\Lambda,a)`$ a Poincaré transformation, $`\Psi'=U(\Lambda,a)\Psi`$ of (1.82); for an internal transformation, $`x'=x`$ and $`\Psi'=g(\lambda)\Psi`$.

**Symmetry Transformations**

- **Symmetry transformation**: a transformation under which the action of every field is invariant for every region,

```math
\left.
S'=S\quad\text{for every }\Psi\text{ and every }\Omega,
\right.
\tag{1.92}
```

with $`S'`$ the action of $`\Psi'`$ over $`\phi_\lambda(\Omega)`$, written out in (1.96).

**Conserved Quantities**

- **Conserved quantity**: a functional $`\mathcal Q[\Psi,t]`$ of the field and its derivatives on the time slice $`t`$, such that $`\mathcal Q[\Psi,t]`$ is independent of $`t`$ for every solution $`\Psi`$ that, together with its first derivatives, falls off fast enough at spatial infinity.

**Noether's Theorem**

If $`\phi_\lambda`$ is a symmetry transformation, then

```math
\left.
\mathcal Q[\Psi,t]:=\int d^3x\left(
\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}
\frac{\partial\,\delta x^\nu}{\partial\lambda}
\partial_\nu\Psi_\alpha
-\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}
\frac{\partial\,\delta_0\Psi_\alpha}{\partial\lambda}
-\mathcal L\frac{\partial\,\delta x^0}{\partial\lambda}
\right)
\right.
\tag{1.93}
```

is a conserved quantity, where $`\delta_0\Psi_\alpha`$ is defined in (1.94), the derivatives with respect to $`\lambda`$ are taken at $`\lambda=0`$, and the fall-off condition makes the integral converge and the surface term in (1.102) vanish.

**Proof**

**(A) Coordinate Transformation**

Let $`x'=\phi_\lambda(x)`$, with $`\lambda`$ infinitesimal. Define two field variations:

```math
\left.
\begin{aligned}
\delta_0\Psi_\alpha(x)
&:=\Psi'_\alpha(x')-\Psi_\alpha(x)
=D_{\alpha\beta}(\Lambda)\Psi_\beta(x)-\Psi_\alpha(x),\\
\delta\Psi_\alpha(x)
&:=\Psi'_\alpha(x)-\Psi_\alpha(x)
=[U(\Lambda,a)\Psi]_\alpha(x)-\Psi_\alpha(x).
\end{aligned}
\right.
\tag{1.94}
```

Here $`\Psi'`$ is the transformed field. Using the pushforward $`(\phi_\lambda)_*\Psi:=\Psi\circ\phi_\lambda^{-1}`$, we write $`\Psi'_\alpha=D_{\alpha\beta}(\Lambda)\,[(\phi_\lambda)_*\Psi]_\beta`$. Evaluating at $`x'`$ gives $`\Psi'_\alpha(x')=D_{\alpha\beta}(\Lambda)\Psi_\beta(x)`$, which is the last equality in the first line, so the first variation, $`\delta_0\Psi_\alpha`$, describes the transformation of the field itself. For $`\phi_\lambda=(\Lambda,a)`$, $`\Psi'=U(\Lambda,a)\Psi`$ by (1.82), which is the last equality in the second line. If $`\phi_\lambda`$ is not a Poincaré transformation, $`D(\Lambda)`$ is replaced by the identity and $`\delta_0\Psi_\alpha=0`$.

To first order in $`\lambda`$, the two variations are related by

```math
\left.
\begin{aligned}
\delta\Psi_\alpha(x)
&=\bigl[\Psi'_\alpha(x')-\Psi_\alpha(x)\bigr]
-\bigl[\Psi'_\alpha(x')-\Psi'_\alpha(x)\bigr]\\
&=\delta_0\Psi_\alpha(x)-\delta x^\mu\partial_\mu\Psi'_\alpha(x)\\
&=\delta_0\Psi_\alpha(x)-\delta x^\mu\partial_\mu\Psi_\alpha(x),
\end{aligned}
\right.
\tag{1.95}
```

where the last step uses $`\Psi'_\alpha=\Psi_\alpha+O(\lambda)`$.

Over a spacetime region $`\Omega`$, the actions before and after the transformation are

```math
\left.
\begin{aligned}
S&=\int_\Omega d^4x\,
\mathcal L\bigl(\Psi_\alpha(x),\partial_\mu\Psi_\alpha(x)\bigr),\\
S'&=\int_{\phi_\lambda(\Omega)}d^4x'\,
\mathcal L\bigl(\Psi'_\alpha(x'),\partial'_\mu\Psi'_\alpha(x')\bigr),
\end{aligned}
\right.
\tag{1.96}
```

where $`\partial'_\mu:=\partial/\partial x'^\mu`$. The same function $`\mathcal L`$ is used in $`S'`$: the transformation acts on the field configuration and on the region $`\Omega`$, not on the Lagrangian. No property of $`\mathcal L`$ is assumed here.

Change the integration variable in $`S'`$ from $`x'`$ back to $`x`$, so that $`\phi_\lambda(\Omega)`$ becomes $`\Omega`$. To first order in $`\lambda`$,

```math
\left.
d^4x'
=\det\!\left(\frac{\partial x'^\mu}{\partial x^\nu}\right)d^4x
=\bigl(1+\partial_\mu\delta x^\mu\bigr)d^4x.
\right.
\tag{1.97}
```

The derivative transforms as

```math
\left.
\partial'_\mu
=\frac{\partial x^\nu}{\partial x'^\mu}\partial_\nu
=\partial_\mu-(\partial_\mu\delta x^\nu)\partial_\nu.
\right.
\tag{1.98}
```

At corresponding points the field and its first derivative become

```math
\left.
\begin{aligned}
\Psi'_\alpha(x')
&=\Psi_\alpha(x)+\delta_0\Psi_\alpha(x),\\
\partial'_\mu\Psi'_\alpha(x')
&=\partial_\mu\Psi_\alpha(x)
+\partial_\mu\delta_0\Psi_\alpha(x)
-(\partial_\mu\delta x^\nu)\partial_\nu\Psi_\alpha(x),
\end{aligned}
\right.
\tag{1.99}
```

where the first line uses the field variation defined in (1.94). Hence

```math
\left.
S'=\int_\Omega d^4x\,
\bigl(1+\partial_\mu\delta x^\mu\bigr)\,
\mathcal L\bigl(
\Psi_\alpha+\delta_0\Psi_\alpha,\ 
\partial_\mu\Psi_\alpha
+\partial_\mu\delta_0\Psi_\alpha
-(\partial_\mu\delta x^\nu)\partial_\nu\Psi_\alpha
\bigr).
\right.
\tag{1.100}
```

Expanding (1.100) to first order in $`\lambda`$ gives the off-shell identity

```math
\left.
\begin{aligned}
S'-S
&=\int_\Omega d^4x\,\biggl[
\mathcal L\,\partial_\mu\delta x^\mu
+\frac{\partial\mathcal L}{\partial\Psi_\alpha}\delta_0\Psi_\alpha\\
&\qquad
+\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}
\bigl(\partial_\mu\delta_0\Psi_\alpha-(\partial_\mu\delta x^\nu)\partial_\nu\Psi_\alpha\bigr)
\biggr]\\
&=\int_\Omega d^4x\,\biggl\{
\biggl[
\frac{\partial\mathcal L}{\partial\Psi_\alpha}
-\partial_\mu\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}
\biggr]\delta\Psi_\alpha\\
&\qquad
+\partial_\mu\biggl[
\mathcal L\,\delta x^\mu
+\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}\delta\Psi_\alpha
\biggr]
\biggr\}.
\end{aligned}
\right.
\tag{1.101}
```

The second equality substitutes $`\delta_0\Psi_\alpha=\delta\Psi_\alpha+\delta x^\nu\partial_\nu\Psi_\alpha`$ from (1.95) and uses the product rule together with $`\partial_\nu\mathcal L=\frac{\partial\mathcal L}{\partial\Psi_\alpha}\partial_\nu\Psi_\alpha+\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}\partial_\nu\partial_\mu\Psi_\alpha`$; the latter holds because $`\mathcal L`$ has no explicit $`x`$-dependence.

By hypothesis, the action is invariant: $`S'=S`$. Take $`\Omega=[t_1,t_2]\times V`$ and let $`\Psi_\alpha`$ satisfy the Euler–Lagrange equations, so that the Euler–Lagrange term in (1.101) vanishes. Gauss's theorem then gives

```math
\left.
\begin{aligned}
0
&=\int_\Omega d^4x\,\partial_\mu\biggl[
\mathcal L\,\delta x^\mu
+\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}\delta\Psi_\alpha
\biggr]\\
&=\biggl[\int_V d^3x\,\biggl(
\mathcal L\,\delta x^0
+\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\delta\Psi_\alpha
\biggr)\biggr]_{t_1}^{t_2}\\
&\quad
+\int_{t_1}^{t_2}dt\oint_{\partial V}dS_i\,\biggl(
\mathcal L\,\delta x^i
+\frac{\partial\mathcal L}{\partial(\partial_i\Psi_\alpha)}\delta\Psi_\alpha
\biggr).
\end{aligned}
\right.
\tag{1.102}
```

By the fall-off condition, the surface term vanishes as $`V\to\mathbb R^3`$. Since $`t_1`$ and $`t_2`$ are arbitrary,

```math
\left.
\int d^3x\,\biggl(
\mathcal L\,\delta x^0
+\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\delta\Psi_\alpha
\biggr)=\text{const}.
\right.
\tag{1.103}
```

Substituting $`\delta\Psi_\alpha=\delta_0\Psi_\alpha-\delta x^\nu\partial_\nu\Psi_\alpha`$ from (1.95), differentiating with respect to $`\lambda`$, and reversing the overall sign gives (1.93) for coordinate transformations.

**(B) Internal Transformation**

Now $`\phi_\lambda`$ acts trivially on spacetime, and on the field by a constant matrix $`g(\lambda)`$ with $`g(0)=I_n`$:

```math
\left.
x'^\mu=x^\mu,\qquad
\Psi'_\alpha(x)=g_{\alpha\beta}(\lambda)\,\Psi_\beta(x).
\right.
\tag{1.104}
```

Hence $`\delta x^\mu=0`$, and the two variations in (1.94) coincide: $`\delta\Psi_\alpha(x)=\delta_0\Psi_\alpha(x)=g_{\alpha\beta}(\lambda)\Psi_\beta(x)-\Psi_\alpha(x)`$. Repeating (1.96)–(1.103) with $`\delta x^\mu=0`$: in (1.97)–(1.98), $`d^4x'=d^4x`$ and $`\partial'_\mu=\partial_\mu`$; the terms containing $`\delta x^\mu`$ drop out of (1.100)–(1.102); and (1.103) becomes

```math
\left.
\int d^3x\,\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\,\delta_0\Psi_\alpha=\text{const}.
\right.
\tag{1.105}
```

Differentiating with respect to $`\lambda`$ and reversing the overall sign gives (1.93) with $`\delta x^\mu=0`$. $`\square`$

<a id="spacetime-conserved-quantities"></a>
**(1) Spacetime Translations and Energy–Momentum**

Take $`\phi_\lambda(x)=x+\lambda\epsilon`$ for a fixed $`\epsilon\in\mathbb R^4`$, so that $`\delta x^\mu=\lambda\epsilon^\mu`$, $`\Lambda=I_4`$ and $`\delta_0\Psi_\alpha=0`$. By (1.96)–(1.100), $`S'=S`$ holds because $`\mathcal L`$ has no explicit $`x`$-dependence, and (1.93) gives

```math
\left.
\mathcal Q=\epsilon^\nu\int d^3x\Bigl(\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\partial_\nu\Psi_\alpha-\delta^0{}_\nu\mathcal L\Bigr)=\epsilon^\nu P_\nu,
\right.
\tag{1.106}
```

with the canonical energy–momentum tensor and four-momentum

```math
\left.
T^\mu{}_\nu:=\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}
\,\partial_\nu\Psi_\alpha-\delta^\mu{}_\nu\mathcal L, \qquad
\partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.107}
```

```math
\left.
P_\nu:=\int d^3x\,T^0{}_\nu, \qquad
\frac{dP_\nu}{dt}=0, \qquad
P_0=H.
\right.
\tag{1.108}
```

Here $`\partial_\mu T^\mu{}_\nu=0`$ holds on shell by (1.87), and $`P_0=H`$ by (1.89).

<br><br>

<a id="dirac-constraint"></a>
### 1.5 Dirac Constraint

<a id="singular-lagrangian"></a>
#### Singular Lagrangians

**Definition**

Let $`L:\mathbb R^n\times\mathbb R^n\to\mathbb R`$ be a smooth Lagrangian as in (1.2), without explicit time dependence.

- **Canonical momenta**:

```math
\left.
p_a:=\frac{\partial L}{\partial\dot q_a}(q,\dot q),\qquad a=1,\ldots,n.
\right.
\tag{1.109}
```

- **Hessian**: the symmetric matrix

```math
\left.
W_{ab}:=\frac{\partial^2L}{\partial\dot q_a\,\partial\dot q_b}(q,\dot q),\qquad a,b=1,\ldots,n.
\right.
\tag{1.110}
```

- **Regular and singular Lagrangians**: $`L`$ is regular if $`\det W\neq0`$ on $`\mathrm{Conf}\times\mathbb R^n`$, and singular otherwise. For a singular $`L`$ we assume that $`\mathop{\rm rank}\nolimits\,W=r<n`$ is constant.

If $`L`$ is regular, (1.109) can be solved for the velocities, $`\dot q=\dot q(q,p)`$, and

```math
\left.
H(q,p):=\sum_{a=1}^np_a\,\dot q_a(q,p)-L\bigl(q,\dot q(q,p)\bigr)
\right.
\tag{1.111}
```

is the Hamiltonian (1.28) of [Section 1.2](#hamiltonian-formalism). In the rest of this section $`L`$ is singular.

**Intuitive Physical Picture of Singular Lagrangians**

Take as an example the case of a constant matrix $`W`$, $`L=\frac12\sum_{a,b=1}^nW_{ab}\dot q_a\dot q_b-V(q)`$. Then $`W`$ is the mass matrix, and a $`W`$ that is not of full rank can be understood intuitively as a vanishing "mass" for motion along some directions. A suitable redefinition of the generalized coordinates brings $`W`$ to block-diagonal form: the upper-left $`r\times r`$ block is invertible (and may be taken diagonal), and all other entries vanish, so the kinetic term contains no velocities of the last $`n-r`$ coordinates. There are two cases, according to whether the potential depends on these $`n-r`$ coordinates.

1. In the new coordinates the potential contains only the first $`r`$ coordinates. The last $`n-r`$ coordinates do not appear in $`L`$ at all, and the equations of motion place no restriction on them: the original mathematical description is redundant.

2. In the new coordinates the potential still contains the last $`n-r`$ coordinates. Their Euler–Lagrange equations contain no accelerations and are only relations among the coordinates: the system is subject to constraints.



**Primary Constraints**

Since $`W`$ is symmetric, its rank equals the order of its largest invertible principal submatrix, so after reordering the coordinates

```math
\left.
\det\bigl(W_{ab}\bigr)_{a,b=1}^{r}\neq0.
\right.
\tag{1.112}
```

Indices $`\mu,\nu`$ run over the remaining values $`r+1,\ldots,n`$. By the implicit function theorem, the first $`r`$ equations of (1.109) can be solved locally for $`\dot q_1,\ldots,\dot q_r`$:

```math
\left.
\dot q_a=\varphi_a(q,p_b,\dot q_\mu),\qquad a=1,\ldots,r,
\right.
\tag{1.113}
```

where $`p_b`$ and $`\dot q_\mu`$ stand for $`(p_1,\ldots,p_r)`$ and $`(\dot q_{r+1},\ldots,\dot q_n)`$.

Substituting (1.113) into the remaining equations of (1.109) gives

```math
\left.
p_\mu=\frac{\partial L}{\partial\dot q_\mu}\bigl(q,\varphi(q,p_b,\dot q_\nu),\dot q_\nu\bigr)=:g_\mu(q,p_b,\dot q_\nu),
\right.
\tag{1.114}
```

and one can further show that $`g_\mu`$ does not depend on $`\dot q_\nu`$, as follows.

Differentiating the identity $`p_b=\frac{\partial L}{\partial\dot q_b}(q,\varphi,\dot q_\nu)`$ with respect to $`\dot q_\nu`$ gives $`\sum_{a=1}^rW_{ba}\frac{\partial\varphi_a}{\partial\dot q_\nu}=-W_{b\nu}`$, hence

```math
\left.
\frac{\partial}{\partial\dot q_\nu}\frac{\partial L}{\partial\dot q_\mu}\bigl(q,\varphi,\dot q\bigr)
=W_{\mu\nu}+\sum_{a=1}^rW_{\mu a}\frac{\partial\varphi_a}{\partial\dot q_\nu}
=W_{\mu\nu}-\sum_{a,b=1}^rW_{\mu a}\bigl(W^{-1}\bigr)_{ab}W_{b\nu}=0,
\right.
\tag{1.115}
```

with $`(W^{-1})_{ab}`$ the inverse of the block (1.112). The last expression is the Schur complement of that block in $`W`$, which vanishes since $`\mathop{\rm rank}\nolimits\,W=r`$.

- **Primary constraints**:

```math
\left.
\chi_\mu(q,p):=p_\mu-g_\mu(q,p_b)=0,\qquad\mu=r+1,\ldots,n.
\right.
\tag{1.116}
```

The $`n`$ equations (1.109) are equivalent to (1.113) together with (1.116). The constraints (1.116) involve only $`(q,p)`$ and define the constraint surface in phase space, the image of the map $`(q,\dot q)\mapsto(q,p(q,\dot q))`$.

- **Weak equality**: $`F\approx G`$ means that the phase-space functions $`F`$ and $`G`$ agree on the constraint surface.

**Canonical Hamiltonian**

Define

```math
\left.
H_c:=\sum_{a=1}^np_a\dot q_a-L(q,\dot q),
\right.
\tag{1.117}
```

with (1.113) substituted for $`\dot q_1,\ldots,\dot q_r`$, so that $`H_c`$ is a function of $`(q,p,\dot q_\mu)`$. By (1.113), (1.114) and (1.116),

```math
\left.
\frac{\partial H_c}{\partial\dot q_\nu}
=\sum_{a=1}^r\Bigl(p_a-\frac{\partial L}{\partial\dot q_a}\Bigr)\frac{\partial\varphi_a}{\partial\dot q_\nu}
+p_\nu-\frac{\partial L}{\partial\dot q_\nu}
=\chi_\nu(q,p),
\right.
\tag{1.118}
```

which is independent of $`\dot q_\mu`$ and vanishes on the constraint surface. Hence $`H_c`$ is independent of $`\dot q_\mu`$ on the constraint surface, where by (1.116) it is a function of $`(q,p_1,\ldots,p_r)`$ alone.

By (1.116), every phase-space point obtained from $`(q,\dot q)`$ satisfies the primary constraints. Thus every physical trajectory must lie on the primary constraint surface.

Let $`H_0(q,p_1,\ldots,p_r)`$ denote the value of $`H_c`$ on this surface. If we use the same expression as a Hamiltonian on the full phase space, Hamilton's equations give

```math
\left.
\dot q_\mu=\frac{\partial H_0}{\partial p_\mu}=0,
\qquad \mu=r+1,\ldots,n.
\right.
\tag{1.119}
```

Yet the momentum equations (1.109) leave these velocities undetermined. Using $`H_0`$ alone would therefore impose an extra condition on the motion. The values of $`H_c`$ on the primary constraint surface alone do not determine the Hamiltonian evolution.

**Total Hamiltonian and Consistency**

Let $`H_c`$ be the canonical Hamiltonian and $`u^\mu(t)`$ the multipliers of the primary constraints $`\chi_\mu`$ in (1.116).

```math
\left.
H_T=H_c+\sum_{\mu=r+1}^{n}u^\mu(t)\chi_\mu.
\right.
\tag{1.120}
```

Each constraint $`\chi`$ must be preserved in time. This requires

```math
\left.
\dot\chi=\frac{\partial\chi}{\partial t}
+\{\chi,H_T\}_{\mathrm{PB}}\approx0.
\right.
\tag{1.121}
```

Consistency may yield secondary and higher constraints, fix multipliers, or hold identically. Iterate until closure.

**First-Class and Second-Class Constraints**

```math
\left.
\{F,G\}_{\mathrm{PB}}
:=\sum_{a=1}^n\left(
\frac{\partial F}{\partial q_a}\frac{\partial G}{\partial p_a}
-\frac{\partial F}{\partial p_a}\frac{\partial G}{\partial q_a}
\right).
\right.
\tag{1.122}
```

In canonical coordinates this gives

```math
\left.
\{q_a,p_b\}_{\mathrm{PB}}=\delta_{ab}.
\right.
\tag{1.123}
```

Let $`\chi_A`$ run over all constraints, including primary, secondary and any higher constraints. Their common zero set is the final constraint surface. A constraint is first class if its Poisson bracket with each $`\chi_A`$ vanishes on this surface. After separating all first-class combinations, the remaining second-class constraints $`\chi_a^{\mathrm{sc}}`$ have an invertible bracket matrix:

```math
\left.
\{\chi^{\mathrm{fc}},\chi_A\}_{\mathrm{PB}}\approx0
\quad\text{for all }A.
\right.
\tag{1.124}
```

The second-class constraints have the bracket matrix

```math
\left.
C_{ab}:=\{\chi_a^{\mathrm{sc}},\chi_b^{\mathrm{sc}}\}_{\mathrm{PB}},
\qquad
\det C\ne0.
\right.
\tag{1.125}
```

**Dirac Bracket**

```math
\left.
\{F,G\}_{\mathrm D}
:=\{F,G\}_{\mathrm{PB}}
-\sum_{a,b}\{F,\chi_a^{\mathrm{sc}}\}_{\mathrm{PB}}
(C^{-1})_{ab}\{\chi_b^{\mathrm{sc}},G\}_{\mathrm{PB}}.
\right.
\tag{1.126}
```

For each second-class constraint this gives

```math
\left.
\{F,\chi_a^{\mathrm{sc}}\}_{\mathrm D}=0.
\right.
\tag{1.127}
```

Second-class constraints may then be imposed strongly. For fields, use functional derivatives, spatial integrals, and inverse integral kernels.

**Physical Degrees of Freedom**

For a regular system with independent constraints and gauge orbits of the expected dimension,

```math
\left.
N_{\mathrm{physical}}
=n-N_{\mathrm{first}}-\frac12N_{\mathrm{second}}.
\right.
\tag{1.128}
```

For fields, this counts local configuration degrees of freedom per spatial point, subject to boundary and zero-mode qualifications.


<br><br>
<a id="scalar-field"></a>
### 1.6 The Scalar Field

<a id="scalar-lagrangian"></a>
#### Lagrangian

**Real Scalar Field**

```math
\left.
\mathcal L=\frac12\partial_\mu\phi\,\partial^\mu\phi-V(\phi).
\right.
\tag{1.129}
```

The Euler–Lagrange equation is

```math
\left.
\partial_\mu\partial^\mu\phi+V'(\phi)=0.
\right.
\tag{1.130}
```

For a quadratic potential,

```math
\left.
V(\phi)=\frac12m^2\phi^2
\ \Longrightarrow\
(\partial_\mu\partial^\mu+m^2)\phi=0.
\right.
\tag{1.131}
```

```math
\left.
\pi=\dot\phi.
\right.
\tag{1.132}
```

The Hamiltonian is obtained from the density

```math
\left.
\mathcal H=\frac12\pi^2+\frac12|\boldsymbol\nabla\phi|^2+V(\phi),
\qquad
H=\int d^3x\,\mathcal H.
\right.
\tag{1.133}
```

**Complex Scalar Field**

Treat $`\phi`$ and $`\phi^*`$ as independent variables:

```math
\left.
\mathcal L=\partial_\mu\phi^*\partial^\mu\phi-m^2\phi^*\phi.
\right.
\tag{1.134}
```

The field equations are

```math
\left.
(\partial_\mu\partial^\mu+m^2)\phi=0,\qquad
(\partial_\mu\partial^\mu+m^2)\phi^*=0.
\right.
\tag{1.135}
```

The conjugate momenta are

```math
\left.
\pi_\phi=\dot\phi^*,\qquad \pi_{\phi^*}=\dot\phi.
\right.
\tag{1.136}
```

The Hamiltonian density is

```math
\left.
\mathcal H=\pi_\phi\pi_{\phi^*}
+|\boldsymbol\nabla\phi|^2+m^2|\phi|^2.
\right.
\tag{1.137}
```

**Conserved Quantities: Spacetime Symmetries**

Translations give the canonical energy–momentum tensor in (1.107):

```math
\left.
\begin{aligned}
T^\mu{}_\nu&=\partial^\mu\phi\,\partial_\nu\phi-\delta^\mu{}_\nu\mathcal L
&&\text{(real field)},\\
T^\mu{}_\nu&=\partial^\mu\phi^*\,\partial_\nu\phi
+\partial^\mu\phi\,\partial_\nu\phi^*-\delta^\mu{}_\nu\mathcal L
&&\text{(complex field)}.
\end{aligned}
\right.
\tag{1.138}
```

Conservation gives the four-momentum

```math
\left.
\partial_\mu T^\mu{}_\nu=0,\qquad
P_\nu=\int d^3x\,T^0{}_\nu,\qquad \frac{dP_\nu}{dt}=0.
\right.
\tag{1.139}
```

For either field, $`T^{\mu\nu}:=T^\mu{}_\rho\eta^{\rho\nu}`$ is symmetric. Lorentz symmetry gives the rotation and boost charges

```math
\left.
J^{\mu\nu}=\int d^3x\,
\bigl(x^\mu T^{0\nu}-x^\nu T^{0\mu}\bigr),
\qquad
\frac{dJ^{\mu\nu}}{dt}=0.
\right.
\tag{1.140}
```

Here $`P_0`$ is the energy, $`P^i`$ are the spatial momenta, $`J^{ij}`$ generate rotations, and $`J^{0i}`$ generate boosts. These conservation laws hold on shell, with convergent integrals and vanishing boundary fluxes.

**Conserved Quantities: Internal and Gauge Symmetries**

The real scalar field has no $`U(1)`$ phase symmetry of the complex-field type. The complex Lagrangian (1.134) has a global $`U(1)`$ symmetry; it is not invariant under an arbitrary local phase $`\lambda(x)`$ without a gauge field. For constant $`\lambda`$, the conserved current and charge are

```math
\left.
\phi'=e^{i\lambda}\phi.
\right.
\tag{1.141}
```

The corresponding current is

```math
\left.
j^\mu=i\bigl(\phi^*\partial^\mu\phi-\phi\,\partial^\mu\phi^*\bigr),
\qquad
\partial_\mu j^\mu=0.
\right.
\tag{1.142}
```

The conserved charge is

```math
\left.
Q=\int d^3x\,j^0.
\right.
\tag{1.143}
```


<br><br>

<a id="scalar-field-solutions"></a>
#### Solutions of the Klein–Gordon Equation

For the real field take $`V(\phi)=\tfrac12m^2\phi^2`$; the complex field in (1.134) is already free. Define $`\Box:=\partial_\mu\partial^\mu`$. A plane wave obeys

```math
\left.
(\Box+m^2)e^{\mp ip\cdot x}=(m^2-p^2)e^{\mp ip\cdot x}=0,
\qquad
p^2=m^2,\qquad
p^0=E_{\mathbf p}:=\sqrt{\mathbf p^2+m^2}>0.
\right.
\tag{1.144}
```

Using the Lorentz-invariant measure written explicitly below, a real wave packet has the expansion

```math
\left.
\phi(x)=\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}
\left[a(\mathbf p)e^{-ip\cdot x}+a^*(\mathbf p)e^{+ip\cdot x}\right].
\right.
\tag{1.145}
```

For a complex field the two frequency amplitudes are independent:

```math
\left.
\begin{aligned}
\phi(x)&=\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}
\left[a(\mathbf p)e^{-ip\cdot x}+b^*(\mathbf p)e^{+ip\cdot x}\right],\\
\phi^*(x)&=\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}
\left[a^*(\mathbf p)e^{+ip\cdot x}+b(\mathbf p)e^{-ip\cdot x}\right].
\end{aligned}
\right.
\tag{1.146}
```

The coefficients are classical complex amplitudes. The real-field condition is $`b=a`$. These free-field expansions do not apply to a general nonlinear potential $`V(\phi)`$.

<br><br>

<a id="dirac-field"></a>
### 1.7 The Dirac Field $`\psi`$

<a id="lorentz-spinor-representation"></a>
#### Spinor Representation of the Lorentz Group

In the notation of [Section 1.3](#lorentz-finite-representations), the left-handed Weyl spinor $`\psi_L`$ transforms as $`(\tfrac12,0)`$ and the right-handed Weyl spinor $`\psi_R`$ as $`(0,\tfrac12)`$. The four-component Dirac spinor carries their direct sum:

```math
\left.
D_{\mathrm{Dirac}}\simeq
\bigl(\tfrac12,0\bigr)\oplus\bigl(0,\tfrac12\bigr).
\right.
\tag{1.147}
```

By (1.69), a $`2\pi`$ rotation acts as $`-I_4`$ on the Dirac spinor. Its representation is single-valued on the double cover of $`SO(1,3)^+`$. On the four-vector representation $`(\tfrac12,\tfrac12)`$ the same rotation acts as $`+I_4`$.

**Weyl Basis**

The generators (1.63) span the two commuting algebras in (1.64). On $`\psi_{\mathrm W}=(\psi_L,\psi_R)^T`$, $`A^i`$ acts on the left-handed component and $`B^i`$ on the right-handed component:

```math
\left.
\begin{aligned}
A^i&=\frac12\Bigl(\frac12\epsilon_{ijk}J^{jk}+iJ^{0i}\Bigr),
&\rho_{\mathrm W}(A^i)&=\frac12\begin{pmatrix}\sigma^i&0\\0&0\end{pmatrix},\\[3pt]
B^i&=\frac12\Bigl(\frac12\epsilon_{ijk}J^{jk}-iJ^{0i}\Bigr),
&\rho_{\mathrm W}(B^i)&=\frac12\begin{pmatrix}0&0\\0&\sigma^i\end{pmatrix}.
\end{aligned}
\right.
\tag{1.148}
```

Define the spinor generators by $`S^{\mu\nu}_{\mathrm W}:=\rho_{\mathrm W}(J^{\mu\nu})`$. Taking the sum and difference of the two generators gives

```math
\left.
\begin{aligned}
S^{ij}_{\mathrm W}&=\epsilon^{ijk}\rho_{\mathrm W}(A^k+B^k)
=\frac12\epsilon^{ijk}\begin{pmatrix}\sigma^k&0\\0&\sigma^k\end{pmatrix},\\[3pt]
S^{0i}_{\mathrm W}&=-i\rho_{\mathrm W}(A^i-B^i)
=-\frac i2\begin{pmatrix}\sigma^i&0\\0&-\sigma^i\end{pmatrix}.
\end{aligned}
\right.
\tag{1.149}
```

Introduce the Dirac matrices $`\gamma^\mu`$ satisfying the Clifford relation $`\{\gamma^\mu,\gamma^\nu\}=2\eta^{\mu\nu}I_4`$, and define $`\gamma^5:=i\gamma^0\gamma^1\gamma^2\gamma^3`$. In terms of these matrices the generators and the finite spinor transformation are

```math
\left.
S^{\mu\nu}_{\mathrm W}=\frac i4[\gamma^\mu_{\mathrm W},\gamma^\nu_{\mathrm W}],
\qquad
D_{\mathrm W}(\Lambda)=\Lambda_{\frac12}
=\exp\Bigl(-\frac i2\omega_{\mu\nu}S^{\mu\nu}_{\mathrm W}\Bigr),
\right.
\tag{1.150}
```

where $`\omega_{\mu\nu}=-\omega_{\nu\mu}`$. The Weyl matrices in (0.11), (0.12) and (0.17) are explicitly

```math
\left.
\begin{gathered}
\gamma^0_{\mathrm W}=\begin{pmatrix}0&I_2\\I_2&0\end{pmatrix},
\qquad
\gamma^i_{\mathrm W}=\begin{pmatrix}0&\sigma^i\\-\sigma^i&0\end{pmatrix},\\[3pt]
\gamma^5_{\mathrm W}=\begin{pmatrix}-I_2&0\\0&I_2\end{pmatrix}.
\end{gathered}
\right.
\tag{1.151}
```

The noncompact Lorentz group $`SO(1,3)^+`$ has no nontrivial finite-dimensional unitary representations; in the Weyl representation, $`(S^{0i})^\dagger=-S^{0i}`$, so the finite boost matrices for nonzero rapidity are not unitary.

By (1.149), $`\Lambda_{\frac12}`$ is block diagonal: writing $`\psi=\begin{pmatrix}\psi_L\\\psi_R\end{pmatrix}`$, the left-handed and right-handed Weyl spinors $`\psi_L,\psi_R`$ transform independently. For an infinitesimal transformation, with $`\omega_{ij}=\epsilon_{ijk}\theta^k`$ and $`\omega_{0i}=b^i`$ as in (0.37),

```math
\left.
\begin{aligned}
\Lambda_{\frac12}
&\simeq I_4-\frac i2\omega_{\mu\nu}S^{\mu\nu}\\
&=I_4-\frac i2\begin{pmatrix}\boldsymbol\theta\cdot\boldsymbol\sigma&0\\0&\boldsymbol\theta\cdot\boldsymbol\sigma\end{pmatrix}
-i\Bigl(-\frac i2\Bigr)\begin{pmatrix}\mathbf b\cdot\boldsymbol\sigma&0\\0&-\mathbf b\cdot\boldsymbol\sigma\end{pmatrix}\\
&=\begin{pmatrix}I_2-i\boldsymbol\theta\cdot\frac{\boldsymbol\sigma}2-\mathbf b\cdot\frac{\boldsymbol\sigma}2&0\\0&I_2-i\boldsymbol\theta\cdot\frac{\boldsymbol\sigma}2+\mathbf b\cdot\frac{\boldsymbol\sigma}2\end{pmatrix},
\end{aligned}
\right.
\tag{1.152}
```

so that

```math
\left.
\begin{aligned}
\psi_L&\xrightarrow{\ \Lambda\ }\Bigl(I_2-i\boldsymbol\theta\cdot\frac{\boldsymbol\sigma}2-\mathbf b\cdot\frac{\boldsymbol\sigma}2\Bigr)\psi_L,\\
\psi_R&\xrightarrow{\ \Lambda\ }\Bigl(I_2-i\boldsymbol\theta\cdot\frac{\boldsymbol\sigma}2+\mathbf b\cdot\frac{\boldsymbol\sigma}2\Bigr)\psi_R.
\end{aligned}
\right.
\tag{1.153}
```

**Dirac Basis**

In what follows, we use the Weyl basis whenever the basis subscript is omitted.

Let $`\psi_{\mathrm D}=W_{\mathrm{DW}}\psi_{\mathrm W}`$ with $`W_{\mathrm{DW}}`$ unitary. For each Lorentz transformation, the same spinor transforms as $`\psi'_{\mathrm D}=W_{\mathrm{DW}}\psi'_{\mathrm W}=W_{\mathrm{DW}}D_{\mathrm W}(\Lambda)\psi_{\mathrm W}`$. Thus the equivalent representation in the Dirac basis is

```math
\left.
D_{\mathrm D}(\Lambda)=W_{\mathrm{DW}}D_{\mathrm W}(\Lambda)W_{\mathrm{DW}}^\dagger.
\right.
\tag{1.154}
```

For the Dirac–Pauli basis choose

```math
\left.
W_{\mathrm{DW}}:=\frac{1}{\sqrt2}
\begin{pmatrix}I_2&I_2\\-I_2&I_2\end{pmatrix},
\qquad
\psi_{\mathrm D}=\frac{1}{\sqrt2}
\begin{pmatrix}\psi_L+\psi_R\\\psi_R-\psi_L\end{pmatrix}.
\right.
\tag{1.155}
```

Differentiating (1.154) at the identity gives $`S^{\mu\nu}_{\mathrm D}=W_{\mathrm{DW}}S^{\mu\nu}_{\mathrm W}W_{\mathrm{DW}}^\dagger`$. Applying this to (1.149) gives

```math
\left.
\begin{aligned}
S^{ij}_{\mathrm D}
&=\frac12\epsilon^{ijk}\begin{pmatrix}\sigma^k&0\\0&\sigma^k\end{pmatrix},\\[3pt]
S^{0i}_{\mathrm D}
&=\frac i2\begin{pmatrix}0&\sigma^i\\\sigma^i&0\end{pmatrix}.
\end{aligned}
\right.
\tag{1.156}
```

The same change of basis gives $`\gamma^\mu_{\mathrm D}=W_{\mathrm{DW}}\gamma^\mu_{\mathrm W}W_{\mathrm{DW}}^\dagger`$ and hence $`S^{\mu\nu}_{\mathrm D}=\tfrac i4[\gamma^\mu_{\mathrm D},\gamma^\nu_{\mathrm D}]`$. From (1.151),

```math
\left.
\begin{gathered}
\gamma^0_{\mathrm D}=\begin{pmatrix}I_2&0\\0&-I_2\end{pmatrix},
\qquad
\gamma^i_{\mathrm D}=\begin{pmatrix}0&\sigma^i\\-\sigma^i&0\end{pmatrix},\\[3pt]
\gamma^5_{\mathrm D}=\begin{pmatrix}0&I_2\\I_2&0\end{pmatrix}.
\end{gathered}
\right.
\tag{1.157}
```

For the same infinitesimal rotation $`\boldsymbol\theta`$ and boost $`\mathbf b`$ as in (1.152), the transformation $`\psi'_{\mathrm D}=\Lambda_{\frac12,\mathrm D}\psi_{\mathrm D}`$ is given by

```math
\left.
\Lambda_{\frac12,\mathrm D}=D_{\mathrm D}(\Lambda)
\simeq\begin{pmatrix}
I_2-\frac i2\boldsymbol\theta\cdot\boldsymbol\sigma &
\frac12\mathbf b\cdot\boldsymbol\sigma\\[3pt]
\frac12\mathbf b\cdot\boldsymbol\sigma &
I_2-\frac i2\boldsymbol\theta\cdot\boldsymbol\sigma
\end{pmatrix}.
\right.
\tag{1.158}
```

<br><br>

<a id="dirac-lagrangian"></a>
#### Lagrangian

The Lagrangian of the Dirac Field has the following form:

```math
\left.
\mathcal L=\bar\psi\bigl(i\gamma^\mu\partial_\mu-m\bigr)\psi,
\right.
\tag{1.159}
```

where $`\psi:\mathbb R^4\to\mathbb C^4`$ is the Dirac field, $`\bar\psi:=\psi^\dagger\gamma^0`$ is its Dirac adjoint, the $`\gamma^\mu`$ are given by (0.12), and $`m`$ is the mass. 

```math
\left.
\bar\psi'(x')=\psi^\dagger(x)\Lambda_{\frac12}^\dagger\gamma^0
=\bar\psi(x)\Lambda_{\frac12}^{-1},\qquad x'=\Lambda x.
\right.
\tag{1.160}
```

Treating $`\psi`$ and $`\bar\psi`$ as independent, the Euler–Lagrange equations give the Dirac equation and its adjoint:

```math
\left.
\begin{aligned}
\bigl(i\gamma^\mu\partial_\mu-m\bigr)\psi&=0,\\
i(\partial_\mu\bar\psi)\gamma^\mu+m\bar\psi&=0.
\end{aligned}
\right.
\tag{1.161}
```

**Hamiltonian**

Treating $`\psi`$ and $`\bar\psi`$ as independent, their conjugate momenta are

```math
\left.
\begin{aligned}
\pi_\psi&:=\frac{\partial\mathcal L}{\partial\dot\psi}
=i\bar\psi\gamma^0=i\psi^\dagger,\\
\pi_{\bar\psi}&:=\frac{\partial\mathcal L}{\partial\dot{\bar\psi}}=0.
\end{aligned}
\right.
\tag{1.162}
```

Since neither momentum in (1.162) depends on a velocity, the primary constraints at each spatial point are $`\pi_\psi-i\bar\psi\gamma^0\approx 0`$ and $`\pi_{\bar\psi}\approx 0`$.

The canonical Hamiltonian is

```math
\left.
H_c=\int d^3x\,\bar\psi\bigl(-i\gamma^i\partial_i+m\bigr)\psi.
\right.
\tag{1.163}
```

With a column multiplier $`u_\psi(x)`$ and a row multiplier $`u_{\bar\psi}(x)`$, (1.120) gives the total Hamiltonian

```math
\left.
H_T=H_c+\int d^3x\,\left[
\bigl(\pi_\psi-i\bar\psi\gamma^0\bigr)u_\psi
+u_{\bar\psi}\,\pi_{\bar\psi}\right].
\right.
\tag{1.164}
```

Consistency requires $`\dot\chi\approx 0`$ for each primary constraint $`\chi`$ under the evolution generated by $`H_T`$. Using $`\dot\psi=u_\psi`$ and $`\dot{\bar\psi}=u_{\bar\psi}`$ from (1.164) and integrating by parts in space gives

```math
\left.
\begin{aligned}
\partial_t\bigl(\pi_\psi-i\bar\psi\gamma^0\bigr)
&=-i(\partial_i\bar\psi)\gamma^i-m\bar\psi-i u_{\bar\psi}\gamma^0\approx 0,\\
\partial_t\pi_{\bar\psi}
&=\bigl(i\gamma^i\partial_i-m\bigr)\psi+i\gamma^0u_\psi\approx 0.
\end{aligned}
\right.
\tag{1.165}
```

Since $`(\gamma^0)^2=I_4`$, the first condition uniquely determines $`u_{\bar\psi}`$ and the second uniquely determines $`u_\psi`$. With these multipliers, both consistency conditions hold at every point of the primary constraint surface. Hence no secondary constraints arise.

**Constraint Classification**

Write $`\chi_{1a}:=(\pi_\psi-i\bar\psi\gamma^0)_a`$ and $`\chi_{2a}:=(\pi_{\bar\psi})_a`$, where $`a=1,\ldots,4`$ labels a spinor component. At fixed time $`t`$, the matrix element in row $`(A,a)`$ and column $`(B,b)`$ is the ordinary Poisson bracket of the corresponding classical constraint components, with $`A,B=1,2`$.

```math
\left.
C_{(A,a),(B,b)}(\mathbf x,\mathbf y)
:=\{\chi_{Aa}(t,\mathbf x),\chi_{Bb}(t,\mathbf y)\}_{\mathrm{PB}}.
\right.
\tag{1.166}
```

The brackets within each group vanish. The mixed bracket is

```math
\left.
\{\chi_{1a}(\mathbf x),\chi_{2b}(\mathbf y)\}_{\mathrm{PB}}
=-i(\gamma^0)_{ba}\,\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.167}
```

In the order $`(\chi_1,\chi_2)`$, the full constraint matrix is

```math
\left.
C(\mathbf x,\mathbf y)
=\begin{pmatrix}
  0          & -i(\gamma^0)^T\\[3pt]
  i\gamma^0  & 0
\end{pmatrix}
\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.168}
```

Since $`(\gamma^0)^2=I_4`$, both off-diagonal blocks are invertible. Thus $`C`$ has no null direction and all eight primary constraint components are second class by (1.125).

**Dirac Brackets**

In the Weyl representation $`(\gamma^0)^T=\gamma^0`$, so the matrix multiplying the delta function in (1.168) squares to $`I_8`$. The inverse kernel is therefore $`C^{-1}=C`$. The Dirac bracket (1.126) gives the following nonzero equal-time brackets among the canonical fields and momenta, up to antisymmetry.

```math
\left.
\begin{aligned}
\{\psi_a(t,\mathbf x),\bar\psi_b(t,\mathbf y)\}_{\mathrm D}
&=-i(\gamma^0)_{ab}\,\delta^{(3)}(\mathbf x-\mathbf y),\\[3pt]
\{\psi_a(t,\mathbf x),(\pi_\psi)_b(t,\mathbf y)\}_{\mathrm D}
&=\delta_{ab}\,\delta^{(3)}(\mathbf x-\mathbf y).
\end{aligned}
\right.
\tag{1.169}
```

Equivalently, since $`\pi_\psi=i\psi^\dagger`$ on the constraint surface, $`\{\psi_a(t,\mathbf x),(\psi^\dagger)_b(t,\mathbf y)\}_{\mathrm D}=-i\delta_{ab}\delta^{(3)}(\mathbf x-\mathbf y)`$.

**Physical Degrees of Freedom**

At each spatial point, the four complex components of $`\psi`$ give eight real configuration variables. With no first-class constraints and eight second-class constraints, (1.128) gives

```math
\left.
N_{\mathrm{physical}}=n-N_{\mathrm{first}}-\frac12N_{\mathrm{second}}=8-0-\frac{8}{2}=4.
\right.
\tag{1.170}
```

**Conserved Quantities: Spacetime Symmetries**

Translations give the canonical energy–momentum tensor

```math
\left.
T^\mu{}_\nu=i\bar\psi\gamma^\mu\partial_\nu\psi-\delta^\mu{}_\nu\mathcal L, \qquad \partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.171}
```

The conserved four-momentum is $`P_\nu=\int d^3x\,T^0{}_\nu`$, with $`dP_\nu/dt=0`$. Its spatial components are

```math
\left.
P_i=\int d^3x\,T^0{}_i=i\int d^3x\,\psi^\dagger\partial_i\psi,\qquad i=1,2,3.
\right.
\tag{1.172}
```

With the metric $`(+,-,-,-)`$, $`P_i=-P^i`$. The energy is

```math
\left.
P_0=\int d^3x\,\bigl(i\psi^\dagger\dot\psi-\mathcal L\bigr)
=\int d^3x\,\bar\psi\bigl(-i\gamma^j\partial_j+m\bigr)\psi=H_c.
\right.
\tag{1.173}
```

With $`T^{\mu\nu}:=T^\mu{}_\rho\eta^{\rho\nu}`$, the Lorentz charge decomposes as

```math
\left.
J^{\mu\nu}=L^{\mu\nu}+S^{\mu\nu}.
\right.
\tag{1.174}
```

The orbital part is $`L^{\mu\nu}:=\int d^3x\,(x^\mu T^{0\nu}-x^\nu T^{0\mu})`$. Substituting (1.171) and writing $`x^0=t`$ gives

```math
\left.
\begin{aligned}
L^{ij}
&=-i\int d^3x\,\psi^\dagger(x^i\partial_j-x^j\partial_i)\psi,\\[3pt]
L^{0i}
&=\int d^3x\,\left[-it\,\psi^\dagger\partial_i\psi
-x^i\bar\psi\bigl(-i\gamma^j\partial_j+m\bigr)\psi\right].
\end{aligned}
\right.
\tag{1.175}
```

The spin angular momentum is $`S^{\mu\nu}:=\int d^3x\,\psi^\dagger\rho_{\mathrm W}(J^{\mu\nu})\psi`$. Here $`\rho_{\mathrm W}(J^{\mu\nu})=\tfrac{i}{4}[\gamma^\mu,\gamma^\nu]`$ acts on the spinor components. Using (1.149) gives

```math
\left.
\begin{aligned}
S^{ij}
&=\frac12\epsilon^{ijk}\int d^3x\,
\bigl(\psi_L^\dagger\sigma^k\psi_L+\psi_R^\dagger\sigma^k\psi_R\bigr),\\[3pt]
S^{0i}
&=\frac{i}{2}\int d^3x\,
\bigl(\psi_R^\dagger\sigma^i\psi_R-\psi_L^\dagger\sigma^i\psi_L\bigr).
\end{aligned}
\right.
\tag{1.176}
```

For spatial indices $`i,j`$, the two terms are the orbital and spin angular momenta. The components $`J^{0i}`$ are the boost charges. On shell, $`dJ^{\mu\nu}/dt=0`$ for convergent integrals with vanishing boundary fluxes.

**Conserved Quantities: Internal and Gauge Symmetries**

The free Dirac Lagrangian has a global $`U(1)`$ symmetry. For constant $`\alpha`$,

```math
\left.
\psi'=e^{i\alpha}\psi,\qquad
\bar\psi'=e^{-i\alpha}\bar\psi.
\right.
\tag{1.177}
```

The associated current is

```math
\left.
j^\mu=\bar\psi\gamma^\mu\psi,\qquad \partial_\mu j^\mu=0.
\right.
\tag{1.178}
```

The conserved charge is

```math
\left.
Q=\int d^3x\,j^0=\int d^3x\,\psi^\dagger\psi,
\qquad \frac{dQ}{dt}=0.
\right.
\tag{1.179}
```

For a local phase $`\lambda(x)`$, $`\mathcal L'=\mathcal L-j^\mu\partial_\mu\lambda`$; local gauge invariance requires coupling to a gauge field.

<br><br>

<a id="weyl-spinor-solutions"></a>
#### Solutions of the Dirac Equation in the Weyl Representation

In terms of $`\psi_L,\psi_R`$, the Dirac equation (1.161) reads

```math
\left.
\begin{pmatrix}-m&i\sigma^\mu\partial_\mu\\i\bar\sigma^\mu\partial_\mu&-m\end{pmatrix}
\begin{pmatrix}\psi_L\\\psi_R\end{pmatrix}=0
\quad\Longleftrightarrow\quad
\begin{cases}
i\sigma^\mu\partial_\mu\psi_R-m\psi_L=0,\\
i\bar\sigma^\mu\partial_\mu\psi_L-m\psi_R=0.
\end{cases}
\right.
\tag{1.180}
```

For $`m=0`$ it reduces to the Weyl equations

```math
\left.
\begin{cases}
i\bigl(\partial_t-\boldsymbol\sigma\cdot\nabla\bigr)\psi_L=0,\\
i\bigl(\partial_t+\boldsymbol\sigma\cdot\nabla\bigr)\psi_R=0.
\end{cases}
\right.
\tag{1.181}
```

**Plane-Wave Solutions of the Dirac Equation**

<div style="margin-left: 2em;">

In the labels $`\lvert p^0,\mathbf p\rangle`$, $`p^0`$ and $`\mathbf p`$ are the eigenvalues of $`i\partial_t`$ and $`-i\nabla`$, respectively. The spin label is suppressed.

**Plane Waves**

A simultaneous eigenmode has the form

```math
\left.
\begin{aligned}
i\partial_t\psi(x)&=p^0\psi(x), & -i\nabla\psi(x)&=\mathbf p\,\psi(x),\\
\psi(x)&=w(p)e^{-ip\cdot x}, & w(p)&=\begin{pmatrix}w_L\\w_R\end{pmatrix},
\end{aligned}
\right.
\tag{1.182}
```

where $`w_L,w_R\in\mathbb C^2`$ are constant and $`p\cdot x=p^0t-\mathbf p\cdot\mathbf x`$.

**Four-Momentum Eigenvalues**

Apply $`i\gamma^\mu\partial_\mu+m`$ to the Dirac equation (1.161). With $`\Box:=\eta^{\mu\nu}\partial_\mu\partial_\nu=\partial_t^2-\nabla^2`$,

```math
\left.
\begin{aligned}
0&=\bigl(i\gamma^\mu\partial_\mu+m\bigr)\bigl(i\gamma^\nu\partial_\nu-m\bigr)\psi\\
 &=-\bigl(\tfrac12\{\gamma^\mu,\gamma^\nu\}\partial_\mu\partial_\nu+m^2\bigr)\psi
 =-\bigl(\Box+m^2\bigr)\psi.
\end{aligned}
\right.
\tag{1.183}
```

Substituting the plane wave (1.182) gives

```math
\left.
p^2=(p^0)^2-\mathbf p^2=m^2
\quad\Longrightarrow\quad
p^0=\pm E_{\mathbf p},\qquad
E_{\mathbf p}:=\sqrt{\mathbf p^2+m^2},
\right.
\tag{1.184}
```

while the Dirac equation (1.161) fixes the spinor on each branch,

```math
\left.
\bigl(\not p-m\bigr)w(p)=0,
\qquad
\not p:=p^\mu\gamma_\mu=p^0\gamma^0-\boldsymbol\gamma\cdot\mathbf p.
\right.
\tag{1.185}
```

**Positive-Energy Solutions $`\lvert E_{\mathbf p},\mathbf p\rangle`$**

For $`p=(E_{\mathbf p},\mathbf p)`$, the plane wave is $`\psi_+(x)=u^s(p)e^{-iE_{\mathbf p}t+i\mathbf p\cdot\mathbf x}`$.

*Rest frame.* Take $`m>0`$. At $`p=(m,\mathbf 0)`$ the phase is $`e^{-imt}`$. In the Weyl representation (0.12), (1.185) gives

```math
\left.
\begin{aligned}
\bigl(m\gamma^0-m\bigr)\begin{pmatrix}u_L(\mathbf 0)\\u_R(\mathbf 0)\end{pmatrix}
&=\begin{pmatrix}-mI_2&mI_2\\mI_2&-mI_2\end{pmatrix}
\begin{pmatrix}u_L(\mathbf 0)\\u_R(\mathbf 0)\end{pmatrix}=0\\[6pt]
\Longrightarrow\quad u_L(\mathbf 0)&=u_R(\mathbf 0).
\end{aligned}
\right.
\tag{1.186}
```

There are two independent solutions,

```math
\left.
u^s(\mathbf 0)=\sqrt m\begin{pmatrix}\xi^s\\\xi^s\end{pmatrix},\qquad s=1,2,
\right.
\tag{1.187}
```

where $`\{\xi^s\}`$ is a basis of $`\mathbb C^2`$ with $`\xi^{r\dagger}\xi^s=\delta^{rs}`$.

*Boost along $`z`$.* Take $`\omega_{03}=\eta`$ in (1.150), so that $`\mathbf p=(0,0,p^3)`$ and $`\tanh\eta=v=p^3/E_{\mathbf p}`$. Then

```math
\left.
\begin{aligned}
\Lambda_{\frac12}=e^{-i\eta S^{03}}
&=\exp\Bigl[-i\eta\Bigl(-\frac i2\Bigr)\begin{pmatrix}\sigma^3&0\\0&-\sigma^3\end{pmatrix}\Bigr]
=\begin{pmatrix}e^{-\frac12\eta\sigma^3}&0\\0&e^{\frac12\eta\sigma^3}\end{pmatrix}\\
&=\mathop{\rm diag}\nolimits \bigl(e^{-\eta/2},\,e^{\eta/2},\,e^{\eta/2},\,e^{-\eta/2}\bigr),
\end{aligned}
\right.
\tag{1.188}
```

```math
\left.
\tanh\eta=v
\ \Longrightarrow\
e^{\pm\eta}=\sqrt{\frac{1\pm v}{1\mp v}}=\frac{E_{\mathbf p}\pm p^3}{m},
\qquad
e^{\pm\eta/2}=\sqrt{\frac{E_{\mathbf p}\pm p^3}{m}}.
\right.
\tag{1.189}
```

Hence

```math
\left.
u^s(p)=\Lambda_{\frac12}u^s(\mathbf 0)
=\mathop{\rm diag}\nolimits \Bigl(\sqrt{E_{\mathbf p}-p^3},\,\sqrt{E_{\mathbf p}+p^3},\,\sqrt{E_{\mathbf p}+p^3},\,\sqrt{E_{\mathbf p}-p^3}\Bigr)
\begin{pmatrix}\xi^s\\\xi^s\end{pmatrix}.
\right.
\tag{1.190}
```

With $`\xi^1=(1,0)^T`$ and $`\xi^2=(0,1)^T`$,

```math
\left.
\begin{aligned}
u^1(p)&=\bigl(\sqrt{E_{\mathbf p}-p^3},\,0,\,\sqrt{E_{\mathbf p}+p^3},\,0\bigr)^T,
&\lim_{\eta\to\infty}\frac{u^1(p)}{\sqrt{2E_{\mathbf p}}}&=(0,0,1,0)^T,\\
u^2(p)&=\bigl(0,\,\sqrt{E_{\mathbf p}+p^3},\,0,\,\sqrt{E_{\mathbf p}-p^3}\bigr)^T,
&\lim_{\eta\to\infty}\frac{u^2(p)}{\sqrt{2E_{\mathbf p}}}&=(0,1,0,0)^T .
\end{aligned}
\right.
\tag{1.191}
```

*Arbitrary momentum.* For a boost along $`z`$, the two diagonal blocks of $`\sqrt m\,\Lambda_{\frac12}`$ are $`\sqrt{E_{\mathbf p}I_2\mp p^3\sigma^3}`$. Rotating the boost direction gives

```math
\left.
\sqrt m\,\Lambda_{\frac12}=\begin{pmatrix}\sqrt{p\cdot\sigma}&0\\0&\sqrt{p\cdot\bar\sigma}\end{pmatrix}.
\right.
\tag{1.192}
```

Here

```math
\left.
p\cdot\sigma:=p_\mu\sigma^\mu=p^0I_2-\mathbf p\cdot\boldsymbol\sigma,
\quad
p\cdot\bar\sigma:=p_\mu\bar\sigma^\mu=p^0I_2+\mathbf p\cdot\boldsymbol\sigma,
\right.
\tag{1.193}
```

with positive square roots. The positive-energy solutions are

```math
\left.
\psi_+(x)=u^s(p)\,e^{-ip\cdot x},\qquad
u^s(p)=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix},\qquad
p^\mu=(E_{\mathbf p},p^1,p^2,p^3).
\right.
\tag{1.194}
```

For $`p^0=E_{\mathbf p}`$, (1.185) reads

```math
\left.
\bigl(\gamma^0E_{\mathbf p}-\boldsymbol\gamma\cdot\mathbf p-m\bigr)u^s(p)=0.
\right.
\tag{1.195}
```

*Verification.* The two Weyl blocks commute and satisfy

```math
\left.
\begin{aligned}
(p\cdot\bar\sigma)(p\cdot\sigma)
&=\bigl(p^0I_2+p^i\sigma^i\bigr)\bigl(p^0I_2-p^j\sigma^j\bigr)\\
&=(p^0)^2 I_2-\frac12\{\sigma^i,\sigma^j\}p^ip^j\\
&=\bigl((p^0)^2-\mathbf p^2\bigr)I_2=m^2I_2.
\end{aligned}
\right.
\tag{1.196}
```

```math
\left.
\begin{aligned}
\bigl(\not p-m\bigr)u^s(p)
&=\begin{pmatrix}-m&p\cdot\sigma\\p\cdot\bar\sigma&-m\end{pmatrix}
\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix}\\
&=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\bigl(\sqrt{(p\cdot\sigma)(p\cdot\bar\sigma)}-m\bigr)\xi^s\\\sqrt{p\cdot\bar\sigma}\,\bigl(\sqrt{(p\cdot\bar\sigma)(p\cdot\sigma)}-m\bigr)\xi^s\end{pmatrix}=0.
\end{aligned}
\right.
\tag{1.197}
```

**Negative-Energy Solutions $`\lvert -E_{\mathbf p},\mathbf p\rangle`$**

For $`p=(-E_{\mathbf p},\mathbf p)`$, the plane wave is $`\psi_-(x)=\widetilde u^s(p)e^{iE_{\mathbf p}t+i\mathbf p\cdot\mathbf x}`$. Equation (1.185) gives

```math
\left.
\bigl(-\gamma^0E_{\mathbf p}-\boldsymbol\gamma\cdot\mathbf p-m\bigr)\widetilde u^s(p)=0
\quad\Longleftrightarrow\quad
\bigl(\gamma^0E_{\mathbf p}-\boldsymbol\gamma\cdot(-\mathbf p)+m\bigr)\widetilde u^s(p)=0,
\right.
\tag{1.198}
```

which is (1.195) with $`\mathbf p\to-\mathbf p`$ and $`m\to-m`$. Hence

```math
\left.
\widetilde u^s(p)=\begin{pmatrix}\sqrt{E_{\mathbf p}I_2+\mathbf p\cdot\boldsymbol\sigma}\,\xi^s\\-\sqrt{E_{\mathbf p}I_2-\mathbf p\cdot\boldsymbol\sigma}\,\xi^s\end{pmatrix}
=\begin{pmatrix}\sqrt{-p\cdot\sigma}\,\xi^s\\-\sqrt{-p\cdot\bar\sigma}\,\xi^s\end{pmatrix},
\qquad p^0=-E_{\mathbf p}.
\right.
\tag{1.199}
```

Substituting the spinor gives

```math
\left.
\psi_-(x)=\widetilde u^s(p)e^{-ip\cdot x}
=\begin{pmatrix}
\sqrt{-p\cdot\sigma}\,\xi^s\\
-\sqrt{-p\cdot\bar\sigma}\,\xi^s
\end{pmatrix}
e^{\,iE_{\mathbf p}t+i\mathbf p\cdot\mathbf x}.
\right.
\tag{1.200}
```

**Negative-Energy Solutions $`\lvert -E_{\mathbf k},-\mathbf k\rangle`$**

We seek a four-momentum $`k`$ for which the negative-energy wave (1.200) has phase $`e^{+ik\cdot x}`$. Since $`E_{-\mathbf p}=E_{\mathbf p}`$, we can write

```math
\left.
\begin{aligned}
\psi_-(x)
&=\widetilde u^s(p)\,e^{\,iE_{\mathbf p}t-i(-\mathbf p)\cdot\mathbf x}\\
&=\widetilde u^s(p)\,e^{\,iE_{-\mathbf p}t-i(-\mathbf p)\cdot\mathbf x}.
\end{aligned}
\right.
\tag{1.201}
```

Comparing the exponent with $`ik^0t-i\mathbf k\cdot\mathbf x`$ gives $`\mathbf k=-\mathbf p`$ and $`k^0=E_{-\mathbf p}`$. Since $`p^0=-E_{\mathbf p}`$, the two four-momenta satisfy

```math
\left.
k=(E_{\mathbf k},\mathbf k)=(E_{-\mathbf p},-\mathbf p)=-p.
\right.
\tag{1.202}
```

The spinor in (1.200) is therefore evaluated at $`p=-k`$. Denoting this same spinor by $`v^s(k)`$, we obtain

```math
\left.
\psi_-(x)=\widetilde u^s(-k)\,e^{ik\cdot x}=v^s(k)\,e^{ik\cdot x}.
\right.
\tag{1.203}
```

With the same spin basis $`\xi^s`$, (1.199) gives

```math
\left.
v^s(k):=\widetilde u^s(-k)
=\begin{pmatrix}\sqrt{k\cdot\sigma}\,\xi^s\\-\sqrt{k\cdot\bar\sigma}\,\xi^s\end{pmatrix}.
\right.
\tag{1.204}
```

At $`p=-k`$, the Dirac equation (1.185) becomes $`(\not k+m)v^s(k)=0`$. Acting with $`i\partial_\mu`$ on (1.203) gives the eigenvalue $`-k_\mu=p_\mu`$, so the energy of this mode is still $`-E_{\mathbf k}`$.

</div>

**Properties of the Solutions**

For $`p=(E_{\mathbf p},\mathbf p)`$, the Weyl spinors are $`u^s(p)=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix}`$ and $`v^s(p)=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\-\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix}`$.

**(1) Orthonormality**

From (1.194), $`u^\dagger u=2E_{\mathbf p}\,\xi^\dagger\xi`$ and $`\bar uu=2m\,\xi^\dagger\xi`$. With $`\xi^{r\dagger}\xi^s=\delta^{rs}`$,

```math
\left.
\begin{aligned}
u^{r\dagger}(p)\,u^s(p)&=2E_{\mathbf p}\,\delta^{rs}, &\qquad \bar u^r(p)\,u^s(p)&=2m\,\delta^{rs},\\
v^{r\dagger}(p)\,v^s(p)&=2E_{\mathbf p}\,\delta^{rs}, &\qquad \bar v^r(p)\,v^s(p)&=-2m\,\delta^{rs}.
\end{aligned}
\right.
\tag{1.205}
```

The particle and antiparticle spinors also satisfy

```math
\left.
u^{r\dagger}(p)\,v^s(p')=v^{r\dagger}(p')\,u^s(p)=0, \qquad p':=(p^0,-\mathbf p).
\right.
\tag{1.206}
```

**(2) Completeness (Spin Sums)**

With $`\sum_s\xi^s\xi^{s\dagger}=I_2`$,

```math
\left.
\sum_s u^s(p)\,\bar u^s(p)=\not p+m,\qquad
\sum_s v^s(p)\,\bar v^s(p)=\not p-m.
\right.
\tag{1.207}
```

<br><br>

<a id="choice-of-index-s"></a>
#### Choice of Index $`s`$

The plane waves $`u^s(p)e^{-ip\cdot x}`$ and $`v^s(p)e^{+ip\cdot x}`$ are eigenfunctions of $`i\partial^\mu`$ with eigenvalues $`p^\mu`$ and $`-p^\mu`$, respectively, where $`p^0=E_{\mathbf p}`$. Each eigenvalue is twofold degenerate because the two independent choices of $`\xi^s`$ give modes with the same four-momentum. To distinguish them, we complete the set of commuting observables by choosing a spin component.

<a id="choice-of-index-s-spin-z"></a>
<div style="margin-left: 2em;">

$`\circ`$ Spin Projection Along the $`z`$-Axis

For a free Dirac mode of three-momentum $`\mathbf p`$, (1.161) gives $`H_{\mathbf p}=\boldsymbol\alpha\cdot\mathbf p+m\gamma^0`$, where $`\alpha^j:=\gamma^0\gamma^j`$. Equations (1.149) and (1.151) give the matrices in the Weyl representation. Their commutators follow from (0.8).

```math
\left.
\begin{gathered}
\begin{aligned}
S^3=S^{12}
&=\frac12\begin{pmatrix}
1&0&0&0\\0&-1&0&0\\0&0&1&0\\0&0&0&-1
\end{pmatrix},\\[5pt]
H_{\mathbf p}
&=\begin{pmatrix}
-\boldsymbol\sigma\cdot\mathbf p&mI_2\\mI_2&\boldsymbol\sigma\cdot\mathbf p
\end{pmatrix}
=\begin{pmatrix}
-p^3&-p^1+ip^2&m&0\\
-p^1-ip^2&p^3&0&m\\
m&0&p^3&p^1-ip^2\\
0&m&p^1+ip^2&-p^3
\end{pmatrix}.
\end{aligned}\\[6pt]
\begin{aligned}
[S^3,\gamma^0]&=0, &
[S^3,\alpha^j]&=\tfrac12\,\mathop{\rm diag}\nolimits \bigl(-[\sigma^3,\sigma^j],[\sigma^3,\sigma^j]\bigr)
=i\sum_k\epsilon^{3jk}\alpha^k,\\
[S^3,H_{\mathbf p}]&=i\bigl(p^1\alpha^2-p^2\alpha^1\bigr), &
[S^3,H_{\mathbf 0}]&=m[S^3,\gamma^0]=0.
\end{aligned}
\end{gathered}
\right.
\tag{1.208}
```

Thus $`S^3`$ commutes with $`H_{\mathbf p}`$ only when $`p^1=p^2=0`$. For $`m>0`$ in the rest frame, $`H_{\mathbf 0}=m\gamma^0`$ and $`S^3`$ can be diagonalized together. On the two-component spinors, $`S^3`$ acts as $`\sigma^3/2`$. Its orthonormal eigenbasis is

```math
\left.
\begin{aligned}
\xi^1&=\begin{pmatrix}1\\0\end{pmatrix}, &
\tfrac12\sigma^3\xi^1&=+\tfrac12\xi^1,\\
\xi^2&=\begin{pmatrix}0\\1\end{pmatrix}, &
\tfrac12\sigma^3\xi^2&=-\tfrac12\xi^2.
\end{aligned}
\right.
\tag{1.209}
```

Let $`\lambda_s`$ denote the spin projection for the basis spinor $`\xi^s`$. Equation (1.209) gives $`\lambda_1=+\tfrac12`$ and $`\lambda_2=-\tfrac12`$. The rest spinors (1.187) and (1.204) form a simultaneous eigenbasis of $`H_{\mathbf 0}`$ and $`S^3`$.

```math
\left.
\begin{aligned}
u^s(\mathbf 0)&=\sqrt m\begin{pmatrix}\xi^s\\ \xi^s\end{pmatrix}, &
H_{\mathbf 0}u^s(\mathbf 0)&=+m u^s(\mathbf 0), &
S^3u^s(\mathbf 0)&=\lambda_s u^s(\mathbf 0),\\
v^s(\mathbf 0)&=\sqrt m\begin{pmatrix}\xi^s\\-\xi^s\end{pmatrix}, &
H_{\mathbf 0}v^s(\mathbf 0)&=-m v^s(\mathbf 0), &
S^3v^s(\mathbf 0)&=\lambda_s v^s(\mathbf 0).
\end{aligned}
\right.
\tag{1.210}
```

Each pair of eigenvalues $`(\pm m,\lambda_s)`$ selects one spin state at $`\mathbf p=\mathbf 0`$. Boosting these states gives the basis at momentum $`p`$ with the same rest-frame spin label $`s`$.

</div>

<a id="choice-of-index-s-helicity"></a>
<div style="margin-left: 2em;">

$`\circ`$ Helicity

For a plane wave of three-momentum $`\mathbf p\neq\mathbf 0`$, helicity is the spin projection along $`\mathbf p`$. Write $`h_{\mathbf p}`$ for its matrix on that momentum eigenspace. In the Weyl representation (1.208),

```math
\left.
\begin{aligned}
h_{\mathbf p}
&=\frac{\mathbf S\cdot\mathbf p}{|\mathbf p|}
=\frac{1}{2|\mathbf p|}\begin{pmatrix}
p^3&p^1-ip^2&0&0\\
p^1+ip^2&-p^3&0&0\\
0&0&p^3&p^1-ip^2\\
0&0&p^1+ip^2&-p^3
\end{pmatrix},\\[5pt]
H_{\mathbf p}
&=\begin{pmatrix}
-\boldsymbol\sigma\cdot\mathbf p&mI_2\\mI_2&\boldsymbol\sigma\cdot\mathbf p
\end{pmatrix}.
\end{aligned}
\right.
\tag{1.211}
```

The two diagonal blocks of $`h_{\mathbf p}`$ are identical. Since $`(\boldsymbol\sigma\cdot\mathbf p)^2=|\mathbf p|^2 I_2`$ by (0.7), direct multiplication gives

```math
\left.
h_{\mathbf p}H_{\mathbf p}=H_{\mathbf p}h_{\mathbf p}
=\frac{1}{2|\mathbf p|}\begin{pmatrix}
-|\mathbf p|^2 I_2&m\,\boldsymbol\sigma\cdot\mathbf p\\
m\,\boldsymbol\sigma\cdot\mathbf p&|\mathbf p|^2 I_2
\end{pmatrix},
\qquad [h_{\mathbf p},H_{\mathbf p}]=0.
\right.
\tag{1.212}
```

Thus for any nonzero momentum we can choose a simultaneous eigenbasis of energy and helicity. Let $`\mathbf p/|\mathbf p|=(\sin\theta\cos\varphi,\sin\theta\sin\varphi,\cos\theta)`$. With $`\lambda_1=+\tfrac12`$ and $`\lambda_2=-\tfrac12`$, an orthonormal basis for spin along this direction is

```math
\left.
\begin{gathered}
\xi^1=\begin{pmatrix}\cos(\theta/2)\\ e^{i\varphi}\sin(\theta/2)\end{pmatrix},
\qquad
\xi^2=\begin{pmatrix}-e^{-i\varphi}\sin(\theta/2)\\ \cos(\theta/2)\end{pmatrix},\\[5pt]
\frac{\boldsymbol\sigma\cdot\mathbf p}{2|\mathbf p|}\,\xi^s
=\frac12\begin{pmatrix}
\cos\theta&e^{-i\varphi}\sin\theta\\
e^{i\varphi}\sin\theta&-\cos\theta
\end{pmatrix}\xi^s
=\lambda_s\xi^s.
\end{gathered}
\right.
\tag{1.213}
```

For momentum along $`+z`$, $`\theta=0`$ and these spinors reduce to (1.209). At $`\mathbf p=\mathbf 0`$ the projection axis is undefined.

Use the same $`\xi^s`$ from (1.213) in $`u^s(p)`$ and $`v^s(p)`$, with $`p=(E_{\mathbf p},\mathbf p)`$. Since $`\mathbf p\cdot\boldsymbol\sigma`$ acts on $`\xi^s`$ as $`2\lambda_s|\mathbf p|`$, (1.194) and (1.204) give

```math
\left.
\begin{aligned}
u^s(p)&=\begin{pmatrix}
\sqrt{E_{\mathbf p}-2\lambda_s|\mathbf p|}\,\xi^s\\
\sqrt{E_{\mathbf p}+2\lambda_s|\mathbf p|}\,\xi^s
\end{pmatrix},
& v^s(p)&=\begin{pmatrix}
\sqrt{E_{\mathbf p}-2\lambda_s|\mathbf p|}\,\xi^s\\
-\sqrt{E_{\mathbf p}+2\lambda_s|\mathbf p|}\,\xi^s
\end{pmatrix}.
\end{aligned}
\right.
\tag{1.214}
```

The phase $`e^{-ip\cdot x}`$ has momentum $`\mathbf p`$, while $`e^{+ip\cdot x}`$ has momentum $`-\mathbf p`$. Both spinors in (1.214) have spin projection $`\lambda_s`$ along $`\mathbf p`$. For the second wave, helicity is measured along $`-\mathbf p`$, so $`h_{-\mathbf p}=-h_{\mathbf p}`$. The joint eigenvalue equations are

```math
\left.
\begin{aligned}
H_{\mathbf p}u^s(p)&=+E_{\mathbf p}\,u^s(p), &
h_{\mathbf p}u^s(p)&=+\lambda_s u^s(p),\\
H_{-\mathbf p}v^s(p)&=-E_{\mathbf p}\,v^s(p), &
h_{-\mathbf p}v^s(p)&=-\lambda_s v^s(p).
\end{aligned}
\right.
\tag{1.215}
```

</div>

<br><br>

<a id="dirac-bilinears"></a>
#### Dirac Bilinears

Bilinears have the form $`\bar\psi\Gamma\psi`$ with $`\Gamma`$ a $`4\times4`$ matrix. A basis of the $`4\times4`$ matrices consists of 16 matrices:

<div style="display: flex; justify-content: center;">

| $`\Gamma`$ | Number | Replaced by |
|:---:|:---:|:---:|
| $`I_4`$ | 1 | |
| $`\gamma^\mu`$ | 4 | |
| $`S^{\mu\nu}`$ | 6 | |
| $`\gamma^{[\mu}\gamma^\nu\gamma^{\rho]}`$ | 4 | $`\gamma^5\gamma^\mu`$ |
| $`\gamma^{[\mu}\gamma^\nu\gamma^\rho\gamma^{\sigma]}`$ | 1 | $`\gamma^5`$ |

</div>

where

```math
\left.
\gamma^5=\frac{i}{4!}\epsilon_{\mu\nu\rho\sigma}\gamma^\mu\gamma^\nu\gamma^\rho\gamma^\sigma,
\qquad \epsilon_{0123}=+1,
\right.
\tag{1.216}
```

which agrees with (0.17). Under $`\psi\to\Lambda_{\frac12}\psi`$, $`\bar\psi\to\bar\psi\Lambda_{\frac12}^{-1}`$,

```math
\left.
\begin{aligned}
\bar\psi\psi&\xrightarrow{\ \Lambda\ }\bar\psi\psi,\\
\bar\psi\gamma^\mu\psi&\xrightarrow{\ \Lambda\ }\bar\psi\Lambda_{\frac12}^{-1}\gamma^\mu\Lambda_{\frac12}\psi=\Lambda^\mu{}_\nu\,\bar\psi\gamma^\nu\psi,\\
\bar\psi S^{\mu\nu}\psi&\xrightarrow{\ \Lambda\ }\Lambda^\mu{}_\rho\Lambda^\nu{}_\sigma\,\bar\psi S^{\rho\sigma}\psi,\\
\bar\psi\gamma^5\gamma^\mu\psi&\xrightarrow{\ \Lambda\ }\det[\Lambda]\,\Lambda^\mu{}_\nu\,\bar\psi\gamma^5\gamma^\nu\psi\qquad\text{(pseudovector)},\\
\bar\psi\gamma^5\psi&\xrightarrow{\ \Lambda\ }\det[\Lambda]\,\bar\psi\gamma^5\psi\qquad\text{(pseudoscalar)}.
\end{aligned}
\right.
\tag{1.217}
```

**Proof** (for $`\gamma^5`$)

```math
\left.
\begin{aligned}
\Lambda_{\frac12}^{-1}\gamma^5\Lambda_{\frac12}
&=\frac{i}{4!}\epsilon_{\mu\nu\rho\sigma}\Lambda^\mu{}_\alpha\Lambda^\nu{}_\beta\Lambda^\rho{}_\kappa\Lambda^\sigma{}_\lambda\,\gamma^\alpha\gamma^\beta\gamma^\kappa\gamma^\lambda\\
&=\frac{i}{4!}\det[\Lambda]\,\epsilon_{\alpha\beta\kappa\lambda}\gamma^\alpha\gamma^\beta\gamma^\kappa\gamma^\lambda
=\det[\Lambda]\,\gamma^5.
\end{aligned}
\right.
\tag{1.218}
```

**Chirality**

```math
\left.
\gamma^5\begin{pmatrix}\psi_L\\0\end{pmatrix}=-\begin{pmatrix}\psi_L\\0\end{pmatrix},
\qquad
\gamma^5\begin{pmatrix}0\\\psi_R\end{pmatrix}=\begin{pmatrix}0\\\psi_R\end{pmatrix}.
\right.
\tag{1.219}
```

The left- and right-handed projection operators are

```math
\left.
P_L:=\frac{I_4-\gamma^5}2,\qquad P_R:=\frac{I_4+\gamma^5}2
\quad\Longrightarrow\quad
\begin{cases}
P_L+P_R=I_4,\\
P_LP_R=P_RP_L=0,\\
P_L^n=P_L,\quad P_R^n=P_R.
\end{cases}
\right.
\tag{1.220}
```

**Vector and Axial Currents**

```math
\left.
j^\mu:=\bar\psi\gamma^\mu\psi,\qquad
j^{\mu5}:=\bar\psi\gamma^\mu\gamma^5\psi.
\right.
\tag{1.221}
```

The Euler–Lagrange equation of (1.159) for $`\psi`$ is $`-i\partial_\mu\bar\psi\gamma^\mu-m\bar\psi=0`$. Together with (1.161),

```math
\left.
\partial_\mu j^\mu=(\partial_\mu\bar\psi)\gamma^\mu\psi+\bar\psi\gamma^\mu\partial_\mu\psi
=im\bar\psi\psi-im\bar\psi\psi=0
\quad\Longrightarrow\quad
\int d^3x\,\bar\psi\gamma^0\psi=\text{const}.
\right.
\tag{1.222}
```

**Helicity**

```math
\left.
h:=\frac{\mathbf p}{|\mathbf p|}\cdot\mathbf S,\qquad
\mathbf S:=\frac12\begin{pmatrix}\boldsymbol\sigma&0\\0&\boldsymbol\sigma\end{pmatrix}.
\right.
\tag{1.223}
```

For $`\mathbf p=(0,0,p^3)`$ with $`p^3>0`$, the spinors (1.191) satisfy $`h\,u^1=\frac12u^1`$ and $`h\,u^2=-\frac12u^2`$.


<br><br>

<a id="proca-field"></a>
### 1.8 The Proca Field

<a id="proca-lagrangian"></a>
#### Lagrangian

For a real vector field with $`m>0`$,

```math
\left.
F_{\mu\nu}:=\partial_\mu A_\nu-\partial_\nu A_\mu.
\right.
\tag{1.224}
```

The Proca Lagrangian is

```math
\left.
\mathcal L=-\frac14F_{\mu\nu}F^{\mu\nu}
+\frac12m^2A_\mu A^\mu.
\right.
\tag{1.225}
```

```math
\left.
\partial_\mu F^{\mu\nu}+m^2A^\nu=0,
\qquad
\partial_\mu A^\mu=0,
\qquad
(\partial_\mu\partial^\mu+m^2)A^\nu=0.
\right.
\tag{1.226}
```

Here $`\partial_\mu A^\mu=0`$ follows from the equations of motion.

**Canonical Momenta and Hamiltonian**

Choose $`A_\mu`$ as canonical coordinates. All brackets below are at equal time:

```math
\left.
\Pi^\mu:=\frac{\partial\mathcal L}{\partial\dot A_\mu}=F^{\mu0},
\qquad
\Pi^0=0,
\qquad
\Pi^i=\dot A_i-\partial_iA_0.
\right.
\tag{1.227}
```

The equal-time canonical bracket is

```math
\left.
\{A_\mu(\mathbf x),\Pi^\nu(\mathbf y)\}_{\mathrm{PB}}
=\delta_\mu{}^\nu\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.228}
```

With vanishing spatial surface terms,

```math
\left.
\begin{aligned}
H_c&=\int d^3x\left[
\frac12\sum_i(\Pi^i)^2+\frac14\sum_{i,j}(F_{ij})^2
+\frac{m^2}{2}\sum_i(A_i)^2
-\frac{m^2}{2}A_0^2-A_0\partial_i\Pi^i\right],\\
H_T&=H_c+\int d^3x\,u\,\Pi^0.
\end{aligned}
\right.
\tag{1.229}
```

**Second-Class Constraints**

```math
\left.
\chi_1:=\Pi^0\approx0, \qquad
\chi_2:=\partial_i\Pi^i+m^2A_0\approx0.
\right.
\tag{1.230}
```

Their equal-time bracket is

```math
\left.
\{\chi_1(\mathbf x),\chi_2(\mathbf y)\}_{\mathrm{PB}}
=-m^2\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.231}
```

The number of physical degrees of freedom per point is

```math
\left.
N_{\mathrm{physical}}=4-\frac22=3.
\right.
\tag{1.232}
```

Preserving $`\chi_2`$ fixes $`u=\sum_i\partial_iA_i`$; there are no further constraints.

Here $`\chi_1`$ is primary and $`\chi_2`$ is secondary; both are second class.

**Reduced Hamiltonian**

Eliminating $`\Pi^0`$ and $`A_0`$ gives

```math
\left.
A_0=-\frac{\partial_i\Pi^i}{m^2}.
\right.
\tag{1.233}
```

Substituting into the Hamiltonian yields

```math
\left.
H_{\mathrm{red}}=\int d^3x\left[
\frac12\sum_i(\Pi^i)^2+\frac14\sum_{i,j}(F_{ij})^2
+\frac{m^2}{2}\sum_i(A_i)^2
+\frac{(\partial_i\Pi^i)^2}{2m^2}
\right]\ge0.
\right.
\tag{1.234}
```

**Conserved Quantities: Spacetime Symmetries**

For the canonical variables $`A_\mu`$, translations give

```math
\left.
T^\mu{}_\nu=-F^{\mu\rho}\partial_\nu A_\rho-\delta^\mu{}_\nu\mathcal L, \qquad \partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.235}
```

```math
\left.
P_\nu=\int d^3x\,T^0{}_\nu, \qquad \frac{dP_\nu}{dt}=0.
\right.
\tag{1.236}
```

With $`T^{\mu\nu}:=T^\mu{}_\rho\eta^{\rho\nu}`$, the Lorentz charges include the vector spin contribution:

```math
\left.
J^{\mu\nu}=\int d^3x\left[
x^\mu T^{0\nu}-x^\nu T^{0\mu}
+\Pi^\mu A^\nu-\Pi^\nu A^\mu
\right],
\qquad
\frac{dJ^{\mu\nu}}{dt}=0.
\right.
\tag{1.237}
```

These are conserved on shell, with convergent integrals and vanishing boundary fluxes.

**Conserved Quantities: Internal and Gauge Symmetries**

For $`m>0`$, the mass term breaks the Maxwell gauge symmetry $`A_\mu\mapsto A_\mu+\partial_\mu\lambda(x)`$. The real Proca field has no complex $`U(1)`$ phase symmetry, so this model has no corresponding phase charge. Its constraint $`\partial_i\Pi^i+m^2A_0=0`$ is second class, as in (1.230)–(1.231).

<br><br>

<a id="proca-field-solutions"></a>
#### Solutions of the Proca Equation

For $`A^\mu(x)=\epsilon^\mu(p)e^{-ip\cdot x}`$, the field equation becomes

```math
\left.
\begin{aligned}
(m^2-p^2)\epsilon^\mu+p^\mu(p_\nu\epsilon^\nu)&=0,\\
m^2p_\mu\epsilon^\mu&=0.
\end{aligned}
\quad\Longrightarrow\quad
p^2=m^2,\qquad p_\mu\epsilon^\mu=0
\right.
\tag{1.238}
```

for a nonzero mode with $`m>0`$.

**Polarizations**

For $`p^2=m^2`$, $`p^0>0`$, there are three polarization vectors, $`r=1,2,3`$:

```math
\left.
p_\mu\epsilon_r^\mu(p)=0,
\qquad
\epsilon_{r\mu}^*(p)\epsilon_s^\mu(p)=-\delta_{rs}.
\right.
\tag{1.239}
```

Their polarization sum is

```math
\left.
\sum_{r=1}^3\epsilon_r^\mu(p)\epsilon_r^{\nu*}(p)
=-\eta^{\mu\nu}+\frac{p^\mu p^\nu}{m^2}.
\right.
\tag{1.240}
```


At rest, one may take $`\epsilon_r^\mu=(0,\mathbf e_r)`$ for an orthonormal spatial basis $`\mathbf e_r`$. For $`\mathbf p\ne0`$, choose $`\mathbf e_1,\mathbf e_2`$ perpendicular to $`\mathbf p`$, with $`\mathbf e_a\cdot\mathbf e_b=\delta_{ab}`$. With $`E_{\mathbf p}=\sqrt{\mathbf p^2+m^2}`$, a basis with two transverse and one longitudinal polarization is

```math
\left.
\epsilon_a^\mu(p)=(0,\mathbf e_a)\quad(a=1,2),
\qquad
\epsilon_3^\mu(p)=\left(\frac{|\mathbf p|}{m},
\frac{E_{\mathbf p}}{m}\frac{\mathbf p}{|\mathbf p|}\right).
\right.
\tag{1.241}
```

The real field is a superposition of these three modes, with $`p^0=E_{\mathbf p}`$:

```math
\left.
A^\mu(x)=\sum_{r=1}^3\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}
\left[
a_r(\mathbf p)\epsilon_r^\mu(p)e^{-ip\cdot x}
+a_r^*(\mathbf p)\epsilon_r^{\mu*}(p)e^{+ip\cdot x}
\right].
\right.
\tag{1.242}
```

Here $`a_r(\mathbf p)`$ are classical complex amplitudes; the transversality condition is imposed by the field equation, not by a gauge choice.

<br><br>

<a id="vector-field"></a>
### 1.9 The Vector Field

<a id="maxwell-lagrangian"></a>
#### Lagrangian

```math
\left.
\mathcal L=-\frac14F_{\mu\nu}F^{\mu\nu}.
\right.
\tag{1.243}
```

The field equation is

```math
\left.
\partial_\mu F^{\mu\nu}=0.
\right.
\tag{1.244}
```

The local gauge transformation is

```math
\left.
A_\mu'=A_\mu+\partial_\mu\lambda(x).
\right.
\tag{1.245}
```

**Hamiltonian and First-Class Constraints**

```math
\left.
\Pi^\mu=F^{\mu0}.
\right.
\tag{1.246}
```

The canonical and total Hamiltonians are

```math
\left.
\begin{aligned}
H_c&=\int d^3x\left[
\frac12\sum_i(\Pi^i)^2+\frac14\sum_{i,j}(F_{ij})^2
-A_0\partial_i\Pi^i\right],\\
H_T&=H_c+\int d^3x\,u\,\Pi^0.
\end{aligned}
\right.
\tag{1.247}
```

The primary and secondary constraints are

```math
\left.
\chi_1:=\Pi^0\approx0, \qquad
\chi_2:=\partial_i\Pi^i\approx0.
\right.
\tag{1.248}
```

Both constraints are first class:

```math
\left.
\{\chi_a(\mathbf x),\chi_b(\mathbf y)\}_{\mathrm{PB}}=0,
\qquad
a,b=1,2.
\right.
\tag{1.249}
```

The number of physical degrees of freedom per point is

```math
\left.
N_{\mathrm{physical}}=4-2=2.
\right.
\tag{1.250}
```

**Coulomb Gauge and Physical Hamiltonian**

In the absence of sources, with fields decaying at spatial infinity,

```math
\left.
\sum_i\partial_iA_i=0,
\qquad
A_0=0,
\qquad
\partial_i\Pi^i=0.
\right.
\tag{1.251}
```

The Hamiltonian for the transverse field is

```math
\left.
H_{\mathrm{physical}}
=\int d^3x\left[
\frac12\sum_i(\Pi^i)^2+\frac14\sum_{i,j}(F_{ij})^2
\right]\ge0.
\right.
\tag{1.252}
```

The remaining canonical variables are transverse.

**Conserved Quantities: Spacetime Symmetries**

The canonical energy–momentum tensor and four-momentum are

```math
\left.
T^\mu{}_\nu=-F^{\mu\rho}\partial_\nu A_\rho-\delta^\mu{}_\nu\mathcal L, \qquad \partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.253}
```

```math
\left.
P_\nu=\int d^3x\,T^0{}_\nu, \qquad \frac{dP_\nu}{dt}=0.
\right.
\tag{1.254}
```

With $`T^{\mu\nu}:=T^\mu{}_\rho\eta^{\rho\nu}`$, the rotation and boost charges are

```math
\left.
J^{\mu\nu}=\int d^3x\left[
x^\mu T^{0\nu}-x^\nu T^{0\mu}
+\Pi^\mu A^\nu-\Pi^\nu A^\mu
\right],
\qquad
\frac{dJ^{\mu\nu}}{dt}=0.
\right.
\tag{1.255}
```

These charges are conserved on shell when the integrals converge and boundary fluxes vanish. The canonical densities depend on the gauge; the integrated charges are invariant under gauge transformations whose boundary terms vanish.

**Conserved Quantities: Internal and Gauge Symmetries**

The local transformation in (1.245) gives a Noether identity and the Gauss constraint. For smooth source-free fields on all of $`\mathbb R^3`$,

```math
\left.
\partial_\nu\partial_\mu F^{\mu\nu}\equiv0.
\right.
\tag{1.256}
```

The Gauss constraint reads

```math
\left.
\partial_i\Pi^i=0.
\right.
\tag{1.257}
```

The electric flux through a sphere at infinity is

```math
\left.
Q_{\mathrm{el}}:=\lim_{R\to\infty}\oint_{|\mathbf x|=R}\Pi^i\,dS_i=0.
\right.
\tag{1.258}
```

There is no independent matter $`U(1)`$ number in this free-field model. Nonzero electric flux requires sources, singularities, or different boundary conditions.

<br><br>

<a id="maxwell-field-solutions"></a>
#### Solutions of the Maxwell Equations

**Lorenz Gauge**

```math
\left.
\partial_\mu A^\mu=0
\quad\Longrightarrow\quad
\partial_\mu\partial^\mu A^\nu=0.
\right.
\tag{1.259}
```

The residual gauge freedom is

```math
\left.
A_\mu\mapsto A_\mu+\partial_\mu\lambda,
\qquad
\partial_\mu\partial^\mu\lambda=0
\quad\text{(residual gauge freedom).}
\right.
\tag{1.260}
```


**Plane Waves and Physical Polarizations**

For a plane wave $`A^\mu(x)=\epsilon^\mu(p)e^{-ip\cdot x}`$ in Lorenz gauge,

```math
\left.
p^2=0,
\qquad
p^0=|\mathbf p|>0.
\right.
\tag{1.261}
```

The polarization obeys

```math
\left.
p_\mu\epsilon^\mu=0.
\right.
\tag{1.262}
```

Residual gauge transformations identify

```math
\left.
\epsilon^\mu\sim\epsilon^\mu+\lambda p^\mu.
\right.
\tag{1.263}
```

In the last expression, $`\lambda`$ is an arbitrary complex coefficient of a residual plane-wave gauge transformation. The constraint and this equivalence leave two physical polarizations. A Coulomb-gauge basis satisfies

```math
\left.
\epsilon_r^0(p)=0,\qquad
\mathbf p\cdot\boldsymbol\epsilon_r(p)=0,\qquad
\boldsymbol\epsilon_r^*(p)\cdot\boldsymbol\epsilon_s(p)=\delta_{rs},
\qquad r,s=1,2.
\right.
\tag{1.264}
```

Their spatial polarization sum is

```math
\left.
\sum_{r=1}^2\epsilon_r^i(p)\epsilon_r^{j*}(p)
=\delta^{ij}-\frac{p^ip^j}{|\mathbf p|^2}.
\right.
\tag{1.265}
```

For source-free wave packets, the real field in this gauge is, with $`p^0=|\mathbf p|`$,

```math
\left.
A^\mu(x)=\sum_{r=1}^2\int\frac{d^3p}{(2\pi)^3\,2|\mathbf p|}
\left[
a_r(\mathbf p)\epsilon_r^\mu(p)e^{-ip\cdot x}
+a_r^*(\mathbf p)\epsilon_r^{\mu*}(p)e^{+ip\cdot x}
\right].
\right.
\tag{1.266}
```

The $`a_r(\mathbf p)`$ are classical complex amplitudes. Other gauge representatives follow by adding $`\partial^\mu\lambda(x)`$.

<br><br>

<a id="qft-ch2"></a>
## 2. Operator Quantization


The first viewpoint in [Section 1.4](#classical-dynamics) naturally leads to operator quantization: spatial position labels the degrees of freedom, while time remains the evolution parameter. 


<br><br>
<a id="pictures-of-time-evolution"></a>
### 2.1 Pictures of Time Evolution

Throughout, the pictures are taken to coincide at $`t=0`$.

In the Hamiltonian formalism the dynamics is given by the Hamiltonian $`\hat H`$. The time dependence of an observable therefore has two sources:

1. The first is the dynamics of the system, i.e. the time evolution generated by $`\hat H`$, which differs from system to system: a different Hamiltonian gives the observable a different time dependence. 

2. The second is a change in the form of the observable itself, which appears as an explicit time dependence and is described mathematically by the partial derivative with respect to $`t`$.

For example, the position and momentum operators are the most basic observables. Their form is fixed by their own definition, so they carry no explicit time dependence, but they can still evolve in time. The form of an interaction, by contrast, can change with time: for a charged system, varying the strength of an external magnetic field by hand changes the form of the interaction.

<br>

<a id="schrodinger-picture"></a>
#### Schrödinger Picture

**The dynamics is carried entirely by the states; operators do not evolve in time.**

```math
\left.
\frac{d\hat O_S}{dt}-\frac{\partial\hat O_S}{\partial t}=0.
\right.
\tag{2.1}
```

Hence

```math
\left.
\frac{d\hat q_{S,a}}{dt}=\frac{\partial\hat q_{S,a}}{\partial t}=0,
\qquad
\frac{d\hat p_{S,a}}{dt}=\frac{\partial\hat p_{S,a}}{\partial t}=0.
\right.
\tag{2.2}
```

The time dependence of the states comes from the dynamics; as one of the axioms of quantum mechanics, it is given by the Schrödinger equation

```math
\left.
i\frac{\partial}{\partial t}|\psi_S(t)\rangle=\hat H_S|\psi_S(t)\rangle.
\right.
\tag{2.3}
```

**Solutions of the Schrödinger Equation**

Because the form of $`\hat H_S`$ in (2.3) may depend explicitly on time, the solution with initial state $`|\psi_S(t_0)\rangle`$ takes three forms.

<div style="margin-left: 2em;">

$`\circ`$ (1) $`\partial\hat H_S/\partial t = 0`$

When $`\hat H_S`$ has no explicit time dependence,

```math
\left.
|\psi_S(t)\rangle=e^{-i\hat H_S(t-t_0)}\,|\psi_S(t_0)\rangle,
\right.
\tag{2.4}
```

where the exponential of an operator is defined by the power series

```math
\left.
e^{\hat O}:=\sum_{n=0}^{\infty}\frac{1}{n!}\,\hat O^n.
\right.
\tag{2.5}
```

$`\circ`$ (2) $`\partial\hat H_S/\partial t\neq 0`$, with $`[\hat H_S(t),\hat H_S(t')]=0`$ for all $`t,t'`$

When $`\hat H_S(t)`$ commutes with itself at different times,

```math
\left.
|\psi_S(t)\rangle=\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)\,|\psi_S(t_0)\rangle,
\right.
\tag{2.6}
```

where the integrated operator is defined by its matrix elements

```math
\left.
\langle\psi_1|\int_{t_0}^{t}d\tau\,\hat H_S(\tau)|\psi_2\rangle
:=\int_{t_0}^{t}d\tau\,\langle\psi_1|\hat H_S(\tau)|\psi_2\rangle.
\right.
\tag{2.7}
```

Its $`n`$-th power satisfies

```math
\left.
\begin{aligned}
&\langle\psi_1|\Bigl(\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)^n|\psi_2\rangle\\
&\quad=\int_{t_0}^{t}\cdots\int_{t_0}^{t}d\tau_1\cdots d\tau_n\,
\langle\psi_1|\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)|\psi_2\rangle.
\end{aligned}
\right.
\tag{2.8}
```

By the product rule and the commutativity of $`\hat H_S`$ at different times,

```math
\left.
\begin{aligned}
\frac{\partial}{\partial t}\Bigl(\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)^n
&=\sum_{k=0}^{n-1}\Bigl(\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)^k\,\hat H_S(t)\,\Bigl(\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)^{n-1-k}\\
&=n\,\hat H_S(t)\Bigl(\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)^{n-1}.
\end{aligned}
\right.
\tag{2.9}
```

Hence

```math
\left.
\begin{aligned}
\frac{\partial}{\partial t}\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)
&=\sum_{n=1}^{\infty}\frac{(-i)^n}{n!}\,n\,\hat H_S(t)\Bigl(\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)^{n-1}\\
&=-i\hat H_S(t)\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr),
\end{aligned}
\right.
\tag{2.10}
```

which confirms that (2.6) solves (2.3).

$`\circ`$ (3) $`[\hat H_S(t),\hat H_S(t')]\neq 0`$ for some $`t,t'`$

In the general noncommuting case, for $`t\ge t_0`$,

```math
\left.
|\psi_S(t)\rangle=\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)\,|\psi_S(t_0)\rangle,
\right.
\tag{2.11}
```

where the time-ordered exponential is defined by the Dyson series

```math
\left.
\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)
:=\sum_{n=0}^{\infty}\frac{(-i)^n}{n!}\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_n\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)].
\right.
\tag{2.12}
```

The time-ordered product $`\mathcal T`$ orders operators with time decreasing from left to right:

```math
\left.
\mathcal T[\hat H_S(\tau_1)\hat H_S(\tau_2)]
:=\theta(\tau_1-\tau_2)\,\hat H_S(\tau_1)\hat H_S(\tau_2)+\theta(\tau_2-\tau_1)\,\hat H_S(\tau_2)\hat H_S(\tau_1),
\right.
\tag{2.13}
```

and analogously for $`n`$ operators.

*Direct verification.* For $`t\ge t_0`$, differentiating the $`n`$-fold integral with respect to the upper limit $`t`$ yields $`n`$ equal contributions; in each one the evaluated argument $`t`$ is the latest time, so $`\mathcal T`$ places $`\hat H_S(t)`$ leftmost:

```math
\left.
\begin{aligned}
\frac{\partial}{\partial t}&\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_n\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)]\\
&=n\,\hat H_S(t)\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_{n-1}\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_{n-1})].
\end{aligned}
\right.
\tag{2.14}
```

Hence

```math
\left.
\begin{aligned}
&\frac{\partial}{\partial t}\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)\\
&\quad=\sum_{n=1}^{\infty}\frac{(-i)^n}{n!}\,n\,\hat H_S(t)\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_{n-1}\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_{n-1})]\\
&\quad=-i\hat H_S(t)\,\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr).
\end{aligned}
\right.
\tag{2.15}
```

If $`[\hat H_S(t),\hat H_S(t')]=0`$ for all $`t,t'`$, then $`\mathcal T`$ can be dropped and (2.11) reduces to case (2); otherwise the second equality in (2.9) fails and $`\mathcal T`$ must be kept.

*Derivation by iteration.* Integrating (2.3) from $`t_0`$ to $`t`$ ($`t\ge t_0`$) and iterating gives

```math
\left.
\begin{aligned}
|\psi_S(t)\rangle
&=|\psi_S(t_0)\rangle-i\int_{t_0}^{t}d\tau_1\,\hat H_S(\tau_1)\,|\psi_S(\tau_1)\rangle\\
&=\Bigl[1+(-i)\int_{t_0}^{t}d\tau_1\,\hat H_S(\tau_1)
+(-i)^2\int_{t_0}^{t}d\tau_1\int_{t_0}^{\tau_1}d\tau_2\,\hat H_S(\tau_1)\hat H_S(\tau_2)+\cdots\Bigr]|\psi_S(t_0)\rangle,
\end{aligned}
\right.
\tag{2.16}
```

where the $`n`$-th term is integrated over $`t\ge\tau_1\ge\cdots\ge\tau_n\ge t_0`$, with operators at later times to the left. Since $`\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)]`$ is symmetric under permutations of $`\tau_1,\ldots,\tau_n`$, the cube $`[t_0,t]^n`$ splits into $`n!`$ regions according to the ordering of the $`\tau_i`$, each contributing equally, and on $`\tau_1>\cdots>\tau_n`$ the time-ordered product coincides with the ordered product. Thus

```math
\left.
\int_{t_0}^{t}d\tau_1\int_{t_0}^{\tau_1}d\tau_2\cdots\int_{t_0}^{\tau_{n-1}}d\tau_n\,
\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)
=\frac1{n!}\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_n\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)].
\right.
\tag{2.17}
```

Substituting (2.17) into (2.16) yields the Dyson series (2.12).

</div>

**Evolution Operator**

In all three cases the solution is linear in $`|\psi_S(t_0)\rangle`$:

```math
\left.
|\psi_S(t)\rangle=\hat U_S(t,t_0)\,|\psi_S(t_0)\rangle,
\right.
\tag{2.18}
```

where the time-evolution operator $`\hat U_S(t,t_0)`$ satisfies

```math
\left.
i\frac{\partial}{\partial t}\hat U_S(t,t_0)=\hat H_S(t)\,\hat U_S(t,t_0),
\qquad
\hat U_S(t_0,t_0)=1,
\right.
\tag{2.19}
```

and is given by the operator exponential in (2.4), (2.6), and (2.12) respectively.

Because $`\hat H_S(t)`$ is Hermitian ($`\hat H_S(t)^\dagger=\hat H_S(t)`$) and the solution of (2.19) is unique, $`\hat U_S`$ obeys the composition law, unitarity, and adjoint relation:

```math
\left.
\hat U_S(t_2,t_0)=\hat U_S(t_2,t_1)\,\hat U_S(t_1,t_0),
\right.
\tag{2.20}
```

```math
\left.
\hat U_S(t,t_0)^\dagger\hat U_S(t,t_0)=\hat U_S(t,t_0)\hat U_S(t,t_0)^\dagger=1,
\right.
\tag{2.21}
```

```math
\left.
\hat U_S(t,t_0)^\dagger=\hat U_S(t_0,t).
\right.
\tag{2.22}
```

For $`t<t_0`$ in case (3), (2.22) gives $`\hat U_S(t,t_0)=\hat U_S(t_0,t)^\dagger`$, where $`\hat U_S(t_0,t)`$ is given by (2.12).

<br><br>

<a id="heisenberg-picture"></a>
#### Heisenberg Picture

**The dynamics is carried entirely by the operators; states do not evolve in time.**

The Heisenberg picture is obtained from the Schrödinger picture by the unitary transformation

```math
\left.
\begin{aligned}
|\psi_H(t)\rangle &:= \hat U_S(t,0)^\dagger\,|\psi_S(t)\rangle=|\psi_S(0)\rangle,\\
\hat O_H(t) &:= \hat U_S(t,0)^\dagger\,\hat O_S(t)\,\hat U_S(t,0).
\end{aligned}
\right.
\tag{2.23}
```

Since the pictures coincide at $`t=0`$, we abbreviate $`\hat U_S(t,0)`$ as $`\hat U_S`$ below. By (2.21) and (2.23), the two pictures give the same expectation values:

```math
\left.
\langle\psi_H(t)|\hat O_H(t)|\psi_H(t)\rangle
=\langle\psi_S(t)|\hat U_S\bigl(\hat U_S^\dagger\hat O_S(t)\hat U_S\bigr)\hat U_S^\dagger|\psi_S(t)\rangle
=\langle\psi_S(t)|\hat O_S(t)|\psi_S(t)\rangle.
\right.
\tag{2.24}
```

**Equations of Motion**

Differentiating (2.23) and using (2.1), (2.19), $`\hat H_S(t)^\dagger=\hat H_S(t)`$, and (2.21) gives the time dependence of states and operators in the Heisenberg picture:

```math
\left.
\begin{aligned}
i\frac{\partial}{\partial t}|\psi_H(t)\rangle &= 0,\\[4pt]
\frac{d\hat O_H}{dt}
&=\Bigl(\frac{\partial\hat U_S}{\partial t}\Bigr)^\dagger\hat O_S\,\hat U_S
+\hat U_S^\dagger\,\frac{d\hat O_S}{dt}\,\hat U_S
+\hat U_S^\dagger\hat O_S\,\frac{\partial\hat U_S}{\partial t}\\
&=i\,\hat U_S^\dagger\bigl[\hat H_S(t),\hat O_S\bigr]\hat U_S
+\hat U_S^\dagger\,\frac{\partial\hat O_S}{\partial t}\,\hat U_S\\
&=i\bigl[\hat H_H(t),\hat O_H\bigr]+\Bigl(\frac{\partial\hat O_S}{\partial t}\Bigr)_H,
\end{aligned}
\right.
\tag{2.25}
```

where $`\hat H_H(t):=\hat U_S^\dagger\hat H_S(t)\,\hat U_S`$ and $`(\partial\hat O_S/\partial t)_H:=\hat U_S^\dagger(\partial\hat O_S/\partial t)\,\hat U_S`$.

In cases (1) and (2), $`\hat U_S(t,0)`$ commutes with $`\hat H_S(t)`$, so $`\hat H_H(t)=\hat H_S(t)`$. A third picture, the interaction picture, is introduced in [Section 4.1](#interaction-picture) for perturbation theory.



<br><br>

<a id="canonical-quantization"></a>
<a id="canonical-commutation-relations"></a>
### 2.2 Canonical Quantization

Consider a real field $`\phi:\mathbb R^4\to\mathbb R^n`$ with components $`\phi_\alpha`$ ($`\alpha=1,\ldots,n`$) and a regular Lagrangian density (no Dirac constraints), i.e. a smooth function

```math
\left.
\begin{aligned}
\mathcal L:\mathbb R^n\times(\mathbb R^n)^4&\to\mathbb R,\\
(x,y_\mu)&\mapsto\mathcal L(x,y_\mu),
\end{aligned}
\right.
\tag{2.26}
```

where the arguments $`x\in\mathbb R^n`$ and $`y_\mu\in\mathbb R^n`$ ($`\mu=0,\ldots,3`$) have components $`x_\alpha`$ and $`y_{\alpha\mu}`$, with $`\det\bigl(\partial^2\mathcal L/\partial y_{\alpha0}\partial y_{\beta0}\bigr)\neq0`$. Write $`\mathcal L|_\phi`$ and $`\frac{\partial\mathcal L}{\partial y_{\alpha\mu}}\big|_\phi`$ for $`\mathcal L`$ and its partial derivatives evaluated at $`\bigl(\phi(x),\partial_\mu\phi(x)\bigr)`$; they are functions of the spacetime point $`x=(t,\mathbf x)`$.

The Lagrangian is

```math
\left.
L(t):=\int d^3x\,\mathcal L|_\phi(t,\mathbf x).
\right.
\tag{2.27}
```

In the first viewpoint of [Section 1.4](#classical-dynamics), at each fixed time $`t`$ the field values form an infinite set of generalized coordinates:

```math
\left.
a\longleftrightarrow(\alpha,\mathbf x),
\qquad
q_a(t)\longleftrightarrow\phi_\alpha(t,\mathbf x).
\right.
\tag{2.28}
```

**Conjugate Momentum**

As in (1.88), the momentum density conjugate to $`\phi_\alpha(t,\mathbf x)`$ is

```math
\left.
\pi_\alpha(t,\mathbf x):=\frac{\delta L(t)}{\delta\dot\phi_\alpha(t,\mathbf x)}=\frac{\partial\mathcal L}{\partial y_{\alpha0}}\Big|_\phi(t,\mathbf x).
\right.
\tag{2.29}
```

**Poisson Brackets and Commutation Relations**

Extending the Poisson bracket (1.27) to functionals $`F,G`$ of the fields at equal time $`t`$,

```math
\left.
\{F,G\}_{\mathrm{PB}}:=\sum_{\alpha=1}^{n}\int d^3z\left(
\frac{\delta F}{\delta\phi_\alpha(t,\mathbf z)}\frac{\delta G}{\delta\pi_\alpha(t,\mathbf z)}
-\frac{\delta F}{\delta\pi_\alpha(t,\mathbf z)}\frac{\delta G}{\delta\phi_\alpha(t,\mathbf z)}
\right).
\right.
\tag{2.30}
```

Using $`\delta\phi_\alpha(t,\mathbf x)/\delta\phi_\beta(t,\mathbf z)=\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf z)`$ and similarly for $`\pi_\alpha`$, the classical fields obey the equal-time canonical Poisson brackets

```math
\left.
\begin{aligned}
\{\phi_\alpha(t,\mathbf x),\pi_\beta(t,\mathbf y)\}_{\mathrm{PB}}
&=\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf y),\\
\{\phi_\alpha(t,\mathbf x),\phi_\beta(t,\mathbf y)\}_{\mathrm{PB}}
&=\{\pi_\alpha(t,\mathbf x),\pi_\beta(t,\mathbf y)\}_{\mathrm{PB}}=0.
\end{aligned}
\right.
\tag{2.31}
```

Canonical quantization promotes $`\phi_\alpha,\pi_\alpha`$ to Hermitian operators and replaces the fundamental Poisson brackets according to

```math
\left.
\{\ ,\ \}_{\mathrm{PB}}\longrightarrow\frac{1}{i}[\ ,\ ].
\right.
\tag{2.32}
```

In the Schrödinger picture, the time-independent field operators satisfy

```math
\left.
\begin{aligned}
[\hat\phi_{S,\alpha}(\mathbf x),\hat\pi_{S,\beta}(\mathbf y)]
&=i\,\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf y),\\
[\hat\phi_{S,\alpha}(\mathbf x),\hat\phi_{S,\beta}(\mathbf y)]
&=[\hat\pi_{S,\alpha}(\mathbf x),\hat\pi_{S,\beta}(\mathbf y)]=0.
\end{aligned}
\right.
\tag{2.33}
```

By the unitary transformation (2.23) and unitarity (2.21) of $`\hat U_S(t,0)`$, the Heisenberg-picture operators $`\hat\phi_{H,\alpha}(t,\mathbf x)`$ and $`\hat\pi_{H,\beta}(t,\mathbf y)`$ obey the same equal-time commutation relations:

```math
\left.
\begin{aligned}
[\hat\phi_{H,\alpha}(t,\mathbf x),\hat\pi_{H,\beta}(t,\mathbf y)]
&=i\,\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf y),\\
[\hat\phi_{H,\alpha}(t,\mathbf x),\hat\phi_{H,\beta}(t,\mathbf y)]
&=[\hat\pi_{H,\alpha}(t,\mathbf x),\hat\pi_{H,\beta}(t,\mathbf y)]=0,
\end{aligned}
\right.
\tag{2.34}
```

where $`\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf y)`$ generalizes the Kronecker delta $`\delta_{ab}`$ to the continuous labels $`(\alpha,\mathbf x)`$.

<br><br>

<a id="free-real-scalar-field-quantization"></a>
#### Quantization of the Free Real Scalar Field

Consider a free real scalar field ($`n=1`$) of mass $`m`$, with Lagrangian and Hamiltonian (1.129)–(1.133) for $`V(\phi)=\tfrac12m^2\phi^2`$. We work in the Heisenberg picture and omit the subscript $`H`$ below; since the field is real, $`\hat\phi^\dagger=\hat\phi`$ and $`\hat\pi^\dagger=\hat\pi`$. (In perturbation theory, the free Heisenberg field coincides with the interaction-picture field $`\hat\phi_I`$ of [Section 4.1](#interaction-picture).)

**Heisenberg Equations of Motion**

The Hamiltonian is

```math
\left.
\hat H=\int d^3y\left(\frac12\hat\pi(t,\mathbf y)^2+\frac12|\boldsymbol\nabla\hat\phi(t,\mathbf y)|^2+\frac12m^2\hat\phi(t,\mathbf y)^2\right).
\right.
\tag{2.35}
```

Since $`\hat\phi`$ and $`\hat\pi`$ have no explicit time dependence, the Heisenberg equation (2.25) and the equal-time commutators (2.34) give

```math
\left.
\begin{aligned}
\dot{\hat\phi}(t,\mathbf x)
&=i[\hat H,\hat\phi(t,\mathbf x)]
=\frac{i}{2}\int d^3y\,\bigl(-2i\,\hat\pi(t,\mathbf y)\,\delta^{(3)}(\mathbf y-\mathbf x)\bigr)
=\hat\pi(t,\mathbf x),\\[4pt]
\dot{\hat\pi}(t,\mathbf x)
&=i[\hat H,\hat\pi(t,\mathbf x)]
=\frac{i}{2}\int d^3y\,\Bigl(2i\,\boldsymbol\nabla_{\mathbf y}\hat\phi(t,\mathbf y)\cdot\boldsymbol\nabla_{\mathbf y}\delta^{(3)}(\mathbf y-\mathbf x)
+2i\,m^2\hat\phi(t,\mathbf y)\,\delta^{(3)}(\mathbf y-\mathbf x)\Bigr)\\
&=\bigl(\nabla^2-m^2\bigr)\hat\phi(t,\mathbf x),
\end{aligned}
\right.
\tag{2.36}
```

where the spatial derivative term is integrated by parts with vanishing boundary terms. Combining the two lines recovers the operator Klein–Gordon equation

```math
\left.
(\Box+m^2)\hat\phi(x)=0.
\right.
\tag{2.37}
```

**Mode Expansion and Commutation Relations**

For a positive-energy on-shell four-momentum $`p`$ as in (1.144), define the Lorentz-invariant phase-space measure $`d\Pi_{\mathbf p}`$:

```math
\left.
E_{\mathbf p}:=\sqrt{\mathbf p^2+m^2},\qquad p^0=E_{\mathbf p},\qquad d\Pi_{\mathbf p}:=\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}.
\right.
\tag{2.38}
```

Its Lorentz invariance follows from

```math
\left.
\int d\Pi_{\mathbf p}=\int\frac{d^4p}{(2\pi)^4}\,(2\pi)\,\delta(p^2-m^2)\,\theta(p^0),
\right.
\tag{2.39}
```

since $`d^4p`$, $`p^2-m^2`$, and the sign of $`p^0`$ on the mass shell $`p^2=m^2`$ are invariant under $`SO(1,3)^+`$.

Promoting the amplitudes of the classical expansion (1.145) to operators, $`a(\mathbf p)\to\sqrt{2E_{\mathbf p}}\,\hat a_{\mathbf p}`$, gives

```math
\left.
\begin{aligned}
\hat\phi(x)&=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2E_{\mathbf p}}}\left(\hat a_{\mathbf p}e^{-ip\cdot x}+\hat a_{\mathbf p}^\dagger e^{+ip\cdot x}\right),\\
\hat\pi(x)&=\dot{\hat\phi}(x)=-i\int\frac{d^3p}{(2\pi)^3}\sqrt{\frac{E_{\mathbf p}}{2}}\left(\hat a_{\mathbf p}e^{-ip\cdot x}-\hat a_{\mathbf p}^\dagger e^{+ip\cdot x}\right).
\end{aligned}
\right.
\tag{2.40}
```

Forming the combination $`E_{\mathbf p}\hat\phi(x)+i\hat\pi(x)`$, multiplying by $`e^{+ip\cdot x}`$, and integrating over $`\mathbf x`$ eliminates the $`e^{+iq\cdot x}`$ term (since $`E_{-\mathbf p}=E_{\mathbf p}`$), yielding the inversion formulas

```math
\left.
\begin{aligned}
\hat a_{\mathbf p}
&=\frac{1}{\sqrt{2E_{\mathbf p}}}\int d^3x\,e^{+ip\cdot x}\bigl(E_{\mathbf p}\hat\phi(x)+i\hat\pi(x)\bigr)
=\frac{i}{\sqrt{2E_{\mathbf p}}}\int d^3x\,e^{+ip\cdot x}\overleftrightarrow{\partial_0}\hat\phi(x),\\
\hat a_{\mathbf p}^\dagger
&=\frac{1}{\sqrt{2E_{\mathbf p}}}\int d^3x\,e^{-ip\cdot x}\bigl(E_{\mathbf p}\hat\phi(x)-i\hat\pi(x)\bigr),
\end{aligned}
\right.
\tag{2.41}
```

where $`f\overleftrightarrow{\partial_0}g:=f(\partial_0g)-(\partial_0f)g`$.

Substituting (2.41) into $`[\hat a_{\mathbf p},\hat a_{\mathbf q}^\dagger]`$ at equal time $`x^0=y^0=t`$ and using (2.34),

```math
\left.
\begin{aligned}
[\hat a_{\mathbf p},\hat a_{\mathbf q}^\dagger]
&=\frac{1}{2\sqrt{E_{\mathbf p}E_{\mathbf q}}}\int d^3x\,d^3y\,e^{i(p\cdot x-q\cdot y)}
\bigl[E_{\mathbf p}\hat\phi(t,\mathbf x)+i\hat\pi(t,\mathbf x),\ E_{\mathbf q}\hat\phi(t,\mathbf y)-i\hat\pi(t,\mathbf y)\bigr]\\
&=\frac{E_{\mathbf p}+E_{\mathbf q}}{2\sqrt{E_{\mathbf p}E_{\mathbf q}}}\int d^3x\,d^3y\,e^{i(p\cdot x-q\cdot y)}\,\delta^{(3)}(\mathbf x-\mathbf y)\\
&=\frac{E_{\mathbf p}+E_{\mathbf q}}{2\sqrt{E_{\mathbf p}E_{\mathbf q}}}\,e^{i(E_{\mathbf p}-E_{\mathbf q})t}(2\pi)^3\delta^{(3)}(\mathbf p-\mathbf q)
=(2\pi)^3\delta^{(3)}(\mathbf p-\mathbf q).
\end{aligned}
\right.
\tag{2.42}
```

Similarly,

```math
\left.
\begin{aligned}
[\hat a_{\mathbf p},\hat a_{\mathbf q}]
&=\frac{E_{\mathbf q}-E_{\mathbf p}}{2\sqrt{E_{\mathbf p}E_{\mathbf q}}}\int d^3x\,d^3y\,e^{i(p\cdot x+q\cdot y)}\,\delta^{(3)}(\mathbf x-\mathbf y)\\
&=\frac{E_{\mathbf q}-E_{\mathbf p}}{2\sqrt{E_{\mathbf p}E_{\mathbf q}}}\,e^{i(E_{\mathbf p}+E_{\mathbf q})t}(2\pi)^3\delta^{(3)}(\mathbf p+\mathbf q)=0,
\end{aligned}
\right.
\tag{2.43}
```

and $`[\hat a_{\mathbf p}^\dagger,\hat a_{\mathbf q}^\dagger]=0`$ by Hermitian conjugation. Thus the equal-time field commutators (2.34) are equivalent to the mode commutation relations

```math
\left.
[\hat a_{\mathbf p},\hat a_{\mathbf q}^\dagger]=(2\pi)^3\delta^{(3)}(\mathbf p-\mathbf q),
\qquad
[\hat a_{\mathbf p},\hat a_{\mathbf q}]=[\hat a_{\mathbf p}^\dagger,\hat a_{\mathbf q}^\dagger]=0.
\right.
\tag{2.44}
```

(Conversely, substituting (2.44) into (2.40) recovers (2.34): the integrands in $`[\hat\phi,\hat\phi]`$ and $`[\hat\pi,\hat\pi]`$ are odd under $`\mathbf p\to-\mathbf p`$, while $`[\hat\phi(t,\mathbf x),\hat\pi(t,\mathbf y)]=i\int\frac{d^3p}{(2\pi)^3}e^{i\mathbf p\cdot(\mathbf x-\mathbf y)}=i\delta^{(3)}(\mathbf x-\mathbf y)`$.)

**Hamiltonian, Momentum, and Number Operator**

Substituting (2.40) into the Hamiltonian (2.35) and integrating over $`\mathbf x`$ gives $`\delta^{(3)}(\mathbf p\pm\mathbf q)`$. For the $`\hat a_{\mathbf p}\hat a_{-\mathbf p}`$ and $`\hat a_{\mathbf p}^\dagger\hat a_{-\mathbf p}^\dagger`$ terms, the coefficients are proportional to $`-E_{\mathbf p}^2+\mathbf p^2+m^2=0`$, so they cancel identically. For the $`\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}`$ and $`\hat a_{\mathbf p}\hat a_{\mathbf p}^\dagger`$ terms, the time phases cancel and $`\tfrac12(E_{\mathbf p}^2+\mathbf p^2+m^2)=E_{\mathbf p}^2`$, giving

```math
\left.
\begin{aligned}
\hat H
&=\int\frac{d^3p}{(2\pi)^3}\,\frac{E_{\mathbf p}}{2}\bigl(\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}+\hat a_{\mathbf p}\hat a_{\mathbf p}^\dagger\bigr)\\
&=\int\frac{d^3p}{(2\pi)^3}\,E_{\mathbf p}\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}
+(2\pi)^3\delta^{(3)}(\mathbf 0)\int\frac{d^3p}{(2\pi)^3}\,\frac12E_{\mathbf p}.
\end{aligned}
\right.
\tag{2.45}
```

The second term is the divergent vacuum (zero-point) energy.

From (1.138)–(1.139), the spatial momentum operator is $`\hat P^i=-\hat P_i=-\int d^3x\,\hat\pi\,\partial_i\hat\phi`$, i.e. $`\hat{\mathbf P}=-\int d^3x\,\hat\pi\,\boldsymbol\nabla\hat\phi`$. Substituting (2.40), the $`\hat a_{\mathbf p}\hat a_{-\mathbf p}`$ and $`\hat a_{\mathbf p}^\dagger\hat a_{-\mathbf p}^\dagger`$ integrands are odd under $`\mathbf p\to-\mathbf p`$ and vanish, leaving

```math
\left.
\hat{\mathbf P}=\int\frac{d^3p}{(2\pi)^3}\,\frac{\mathbf p}{2}\bigl(\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}+\hat a_{\mathbf p}\hat a_{\mathbf p}^\dagger\bigr).
\right.
\tag{2.46}
```

Normal ordering, denoted by colons, places all creation operators $`\hat a^\dagger`$ to the left of all annihilation operators $`\hat a`$. Subtracting the vacuum energy, the normal-ordered Hamiltonian, spatial momentum, four-momentum, and number operator are

```math
\left.
\begin{aligned}
:\hat H:&=\int\frac{d^3p}{(2\pi)^3}\,E_{\mathbf p}\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p},
\qquad
:\hat{\mathbf P}:=\int\frac{d^3p}{(2\pi)^3}\,\mathbf p\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p},\\
:\hat P^\mu:&=\int\frac{d^3p}{(2\pi)^3}\,p^\mu\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p},
\qquad
\hat N:=\int\frac{d^3p}{(2\pi)^3}\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}.
\end{aligned}
\right.
\tag{2.47}
```

By (2.44), they obey

```math
\left.
\begin{aligned}
[:\hat P^\mu:,\hat a_{\mathbf q}^\dagger]&=q^\mu\,\hat a_{\mathbf q}^\dagger,
&\qquad
[:\hat P^\mu:,\hat a_{\mathbf q}]&=-q^\mu\,\hat a_{\mathbf q},\\
[\hat N,\hat a_{\mathbf q}^\dagger]&=+\hat a_{\mathbf q}^\dagger,
&\qquad
[\hat N,\hat a_{\mathbf q}]&=-\hat a_{\mathbf q}.
\end{aligned}
\right.
\tag{2.48}
```

**Fock Space**

The vacuum state $`|0\rangle`$ is defined by $`\hat a_{\mathbf p}|0\rangle=0`$ for all $`\mathbf p`$, with normalization $`\langle 0|0\rangle=1`$, so $`:\hat P^\mu:|0\rangle=0`$ and $`\hat N|0\rangle=0`$. Acting with creation operators, with a factor $`\sqrt{2E_{\mathbf p}}`$ for each particle, defines the covariantly normalized one-particle and $`n`$-particle states:

```math
\left.
\begin{aligned}
\hat a_{\mathbf p}|0\rangle&=0,\qquad \langle 0|0\rangle=1,\\
|\mathbf p\rangle&:=\sqrt{2E_{\mathbf p}}\,\hat a_{\mathbf p}^\dagger|0\rangle,\qquad
|\mathbf p_1,\ldots,\mathbf p_n\rangle:=\Bigl(\prod_{r=1}^{n}\sqrt{2E_{\mathbf p_r}}\,\hat a_{\mathbf p_r}^\dagger\Bigr)|0\rangle.
\end{aligned}
\right.
\tag{2.49}
```

Because $`[\hat a_{\mathbf p}^\dagger,\hat a_{\mathbf q}^\dagger]=0`$, the $`n`$-particle states are totally symmetric under permutations of $`\mathbf p_1,\ldots,\mathbf p_n`$ (Bose–Einstein statistics). By (2.44) and (2.48),

```math
\left.
\begin{aligned}
\langle\mathbf p|\mathbf q\rangle
&=\sqrt{2E_{\mathbf p}\,2E_{\mathbf q}}\,\langle 0|[\hat a_{\mathbf p},\hat a_{\mathbf q}^\dagger]|0\rangle
=2E_{\mathbf p}(2\pi)^3\delta^{(3)}(\mathbf p-\mathbf q),\\
:\hat P^\mu:|\mathbf p_1,\ldots,\mathbf p_n\rangle
&=\Bigl(\sum_{r=1}^{n}p_r^\mu\Bigr)|\mathbf p_1,\ldots,\mathbf p_n\rangle,
\qquad
\hat N|\mathbf p_1,\ldots,\mathbf p_n\rangle=n\,|\mathbf p_1,\ldots,\mathbf p_n\rangle.
\end{aligned}
\right.
\tag{2.50}
```

The completeness relation on the Fock space is

```math
\left.
1=|0\rangle\langle 0|
+\sum_{n=1}^{\infty}\frac{1}{n!}\int d\Pi_{\mathbf p_1}\cdots d\Pi_{\mathbf p_n}\,
|\mathbf p_1,\ldots,\mathbf p_n\rangle\langle\mathbf p_1,\ldots,\mathbf p_n|.
\right.
\tag{2.51}
```

**Microcausality**

For arbitrary spacetime points $`x,y`$, substituting (2.40) and (2.44) gives the c-number commutator

```math
\left.
\begin{aligned}
[\hat\phi(x),\hat\phi(y)]
&=\int d\Pi_{\mathbf p}\left(e^{-ip\cdot(x-y)}-e^{+ip\cdot(x-y)}\right)\\
&=D(x-y)-D(y-x),
\end{aligned}
\right.
\tag{2.52}
```

where $`D(x-y):=\langle 0|\hat\phi(x)\hat\phi(y)|0\rangle=\int d\Pi_{\mathbf p}\,e^{-ip\cdot(x-y)}`$. By the Lorentz invariance (2.39) of $`d\Pi_{\mathbf p}`$, $`D\bigl(\Lambda(x-y)\bigr)=D(x-y)`$ for every $`\Lambda\in SO(1,3)^+`$.

If $`x-y`$ is spacelike, $`(x-y)^2<0`$, there exists a proper orthochronous Lorentz transformation $`\Lambda\in SO(1,3)^+`$ mapping $`x-y\mapsto-(x-y)`$ (boost to a frame with $`x^0-y^0=0`$, then rotate by $`\pi`$ in a spatial plane containing $`\mathbf x-\mathbf y`$). Hence $`D(x-y)=D(y-x)`$, and

```math
\left.
[\hat\phi(x),\hat\phi(y)]=0\qquad\text{for }(x-y)^2<0.
\right.
\tag{2.53}
```

<br><br>

<a id="quantization-with-dirac-brackets"></a>
### 2.3 Quantization with Dirac Brackets

<a id="complex-scalar-field-quantization"></a>
#### Quantization of the Complex Scalar Field

<br><br>

<a id="dirac-field-quantization"></a>
#### Quantization of the Dirac Field

**Free Dirac Field**

Using the spinors and their normalization in [Section 1.7](#dirac-field), the operators $`\hat b_{\mathbf p}^s`$ and $`\hat c_{\mathbf p}^s`$ annihilate particles and antiparticles, respectively:

```math
\left.
\hat\psi_I(x)=\sum_{s=1}^{2}\int d\Pi_{\mathbf p}\left(\hat b_{\mathbf p}^s u^s(p)e^{-ip\cdot x}+\hat c_{\mathbf p}^{s\dagger}v^s(p)e^{+ip\cdot x}\right).
\right.
\tag{2.54}
```

Fermionic quantization uses anticommutators; $`\alpha,\beta`$ below are Dirac component indices. All mode anticommutators not displayed vanish, and both annihilation operators annihilate $`|0\rangle`$.

```math
\left.
\{\hat b_{\mathbf p}^r,\hat b_{\mathbf q}^{s\dagger}\}=\{\hat c_{\mathbf p}^r,\hat c_{\mathbf q}^{s\dagger}\}=2E_{\mathbf p}(2\pi)^3\delta^{rs}\delta^{(3)}(\mathbf p-\mathbf q).
\right.
\tag{2.55}
```

The equal-time field anticommutators are

```math
\left.
\begin{aligned}
\{\hat\psi_{I,\alpha}(t,\mathbf x),\hat\psi_{I,\beta}^\dagger(t,\mathbf y)\}&=\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf y),\\
\{\hat\psi_{I,\alpha}(t,\mathbf x),\hat\psi_{I,\beta}(t,\mathbf y)\}&=0.
\end{aligned}
\right.
\tag{2.56}
```

Fermionic normal ordering includes a minus sign for every interchange of fermionic operators. The normal-ordered energy, momentum, and net fermion number are

```math
\left.
\begin{aligned}
:\hat H_0:&=\sum_s\int d\Pi_{\mathbf p}\,E_{\mathbf p}\left(\hat b_{\mathbf p}^{s\dagger}\hat b_{\mathbf p}^s+\hat c_{\mathbf p}^{s\dagger}\hat c_{\mathbf p}^s\right),\\
:\hat{\mathbf P}:&=\sum_s\int d\Pi_{\mathbf p}\,\mathbf p\left(\hat b_{\mathbf p}^{s\dagger}\hat b_{\mathbf p}^s+\hat c_{\mathbf p}^{s\dagger}\hat c_{\mathbf p}^s\right).
\end{aligned}
\right.
\tag{2.57}
```

The net fermion number is

```math
\left.
\hat Q:=\int d^3x:\hat\psi_I^\dagger\hat\psi_I:
=\sum_s\int d\Pi_{\mathbf p}\left(\hat b_{\mathbf p}^{s\dagger}\hat b_{\mathbf p}^s-\hat c_{\mathbf p}^{s\dagger}\hat c_{\mathbf p}^s\right).
\right.
\tag{2.58}
```

<br><br>

<a id="proca-field-quantization"></a>
#### Quantization of the Proca Field

<br><br>

<a id="gupta-bleuler-quantization"></a>
### 2.4 Gupta–Bleuler Quantization

<br><br>

<a id="symmetry"></a>
### 2.5 Symmetry

<a id="ward-identity"></a>
#### Ward Identity

<br><br>

<a id="qft-ch3"></a>
## 3. Path Integrals

<a id="path-integrals-in-quantum-mechanics"></a>
### 3.1 Path Integrals in Quantum Mechanics

**Principle**

Consider a system with $`n`$ degrees of freedom.

- **Configuration space**: $`\mathrm{Conf}=\mathbb R^n`$.
- **Dynamical structure**: the Lagrangian

```math
\left.
\begin{aligned}
L:\mathbb R^n\times\mathbb R^n&\to\mathbb R,\\
(x,y)&\mapsto\sum_{a=1}^n\frac12m_ay_a^2-V(x),
\end{aligned}
\right.
\tag{3.1}
```

in which $`m_a>0`$ and $`V:\mathbb R^n\to\mathbb R`$ is smooth.

- **Paths**: for $`t_i<t_f`$,

```math
\left.
\begin{aligned}
C:[t_i,t_f]&\to\mathrm{Conf},\\
t&\mapsto C(t).
\end{aligned}
\right.
\tag{3.2}
```

- **Action**: the functional on paths

```math
\left.
\begin{aligned}
S:\{\text{paths}\}&\to\mathbb R,\\
C&\mapsto S[C]:=\int_{t_i}^{t_f}dt\,L\bigl(C(t),\dot C(t)\bigr).
\end{aligned}
\right.
\tag{3.3}
```

**Quantization**

- **Initial configuration**:

```math
\left.
\begin{aligned}
Q_i:\{t_i\}&\to\mathrm{Conf},\\
t_i&\mapsto q_i.
\end{aligned}
\right.
\tag{3.4}
```

- **Final configuration**:

```math
\left.
\begin{aligned}
Q_f:\{t_f\}&\to\mathrm{Conf},\\
t_f&\mapsto q_f.
\end{aligned}
\right.
\tag{3.5}
```

- **Transition kernel**: the integral over the paths with these endpoints,

```math
\left.
K(Q_f,Q_i):=\int_{C(t_i)=Q_i(t_i)}^{C(t_f)=Q_f(t_f)}\mathcal DC\,e^{iS[C]},
\right.
\tag{3.6}
```

also written $`\int_{Q_i}^{Q_f}\mathcal DC\,e^{iS[C]}`$.

**Exact Definition of the Transition Kernel**

Divide $`[t_i,t_f]`$ into $`N+1`$ steps.

- **Measure**:

```math
\left.
\Delta t:=\frac{t_f-t_i}{N+1},\qquad t_k:=t_i+k\,\Delta t\quad(k=0,\ldots,N+1).
\right.
\tag{3.7}
```

The time-sliced measure is

```math
\left.
\mathcal DC:=\lim_{N\to\infty}\mathcal N_N\prod_{k=1}^Nd^nC(t_k),\qquad
\mathcal N_N:=\prod_{a=1}^n\Bigl(\frac{m_a}{2\pi i\,\Delta t}\Bigr)^{\frac{N+1}{2}},
\right.
\tag{3.8}
```

so that $`t_0=t_i`$ and $`t_{N+1}=t_f`$, with $`d^nC(t_k):=\prod_{a=1}^ndC_a(t_k)`$.

- **Action**:

```math
\left.
S[C]=\lim_{N\to\infty}\Delta t\sum_{k=0}^NL\Bigl(C(t_k),\frac{C(t_{k+1})-C(t_k)}{\Delta t}\Bigr).
\right.
\tag{3.9}
```

Thus (3.6) means

```math
\left.
K(Q_f,Q_i)=\lim_{N\to\infty}\mathcal N_N\int\prod_{k=1}^Nd^nC(t_k)\,
\exp\biggl[i\,\Delta t\sum_{k=0}^NL\Bigl(C(t_k),\frac{C(t_{k+1})-C(t_k)}{\Delta t}\Bigr)\biggr],
\right.
\tag{3.10}
```

with $`C(t_0):=q_i`$, $`C(t_{N+1}):=q_f`$, and each $`C(t_k)`$, $`1\le k\le N`$, integrated over $`\mathrm{Conf}`$.

**Generating Functional and Functional Derivative**

For a source $`J:[t_i,t_f]\to\mathbb R^n`$, with $`J\cdot C:=\sum_{a=1}^nJ_aC_a`$,

```math
\left.
K^J(Q_f,Q_i):=\int_{Q_i}^{Q_f}\mathcal DC\,\exp\Bigl(i\int_{t_i}^{t_f}dt\,\bigl[L\bigl(C(t),\dot C(t)\bigr)+J(t)\cdot C(t)\bigr]\Bigr).
\right.
\tag{3.11}
```

$`K^J(Q_f,Q_i)`$ is the generating functional. In the sliced form (3.10) the source adds $`i\,\Delta t\sum_{k=0}^NJ(t_k)\cdot C(t_k)`$ to the exponent, so $`J`$ enters only through $`J(t_0),\ldots,J(t_N)`$. For $`t_i<t<t_f`$ define

```math
\left.
\frac{\delta}{\delta J_a(t)}:=\lim_{N\to\infty}\frac{1}{\Delta t}\frac{\partial}{\partial J_a(t_k)},\qquad t_k\to t.
\right.
\tag{3.12}
```

Writing $`L_j:=L\bigl(C(t_j),[C(t_{j+1})-C(t_j)]/\Delta t\bigr)`$,

```math
\left.
\begin{aligned}
\frac{\delta}{\delta J_a(t)}K^J(Q_f,Q_i)
&=\lim_{N\to\infty}\mathcal N_N\int\prod_{j=1}^Nd^nC(t_j)\,
\frac{1}{\Delta t}\frac{\partial}{\partial J_a(t_k)}\exp\biggl[i\,\Delta t\sum_{j=0}^N\bigl(L_j+J(t_j)\cdot C(t_j)\bigr)\biggr]\\
&=\lim_{N\to\infty}\mathcal N_N\int\prod_{j=1}^Nd^nC(t_j)\,
iC_a(t_k)\exp\biggl[i\,\Delta t\sum_{j=0}^N\bigl(L_j+J(t_j)\cdot C(t_j)\bigr)\biggr]\\
&=\int_{Q_i}^{Q_f}\mathcal DC\,iC_a(t)\exp\Bigl(i\int_{t_i}^{t_f}dt'\,\bigl[L\bigl(C(t'),\dot C(t')\bigr)+J(t')\cdot C(t')\bigr]\Bigr).
\end{aligned}
\right.
\tag{3.13}
```


**Example: Free Particle in One Dimension**

Take $`n=1`$, $`V=0`$ in (3.1):

```math
\left.
L(x,y)=\frac12my^2.
\right.
\tag{3.14}
```

The endpoints satisfy

```math
\left.
Q_i(t_i)=q_i,\qquad Q_f(t_f)=q_f.
\right.
\tag{3.15}
```

By (3.7)–(3.10), with $`C(t_0)=q_i`$, $`C(t_{N+1})=q_f`$ and $`\mathcal N_N=\bigl(\frac{m}{2\pi i\,\Delta t}\bigr)^{\frac{N+1}{2}}`$,

```math
\left.
\begin{aligned}
K(Q_f,Q_i)&=\int_{Q_i}^{Q_f}\mathcal DC\,e^{i\int_{t_i}^{t_f}dt\,\frac12m\dot C^2}\\
&=\lim_{N\to\infty}\mathcal N_N\int\prod_{k=1}^{N}dC(t_k)\,e^{\frac{i}{\Delta t}\sum_{k=0}^{N}\frac12m\left(C(t_{k+1})-C(t_k)\right)^2}\\
&=\lim_{N\to\infty}\mathcal N_N\int\prod_{k=1}^{N}dC(t_k)\,
e^{\frac{i}{\Delta t}\left[\frac12mq_i^2+\frac12mq_f^2+mC^2(t_1)+\cdots+mC^2(t_N)\right]}\,
e^{\frac{i}{\Delta t}(-m)\left[q_iC(t_1)+C(t_1)C(t_2)+\cdots+C(t_N)q_f\right]}.
\end{aligned}
\right.
\tag{3.16}
```

Integrate $`C(t_1)`$, using $`\int_{-\infty}^{\infty}dx\,e^{iax^2}=\sqrt{\pi i/a}`$ for $`a>0`$ ($`a\to a+i\varepsilon`$, $`\varepsilon\to0^+`$):

```math
\left.
\begin{aligned}
\int dC(t_1)\,e^{\frac{i}{\Delta t}\left[mC^2(t_1)-mC(t_1)\left(q_i+C(t_2)\right)\right]}
&=\int dC(t_1)\,e^{\frac{im}{\Delta t}\left(C(t_1)-\frac{q_i+C(t_2)}{2}\right)^2}\,e^{-\frac{im}{4\Delta t}\left(q_i+C(t_2)\right)^2}\\
&=\sqrt{\frac{2\pi i\,\Delta t}{m}\cdot\frac12}\;e^{-\frac{im}{4\Delta t}\left(q_i+C(t_2)\right)^2}.
\end{aligned}
\right.
\tag{3.17}
```

After $`C(t_1),\ldots,C(t_{j-1})`$, $`1\le j\le N`$:

```math
\left.
K(Q_f,Q_i)=\lim_{N\to\infty}\mathcal N_N\Bigl(\frac{2\pi i\,\Delta t}{m}\Bigr)^{\frac{j-1}{2}}\frac{1}{\sqrt j}
\int\prod_{k=j}^{N}dC(t_k)\,
e^{\frac{im}{2\Delta t}\left[\frac{\left(C(t_j)-q_i\right)^2}{j}+C^2(t_j)+2C^2(t_{j+1})+\cdots+2C^2(t_N)+q_f^2\right]}\,
e^{\frac{im}{2\Delta t}(-2)\left[C(t_j)C(t_{j+1})+\cdots+C(t_N)q_f\right]}.
\right.
\tag{3.18}
```

Integrate $`C(t_j)`$:

```math
\left.
\frac{\left(C(t_j)-q_i\right)^2}{j}+C^2(t_j)-2C(t_j)C(t_{j+1})
=\frac{j+1}{j}\Bigl(C(t_j)-\frac{q_i+jC(t_{j+1})}{j+1}\Bigr)^2+\frac{\left(C(t_{j+1})-q_i\right)^2}{j+1}-C^2(t_{j+1}).
\right.
\tag{3.19}
```

The resulting Gaussian integral is

```math
\left.
\int dC(t_j)\,e^{\frac{im}{2\Delta t}\frac{j+1}{j}\left(C(t_j)-\frac{q_i+jC(t_{j+1})}{j+1}\right)^2}
=\sqrt{\frac{2\pi i\,\Delta t}{m}\cdot\frac{j}{j+1}},
\right.
\tag{3.20}
```

which gives (3.18) with $`j+1`$; for $`j=N`$, $`C(t_{N+1})=q_f`$ and the bracket becomes $`\frac{(q_f-q_i)^2}{N+1}`$. Hence, with $`(N+1)\Delta t=t_f-t_i`$,

```math
\left.
\begin{aligned}
K(Q_f,Q_i)&=\lim_{N\to\infty}\Bigl(\frac{m}{2\pi i\,\Delta t}\Bigr)^{\frac{N+1}{2}}\Bigl(\frac{2\pi i\,\Delta t}{m}\Bigr)^{\frac N2}\frac{1}{\sqrt{N+1}}\,
e^{\frac{im\left(q_f-q_i\right)^2}{2(N+1)\Delta t}}\\
&=\sqrt{\frac{m}{2\pi i\,(t_f-t_i)}}\;e^{\frac{im\left(q_f-q_i\right)^2}{2(t_f-t_i)}}.
\end{aligned}
\right.
\tag{3.21}
```

This example shows why the prefactor $`\mathcal N_N`$ is included in the definition (3.8) of the path integral. The result (3.21) is finite, while by its definition $`\mathcal N_N`$ diverges as $`N\to\infty`$; without the prefactor, the remaining factor $`\bigl(\frac{2\pi i\,\Delta t}{m}\bigr)^{\frac N2}\frac{1}{\sqrt{N+1}}`$ in (3.21) tends to zero, and so would $`K(Q_f,Q_i)`$.

**Relation to Operator Quantization**

For (3.1), take

```math
\left.
\begin{gathered}
\hat H_S:=\sum_{a=1}^n\frac{\hat p_{S,a}^2}{2m_a}+V(\hat q_S),\qquad[\hat q_{S,a},\hat p_{S,b}]=i\delta_{ab},\\
\hat q_{S,a}|q\rangle_S=q_a|q\rangle_S,\qquad\hat p_{S,a}|p\rangle_S=p_a|p\rangle_S,\qquad{}_S\langle q|p\rangle_S=e^{i\sum_ap_aq_a},\\
\int d^nq\,|q\rangle_S\,{}_S\langle q|=\int\frac{d^np}{(2\pi)^n}\,|p\rangle_S\,{}_S\langle p|=1,
\end{gathered}
\right.
\tag{3.22}
```

and $`q_i=Q_i(t_i)`$, $`q_f=Q_f(t_f)`$. Since $`\hat H_S`$ does not depend on $`t`$, (2.4) and (2.20) give $`\hat U_S(t_f,t_k)=\bigl(e^{-i\hat H_S\Delta t}\bigr)^{N+1-k}`$ for the $`t_k`$ of (3.7). With $`\hat Y:=e^{-i\Delta t\sum_a\hat p_{S,a}^2/(2m_a)}\,e^{-i\Delta t\,V(\hat q_S)}`$,

```math
\left.
\begin{aligned}
\hat U_S(t_f,t_i)-\hat Y^{N+1}&=\sum_{k=0}^{N}\hat U_S(t_f,t_{k+1})\bigl(e^{-i\hat H_S\Delta t}-\hat Y\bigr)\hat Y^{k},\\
e^{-i\hat H_S\Delta t}-\hat Y&=\frac{\Delta t^2}{2}\Bigl[\sum_{a=1}^n\frac{\hat p_{S,a}^2}{2m_a},\,V(\hat q_S)\Bigr]+O(\Delta t^3).
\end{aligned}
\right.
\tag{3.23}
```

Since $`\hat U_S`$ (2.21) and $`\hat Y`$ are unitary, on a state each of the $`N+1=(t_f-t_i)/\Delta t`$ terms in (3.23) is $`O(\Delta t^2)`$, so $`\hat U_S(t_f,t_i)=\lim_{N\to\infty}\hat Y^{N+1}`$ (Trotter product formula). With $`\Delta t\to\Delta t(1-i\varepsilon)`$, $`\varepsilon\to0^+`$, and $`\int_{-\infty}^{\infty}dx\,e^{-iax^2}=\sqrt{\pi/(ia)}`$ for $`a>0`$, (3.22) gives

```math
\left.
\begin{aligned}
{}_S\langle q'|\hat Y|q\rangle_S
&=e^{-i\Delta t\,V(q)}\int\frac{d^np}{(2\pi)^n}\,{}_S\langle q'|p\rangle_S\,e^{-i\Delta t\sum_a\frac{p_a^2}{2m_a}}\,{}_S\langle p|q\rangle_S\\
&=e^{-i\Delta t\,V(q)}\prod_{a=1}^n\int\frac{dp_a}{2\pi}\,e^{-\frac{i\Delta t}{2m_a}\left(p_a-\frac{m_a(q'_a-q_a)}{\Delta t}\right)^2+\frac{im_a(q'_a-q_a)^2}{2\Delta t}}\\
&=\prod_{a=1}^n\Bigl(\frac{m_a}{2\pi i\,\Delta t}\Bigr)^{\frac12}\exp\Bigl[i\,\Delta t\,L\Bigl(q,\frac{q'-q}{\Delta t}\Bigr)\Bigr].
\end{aligned}
\right.
\tag{3.24}
```

Inserting the first completeness relation of (3.22) between the factors of $`\hat Y^{N+1}`$, with $`C(t_0):=q_i`$ and $`C(t_{N+1}):=q_f`$, the prefactors of (3.24) multiply to $`\mathcal N_N`$ of (3.8):

```math
\left.
\begin{aligned}
{}_S\langle q_f|\hat U_S(t_f,t_i)|q_i\rangle_S
&=\lim_{N\to\infty}{}_S\langle q_f|\hat Y^{N+1}|q_i\rangle_S\\
&=\lim_{N\to\infty}\int\prod_{k=1}^Nd^nC(t_k)\prod_{k=0}^N{}_S\langle C(t_{k+1})|\hat Y|C(t_k)\rangle_S\\
&=\lim_{N\to\infty}\mathcal N_N\int\prod_{k=1}^Nd^nC(t_k)\,\exp\biggl[i\,\Delta t\sum_{k=0}^NL\Bigl(C(t_k),\frac{C(t_{k+1})-C(t_k)}{\Delta t}\Bigr)\biggr].
\end{aligned}
\right.
\tag{3.25}
```

The right side is (3.10). Hence

```math
\left.
K(Q_f,Q_i)={}_S\langle q_f|\hat U_S(t_f,t_i)|q_i\rangle_S={}_H\langle q_f,t_f|q_i,t_i\rangle_H
\right.
\tag{3.26}
```

in the Schrödinger and Heisenberg pictures respectively, where $`|q,t\rangle_H:=\hat U_S(t,0)^\dagger|q\rangle_S`$ satisfies $`\hat q_H(t)|q,t\rangle_H=q\,|q,t\rangle_H`$ by (2.23); the second equality follows from (2.20) and (2.22).

<div style="margin-left: 2em;">

$`\circ`$ Example: Free Particle in One Dimension

Take $`n=1`$ and $`V=0`$ as in (3.14), so that $`\hat H_S=\hat p_S^2/(2m)`$, $`\hat U_S(t_f,t_i)=e^{-i\hat H_S(t_f-t_i)}`$, and by (3.22) $`{}_S\langle q|\hat p_S|\psi_S\rangle=-i\,\partial_q\,{}_S\langle q|\psi_S\rangle`$. By (2.5), with $`t_f-t_i\to(t_f-t_i)(1-i\varepsilon)`$, $`\varepsilon\to0^+`$,

```math
\left.
\begin{aligned}
\hat U_S(t_f,t_i)|q_i\rangle_S
&=\sum_{l=0}^{\infty}\frac{(-i)^l(t_f-t_i)^l}{l!}\Bigl(\frac{\hat p_S^2}{2m}\Bigr)^l|q_i\rangle_S\\
&=\sum_{l=0}^{\infty}\frac{(-i)^l(t_f-t_i)^l}{l!}\int dq\,\Bigl(-\frac{1}{2m}\partial_q^2\Bigr)^l\delta(q-q_i)\,|q\rangle_S\\
&=\sum_{l=0}^{\infty}\frac{(-i)^l(t_f-t_i)^l}{l!}\int dq\int\frac{dp}{2\pi}\Bigl(\frac{p^2}{2m}\Bigr)^le^{ip(q-q_i)}\,|q\rangle_S\\
&=\int dq\int\frac{dp}{2\pi}\,e^{ip(q-q_i)-i(t_f-t_i)\frac{p^2}{2m}}\,|q\rangle_S.
\end{aligned}
\right.
\tag{3.27}
```

As in (3.24),

```math
\left.
\begin{aligned}
{}_S\langle q_f|\hat U_S(t_f,t_i)|q_i\rangle_S
&=\int\frac{dp}{2\pi}\,e^{ip(q_f-q_i)-i(t_f-t_i)\frac{p^2}{2m}}\\
&=\int\frac{dp}{2\pi}\,e^{-\frac{i(t_f-t_i)}{2m}\left(p-\frac{m(q_f-q_i)}{t_f-t_i}\right)^2}\,e^{\frac{im(q_f-q_i)^2}{2(t_f-t_i)}}\\
&=\sqrt{\frac{m}{2\pi i\,(t_f-t_i)}}\;e^{\frac{im(q_f-q_i)^2}{2(t_f-t_i)}},
\end{aligned}
\right.
\tag{3.28}
```

which is (3.21).

</div>

<br><br>

<a id="path-integrals-in-field-theory"></a>
### 3.2 Path Integrals in Quantum Field Theory

Following the second viewpoint in [Section 1.4](#classical-dynamics), $`t`$ is replaced by $`x^\mu`$.

**Principle**

- **Configuration space**: $`\mathrm{Conf}=\mathbb R^n`$.
- **Dynamical structure**: the Lagrangian density

```math
\left.
\begin{aligned}
\mathcal L:\mathbb R^n\times(\mathbb R^n)^4&\to\mathbb R,\\
(x,y_\mu)&\mapsto\sum_{a=1}^n\frac12y_a^\mu y_{a\mu}-V(x),
\end{aligned}
\right.
\tag{3.29}
```

in which $`y_\mu\in\mathbb R^n`$, $`\mu=0,\ldots,3`$, has components $`y_{a\mu}`$, $`y_a^\mu:=\eta^{\mu\nu}y_{a\nu}`$, and $`V:\mathbb R^n\to\mathbb R`$ is smooth.

- **Paths**: for $`t_i<t_f`$,

```math
\left.
\begin{aligned}
\Psi:[t_i,t_f]\times\mathbb R^3&\to\mathrm{Conf},\\
x&\mapsto\Psi(x),
\end{aligned}
\right.
\tag{3.30}
```

with $`\Psi(t):=\Psi(t,\cdot\,)`$ the configuration at time $`t`$.

- **Action**: the functional on paths

```math
\left.
\begin{aligned}
S:\{\text{paths}\}&\to\mathbb R,\\
\Psi&\mapsto S[\Psi]:=\int_{\mathbb R^3}d^3x\int_{t_i}^{t_f}dt\,\mathcal L\bigl(\Psi(x),\partial_\mu\Psi(x)\bigr).
\end{aligned}
\right.
\tag{3.31}
```

In the path integral the field takes the place of the path: a path (3.30) is a classical field (1.80) restricted to $`[t_i,t_f]\times\mathbb R^3`$. Paths are therefore denoted by $`\Psi`$, and the integrals below are over field configurations.

Below, $`\int d^4x:=\int_{t_i}^{t_f}dt\int_{\mathbb R^3}d^3x`$.

**Quantization**

- **Initial configuration**:

```math
\left.
\begin{aligned}
\Phi_i:\{t_i\}\times\mathbb R^3&\to\mathrm{Conf},\\
(t_i,\mathbf x)&\mapsto\Phi_i(t_i,\mathbf x).
\end{aligned}
\right.
\tag{3.32}
```

- **Final configuration**:

```math
\left.
\begin{aligned}
\Phi_f:\{t_f\}\times\mathbb R^3&\to\mathrm{Conf},\\
(t_f,\mathbf x)&\mapsto\Phi_f(t_f,\mathbf x).
\end{aligned}
\right.
\tag{3.33}
```

- **Transition kernel**:

```math
\left.
K(\Phi_f,\Phi_i):=\int_{\Psi(t_i,\mathbf x)=\Phi_i(t_i,\mathbf x)}^{\Psi(t_f,\mathbf x)=\Phi_f(t_f,\mathbf x)}\mathcal D\Psi\,e^{iS[\Psi]},
\right.
\tag{3.34}
```

also written $`\int_{\Phi_i}^{\Phi_f}\mathcal D\Psi\,e^{iS[\Psi]}`$; the boundary conditions hold for every $`\mathbf x\in\mathbb R^3`$. In operator quantization, as in (3.26),

```math
\left.
K(\Phi_f,\Phi_i)={}_S\langle\Phi_f|\hat U_S(t_f,t_i)|\Phi_i\rangle_S.
\right.
\tag{3.35}
```

**Generating Functional and Functional Derivative**

For a source $`J:[t_i,t_f]\times\mathbb R^3\to\mathbb R^n`$, with $`J\cdot\Psi`$ as in (3.11),

```math
\left.
K^J(\Phi_f,\Phi_i):=\int_{\Phi_i}^{\Phi_f}\mathcal D\Psi\,\exp\Bigl(iS[\Psi]+i\int d^4x\,J(x)\cdot\Psi(x)\Bigr).
\right.
\tag{3.36}
```

$`K^J(\Phi_f,\Phi_i)`$ is the generating functional. As in (3.13), each $`\delta/\delta J_a(x)`$ with $`t_i<x^0<t_f`$ brings down $`i\Psi_a(x)`$:

```math
\left.
\frac{\delta^rK^J(\Phi_f,\Phi_i)}{\delta J_{a_1}(x_1)\cdots\delta J_{a_r}(x_r)}
=\int_{\Phi_i}^{\Phi_f}\mathcal D\Psi\,i\Psi_{a_1}(x_1)\cdots i\Psi_{a_r}(x_r)\,\exp\Bigl(iS[\Psi]+i\int d^4x\,J(x)\cdot\Psi(x)\Bigr).
\right.
\tag{3.37}
```

**Correlation Functions**

In operator quantization the vacuum expands in the basis $`|\Phi\rangle_S`$ of (3.35):

```math
\left.
|\mathrm{vac}\rangle_S=\int\mathcal D\Phi\,|\Phi\rangle_S\,{}_S\langle\Phi|\mathrm{vac}\rangle_S.
\right.
\tag{3.38}
```

Hence

```math
\left.
\begin{aligned}
K(\mathrm{vac}_f,\mathrm{vac}_i)&:={}_S\langle\mathrm{vac}_f|\hat U_S(t_f,t_i)|\mathrm{vac}_i\rangle_S\\
&=\int\mathcal D\Phi_f\,\mathcal D\Phi_i\,{}_S\langle\mathrm{vac}|\Phi_f\rangle_S\,K(\Phi_f,\Phi_i)\,{}_S\langle\Phi_i|\mathrm{vac}\rangle_S.
\end{aligned}
\right.
\tag{3.39}
```

With the same vacuum endpoints, the generating functional (3.36) becomes

```math
\left.
Z[J]:=K^J(\mathrm{vac}_f,\mathrm{vac}_i)
=\int\mathcal D\Phi_f\,\mathcal D\Phi_i\,{}_S\langle\mathrm{vac}|\Phi_f\rangle_S\,K^J(\Phi_f,\Phi_i)\,{}_S\langle\Phi_i|\mathrm{vac}\rangle_S,
\right.
\tag{3.40}
```

so that $`Z[0]=K(\mathrm{vac}_f,\mathrm{vac}_i)`$.

- **Correlation function**: for $`t_i<x_k^0<t_f`$,

```math
\left.
\begin{aligned}
G_{a_1\cdots a_r}(x_1,\ldots,x_r)&\equiv\langle\Psi_{a_1}(x_1)\cdots\Psi_{a_r}(x_r)\rangle_{\mathrm{vac}}\\
&:=\left.\Bigl(-i\frac{\delta}{\delta J_{a_1}(x_1)}\Bigr)\cdots\Bigl(-i\frac{\delta}{\delta J_{a_r}(x_r)}\Bigr)Z[J]\right|_{J=0}\\
&=\int\mathcal D\Phi_f\,\mathcal D\Phi_i\,{}_S\langle\mathrm{vac}|\Phi_f\rangle_S\biggl[\int_{\Phi_i}^{\Phi_f}\mathcal D\Psi\,\Psi_{a_1}(x_1)\cdots\Psi_{a_r}(x_r)\,e^{iS[\Psi]}\biggr]{}_S\langle\Phi_i|\mathrm{vac}\rangle_S,
\end{aligned}
\right.
\tag{3.41}
```

where the last line follows from (3.37) and (3.40).

**Connected Functions**

For a single real scalar field,

```math
\left.
G_n(x_1,\ldots,x_n):=\langle\Omega|\mathcal T[\hat\Psi_H(x_1)\cdots\hat\Psi_H(x_n)]|\Omega\rangle
=\left.\frac{1}{Z[0]}\frac{1}{i^n}\frac{\delta^n Z[J]}{\delta J(x_1)\cdots\delta J(x_n)}\right|_{J=0}.
\right.
\tag{3.42}
```

The connected functions are generated by $`W[J]`$, where

```math
\left.
W[J]:=-i\ln Z[J],\qquad
G_{n,\mathrm c}=\left.\frac{1}{i^{n-1}}\frac{\delta^nW}{\delta J(x_1)\cdots\delta J(x_n)}\right|_{J=0}.
\right.
\tag{3.43}
```

Here $`|\Omega\rangle`$ is the normalized interacting vacuum and $`J(x)`$ is a commuting external source. Functional integrals require a regulator; the expressions below define their perturbative use.

**Effective Action and Schwinger--Dyson Equation**

The Legendre transform generates one-particle-irreducible (1PI) vertices, where a 1PI graph stays connected after cutting any single internal line:

```math
\left.
\Psi_c(x):=\frac{\delta W}{\delta J(x)},\qquad
\Gamma[\Psi_c]:=W[J]-\int d^4x\,J\Psi_c.
\right.
\tag{3.44}
```

Differentiating the Legendre transform gives

```math
\left.
\frac{\delta\Gamma}{\delta\Psi_c(x)}=-J(x).
\right.
\tag{3.45}
```

Assume $`\Psi_c|_{J=0}=0`$. Then the tadpoles, i.e. the subgraphs without external points attached to the rest by a single line, sum to zero, and graphs containing them can be dropped.

- **Vertex function**:

```math
\left.
\begin{aligned}
\Gamma^{(n)}(x_1,\ldots,x_n)&:=\left.\frac{\delta^n\Gamma}{\delta\Psi_c(x_1)\cdots\delta\Psi_c(x_n)}\right|_{\Psi_c=0},\\
(2\pi)^4\delta^{(4)}(p_1+\cdots+p_n)\,\widetilde\Gamma^{(n)}(p_1,\ldots,p_n)&:=\int d^4x_1\cdots d^4x_n\,e^{i(p_1\cdot x_1+\cdots+p_n\cdot x_n)}\,\Gamma^{(n)}(x_1,\ldots,x_n),
\end{aligned}
\right.
\tag{3.46}
```

with $`\widetilde G_{n,\mathrm c}`$ defined in the same way, $`\widetilde\Gamma^{(2)}(p):=\widetilde\Gamma^{(2)}(p,-p)`$ and $`\widetilde G_{2,\mathrm c}(p):=\widetilde G_{2,\mathrm c}(p,-p)`$.

By (3.44), $`\delta\Psi_c(x)/\delta J(y)=\delta^2W/\delta J(x)\delta J(y)`$, and by (3.45), $`\delta J(x)/\delta\Psi_c(y)=-\delta^2\Gamma/\delta\Psi_c(x)\delta\Psi_c(y)`$. The chain rule gives the first line below; at $`J=0`$, (3.43) turns it into the second:

```math
\left.
\begin{aligned}
\int d^4z\,\frac{\delta^2W}{\delta J(x)\,\delta J(z)}\,\frac{\delta^2\Gamma}{\delta\Psi_c(z)\,\delta\Psi_c(y)}&=-\delta^{(4)}(x-y),\\
\widetilde G_{2,\mathrm c}(p)&=\frac{i}{\widetilde\Gamma^{(2)}(p)}.
\end{aligned}
\right.
\tag{3.47}
```

<div style="margin-left: 2em;">

$`\circ`$ Two-Point Function

- **Self-energy**: $`-i\Sigma(p^2)`$ is the sum of amputated 1PI graphs with two external lines carrying momentum $`p`$.

Without tadpoles, the 1PI parts of a connected two-point graph, joined by the lines whose cutting disconnects it, form a chain with the two external points at its ends; each joining line is a $`\Delta_F`$ carrying $`p`$. Summing the chains with $`k`$ self-energy parts, with $`\widetilde\Delta_F(p)=i/(p^2-m^2+i\varepsilon)`$ from (0.66), and using (3.47),

```math
\left.
\begin{aligned}
\widetilde G_{2,\mathrm c}(p)&=\widetilde\Delta_F(p)\sum_{k=0}^{\infty}\Bigl[\bigl(-i\Sigma(p^2)\bigr)\widetilde\Delta_F(p)\Bigr]^k=\frac{i}{p^2-m^2-\Sigma(p^2)+i\varepsilon},\\
\widetilde\Gamma^{(2)}(p)&=p^2-m^2-\Sigma(p^2)+i\varepsilon.
\end{aligned}
\right.
\tag{3.48}
```

For $`\Sigma=0`$ this is the Fourier transform of $`-(\Box_x+m^2)\delta^{(4)}(x-y)`$, the second functional derivative of the free action.

</div>

<div style="margin-left: 2em;">

$`\circ`$ Three-Point Function

Differentiating the first line of (3.47) with respect to $`J`$, solving for $`\delta^3W`$, and using (3.43) at $`J=0`$,

```math
\left.
\begin{aligned}
\frac{\delta^3W}{\delta J(x_1)\,\delta J(x_2)\,\delta J(x_3)}&=\int d^4y_1\,d^4y_2\,d^4y_3\,\Biggl[\prod_{k=1}^{3}\frac{\delta^2W}{\delta J(x_k)\,\delta J(y_k)}\Biggr]\frac{\delta^3\Gamma}{\delta\Psi_c(y_1)\,\delta\Psi_c(y_2)\,\delta\Psi_c(y_3)},\\
\widetilde G_{3,\mathrm c}(p_1,p_2,p_3)&=\widetilde G_{2,\mathrm c}(p_1)\,\widetilde G_{2,\mathrm c}(p_2)\,\widetilde G_{2,\mathrm c}(p_3)\;i\widetilde\Gamma^{(3)}(p_1,p_2,p_3).
\end{aligned}
\right.
\tag{3.49}
```

Without tadpoles, the 1PI parts of a connected three-point graph, joined by the lines whose cutting disconnects it, form a tree with the three external points at its ends. Exactly one node of such a tree has three branches; it is an amputated 1PI graph with three external lines, and each branch is a chain as in the two-point case. The symmetry factors multiply because the external points are distinct, so the connected three-point graphs sum to the second line of (3.49) with $`i\widetilde\Gamma^{(3)}`$ replaced by the sum of amputated 1PI graphs with three external lines. Since $`\widetilde G_{2,\mathrm c}(p)\neq0`$, $`i\widetilde\Gamma^{(3)}`$ is that sum.

For a cubic vertex $`-i\lambda`$ as in [Section 3.3](#phi-cubed-theory), where $`\Psi_c|_{J=0}=0`$ requires adding to $`V`$ a term linear in $`\Psi`$, the lowest-order 1PI graphs give

```math
\left.
\begin{aligned}
-i\Sigma(p^2)&=\frac{(-i\lambda)^2}{2}\int\frac{d^4\ell}{(2\pi)^4}\,\widetilde\Delta_F(\ell)\,\widetilde\Delta_F(\ell+p)+O(\lambda^4),\\
i\widetilde\Gamma^{(3)}(p_1,p_2,p_3)&=-i\lambda+(-i\lambda)^3\int\frac{d^4\ell}{(2\pi)^4}\,\widetilde\Delta_F(\ell)\,\widetilde\Delta_F(\ell+p_1)\,\widetilde\Delta_F(\ell-p_3)+O(\lambda^5).
\end{aligned}
\right.
\tag{3.50}
```

Through order $`\lambda^3`$, $`\widetilde G_{3,\mathrm c}`$ in (3.49) consists of the tree graph and the triangle, which make up $`i\widetilde\Gamma^{(3)}`$, and the graphs with $`-i\Sigma`$ on one external line, which come from $`\widetilde G_{2,\mathrm c}(p_k)`$; cutting the line between $`-i\Sigma`$ and the vertex disconnects the latter.

</div>

For a translation-invariant scalar functional measure, with functional boundary terms absent,

```math
\left.
\left[
\left.\frac{\delta S}{\delta\Psi(x)}\right|_{\Psi\,\to\,(1/i)\delta/\delta J}
+J(x)\right]Z[J]=0.
\right.
\tag{3.51}
```

<br><br>

<a id="phi-cubed-theory"></a>
### 3.3 $`\phi^3`$ Theory

**Action**

Take $`n=1`$, $`\mathrm{Conf}=\mathbb R`$ and $`V(\phi)=\frac12m^2\phi^2+\frac1{3!}\lambda\phi^3`$ in (3.29), and denote the path $`\Psi`$ of (3.30) by $`\phi`$. With $`\Box:=\partial_\mu\partial^\mu`$ as in (1.144),

```math
\left.
\begin{aligned}
S[\phi]&=\int d^4x\,\mathcal L\bigl(\phi(x),\partial_\mu\phi(x)\bigr)\\
&=\int d^4x\,\Bigl[\frac12\partial_\mu\phi\,\partial^\mu\phi-\frac12m^2\phi^2-\frac1{3!}\lambda\phi^3\Bigr]\\
&=\int d^4x\,\Bigl[-\frac12\phi(\Box+m^2)\phi-\frac1{3!}\lambda\phi^3\Bigr]
+\frac12\int d^3x\,\bigl[\phi\,\partial_0\phi\bigr]_{x^0=t_i}^{x^0=t_f}.
\end{aligned}
\right.
\tag{3.52}
```

$`S_0[\phi]`$ denotes (3.52) at $`\lambda=0`$.

**Free Generating Functional**

From here on $`\mathrm{vac}`$ is the vacuum of $`S_0`$, and $`J`$ vanishes near $`x^0=t_i`$ and $`x^0=t_f`$. Let

```math
\left.
K_0^J(\Phi_f,\Phi_i):=\int_{\Phi_i}^{\Phi_f}\mathcal D\phi\,\exp\Bigl(iS_0[\phi]+i\int d^4x\,J(x)\phi(x)\Bigr),
\qquad K_0:=K_0^J\big|_{J=0}.
\right.
\tag{3.53}
```

In $`K_0^J(\mathrm{vac}_f,\mathrm{vac}_i)`$ shift the paths, together with $`\Phi_f`$ and $`\Phi_i`$, by

```math
\left.
\phi(x)\to\phi(x)+i\int d^4y\,\Delta_F(x-y)J(y),
\right.
\tag{3.54}
```

where $`\Delta_F`$ is the Feynman propagator (0.66); the shift leaves the measures in (3.39) unchanged. By (0.67), the integrand of $`\int d^4x`$ in the exponent becomes

```math
\left.
\begin{aligned}
&-\frac12\phi(\Box+m^2)\phi+J\phi\\
&\to-\frac12\phi(\Box+m^2)\phi+J\phi
\underbrace{-\frac i2\int d^4y\,\Delta_F(x-y)J(y)\,(\Box+m^2)\phi(x)}_{-\frac12J\phi}\\
&\qquad+J(x)\,i\int d^4y\,\Delta_F(x-y)J(y)
\underbrace{-\frac12\phi(x)\,i\int d^4y\,\bigl(-i\delta^{(4)}(x-y)\bigr)J(y)}_{-\frac12J\phi}\\
&\qquad\underbrace{+\frac12\int d^4y\,\Delta_F(x-y)J(y)\,(\Box+m^2)\int d^4\bar y\,\Delta_F(x-\bar y)J(\bar y)}_{-\frac i2J\Delta_FJ}\\
&\to-\frac12\phi(\Box+m^2)\phi+\frac i2\int d^4y\,J(y)\Delta_F(x-y)J(x),
\end{aligned}
\right.
\tag{3.55}
```

where the first underbrace holds after integrating by parts in $`x`$, up to terms at $`x^0=t_i,t_f`$. Write $`\chi(x):=i\int d^4y\,\Delta_F(x-y)J(y)`$ for the shift (3.54), so that $`(\Box+m^2)\chi=J`$ by (0.67). Including the terms at $`x^0=t_i,t_f`$ from (3.52) and from this integration by parts, the exponent of (3.53) after the shift is exactly

```math
\left.
\begin{aligned}
iS_0[\phi+\chi]+i\int d^4x\,J(\phi+\chi)
&=iS_0[\phi]-\frac12\int d^4x\,d^4y\,J(x)\Delta_F(x-y)J(y)\\
&\quad+i\int d^3x\,\Bigl[\bigl(\phi+\tfrac12\chi\bigr)\partial_0\chi\Bigr]_{x^0=t_i}^{x^0=t_f}.
\end{aligned}
\right.
\tag{3.56}
```

Closing the $`p^0`$ contour of (0.66) in the lower half-plane for $`x^0>0`$ and in the upper half-plane for $`x^0<0`$, around the poles $`p^0=\pm(E_{\mathbf p}-i\varepsilon')`$ with $`E_{\mathbf p}`$ as in (2.38) and $`\varepsilon'\to0^+`$,

```math
\left.
\Delta_F(x)=\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}\,e^{i\mathbf p\cdot\mathbf x-iE_{\mathbf p}|x^0|}.
\right.
\tag{3.57}
```

Let $`\mathcal E:=(-\nabla^2+m^2)^{1/2}`$, i.e. $`\mathcal E\,e^{i\mathbf p\cdot\mathbf x}=E_{\mathbf p}\,e^{i\mathbf p\cdot\mathbf x}`$. Since $`J`$ vanishes near $`t_i`$ and $`t_f`$, (3.57) gives

```math
\left.
\partial_0\chi\big|_{x^0=t_f}=-i\mathcal E\chi\big|_{x^0=t_f},\qquad
\partial_0\chi\big|_{x^0=t_i}=+i\mathcal E\chi\big|_{x^0=t_i},
\right.
\tag{3.58}
```

so $`\chi`$ has only positive frequencies at $`t_f`$ and only negative frequencies at $`t_i`$.

For $`S_0`$ the vacuum is $`|0\rangle`$ of (2.49). At $`t=0`$ the Schrödinger-picture operators are $`\hat\phi(\mathbf x)=\hat\phi_I(0,\mathbf x)`$ and $`\hat\pi(\mathbf x)=\partial_0\hat\phi_I(0,\mathbf x)`$ by (4.2) and (1.132). Inverting (2.40), and acting with $`\hat\pi(\mathbf x)`$ as $`-i\,\delta/\delta\Phi(\mathbf x)`$ on $`\langle\Phi|0\rangle`$,

```math
\left.
\hat a_{\mathbf p}=\frac{1}{\sqrt{2E_{\mathbf p}}}\int d^3x\,e^{-i\mathbf p\cdot\mathbf x}\bigl[E_{\mathbf p}\hat\phi(\mathbf x)+i\hat\pi(\mathbf x)\bigr].
\right.
\tag{3.59}
```

The vacuum condition in the field basis reads

```math
\left.
0=\langle\Phi|\hat a_{\mathbf p}|0\rangle=\frac{1}{\sqrt{2E_{\mathbf p}}}\int d^3x\,e^{-i\mathbf p\cdot\mathbf x}\Bigl[(\mathcal E\Phi)(\mathbf x)+\frac{\delta}{\delta\Phi(\mathbf x)}\Bigr]\langle\Phi|0\rangle\quad\text{for all }\mathbf p.
\right.
\tag{3.60}
```

Its solution is

```math
\left.
\langle\Phi|0\rangle\propto\exp\Bigl(-\frac12\int d^3x\,\Phi\,\mathcal E\,\Phi\Bigr),
\right.
\tag{3.61}
```

where the vacuum condition in (3.60) uses $`\int d^3x\,f\,\mathcal E\,g=\int d^3x\,(\mathcal Ef)\,g`$ and states $`\delta\langle\Phi|0\rangle/\delta\Phi(\mathbf x)=-(\mathcal E\Phi)(\mathbf x)\langle\Phi|0\rangle`$. With $`\chi_{f,i}:=\chi(t_{f,i},\cdot\,)`$, the shift turns $`\langle0|\Phi_f\rangle\langle\Phi_i|0\rangle`$ into $`\langle0|\Phi_f+\chi_f\rangle\langle\Phi_i+\chi_i|0\rangle`$, while $`\phi(t_{f,i},\cdot\,)=\Phi_{f,i}`$. By (3.58) and (3.61),

```math
\left.
\begin{aligned}
i\int d^3x\,\Bigl[\bigl(\phi+\tfrac12\chi\bigr)\partial_0\chi\Bigr]_{x^0=t_i}^{x^0=t_f}
&=\int d^3x\,\Bigl[\bigl(\Phi_f+\tfrac12\chi_f\bigr)\mathcal E\chi_f+\bigl(\Phi_i+\tfrac12\chi_i\bigr)\mathcal E\chi_i\Bigr],\\
\ln\frac{\langle0|\Phi_f+\chi_f\rangle\,\langle\Phi_i+\chi_i|0\rangle}{\langle0|\Phi_f\rangle\,\langle\Phi_i|0\rangle}
&=-\int d^3x\,\Bigl[\bigl(\Phi_f+\tfrac12\chi_f\bigr)\mathcal E\chi_f+\bigl(\Phi_i+\tfrac12\chi_i\bigr)\mathcal E\chi_i\Bigr],
\end{aligned}
\right.
\tag{3.62}
```

so the terms at $`x^0=t_i,t_f`$ in (3.56) cancel the change of $`\langle0|\Phi_f\rangle\langle\Phi_i|0\rangle`$. Hence

```math
\left.
K_0^J(\mathrm{vac}_f,\mathrm{vac}_i)=K_0(\mathrm{vac}_f,\mathrm{vac}_i)\,
\exp\Bigl[-\frac12\int d^4x\,d^4y\,J(x)\Delta_F(x-y)J(y)\Bigr],
\right.
\tag{3.63}
```

and

```math
\left.
\begin{aligned}
Z_0[J]&:=K_0^J(\mathrm{vac}_f,\mathrm{vac}_i)
=\int\mathcal D\Phi_f\,\mathcal D\Phi_i\,\langle0|\Phi_f\rangle\,K_0^J(\Phi_f,\Phi_i)\,\langle\Phi_i|0\rangle\\
&=Z_0[0]\,\exp\Bigl[-\frac12\int d^4x\,d^4y\,J(x)\Delta_F(x-y)J(y)\Bigr],
\end{aligned}
\right.
\tag{3.64}
```

with $`Z_0[0]=K_0(\mathrm{vac}_f,\mathrm{vac}_i)`$ by (3.63).

**Perturbation Expansion**

By (3.52), $`S[\phi]=S_0[\phi]-\frac{\lambda}{3!}\int d^4w\,\phi(w)^3`$. For $`t_i<z_1^0,\ldots,z_r^0<t_f`$, expanding $`e^{iS[\phi]}`$ in (3.41) in powers of $`\lambda`$, and using (3.37) for $`S_0`$ and the definition of $`Z_0[J]`$ in (3.64),

```math
\left.
\begin{aligned}
\langle\phi(z_1)\cdots\phi(z_r)\rangle_{\mathrm{vac}}
&=\int\mathcal D\Phi_f\,\mathcal D\Phi_i\,\langle0|\Phi_f\rangle\biggl[\int_{\Phi_i}^{\Phi_f}\mathcal D\phi\,\phi(z_1)\cdots\phi(z_r)\,e^{iS_0[\phi]}\\
&\qquad\sum_{m=0}^\infty\frac1{m!}\Bigl(-\frac{i\lambda}{3!}\int d^4w\,\phi(w)^3\Bigr)^m\biggr]\langle\Phi_i|0\rangle\\
&=\sum_{m=0}^\infty\frac1{m!}\Bigl(-\frac{i\lambda}{3!}\Bigr)^m\int d^4w_1\cdots d^4w_m\\
&\qquad\prod_{a=1}^r\Bigl(-i\frac{\delta}{\delta J(z_a)}\Bigr)\prod_{k=1}^m\Bigl(-i\frac{\delta}{\delta J(w_k)}\Bigr)^3Z_0[J]\Big|_{J=0}.
\end{aligned}
\right.
\tag{3.65}
```

Expanding the exponential in (3.64), only the term with $`l`$ factors of $`\int d^4u\,d^4v\,J(u)\Delta_F(u-v)J(v)`$ survives $`2l`$ derivatives at $`J=0`$. These derivatives act on its $`2l`$ factors of $`J`$ in $`(2l)!`$ ways; since $`\Delta_F(-x)=\Delta_F(x)`$ by (0.66), each partition $`P`$ of $`\{1,\ldots,2l\}`$ into $`l`$ pairs arises $`2^l\,l!`$ times. Hence, for $`t_i<x_1^0,\ldots,x_{2l}^0<t_f`$,

```math
\left.
\begin{aligned}
\prod_{a=1}^{2l}\Bigl(-i\frac{\delta}{\delta J(x_a)}\Bigr)Z_0[J]\Big|_{J=0}
&=Z_0[0]\,\frac{(-i)^{2l}}{l!}\Bigl(-\frac12\Bigr)^l\prod_{a=1}^{2l}\frac{\delta}{\delta J(x_a)}\Bigl[\int d^4u\,d^4v\,J(u)\Delta_F(u-v)J(v)\Bigr]^l\\
&=Z_0[0]\sum_P\prod_{(a,b)\in P}\Delta_F(x_a-x_b),
\end{aligned}
\right.
\tag{3.66}
```

while an odd number of derivatives gives zero. In (3.65) there are $`r+3m`$ derivatives, so only $`m`$ with $`r+3m`$ even contribute. At $`\lambda=0`$ only $`m=0`$ remains; for $`r=2`$ this gives the two-point function $`Z_0[0]\Delta_F(z_1-z_2)`$ of $`S_0`$.

For $`r=0`$, the left side of (3.65) is $`Z[0]`$ by (3.41). At $`m=2`$ the $`15`$ pairings of the six fields at $`w_1`$ and $`w_2`$ give $`\Delta_F(w_1-w_2)\Delta_F(0)^2`$ ($`9`$ pairings) or $`\Delta_F(w_1-w_2)^3`$ ($`6`$ pairings), so

```math
\left.
\begin{aligned}
Z[0]&=Z_0[0]\biggl\{1+\frac1{2!}\Bigl(-\frac{i\lambda}{3!}\Bigr)^2\int d^4w_1\,d^4w_2\,\Bigl[9\,\Delta_F(w_1-w_2)\Delta_F(0)^2+6\,\Delta_F(w_1-w_2)^3\Bigr]+O(\lambda^4)\biggr\}\\
&=Z_0[0]\biggl\{1+(-i\lambda)^2\int d^4w_1\,d^4w_2\,\Bigl[\frac18\Delta_F(w_1-w_2)\Delta_F(0)^2+\frac1{12}\Delta_F(w_1-w_2)^3\Bigr]+O(\lambda^4)\biggr\}.
\end{aligned}
\right.
\tag{3.67}
```

**Two-Point Function**

For $`r=2`$, relabel $`w_1\leftrightarrow w_2`$ under the integral. Of the $`105`$ pairings at $`m=2`$: $`z_1`$ paired with $`z_2`$, the other six fields as in (3.67) ($`9+6`$); $`z_1`$ and $`z_2`$ paired with fields at the same $`w_k`$ ($`2\cdot3\cdot2\cdot3=36`$); $`z_1`$ and $`z_2`$ paired with fields at different $`w_k`$ ($`2\cdot3\cdot3=18`$ ways), the remaining four fields forming two pairs between $`w_1`$ and $`w_2`$ ($`2`$ ways) or one pair at each $`w_k`$ ($`1`$ way). Multiplying these counts by $`\frac1{2!}\bigl(\frac1{3!}\bigr)^2`$ as in (3.67),

```math
\left.
\begin{aligned}
&\langle\phi(z_1)\phi(z_2)\rangle_{\mathrm{vac}}\\
&\quad=Z_0[0]\biggl\{\Delta_F(z_1-z_2)+(-i\lambda)^2\int d^4w_1\,d^4w_2\,\Bigl[\frac18\Delta_F(z_1-z_2)\Delta_F(w_1-w_2)\Delta_F(0)^2\\
&\qquad+\frac1{12}\Delta_F(z_1-z_2)\Delta_F(w_1-w_2)^3+\frac12\Delta_F(z_1-w_1)\Delta_F(w_1-z_2)\Delta_F(w_1-w_2)\Delta_F(0)\\
&\qquad+\frac12\Delta_F(z_1-w_1)\Delta_F(w_1-w_2)^2\Delta_F(w_2-z_2)+\frac14\Delta_F(z_1-w_1)\Delta_F(0)^2\Delta_F(w_2-z_2)\Bigr]\\
&\qquad+O(\lambda^4)\biggr\}.
\end{aligned}
\right.
\tag{3.68}
```

By (3.67), the first two terms in the bracket combine with $`Z_0[0]\Delta_F(z_1-z_2)`$ into $`Z[0]\Delta_F(z_1-z_2)+O(\lambda^4)`$:

```math
\left.
\begin{aligned}
&\langle\phi(z_1)\phi(z_2)\rangle_{\mathrm{vac}}\\
&\quad=Z[0]\biggl\{\Delta_F(z_1-z_2)+(-i\lambda)^2\int d^4w_1\,d^4w_2\,\Bigl[\frac12\Delta_F(z_1-w_1)\Delta_F(w_1-z_2)\Delta_F(w_1-w_2)\Delta_F(0)\\
&\qquad+\frac12\Delta_F(z_1-w_1)\Delta_F(w_1-w_2)^2\Delta_F(w_2-z_2)+\frac14\Delta_F(z_1-w_1)\Delta_F(0)^2\Delta_F(w_2-z_2)\Bigr]\\
&\qquad+O(\lambda^4)\biggr\}.
\end{aligned}
\right.
\tag{3.69}
```

**Three-Point Function**

For $`r=3`$ the lowest order is $`m=1`$. Of the $`15`$ pairings of $`z_1,z_2,z_3`$ and the three fields at $`w`$, $`3!=6`$ pair each $`z_a`$ with a field at $`w`$; for each $`a`$, $`3`$ pair $`z_a`$ with a field at $`w`$ and the other two points with each other. Multiplying these counts by $`\frac1{3!}`$, and with (3.67),

```math
\left.
\begin{aligned}
&\langle\phi(z_1)\phi(z_2)\phi(z_3)\rangle_{\mathrm{vac}}\\
&\quad=Z[0]\biggl\{(-i\lambda)\int d^4w\,\Delta_F(z_1-w)\Delta_F(z_2-w)\Delta_F(z_3-w)\\
&\qquad+\frac{-i\lambda}{2}\int d^4w\,\Delta_F(0)\bigl[\Delta_F(z_1-z_2)\Delta_F(z_3-w)+\Delta_F(z_1-z_3)\Delta_F(z_2-w)\\
&\qquad\qquad+\Delta_F(z_2-z_3)\Delta_F(z_1-w)\bigr]+O(\lambda^3)\biggr\}.
\end{aligned}
\right.
\tag{3.70}
```

<br><br>

<a id="gauge-fixing-and-faddeev-popov-ghosts"></a>
### 3.4 Gauge Fixing and Faddeev–Popov Ghosts

<a id="path-integral-second-class"></a>
#### Path Integrals with Second-Class Constraints: The Proca Field

The Proca Lagrangian (1.225) is singular, $`\Pi^0=0`$ in (1.227), and its constraints (1.230) are second class (1.231).

**Reduced Phase Space**

By (1.228), $`\{\chi_1(\mathbf x),\chi_1(\mathbf y)\}_{\mathrm{PB}}=\{\chi_2(\mathbf x),\chi_2(\mathbf y)\}_{\mathrm{PB}}=0`$, so with (1.231), $`(C^{-1})_{11}=(C^{-1})_{22}=0`$. Among $`\{A_j,\chi_a\}_{\mathrm{PB}}`$ and $`\{\Pi^j,\chi_a\}_{\mathrm{PB}}`$, only $`\{A_j,\chi_2\}_{\mathrm{PB}}\neq0`$. Hence (1.126) gives

```math
\left.
\{A_j(\mathbf x),\Pi^k(\mathbf y)\}_{\mathrm D}=\delta_j{}^k\delta^{(3)}(\mathbf x-\mathbf y),\qquad
\{A_j(\mathbf x),A_k(\mathbf y)\}_{\mathrm D}=\{\Pi^j(\mathbf x),\Pi^k(\mathbf y)\}_{\mathrm D}=0.
\right.
\tag{3.71}
```

With (1.230) imposed strongly, $`\Pi^0=0`$ and $`A_0`$ is given by (1.233). The canonical variables are $`A_j,\Pi^j`$, and the Hamiltonian (1.234) splits as $`H_{\mathrm{red}}=H_\Pi+H_A`$:

```math
\left.
H_\Pi:=\int d^3x\Bigl[\frac12\sum_j(\Pi^j)^2+\frac{(\partial_j\Pi^j)^2}{2m^2}\Bigr],\qquad
H_A:=\int d^3x\Bigl[\frac14\sum_{j,k}(F_{jk})^2+\frac{m^2}{2}\sum_j(A_j)^2\Bigr].
\right.
\tag{3.72}
```

**Operator Quantization and the Phase-Space Path Integral**

Quantizing with $`[\ ,\ ]=i\{\ ,\ \}_{\mathrm D}`$, with eigenstates as in (3.22):

```math
\left.
\begin{gathered}
[\hat A_{S,j}(\mathbf x),\hat\Pi_S^k(\mathbf y)]=i\delta_j{}^k\delta^{(3)}(\mathbf x-\mathbf y),\qquad
\hat H_S:=H_\Pi[\hat\Pi_S]+H_A[\hat A_S],\\
\hat A_{S,j}(\mathbf x)|\Phi\rangle_S=\Phi_j(\mathbf x)|\Phi\rangle_S,\qquad
\hat\Pi_S^j(\mathbf x)|\Pi\rangle_S=\Pi^j(\mathbf x)|\Pi\rangle_S,\qquad
{}_S\langle\Phi|\Pi\rangle_S=e^{i\int d^3x\,\Pi^j\Phi_j},\\
\int\mathcal D\Phi\,|\Phi\rangle_S\,{}_S\langle\Phi|=\int\mathcal D\Pi\,|\Pi\rangle_S\,{}_S\langle\Pi|=1,
\end{gathered}
\right.
\tag{3.73}
```

where $`\mathcal D\Pi`$ carries $`1/2\pi`$ for each point and component, as $`d^np/(2\pi)^n`$ does in (3.22). Let $`\hat Y:=e^{-i\Delta t\,H_\Pi[\hat\Pi_S]}e^{-i\Delta t\,H_A[\hat A_S]}`$. Then (3.23) holds with $`H_\Pi`$ and $`H_A`$ in place of the two terms of $`\hat H_S`$ there, and

```math
\left.
{}_S\langle\Phi'|\hat Y|\Phi\rangle_S
=\int\mathcal D\Pi\,\exp\Bigl(i\int d^3x\,\Pi^j(\Phi'_j-\Phi_j)-i\,\Delta t\bigl(H_\Pi[\Pi]+H_A[\Phi]\bigr)\Bigr).
\right.
\tag{3.74}
```

Insert the first completeness relation of (3.73) as in (3.25), with $`A(t_0):=\Phi_i`$, $`A(t_{N+1}):=\Phi_f`$, and $`\mathcal DA(t_k)`$, $`\mathcal D\Pi(t_k)`$ the measures of (3.73) at $`t_k`$, keeping the $`\Pi`$ integrals:

```math
\left.
\begin{aligned}
K(\Phi_f,\Phi_i)&:={}_S\langle\Phi_f|\hat U_S(t_f,t_i)|\Phi_i\rangle_S\\
&=\lim_{N\to\infty}\int\prod_{k=1}^N\mathcal DA(t_k)\prod_{k=0}^N\mathcal D\Pi(t_k)\\
&\qquad\exp\biggl(i\,\Delta t\sum_{k=0}^N\Bigl[\int d^3x\,\Pi^j(t_k)\frac{A_j(t_{k+1})-A_j(t_k)}{\Delta t}-H_\Pi[\Pi(t_k)]-H_A[A(t_k)]\Bigr]\biggr)\\
&\equiv\int_{\Phi_i}^{\Phi_f}\mathcal DA_j\,\mathcal D\Pi^j\,\exp\Bigl(i\int d^4x\,\bigl[\Pi^j\dot A_j-\mathcal H_{\mathrm{red}}\bigr]\Bigr),
\end{aligned}
\right.
\tag{3.75}
```

with $`\mathcal H_{\mathrm{red}}`$ the integrand of (1.234).

**Constraints in the Measure**

At each $`t_k`$, $`0\le k\le N`$, insert $`1=\int\mathcal D\Pi^0\,\delta[\Pi^0]\int\mathcal DA_0\,\delta[A_0+\partial_j\Pi^j/m^2]`$, where $`\mathcal DA_0\,\mathcal D\Pi^0:=\prod_{\mathbf x}dA_0(\mathbf x)\,d\Pi^0(\mathbf x)`$ and $`\delta[f]:=\prod_{\mathbf x}\delta(f(\mathbf x))`$. On the support, $`\Pi^0\dot A_0=0`$, and the integrand $`\mathcal H_c`$ of $`H_c`$ in (1.229) equals $`\mathcal H_{\mathrm{red}}`$. Pointwise, $`\delta(A_0+\partial_j\Pi^j/m^2)=m^2\delta(\chi_2)`$, and by (1.231), $`|\det C|^{1/2}=\prod_{\mathbf x}m^2`$. Hence

```math
\left.
K(\Phi_f,\Phi_i)=\int_{\Phi_i}^{\Phi_f}\mathcal DA_\mu\,\mathcal D\Pi^\mu\,|\det C|^{1/2}\,\delta[\chi_1]\,\delta[\chi_2]\,
\exp\Bigl(i\int d^4x\,\bigl[\Pi^\mu\dot A_\mu-\mathcal H_c\bigr]\Bigr),
\right.
\tag{3.76}
```

with only $`A_j`$ fixed at $`t_i`$ and $`t_f`$. For general second-class constraints, (3.76) holds with $`\chi_1,\chi_2`$ replaced by the $`\chi_a^{\mathrm{sc}}`$ and $`C`$ by (1.125).

**Lagrangian Path Integral**

Completing the square, with $`\int dx\,e^{iax^2}=\sqrt{\pi i/a}`$ for $`a>0`$:

```math
\left.
\exp\Bigl(-i\int d^4x\,\frac{(\partial_j\Pi^j)^2}{2m^2}\Bigr)
=\frac{\int\mathcal DA_0\,\exp\Bigl(i\int d^4x\,\bigl[\frac{m^2}{2}A_0^2+A_0\partial_j\Pi^j\bigr]\Bigr)}{\int\mathcal DA_0\,\exp\Bigl(i\int d^4x\,\frac{m^2}{2}A_0^2\Bigr)}.
\right.
\tag{3.77}
```

Substitute (3.77) into (3.75) and integrate $`A_0\partial_j\Pi^j`$ by parts in space. Then

```math
\left.
\begin{aligned}
\Pi^j(\dot A_j-\partial_jA_0)-\frac12\sum_j(\Pi^j)^2
&=-\frac12\sum_j\bigl(\Pi^j-F_{0j}\bigr)^2+\frac12\sum_j(F_{0j})^2,\\
\frac12\sum_j(F_{0j})^2-\frac14\sum_{j,k}(F_{jk})^2+\frac{m^2}{2}A_0^2-\frac{m^2}{2}\sum_j(A_j)^2
&=-\frac14F_{\mu\nu}F^{\mu\nu}+\frac12m^2A_\mu A^\mu.
\end{aligned}
\right.
\tag{3.78}
```

The $`\Pi^j`$ integrals are Gaussian with field-independent coefficients, as in (3.24). By (1.225),

```math
\left.
K(\Phi_f,\Phi_i)=\int_{\Phi_i}^{\Phi_f}\mathcal DA_\mu\,e^{iS[A]},\qquad
S[A]:=\int d^4x\Bigl[-\frac14F_{\mu\nu}F^{\mu\nu}+\frac12m^2A_\mu A^\mu\Bigr],
\right.
\tag{3.79}
```

where $`\mathcal DA_\mu`$ absorbs the field-independent factors of the $`A_0`$ and $`\Pi^j`$ integrals. Only $`A_j`$ are fixed at $`t_i`$ and $`t_f`$; $`A_0`$ is integrated at $`t_0,\ldots,t_N`$.

<br><br>

<a id="path-integral-first-class"></a>
#### Path Integrals with First-Class Constraints: The $`SU(3)`$ Gauge Field

For perturbative $`SU(3)`$ theory near the trivial gauge configuration, Lorenz gauge introduces the gauge parameter $`\xi`$ and anticommuting scalar ghost fields $`c^a,\bar c^a`$:

```math
\left.
\mathcal L_{\mathrm{gf}}=-\frac{1}{2\xi}(\partial^\mu A^a_\mu)^2.
\right.
\tag{3.80}
```

The ghost term is

```math
\left.
\mathcal L_{\mathrm{gh}}=-\bar c^a\partial^\mu(D_\mu^{ab}c^b),\qquad
D_\mu^{ab}:=\delta^{ab}\partial_\mu+g_s f^{acb}A^c_\mu.
\right.
\tag{3.81}
```

The Faddeev--Popov determinant is

```math
\left.
\Delta_{\mathrm{FP}}[A]=\det[-\partial^\mu D_\mu^{ab}].
\right.
\tag{3.82}
```

For an Abelian gauge field in this linear gauge, the determinant is field independent and the ghosts decouple. This local perturbative construction does not resolve global gauge-copy ambiguities.

<br><br>

<a id="path-integrals-for-fermion-fields"></a>
### 3.5 Path Integrals for Fermion Fields

<a id="grassmann-algebra"></a>
#### Grassmann Algebra

**Algebra**

Let $`\mathbb K=\mathbb R`$ or $`\mathbb C`$.

- **Algebra**: a vector space $`\mathcal A`$ over $`\mathbb K`$ with a product

```math
\left.
\begin{aligned}
\mathcal A\times\mathcal A&\to\mathcal A,\\
(u,v)&\mapsto uv,
\end{aligned}
\right.
\tag{3.83}
```

that is bilinear: for all $`\alpha,\beta\in\mathbb K`$ and $`u,v,w\in\mathcal A`$,

```math
\left.
\begin{aligned}
u(\alpha v+\beta w)&=\alpha\,uv+\beta\,uw,\\
(\alpha v+\beta w)u&=\alpha\,vu+\beta\,wu.
\end{aligned}
\right.
\tag{3.84}
```

- **Unital algebra**: an algebra with an element $`1\in\mathcal A`$ such that $`1u=u=u1`$ for all $`u\in\mathcal A`$.
  - For $`\alpha\in\mathbb K`$, $`\alpha1`$ is written $`\alpha`$.
- **Associative algebra**: an algebra in which $`(uv)w=u(vw)`$ for all $`u,v,w\in\mathcal A`$.

**Generator**

- **Generated subalgebra**: for an associative unital algebra $`\mathcal A`$ over $`\mathbb K`$ and a subset $`\Sigma\subset\mathcal A`$ with elements $`u_a`$, the subalgebra generated by $`\Sigma`$ is

```math
\left.
\mathcal A(\Sigma):=\Bigl\{f_0+\sum_{k\ge1}\sum_{a_1,\ldots,a_k}f_{a_1\cdots a_k}\,u_{a_1}\cdots u_{a_k}\;:\;f_0,\,f_{a_1\cdots a_k}\in\mathbb K\Bigr\},
\right.
\tag{3.85}
```

where only finitely many coefficients are nonzero.

- **Generating set**: $`\Sigma`$ is a generating set of $`\mathcal A`$ if $`\mathcal A(\Sigma)=\mathcal A`$.

**Grassmann Algebra**

- **Grassmann (exterior) algebra**: an associative unital algebra over $`\mathbb K`$ with a generating set $`\{\zeta_1,\ldots,\zeta_n\}`$ such that

```math
\left.
\zeta_a\zeta_b+\zeta_b\zeta_a=0,\qquad a,b=1,\ldots,n,
\right.
\tag{3.86}
```

in particular $`\zeta_a^2=0`$. No further relations are imposed: every relation among the $`\zeta_a`$ follows from (3.86). The algebra is denoted $`\mathcal G(\zeta_1,\ldots,\zeta_n)`$, or $`\mathcal G_n`$.

- **Basis**: the ordered monomials $`1`$ and $`\zeta_{a_1}\cdots\zeta_{a_k}`$ with $`a_1<\cdots<a_k`$ are linearly independent over $`\mathbb K`$, and

```math
\left.
\mathcal G_n=\mathop{\rm span}\nolimits\,_{\mathbb K}\{1,\ \zeta_{a_1}\cdots\zeta_{a_k}\mid 1\le a_1<\cdots<a_k\le n\}.
\right.
\tag{3.87}
```

Counting the basis monomials gives

```math
\left.
\dim_{\mathbb K}\mathcal G_n=2^n.
\right.
\tag{3.88}
```

- **Expansion**: every $`f\in\mathcal G_n`$ has a unique expansion

```math
\left.
f=\sum_{k=0}^n\sum_{1\le a_1<\cdots<a_k\le n}f_{a_1\cdots a_k}\,\zeta_{a_1}\cdots\zeta_{a_k},\qquad f_{a_1\cdots a_k}\in\mathbb K,
\right.
\tag{3.89}
```

in which the $`k=0`$ term is $`f_0`$.

<br><br>

<a id="grassmann-calculus"></a>
#### Calculus on the Grassmann Algebra

<br><br>

<a id="symmetry-in-path-integrals"></a>
### 3.6 Symmetry in Path Integrals

<br><br>

<a id="scattering-theory-in-path-integrals"></a>
### 3.7 Scattering Theory in Path Integrals

<br><br>

<a id="qft-ch4"></a>
## 4. Scattering Theory

<a id="interaction-picture-dyson"></a>
<a id="perturbation-theory"></a>
<a id="interaction-picture"></a>
### 4.1 Interaction Picture

Let the Hamiltonian be

```math
\left.
\hat H=\hat H_0+\hat V
\right.
\tag{4.1}
```

The interaction picture evolves operators with $`\hat H_0`$ of (4.1) instead of $`\hat H`$:

```math
\left.
\begin{gathered}
\hat O_I(t):=e^{i\hat H_0t}\,\hat O_S\,e^{-i\hat H_0t},\\[4pt]
|\psi_I(t)\rangle:=e^{i\hat H_0t}\,|\psi_S(t)\rangle .
\end{gathered}
\right.
\tag{4.2}
```

The three pictures coincide at $`t=0`$, and $`\langle\psi_I(t)|\hat O_I(t)|\psi_I(t)\rangle=\langle\psi_S(t)|\hat O_S|\psi_S(t)\rangle`$.

Differentiating the first of (4.2),

```math
\left.
\frac{d\hat O_I}{dt}=i\,[\hat H_0,\hat O_I].
\right.
\tag{4.3}
```

In particular $`\hat H_{0,I}=\hat H_0`$, while the interaction term becomes time dependent. Differentiating the second of (4.2) and using $`i\partial_t|\psi_S\rangle=\hat H|\psi_S\rangle`$,

```math
\left.
i\partial_t|\psi_I(t)\rangle
=e^{i\hat H_0t}\bigl(\hat H-\hat H_0\bigr)|\psi_S(t)\rangle
=e^{i\hat H_0t}\hat Ve^{-i\hat H_0t}\,|\psi_I(t)\rangle,
\right.
\tag{4.4}
```

i.e.

```math
\left.
i\partial_t|\psi_I(t)\rangle=\hat V_I(t)\,|\psi_I(t)\rangle,
\qquad
\hat V_I(t):=e^{i\hat H_0t}\,\hat V\,e^{-i\hat H_0t}.
\right.
\tag{4.5}
```

Substituting $`\hat O_S=e^{-i\hat H_0t}\hat O_I(t)e^{i\hat H_0t}`$ into (2.23),

```math
\left.
\hat O_H(t)=\hat U_I(t,0)^\dagger\,\hat O_I(t)\,\hat U_I(t,0),
\qquad
\hat U_I(t,0):=e^{i\hat H_0t}\,\hat U_S(t,0).
\right.
\tag{4.6}
```

For a field operator, (4.6) reads $`\hat\phi_H(t,\mathbf x)=\hat U_I(t,0)^\dagger\,\hat\phi_I(t,\mathbf x)\,\hat U_I(t,0)`$, and by (4.3) $`\hat\phi_I(t,\mathbf x)`$ obeys the Heisenberg equation of $`\hat H_0`$ alone.

**Dyson Series**

The state equation (4.5) is (2.3) with $`\hat H_S`$ replaced by $`\hat V_I(t)`$. The interaction-picture evolution operator $`\hat U_I(t,t_0)`$, defined by $`|\psi_I(t)\rangle=\hat U_I(t,t_0)|\psi_I(t_0)\rangle`$, is therefore $`\hat U_S(t,t_0)`$ of (2.18) with $`\hat H_S\to\hat V_I(t)`$: it is unitary, $`\hat U_I(t_1,t_2)\hat U_I(t_2,t_3)=\hat U_I(t_1,t_3)`$, and $`\hat U_I(t,t_0)^\dagger=\hat U_I(t_0,t)`$. By (4.2) and (2.18),

```math
\left.
\hat U_I(t,t_0)=e^{i\hat H_0t}\,\hat U_S(t,t_0)\,e^{-i\hat H_0t_0},
\right.
\tag{4.7}
```

which reduces to the $`\hat U_I(t,0)`$ of (4.6) at $`t_0=0`$; when $`\hat H`$ has no explicit time dependence, $`\hat U_S(t,t_0)=e^{-i\hat H(t-t_0)}`$ by (2.4). Since $`[\hat V_I(t_1),\hat V_I(t_2)]\neq0`$ in general, case (3) of [Section 2.1](#schrodinger-picture) applies, and by (2.11)

```math
\left.
\hat U_I(t,t_0)=\mathcal T\exp\Bigl(-i\int_{t_0}^{t}dt'\,\hat V_I(t')\Bigr).
\right.
\tag{4.8}
```

In field theory, $`\hat V=\int d^3x\,\hat{\mathcal H}_{\mathrm{int}}\bigl(\hat\phi_S(\mathbf x)\bigr)`$. By (4.2), $`\hat V_I(t)=\int d^3x\,\hat{\mathcal H}_{\mathrm{int}}\bigl(\hat\phi_I(t,\mathbf x)\bigr)`$, and (4.8) becomes

```math
\left.
\hat U_I(t,t_0)=\mathcal T\exp\Bigl(-i\int_{t_0}^{t}dt'\int d^3x\,\hat{\mathcal H}_{\mathrm{int}}\bigl(\hat\phi_I(x)\bigr)\Bigr).
\right.
\tag{4.9}
```

For interactions without derivative couplings, $`\hat{\mathcal H}_{\mathrm{int}}=-\hat{\mathcal L}_{\mathrm{int}}`$.

<br><br>

<a id="s-matrix-and-wick-theorem"></a>
### 4.2 The S-Matrix and Wick's Theorem

**Asymptotic States and the S-Matrix**

Assume stable asymptotic particles and the existence of free-particle wave-packet limits. In-states approach the corresponding free states as $`t\to-\infty`$, and out-states as $`t\to+\infty`$. In perturbation theory, with adiabatic switching and the vacuum phase removed,

```math
\left.
S_{fi}:=\langle f,\mathrm{out}|i,\mathrm{in}\rangle=\langle f|\hat S|i\rangle.
\right.
\tag{4.10}
```

The scattering operator is

```math
\left.
\hat S=\hat U_I(+\infty,-\infty)
=\mathcal T\exp\left(-i\int_{-\infty}^{+\infty}dt\,\hat V_I(t)\right).
\right.
\tag{4.11}
```

Let $`p_i`$ and $`p_f`$ denote the total initial and final four-momenta. The connected invariant amplitude $`\mathcal M_{fi}`$ and the transition operator $`\hat T`$ are defined by

```math
\left.
\hat S=1+i\hat T.
\right.
\tag{4.12}
```

Its connected matrix element defines the amplitude,

```math
\left.
\langle f|\hat T|i\rangle_{\mathrm c}=(2\pi)^4\delta^{(4)}(p_f-p_i)\,\mathcal M_{fi}.
\right.
\tag{4.13}
```

Unitarity then gives

```math
\left.
\hat S^\dagger\hat S=1\quad\Longrightarrow\quad -i(\hat T-\hat T^\dagger)=\hat T^\dagger\hat T.
\right.
\tag{4.14}
```

**Normal Ordering, Contractions, and Wick's Theorem**

Normal ordering refers to the free vacuum $`|0\rangle`$. For a free real scalar field, its contraction is the Feynman propagator; $`\varepsilon\to0^+`$ is understood:

```math
\left.
\begin{aligned}
\Delta_F(x-y)&:=\langle0|\mathcal T[\hat\phi_I(x)\hat\phi_I(y)]|0\rangle\\
&=\mathcal T[\hat\phi_I(x)\hat\phi_I(y)]-:\hat\phi_I(x)\hat\phi_I(y):\\
&=\int\frac{d^4p}{(2\pi)^4}\,\frac{i\,e^{-ip\cdot(x-y)}}{p^2-m^2+i\varepsilon}.
\end{aligned}
\right.
\tag{4.15}
```

Wick's theorem expresses a time-ordered product of free fields as the sum over all disjoint contractions, including no contractions. Writing $`\hat\phi_j:=\hat\phi_I(x_j)`$,

```math
\left.
\mathcal T[\hat\phi_1\cdots\hat\phi_n]
=\sum_{\text{disjoint pairings }P}
\left[\prod_{(i,j)\in P}\Delta_F(x_i-x_j)\right]
:\prod_{k\text{ unpaired in }P}\hat\phi_k:.
\right.
\tag{4.16}
```

For four fields the vacuum expectation value is

```math
\left.
\begin{aligned}
\langle0|\mathcal T[\hat\phi_1\hat\phi_2\hat\phi_3\hat\phi_4]|0\rangle
&=\Delta_F(x_1-x_2)\Delta_F(x_3-x_4)
+\Delta_F(x_1-x_3)\Delta_F(x_2-x_4)\\
&\quad+\Delta_F(x_1-x_4)\Delta_F(x_2-x_3).
\end{aligned}
\right.
\tag{4.17}
```

For fermions, time ordering and Wick contractions carry the sign of the required permutation of fermionic operators. Free-vacuum expectation values retain only fully contracted terms.


<br><br>

<a id="feynman-diagrams"></a>
### 4.3 Feynman Diagrams and Feynman Rules

**Scalar Example**

For a real scalar with quartic coupling $`\lambda`$, the momentum-space rules contribute to $`i\mathcal M`$. At tree level,

```math
\left.
\mathcal L=\frac12\partial_\mu\phi\,\partial^\mu\phi-\frac12m^2\phi^2-\frac{\lambda}{4!}\phi^4,\qquad
\hat{\mathcal H}_{\mathrm{int}}=\frac{\lambda}{4!}\hat\phi_I^4.
\right.
\tag{4.18}
```

The corresponding momentum-space rules are

```math
\left.
\text{internal scalar line}:\quad\widetilde\Delta_F(p)=\frac{i}{p^2-m^2+i\varepsilon},\qquad
\text{four-scalar vertex}:\quad -i\lambda.
\right.
\tag{4.19}
```

The tree-level amplitude is

```math
\left.
i\mathcal M_{\phi\phi\to\phi\phi}^{\mathrm{tree}}=-i\lambda.
\right.
\tag{4.20}
```

**Propagators and External States**

Define $`S_F(x-y):=\langle0|\mathcal T[\hat\psi_I(x)\overline{\hat\psi}_I(y)]|0\rangle`$ and $`D_{\mu\nu}(x-y):=\langle0|\mathcal T[\hat A_{I,\mu}(x)\hat A_{I,\nu}(y)]|0\rangle`$. Their Fourier transforms are

```math
\left.
\widetilde S_F(p)=\frac{i(\not p+m)}{p^2-m^2+i\varepsilon}.
\right.
\tag{4.21}
```

For a massless vector field in covariant gauge,

```math
\left.
\widetilde D_{\mu\nu}^{(\xi)}(p)=\frac{-i}{p^2+i\varepsilon}\left[\eta_{\mu\nu}-(1-\xi)\frac{p_\mu p_\nu}{p^2+i\varepsilon}\right],
\qquad \mathcal L_{\mathrm{gf}}=-\frac1{2\xi}(\partial_\mu A^\mu)^2.
\right.
\tag{4.22}
```

For a massive Proca field,

```math
\left.
\widetilde D_{\mu\nu}^{\mathrm{Proca}}(p)=\frac{-i}{p^2-m_V^2+i\varepsilon}\left(\eta_{\mu\nu}-\frac{p_\mu p_\nu}{m_V^2}\right),\qquad m_V>0.
\right.
\tag{4.23}
```

Here $`\xi`$ is the covariant gauge parameter ($`\xi=1`$ is Feynman gauge), and $`m_V`$ is the Proca mass. For fields with unit one-particle pole residue, the external factors are

```math
\left.
\begin{array}{c|cc}
\text{external state}&\text{incoming}&\text{outgoing}\\ \hline
\text{scalar}&1&1\\
\text{fermion}&u^s(p)&\bar u^s(p)\\
\text{antifermion}&\bar v^s(p)&v^s(p)\\
\text{vector}&\epsilon_\mu^r(p)&\epsilon_\mu^{r*}(p)
\end{array}
\right.
\tag{4.24}
```

The $`\epsilon_\mu^r`$ are physical polarization vectors. External propagators are amputated; a general field normalization requires the pole-residue factors in [Section 4.5](#lsz-reduction).

**Diagram Rules**

Impose four-momentum conservation at every vertex, integrate each independent loop momentum with $`d^4\ell/(2\pi)^4`$, and sum connected amputated diagrams. Remove the overall $`(2\pi)^4\delta^{(4)}(p_f-p_i)`$ to obtain $`i\mathcal M`$. Divide each graph by its symmetry factor with the external legs held fixed. Each closed fermion loop contributes an additional minus sign; exchanging identical external fermions also changes the sign.

For example, the $`s`$-channel one-loop four-scalar graph has symmetry factor $`2`$:

```math
\left.
i\mathcal M_s^{\mathrm{1\,loop}}
=\frac{(-i\lambda)^2}{2}\int\frac{d^4\ell}{(2\pi)^4}
\frac{i}{\ell^2-m^2+i\varepsilon}
\frac{i}{(\ell+p_1+p_2)^2-m^2+i\varepsilon},
\qquad s:=(p_1+p_2)^2.
\right.
\tag{4.25}
```

Loop integrals require a regulator and, in a renormalized amplitude, the corresponding counterterms. The full one-loop four-point amplitude also contains the crossed channels.


<br><br>

<a id="correlation-functions"></a>
### 4.4 Correlation Functions

<a id="perturbative-correlation-functions"></a>
#### Perturbative Vacuum Correlation Functions

**Vacuum Correlation Functions**

Let $`|\Omega\rangle`$ be the interacting vacuum and $`|0\rangle`$ the free vacuum.

```math
\left.
\begin{aligned}
G_n(x_1,\ldots,x_n)&:=\frac{\langle\Omega|\mathcal T[\hat\phi_H(x_1)\cdots\hat\phi_H(x_n)]|\Omega\rangle}{\langle\Omega|\Omega\rangle}\\
&=\frac{\langle0|\mathcal T\left[\hat\phi_I(x_1)\cdots\hat\phi_I(x_n)\exp\left(-i\int dt\,\hat V_I(t)\right)\right]|0\rangle}
{\langle0|\mathcal T\exp\left(-i\int dt\,\hat V_I(t)\right)|0\rangle}.
\end{aligned}
\right.
\tag{4.26}
```

The denominator cancels disconnected vacuum bubbles. Graphs contributing to $`G_n`$ may still be disconnected if each component has external field insertions.

**Generating Functionals and Connected Functions**

For a real scalar source $`J(x)`$,

```math
\left.
Z[J]:=\frac{\langle\Omega|\mathcal T\exp\left(i\int d^4x\,J(x)\hat\phi_H(x)\right)|\Omega\rangle}{\langle\Omega|\Omega\rangle},\qquad Z[0]=1,\qquad W[J]:=-i\ln Z[J].
\right.
\tag{4.27}
```

Functional differentiation gives the full and connected functions

```math
\left.
\begin{aligned}
G_n(x_1,\ldots,x_n)&=\left.\frac1{i^n}\frac{\delta^nZ[J]}{\delta J(x_1)\cdots\delta J(x_n)}\right|_{J=0},\\
G_{n,\mathrm c}(x_1,\ldots,x_n)&=\left.i^{1-n}\frac{\delta^nW[J]}{\delta J(x_1)\cdots\delta J(x_n)}\right|_{J=0}.
\end{aligned}
\right.
\tag{4.28}
```

For $`G_1=0`$, the four-point function splits into connected and disconnected contributions as

```math
\left.
\begin{aligned}
G_4(x_1,x_2,x_3,x_4)
&=G_{4,\mathrm c}(x_1,x_2,x_3,x_4)
+G_2(x_1,x_2)G_2(x_3,x_4)\\
&\quad+G_2(x_1,x_3)G_2(x_2,x_4)
+G_2(x_1,x_4)G_2(x_2,x_3).
\end{aligned}
\right.
\tag{4.29}
```




<br><br>

<a id="nonperturbative-correlation-functions"></a>
#### Nonperturbative Vacuum Correlation Functions





<br><br>

<a id="lsz-reduction"></a>
### 4.5 LSZ Reduction Formula

**One-Particle Pole**

Consider a real scalar field with zero vacuum expectation value, an isolated stable one-particle pole of physical mass $`m_{\mathrm{phys}}>0`$, and nonzero overlap with that particle. Choose the particle-state phase so that

```math
\left.
\langle\Omega|\hat\phi_H(0)|\mathbf p\rangle=\sqrt{Z_{\mathrm{pole}}},\qquad Z_{\mathrm{pole}}>0,\qquad \langle\Omega|\Omega\rangle=1.
\right.
\tag{4.30}
```

The two-point function then has the pole form

```math
\left.
\widetilde G_2(p):=\int d^4x\,e^{ip\cdot x}G_2(x,0)
=\frac{iZ_{\mathrm{pole}}}{p^2-m_{\mathrm{phys}}^2+i\varepsilon}
+\text{terms regular at the pole}.
\right.
\tag{4.31}
```

Here $`Z_{\mathrm{pole}}`$ is the pole residue for the chosen field normalization. Assume the corresponding asymptotic scattering states exist.

**Reduction Formula**

For $`r`$ incoming momenta $`p_a`$ and $`s`$ outgoing momenta $`q_b`$, all with positive physical energies, define $`\widetilde G_{r+s,\mathrm c}`$ by Fourier transforming every position with $`e^{+ik\cdot x}`$. For a connected scattering process with $`r+s>2`$,

```math
\left.
\begin{aligned}
&i(2\pi)^4\delta^{(4)}\left(\sum_{b=1}^{s}q_b-\sum_{a=1}^{r}p_a\right)\mathcal M_{fi}\\
&\quad=\lim_{\mathrm{on\ shell}}
\left[\prod_{b=1}^{s}\frac{q_b^2-m_{\mathrm{phys}}^2}{i\sqrt{Z_{\mathrm{pole}}}}\right]
\left[\prod_{a=1}^{r}\frac{p_a^2-m_{\mathrm{phys}}^2}{i\sqrt{Z_{\mathrm{pole}}}}\right]
\widetilde G_{r+s,\mathrm c}(q_1,\ldots,q_s,-p_1,\ldots,-p_r).
\end{aligned}
\right.
\tag{4.32}
```

The limit means extracting the simultaneous external-pole residue with the Feynman prescription before taking all external momenta on shell. Each factor removes one external propagator and its field overlap. A field normalized to unit pole residue has $`Z_{\mathrm{pole}}=1`$.


<br><br>

<a id="cross-sections-and-decay-rates"></a>
### 4.6 Cross Sections and Decay Rates

**Phase Space and State Sums**

For total final momentum $`P`$ and $`n`$ on-shell outgoing momenta $`k_j`$,

```math
\left.
d\Phi_n(P;k_1,\ldots,k_n):=(2\pi)^4\delta^{(4)}\left(P-\sum_{j=1}^{n}k_j\right)
\prod_{j=1}^{n}\frac{d^3k_j}{(2\pi)^3\,2E_{\mathbf k_j}},\qquad
E_{\mathbf k_j}=\sqrt{\mathbf k_j^2+m_j^2}.
\right.
\tag{4.33}
```

Use $`\overline{|\mathcal M|^2}`$ for the sum over unobserved final spins and internal quantum numbers, averaged over the equally populated initial states. For two unpolarized initial particles with $`N_1,N_2`$ such states,

```math
\left.
\overline{|\mathcal M|^2}:=\frac1{N_1N_2}\sum_{\text{initial, final states}}|\mathcal M|^2.
\right.
\tag{4.34}
```

The identical-particle factor is

```math
\left.
C_{\mathrm{id}}:=\prod_a\nu_a!.
\right.
\tag{4.35}
```

Here $`\nu_a`$ is the number of identical final particles of species $`a`$. Divide by $`C_{\mathrm{id}}`$ when integrating the full phase space of labeled final momenta; omit this factor if the integration region already counts each physical final configuration once. Fixed initial polarizations are not averaged.

**Cross Sections and Decay Rates**

For $`1+2\to n`$ scattering and decay of a particle of mass $`M`$ at rest,

```math
\left.
d\sigma=\frac{\overline{|\mathcal M|^2}}{4\sqrt{(p_1\cdot p_2)^2-m_1^2m_2^2}}\,\frac{d\Phi_n(p_1+p_2)}{C_{\mathrm{id}}}.
\right.
\tag{4.36}
```

For the decay,

```math
\left.
d\Gamma=\frac{\overline{|\mathcal M|^2}}{2M}\,\frac{d\Phi_n(P)}{C_{\mathrm{id}}},\qquad P=(M,\mathbf0).
\right.
\tag{4.37}
```

In the decay formula, average only over the parent's initial states if an unpolarized rate is intended. For two-body final states, use the single-particle three-momentum magnitudes $`|\mathbf p_1|`$ and $`|\mathbf k_1|`$ for the initial and final states in the center-of-mass frame:

```math
\left.
\frac{d\sigma_{2\to2}}{d\Omega}
=\frac1{64\pi^2s\,C_{\mathrm{id}}}\frac{|\mathbf k_1|}{|\mathbf p_1|}\,\overline{|\mathcal M|^2},\qquad s=(p_1+p_2)^2.
\right.
\tag{4.38}
```

For two-body decay,

```math
\left.
\frac{d\Gamma_{1\to2}}{d\Omega}
=\frac{|\mathbf k_1|}{32\pi^2M^2\,C_{\mathrm{id}}}\,\overline{|\mathcal M|^2}.
\right.
\tag{4.39}
```

Integrating over solid angle gives

```math
\left.
\Gamma_{1\to2}=\frac{|\mathbf k_1|}{8\pi M^2\,C_{\mathrm{id}}}\,\overline{|\mathcal M|^2}\qquad\text{if the squared amplitude is angle independent}.
\right.
\tag{4.40}
```

For the decay formulas, $`|\mathbf k_1|`$ is evaluated in the parent's rest frame. The solid-angle integrals use the same identical-particle counting convention as the full phase space.


<br><br>

<a id="qft-ch5"></a>
## 5. The Standard Model

<a id="yang-mills"></a>
### 5.1 Yang–Mills Theory


<a id="lie-group"></a>
#### Lie Group

```math
\left.
\begin{aligned}
U(n)&=\{A\in M_n(\mathbb C)\mid A^\dagger A=I\},\\[6pt]
SU(n)&=\{A\in M_n(\mathbb C)\mid \det A=1,\ A^\dagger A=I\}.
\end{aligned}
\right.
\tag{5.1}
```


**$`\mathfrak{u}(n)`$**

Consider the one-parameter subgroup

```math
\left.
\begin{aligned}
g(\theta)&=e^{i\theta T},\qquad \theta\in\mathbb R,\quad T\in M_n(\mathbb C),\\[6pt]
\left.\frac{d}{d\theta}g(\theta)\right|_{\theta=0}&=iT,\\[6pt]
g^\dagger(\theta)g(\theta)=I\quad\text{for all }\theta\in\mathbb R
&\Longrightarrow i(T-T^\dagger)=0
\Longrightarrow T^\dagger=T.
\end{aligned}
\right.
\tag{5.2}
```

 The Lie algebra is

```math
\left.
\mathfrak{u}(n)=\{iT\in M_n(\mathbb C)\mid T^\dagger=T\}.
\right.
\tag{5.3}
```

Hermiticity $`T^\dagger=T`$ means $`T_{jj}\in\mathbb R`$ and $`T_{kj}=T_{jk}^*`$ for $`j<k`$, i.e. $`n+2\cdot\frac{n(n-1)}{2}=n^2`$ real conditions on the $`2n^2`$ real parameters of $`M_n(\mathbb C)`$. Hence $`\dim\mathfrak{u}(n)=2n^2-n^2=n^2`$.


**$`\mathfrak{su}(n)`$**

The one-parameter subgroup and its generator are

```math
\left.
\begin{aligned}
g(\theta)&=e^{i\theta T},\qquad \theta\in\mathbb R,\quad T\in M_n(\mathbb C),\\[6pt]
\left.\frac{d}{d\theta}g(\theta)\right|_{\theta=0}&=iT.
\end{aligned}
\right.
\tag{5.4}
```


```math
\left.
0=\left.\frac{d}{d\theta}\bigl[g^\dagger(\theta)g(\theta)\bigr]\right|_{\theta=0}
=i(T-T^\dagger)
\quad\Longrightarrow\quad T^\dagger=T.
\right.
\tag{5.5}
```

We use the theorem $`\det(e^{i\theta T})=e^{i\theta\,\mathop{\rm tr}\nolimits\,T}`$, valid for any $`T\in M_n(\mathbb C)`$ and $`\theta\in\mathbb C`$.

```math
\left.
0=\left.\frac{d}{d\theta}\det g(\theta)\right|_{\theta=0}
=\left.\frac{d}{d\theta}e^{i\theta\,\mathop{\rm tr}\nolimits\,T}\right|_{\theta=0}
=i\,\mathop{\rm tr}\nolimits\,T
\quad\Longrightarrow\quad \mathop{\rm tr}\nolimits\,T=0.
\right.
\tag{5.6}
```

Thus $`T`$ is traceless and Hermitian, and the Lie algebra is

```math
\left.
\mathfrak{su}(n)=\{iT\in M_n(\mathbb C)\mid
\mathop{\rm tr}\nolimits\,T=0,\ T^\dagger=T\}.
\right.
\tag{5.7}
```

Since $`\mathop{\rm tr}\nolimits\,T=\sum_jT_{jj}\in\mathbb R`$ for Hermitian $`T`$, tracelessness $`\mathop{\rm tr}\nolimits\,T=0`$ is one further real condition. Hence $`\dim\mathfrak{su}(n)=2n^2-n^2-1=n^2-1`$.

Scalar multiplication is taken over $`\mathbb R`$ to preserve anti-Hermiticity; hence $`\mathfrak{su}(n)`$ and  $`\mathfrak{u}(n)`$ are both real Lie algebras.




<a id="ym-4"></a>
<div style="margin-left: 2em;">

$`\circ`$ Structure Constants $`f^{abc}`$

Let $`\{iT^a\}`$, with $`a=1,\ldots,n^2-1`$, be a basis of the real Lie algebra $`\mathfrak{su}(n)`$.
The structure constants $`f^{abc}`$ are defined by $`[T^a,T^b]=if^{abc}T^c`$.

**Claim.** $`f^{abc}\in\mathbb R`$.

Since the matrices $`T^a`$ are Hermitian,

```math
\left.
\begin{aligned}
([T^a,T^b])^\dagger&=-[T^a,T^b],\qquad
\mathop{\rm tr}\nolimits [T^a,T^b]=0,\\[6pt]
[T^a,T^b]&\in\mathfrak{su}(n),\\[6pt]
[T^a,T^b]&=f^{abc}(iT^c),\qquad f^{abc}\in\mathbb R.
\end{aligned}
\right.
\tag{5.8}
```

The expansion coefficients are real because $`\{iT^c\}`$ is a basis over $`\mathbb R`$.

</div>

<div style="margin-left: 2em;">

$`\circ`$ Inner Product on $`\mathfrak{su}(n)`$

For $`iT_1,iT_2\in\mathfrak{su}(n)`$, define

```math
\left.
\begin{aligned}
(\cdot,\cdot)&:\mathfrak{su}(n)\times\mathfrak{su}(n)\longrightarrow\mathbb R,\\[6pt]
(iT_1,iT_2)&:=-2\,\mathop{\rm tr}\nolimits \bigl[(iT_1)(iT_2)\bigr]\\
&=2\,\mathop{\rm tr}\nolimits (T_1T_2).
\end{aligned}
\right.
\tag{5.9}
```

**Proof** that (5.9) satisfies the axioms of an inner product



*(i) Real values.* 

Using $`T_1^\dagger=T_1`$, $`T_2^\dagger=T_2`$ and cyclicity of the trace,

```math
\left.
\begin{aligned}
\bigl[\mathop{\rm tr}\nolimits (T_1T_2)\bigr]^*
&=\mathop{\rm tr}\nolimits \bigl[(T_1T_2)^\dagger\bigr]
=\mathop{\rm tr}\nolimits (T_2^\dagger T_1^\dagger)\\
&=\mathop{\rm tr}\nolimits (T_2T_1)
=\mathop{\rm tr}\nolimits (T_1T_2),
\end{aligned}
\right.
\tag{5.10}
```

so $`(iT_1,iT_2)=2\,\mathop{\rm tr}\nolimits (T_1T_2)\in\mathbb R`$.

*(ii) Symmetry.* 

By cyclicity of the trace,

```math
\left.
\begin{aligned}
(iT_1,iT_2)&=2\,\mathop{\rm tr}\nolimits (T_1T_2)\\
&=2\,\mathop{\rm tr}\nolimits (T_2T_1)=(iT_2,iT_1).
\end{aligned}
\right.
\tag{5.11}
```

*(iii) Bilinearity.* 

For $`a,b\in\mathbb R`$, $`a\,iT_1+b\,iT_2=i(aT_1+bT_2)`$, 
and linearity of the trace gives $`(a\,iT_1+b\,iT_2,\,iT_3)=2\,\mathop{\rm tr}\nolimits \bigl[(aT_1+bT_2)T_3\bigr]=a\,(iT_1,iT_3)+b\,(iT_2,iT_3)`$. By (ii), the form is also linear in its second argument.

*(iv) Positive definiteness.* Using $`T=T^\dagger`$,

```math
\left.
\begin{aligned}
(iT,iT)&=2\,\mathop{\rm tr}\nolimits (T^2)=2\,\mathop{\rm tr}\nolimits (T^\dagger T)\\
&=2\sum_{j,k}|T_{jk}|^2\ge0.
\end{aligned}
\right.
\tag{5.12}
```

Equality holds if and only if $`T_{jk}=0`$ for all $`j,k`$, i.e. $`iT=0`$. $`\square`$

</div>

<a id="ym-orthonormal"></a>
<div style="margin-left: 2em;">

$`\circ`$ Orthonormal Basis of $`\mathfrak{su}(n)`$ and Total Antisymmetry of $`f^{abc}`$

Since (5.9) is an inner product on $`\mathfrak{su}(n)`$, we may choose an orthonormal basis $`\{iT^a\}`$ satisfying $`(iT^a,iT^b)=\delta^{ab}`$. Equivalently,

```math
\left.
\mathop{\rm tr}\nolimits (T^aT^b)=\frac12\delta^{ab}.
\right.
\tag{5.13}
```

**Total antisymmetry.** With this normalization and cyclicity of the trace, we obtain

```math
\left.
\begin{aligned}
\mathop{\rm tr}\nolimits ([T^a,T^b]T^c)&=\frac{i}{2}f^{abc},\\
f^{abc}&=-2i\,\mathop{\rm tr}\nolimits ([T^a,T^b]T^c),\\
f^{bac}&=-f^{abc},\\
f^{acb}
&=-2i\,\mathop{\rm tr}\nolimits (T^aT^cT^b-T^cT^aT^b)\\
&=-2i\,\mathop{\rm tr}\nolimits (T^bT^aT^c-T^aT^bT^c)
=-f^{abc}.
\end{aligned}
\right.
\tag{5.14}
```

```math
\left.
f^{abc}=f^{[abc]}\in\mathbb R
\right.
\tag{5.15}
```

</div>

<br><br>

<a id="ym-5"></a>
<a id="local-gauge-symmetry"></a>
#### Local Gauge Symmetry

Fiber bundles provide a useful geometric picture of fields in Yang–Mills theory.
In this picture, an internal space is a fiber which is attached to each spacetime point, and the field takes its value in that fiber.
This makes an additional freedom explicit: we may choose a basis in each fiber,
and this choice can vary from point to point.
It is this local freedom of choice that leads to the  gauge symmetry.

Building on this idea, we now develop the framework of gauge theory below.

The field operator is defined as

```math
\left.
\Psi(x):=\begin{pmatrix}
\psi_1(x)\\
\vdots\\
\psi_n(x)
\end{pmatrix},
\right.
\tag{5.16}
```

where each $`\psi_J`$ is a Dirac spinor and $`J=1,\ldots,n`$ is the index of the internal space, e.g. color, generation.

Define the Dirac adjoint by

```math
\left.
\begin{aligned}
\bar\Psi(x)&:=\bigl(\bar\psi_1(x),\ldots,\bar\psi_n(x)\bigr),\\[6pt]
\bar\psi_J(x)&:=\psi_J^\dagger(x)\gamma^0.
\end{aligned}
\right.
\tag{5.17}
```

The Lagrangian density contains the kinetic term

```math
\left.
\mathcal L\supset\bar\Psi\,i\gamma^\mu I_n\partial_\mu\Psi=\sum_{J=1}^{n}\bar\psi_J\,i\gamma^\mu\partial_\mu\psi_J.
\right.
\tag{5.18}
```



Let $`R`$ be the representation of $`SU(n)`$ on the internal space. Let $`g_{\mathrm{YM}}`$ be the coupling and $`R(\theta)`$ the representation of the local group element.

To compare fields in different internal spaces, we need to establish a relation between these internal spaces.

- **Wilson line**: for a path $`C:[0,1]\to\mathbb R^4`$ from $`C(0)=x`$ to $`C(1)=y`$, the Wilson line along $`C`$ maps the internal space at $`x`$ to that at $`y`$:

```math
\left.
W_C(y,x):=\mathcal P\exp\Bigl(ig_{\mathrm{YM}}\int_0^1ds\,\dot C^\mu(s)A_\mu\bigl(C(s)\bigr)\Bigr),
\right.
\tag{5.19}
```

where $`A_\mu:=A_\mu^aT^a`$, with $`A_\mu^a`$ real and $`T^a`$ the generators in the representation $`R`$, is the connection and $`\dot C^\mu:=dC^\mu/ds`$. In general, $`W_C(y,x)`$ depends on the path $`C`$, not only on its endpoints $`x`$ and $`y`$.

The path-ordered exponential is defined as $`\mathcal T\exp`$ in (2.12)–(2.13) with $`\tau\to s`$ and $`-i\hat H_S(\tau)\to ig_{\mathrm{YM}}\dot C^\mu(s)A_\mu(C(s))`$, so $`\mathcal P`$ puts factors with larger $`s`$ to the left.

Thus $`W_C(y,x)\Psi(x)`$ lies in the internal space at $`y`$, so under a gauge transformation we require it to transform like $`\Psi(y)`$:

```math
\left.
W_C(y,x)\Psi(x)\to R\bigl(\theta(y)\bigr)\,W_C(y,x)\Psi(x).
\right.
\tag{5.20}
```

Since $`\Psi(x)\to R\bigl(\theta(x)\bigr)\Psi(x)`$, the Wilson line must transform as

```math
\left.
W_C(y,x)\to R\bigl(\theta(y)\bigr)\,W_C(y,x)\,R\bigl(\theta(x)\bigr)^{-1}.
\right.
\tag{5.21}
```

- **Covariant derivative on fields in the representation $`R`$**: $`D_\mu:=\partial_\mu-ig_{\mathrm{YM}}A_\mu`$.

Under a gauge transformation, the covariant derivative transforms as

```math
\left.
D_\mu\Psi\to R(\theta)\,D_\mu\Psi,\qquad\text{i.e.}\qquad D_\mu\to R(\theta)\,D_\mu\,R(\theta)^{-1}.
\right.
\tag{5.22}
```

**Proof.** For an infinitesimal displacement $`\delta x^\mu`$ and the straight path $`C(s):=x+s\,\delta x`$, to first order in $`\delta x`$, (5.19) gives

```math
\left.
\begin{aligned}
W_C(x+\delta x,x)&=I_n+ig_{\mathrm{YM}}\,\delta x^\mu A_\mu(x),\\
\delta x^\mu D_\mu\Psi(x)&=\Psi(x+\delta x)-W_C(x+\delta x,x)\Psi(x).
\end{aligned}
\right.
\tag{5.23}
```

By (5.20), both terms on the right of the second line are multiplied by $`R(\theta(x+\delta x))=R(\theta(x))+O(\delta x)`$ under a gauge transformation, so $`\delta x^\mu D_\mu\Psi(x)\to R(\theta(x))\,\delta x^\mu D_\mu\Psi(x)`$ to first order. 
Since $`\delta x^\mu`$ is arbitrary, (5.22) follows. $`\square`$

Then, by (5.22), $`A_\mu`$ must transform as

```math
\left.
A_\mu\to R(\theta)\,A_\mu\,R(\theta)^{-1}-\frac{i}{g_{\mathrm{YM}}}\bigl(\partial_\mu R(\theta)\bigr)R(\theta)^{-1}.
\right.
\tag{5.24}
```

- **Field strength**: $`[D_\mu,D_\nu]=:-ig_{\mathrm{YM}}F_{\mu\nu}`$.

With $`F_{\mu\nu}=:F_{\mu\nu}^aT^a`$, this gives

```math
\left.
\begin{aligned}
F_{\mu\nu}&=\partial_\mu A_\nu-\partial_\nu A_\mu-ig_{\mathrm{YM}}[A_\mu,A_\nu],\\
F_{\mu\nu}^a&=\partial_\mu A_\nu^a-\partial_\nu A_\mu^a+g_{\mathrm{YM}}f^{abc}A_\mu^bA_\nu^c.
\end{aligned}
\right.
\tag{5.25}
```

Under a gauge transformation, the field strength transforms as

```math
\left.
F_{\mu\nu}\to R(\theta)\,F_{\mu\nu}\,R(\theta)^{-1}.
\right.
\tag{5.26}
```

**Proof.** By (5.22), $`[D_\mu,D_\nu]\to R(\theta)\,[D_\mu,D_\nu]\,R(\theta)^{-1}`$, and $`[D_\mu,D_\nu]=-ig_{\mathrm{YM}}F_{\mu\nu}`$. $`\square`$

 



Including the gauge field, a gauge-invariant extension of the kinetic term (5.18) is

```math
\left.
\mathcal L\supset\bar\Psi\,i\gamma^\mu D_\mu\Psi-\frac14F_{\mu\nu}^aF^{a\mu\nu}.
\right.
\tag{5.27}
```


- **Covariant derivative on adjoint fields**: for a matrix-valued field $`X`$ with $`X\to R(\theta)\,X\,R(\theta)^{-1}`$, such as $`F_{\mu\nu}`$, $`D_\mu X:=\partial_\mu X-ig_{\mathrm{YM}}[A_\mu,X]`$.

- **Equations of motion**: using the definitions above and $`j^\nu:=(\bar\Psi\gamma^\nu T^a\Psi)T^a`$, the field equations of (5.27) are

```math
\left.
\begin{aligned}
i\gamma^\mu D_\mu\Psi&=0,\\
D_\mu F^{\mu\nu}&=-g_{\mathrm{YM}}j^\nu.
\end{aligned}
\right.
\tag{5.28}
```

In addition, $`F_{\mu\nu}`$ satisfies the Bianchi identity $`D_\mu F_{\nu\rho}+D_\nu F_{\rho\mu}+D_\rho F_{\mu\nu}=0`$.

<br><br>

<a id="higgs-boson"></a>
### 5.2 Higgs Boson

<a id="higgs-mechanism"></a>
<a id="higgs-lagrangian"></a>
#### General Higgs Lagrangian

Let $`\Phi:=(\phi_1,\ldots,\phi_n)^T`$ be a multiplet of complex scalar fields. 

For $`\mu_H^2\in\mathbb R`$ and $`\lambda_H>0`$, the Higgs Lagrangian is

```math
\left.
\begin{aligned}
\mathcal L_{\mathrm{Higgs}}&=(\partial_\mu\Phi)^\dagger\partial^\mu\Phi-V(\Phi),\\
V(\Phi)&=-\mu_H^2\,\Phi^\dagger\Phi+\lambda_H(\Phi^\dagger\Phi)^2 .
\end{aligned}
\right.
\tag{5.29}
```

The Lagrangian (5.29) depends on $`\Phi`$ only through $`\Phi^\dagger\Phi`$ and $`(\partial_\mu\Phi)^\dagger\partial^\mu\Phi`$. 

For a global gauge transformation $`U\in U(n)`$,

```math
\left.
\begin{aligned}
\Phi'&=U\,\Phi,\\
\Phi'^\dagger\Phi'&=\Phi^\dagger U^\dagger U\,\Phi=\Phi^\dagger\Phi,\\
(\partial_\mu\Phi')^\dagger\partial^\mu\Phi'&=(\partial_\mu\Phi)^\dagger U^\dagger U\,\partial^\mu\Phi=(\partial_\mu\Phi)^\dagger\partial^\mu\Phi,
\end{aligned}
\right.
\tag{5.30}
```

so $`\mathcal L_{\mathrm{Higgs}}`$ is invariant under global $`U(n)`$ transformations.










 - **Spontaneous Symmetry Breaking: Nonzero Vacuum Expectation Value**

The classical vacuum is the field configuration of minimum energy.

 The energy density of (5.29) is

```math
\left.
\mathcal H=(\partial_0\Phi)^\dagger\partial_0\Phi+\sum_{i=1}^3(\partial_i\Phi)^\dagger\partial_i\Phi+V(\Phi).
\right.
\tag{5.31}
```

The first two terms are nonnegative, so the classical vacuum is a constant $`\Phi=\Phi_0`$ minimizing $`V`$. 



Since $`\partial V/\partial(\Phi^\dagger\Phi)=-\mu_H^2+2\lambda_H\Phi^\dagger\Phi`$ and $`\Phi^\dagger\Phi\ge0`$,

```math
\left.
\begin{aligned}
\mu_H^2\le0:&\quad\Phi_0=0,\\
\mu_H^2>0:&\quad\Phi_0^\dagger\Phi_0=\frac{v_{\mathrm{SM}}^2}{2},\qquad
v_{\mathrm{SM}}:=\sqrt{\frac{\mu_H^2}{\lambda_H}}.
\end{aligned}
\right.
\tag{5.32}
```

At the symmetry-breaking minimum,

```math
\left.
V(\Phi_0)=-\frac{\lambda_Hv_{\mathrm{SM}}^4}{4}.
\right.
\tag{5.33}
```


For $`\mu_H^2\le0`$ the vacuum $`\Phi_0=0`$ is invariant under all of $`U(n)`$. 

From now on $`\mu_H^2>0`$: the vacua form the sphere $`\Phi_0^\dagger\Phi_0=v_{\mathrm{SM}}^2/2`$ in $`\mathbb C^n`$, and $`\Phi=0`$ is a local maximum of $`V`$.  
These vacua are degenerate. This degeneracy is called a symmetry-enforced vacuum degeneracy, as opposed to an accidental degeneracy, in which two vacua have the same energy but no symmetry protects this equality.

Physically, however, the vacuum must be unique, so in the mathematical description a physical vacuum has to be chosen by hand. We choose

```math
\left.
\Phi_0:=\frac1{\sqrt2}\begin{pmatrix}0\\\vdots\\0\\v_{\mathrm{SM}}\end{pmatrix}
\right.
\tag{5.34}
```

and from now on $`\Phi_0`$ denotes this vacuum.

This choice is arbitrary: any point of the sphere could serve as the physical vacuum.

If the degeneracy is symmetry-enforced, choosing the physical vacuum by hand breaks that symmetry: not all symmetries of the Lagrangian are symmetries of the physical vacuum. Here $`\mathcal L_{\mathrm{Higgs}}`$ is invariant under all of $`U(n)`$, but $`\Phi_0`$ is not. This is spontaneous symmetry breaking. 
 
 A symmetry transformation of the Lagrangian is unbroken if it leaves the physical vacuum invariant, and broken otherwise.


Broken generators are denoted $`G`$, and unbroken ones are still denoted $`T`$:

```math
\left.
\begin{aligned}
T\Phi_0&=0\qquad(\text{unbroken}),\\
G\Phi_0&\neq0\qquad(\text{broken}).
\end{aligned}
\right.
\tag{5.35}
```

The $`iT`$ with $`T`$ unbroken form a representation of $`\mathfrak u(n-1)`$, so in $`\mathop{\rm tr}\nolimits\,`$-orthonormal bases,

```math
\left.
\begin{aligned}
G^a\Phi_0&\neq0,\qquad a=1,\ldots,2n-1,\\
T^a\Phi_0&=0,\qquad a=2n,\ldots,n^2.
\end{aligned}
\right.
\tag{5.36}
```

Choose the normalization

```math
\left.
\mathop{\rm tr}\nolimits (G^aG^b)=\mathop{\rm tr}\nolimits (T^aT^b)=\frac12\delta^{ab},\qquad\mathop{\rm tr}\nolimits (G^aT^b)=0 .
\right.
\tag{5.37}
```





Parametrize the $`2n`$ real fields of $`\Phi`$ by the Higgs field $`h`$ and $`\phi'^a`$, $`a=1,\ldots,2n-1`$, along the broken generators:

```math
\left.
\begin{aligned}
\Phi&=\frac1{\sqrt2}\,e^{i\phi'^a(x)G^a}\begin{pmatrix}0\\\vdots\\0\\v_{\mathrm{SM}}+h\end{pmatrix} .
\end{aligned}
\right.
\tag{5.38}
```

<a id="higgs-mechanism-masses"></a>
**Higgs Mechanism**

Gauge the $`U(n)`$ symmetry (5.30) with the generators $`T^a`$, $`a=1,\ldots,n^2`$, of (5.36) (with $`T^a:=G^a`$ for $`a\le2n-1`$), gauge fields $`A_\mu^a`$, and coupling $`g_{\mathrm{YM}}`$ as in (5.22)–(5.24). Replacing $`\partial_\mu`$ by $`D_\mu`$ in (5.29) and adding the gauge kinetic term of (5.27),

```math
\left.
\mathcal L=(D_\mu\Phi)^\dagger D^\mu\Phi-V(\Phi)-\frac14F_{\mu\nu}^aF^{a\mu\nu}.
\right.
\tag{5.39}
```

The covariant derivative is

```math
\left.
D_\mu\Phi=\partial_\mu\Phi-ig_{\mathrm{YM}}A_\mu\Phi,\qquad A_\mu:=A_\mu^aT^a .
\right.
\tag{5.40}
```


Substitute the parametrization (5.38) into (5.39), written as $`\Phi=(1+h/v_{\mathrm{SM}})\,U(\phi')\Phi_0`$ with $`U(\phi'):=e^{i\phi'^aG^a}`$. With $`\mu_H^2=\lambda_Hv_{\mathrm{SM}}^2`$ from (5.32) and $`U(\phi')^\dagger U(\phi')=I_n`$, the potential depends only on $`h`$:

```math
\left.
\begin{aligned}
\Phi^\dagger\Phi&=\frac{(v_{\mathrm{SM}}+h)^2}2,\\
V&=\lambda_H\Bigl(\Phi^\dagger\Phi-\frac{v_{\mathrm{SM}}^2}2\Bigr)^2-\frac{\lambda_Hv_{\mathrm{SM}}^4}4\\
&=\lambda_Hv_{\mathrm{SM}}^2h^2+\lambda_Hv_{\mathrm{SM}}\,h^3+\frac{\lambda_H}4h^4-\frac{\lambda_Hv_{\mathrm{SM}}^4}4 .
\end{aligned}
\right.
\tag{5.41}
```

For the kinetic term, use $`\partial_\mu U(\phi')=U(\phi')\,U(\phi')^\dagger\partial_\mu U(\phi')`$. Since $`(\partial_\mu U(\phi')^\dagger)U(\phi')=-U(\phi')^\dagger\partial_\mu U(\phi')`$, $`A^{U(\phi')}_\mu`$ is Hermitian, so $`\Phi_0^\dagger A^{U(\phi')}_\mu\Phi_0`$ is real and the cross terms in $`(D_\mu\Phi)^\dagger D^\mu\Phi`$ cancel. With $`\Phi_0^\dagger\Phi_0=v_{\mathrm{SM}}^2/2`$,

```math
\left.
\begin{aligned}
D_\mu\Phi&=\frac{\partial_\mu h}{v_{\mathrm{SM}}}\,U(\phi')\Phi_0+\Bigl(1+\frac h{v_{\mathrm{SM}}}\Bigr)\bigl(\partial_\mu U(\phi')-ig_{\mathrm{YM}}A_\mu U(\phi')\bigr)\Phi_0\\
&=\frac{\partial_\mu h}{v_{\mathrm{SM}}}\,U(\phi')\Phi_0-ig_{\mathrm{YM}}\Bigl(1+\frac h{v_{\mathrm{SM}}}\Bigr)U(\phi')A^{U(\phi')}_\mu\Phi_0.
\end{aligned}
\right.
\tag{5.42}
```

Here the transformed gauge field is

```math
\left.
A^{U(\phi')}_\mu:=U(\phi')^\dagger A_\mu U(\phi')+\frac i{g_{\mathrm{YM}}}U(\phi')^\dagger\partial_\mu U(\phi').
\right.
\tag{5.43}
```

The scalar kinetic term becomes

```math
\left.
\begin{aligned}
(D_\mu\Phi)^\dagger D^\mu\Phi&=\frac12\partial_\mu h\,\partial^\mu h\\
&\quad+\Bigl(1+\frac h{v_{\mathrm{SM}}}\Bigr)^2g_{\mathrm{YM}}^2\,\Phi_0^\dagger A^{U(\phi')}_\mu A^{U(\phi')\mu}\Phi_0 .
\end{aligned}
\right.
\tag{5.44}
```

Substituting (5.41) and (5.44) into (5.39),

```math
\left.
\begin{aligned}
\mathcal L={}&\frac12\partial_\mu h\,\partial^\mu h-\frac12m_h^2h^2\\
&-\lambda_Hv_{\mathrm{SM}}\,h^3-\frac{\lambda_H}4h^4+\frac{\lambda_Hv_{\mathrm{SM}}^4}4\\
&+\Bigl(1+\frac h{v_{\mathrm{SM}}}\Bigr)^2g_{\mathrm{YM}}^2\,\Phi_0^\dagger A^{U(\phi')}_\mu A^{U(\phi')\mu}\Phi_0\\
&-\frac14F_{\mu\nu}^aF^{a\mu\nu}.
\end{aligned}
\right.
\tag{5.45}
```

The Higgs mass is

```math
\left.
m_h^2={}2\lambda_Hv_{\mathrm{SM}}^2=2\mu_H^2 .
\right.
\tag{5.46}
```

Define the field $`A'_\mu`$ and its field strength by

```math
\left.
\begin{aligned}
A'_\mu&:=A^{U(\phi')}_\mu=U(\phi')^\dagger A_\mu U(\phi')+\frac i{g_{\mathrm{YM}}}U(\phi')^\dagger\partial_\mu U(\phi'),\\
F'_{\mu\nu}&:=\partial_\mu A'_\nu-\partial_\nu A'_\mu-ig_{\mathrm{YM}}[A'_\mu,A'_\nu]=U(\phi')^\dagger F_{\mu\nu}U(\phi') .
\end{aligned}
\right.
\tag{5.47}
```

Changing the field variables $`(\Phi,A_\mu)\to(h,\phi'^a,A'_\mu)`$ by (5.38) and (5.47), (5.45) becomes

```math
\left.
\begin{aligned}
\mathcal L={}&\frac12\partial_\mu h\,\partial^\mu h-\frac12m_h^2h^2\\
&-\lambda_Hv_{\mathrm{SM}}\,h^3-\frac{\lambda_H}4h^4+\frac{\lambda_Hv_{\mathrm{SM}}^4}4\\
&+\Bigl(1+\frac h{v_{\mathrm{SM}}}\Bigr)^2g_{\mathrm{YM}}^2\,\Phi_0^\dagger A'_\mu A'^\mu\Phi_0\\
&-\frac14F'^a_{\mu\nu}F'^{a\mu\nu} .
\end{aligned}
\right.
\tag{5.48}
```

With $`A'_\mu=A'^a_\mu T^a`$,  and $`T^a\Phi_0=0`$ for $`a\ge2n`$,

```math
\left.
\begin{aligned}
\mathcal L={}&\frac12\partial_\mu h\,\partial^\mu h-\frac12m_h^2h^2\\
&-\lambda_Hv_{\mathrm{SM}}\,h^3-\frac{\lambda_H}4h^4+\frac{\lambda_Hv_{\mathrm{SM}}^4}4\\
&+\frac12\Bigl(1+\frac h{v_{\mathrm{SM}}}\Bigr)^2\sum_{a,b=1}^{2n-1}(M^2)^{ab}A'^a_\mu A'^{b\mu}\\
&-\frac14F'^a_{\mu\nu}F'^{a\mu\nu}.
\end{aligned}
\right.
\tag{5.49}
```

The gauge-boson mass matrix is

```math
\left.
(M^2)^{ab}:={}g_{\mathrm{YM}}^2\,\Phi_0^\dagger\{G^a,G^b\}\Phi_0.
\right.
\tag{5.50}
```



<br><br>

<a id="sm-fermions"></a>
### 5.3 Fermions and Bosons in the Standard Model

<a id="sm-fermions-and-higgs"></a>

| | Generation $`\alpha`$ | $`SU(2)_L`$ $`i`$ | Color $`c`$ |
|:---:|:---:|:---:|:---:|
| $`(\ell_L)_{\alpha i}`$ | $`1,2,3`$ | $`1,2`$ | $`1`$ |
| $`(E_R)_\alpha`$ | $`1,2,3`$ | $`1`$ | $`1`$ |
| $`(Q_L)_{\alpha ic}`$ | $`1,2,3`$ | $`1,2`$ | $`1,2,3`$ |
| $`(u_R)_{\alpha c}`$ | $`1,2,3`$ | $`1`$ | $`1,2,3`$ |
| $`(d_R)_{\alpha c}`$ | $`1,2,3`$ | $`1`$ | $`1,2,3`$ |
| $`H_i`$ | $`1`$ | $`1,2`$ | $`1`$ |

The index of a singlet (entry $`1`$) is not written explicitly.

<br><br>

<a id="gauge-index-basis"></a>
#### Basis of the Gauge-Index Space

The gauge-index space consists of the adjoint index $`a`$ of the gauge fields and the gauge indices of the fermions and the Higgs field, the indices $`i`$ and $`c`$ of the table.

Consider first the general setting of [Section 5.1](#yang-mills), with the multiplet $`\Psi`$ and the single coupling $`g_{\mathrm{YM}}`$, and leave the form of the generators $`T^a`$ and of the structure constants in $`[T^a,T^b]=if^{abc}T^c`$ unspecified. By (5.25) and (5.27),

```math
\left.
\mathcal L\supset\bar\Psi\,i\gamma^\mu\bigl(\partial_\mu-ig_{\mathrm{YM}}A_\mu^aT^a\bigr)\Psi
-\tfrac14 F_{\mu\nu}^aF^{a\mu\nu}.
\right.
\tag{5.51}
```

The field strength is

```math
\left.
F_{\mu\nu}^a=\partial_\mu A_\nu^a-\partial_\nu A_\mu^a
+g_{\mathrm{YM}}f^{abc}A_\mu^bA_\nu^c .
\right.
\tag{5.52}
```

- **Gauge-index rotation**: with a constant real orthogonal matrix $`O`$ on the adjoint index and a constant unitary matrix $`S`$ on the gauge indices of $`\Psi`$, acting as the identity on its other indices,

```math
\left.
A_\mu^a\to O^{ab}A_\mu^b,\qquad \Psi\to S\Psi .
\right.
\tag{5.53}
```

Since $`O`$ is orthogonal and $`S`$ is unitary, the terms of (5.51)–(5.52) without $`T^a`$ and $`f^{abc}`$ keep their form. 

Replacing the fields in (5.51)–(5.52) as in (5.53),

```math
\left.
\mathcal L\supset\bar\Psi\,i\gamma^\mu\bigl(\partial_\mu-ig_{\mathrm{YM}}A_\mu^a\,O^{ba}S^\dagger T^bS\bigr)\Psi
-\tfrac14 F_{\mu\nu}^aF^{a\mu\nu}.
\right.
\tag{5.54}
```

In this basis the field strength is

```math
\left.
F_{\mu\nu}^a=\partial_\mu A_\nu^a-\partial_\nu A_\mu^a
+g_{\mathrm{YM}}\,O^{da}O^{eb}O^{fc}f^{def}A_\mu^bA_\nu^c ,
\right.
\tag{5.55}
```

where $`F_{\mu\nu}^a`$ of (5.52) has become $`O^{ab}F_{\mu\nu}^b`$, with $`F_{\mu\nu}^b`$ as in (5.55), so that the factors of $`O`$ cancel in $`F_{\mu\nu}^aF^{a\mu\nu}`$. Comparing (5.54)–(5.55) with (5.51)–(5.52), the Lagrangian keeps its form, with the generators and the structure constants replaced by

```math
\left.
T^a\to O^{ba}S^\dagger T^bS,\qquad f^{abc}\to O^{da}O^{eb}O^{fc}f^{def},
\right.
\tag{5.56}
```

which satisfy the same relation $`[T^a,T^b]=if^{abc}T^c`$. The rotation $`O`$ changes both the structure constants and the generators, while $`S`$ changes only the generators. Hence the form of the structure constants and of the generators fixes the basis of the gauge-index space, up to the rotations that leave them unchanged. The same comparison applies to the scalar multiplet $`\Phi`$ of (5.39)–(5.40).

In the Standard Model the rotation (5.53) acts on the adjoint index of each of the three gauge factors and on the indices $`i`$ and $`c`$ of each field of the table. The basis of the gauge-index space is fixed by the following structure constants and generators.

**Structure Constants**

Choose the structure constants of the three gauge factors as follows.

- **Structure constants of $`SU(3)_c`$**: up to the antisymmetry (5.15), the nonzero structure constants in $`[T_c^a,T_c^b]=if^{abc}T_c^c`$ are

```math
\left.
\begin{aligned}
f^{123}&=1,\\[4pt]
f^{147}=f^{246}=f^{257}=f^{345}&=\tfrac12,\qquad
f^{156}=f^{367}=-\tfrac12,\\[4pt]
f^{458}=f^{678}&=\tfrac{\sqrt3}{2}.
\end{aligned}
\right.
\tag{5.57}
```

- **Structure constants of $`SU(2)_L`$**: $`f^{abc}=\epsilon^{abc}`$ in $`[T_L^a,T_L^b]=if^{abc}T_L^c`$.

- **Structure constants of $`U(1)_Y`$**: all vanish, since the group is abelian; the generator $`Y`$ is fixed only by the hypercharges below.

**Form of the Generators**

Choose the generator matrices on the Standard Model fields as follows.

- **Generators of $`SU(3)_c`$**: $`T_c^a=\frac{\lambda^a}2`$ on the color index $`c`$, where the Gell-Mann matrices $`\lambda^a`$ ($`a=1,\ldots,8`$) are

```math
\left.
\begin{aligned}
\lambda^1&=\begin{pmatrix}0&1&0\\1&0&0\\0&0&0\end{pmatrix},&
\lambda^2&=\begin{pmatrix}0&-i&0\\i&0&0\\0&0&0\end{pmatrix},&
\lambda^3&=\begin{pmatrix}1&0&0\\0&-1&0\\0&0&0\end{pmatrix},\\[6pt]
\lambda^4&=\begin{pmatrix}0&0&1\\0&0&0\\1&0&0\end{pmatrix},&
\lambda^5&=\begin{pmatrix}0&0&-i\\0&0&0\\i&0&0\end{pmatrix},&
\lambda^6&=\begin{pmatrix}0&0&0\\0&0&1\\0&1&0\end{pmatrix},\\[6pt]
\lambda^7&=\begin{pmatrix}0&0&0\\0&0&-i\\0&i&0\end{pmatrix},&
\lambda^8&=\frac1{\sqrt3}\begin{pmatrix}1&0&0\\0&1&0\\0&0&-2\end{pmatrix},
\end{aligned}
\right.
\tag{5.58}
```

which satisfy $`[T_c^a,T_c^b]=if^{abc}T_c^c`$ with the structure constants (5.57).

- **Generators of $`SU(2)_L`$**: $`T_L^a=\frac{\sigma^a}2`$ on the index $`i`$, where the Pauli matrices $`\sigma^a`$ ($`a=1,2,3`$) are

```math
\left.
\sigma^1=\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad
\sigma^2=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\qquad
\sigma^3=\begin{pmatrix}1&0\\0&-1\end{pmatrix},
\right.
\tag{5.59}
```

so that $`[T_L^a,T_L^b]=i\epsilon^{abc}T_L^c`$.

- **Generator of $`U(1)_Y`$**: the hypercharge $`Y`$ are

| | $`\ell_L`$ | $`E_R`$ | $`Q_L`$ | $`u_R`$ | $`d_R`$ | $`H`$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $`Y`$ | $`-\frac12`$ | $`-1`$ | $`\frac16`$ | $`\frac23`$ | $`-\frac13`$ | $`\frac12`$ |

- **Generators on the fields**: on the fields of the table, the generators of $`SU(3)_c`$, $`SU(2)_L`$ and $`U(1)_Y`$ are

```math
\left.
\begin{aligned}
\ell_L&:\quad T_c^a=I_i\otimes0\otimes I_\alpha, &
T_L^a&=\frac{\sigma^a}{2}\otimes I_c\otimes I_\alpha, &
Y&=-\frac12\,I_i\otimes I_c\otimes I_\alpha,\\
E_R&:\quad T_c^a=I_i\otimes0\otimes I_\alpha, &
T_L^a&=0\otimes I_c\otimes I_\alpha, &
Y&=-I_i\otimes I_c\otimes I_\alpha,\\
Q_L&:\quad T_c^a=I_i\otimes\frac{\lambda^a}{2}\otimes I_\alpha, &
T_L^a&=\frac{\sigma^a}{2}\otimes I_c\otimes I_\alpha, &
Y&=\frac16\,I_i\otimes I_c\otimes I_\alpha,\\
u_R&:\quad T_c^a=I_i\otimes\frac{\lambda^a}{2}\otimes I_\alpha, &
T_L^a&=0\otimes I_c\otimes I_\alpha, &
Y&=\frac23\,I_i\otimes I_c\otimes I_\alpha,\\
d_R&:\quad T_c^a=I_i\otimes\frac{\lambda^a}{2}\otimes I_\alpha, &
T_L^a&=0\otimes I_c\otimes I_\alpha, &
Y&=-\frac13\,I_i\otimes I_c\otimes I_\alpha,\\
H&:\quad T_c^a=I_i\otimes0\otimes I_\alpha, &
T_L^a&=\frac{\sigma^a}{2}\otimes I_c\otimes I_\alpha, &
Y&=\frac12\,I_i\otimes I_c\otimes I_\alpha,
\end{aligned}
\right.
\tag{5.60}
```

where $`I_i`$, $`I_c`$, $`I_\alpha`$ are the identities on the indices $`i`$, $`c`$, $`\alpha`$ (the number $`1`$ on a singlet), and $`0`$ is the generator on a singlet.

- **Names of the components**: the basis fixed above is a particular basis, and its elements are given names.
  - On the index $`i`$, the basis elements $`i=1,2`$, on which $`T_L^3=+\frac12,-\frac12`$, are named $`i=\nu,l`$ (neutrino, charged lepton) on $`\ell_L`$ and $`i=u,d`$ (up-type, down-type quark) on $`Q_L`$, so that $`\ell_L=(\nu_L,l_L)^T`$ and $`Q_L=(u_L,d_L)^T`$.
  - On the index $`c`$, the basis elements $`c=1,2,3`$, the rows and columns of the $`\lambda^a`$, are named $`c=r,b,g`$.

<br>

Conversely, these structure constants and generators fix the basis only up to the rotations that leave all of them unchanged. These are the gauge transformations with constant parameters, which rotate the gauge fields as in (5.24) and leave the Lagrangian invariant, combined with a constant phase of each field: by Schur's lemma, a rotation of a field that commutes with all its generators is a phase, since each field of the table is irreducible in its gauge indices.

The signs of the couplings remain to be fixed, and the names above fix the direction of the vacuum expectation value of $`H`$.

- **Signs of the couplings**: $`g_s,g_2,g_1>0`$ in the covariant derivative

```math
\left.
D_\mu=\partial_\mu-ig_sA_\mu^aT_c^a-ig_2W_\mu^aT_L^a-ig_1YB_\mu .
\right.
\tag{5.61}
```

- **Vacuum expectation value of $`H`$**: the Yukawa terms (5.64) give a mass to the combination $`\langle H\rangle^\dagger\ell_L`$, so the neutrino $`\nu_L`$ is massless only if $`\langle H\rangle`$ lies along $`i=2`$. Choosing this component to be real and positive,

```math
\left.
\langle H\rangle=\frac1{\sqrt2}\begin{pmatrix}0\\v_{\mathrm{SM}}\end{pmatrix},\qquad v_{\mathrm{SM}}>0,
\right.
\tag{5.62}
```

which is $`\Phi_0`$ of (5.34) with $`n=2`$.

the mass matrix of (5.50) in the basis $`(W'^1_\mu,W'^2_\mu,W'^3_\mu,B'_\mu)`$ is

```math
\left.
M^2=\frac{v_{\mathrm{SM}}^2}4\begin{pmatrix}g_2^2&0&0&0\\0&g_2^2&0&0\\0&0&g_2^2&-g_1g_2\\0&0&-g_1g_2&g_1^2\end{pmatrix}.
\right.
\tag{5.63}
```

The Standard Model gauge-boson mass eigenstates are given in (5.86) of [Section 5.4](#electroweak-theory).

<br><br>

<a id="generation-index-basis"></a>
#### Basis of the Generation-Index Space

The generation-index space is the space of the generation index $`\alpha`$ of the table.

<a id="field-redefinitions-and-flavor"></a>
**Generation Transformations**

Besides the gauge interactions in the covariant derivative (5.61), the Lagrangian density contains the Yukawa terms, whose couplings $`Y_l,Y_d,Y_u`$ are complex $`3\times3`$ matrices carrying only the generation indices:

```math
\left.
\begin{gathered}
\begin{aligned}
\mathcal L\supset{}&-\overline{(\ell_L)_\alpha}(Y_l)_{\alpha\beta}H(E_R)_\beta-\overline{(E_R)_\beta}(Y_l)^*_{\alpha\beta}H^\dagger(\ell_L)_\alpha\\
&-\overline{(Q_L)_\alpha}(Y_d)_{\alpha\beta}H(d_R)_\beta-\overline{(d_R)_\beta}(Y_d)^*_{\alpha\beta}H^\dagger(Q_L)_\alpha\\
&-\overline{(Q_L)_\alpha}(Y_u)_{\alpha\beta}H^c(u_R)_\beta-\overline{(u_R)_\beta}(Y_u)^*_{\alpha\beta}(H^c)^\dagger(Q_L)_\alpha,
\end{aligned}\\[6pt]
H^c:=i\sigma^2H^*=\begin{pmatrix}0&1\\-1&0\end{pmatrix}\begin{pmatrix}H_1^*\\H_2^*\end{pmatrix}=\begin{pmatrix}H_2^*\\-H_1^*\end{pmatrix},
\end{gathered}
\right.
\tag{5.64}
```

where $`H=(H_1,H_2)^T`$ in the index $`i`$ and the repeated $`\alpha,\beta`$ are summed.

Each Yukawa term in (5.64) is invariant under the $`SU(3)_c\times SU(2)_L\times U(1)_Y`$ gauge transformations.

For example, consider the term $`-\overline{(Q_L)_\alpha}(Y_u)_{\alpha\beta}H^c(u_R)_\beta`$. A gauge transformation acts on each field $`\psi`$ of (5.60) as $`\psi\to e^{i\theta_c^aT_c^a+i\theta_L^aT_L^a+i\theta_YY}\psi`$ with real $`\theta_c^a(x)`$, $`\theta_L^a(x)`$, $`\theta_Y(x)`$. 

With $`U_c:=e^{i\theta_c^a\lambda^a/2}`$ and $`U_L:=e^{i\theta_L^a\sigma^a/2}`$,

```math
\left.
\begin{aligned}
(Q_L)_\alpha&\to e^{\frac i6\theta_Y}(U_L\otimes U_c)(Q_L)_\alpha,\\
(u_R)_\beta&\to e^{\frac{2i}3\theta_Y}U_c(u_R)_\beta,\\
H&\to e^{\frac i2\theta_Y}U_LH,\\
H^c&\to i\sigma^2\bigl(e^{\frac i2\theta_Y}U_LH\bigr)^*=e^{-\frac i2\theta_Y}\bigl[i\sigma^2U_L^*(i\sigma^2)^\dagger\bigr]i\sigma^2H^*=e^{-\frac i2\theta_Y}U_LH^c.
\end{aligned}
\right.
\tag{5.65}
```

The up-type Yukawa operator therefore transforms as

```math
\left.
\overline{(Q_L)_\alpha}H^c(u_R)_\beta\to e^{i(-\frac16-\frac12+\frac23)\theta_Y}\,\overline{(Q_L)_\alpha}(U_L\otimes U_c)^\dagger(U_L\otimes U_c)H^c(u_R)_\beta=\overline{(Q_L)_\alpha}H^c(u_R)_\beta,
\right.
\tag{5.66}
```

where $`i\sigma^2U_L^*(i\sigma^2)^\dagger=U_L`$ because $`i\sigma^2(\sigma^a)^*(i\sigma^2)^\dagger=-\sigma^a`$ by (5.59).

With the generation indices written explicitly, the Lagrangian density of the Standard Model contains the fermion kinetic terms, with the covariant derivative (5.61) and the generators (5.60), and the Yukawa terms (5.64):

```math
\left.
\begin{aligned}
\mathcal L\supset{}&\overline{(\ell_L)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_2W_\mu^a\frac{\sigma^a}2+\frac i2g_1B_\mu\Bigr)(\ell_L)_\alpha\\
&+\overline{(E_R)_\alpha}\,i\gamma^\mu\bigl(\partial_\mu+ig_1B_\mu\bigr)(E_R)_\alpha\\
&+\overline{(Q_L)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_sA_\mu^a\frac{\lambda^a}2-ig_2W_\mu^a\frac{\sigma^a}2-\frac i6g_1B_\mu\Bigr)(Q_L)_\alpha\\
&+\overline{(u_R)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_sA_\mu^a\frac{\lambda^a}2-\frac{2i}3g_1B_\mu\Bigr)(u_R)_\alpha\\
&+\overline{(d_R)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_sA_\mu^a\frac{\lambda^a}2+\frac i3g_1B_\mu\Bigr)(d_R)_\alpha\\[6pt]
&-\overline{(\ell_L)_\alpha}(Y_l)_{\alpha\beta}H(E_R)_\beta-\overline{(E_R)_\beta}(Y_l)^*_{\alpha\beta}H^\dagger(\ell_L)_\alpha\\
&-\overline{(Q_L)_\alpha}(Y_d)_{\alpha\beta}H(d_R)_\beta-\overline{(d_R)_\beta}(Y_d)^*_{\alpha\beta}H^\dagger(Q_L)_\alpha\\
&-\overline{(Q_L)_\alpha}(Y_u)_{\alpha\beta}H^c(u_R)_\beta-\overline{(u_R)_\beta}(Y_u)^*_{\alpha\beta}(H^c)^\dagger(Q_L)_\alpha,
\end{aligned}
\right.
\tag{5.67}
```

where $`\sigma^a/2`$ acts on the index $`i`$, $`\lambda^a/2`$ on the index $`c`$, and the repeated $`\alpha,\beta`$ are summed.

Leave the Yukawa matrices $`Y_l,Y_d,Y_u`$ unspecified and rotate the fermion fields in the generation-index space.

- **Generation transformation**: with a constant $`S_\psi\in U(3)`$ for each field, acting only on the generation index,

```math
\left.
(\psi)_\alpha\to(S_\psi)_{\alpha\beta}(\psi)_\beta,\qquad\psi=\ell_L,E_R,Q_L,u_R,d_R .
\right.
\tag{5.68}
```

Inserting $`S_\psi S_\psi^\dagger=I_\alpha`$ into the kinetic and Yukawa terms of (5.67),

```math
\left.
\overline{(\psi)_\alpha}\,i\gamma^\mu D_\mu(\psi)_\alpha
=\overline{(\psi)_\alpha}(S_\psi S_\psi^\dagger)_{\alpha\beta}\,i\gamma^\mu D_\mu(\psi)_\beta
=\overline{(S_\psi^\dagger\psi)_\alpha}\,i\gamma^\mu D_\mu(S_\psi^\dagger\psi)_\alpha.
\right.
\tag{5.69}
```

For the charged-lepton Yukawa term this gives

```math
\left.
\begin{aligned}
\overline{(\ell_L)_\alpha}(Y_l)_{\alpha\beta}H(E_R)_\beta
&=\overline{(\ell_L)_\alpha}(S_{\ell_L}S_{\ell_L}^\dagger Y_lS_{E_R}S_{E_R}^\dagger)_{\alpha\beta}H(E_R)_\beta\\
&=\overline{(S_{\ell_L}^\dagger\ell_L)_\alpha}(S_{\ell_L}^\dagger Y_lS_{E_R})_{\alpha\beta}H(S_{E_R}^\dagger E_R)_\beta,
\end{aligned}
\right.
\tag{5.70}
```

and likewise for the other terms of (5.64), where $`S_\psi^\dagger`$ commutes with $`i\gamma^\mu D_\mu`$ because $`S_\psi`$ is constant and acts only on the generation index. Replacing the fields by $`S_\psi\psi`$ as in (5.68) turns each $`S_\psi^\dagger\psi`$ into $`\psi`$, so the kinetic terms are unchanged and (5.64) keeps its form with the Yukawa matrices replaced by

```math
\left.
Y_l\to S_{\ell_L}^\dagger Y_lS_{E_R},\qquad Y_d\to S_{Q_L}^\dagger Y_dS_{d_R},\qquad Y_u\to S_{Q_L}^\dagger Y_uS_{u_R} .
\right.
\tag{5.71}
```

Comparing with (5.67), the Lagrangian keeps its form: the generators (5.60) act as the identity on the generation index and are unchanged, and only the Yukawa matrices are replaced as in (5.71). Hence the form of the Yukawa matrices fixes the basis of the generation-index space, up to the rotations that leave them unchanged.

Since (5.68) only changes the field variables, Yukawa matrices related by (5.71) describe the same physics. The parametrization of the Yukawa interactions by $`Y_l,Y_d,Y_u`$ is therefore redundant: the number of physical parameters is smaller than the number of real parameters in $`Y_l,Y_d,Y_u`$.

**Parametrization of the Yukawa Couplings: Singular Value Decomposition**

<div style="margin-left: 2em;">

$`\circ`$ Leptons

By the singular value decomposition, the complex $`3\times3`$ matrix $`Y_l`$ can be written as

```math
\left.
Y_l=S_1\begin{pmatrix}y_1&0&0\\0&y_2&0\\0&0&y_3\end{pmatrix}S_2^\dagger,\qquad S_1,S_2\in U(3),\qquad 0\le y_1\le y_2\le y_3,
\right.
\tag{5.72}
```

where $`y_1^2,y_2^2,y_3^2`$ are the eigenvalues of $`Y_l^\dagger Y_l`$.

- **Orbit**: For fixed $`Y_{l,\mathrm{diag}}:=\mathop{\rm diag}\nolimits (y_1,y_2,y_3)`$, the orbit of $`Y_{l,\mathrm{diag}}`$ is the image of the map

```math
\left.
\begin{aligned}
\mathcal F_l: U(3)\times U(3)&\to M_3(\mathbb C),\\
(S_1,S_2)&\mapsto S_1Y_{l,\mathrm{diag}}S_2^\dagger,
\end{aligned}
\right.
\tag{5.73}
```

where $`M_3(\mathbb C)`$ is the space of complex $`3\times3`$ matrices, of real dimension $`18`$. The question is the real dimension of the orbit.

- **Stabilizer**: The subgroup of pairs $`(S_1,S_2)`$ with $`S_1Y_{l,\mathrm{diag}}S_2^\dagger=Y_{l,\mathrm{diag}}`$.

For $`0<y_1<y_2<y_3`$, the stabilizer condition and its Hermitian conjugate give $`S_1Y_{l,\mathrm{diag}}^2S_1^\dagger=Y_{l,\mathrm{diag}}^2=S_2Y_{l,\mathrm{diag}}^2S_2^\dagger`$. The diagonal entries of $`Y_{l,\mathrm{diag}}^2`$ are distinct, so $`S_1`$ and $`S_2`$ are diagonal, and since $`Y_{l,\mathrm{diag}}`$ is invertible, the stabilizer is

```math
\left.
S_1=S_2=\mathop{\rm diag}\nolimits (e^{i\varphi_1},e^{i\varphi_2},e^{i\varphi_3}),\qquad \varphi_k\in\mathbb R .
\right.
\tag{5.74}
```

The orbit is $`U(3)\times U(3)`$ modulo the stabilizer, so its real dimension is $`2\dim U(3)-3=18-3=15`$. The spectrum of $`Y_l^\dagger Y_l`$ fixes the ordered singular values, so by (5.72) every $`Y_l`$ belongs to exactly one orbit, and for $`0<y_1<y_2<y_3`$ the real parameters of $`Y_l`$ split as $`18=15+3`$: $`15`$ along the orbit and the $`3`$ singular values. When singular values coincide or vanish, the stabilizer is larger and the orbit has dimension less than $`15`$.

Under (5.71), $`S_{\ell_L}`$ and $`S_{E_R}`$ move $`Y_l`$ along its orbit. In particular, the generation transformation (5.68) with $`S_{\ell_L}=S_1`$ and $`S_{E_R}=S_2`$ gives

```math
\left.
Y_l\to S_{\ell_L}^\dagger Y_lS_{E_R}=\begin{pmatrix}y_1&0&0\\0&y_2&0\\0&0&y_3\end{pmatrix}\,.
\right.
\tag{5.75}
```

The $`15`$ real parameters along the orbit are therefore unphysical generation degrees of freedom, and $`Y_l`$ has $`3`$ physical parameters, $`y_1,y_2,y_3`$.

Excluding the unphysical generation degrees of freedom, what remains is flavor: for $`y_1<y_2<y_3`$ the three generations are physically distinct.

Write $`\ell_L=(\nu_L,l_L)^T`$ in the index $`i`$. By (5.62), $`\langle H\rangle`$ lies along $`i=2`$, so the Yukawa terms (5.64) contain the mass term $`-\frac{v_{\mathrm{SM}}}{\sqrt2}\overline{(l_L)_\alpha}(Y_l)_{\alpha\beta}(E_R)_\beta`$, with its conjugate, and no mass term for $`\nu_L`$. In the basis of (5.75), called the flavor basis, this term pairs $`(l_L)_\alpha`$ with $`(E_R)_\alpha`$. The basis elements $`\alpha=1,2,3`$ of the generation index are therefore named $`\alpha=e,\mu,\tau`$ on $`l_L`$ and $`E_R`$, and also on $`\nu_L`$, which shares the generation index of $`\ell_L`$.

</div>

<div style="margin-left: 2em;">

$`\circ`$ Quarks

The matrices $`Y_d`$ and $`Y_u`$ have the singular value decompositions

```math
\left.
\begin{aligned}
Y_d&=S_3\begin{pmatrix}y_d&0&0\\0&y_s&0\\0&0&y_b\end{pmatrix}S_4^\dagger,&&0\le y_d\le y_s\le y_b,\\
Y_u&=S_5\begin{pmatrix}y_u&0&0\\0&y_c&0\\0&0&y_t\end{pmatrix}S_6^\dagger,&&0\le y_u\le y_c\le y_t,
\end{aligned}
\right.
\tag{5.76}
```

with $`S_3,S_4,S_5,S_6\in U(3)`$. Unlike $`Y_l`$, they share $`S_{Q_L}`$ in (5.71), which can remove only one of the left matrices $`S_3`$ and $`S_5`$. The generation transformation (5.68) with $`S_{Q_L}=S_3`$, $`S_{d_R}=S_4`$ and $`S_{u_R}=S_6`$ gives

```math
\left.
Y_d\to\begin{pmatrix}y_d&0&0\\0&y_s&0\\0&0&y_b\end{pmatrix},\qquad Y_u\to V_{\mathrm{CKM}}^\dagger\begin{pmatrix}y_u&0&0\\0&y_c&0\\0&0&y_t\end{pmatrix}.
\right.
\tag{5.77}
```

The mixing matrix is

```math
\left.
V_{\mathrm{CKM}}:=S_5^\dagger S_3\in U(3).
\right.
\tag{5.78}
```

The generation transformations that keep the form (5.77) keep the diagonal matrices $`Y_dY_d^\dagger`$, $`Y_d^\dagger Y_d`$ and $`Y_u^\dagger Y_u`$, whose entries are distinct for $`0<y_d<y_s<y_b`$ and $`0<y_u<y_c<y_t`$, so $`S_{Q_L},S_{d_R},S_{u_R}`$ are diagonal; keeping $`Y_d`$ also requires $`S_{d_R}=S_{Q_L}`$. These transformations, and their action on $`V_{\mathrm{CKM}}`$ by (5.71), are

```math
\left.
\begin{aligned}
&S_{Q_L}=S_{d_R}=\mathop{\rm diag}\nolimits (e^{i\varphi_1},e^{i\varphi_2},e^{i\varphi_3}),\qquad S_{u_R}=\mathop{\rm diag}\nolimits (e^{i\varphi'_1},e^{i\varphi'_2},e^{i\varphi'_3}),\\
&(V_{\mathrm{CKM}})_{\alpha\beta}\to e^{i(\varphi_\beta-\varphi'_\alpha)}(V_{\mathrm{CKM}})_{\alpha\beta}.
\end{aligned}
\right.
\tag{5.79}
```

Of the $`9`$ real parameters of $`V_{\mathrm{CKM}}`$, $`3`$ angles and $`6`$ phases, (5.79) removes $`5`$ phases, since $`V_{\mathrm{CKM}}`$ is unchanged when all six $`\varphi_\alpha,\varphi'_\alpha`$ are equal. $`V_{\mathrm{CKM}}`$ therefore has $`3`$ angles and $`1`$ phase, and $`Y_d,Y_u`$ have $`6+4=10`$ physical parameters out of their $`36`$ real parameters; with the $`3`$ of $`Y_l`$, the Yukawa interactions (5.64) have $`13`$ physical parameters out of $`54`$.

Write $`Q_L=(u_L,d_L)^T`$ in the index $`i`$. By (5.62), $`\langle H\rangle`$ lies along $`i=2`$ and $`\langle H^c\rangle`$ along $`i=1`$, so the Yukawa terms (5.64) contain the mass terms $`-\frac{v_{\mathrm{SM}}}{\sqrt2}\overline{(d_L)_\alpha}(Y_d)_{\alpha\beta}(d_R)_\beta`$ and $`-\frac{v_{\mathrm{SM}}}{\sqrt2}\overline{(u_L)_\alpha}(Y_u)_{\alpha\beta}(u_R)_\beta`$, with their conjugates. In the basis of (5.77), the first pairs $`(d_L)_\alpha`$ with $`(d_R)_\alpha`$ and the second pairs $`(V_{\mathrm{CKM}}u_L)_\alpha`$ with $`(u_R)_\alpha`$. The basis elements $`\alpha=1,2,3`$ of the generation index are therefore named $`\alpha=d,s,b`$ on $`d_L`$ and $`d_R`$, and $`\alpha=u,c,t`$ on $`V_{\mathrm{CKM}}u_L`$ and $`u_R`$. Unless $`V_{\mathrm{CKM}}`$ is diagonal, the bases named for $`u_L`$ and $`d_L`$ are different bases of the generation index of $`Q_L`$.

</div>

<br><br>

<a id="flavor-gauge-symmetry"></a>
#### Flavor Gauge Symmetry

With the gauge-index basis of (5.57)–(5.62) and the generation bases of (5.75) and (5.77), the fermion kinetic and Yukawa terms of (5.67) take the form

```math
\left.
\begin{aligned}
\mathcal L\supset{}&\overline{(\ell_L)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_2W_\mu^a\frac{\sigma^a}2+\frac i2g_1B_\mu\Bigr)(\ell_L)_\alpha\\
&+\overline{(E_R)_\alpha}\,i\gamma^\mu\bigl(\partial_\mu+ig_1B_\mu\bigr)(E_R)_\alpha\\
&+\overline{(Q_L)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_sA_\mu^a\frac{\lambda^a}2-ig_2W_\mu^a\frac{\sigma^a}2-\frac i6g_1B_\mu\Bigr)(Q_L)_\alpha\\
&+\overline{(u_R)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_sA_\mu^a\frac{\lambda^a}2-\frac{2i}3g_1B_\mu\Bigr)(u_R)_\alpha\\
&+\overline{(d_R)_\alpha}\,i\gamma^\mu\Bigl(\partial_\mu-ig_sA_\mu^a\frac{\lambda^a}2+\frac i3g_1B_\mu\Bigr)(d_R)_\alpha\\[6pt]
&-\sum_{\alpha=e,\mu,\tau}y_\alpha\Bigl[\overline{(\ell_L)_\alpha}H(E_R)_\alpha
+\overline{(E_R)_\alpha}H^\dagger(\ell_L)_\alpha\Bigr]\\
&-\sum_{\alpha=d,s,b}y_\alpha\Bigl[\overline{(Q_L)_\alpha}H(d_R)_\alpha
+\overline{(d_R)_\alpha}H^\dagger(Q_L)_\alpha\Bigr]\\
&-\sum_{\alpha=d,s,b}\;\sum_{\beta=u,c,t}y_\beta
\Bigl[\overline{(Q_L)_\alpha}(V_{\mathrm{CKM}}^\dagger)_{\alpha\beta}H^c(u_R)_\beta\\
&\hspace{8em}+\overline{(u_R)_\beta}(V_{\mathrm{CKM}})_{\beta\alpha}(H^c)^\dagger(Q_L)_\alpha\Bigr].
\end{aligned}
\right.
\tag{5.80}
```

The kinetic terms are summed over $`\alpha`$, the couplings $`y_e,y_\mu,y_\tau`$ are $`y_1,y_2,y_3`$ of (5.72), respectively, and the generation labels $`d,s,b`$ on $`Q_L`$ are those of $`d_L`$ in the basis of (5.77).

A generation transformation (5.68) is a symmetry of (5.80) if and only if all three Yukawa matrices are unchanged in (5.71), since the kinetic terms are invariant. Assume $`0<y_e<y_\mu<y_\tau`$, $`0<y_d<y_s<y_b`$ and $`0<y_u<y_c<y_t`$, with every entry of $`V_{\mathrm{CKM}}`$ nonzero. The lepton transformations are given by the stabilizer (5.74), while fixing $`V_{\mathrm{CKM}}`$ in (5.79) requires all six quark phases to agree modulo $`2\pi`$.

With constant real parameters $`\varphi_e,\varphi_\mu,\varphi_\tau,\varphi_B`$, the transformations are

```math
\left.
\begin{aligned}
(\ell_L)_\alpha&\to e^{i\varphi_\alpha}(\ell_L)_\alpha,\qquad
(E_R)_\alpha\to e^{i\varphi_\alpha}(E_R)_\alpha,\qquad \alpha=e,\mu,\tau,\\
Q_L&\to e^{i\varphi_B/3}Q_L,\qquad
u_R\to e^{i\varphi_B/3}u_R,\qquad d_R\to e^{i\varphi_B/3}d_R .
\end{aligned}
\right.
\tag{5.81}
```

These four independent constant phases give the global symmetry group $`U(1)_{L_e}\times U(1)_{L_\mu}\times U(1)_{L_\tau}\times U(1)_B`$ associated with the three lepton flavor numbers and baryon number.

<br><br>

<a id="electroweak-gauge-theory"></a>
<a id="electroweak-theory"></a>
### 5.4 $`W^\pm`$, $`Z^0`$, $`\gamma`$: Electroweak Theory




<a id="qed"></a>
<a id="electroweak-gauge-symmetry"></a>
#### Gauge Symmetry $`SU(2)_L\times U(1)_Y`$



- **Generators and covariant derivative**: the generators $`T^a`$ ($`a=1,2,3`$) of $`SU(2)_L`$ and $`Y`$ of $`U(1)_Y`$ on the fields of [Section 5.3](#sm-fermions), and the covariant derivative, are

```math
\left.
\begin{aligned}
\ell_L&:\quad T^a=\frac{\sigma^a}{2}\otimes I_\alpha\otimes I_s, &
Y&=-\frac12\,I_i\otimes I_\alpha\otimes I_s,\\
E_R&:\quad T^a=0, &
Y&=-I_\alpha\otimes I_s,\\
Q_L&:\quad T^a=\frac{\sigma^a}{2}\otimes I_c\otimes I_\alpha\otimes I_s, &
Y&=\frac16\,I_i\otimes I_c\otimes I_\alpha\otimes I_s,\\
u_R&:\quad T^a=0, &
Y&=\frac23\,I_c\otimes I_\alpha\otimes I_s,\\
d_R&:\quad T^a=0, &
Y&=-\frac13\,I_c\otimes I_\alpha\otimes I_s.
\end{aligned}
\right.
\tag{5.82}
```

The electroweak covariant derivative is

```math
\left.
D_\mu:=\partial_\mu-ig_2W_\mu^aT^a-ig_1YB_\mu,
\right.
\tag{5.83}
```

where $`\sigma^a/2`$ acts on the $`SU(2)_L`$ index $`i`$, and $`I_i`$, $`I_c`$, $`I_\alpha`$, $`I_s`$ are the identities on the indices $`i`$, $`c`$, $`\alpha`$, $`s`$. 

In $`D_\mu`$, $`W_\mu^a`$ and $`B_\mu`$ are the real $`SU(2)_L`$ and $`U(1)_Y`$ gauge fields, $`g_2,g_1>0`$ are the couplings, and $`T^a`$, $`Y`$ are those of the field on which $`D_\mu`$ acts.



<a id="electroweak-interaction"></a>
#### Interaction 

- **Electric charge, Weinberg angle and the fields $`W_\mu^\pm`$, $`Z_\mu`$, $`A_\mu^{\mathrm{em}}`$**: with $`T^a`$, $`Y`$ those of a field of (5.82),

```math
\left.
Q:=T^3+Y,\qquad T^\pm:=T^1\pm iT^2.
\right.
\tag{5.84}
```

The Weinberg angle and electromagnetic coupling satisfy

```math
\left.
\begin{aligned}
\tan\theta_W&:=\frac{g_1}{g_2},\qquad s_W:=\sin\theta_W=\frac{g_1}{\sqrt{g_1^2+g_2^2}},\qquad c_W:=\cos\theta_W=\frac{g_2}{\sqrt{g_1^2+g_2^2}},\\
e&:=g_2s_W=g_1c_W=\frac{g_1g_2}{\sqrt{g_1^2+g_2^2}}.
\end{aligned}
\right.
\tag{5.85}
```

The charged and neutral gauge fields are

```math
\left.
W_\mu^\pm:=\frac{W_\mu^1\mp iW_\mu^2}{\sqrt2},\qquad
\begin{pmatrix}Z_\mu\\A_\mu^{\mathrm{em}}\end{pmatrix}:=\begin{pmatrix}c_W&-s_W\\s_W&c_W\end{pmatrix}\begin{pmatrix}W_\mu^3\\B_\mu\end{pmatrix}.
\right.
\tag{5.86}
```

Thus $`Q=\mathop{\rm diag}\nolimits (0,-1)`$ on $`\ell_L`$, $`-1`$ on $`E_R`$, $`\mathop{\rm diag}\nolimits (\frac23,-\frac13)`$ on $`Q_L`$, $`\frac23`$ on $`u_R`$ and $`-\frac13`$ on $`d_R`$, where $`\mathop{\rm diag}\nolimits\,`$ acts on the index $`i`$ and each entry multiplies the identities on the other indices. 



The Lagrangian density contains the lepton and quark interaction terms

```math
\left.
\begin{aligned}
\mathcal L&\supset\overline{\ell_L}\gamma^\mu\Bigl(g_2W_\mu^a\frac{\sigma^a}2-\frac{g_1}2B_\mu\Bigr)\ell_L-g_1B_\mu\,\overline{E_R}\gamma^\mu E_R,\\
\mathcal L&\supset\overline{Q_L}\gamma^\mu\Bigl(g_2W_\mu^a\frac{\sigma^a}2+\frac{g_1}6B_\mu\Bigr)Q_L+\frac23g_1B_\mu\,\overline{u_R}\gamma^\mu u_R-\frac13g_1B_\mu\,\overline{d_R}\gamma^\mu d_R.
\end{aligned}
\right.
\tag{5.87}
```

Inverting (5.86), 

```math
\left.
\begin{aligned}
g_2W_\mu^aT^a+g_1YB_\mu
&=\frac{g_2}{\sqrt2}\bigl(W_\mu^+T^++W_\mu^-T^-\bigr)+A_\mu^{\mathrm{em}}\bigl(g_2s_WT^3+g_1c_WY\bigr)+Z_\mu\bigl(g_2c_WT^3-g_1s_WY\bigr)\\
&=\frac{g_2}{\sqrt2}\bigl(W_\mu^+T^++W_\mu^-T^-\bigr)+eQA_\mu^{\mathrm{em}}+\frac{g_2}{c_W}\bigl(T^3-s_W^2Q\bigr)Z_\mu .
\end{aligned}
\right.
\tag{5.88}
```

Write $`\ell_L=(\nu_L,l_L)^T`$ and $`Q_L=(u_L,d_L)^T`$ in the index $`i`$. Then $`\overline{\ell_L}\gamma^\mu T^+\ell_L=\overline{\nu_L}\gamma^\mu l_L`$ and $`\overline{Q_L}\gamma^\mu T^+Q_L=\overline{u_L}\gamma^\mu d_L`$, while $`T^\pm=T^3=0`$ on $`E_R`$, $`u_R`$, $`d_R`$. 

Since $`\bar\psi_1\gamma^\mu\psi_2=\overline{P_L\psi_1}\gamma^\mu P_L\psi_2+\overline{P_R\psi_1}\gamma^\mu P_R\psi_2`$ by (1.220), the $`A_\mu^{\mathrm{em}}`$ terms combine into the Dirac fields $`l:=l_L+E_R`$, $`u:=u_L+u_R`$ and $`d:=d_L+d_R`$. 

Substituting (5.88) into (5.87), the lepton terms are

```math
\left.
\begin{aligned}
\mathcal L\supset{}&\frac{g_2}{\sqrt2}\bigl(W_\mu^+\,\overline{\nu_L}\gamma^\mu l_L+W_\mu^-\,\overline{l_L}\gamma^\mu\nu_L\bigr)-eA_\mu^{\mathrm{em}}\,\bar l\gamma^\mu l\\
&+\frac{g_2}{c_W}Z_\mu\Bigl[\frac12\,\overline{\nu_L}\gamma^\mu\nu_L+\Bigl(-\frac12+s_W^2\Bigr)\overline{l_L}\gamma^\mu l_L+s_W^2\,\overline{E_R}\gamma^\mu E_R\Bigr],
\end{aligned}
\right.
\tag{5.89}
```

and the quark terms are

```math
\left.
\begin{aligned}
\mathcal L\supset{}&\frac{g_2}{\sqrt2}\bigl(W_\mu^+\,\overline{u_L}\gamma^\mu d_L+W_\mu^-\,\overline{d_L}\gamma^\mu u_L\bigr)+eA_\mu^{\mathrm{em}}\Bigl(\frac23\,\bar u\gamma^\mu u-\frac13\,\bar d\gamma^\mu d\Bigr)\\
&+\frac{g_2}{c_W}Z_\mu\Bigl[\Bigl(\frac12-\frac23s_W^2\Bigr)\overline{u_L}\gamma^\mu u_L-\frac23s_W^2\,\overline{u_R}\gamma^\mu u_R\\
&\qquad\qquad+\Bigl(-\frac12+\frac13s_W^2\Bigr)\overline{d_L}\gamma^\mu d_L+\frac13s_W^2\,\overline{d_R}\gamma^\mu d_R\Bigr].
\end{aligned}
\right.
\tag{5.90}
```






<br><br>

<a id="qcd"></a>
### 5.5 Gluon $`g`$: Quantum Chromodynamics

<a id="qcd-gauge-symmetry"></a>
#### Gauge Symmetry $`SU(3)_c`$

- **Generators and covariant derivative**: the generators $`T^a`$ ($`a=1,\ldots,8`$) of $`SU(3)_c`$ on the fields of [Section 5.3](#sm-fermions), and the covariant derivative, are

```math
\left.
\begin{aligned}
\ell_L&:\quad T^a=0,\\
E_R&:\quad T^a=0,\\
Q_L&:\quad T^a=I_i\otimes\frac{\lambda^a}{2}\otimes I_\alpha\otimes I_s,\\
u_R&:\quad T^a=\frac{\lambda^a}{2}\otimes I_\alpha\otimes I_s,\\
d_R&:\quad T^a=\frac{\lambda^a}{2}\otimes I_\alpha\otimes I_s.
\end{aligned}
\right.
\tag{5.91}
```

The color covariant derivative is

```math
\left.
D_\mu:=\partial_\mu-ig_sA_\mu^aT^a,
\right.
\tag{5.92}
```

where $`\lambda^a/2`$ acts on the color index $`c`$, and $`I_i`$, $`I_\alpha`$, $`I_s`$ are the identities on the indices $`i`$, $`\alpha`$, $`s`$.

In $`D_\mu`$, $`A_\mu^a`$ are the real $`SU(3)_c`$ gauge fields, $`g_s>0`$ is the coupling, and $`T^a`$ are those of the field on which $`D_\mu`$ acts.




The gauge group of QCD is $`SU(3)`$. By (5.7) with $`n=3`$, $`\mathfrak{su}(3)`$ has a basis $`\{iT^a\}`$, $`a=1,\ldots,8`$, which we take orthonormal in the sense of (5.13). The standard choice is $`T^a:=\tfrac12\lambda^a`$, where the Gell-Mann matrices are


Each $`\lambda^a`$ is Hermitian and traceless, and $`\mathop{\rm tr}\nolimits (\lambda^a\lambda^b)=2\delta^{ab}`$, so $`\mathop{\rm tr}\nolimits (T^aT^b)=\tfrac12\delta^{ab}`$ as in (5.13). By (5.14), $`f^{abc}=-2i\,\mathop{\rm tr}\nolimits ([T^a,T^b]T^c)`$; up to the antisymmetry (5.15), the nonzero structure constants are

The quadratic Casimir $`T^aT^a`$ commutes with every $`T^b`$, since $`f^{bac}`$ is antisymmetric in $`a,c`$:

```math
\left.
[T^b,T^aT^a]=[T^b,T^a]T^a+T^a[T^b,T^a]=if^{bac}\bigl(T^cT^a+T^aT^c\bigr)=0.
\right.
\tag{5.93}
```

The defining representation of $`SU(3)`$ is irreducible, so by Schur's lemma $`T^aT^a=C_FI_3`$. Taking the trace with (5.13),

```math
\left.
3C_F=\mathop{\rm tr}\nolimits (T^aT^a)=\tfrac12\cdot8
\quad\Longrightarrow\quad
T^aT^a=C_FI_3,\qquad C_F=\tfrac43.
\right.
\tag{5.94}
```

**Quark Fields**

For each flavor $`f\in\{u,d,s,c,b,t\}`$ the quark field is a color triplet, i.e. the multiplet (5.16) with $`n=3`$, with Dirac adjoint as in (5.17):

```math
\left.
q_f(x):=\begin{pmatrix}\psi_{f,1}(x)\\\psi_{f,2}(x)\\\psi_{f,3}(x)\end{pmatrix},
\qquad
\bar q_f(x):=\bigl(\bar\psi_{f,1}(x),\bar\psi_{f,2}(x),\bar\psi_{f,3}(x)\bigr).
\right.
\tag{5.95}
```

Throughout this section $`\gamma^\mu`$ acts on the spinor index of each $`\psi_{f,a}`$ and the $`3\times3`$ matrices $`T^a`$ act on the color index, so $`\gamma^\mu`$ commutes with every matrix built from the $`T^a`$.

**Local $`SU(3)`$ Transformation**

Let $`\theta^a:\mathbb R^4\to\mathbb R`$, $`a=1,\ldots,8`$, and set

```math
\left.
g(x):=e^{i\theta^a(x)T^a}\in SU(3).
\right.
\tag{5.96}
```

This is the internal transformation (1.104) with $`g`$ now depending on $`x`$. The quark fields transform as

```math
\left.
q_f'(x)=g(x)\,q_f(x),\qquad
\bar q_f'(x)=\bar q_f(x)\,g^\dagger(x).
\right.
\tag{5.97}
```

Since $`\partial_\mu(gq_f)=g\,\partial_\mu q_f+(\partial_\mu g)\,q_f`$, the derivative term of (5.18) is not invariant under (5.97):

```math
\left.
\bar q_f'\,i\gamma^\mu\partial_\mu q_f'
=\bar q_f\,i\gamma^\mu\partial_\mu q_f
+\bar q_f\,i\gamma^\mu g^\dagger(\partial_\mu g)\,q_f.
\right.
\tag{5.98}
```

**Covariant Derivative and Gluon Fields**

Introduce eight real vector fields $`A^a_\mu`$, the gluon fields, and define

```math
\left.
A_\mu:=A^a_\mu T^a,\qquad
D_\mu:=\partial_\mu-ig_sA_\mu,
\right.
\tag{5.99}
```

where $`g_s\in\mathbb R`$ is the strong coupling constant and $`D_\mu`$ acts on color triplets. Let $`A_\mu'`$ denote the transformed gluon field and $`D_\mu':=\partial_\mu-ig_sA_\mu'`$. We require $`D_\mu'q_f'=g\,D_\mu q_f`$:

```math
\left.
\begin{aligned}
D_\mu'(gq_f)&=g\,\partial_\mu q_f+(\partial_\mu g)\,q_f-ig_sA_\mu'\,g\,q_f,\\[6pt]
g\,D_\mu q_f&=g\,\partial_\mu q_f-ig_s\,gA_\mu\,q_f.
\end{aligned}
\right.
\tag{5.100}
```

Equating the two for all $`q_f`$ gives $`A_\mu'g=gA_\mu-\frac{i}{g_s}\partial_\mu g`$, i.e.

```math
\left.
A_\mu'=gA_\mu g^\dagger-\frac{i}{g_s}(\partial_\mu g)\,g^\dagger
=gA_\mu g^\dagger+\frac{i}{g_s}\,g\,\partial_\mu g^\dagger.
\right.
\tag{5.101}
```

Differentiating $`gg^\dagger=I_3`$ gives $`\bigl((\partial_\mu g)g^\dagger\bigr)^\dagger=-(\partial_\mu g)g^\dagger`$, and Jacobi's formula $`\partial_\mu\det g=\det g\,\mathop{\rm tr}\nolimits (g^\dagger\partial_\mu g)`$ with $`\det g=1`$ gives $`\mathop{\rm tr}\nolimits \bigl((\partial_\mu g)g^\dagger\bigr)=0`$. Hence $`A_\mu'`$ is again Hermitian and traceless, $`A_\mu'=A_\mu'^aT^a`$ with real $`A_\mu'^a`$.

Since $`D_\mu'(gq_f)=g\,D_\mu q_f`$ holds for all $`q_f`$, as operators on color triplets

```math
\left.
D_\mu'=g\,D_\mu\,g^\dagger.
\right.
\tag{5.102}
```

For infinitesimal $`\theta^a`$, $`g=I_3+i\theta^aT^a+O(\theta^2)`$ and (5.101) gives

```math
\left.
\begin{aligned}
A_\mu'&=A_\mu+i\theta^b[T^b,A_\mu]+\frac1{g_s}(\partial_\mu\theta^a)T^a+O(\theta^2)\\
&=A_\mu-f^{bca}\theta^bA^c_\mu T^a+\frac1{g_s}(\partial_\mu\theta^a)T^a+O(\theta^2),\\[6pt]
\delta A^a_\mu:=A_\mu'^a-A_\mu^a
&=\frac1{g_s}\partial_\mu\theta^a+f^{abc}A^b_\mu\theta^c+O(\theta^2).
\end{aligned}
\right.
\tag{5.103}
```

**Field Strength**

Define $`F_{\mu\nu}`$ by $`[D_\mu,D_\nu]=:-ig_sF_{\mu\nu}`$. Since $`[\partial_\mu,A_\nu]q_f=(\partial_\mu A_\nu)q_f`$,

```math
\left.
\begin{aligned}
[D_\mu,D_\nu]
&=[\partial_\mu-ig_sA_\mu,\ \partial_\nu-ig_sA_\nu]\\
&=-ig_s\bigl(\partial_\mu A_\nu-\partial_\nu A_\mu\bigr)-g_s^2[A_\mu,A_\nu],\\[6pt]
F_{\mu\nu}&=\partial_\mu A_\nu-\partial_\nu A_\mu-ig_s[A_\mu,A_\nu].
\end{aligned}
\right.
\tag{5.104}
```

Expanding in the basis, $`F_{\mu\nu}=F^a_{\mu\nu}T^a`$ with

```math
\left.
F^a_{\mu\nu}=\partial_\mu A^a_\nu-\partial_\nu A^a_\mu+g_sf^{abc}A^b_\mu A^c_\nu.
\right.
\tag{5.105}
```

By (5.102), $`[D_\mu',D_\nu']=g[D_\mu,D_\nu]g^\dagger`$, so

```math
\left.
F_{\mu\nu}'=gF_{\mu\nu}g^\dagger,
\qquad
\delta F^a_{\mu\nu}=f^{abc}F^b_{\mu\nu}\theta^c+O(\theta^2).
\right.
\tag{5.106}
```

By cyclicity of the trace and (5.13),

```math
\left.
\mathop{\rm tr}\nolimits \bigl(F_{\mu\nu}'F'^{\mu\nu}\bigr)
=\mathop{\rm tr}\nolimits \bigl(F_{\mu\nu}F^{\mu\nu}\bigr)
=\tfrac12F^a_{\mu\nu}F^{a\mu\nu}.
\right.
\tag{5.107}
```

**The QCD Lagrangian**

```math
\left.
\mathcal L_{\mathrm{QCD}}
=\sum_{f}\bar q_f\bigl(i\gamma^\mu D_\mu-m_f\bigr)q_f
-\frac12\,\mathop{\rm tr}\nolimits \bigl(F_{\mu\nu}F^{\mu\nu}\bigr)
=\sum_{f}\bar q_f\bigl(i\gamma^\mu D_\mu-m_f\bigr)q_f
-\frac14F^a_{\mu\nu}F^{a\mu\nu},
\right.
\tag{5.108}
```

where the sum runs over the six flavors in (5.95), $`m_f`$ is the mass of flavor $`f`$, and $`D_\mu`$ acts on the $`q_f`$ to its right. Under (5.97) and (5.101), $`D_\mu'q_f'=g\,D_\mu q_f`$ by construction, so

```math
\left.
\bar q_f'\bigl(i\gamma^\mu D_\mu'-m_f\bigr)q_f'
=\bar q_f\,g^\dagger\bigl(i\gamma^\mu g\,D_\mu-m_f\,g\bigr)q_f
=\bar q_f\bigl(i\gamma^\mu D_\mu-m_f\bigr)q_f.
\right.
\tag{5.109}
```

Together with (5.107), $`\mathcal L_{\mathrm{QCD}}`$ is invariant under the local transformations (5.97), (5.101).

Substituting (5.99) and (5.105) into (5.108) separates the free and interaction terms:

```math
\left.
\begin{aligned}
\mathcal L_{\mathrm{QCD}}
={}&\sum_f\bar q_f\bigl(i\gamma^\mu\partial_\mu-m_f\bigr)q_f
-\frac14\bigl(\partial_\mu A^a_\nu-\partial_\nu A^a_\mu\bigr)\bigl(\partial^\mu A^{a\nu}-\partial^\nu A^{a\mu}\bigr)\\[6pt]
&+g_sA^a_\mu\sum_f\bar q_f\gamma^\mu T^aq_f
-\frac{g_s}{2}f^{abc}\bigl(\partial_\mu A^a_\nu-\partial_\nu A^a_\mu\bigr)A^{b\mu}A^{c\nu}
-\frac{g_s^2}{4}f^{abc}f^{ade}A^b_\mu A^c_\nu A^{d\mu}A^{e\nu}.
\end{aligned}
\right.
\tag{5.110}
```

**Equations of Motion**

Treating $`q_f`$, $`\bar q_f`$ and $`A^a_\mu`$ as independent, the Euler–Lagrange equation for $`\bar q_f`$ is

```math
\left.
\bigl(i\gamma^\mu D_\mu-m_f\bigr)q_f=0.
\right.
\tag{5.111}
```

For $`A^a_\nu`$, define the color current $`j^{a\nu}:=\sum_f\bar q_f\gamma^\nu T^aq_f`$. From (5.108) with (5.105) and (5.110),

```math
\left.
\begin{aligned}
\frac{\partial\mathcal L_{\mathrm{QCD}}}{\partial(\partial_\mu A^a_\nu)}
&=-\frac12F^{b\rho\sigma}\,\delta^{ab}\bigl(\delta^\mu_\rho\delta^\nu_\sigma-\delta^\mu_\sigma\delta^\nu_\rho\bigr)
=-F^{a\mu\nu},\\[6pt]
\frac{\partial\mathcal L_{\mathrm{QCD}}}{\partial A^a_\nu}
&=g_sj^{a\nu}-\frac12F^{b\rho\sigma}\,g_s\bigl(f^{bad}\delta^\nu_\rho A^d_\sigma+f^{bca}A^c_\rho\delta^\nu_\sigma\bigr)\\
&=g_sj^{a\nu}-g_sf^{abc}A^c_\mu F^{b\mu\nu}\\
&=g_sj^{a\nu}+g_sf^{abc}A^b_\mu F^{c\mu\nu}.
\end{aligned}
\right.
\tag{5.112}
```

The Euler–Lagrange equation $`\partial_\mu\bigl(\partial\mathcal L_{\mathrm{QCD}}/\partial(\partial_\mu A^a_\nu)\bigr)=\partial\mathcal L_{\mathrm{QCD}}/\partial A^a_\nu`$ then reads

```math
\left.
\partial_\mu F^{a\mu\nu}+g_sf^{abc}A^b_\mu F^{c\mu\nu}=-g_sj^{a\nu}.
\right.
\tag{5.113}
```

The left-hand side is the $`a`$-component of $`\partial_\mu F^{\mu\nu}-ig_s[A_\mu,F^{\mu\nu}]`$, the covariant derivative of $`F^{\mu\nu}`$ in the adjoint representation; with $`j^\nu:=j^{a\nu}T^a`$, (5.113) is

```math
\left.
D_\mu F^{\mu\nu}:=\partial_\mu F^{\mu\nu}-ig_s[A_\mu,F^{\mu\nu}]=-g_s\,j^\nu.
\right.
\tag{5.114}
```

<br><br>

<a id="qft-ch6"></a>
## 6. New Physics Beyond the Standard Model



<a id="seesaw-mechanism"></a>
### 6.1 Seesaw Mechanism

<a id="type-i-seesaw"></a>
#### Type-I Seesaw

**Fields and Lagrangian**

Extend the Standard Model by $`n`$ right-handed neutrino fields. 

- **Right-handed neutrinos**: $`N_{IR}`$, $`I=1,\ldots,n`$, are four-component chiral spinors with $`P_RN_{IR}=N_{IR}`$ and are singlets of $`SU(3)_c\times SU(2)_L\times U(1)_Y`$.
- **Flavor multiplets**: $`N_R:=(N_{1R},\ldots,N_{nR})^T`$ and $`\nu_L:=(\nu_{eL},\nu_{\mu L},\nu_{\tau L})^T`$. The lepton doublets $`\ell_{\alpha L}`$, charged singlets $`E_{\alpha R}`$ and Higgs doublet $`H`$ are those of Section 5.4.




The conjugate Higgs doublet and the additional terms in the Lagrangian are

```math
\left.
H^c:=i\sigma^2H^*
=\begin{pmatrix}H^{0*}\\-H^-\end{pmatrix}
\sim\Bigl(\mathbf2,-\frac12\Bigr),\qquad H^-:=(H^+)^*,
\right.
\tag{6.1}
```

```math
\left.
\begin{aligned}
\mathcal L_{\mathrm I}
={}&\mathcal L_{\mathrm{SM}}
+\overline{N_R}\,i\gamma^\mu\partial_\mu N_R\\
&-\left(\overline{\ell_{\alpha L}}\,(Y_\nu)_{\alpha I}H^cN_{IR}
+\frac12\overline{N_R^c}\,M_RN_R+\mathrm{h.c.}\right).
\end{aligned}
\right.
\tag{6.2}
```

The coupling and mass matrices satisfy

```math
\left.
Y_\nu\in\mathbb C^{3\times n},\qquad M_R\in\mathbb C^{n\times n},\qquad M_R^T=M_R.
\right.
\tag{6.3}
```

Repeated flavor indices are summed. The Yukawa matrix $`Y_\nu`$ is dimensionless and $`M_R`$ has mass dimension one. Under the electroweak transformation of Section 5.4,

```math
\left.
\begin{aligned}
\ell_L'&=e^{-i\theta_Y/2}U(\theta)\ell_L,
& (H^c)'&=e^{-i\theta_Y/2}U(\theta)H^c,
& N_R'&=N_R,\\
\overline{\ell_L'}\,Y_\nu(H^c)'N_R'
&=\overline{\ell_L}\,Y_\nu H^cN_R.
\end{aligned}
\right.
\tag{6.4}
```

The Majorana term is gauge invariant. Its flavor matrix can be taken symmetric because $`\overline{N_{IR}^c}N_{JR}=\overline{N_{JR}^c}N_{IR}`$.

**Mass Terms after Symmetry Breaking**

In the unitary gauge,

```math
\left.
H=\frac1{\sqrt2}\begin{pmatrix}0\\v_{\mathrm{SM}}+h\end{pmatrix},\qquad
H^c=\frac1{\sqrt2}\begin{pmatrix}v_{\mathrm{SM}}+h\\0\end{pmatrix}.
\right.
\tag{6.5}
```

The charged-lepton and Dirac neutrino mass matrices are

```math
\left.
M_l=\frac{v_{\mathrm{SM}}}{\sqrt2}Y_l,\qquad M_D:=\frac{v_{\mathrm{SM}}}{\sqrt2}Y_\nu.
\right.
\tag{6.6}
```

Here $`v_{\mathrm{SM}}\simeq246\,\mathrm{GeV}`$, as in Section 5.4. With $`l_L:=(l_{eL},l_{\mu L},l_{\tau L})^T`$,

```math
\left.
\begin{aligned}
-\mathcal L_{\mathrm{mass}+h}
={}&\overline{l_L}M_lE_R+\overline{\nu_L}M_DN_R
+\frac12\overline{N_R^c}M_RN_R\\
&+\frac h{v_{\mathrm{SM}}}\left(\overline{l_L}M_lE_R+\overline{\nu_L}M_DN_R\right)
+\mathrm{h.c.}
\end{aligned}
\right.
\tag{6.7}
```

Using the charge-conjugation identity

```math
\left.
\overline{\nu_L}M_DN_R=\overline{N_R^c}M_D^T\nu_L^c,
\right.
\tag{6.8}
```

define

```math
\left.
\Psi_L:=\begin{pmatrix}\nu_L\\N_R^c\end{pmatrix},\qquad
\Psi_L^c=\begin{pmatrix}\nu_L^c\\N_R\end{pmatrix}.
\right.
\tag{6.9}
```

In this basis the symmetric mass matrix is

```math
\left.
\mathcal M:=\begin{pmatrix}0_{3\times3}&M_D\\M_D^T&M_R\end{pmatrix}=\mathcal M^T.
\right.
\tag{6.10}
```

The mass terms become

```math
\left.
-\mathcal L_{\mathrm{mass}}
=\overline{l_L}M_lE_R+\frac12\overline{\Psi_L}\,\mathcal M\Psi_L^c+\mathrm{h.c.}
\right.
\tag{6.11}
```

**Flavor Basis and Takagi Factorization**

For constant unitary matrices $`R_\ell,R_E\in U(3)`$ and $`R_N\in U(n)`$, write the old fields in terms of new fields as

```math
\left.
\ell_L=R_\ell\ell_L',\qquad E_R=R_EE_R',\qquad N_R=R_NN_R'.
\right.
\tag{6.12}
```

The mass matrices then transform as

```math
\left.
M_l'=R_\ell^\dagger M_lR_E,\qquad
M_D'=R_\ell^\dagger M_DR_N,\qquad
M_R'=R_N^TM_RR_N.
\right.
\tag{6.13}
```

These transformations preserve the kinetic and gauge terms. We use the charged-lepton mass basis of Section 5.4,

```math
\left.
M_l=D_l:=\mathop{\rm diag}\nolimits (m_e,m_\mu,m_\tau).
\right.
\tag{6.14}
```

Since $`\mathcal M`$ is complex symmetric, there exists $`\mathcal U\in U(3+n)`$ such that

```math
\left.
\begin{gathered}
\mathcal M=\mathcal U D\mathcal U^T,\qquad
\mathcal U^\dagger\mathcal M\mathcal U^*=D,\\[3pt]
D:=\mathop{\rm diag}\nolimits (D_\nu,D_N),\\
D_\nu:=\mathop{\rm diag}\nolimits (m_1,m_2,m_3),\qquad
D_N:=\mathop{\rm diag}\nolimits (M_1,\ldots,M_n),
\end{gathered}
\right.
\tag{6.15}
```

where all masses are nonnegative. We label the three light states by $`i=1,2,3`$ and the $`n`$ heavy states by $`I=1,\ldots,n`$; the light labels allow either normal or inverted ordering. The field transformation and the diagonal mass terms are

```math
\left.
\Psi_L=\mathcal U\Psi_L^m,\qquad
\Psi_L^m:=\begin{pmatrix}\nu_L^m\\(N_R^m)^c\end{pmatrix},\qquad
\Psi_L^c=\mathcal U^*(\Psi_L^m)^c.
\right.
\tag{6.16}
```

In the mass basis the mass terms become

```math
\left.
-\mathcal L_{\mathrm{mass}}
=\overline{l_L}D_lE_R
+\frac12\overline{\nu_L^m}D_\nu(\nu_L^m)^c
+\frac12\overline{(N_R^m)^c}D_NN_R^m+\mathrm{h.c.}
\right.
\tag{6.17}
```

Equivalently, one may first block diagonalize and then Takagi diagonalize each block:

```math
\left.
\Psi_L=W\begin{pmatrix}\nu_L^{\mathrm b}\\(N_R^{\mathrm b})^c\end{pmatrix},\qquad
W^\dagger\mathcal MW^*=\begin{pmatrix}M_\nu&0\\0&M_N\end{pmatrix}.
\right.
\tag{6.18}
```

The Takagi factorizations of the two blocks are

```math
\left.
M_\nu=UD_\nu U^T,\qquad M_N=U_ND_NU_N^T.
\right.
\tag{6.19}
```

The full mixing matrix is

```math
\left.
\mathcal U=W\begin{pmatrix}U&0\\0&U_N\end{pmatrix},\qquad
W\in U(3+n),\quad U\in U(3),\quad U_N\in U(n).
\right.
\tag{6.20}
```

The matrices $`M_\nu`$ and $`M_N`$ refer to the block-diagonal basis; $`M_N`$ is generally different from the original block $`M_R`$.

**Rank and Parameter Counting**

The zero active-active block implies

```math
\left.
\mathcal M\begin{pmatrix}a\\0\end{pmatrix}=0
\quad\text{for }a\in\ker M_D^T,\qquad
\mathop{\rm rank}\nolimits\,\mathcal M\le\min(2n,3+n).
\right.
\tag{6.21}
```

If $`M_R`$ is invertible, block elimination gives the exact rank identity

```math
\left.
\begin{aligned}
&\begin{pmatrix}I_3&-M_DM_R^{-1}\\0&I_n\end{pmatrix}
\mathcal M
\begin{pmatrix}I_3&0\\-M_R^{-1}M_D^T&I_n\end{pmatrix}
=\begin{pmatrix}-M_DM_R^{-1}M_D^T&0\\0&M_R\end{pmatrix},\\
&\mathop{\rm rank}\nolimits\,\mathcal M
=n+\mathop{\rm rank}\nolimits (-M_DM_R^{-1}M_D^T).
\end{aligned}
\right.
\tag{6.22}
```

This congruence is not a unitary mass diagonalization. For generic matrices, the light rank is $`r=\min(n,3)`$ and there are $`3-r`$ massless light states. In particular, $`n=2`$ gives the minimal seesaw with one massless light neutrino at tree level:

```math
\left.
m_1=0\quad\text{(normal ordering)},\qquad
m_3=0\quad\text{(inverted ordering)}.
\right.
\tag{6.23}
```

For the following counts, take $`n\ge1`$, generic rank and nondegenerate nonzero masses. Before quotienting by field redefinitions, the numbers of independent real parameters are

```math
\left.
\begin{aligned}
N(M_D)&=6n,\qquad N(M_R)=n(n+1),\qquad N(\mathcal M)=n^2+7n,\\
N(D)&=n+r=\min(2n,3+n),\\
N(\mathcal U)_{\mathrm{constrained}}
&=n^2+7n-(n+r).
\end{aligned}
\right.
\tag{6.24}
```

The last line counts independent non-mass parameters of $`\mathcal M`$ at fixed $`D`$, with the zero-block constraint imposed and Takagi stabilizers removed. It is not the dimension of an unconstrained $`U(3+n)`$ matrix.

For nondegenerate charged-lepton masses, the remaining basis freedom is

```math
\left.
\begin{aligned}
\ell_L&=P\ell_L',\qquad E_R=PE_R',\qquad N_R=R_NN_R',\\
P&:=\mathop{\rm diag}\nolimits (e^{i\phi_e},e^{i\phi_\mu},e^{i\phi_\tau}),
\qquad R_N\in U(n).
\end{aligned}
\right.
\tag{6.25}
```

Under these transformations the mass matrices become

```math
\left.
M_D'=P^\dagger M_DR_N,\qquad M_R'=R_N^TM_RR_N.
\right.
\tag{6.26}
```

There are $`3+n^2`$ redundant real parameters. Excluding the three charged-lepton masses,

```math
\left.
\begin{aligned}
N_{\nu,\mathrm{phys}}&=(n^2+7n)-(3+n^2)=7n-3,\\
N_{\mathrm{masses}}&=n+r,\qquad
N_{\mathrm{mixing}}=6n-r-3.
\end{aligned}
\right.
\tag{6.27}
```

Thus $`n=2`$ has four nonzero masses and seven mixing parameters, while $`n=3`$ has six masses and twelve mixing parameters.

**Charged Currents and the PMNS Matrix**

Write the upper blocks of $`\mathcal U`$ as

```math
\left.
K:=W_{11}U,\qquad R:=W_{12}U_N.
\right.
\tag{6.28}
```

The weak-interaction neutrino field is then

```math
\left.
\nu_{\alpha L}=K_{\alpha i}\nu_{iL}^m+R_{\alpha I}(N_{IR}^m)^c.
\right.
\tag{6.29}
```

In the charged-lepton mass basis, the leptonic charged current of Section 5.4 becomes

```math
\left.
\mathcal L_{\mathrm{CC}}^\ell
=\frac{g_2}{\sqrt2}W_\mu^-
\overline{l_{\alpha L}}\gamma^\mu
\left[K_{\alpha i}\nu_{iL}^m+R_{\alpha I}(N_{IR}^m)^c\right]
+\mathrm{h.c.}
\right.
\tag{6.30}
```

Following the coefficient definition, set $`U_{\mathrm{PMNS}}:=K`$. Unitarity of $`\mathcal U`$ and its zero-block relation give

```math
\left.
U_{\mathrm{PMNS}}U_{\mathrm{PMNS}}^\dagger
=I_3-RR^\dagger.
\right.
\tag{6.31}
```

The vanishing active-active block of the mass matrix gives

```math
\left.
KD_\nu K^T+RD_NR^T=0_{3\times3}.
\right.
\tag{6.32}
```

The light charged-current matrix $`U_{\mathrm{PMNS}}`$ is generally nonunitary; the Takagi matrix $`U`$ is unitary.

**Exact Parametrization of Light-Heavy Mixing**

Choose the singlet flavor basis so that the heavy block after block diagonalization is $`M_N=D_N`$, hence $`U_N=I_n`$. In the coordinate patch where $`W_{11}`$ is invertible, use the block-unitary freedom to write

```math
\left.
\begin{aligned}
X&\in\mathbb C^{3\times n},\qquad
A_X:=(I_3+XX^\dagger)^{-1/2},\qquad
B_X:=(I_n+X^\dagger X)^{-1/2},\\
A_XX&=XB_X.
\end{aligned}
\right.
\tag{6.33}
```

The resulting unitary matrix is

```math
\left.
W(X):=\begin{pmatrix}A_X&A_XX\\-X^\dagger A_X&B_X\end{pmatrix},
\qquad W^\dagger W=WW^\dagger=I_{3+n}.
\right.
\tag{6.34}
```

The square roots are the positive Hermitian roots. The upper-left block of $`\mathcal M=W\,\mathop{\rm diag}\nolimits (M_\nu,D_N)W^T`$ is

```math
\left.
0=A_X(M_\nu+XD_NX^T)A_X^T
\quad\Longleftrightarrow\quad
M_\nu=-XD_NX^T=UD_\nu U^T.
\right.
\tag{6.35}
```

The other blocks give

```math
\left.
\begin{aligned}
M_D&=A_XXD_N(B_X^T)^{-1},\\
M_R&=B_X\left[D_N-(X^\dagger X)D_N(X^\dagger X)^T\right]B_X^T.
\end{aligned}
\right.
\tag{6.36}
```

For positive heavy masses, elimination of $`X`$ from the light block also yields

```math
\left.
\begin{aligned}
M_\nu
&=-A_X^{-1}M_DB_X^TD_N^{-1}B_XM_D^T(A_X^T)^{-1}\\
&=-A_X^{-1}M_D
\left(M_R+X^\dagger M_D+M_D^TX^*\right)^{-1}
M_D^T(A_X^T)^{-1}.
\end{aligned}
\right.
\tag{6.37}
```

Here $`D_N`$ is the physical heavy spectrum. Neither $`M_R=D_N`$ nor $`X=M_DM_R^{-1}`$ is an exact identity in this basis.

**Construction from Masses and Mixing Parameters**

Take generic light rank $`r=\min(n,3)`$ and positive $`M_I`$. Let $`P_\nu`$ project onto the nonzero entries of $`D_\nu`$, and choose a complex $`3\times n`$ matrix $`O`$ with

```math
\left.
P_\nu:=\mathop{\rm diag}\nolimits (p_1,p_2,p_3),\qquad
p_i:=\begin{cases}1,&m_i>0,\\0,&m_i=0,\end{cases}.
\right.
\tag{6.38}
```

The matrix $`O`$ satisfies

```math
\left.
P_\nu O=O,\qquad OO^T=P_\nu.
\right.
\tag{6.39}
```

Then

```math
\left.
X=iU\sqrt{D_\nu}\,OD_N^{-1/2},\qquad
-XD_NX^T=U\sqrt{D_\nu}\,OO^T\sqrt{D_\nu}\,U^T=UD_\nu U^T.
\right.
\tag{6.40}
```

The orthogonality condition uses a transpose, not a Hermitian conjugate. For $`n>3`$ it does not require $`O^TO=I_n`$. The exact reconstruction is

```math
\left.
(D_\nu,D_N,U,O)\ \longrightarrow\ X\ \longrightarrow\ W(X)
\ \longrightarrow\
\mathcal M=W\begin{pmatrix}UD_\nu U^T&0\\0&D_N\end{pmatrix}W^T.
\right.
\tag{6.41}
```

After removing the three charged-lepton phases and the $`U(3-r)`$ freedom in the massless subspace, the parameter counts are

```math
\left.
\begin{aligned}
N(U)&=9-(3-r)^2-3,\qquad
N(O)=2rn-r(r+1),\\
N(U)+N(O)&=6n-r-3,\qquad
(n+r)+N(U)+N(O)=7n-3.
\end{aligned}
\right.
\tag{6.42}
```

For $`n=2`$ and normal ordering,

```math
\left.
D_\nu=\mathop{\rm diag}\nolimits (0,m_2,m_3),\qquad
D_N=\mathop{\rm diag}\nolimits (M_1,M_2).
\right.
\tag{6.43}
```

A compatible choice for $`O`$ is

```math
\left.
O(z)=\begin{pmatrix}0&0\\\cos z&-\sin z\\\sin z&\cos z\end{pmatrix},\qquad
z\in\mathbb C,\qquad O^TO=I_2,\qquad OO^T=\mathop{\rm diag}\nolimits (0,1,1).
\right.
\tag{6.44}
```

For inverted ordering one may use

```math
\left.
D_\nu=\mathop{\rm diag}\nolimits (m_1,m_2,0).
\right.
\tag{6.45}
```

A compatible choice for $`O`$ is

```math
\left.
O(z)=\begin{pmatrix}\cos z&-\sin z\\\sin z&\cos z\\0&0\end{pmatrix},\qquad
OO^T=\mathop{\rm diag}\nolimits (1,1,0).
\right.
\tag{6.46}
```

Discrete column signs can be absorbed into the heavy Majorana fields. For three massive light states, a phase convention for the unitary matrix $`U`$ is

```math
\left.
U=\begin{pmatrix}
c_{12}c_{13}&s_{12}c_{13}&s_{13}e^{-i\delta}\\
-s_{12}c_{23}-c_{12}s_{23}s_{13}e^{i\delta}
&c_{12}c_{23}-s_{12}s_{23}s_{13}e^{i\delta}&s_{23}c_{13}\\
s_{12}s_{23}-c_{12}c_{23}s_{13}e^{i\delta}
&-c_{12}s_{23}-s_{12}c_{23}s_{13}e^{i\delta}&c_{23}c_{13}
\end{pmatrix}
\mathop{\rm diag}\nolimits (e^{i\rho},e^{i\sigma},1).
\right.
\tag{6.47}
```

Here $`c_{ij}:=\cos\theta_{ij}`$ and $`s_{ij}:=\sin\theta_{ij}`$.

For $`n=2`$, one Majorana phase is removable by rephasing the massless state. One can take $`\rho=0`$ in either ordering, after a common charged-lepton rephasing when needed. Thus $`U`$ contains three angles, one Dirac phase and one Majorana phase; together with the complex $`z`$ there are seven mixing parameters. The exact charged-current matrix is

```math
\left.
\begin{aligned}
U_{\mathrm{PMNS}}&=A_XU\\
&=U\left(I_3+\sqrt{D_\nu}\,OD_N^{-1}O^\dagger\sqrt{D_\nu}\right)^{-1/2}.
\end{aligned}
\right.
\tag{6.48}
```

**Seesaw Limit and Casas–Ibarra Form**

The conventional seesaw regime has invertible $`M_R`$ and

```math
\left.
\frac{\sigma_{\max}(M_D)}{\sigma_{\min}(M_R)}\ll1,\qquad
\epsilon_X:=\sigma_{\max}(X)\ll1,
\right.
\tag{6.49}
```

where $`\sigma_{\max}`$ and $`\sigma_{\min}`$ denote the largest and smallest singular values. Expanding the exact parametrization,

```math
\left.
A_X=I_3-\frac12XX^\dagger+\mathcal O(\epsilon_X^4),\qquad
B_X=I_n-\frac12X^\dagger X+\mathcal O(\epsilon_X^4).
\right.
\tag{6.50}
```

The block rotation then takes the form

```math
\left.
W=\begin{pmatrix}I_3-\frac12XX^\dagger&X\\-X^\dagger&I_n-\frac12X^\dagger X\end{pmatrix}
+\mathcal O(\epsilon_X^3).
\right.
\tag{6.51}
```

To leading order in this basis,

```math
\left.
M_D\simeq XD_N,\qquad M_R\simeq D_N,\qquad
X\simeq M_DM_R^{-1}\simeq M_DD_N^{-1}.
\right.
\tag{6.52}
```

The zero-block identity therefore gives

```math
\left.
M_\nu=UD_\nu U^T\simeq-M_DM_R^{-1}M_D^T
\simeq-\frac{v_{\mathrm{SM}}^2}{2}\,Y_\nu D_N^{-1}Y_\nu^T.
\right.
\tag{6.53}
```

The charged-current matrix satisfies

```math
\left.
\begin{aligned}
U_{\mathrm{PMNS}}&=\left(I_3-\frac12XX^\dagger\right)U+\mathcal O(\epsilon_X^4),\\
U_{\mathrm{PMNS}}U_{\mathrm{PMNS}}^\dagger
&=I_3-XX^\dagger+\mathcal O(\epsilon_X^4).
\end{aligned}
\right.
\tag{6.54}
```

Thus $`U_{\mathrm{PMNS}}\simeq U`$ only after neglecting second-order light-heavy mixing. Substituting the exact expression for $`X`$ into $`M_D\simeq XD_N`$ gives the Casas–Ibarra form,

```math
\left.
\begin{aligned}
M_D&\simeq iU\sqrt{D_\nu}\,O\sqrt{D_N},\qquad M_R\simeq D_N,\\
Y_\nu&\simeq\frac{i\sqrt2}{v_{\mathrm{SM}}}\,U\sqrt{D_\nu}\,O\sqrt{D_N}.
\end{aligned}
\right.
\tag{6.55}
```

The matrix $`O`$ satisfies

```math
\left.
P_\nu O=O,\quad OO^T=P_\nu.
\right.
\tag{6.56}
```

The construction of $`X`$ is exact; these expressions for $`M_D`$ and $`Y_\nu`$ are leading-order approximations. In particular,

```math
\left.
\epsilon_X=\sigma_{\max}\!\left(\sqrt{D_\nu}\,OD_N^{-1/2}\right).
\right.
\tag{6.57}
```

Since $`O`$ is complex orthogonal rather than unitary, $`m_i\ll M_I`$ alone does not ensure small light-heavy mixing.

<br><br>

<a id="type-ii-seesaw"></a>
#### Type-II Seesaw

<br><br>

<a id="type-iii-seesaw"></a>
#### Type-III Seesaw

<br><br>

<a id="leptogenesis"></a>
#### Leptogenesis

<br><br>

<a id="lmu-ltau-gauge-symmetry"></a>
### 6.2 $`U(1)_{L_\mu-L_\tau}`$ Gauge Symmetry

The lepton doublets $`\ell_{\alpha L}`$, charged singlets $`E_{\alpha R}`$, Higgs doublet $`H`$, gauge fields $`W_\mu^a,B_\mu`$ with couplings $`g_2,g_1`$, and Yukawa matrix $`Y_l`$ are those of Section 5.4.

The terms of the Standard Model Lagrangian density that contain lepton fields are

```math
\left.
\begin{aligned}
\mathcal L_{\mathrm{SM}}^\ell
&=\sum_{\alpha=e,\mu,\tau}\Bigl(\overline{\ell_{\alpha L}}\,i\gamma^\mu D_\mu\ell_{\alpha L}
+\overline{E_{\alpha R}}\,i\gamma^\mu D_\mu E_{\alpha R}\Bigr)\\
&\quad-\sum_{\alpha,\beta=e,\mu,\tau}\Bigl(\overline{\ell_{\alpha L}}\,(Y_l)_{\alpha\beta}\,H\,E_{\beta R}+\mathrm{h.c.}\Bigr).
\end{aligned}
\right.
\tag{6.58}
```

The two covariant derivatives are

```math
\left.
\begin{aligned}
D_\mu\ell_{\alpha L}&=\Bigl(\partial_\mu-ig_2W_\mu^a\frac{\sigma^a}2+\frac i2g_1B_\mu\Bigr)\ell_{\alpha L},\\
D_\mu E_{\alpha R}&=\bigl(\partial_\mu+ig_1B_\mu\bigr)E_{\alpha R}.
\end{aligned}
\right.
\tag{6.59}
```

In the flavor basis of Section 5.4,

```math
\left.
Y_l=\frac{\sqrt2}{v_{\mathrm{SM}}}\,\mathop{\rm diag}\nolimits (m_e,m_\mu,m_\tau).
\right.
\tag{6.60}
```

#### $`U(1)_{L_\mu-L_\tau}`$ Gauge Symmetry Transformations

Let $`\theta:\mathbb R^4\to\mathbb R`$ and introduce a real gauge field $`Z'_\mu`$ with coupling $`g_{Z'}>0`$. The lepton fields and $`Z'_\mu`$ transform as


```math
\left.
\begin{aligned}
\ell_{\alpha L}'(x)&=e^{iQ_\alpha\theta(x)}\ell_{\alpha L}(x),\\
E_{\alpha R}'(x)&=e^{iQ_\alpha\theta(x)}E_{\alpha R}(x),\\
(Z'_\mu)'(x)&=Z'_\mu(x)+\frac1{g_{Z'}}\partial_\mu\theta(x).
\end{aligned}
\right.
\tag{6.61}
```

The $`U(1)_{L_\mu-L_\tau}`$ charges are

```math
\left.
Q_\alpha=\begin{cases}
0, & \alpha=e,\\
1, & \alpha=\mu,\\
-1, & \alpha=\tau.
\end{cases}
\right.
\tag{6.62}
```

The remaining Standard Model fields are unchanged.

The covariant derivatives in (6.59) become

```math
\left.
\begin{aligned}
D_\mu\ell_{\alpha L}&=\Bigl(\partial_\mu-ig_2W_\mu^a\frac{\sigma^a}2+\frac i2g_1B_\mu-ig_{Z'}Q_\alpha Z'_\mu\Bigr)\ell_{\alpha L},\\
D_\mu E_{\alpha R}&=\bigl(\partial_\mu+ig_1B_\mu-ig_{Z'}Q_\alpha Z'_\mu\bigr)E_{\alpha R}.
\end{aligned}
\right.
\tag{6.63}
```


#### Lagrangian



















<br><br>

<a id="qft-ch7"></a>
## 7. Renormalization

<a id="forest-formula"></a>
### 7.1 Forest Formula

<a id="graph-definitions"></a>
#### Basic Definitions of Graphs

- **Graph**: a Feynman graph $`\mathcal G`$ consists of a finite set $`V(\mathcal G)`$ of vertices, a finite set $`I(\mathcal G)`$ of internal lines, each joining two vertices (possibly the same vertex), and a finite set $`E(\mathcal G)`$ of external lines, each attached to one vertex.
  - Several internal lines may join the same pair of vertices.
  - $`\mathcal G`$ is connected if any two vertices are joined by a chain of internal lines. A loop is a closed chain of internal lines.
  - For connected $`\mathcal G`$, the number of loops is $`L(\mathcal G)=|I(\mathcal G)|-|V(\mathcal G)|+1`$, where $`|\cdot|`$ is the number of elements; for a disconnected graph, $`L`$ is the sum over its connected components.
- **1PI**: $`\mathcal G`$ is one-particle irreducible (1PI) if it is connected and stays connected when any one internal line is cut.
  - Equivalently, $`\mathcal G`$ is connected and every internal line lies on a loop.
- **Subgraph**: a nonempty set $`I(\gamma)\subseteq I(\mathcal G)`$ of internal lines, together with the set $`V(\gamma)`$ of their endpoints, defines a subgraph $`\gamma`$ of $`\mathcal G`$, written $`\gamma\subseteq\mathcal G`$.
  - The external lines of $`\gamma`$ are the external lines of $`\mathcal G`$ attached to $`V(\gamma)`$ and the internal lines of $`\mathcal G`$ outside $`I(\gamma)`$ with an endpoint in $`V(\gamma)`$; such an internal line with both endpoints in $`V(\gamma)`$ counts as two external lines of $`\gamma`$.
- **Spanning tree**: for connected $`\mathcal G`$, a maximal set of internal lines containing no loop.
  - Its lines connect all vertices of $`\mathcal G`$, and there are $`|V(\mathcal G)|-1`$ of them.
  - Each of the remaining $`L(\mathcal G)`$ internal lines closes exactly one loop with lines of the tree. With independent loop momenta assigned to these lines, momentum conservation at the vertices fixes the momenta of the tree lines.
- **Reduced graph**: for $`\gamma\subseteq\mathcal G`$, the reduced graph $`\mathcal G/\gamma`$ is obtained by contracting each connected component of $`\gamma`$ to a point: the lines $`I(\gamma)`$ are removed, the vertices of each connected component of $`\gamma`$ are merged into a single vertex, and all other internal and external lines of $`\mathcal G`$ are kept.
  - $`I(\mathcal G/\gamma)=I(\mathcal G)\setminus I(\gamma)`$ and $`L(\mathcal G/\gamma)=L(\mathcal G)-L(\gamma)`$.
  - If $`\mathcal G`$ is 1PI, so is $`\mathcal G/\gamma`$.
- **Renormalization part**: a 1PI subgraph $`\gamma\subseteq\mathcal G`$ whose superficial degree of divergence $`\omega(\gamma)`$, namely $`d\,L(\gamma)`$ plus the degree of the integrand of $`\gamma`$ in its loop momenta, satisfies $`\omega(\gamma)\ge0`$; $`\gamma=\mathcal G`$ is allowed.
- **Nested, disjoint, overlapping**: two subgraphs $`\gamma_1,\gamma_2\subseteq\mathcal G`$ are nested if $`\gamma_1\subseteq\gamma_2`$ or $`\gamma_2\subseteq\gamma_1`$, disjoint if $`V(\gamma_1)\cap V(\gamma_2)=\emptyset`$, and overlapping otherwise.
- **Forest**: a set of renormalization parts of $`\mathcal G`$, any two of which are nested or disjoint; the empty set is a forest.

<br><br>

<a id="r-operation-recursion"></a>
#### $`\mathcal{L}_{CT}`$ and R-Operation Recursion Formula

Original Lagrangian : $`\mathcal L`$

**1-Loop Level**

- **Divergent part**: for a 1PI graph $`\mathcal G`$, $`T\circ\mathcal G`$ is the divergent part of $`\mathcal G`$, a polynomial in the external momenta of $`\mathcal G`$.
- **Counterterm Feynman rule**: the counterterm vertex associated with $`\mathcal G`$ has the Feynman rule $`C(\mathcal G):=-T\circ\mathcal G`$.
- **Counterterm Lagrangian**: $`\mathcal L_{CT}^{(\mathcal G)}`$ is the term of the counterterm Lagrangian whose Feynman rule is $`C(\mathcal G)`$.

At one loop, the steps are:

1. From the Feynman rules of $`\mathcal L`$, find the divergent 1PI graphs $`\mathcal G`$ with $`L(\mathcal G)=1`$ and compute their divergent parts $`T\circ\mathcal G`$.
   - A one-loop 1PI graph has no renormalization part other than itself, so it diverges only if $`\omega(\mathcal G)\ge0`$.
2. For each such $`\mathcal G`$, read off $`\mathcal L_{CT}^{(\mathcal G)}`$ from its Feynman rule $`C(\mathcal G)=-T\circ\mathcal G`$: its fields are those of the external lines of $`\mathcal G`$, and each power of an external momentum in $`C(\mathcal G)`$ comes from one derivative.
3. The Lagrangian with the one-loop counterterms is

```math
\left.
\mathcal L+\sum_{\mathcal G}\mathcal L_{CT}^{(\mathcal G)},
\right.
\tag{7.1}
```

where $`\mathcal G`$ runs over the one-loop 1PI graphs of $`\mathcal L`$; a graph that does not diverge has $`T\circ\mathcal G=0`$ and contributes nothing.













<br><br>

<a id="qed-renormalization"></a>
### 7.2 QED Renormalization

**Gauge-Fixed Lagrangian**

With the covariant gauge fixing of (4.22), the QED Lagrangian (formerly Eq. 5.73) for Dirac fields $`\psi_f`$ of charge $`Q_fe`$ and mass $`m_f`$ is

```math
\left.
\mathcal L
=\sum_f\bar\psi_f\bigl(i\gamma^\mu\partial_\mu-m_f\bigr)\psi_f
-\frac14F_{\mu\nu}F^{\mu\nu}
-\frac1{2\xi}(\partial_\mu A^\mu)^2
+eA_\mu\sum_fQ_f\,\bar\psi_f\gamma^\mu\psi_f .
\right.
\tag{7.2}
```

The Faddeev--Popov ghosts decouple, as noted after (3.82).


**Feynman Rules**

The momentum-space factors contributing to $`i\mathcal M`$ are

```math
\left.
\begin{array}{l|l}
\text{element}&\text{factor}\\ \hline
\text{fermion propagator, momentum }p\text{ along the arrow}&\dfrac{i(\not p+m_f)}{p^2-m_f^2+i\varepsilon}\\[12pt]
\text{photon propagator}&\dfrac{-i}{p^2+i\varepsilon}\left[\eta_{\mu\nu}-(1-\xi)\dfrac{p_\mu p_\nu}{p^2+i\varepsilon}\right]\\[12pt]
\text{fermion-photon vertex}&ieQ_f\gamma^\mu\\[4pt]
\text{incoming / outgoing fermion}&u^s(p)\ /\ \bar u^s(p)\\
\text{incoming / outgoing antifermion}&\bar v^s(p)\ /\ v^s(p)\\
\text{incoming / outgoing photon}&\epsilon^r_\mu(p)\ /\ \epsilon^{r*}_\mu(p)
\end{array}
\right.
\tag{7.3}
```

For the electron, $`Q_f=-1`$ and the vertex is $`-ie\gamma^\mu`$. Along each fermion line, write the factors in the order opposite to the arrow, so that the spinor indices form a matrix product. Impose four-momentum conservation at every vertex and integrate each loop momentum with $`\int d^4\ell/(2\pi)^4`$, continued to $`\int d^d\ell/(2\pi)^d`$ in $`d=4-\epsilon`$ dimensions. Each closed fermion loop gives a factor $`-1`$ and a Dirac trace; exchanging identical external fermions changes the sign, as in [Section 4.3](#feynman-diagrams).

**Tree Level: $`e^+e^-\to q\bar q`$**

<p align="center"><img src="figures/ee-to-qqbar.svg" alt="Tree-level s-channel diagram for e+ e- to q qbar" width="440"></p>

Time runs from left to right. Arrows on the fermion lines show the fermion-number flow; grey arrows show the four-momenta.

Label the spins of $`e^-,e^+,q,\bar q`$ by $`s,s',r,r'`$ and the colors of $`q,\bar q`$ by $`c,c'\in\{1,2,3\}`$; the photon vertex is diagonal in color, and $`p_1+p_2=k_1+k_2`$. Reading each fermion line against its arrow with (7.3),

```math
\left.
\begin{aligned}
i\mathcal M
={}&\bigl[\bar v^{s'}(p_2)\,(-ie\gamma^\mu)\,u^s(p_1)\bigr]\,
\frac{-i}{(p_1+p_2)^2+i\varepsilon}
\left[\eta_{\mu\nu}-(1-\xi)\frac{(p_1+p_2)_\mu(p_1+p_2)_\nu}{(p_1+p_2)^2+i\varepsilon}\right]\\[6pt]
&\times\bigl[\bar u^r(k_1)\,(ieQ_q\gamma^\nu)\,v^{r'}(k_2)\bigr]\,\delta_{cc'} .
\end{aligned}
\right.
\tag{7.4}
```


**Superficial Degree of Divergence**

For a connected QED graph, let $`V`$ be the number of vertices, $`I_\gamma,I_F`$ the numbers of internal photon and fermion lines, and $`E_\gamma,E_F`$ the numbers of external photon and fermion lines. Each vertex of (7.2) joins two fermion lines and one photon line and carries no derivative. Counting line ends, and counting powers of loop momenta at $`d=4`$ with photon propagators $`\sim\ell^{-2}`$ and fermion propagators $`\sim\ell^{-1}`$,

```math
\left.
2V=2I_F+E_F,\qquad V=2I_\gamma+E_\gamma,\qquad L=I_\gamma+I_F-V+1.
\right.
\tag{7.5}
```

The superficial degree of divergence is

```math
\left.
\omega=4L-2I_\gamma-I_F=2I_\gamma+3I_F-4V+4 .
\right.
\tag{7.6}
```

Eliminating $`I_\gamma=\tfrac12(V-E_\gamma)`$ and $`I_F=V-\tfrac12E_F`$,

```math
\left.
\omega=4-E_\gamma-\frac32E_F .
\right.
\tag{7.7}
```

The dependence on $`V`$ cancels because $`[e]=0`$ in four dimensions.

**Two External Legs**

Every vertex conserves fermion number, so $`E_F`$ is even and two external legs means $`(E_F,E_\gamma)=(2,0)`$ or $`(0,2)`$. Let $`-i\Sigma(p)`$ and $`i\Pi^{\mu\nu}(p)`$ be the sums of amputated 1PI graphs with two external fermion lines and with two external photon lines, where $`p`$ is the external momentum.

**(1) Fermion Propagator**

```math
\left.
E_F=2,\qquad E_\gamma=0\qquad\Longrightarrow\qquad\omega=1 .
\right.
\tag{7.8}
```

<p align="center"><img src="figures/fermion-self-energy.svg" alt="One-loop fermion self-energy" width="322"></p>

The one-loop graph of $`-i\Sigma(p)`$ for a fermion $`f`$: the internal fermion carries $`\ell`$ along its arrow and the photon carries $`p-\ell`$.

Let $`-i\Sigma_2(p)`$ be the $`O(e^2)`$ part of $`-i\Sigma(p)`$. Starting at the vertex $`\nu`$ and reading the line against the arrow with (7.3),

```math
\left.
\begin{aligned}
-i\Sigma_2(p)
=\int\frac{d^4\ell}{(2\pi)^4}\,
&(ieQ_f\gamma^\nu)\,\frac{i(\not\ell+m_f)}{\ell^2-m_f^2+i\varepsilon}\,(ieQ_f\gamma^\mu)\\[6pt]
&\times\frac{-i}{(p-\ell)^2+i\varepsilon}\left[\eta_{\mu\nu}-(1-\xi)\frac{(p-\ell)_\mu(p-\ell)_\nu}{(p-\ell)^2+i\varepsilon}\right].
\end{aligned}
\right.
\tag{7.9}
```

For a quark, (7.9) multiplies the identity in color.

In $`d=4-\epsilon`$ dimensions, replace $`d^4\ell/(2\pi)^4`$ by $`d^d\ell/(2\pi)^d`$, let the coupling carry the factor of $`\mu`$, $`e\to\mu^{\epsilon/2}e`$, and continue the $`\gamma`$ matrices to $`d`$ dimensions with $`\{\gamma^\mu,\gamma^\nu\}=2\eta^{\mu\nu}I_4`$ and $`\eta^\mu{}_\mu=d`$. Collecting $`(ieQ_f)^2\,i\,(-i)=-e^2Q_f^2`$ and using $`\gamma^\nu\gamma_\nu=d\,I_4`$, $`\gamma^\nu\not a\gamma_\nu=-(d-2)\not a`$ and, for $`\ell=p-k`$, $`\not k(\not\ell+m_f)\not k=2(k\cdot p)\not k+k^2(m_f-\not p-\not k)`$, where $`k^2`$ cancels one factor $`\mathcal P_\gamma`$,

```math
\left.
\begin{aligned}
-i\Sigma_2(p)
={}&-\mu^{\epsilon}e^2Q_f^2\int\frac{d^d\ell}{(2\pi)^d}\left[
\frac{\gamma^\nu(\not\ell+m_f)\gamma_\nu}{\mathcal P_1\mathcal P_\gamma}
-(1-\xi)\,\frac{\not k(\not\ell+m_f)\not k}{\mathcal P_1\mathcal P_\gamma^2}\right]\\
={}&-\mu^{\epsilon}e^2Q_f^2\int\frac{d^d\ell}{(2\pi)^d}\biggl\{
\frac{d\,m_f-(d-2)\not\ell}{\mathcal P_1\mathcal P_\gamma}
-(1-\xi)\biggl[\frac{m_f-\not p-\not k}{\mathcal P_1\mathcal P_\gamma}
+\frac{2(k\cdot p)\not k}{\mathcal P_1\mathcal P_\gamma^2}\biggr]\biggr\}.
\end{aligned}
\right.
\tag{7.10}
```

The denominator factors and photon momentum are

```math
\left.
\mathcal P_1:={}\ell^2-m_f^2+i\varepsilon,\qquad
\mathcal P_\gamma:=k^2+i\varepsilon,\qquad
k:=p-\ell .
\right.
\tag{7.11}
```

Combine the denominators with a Feynman parameter $`x`$:

```math
\left.
\begin{aligned}
\frac{1}{\mathcal P_1\mathcal P_\gamma}
&=\int_0^1\frac{dx}{\bigl[x\mathcal P_\gamma+(1-x)\mathcal P_1\bigr]^2},\\
\frac{1}{\mathcal P_1\mathcal P_\gamma^2}
&=\int_0^1\frac{2x\,dx}{\bigl[x\mathcal P_\gamma+(1-x)\mathcal P_1\bigr]^3}.
\end{aligned}
\right.
\tag{7.12}
```

The combined denominator is

```math
\left.
x\mathcal P_\gamma+(1-x)\mathcal P_1
=(\ell-xp)^2-\Delta_{\Sigma,f}+i\varepsilon,\qquad
\Delta_{\Sigma,f}:=(1-x)\bigl(m_f^2-xp^2\bigr).
\right.
\tag{7.13}
```

Shift $`\ell\to\ell+xp`$, so that $`k\to(1-x)p-\ell`$, drop the terms odd in $`\ell`$, and replace $`\ell^\mu\ell^\nu`$ by $`\eta^{\mu\nu}\ell^2/d`$. The numerators of (7.10) become

```math
\left.
\begin{aligned}
d\,m_f-(d-2)\not\ell\ &\to\ d\,m_f-(d-2)x\not p,\\[4pt]
m_f-\not p-\not k\ &\to\ m_f-(2-x)\not p,\\[4pt]
2(k\cdot p)\not k\ &\to\ 2(1-x)^2p^2\not p+2(p\cdot\ell)\not\ell
\ \to\ 2(1-x)^2p^2\not p+\frac2d\,\ell^2\not p,
\end{aligned}
\right.
\tag{7.14}
```

so that

```math
\left.
\begin{aligned}
-i\Sigma_2(p)
={}&-\mu^{\epsilon}e^2Q_f^2\int_0^1dx\int\frac{d^d\ell}{(2\pi)^d}\,\biggl\{
\frac{d\,m_f-(d-2)x\not p-(1-\xi)\bigl[m_f-(2-x)\not p\bigr]}{\bigl(\ell^2-\Delta_{\Sigma,f}+i\varepsilon\bigr)^2}\\[6pt]
&-(1-\xi)\,\frac{2x\bigl[2(1-x)^2p^2+\frac2d\,\ell^2\bigr]\not p}{\bigl(\ell^2-\Delta_{\Sigma,f}+i\varepsilon\bigr)^3}\biggr\}.
\end{aligned}
\right.
\tag{7.15}
```

After Wick rotation, for $`\Delta>0`$ and continued to $`\Delta<0`$ through $`\Delta-i\varepsilon`$, with $`n=2,3`$,

```math
\left.
\begin{aligned}
\int\frac{d^d\ell}{(2\pi)^d}\,\frac{1}{(\ell^2-\Delta+i\varepsilon)^n}
&=\frac{(-1)^n\,i}{(4\pi)^{d/2}}\,\frac{\Gamma\bigl(n-\frac d2\bigr)}{\Gamma(n)}\,(\Delta-i\varepsilon)^{\frac d2-n},\\[6pt]
\int\frac{d^d\ell}{(2\pi)^d}\,\frac{\ell^2}{(\ell^2-\Delta+i\varepsilon)^n}
&=\frac{(-1)^{n-1}\,i}{(4\pi)^{d/2}}\,\frac d2\,\frac{\Gamma\bigl(n-1-\frac d2\bigr)}{\Gamma(n)}\,(\Delta-i\varepsilon)^{\frac d2-n+1}.
\end{aligned}
\right.
\tag{7.16}
```

Applying (7.16) to (7.15),

```math
\left.
\begin{aligned}
\Sigma_2(p)
={}&\frac{\mu^{\epsilon}e^2Q_f^2}{(4\pi)^{d/2}}\int_0^1dx\,\biggl\{
\Bigl[d\,m_f-(d-2)x\not p-(1-\xi)\bigl(m_f-2(1-x)\not p\bigr)\Bigr]\\[6pt]
&\times\Gamma\Bigl(2-\frac d2\Bigr)(\Delta_{\Sigma,f}-i\varepsilon)^{\frac d2-2}\\[6pt]
&+2(1-\xi)\,x(1-x)^2p^2\not p\;
\Gamma\Bigl(3-\frac d2\Bigr)(\Delta_{\Sigma,f}-i\varepsilon)^{\frac d2-3}\biggr\}.
\end{aligned}
\right.
\tag{7.17}
```

With $`d=4-\epsilon`$, $`\Gamma(\epsilon/2)=2/\epsilon-\gamma_E+O(\epsilon)`$ and $`2/\bar\epsilon:=2/\epsilon-\gamma_E+\ln4\pi`$,

```math
\left.
\begin{aligned}
\Sigma_2(p)={}&\frac{e^2Q_f^2}{16\pi^2}\int_0^1dx\,\biggl\{
\Bigl[4m_f-2x\not p-(1-\xi)\bigl(m_f-2(1-x)\not p\bigr)\Bigr]
\left[\frac2{\bar\epsilon}-\ln\frac{\Delta_{\Sigma,f}-i\varepsilon}{\mu^2}\right]\\[6pt]
&-2m_f+2x\not p+\frac{2(1-\xi)\,x(1-x)\,p^2\not p}{m_f^2-xp^2-i\varepsilon}\biggr\}+O(\epsilon)\\[6pt]
={}&\frac{e^2Q_f^2}{16\pi^2}\,\frac2\epsilon\,\bigl[(3+\xi)m_f-\xi\not p\bigr]+(\text{finite as }\epsilon\to0).
\end{aligned}
\right.
\tag{7.18}
```

**(2) Photon Propagator**

```math
\left.
E_\gamma=2,\qquad E_F=0\qquad\Longrightarrow\qquad\omega=2 .
\right.
\tag{7.19}
```

<p align="center"><img src="figures/photon-self-energy.svg" alt="One-loop photon self-energy" width="298"></p>

The one-loop graph of $`i\Pi^{\mu\nu}(p)`$, with a closed loop of a fermion $`f`$: the loop momenta $`\ell+p`$ and $`\ell`$ run along the arrows.

Let $`i\Pi_2^{\mu\nu}(p)`$ be the $`O(e^2)`$ part of $`i\Pi^{\mu\nu}(p)`$. Starting at the vertex $`\mu`$ and reading the loop against the arrows with (7.3),

```math
\left.
\begin{aligned}
i\Pi_2^{\mu\nu}(p)
=\sum_fN_{\mathrm c,f}\,(-1)\int\frac{d^4\ell}{(2\pi)^4}\,
\mathop{\rm tr}\nolimits \biggl[
&(ieQ_f\gamma^\mu)\,\frac{i(\not\ell+m_f)}{\ell^2-m_f^2+i\varepsilon}\\[6pt]
&\times(ieQ_f\gamma^\nu)\,\frac{i(\not\ell+\not p+m_f)}{(\ell+p)^2-m_f^2+i\varepsilon}\biggr],
\end{aligned}
\right.
\tag{7.20}
```

where the factor $`-1`$ and the Dirac trace come from the closed fermion loop, and $`N_{\mathrm c,f}`$ is the number of colors of $`f`$ ($`1`$ for a lepton, $`3`$ for a quark) from the color trace.

In $`d=4-\epsilon`$ dimensions, replace $`d^4\ell/(2\pi)^4`$ by $`d^d\ell/(2\pi)^d`$ and let the coupling carry the factor of $`\mu`$, $`e\to\mu^{\epsilon/2}e`$. Collecting $`(-1)(ieQ_f)^2i^2=-e^2Q_f^2`$ and using $`\mathop{\rm tr}\nolimits (\gamma^\mu\gamma^\nu)=4\eta^{\mu\nu}`$, $`\mathop{\rm tr}\nolimits (\gamma^\mu\gamma^\rho\gamma^\nu\gamma^\sigma)=4(\eta^{\mu\rho}\eta^{\nu\sigma}-\eta^{\mu\nu}\eta^{\rho\sigma}+\eta^{\mu\sigma}\eta^{\rho\nu})`$ and the vanishing of traces of an odd number of $`\gamma`$ matrices,

```math
\left.
\begin{aligned}
i\Pi_2^{\mu\nu}(p)
={}&-\mu^{\epsilon}e^2\sum_fN_{\mathrm c,f}Q_f^2\int\frac{d^d\ell}{(2\pi)^d}\,
\frac{\mathop{\rm tr}\nolimits \bigl[\gamma^\mu(\not\ell+m_f)\gamma^\nu(\not\ell+\not p+m_f)\bigr]}{\mathcal P_1\mathcal P_2}\\
={}&-4\mu^{\epsilon}e^2\sum_fN_{\mathrm c,f}Q_f^2\int\frac{d^d\ell}{(2\pi)^d}\,\frac{1}{\mathcal P_1\mathcal P_2}\\
&\times\Bigl\{\ell^\mu(\ell+p)^\nu+\ell^\nu(\ell+p)^\mu-\eta^{\mu\nu}\bigl[\ell\cdot(\ell+p)-m_f^2\bigr]\Bigr\}.
\end{aligned}
\right.
\tag{7.21}
```

The two fermion denominators are

```math
\left.
\mathcal P_1:={}\ell^2-m_f^2+i\varepsilon,\qquad
\mathcal P_2:=(\ell+p)^2-m_f^2+i\varepsilon .
\right.
\tag{7.22}
```

Combine the denominators with a Feynman parameter $`x`$:

```math
\left.
\begin{aligned}
\frac{1}{\mathcal P_1\mathcal P_2}
&=\int_0^1\frac{dx}{\bigl[x\mathcal P_2+(1-x)\mathcal P_1\bigr]^2}
=\int_0^1\frac{dx}{\bigl[(\ell+xp)^2-\Delta_f+i\varepsilon\bigr]^2},\\[6pt]
\Delta_f&:=m_f^2-x(1-x)p^2 .
\end{aligned}
\right.
\tag{7.23}
```

Shift $`\ell\to\ell-xp`$ and drop the terms odd in $`\ell`$, which integrate to zero; then replace $`\ell^\mu\ell^\nu`$ by $`\eta^{\mu\nu}\ell^2/d`$ under the integral. The numerator of (7.21) becomes

```math
\left.
\begin{aligned}
&\ell^\mu(\ell+p)^\nu+\ell^\nu(\ell+p)^\mu-\eta^{\mu\nu}\bigl[\ell\cdot(\ell+p)-m_f^2\bigr]\\[4pt]
&\quad\to\ 2\ell^\mu\ell^\nu-\eta^{\mu\nu}\ell^2-2x(1-x)p^\mu p^\nu+\eta^{\mu\nu}\bigl[x(1-x)p^2+m_f^2\bigr]\\[4pt]
&\quad\to\ 2x(1-x)\bigl(p^2\eta^{\mu\nu}-p^\mu p^\nu\bigr)+\eta^{\mu\nu}\Bigl[\frac{2-d}{d}\,\ell^2+\Delta_f\Bigr],
\end{aligned}
\right.
\tag{7.24}
```

so that

```math
\left.
\begin{aligned}
i\Pi_2^{\mu\nu}(p)
={}&-4\mu^{\epsilon}e^2\sum_fN_{\mathrm c,f}Q_f^2\int_0^1dx\int\frac{d^d\ell}{(2\pi)^d}\,
\frac{1}{\bigl(\ell^2-\Delta_f+i\varepsilon\bigr)^2}\\[6pt]
&\times\Bigl\{2x(1-x)\bigl(p^2\eta^{\mu\nu}-p^\mu p^\nu\bigr)+\eta^{\mu\nu}\Bigl[\frac{2-d}{d}\,\ell^2+\Delta_f\Bigr]\Bigr\}.
\end{aligned}
\right.
\tag{7.25}
```

After Wick rotation, for $`\Delta>0`$ and continued to $`\Delta<0`$ through $`\Delta-i\varepsilon`$,

```math
\left.
\begin{aligned}
\int\frac{d^d\ell}{(2\pi)^d}\,\frac{1}{(\ell^2-\Delta+i\varepsilon)^2}
&=\frac{i}{(4\pi)^{d/2}}\,\Gamma\Bigl(2-\frac d2\Bigr)(\Delta-i\varepsilon)^{\frac d2-2},\\
\int\frac{d^d\ell}{(2\pi)^d}\,\frac{\ell^2}{(\ell^2-\Delta+i\varepsilon)^2}
&=-\frac{i}{(4\pi)^{d/2}}\,\frac d2\,\Gamma\Bigl(1-\frac d2\Bigr)(\Delta-i\varepsilon)^{\frac d2-1}.
\end{aligned}
\right.
\tag{7.26}
```

Their combination in the term proportional to $`\eta^{\mu\nu}`$ is

```math
\left.
\int\frac{d^d\ell}{(2\pi)^d}\,\frac{\frac{2-d}{d}\,\ell^2+\Delta}{(\ell^2-\Delta+i\varepsilon)^2}
=\frac{i\,(\Delta-i\varepsilon)^{\frac d2-1}}{(4\pi)^{d/2}}\Bigl[\Bigl(\frac d2-1\Bigr)\Gamma\Bigl(1-\frac d2\Bigr)+\Gamma\Bigl(2-\frac d2\Bigr)\Bigr]=0,
\right.
\tag{7.27}
```

where the cancellation uses $`\Gamma(2-\tfrac d2)=(1-\tfrac d2)\Gamma(1-\tfrac d2)`$. Only the transverse term of (7.25) survives:

```math
\left.
\begin{aligned}
i\Pi_2^{\mu\nu}(p)
={}&-4\mu^{\epsilon}e^2\sum_fN_{\mathrm c,f}Q_f^2\int_0^1dx\,2x(1-x)\bigl(p^2\eta^{\mu\nu}-p^\mu p^\nu\bigr)\\[6pt]
&\times\frac{i}{(4\pi)^{d/2}}\,\Gamma\Bigl(2-\frac d2\Bigr)(\Delta_f-i\varepsilon)^{\frac d2-2} .
\end{aligned}
\right.
\tag{7.28}
```

With $`d=4-\epsilon`$, $`\Gamma(\epsilon/2)=2/\epsilon-\gamma_E+O(\epsilon)`$ and $`2/\bar\epsilon`$ as in (7.18),

```math
\left.
\begin{aligned}
\Pi_2^{\mu\nu}(p)&=\bigl(p^2\eta^{\mu\nu}-p^\mu p^\nu\bigr)\,\Pi_2(p^2),\\[6pt]
\Pi_2(p^2)&=-\frac{e^2}{2\pi^2}\sum_fN_{\mathrm c,f}Q_f^2\int_0^1dx\,x(1-x)\left[\frac2{\bar\epsilon}-\ln\frac{\Delta_f-i\varepsilon}{\mu^2}\right]+O(\epsilon).
\end{aligned}
\right.
\tag{7.29}
```

**Three External Legs**

Three external legs means $`(E_F,E_\gamma)=(2,1)`$ or $`(0,3)`$. Let $`ieQ_f\Gamma^\mu(p',p)`$ be the sum of amputated 1PI graphs with an incoming fermion of momentum $`p`$, an outgoing fermion of momentum $`p':=p+q`$, and an incoming photon of momentum $`q`$ and index $`\mu`$. Write $`\Gamma^\mu=\gamma^\mu+\Lambda^\mu`$.

**(1) Vertex**

```math
\left.
E_F=2,\qquad E_\gamma=1\qquad\Longrightarrow\qquad\omega=0 .
\right.
\tag{7.30}
```

<p align="center"><img src="figures/vertex.svg" alt="One-loop QED vertex" width="370"></p>

The one-loop graph of $`ieQ_f\Lambda^\mu(p',p)`$ for a fermion $`f`$: the internal fermions carry $`\ell`$ and $`\ell+q`$ along their arrows and the internal photon carries $`p-\ell`$.

Let $`\Lambda_2^\mu(p',p)`$ be the $`O(e^2)`$ part of $`\Lambda^\mu(p',p)`$. Starting at the vertex $`\nu`$ and reading the line against the arrow with (7.3),

```math
\left.
\begin{aligned}
ieQ_f\Lambda_2^\mu(p',p)
=\int\frac{d^4\ell}{(2\pi)^4}\,
&(ieQ_f\gamma^\nu)\,\frac{i(\not\ell+\not q+m_f)}{(\ell+q)^2-m_f^2+i\varepsilon}\,(ieQ_f\gamma^\mu)\\[6pt]
&\times\frac{i(\not\ell+m_f)}{\ell^2-m_f^2+i\varepsilon}\,(ieQ_f\gamma^\rho)\\[6pt]
&\times\frac{-i}{(p-\ell)^2+i\varepsilon}\left[\eta_{\nu\rho}-(1-\xi)\frac{(p-\ell)_\nu(p-\ell)_\rho}{(p-\ell)^2+i\varepsilon}\right].
\end{aligned}
\right.
\tag{7.31}
```

For a quark, (7.31) multiplies the identity in color.

In $`d=4-\epsilon`$ dimensions, continue as for (7.10), with the stripped coupling $`ieQ_f`$ also carrying $`\mu^{\epsilon/2}`$. Collecting $`(ieQ_f)^3\,i\cdot i\cdot(-i)=(ieQ_f)(-ie^2Q_f^2)`$,

```math
\left.
\begin{aligned}
\Lambda_2^\mu(p',p)
={}&-i\mu^{\epsilon}e^2Q_f^2\int\frac{d^d\ell}{(2\pi)^d}\biggl[
\frac{\gamma^\nu(\not\ell'+m_f)\gamma^\mu(\not\ell+m_f)\gamma_\nu}{\mathcal P_1\mathcal P_1'\mathcal P_\gamma}\\
&-(1-\xi)\,\frac{\not k(\not\ell'+m_f)\gamma^\mu(\not\ell+m_f)\not k}{\mathcal P_1\mathcal P_1'\mathcal P_\gamma^2}\biggr].
\end{aligned}
\right.
\tag{7.32}
```

The momenta and denominator factors are

```math
\left.
\begin{aligned}
\ell':={}&\ell+q,\qquad k:=p-\ell,\\
\mathcal P_1:={}&\ell^2-m_f^2+i\varepsilon,\qquad
\mathcal P_1':=\ell'^2-m_f^2+i\varepsilon,\qquad
\mathcal P_\gamma:=k^2+i\varepsilon .
\end{aligned}
\right.
\tag{7.33}
```

Combine the denominators with Feynman parameters $`x,y,z`$:

```math
\left.
\begin{aligned}
\frac{1}{\mathcal P_1\mathcal P_1'\mathcal P_\gamma}
&=2\int dF\,\frac{1}{\bigl[x\mathcal P_1+y\mathcal P_1'+z\mathcal P_\gamma\bigr]^3},\\
\frac{1}{\mathcal P_1\mathcal P_1'\mathcal P_\gamma^2}
&=6\int dF\,\frac{z}{\bigl[x\mathcal P_1+y\mathcal P_1'+z\mathcal P_\gamma\bigr]^4}.
\end{aligned}
\right.
\tag{7.34}
```

The simplex measure is

```math
\left.
\int dF:=\int_0^1dx\int_0^1dy\int_0^1dz\;\delta(x+y+z-1).
\right.
\tag{7.35}
```

Completing the square gives

```math
\left.
\begin{aligned}
x\mathcal P_1+y\mathcal P_1'+z\mathcal P_\gamma
&=(\ell+yq-zp)^2-\Delta_{V,f}+i\varepsilon,\\
\Delta_{V,f}&:=(1-z)m_f^2-xz\,p^2-yz\,p'^2-xy\,q^2 .
\end{aligned}
\right.
\tag{7.36}
```

Shift $`\ell\to\ell+A`$, so that $`\ell'\to\ell+A'`$ and $`k\to K-\ell`$, with $`A:=(1-x)p-yp'`$, $`A':=(1-y)p'-xp`$ and $`K:=xp+yp'`$. Drop the terms odd in $`\ell`$ and replace $`\ell^\alpha\ell^\beta`$ by $`\eta^{\alpha\beta}\ell^2/d`$; with $`\not\ell\not\ell=\ell^2`$, the numerators of (7.32) become

```math
\left.
\begin{aligned}
\gamma^\nu(\not\ell'+m_f)\gamma^\mu(\not\ell+m_f)\gamma_\nu\ &\to\ \frac{(d-2)^2}{d}\,\ell^2\gamma^\mu+N^\mu,\\
\not k(\not\ell'+m_f)\gamma^\mu(\not\ell+m_f)\not k\ &\to\ (\ell^2)^2\gamma^\mu+\ell^2N_2^\mu+N_0^\mu.
\end{aligned}
\right.
\tag{7.37}
```

The numerator coefficients are

```math
\left.
\begin{aligned}
N^\mu&:=\gamma^\nu(\not A'+m_f)\gamma^\mu(\not A+m_f)\gamma_\nu,\\
N_0^\mu&:=\not K(\not A'+m_f)\gamma^\mu(\not A+m_f)\not K,\\
N_2^\mu&:=-\gamma^\mu(\not A+m_f)\not K-\not K(\not A'+m_f)\gamma^\mu\\
&\quad\ +\frac1d\Bigl[N^\mu-(d-2)\not K\gamma^\mu\not K\\
&\qquad\quad-\gamma^\nu(\not A'+m_f)\gamma^\mu\gamma_\nu\not K-\not K\gamma^\nu\gamma^\mu(\not A+m_f)\gamma_\nu\Bigr],
\end{aligned}
\right.
\tag{7.38}
```

so that

```math
\left.
\begin{aligned}
\Lambda_2^\mu(p',p)
={}&-i\mu^{\epsilon}e^2Q_f^2\int dF\int\frac{d^d\ell}{(2\pi)^d}\,\biggl\{
\frac{2\bigl[\frac{(d-2)^2}{d}\,\ell^2\gamma^\mu+N^\mu\bigr]}{\bigl(\ell^2-\Delta_{V,f}+i\varepsilon\bigr)^3}\\[6pt]
&-6(1-\xi)\,z\,\frac{(\ell^2)^2\gamma^\mu+\ell^2N_2^\mu+N_0^\mu}{\bigl(\ell^2-\Delta_{V,f}+i\varepsilon\bigr)^4}\biggr\}.
\end{aligned}
\right.
\tag{7.39}
```

After Wick rotation, for $`\Delta>0`$ and continued to $`\Delta<0`$ through $`\Delta-i\varepsilon`$, the integrals (7.16) generalize to

```math
\left.
\int\frac{d^d\ell}{(2\pi)^d}\,\frac{(\ell^2)^a}{(\ell^2-\Delta+i\varepsilon)^n}
=\frac{(-1)^{n+a}\,i}{(4\pi)^{d/2}}\,
\frac{\Gamma\bigl(a+\frac d2\bigr)\,\Gamma\bigl(n-a-\frac d2\bigr)}{\Gamma\bigl(\frac d2\bigr)\,\Gamma(n)}\,
(\Delta-i\varepsilon)^{\frac d2+a-n}.
\right.
\tag{7.40}
```

Applying (7.40) to (7.39),

```math
\left.
\begin{aligned}
\Lambda_2^\mu(p',p)
={}&\frac{\mu^{\epsilon}e^2Q_f^2}{(4\pi)^{d/2}}\int dF\,\biggl\{
\Bigl[\frac{(d-2)^2}{2}-(1-\xi)\,z\,\frac{d(d+2)}{4}\Bigr]
\Gamma\Bigl(2-\frac d2\Bigr)(\Delta_{V,f}-i\varepsilon)^{\frac d2-2}\,\gamma^\mu\\[6pt]
&-\Gamma\Bigl(3-\frac d2\Bigr)(\Delta_{V,f}-i\varepsilon)^{\frac d2-3}
\Bigl[N^\mu-(1-\xi)\,z\,\frac d2\,N_2^\mu\Bigr]\\[6pt]
&-(1-\xi)\,z\,\Gamma\Bigl(4-\frac d2\Bigr)(\Delta_{V,f}-i\varepsilon)^{\frac d2-4}\,N_0^\mu\biggr\}.
\end{aligned}
\right.
\tag{7.41}
```

With $`d=4-\epsilon`$, $`\Gamma(\epsilon/2)=2/\epsilon-\gamma_E+O(\epsilon)`$, $`2/\bar\epsilon`$ as in (7.18), and $`N^\mu`$, $`N_2^\mu`$ in the finite terms taken at $`d=4`$,

```math
\left.
\begin{aligned}
\Lambda_2^\mu(p',p)={}&\frac{e^2Q_f^2}{16\pi^2}\int dF\,\biggl\{
\bigl[2-6(1-\xi)z\bigr]\gamma^\mu\left[\frac2{\bar\epsilon}-\ln\frac{\Delta_{V,f}-i\varepsilon}{\mu^2}\right]
-\bigl[4-5(1-\xi)z\bigr]\gamma^\mu\\
&-\frac{N^\mu-2(1-\xi)z\,N_2^\mu}{\Delta_{V,f}-i\varepsilon}
-\frac{(1-\xi)z\,N_0^\mu}{(\Delta_{V,f}-i\varepsilon)^2}\biggr\}+O(\epsilon)\\
={}&\frac{e^2Q_f^2}{16\pi^2}\,\frac2\epsilon\,\xi\gamma^\mu+(\text{finite as }\epsilon\to0).
\end{aligned}
\right.
\tag{7.42}
```

The numerator coefficients in the finite terms reduce to

```math
\left.
\begin{aligned}
N^\mu\big|_{d=4}={}&-2\not A\gamma^\mu\not A'+4m_f(A+A')^\mu-2m_f^2\gamma^\mu,\\
N_2^\mu\big|_{d=4}={}&\frac14N^\mu\big|_{d=4}-\gamma^\mu\not A\not K-\not K\not A'\gamma^\mu-\frac12\not K\gamma^\mu\not K-(A+A')^\mu\not K-m_fK^\mu .
\end{aligned}
\right.
\tag{7.43}
```

For $`m_f>0`$ the parameter integrals converge at nonexceptional Euclidean momenta. At real Minkowski momenta the Feynman prescription defines the boundary value, which can be singular at a pinch even with both fermion legs off shell. For $`p^2=p'^2=m_f^2`$ the endpoint $`z\to1`$ can give a logarithmic soft divergence. With (7.18), the results satisfy $`q_\mu\Lambda_2^\mu(p+q,p)=\Sigma_2(p)-\Sigma_2(p+q)`$, as required by the Ward identity.

**(2) Three Photons**

```math
\left.
E_\gamma=3,\qquad E_F=0\qquad\Longrightarrow\qquad\omega=1 .
\right.
\tag{7.44}
```

The graphs with the two orientations of the fermion loop cancel (Furry's theorem), so the sum of 1PI graphs with three external photons vanishes.

<br><br>





































<a id="qft-ch8"></a>
## 8. Cosmology

<a id="geometry-of-the-universe"></a>
### 8.1 Geometry of the Universe

<a id="cosmology-experimental-facts"></a>
#### Experimental Facts

1. Hubble's law: the universe is expanding.
2. The cosmic microwave background (CMB) is isotropic.
3. The large-scale distribution of galaxies is homogeneous.

<br><br>

<a id="flrw-metric"></a>
#### FLRW Metric

```math
\left.
ds^2=dt^2-a(t)^2\left[\frac{dr^2}{1-kr^2}+r^2\bigl(d\theta^2+\sin^2\theta\,d\phi^2\bigr)\right]
\right.
\tag{8.1}
```

<br><br>

<a id="evolution-of-the-universe"></a>
### 8.2 Evolution of the Universe

<a id="cosmology-dynamics"></a>
#### Dynamics

```math
\left.
\left(\frac{\dot a}{a}\right)^2=\frac{8\pi G}{3}\rho-\frac{k}{a^2}
\right.
\tag{8.2}
```

<br><br>

<a id="dark-matter"></a>
#### Dark Matter

**Experimental Results**

<br><br>

<a id="dark-energy"></a>
#### Dark Energy

<br><br>

<a id="cosmic-evolution"></a>
#### Cosmic Evolution

1. Radiation-dominated era (the early universe)
2. Matter-dominated era
3. Dark-energy-dominated era

<br><br>

<a id="boltzmann-equation"></a>
### 8.3 Boltzmann Equation

<br><br>

## Appendix A. Summary of Feynman Rules

<a id="sm-feynman-rules"></a>
### A.1 Feynman Diagrams of the Standard Model

**Scope and Gauge**

- **Theory**: the minimal Standard Model of [Section 5.4](#electroweak-theory) and [Section 5.5](#qcd), with gauge group $`SU(3)_c\times SU(2)_L\times U(1)_Y`$, three generations of quarks and leptons in the mass bases of Section 5.4, and the Higgs doublet $`H`$. There are no right-handed neutrinos, so the neutrinos are massless; the seesaw fields of [Chapter 6](#qft-ch6) are not included.
- **Electroweak gauge**: the unitary gauge $`H=(0,v_{\mathrm{SM}}+h)^T/\sqrt2`$ of Section 5.4, with $`v_{\mathrm{SM}}\simeq246\,\mathrm{GeV}`$. The electroweak bosons are $`W^\pm_\mu`$, $`Z_\mu`$, $`A^{\mathrm{em}}_\mu`$ and $`h`$; there are no Goldstone fields.
- **Photon and gluons**: the covariant gauge fixing of [Section 4.3](#feynman-diagrams), with one parameter $`\xi`$ for $`A^{\mathrm{em}}_\mu`$ and for the gluons $`A^a_\mu`$ of Section 5.5 (separate parameters may be used),

```math
\left.
\mathcal L_{\mathrm{gf}}=-\frac1{2\xi}\bigl(\partial^\mu A^{\mathrm{em}}_\mu\bigr)^2-\frac1{2\xi}\bigl(\partial^\mu A^a_\mu\bigr)^2 .
\right.
\tag{A.1}
```

- **Order**: tree level, with the tree-level masses of [Section 5.2](#higgs-boson) and Section 5.4.
  - Tree graphs contain no closed loops, so the Faddeev--Popov ghosts of [Section 3.4](#gauge-fixing-and-faddeev-popov-ghosts) and the counterterms of [Chapter 7](#qft-ch7) do not enter.
  - These rules are not a loop-ready set: loop calculations in a renormalizable gauge need additional Goldstone, ghost and counterterm rules, which are not given here.
  - Widths are not included. The propagators below are the fixed-order tree-level ones; predictions near the $`W^\pm`$, $`Z`$, $`h`$ or $`t`$ resonance require an appropriate treatment of the width, such as a resummation of the self-energy.

These choices hold only in this subsection.

**Fields and Free Lagrangian**

- **Fermions**: $`\psi_f`$ as in the neutral currents of Section 5.4: $`\psi_f=q_f`$ for $`f=u,d,s,c,b,t`$ (color triplets), $`\psi_f=l_f`$ for $`f=e,\mu,\tau`$, and $`\psi_{\nu_\alpha}=\nu_{\alpha L}`$. Here $`m_f`$ is the mass of $`\psi_f`$, with $`m_{\nu_\alpha}=0`$; $`Q_f`$ is the charge of [Section 5.4](#qed), and $`T_f^3`$ is that of Section 5.4.
- **Vector fields**: $`A^{\mathrm{em}}_\mu`$, $`Z_\mu`$, $`W^\pm_\mu`$ of Section 5.4 and the gluons $`A^a_\mu`$, $`a=1,\ldots,8`$. For each of them write $`X_{\mu\nu}:=\partial_\mu X_\nu-\partial_\nu X_\mu`$.
- **Scalar**: the Higgs field $`h`$.

Inverting the definitions of $`W^\pm_\mu`$, $`Z_\mu`$ and $`A^{\mathrm{em}}_\mu`$ in Section 5.4,

```math
\left.
W^1_\mu=\frac{W^+_\mu+W^-_\mu}{\sqrt2},\qquad
W^2_\mu=\frac{i\bigl(W^+_\mu-W^-_\mu\bigr)}{\sqrt2}.
\right.
\tag{A.2}
```

The neutral fields are

```math
\left.
W^3_\mu=c_WZ_\mu+s_WA^{\mathrm{em}}_\mu,\qquad
B_\mu=-s_WZ_\mu+c_WA^{\mathrm{em}}_\mu .
\right.
\tag{A.3}
```

Since $`W^1_\mu W^{1\nu}+W^2_\mu W^{2\nu}=W^+_\mu W^{-\nu}+W^-_\mu W^{+\nu}`$ and $`(W^3_\mu,B_\mu)\mapsto(Z_\mu,A^{\mathrm{em}}_\mu)`$ is a rotation, the quadratic parts of the gauge kinetic terms, the mass terms of the Gauge-Boson Masses part of Section 5.4, the Higgs mass of Section 5.2 and $`\mathcal L_{\mathrm{gf}}`$ give

```math
\left.
\begin{aligned}
\mathcal L_0={}&\sum_f\bar\psi_f\bigl(i\gamma^\mu\partial_\mu-m_f\bigr)\psi_f
-\frac14A^{\mathrm{em}}_{\mu\nu}A^{\mathrm{em}\,\mu\nu}-\frac1{2\xi}\bigl(\partial^\mu A^{\mathrm{em}}_\mu\bigr)^2
-\frac14A^a_{\mu\nu}A^{a\mu\nu}-\frac1{2\xi}\bigl(\partial^\mu A^a_\mu\bigr)^2\\
&-\frac12W^+_{\mu\nu}W^{-\mu\nu}+m_W^2W^+_\mu W^{-\mu}
-\frac14Z_{\mu\nu}Z^{\mu\nu}+\frac12m_Z^2Z_\mu Z^\mu
+\frac12\partial_\mu h\,\partial^\mu h-\frac12m_h^2h^2 .
\end{aligned}
\right.
\tag{A.4}
```

**Interaction Lagrangian**

Write $`\mathcal L_{\mathrm{SM}}+\mathcal L_{\mathrm{gf}}=\mathcal L_0+\mathcal L_{\mathrm{int}}`$. From Sections 5.2--5.5, with $`\lambda_H=m_h^2/(2v_{\mathrm{SM}}^2)`$ and the constant $`\lambda_Hv_{\mathrm{SM}}^4/4`$ dropped,

```math
\left.
\begin{aligned}
\mathcal L_{\mathrm{int}}={}&\mathcal L_{\mathrm{NC}}+\mathcal L_{\mathrm{CC}}
+g_sA^a_\mu\sum_{f}\bar q_f\gamma^\mu T^aq_f
-\sum_f\frac{m_f}{v_{\mathrm{SM}}}\,h\,\bar\psi_f\psi_f\\
&+\Bigl(\frac{2h}{v_{\mathrm{SM}}}+\frac{h^2}{v_{\mathrm{SM}}^2}\Bigr)\Bigl(m_W^2W^+_\mu W^{-\mu}+\frac12m_Z^2Z_\mu Z^\mu\Bigr)
-\frac{m_h^2}{2v_{\mathrm{SM}}}h^3-\frac{m_h^2}{8v_{\mathrm{SM}}^2}h^4\\
&+\mathcal L_{3g}+\mathcal L_{4g}+\mathcal L_{3W}+\mathcal L_{4W},
\end{aligned}
\right.
\tag{A.5}
```

where $`\mathcal L_{\mathrm{NC}}`$ and $`\mathcal L_{\mathrm{CC}}`$ are the currents of Section 5.4, and the cubic and quartic parts of $`-\frac14F^a_{\mu\nu}F^{a\mu\nu}`$ in Section 5.5 are

```math
\left.
\mathcal L_{3g}=-g_sf^{abc}\bigl(\partial_\mu A^a_\nu\bigr)A^{b\mu}A^{c\nu},\qquad
\mathcal L_{4g}=-\frac{g_s^2}4f^{abc}f^{ade}A^b_\mu A^c_\nu A^{d\mu}A^{e\nu},
\right.
\tag{A.6}
```

using the antisymmetry of $`f^{abc}A^{b\mu}A^{c\nu}`$ in $`\mu,\nu`$. Since $`W^a_{\mu\nu}`$ of Section 5.4 has the form of $`F^a_{\mu\nu}`$ with $`g_s\to g_2`$ and $`f^{abc}\to\epsilon^{abc}`$, $`\mathcal L_{3W}`$ and $`\mathcal L_{4W}`$ are $`\mathcal L_{3g}`$ and $`\mathcal L_{4g}`$ with these replacements, $`A^a_\mu\to W^a_\mu`$ and $`a=1,2,3`$; $`B_\mu`$ has no self-interactions.

**From the Lagrangian to the Rules**

By [Section 4.1](#interaction-picture) and [Section 4.2](#s-matrix-and-wick-theorem), for interactions without derivatives $`\hat{\mathcal H}_{\mathrm{int}}=-\hat{\mathcal L}_{\mathrm{int}}`$, and the order-$`n`$ term of $`\hat S`$ is

```math
\left.
\frac{i^n}{n!}\int d^4x_1\cdots d^4x_n\,\mathcal T\bigl[\hat{\mathcal L}_{\mathrm{int}}(x_1)\cdots\hat{\mathcal L}_{\mathrm{int}}(x_n)\bigr].
\right.
\tag{A.7}
```

Wick's theorem pairs the fields: a contraction between two factors gives a propagator of $`\mathcal L_0`$, a contraction with an external state gives an external factor, and each factor $`i\int d^4x\,\hat{\mathcal L}_{\mathrm{int}}`$ gives a vertex, its $`x`$-integral imposing four-momentum conservation. The $`1/n!`$ cancels against the permutations of the $`n`$ vertices. 

$`\mathcal L_{3g}`$ and $`\mathcal L_{3W}`$ contain derivatives, and the massive vector fields are constrained (Section 1.8), so $`\hat{\mathcal H}_{\mathrm{int}}\neq-\hat{\mathcal L}_{\mathrm{int}}`$ and the time-ordered products of $`\partial_\mu\hat A_\nu`$ and of massive vector fields contain noncovariant contact terms. At tree level these two effects cancel (not derived here). The rules below are the covariant ones, which also follow from the functional integral of [Chapter 3](#qft-ch3) with weight $`e^{iS}`$.

**Vertex Rule**

- **Legs**: leg $`j=1,\ldots,n`$ of a vertex sits on a boson field of $`\mathcal L_{\mathrm{int}}`$ ($`h`$, $`A^{\mathrm{em}}_\mu`$, $`Z_\mu`$, $`W^+_\mu`$, $`W^-_\mu`$ or $`A^a_\mu`$), with four-momentum $`k_j`$ flowing into the vertex and wave function $`\varepsilon_j`$: a vector $`\varepsilon_j^\mu`$, and $`1`$ for $`h`$. A gluon leg also carries an adjoint index $`a_j`$.
- **Vertex factor**: replace each boson field by the plane waves of its legs,

```math
\left.
\phi(x)\to\sum_{j\text{ on }\phi}c_j\,\varepsilon_j\,e^{-ik_j\cdot x},\qquad
A^a_\mu(x)\to\sum_{j\text{ on }A}c_j\,\delta^{aa_j}\varepsilon_{j\mu}\,e^{-ik_j\cdot x},
\right.
\tag{A.8}
```

so that $`\partial_\mu\to-ik_{j\mu}`$ on leg $`j`$, and keep the term proportional to $`c_1\cdots c_n`$:

```math
\left.
i\int d^4x\,\mathcal L_{\mathrm{int}}\Big|_{c_1c_2\cdots c_n}=(2\pi)^4\delta^{(4)}\Bigl(\sum_{j=1}^nk_j\Bigr)\,i\mathcal V(\varepsilon_1,\ldots,\varepsilon_n).
\right.
\tag{A.9}
```

The vertex factor is the tensor $`i\mathcal V`$, obtained by removing the $`\varepsilon_j`$; purely bosonic vertices below are written with lower Lorentz indices. The term linear in every $`c_j`$ sums over all ways of attaching the legs to identical fields, which gives the combinatorial factors of identical fields.

- **Fermion bilinears**: a term $`\bar\psi_{f'}\Gamma\psi_f`$, with $`\Gamma`$ a matrix in spinor and color space multiplying boson fields, gives the matrix $`i\Gamma`$, with its boson legs as above; the fermion line enters the vertex as $`\psi_f`$ and leaves it as $`\psi_{f'}`$.

**Charged and Colored Lines**

- **Charge of $`W^\pm`$**: for $`\theta^3=\theta_Y=\theta`$ constant and $`\theta^1=\theta^2=0`$, the transformation of Section 5.4 is $`e^{i\theta Q}`$. The infinitesimal transformation of the gauge field in Section 5.5, with $`f^{abc}\to\epsilon^{abc}`$, gives $`\delta W^1_\mu=\theta W^2_\mu`$ and $`\delta W^2_\mu=-\theta W^1_\mu`$, so

```math
\left.
\delta W^\pm_\mu=\pm i\theta\,W^\pm_\mu .
\right.
\tag{A.10}
```

Thus $`W^+_\mu`$ has charge $`+e`$ in the sense of Section 5.4, and, like a field $`\psi_f`$ of charge $`Q_fe`$, it annihilates the particle of that charge: a leg on $`W^+_\mu`$ is an incoming $`W^+`$ or an outgoing $`W^-`$, and a leg on $`W^-_\mu`$ is an incoming $`W^-`$ or an outgoing $`W^+`$.
- **Internal $`W`$ lines**: an internal $`W`$ line joins a $`W^+_\mu`$ leg of one vertex to a $`W^-_\nu`$ leg of another. If $`k`$ flows into the first vertex through its $`W^+_\mu`$ leg, then $`-k`$ flows into the second through its $`W^-_\nu`$ leg.
- **Fermion lines**: arrows show the flow of fermion number, and the momentum of a fermion propagator points along the arrow. Along each line, write the factors in the order opposite to the arrow, as in [Section 7.2](#qed-renormalization). For an external antifermion the arrow points opposite to its motion.
- **Color**: quark colors are $`c,c'\in\{1,2,3\}`$, as in Section 7.2. In $`(T^a)_{c'c}`$, $`c`$ is the color of the quark line entering the vertex and $`c'`$ that of the line leaving it; all other vertices on quark lines carry $`\delta_{c'c}`$.

**Propagators**

The contractions of the fields of $`\mathcal L_0`$, Fourier transformed as in [Section 0.1](#fourier-transform), are those of Section 4.3, with $`\delta^{ab}`$ for gluons. In $`\mathcal L_0`$, $`W^1_\mu`$ and $`W^2_\mu`$ are real Proca fields of mass $`m_W`$, so

```math
\left.
\langle0|\mathcal T[\hat W^+_\mu\hat W^-_\nu]|0\rangle=\frac12\Bigl(\langle0|\mathcal T[\hat W^1_\mu\hat W^1_\nu]|0\rangle+\langle0|\mathcal T[\hat W^2_\mu\hat W^2_\nu]|0\rangle\Bigr),\qquad
\langle0|\mathcal T[\hat W^\pm_\mu\hat W^\pm_\nu]|0\rangle=0 .
\right.
\tag{A.11}
```

Since $`\nu_{\alpha L}=P_L\nu_{\alpha L}`$ and $`\overline{\nu_{\alpha L}}=\overline{\nu_{\alpha L}}P_R`$, the neutrino contraction is $`P_L\widetilde S_F(p)P_R`$ at $`m=0`$, and $`P_L\not pP_R=P_L\not p`$. With $`p`$ the momentum of the line,

```math
\left.
\begin{array}{l|l}
\text{line}&\text{factor}\\ \hline
\psi_f,\ f\neq\nu_\alpha,\ p\text{ along the arrow}&\dfrac{i(\not p+m_f)}{p^2-m_f^2+i\varepsilon}\quad(\times\,\delta_{c'c}\text{ for quarks})\\[12pt]
\nu_{\alpha L},\ p\text{ along the arrow}&\dfrac{iP_L\not p}{p^2+i\varepsilon}\\[12pt]
A^{\mathrm{em}}_\mu\text{ to }A^{\mathrm{em}}_\nu&\dfrac{-i}{p^2+i\varepsilon}\left[\eta_{\mu\nu}-(1-\xi)\dfrac{p_\mu p_\nu}{p^2+i\varepsilon}\right]\\[12pt]
A^a_\mu\text{ to }A^b_\nu&\delta^{ab}\,\dfrac{-i}{p^2+i\varepsilon}\left[\eta_{\mu\nu}-(1-\xi)\dfrac{p_\mu p_\nu}{p^2+i\varepsilon}\right]\\[12pt]
W^+_\mu\text{ to }W^-_\nu&\dfrac{-i}{p^2-m_W^2+i\varepsilon}\left(\eta_{\mu\nu}-\dfrac{p_\mu p_\nu}{m_W^2}\right)\\[12pt]
Z_\mu\text{ to }Z_\nu&\dfrac{-i}{p^2-m_Z^2+i\varepsilon}\left(\eta_{\mu\nu}-\dfrac{p_\mu p_\nu}{m_Z^2}\right)\\[12pt]
h&\dfrac{i}{p^2-m_h^2+i\varepsilon}
\end{array}
\right.
\tag{A.12}
```

**External Lines**

The fields have unit pole residue at tree level, so by Section 4.3 and the charge assignment above,

```math
\left.
\begin{array}{l|ll}
\text{external state}&\text{incoming}&\text{outgoing}\\ \hline
\text{fermion}&u^s(p)&\bar u^s(p)\\
\text{antifermion}&\bar v^s(p)&v^s(p)\\
\gamma,\ g,\ Z&\epsilon^r_\mu(p)&\epsilon^{r*}_\mu(p)\\
W^+&\epsilon^r_\mu(p)\text{ on a }W^+_\mu\text{ leg}&\epsilon^{r*}_\mu(p)\text{ on a }W^-_\mu\text{ leg}\\
W^-&\epsilon^r_\mu(p)\text{ on a }W^-_\mu\text{ leg}&\epsilon^{r*}_\mu(p)\text{ on a }W^+_\mu\text{ leg}\\
h&1&1
\end{array}
\right.
\tag{A.13}
```

External quarks and gluons also carry their color and adjoint indices. $`W^\pm`$ and $`Z`$ have the three polarizations of [Section 1.8](#proca-field), and $`\gamma`$ and $`g`$ the two physical ones. Neutrinos use the $`m=0`$ spinors of [Section 1.7](#dirac-field); through the $`P_L`$ in their vertices, only $`P_Lu^s`$ and $`P_Lv^s`$ contribute.

**Vertices: Fermions**

The rows follow from $`\mathcal L_{\mathrm{NC}}`$, $`\mathcal L_{\mathrm{CC}}`$, the quark--gluon term and the $`h\bar\psi_f\psi_f`$ term. Since $`P_R\gamma^\mu=\gamma^\mu P_L`$, $`\overline{q_{fL}}\gamma^\mu q_{f'L}=\bar q_f\gamma^\mu P_Lq_{f'}`$, and with $`(W^+_\mu)^*=W^-_\mu`$ the Hermitian conjugate in $`\mathcal L_{\mathrm{CC}}`$ is

```math
\left.
\frac{g_2}{\sqrt2}\,W^-_\mu\Bigl(\sum_{\alpha=e,\mu,\tau}\bar l_\alpha\gamma^\mu P_L\nu_{\alpha L}
+\sum_{f=u,c,t}\ \sum_{f'=d,s,b}V^*_{ff'}\,\bar q_{f'}\gamma^\mu P_Lq_f\Bigr).
\right.
\tag{A.14}
```

With "in" the fermion line entering the vertex along its arrow, "out" the line leaving it, and the boson leg carrying the index $`\mu`$,

```math
\left.
\begin{array}{lll|l}
\text{in}&\text{out}&\text{boson}&i\mathcal V\\ \hline
\psi_f&\psi_f&A^{\mathrm{em}}_\mu&ieQ_f\gamma^\mu\\[4pt]
\psi_f&\psi_f&Z_\mu&i\dfrac{g_2}{c_W}\gamma^\mu\bigl(T_f^3P_L-Q_fs_W^2\bigr)\\[10pt]
q_f,\ \text{color }c&q_f,\ \text{color }c'&A^a_\mu&ig_s\gamma^\mu(T^a)_{c'c}\\[4pt]
q_{f'},\ f'=d,s,b&q_f,\ f=u,c,t&W^+_\mu&i\dfrac{g_2}{\sqrt2}V_{ff'}\gamma^\mu P_L\\[10pt]
q_f,\ f=u,c,t&q_{f'},\ f'=d,s,b&W^-_\mu&i\dfrac{g_2}{\sqrt2}V^*_{ff'}\gamma^\mu P_L\\[10pt]
l_\alpha&\nu_{\alpha L}&W^+_\mu&i\dfrac{g_2}{\sqrt2}\gamma^\mu P_L\\[10pt]
\nu_{\alpha L}&l_\alpha&W^-_\mu&i\dfrac{g_2}{\sqrt2}\gamma^\mu P_L\\[10pt]
\psi_f&\psi_f&h&-i\dfrac{m_f}{v_{\mathrm{SM}}}
\end{array}
\right.
\tag{A.15}
```

The $`Z`$ vertex equals $`i\frac{g_2}{c_W}\gamma^\mu\bigl[(T_f^3-Q_fs_W^2)P_L-Q_fs_W^2P_R\bigr]`$; for $`\nu_{\alpha L}`$ it is $`i\frac{g_2}{2c_W}\gamma^\mu P_L`$. The photon vertex of the electron is $`-ie\gamma^\mu`$, as in Section 7.2. The neutral and $`h`$ vertices are flavor diagonal, and the neutrinos have no $`\gamma`$ or $`h`$ vertex.

**Vertices: Higgs and Gauge Bosons**

The $`h`$ terms of $`\mathcal L_{\mathrm{int}}`$ contain no derivatives. Attaching the legs to identical fields gives a factor $`2`$ for $`ZZ`$ and for $`hh`$, $`2\cdot2`$ for $`hhZZ`$, $`3!`$ for $`h^3`$ and $`4!`$ for $`h^4`$. With $`m_W=g_2v_{\mathrm{SM}}/2`$ and $`m_Z=m_W/c_W`$,

```math
\left.
\begin{array}{l|l}
\text{legs}&i\mathcal V\\ \hline
h\,W^+_\mu W^-_\nu&i\dfrac{2m_W^2}{v_{\mathrm{SM}}}\eta_{\mu\nu}=ig_2m_W\eta_{\mu\nu}\\[10pt]
h\,Z_\mu Z_\nu&i\dfrac{2m_Z^2}{v_{\mathrm{SM}}}\eta_{\mu\nu}=i\dfrac{g_2m_Z}{c_W}\eta_{\mu\nu}\\[10pt]
h\,h\,W^+_\mu W^-_\nu&i\dfrac{2m_W^2}{v_{\mathrm{SM}}^2}\eta_{\mu\nu}=i\dfrac{g_2^2}{2}\eta_{\mu\nu}\\[10pt]
h\,h\,Z_\mu Z_\nu&i\dfrac{2m_Z^2}{v_{\mathrm{SM}}^2}\eta_{\mu\nu}=i\dfrac{g_2^2}{2c_W^2}\eta_{\mu\nu}\\[10pt]
h\,h\,h&-i\dfrac{3m_h^2}{v_{\mathrm{SM}}}\\[10pt]
h\,h\,h\,h&-i\dfrac{3m_h^2}{v_{\mathrm{SM}}^2}
\end{array}
\right.
\tag{A.16}
```

**Vertices: Gauge-Boson Self-Interactions**

Define

```math
\left.
\begin{aligned}
\mathcal Y^{(3)}_{\mu\nu\rho}(k_1,k_2,k_3)&:=\eta_{\mu\nu}(k_1-k_2)_\rho+\eta_{\nu\rho}(k_2-k_3)_\mu+\eta_{\rho\mu}(k_3-k_1)_\nu,\\
\mathcal Y^{(4)}_{\mu\nu,\rho\sigma}&:=2\eta_{\mu\nu}\eta_{\rho\sigma}-\eta_{\mu\rho}\eta_{\nu\sigma}-\eta_{\mu\sigma}\eta_{\nu\rho}.
\end{aligned}
\right.
\tag{A.17}
```

**(1) Gluons**

Label the legs $`j=1,2,3,4`$ by $`(a_1,\mu),(a_2,\nu),(a_3,\rho),(a_4,\sigma)`$ with momenta $`k_j`$ into the vertex. In $`\mathcal L_{3g}`$ the rule sums over the assignments $`\pi\in S_3`$ of the legs to the three fields, the first being the differentiated one. By $`f^{a_{\pi(1)}a_{\pi(2)}a_{\pi(3)}}=\mathop{\rm sgn}\nolimits (\pi)f^{a_1a_2a_3}`$,

```math
\left.
\begin{aligned}
i\mathcal V(\varepsilon_1,\varepsilon_2,\varepsilon_3)
&=i\,(-g_s)\,(-i)\,f^{a_1a_2a_3}\sum_{\pi\in S_3}\,\mathop{\rm sgn}\nolimits (\pi)\,\bigl(k_{\pi(1)}\cdot\varepsilon_{\pi(2)}\bigr)\bigl(\varepsilon_{\pi(1)}\cdot\varepsilon_{\pi(3)}\bigr)\\
&=g_sf^{a_1a_2a_3}\,\mathcal Y^{(3)}_{\mu\nu\rho}(k_1,k_2,k_3)\,\varepsilon_1^\mu\varepsilon_2^\nu\varepsilon_3^\rho .
\end{aligned}
\right.
\tag{A.18}
```

In $`\mathcal L_{4g}`$ the $`4!`$ assignments fall into six classes of four equal terms, since $`f^{abc}f^{ade}A^b_\mu A^c_\nu A^{d\mu}A^{e\nu}`$ is invariant under $`(b,c)\leftrightarrow(d,e)`$ and under the simultaneous exchanges $`b\leftrightarrow c`$, $`d\leftrightarrow e`$. Writing the summed adjoint index of the result as $`b`$,

```math
\left.
A^{a_1}_\mu A^{a_2}_\nu A^{a_3}_\rho:\quad i\mathcal V=g_sf^{a_1a_2a_3}\,\mathcal Y^{(3)}_{\mu\nu\rho}(k_1,k_2,k_3).
\right.
\tag{A.19}
```

The four-gluon rule is

```math
\left.
\begin{aligned}
A^{a_1}_\mu A^{a_2}_\nu A^{a_3}_\rho A^{a_4}_\sigma:\quad i\mathcal V&=-ig_s^2\Bigl[f^{a_1a_2b}f^{a_3a_4b}\bigl(\eta_{\mu\rho}\eta_{\nu\sigma}-\eta_{\mu\sigma}\eta_{\nu\rho}\bigr)
+f^{a_1a_3b}f^{a_2a_4b}\bigl(\eta_{\mu\nu}\eta_{\rho\sigma}-\eta_{\mu\sigma}\eta_{\nu\rho}\bigr)\\
&\qquad+f^{a_1a_4b}f^{a_2a_3b}\bigl(\eta_{\mu\nu}\eta_{\rho\sigma}-\eta_{\mu\rho}\eta_{\nu\sigma}\bigr)\Bigr].
\end{aligned}
\right.
\tag{A.20}
```

**(2) Electroweak Gauge Bosons**

$`\mathcal L_{3W}`$ and $`\mathcal L_{4W}`$ give the vertices of (1) with $`g_s\to g_2`$, $`f^{abc}\to\epsilon^{abc}`$, for legs on $`W^a_\mu`$, $`a=1,2,3`$. By the inverted definitions above, a leg on $`W^+_\mu`$, $`W^-_\mu`$, $`Z_\mu`$ or $`A^{\mathrm{em}}_\mu`$ is a leg on $`W^a_\mu`$ with the isospin vector $`n_+^a`$, $`n_-^a`$, $`c_Wn_3^a`$ or $`s_Wn_3^a`$ in place of $`\delta^{aa_j}`$, where

```math
\left.
n_\pm:=\frac1{\sqrt2}(1,\pm i,0),\qquad n_3:=(0,0,1).
\right.
\tag{A.21}
```

For the adjoint-index cross product we use

```math
\left.
(x\times y)^a:=\epsilon^{abc}x^by^c .
\right.
\tag{A.22}
```

These satisfy, with no complex conjugation in $`x^ay^a`$,

```math
\left.
n_+\times n_-=-i\,n_3,\qquad n_\pm\times n_3=\pm i\,n_\pm.
\right.
\tag{A.23}
```

Their bilinear contractions satisfy

```math
\left.
n_+^an_-^a=n_3^an_3^a=1,\qquad n_\pm^an_\pm^a=n_\pm^an_3^a=0 .
\right.
\tag{A.24}
```

Hence $`\epsilon^{abc}n_+^an_-^bn_3^c=n_+^a(n_-\times n_3)^a=-i`$, so the three-boson vertex is $`-ig_2`$ times $`c_W`$ or $`s_W`$, with $`g_2s_W=e`$. Let $`x_j`$ be the isospin vector of leg $`j`$. In the four-boson vertex the three terms carry $`(x_1\times x_2)^b(x_3\times x_4)^b`$, $`(x_1\times x_3)^b(x_2\times x_4)^b`$ and $`(x_1\times x_4)^b(x_2\times x_3)^b`$. For legs $`W^+W^+W^-W^-`$, in this order, the first vanishes and the other two equal $`(n_+\times n_-)^b(n_+\times n_-)^b=-1`$. For legs $`W^+W^-`$ followed by two neutral legs, the first vanishes and the other two equal $`(n_+\times n_3)^b(n_-\times n_3)^b=1`$, times $`c_W^2`$, $`s_W^2`$ or $`c_Ws_W`$. With all momenta into the vertex,

```math
\left.
\begin{array}{l|l}
\text{legs}&i\mathcal V\\ \hline
W^+_\mu(k_1)\,W^-_\nu(k_2)\,A^{\mathrm{em}}_\rho(k_3)&-ie\,\mathcal Y^{(3)}_{\mu\nu\rho}(k_1,k_2,k_3)\\[4pt]
W^+_\mu(k_1)\,W^-_\nu(k_2)\,Z_\rho(k_3)&-ig_2c_W\,\mathcal Y^{(3)}_{\mu\nu\rho}(k_1,k_2,k_3)\\[4pt]
W^+_\mu\,W^+_\nu\,W^-_\rho\,W^-_\sigma&ig_2^2\,\mathcal Y^{(4)}_{\mu\nu,\rho\sigma}\\[4pt]
W^+_\mu\,W^-_\nu\,Z_\rho\,Z_\sigma&-ig_2^2c_W^2\,\mathcal Y^{(4)}_{\mu\nu,\rho\sigma}\\[4pt]
W^+_\mu\,W^-_\nu\,A^{\mathrm{em}}_\rho\,A^{\mathrm{em}}_\sigma&-ie^2\,\mathcal Y^{(4)}_{\mu\nu,\rho\sigma}\\[4pt]
W^+_\mu\,W^-_\nu\,Z_\rho\,A^{\mathrm{em}}_\sigma&-ieg_2c_W\,\mathcal Y^{(4)}_{\mu\nu,\rho\sigma}
\end{array}
\right.
\tag{A.25}
```

For example, for an incoming $`W^+`$ of momentum $`p`$ and an outgoing $`W^+`$ of momentum $`p'`$ at a $`W^+W^-A^{\mathrm{em}}`$ vertex, the $`W^+_\mu`$ leg has $`k_1=p`$ and $`\varepsilon_1=\epsilon(p)`$, and the $`W^-_\nu`$ leg has $`k_2=-p'`$ and $`\varepsilon_2=\epsilon^*(p')`$.

These tables exhaust $`\mathcal L_{\mathrm{int}}`$. In particular, at tree level no vertex contains only neutral gauge bosons, and $`h`$ couples neither to $`\gamma`$ nor to gluons.

**Assembling Diagrams**

1. Draw every connected tree graph with the given external lines and the vertices above; each internal $`W`$ line joins a $`W^+`$ leg to a $`W^-`$ leg.
2. Fix the internal momenta by four-momentum conservation at each vertex.
3. Multiply the vertex factors, propagators and external factors. Lorentz indices are raised and lowered with $`\eta`$, so that each repeated Lorentz index occurs once up and once down; e.g. an external vector on the leg $`\mu`$ of a vertex gives $`i\mathcal V_{\mu\cdots}\,\epsilon^{r\mu}(p)`$ with $`\epsilon^{r\mu}=\eta^{\mu\nu}\epsilon^r_\nu`$, and a vector propagator $`D_{\alpha\beta}`$ of the table joins the vertex factors $`i\mathcal V_{\cdots\mu}`$ and $`i\mathcal V'_{\nu\cdots}`$ of its two ends through $`\eta^{\mu\alpha}D_{\alpha\beta}\eta^{\beta\nu}`$. Contract the spinor indices along each fermion line against the arrow, the colors along each quark line, and the adjoint indices of internal gluons with $`\delta^{ab}`$.
4. Exchanging identical external fermions changes the sign, as in Section 4.3. Tree graphs have symmetry factor $`1`$, because the factors from identical fields are already in the vertices.
5. The sum is $`i\mathcal M_{fi}`$ of Section 4.2. Cross sections and decay rates follow from [Section 4.6](#cross-sections-and-decay-rates), with $`C_{\mathrm{id}}`$ for identical final particles.

**Example: $`t\to bW^+`$**

Let the $`t`$ have momentum $`p`$, spin $`s`$, color $`c`$, the $`b`$ momentum $`p'`$, spin $`s'`$, color $`c'`$, and the $`W^+`$ momentum $`k`$, polarization $`r`$, with $`p=p'+k`$. The outgoing $`W^+`$ sits on a $`W^-_\mu`$ leg, and the line enters as $`q_t`$ and leaves as $`q_b`$, so

```math
\left.
i\mathcal M=\bar u^{s'}(p')\Bigl(i\frac{g_2}{\sqrt2}V^*_{tb}\gamma^\mu P_L\Bigr)u^s(p)\,\epsilon^{r*}_\mu(k)\,\delta_{c'c} .
\right.
\tag{A.26}
```
