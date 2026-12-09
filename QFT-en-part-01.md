> English, part 1/6 · [Complete file](QFT.md) · [1](QFT-en-part-01.md) · [2](QFT-en-part-02.md) · [3](QFT-en-part-03.md) · [4](QFT-en-part-04.md) · [5](QFT-en-part-05.md) · [6](QFT-en-part-06.md)

# QFT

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
  - [1.5 Dirac Constraint](QFT-en-part-02.md#dirac-constraint)
    - [Singular Lagrangians](QFT-en-part-02.md#singular-lagrangian)
  - [1.6 The Scalar Field](QFT-en-part-02.md#scalar-field)
    - [Lagrangian](QFT-en-part-02.md#scalar-lagrangian)
    - [Solutions of the Klein–Gordon Equation](QFT-en-part-02.md#scalar-field-solutions)
  - [1.7 The Dirac Field $`\psi`$ ](QFT-en-part-02.md#dirac-field)
    - [Spinor Representation of the Lorentz Group](QFT-en-part-02.md#lorentz-spinor-representation)
    - [Lagrangian](QFT-en-part-02.md#dirac-lagrangian)
    - [Solutions of the Dirac Equation in the Weyl Representation](QFT-en-part-02.md#weyl-spinor-solutions)
    - [Choice of Index $`s`$ ](QFT-en-part-02.md#choice-of-index-s)
    - [Dirac Bilinears](QFT-en-part-02.md#dirac-bilinears)
  - [1.8 The Proca Field](QFT-en-part-02.md#proca-field)
    - [Lagrangian](QFT-en-part-02.md#proca-lagrangian)
    - [Solutions of the Proca Equation](QFT-en-part-02.md#proca-field-solutions)
  - [1.9 The Vector Field](QFT-en-part-02.md#vector-field)
    - [Lagrangian](QFT-en-part-02.md#maxwell-lagrangian)
    - [Solutions of the Maxwell Equations](QFT-en-part-02.md#maxwell-field-solutions)
- [2. Operator Quantization](QFT-en-part-02.md#qft-ch2)
  - [2.1 Pictures of Time Evolution](QFT-en-part-02.md#pictures-of-time-evolution)
    - [Schrödinger Picture](QFT-en-part-02.md#schrodinger-picture)
    - [Heisenberg Picture](QFT-en-part-02.md#heisenberg-picture)
  - [2.2 Canonical Quantization](QFT-en-part-03.md#canonical-quantization)
    - [Quantization of the Free Real Scalar Field](QFT-en-part-03.md#free-real-scalar-field-quantization)
  - [2.3 Quantization with Dirac Brackets](QFT-en-part-03.md#quantization-with-dirac-brackets)
    - [Quantization of the Complex Scalar Field](QFT-en-part-03.md#complex-scalar-field-quantization)
    - [Quantization of the Dirac Field](QFT-en-part-03.md#dirac-field-quantization)
    - [Quantization of the Proca Field](QFT-en-part-03.md#proca-field-quantization)
  - [2.4 Gupta–Bleuler Quantization](QFT-en-part-03.md#gupta-bleuler-quantization)
  - [2.5 Symmetry](QFT-en-part-03.md#symmetry)
    - [Ward Identity](QFT-en-part-03.md#ward-identity)
- [3. Path Integrals](QFT-en-part-03.md#qft-ch3)
  - [3.1 Path Integrals in Quantum Mechanics](QFT-en-part-03.md#path-integrals-in-quantum-mechanics)
  - [3.2 Path Integrals in Quantum Field Theory](QFT-en-part-03.md#path-integrals-in-field-theory)
  - [3.3 $`\phi^3`$ Theory](QFT-en-part-03.md#phi-cubed-theory)
  - [3.4 Gauge Fixing and Faddeev–Popov Ghosts](QFT-en-part-03.md#gauge-fixing-and-faddeev-popov-ghosts)
    - [Path Integrals with Second-Class Constraints: The Proca Field](QFT-en-part-03.md#path-integral-second-class)
    - [Path Integrals with First-Class Constraints: The $`SU(3)`$ Gauge Field](QFT-en-part-03.md#path-integral-first-class)
  - [3.5 Path Integrals for Fermion Fields](QFT-en-part-03.md#path-integrals-for-fermion-fields)
    - [Grassmann Algebra](QFT-en-part-03.md#grassmann-algebra)
    - [Calculus on the Grassmann Algebra](QFT-en-part-03.md#grassmann-calculus)
  - [3.6 Symmetry in Path Integrals](QFT-en-part-03.md#symmetry-in-path-integrals)
  - [3.7 Scattering Theory in Path Integrals](QFT-en-part-03.md#scattering-theory-in-path-integrals)
- [4. Scattering Theory](QFT-en-part-03.md#qft-ch4)
  - [4.1 Interaction Picture](QFT-en-part-03.md#interaction-picture)
  - [4.2 The S-Matrix and Wick's Theorem](QFT-en-part-03.md#s-matrix-and-wick-theorem)
  - [4.3 Feynman Diagrams and Feynman Rules](QFT-en-part-03.md#feynman-diagrams)
  - [4.4 Correlation Functions](QFT-en-part-03.md#correlation-functions)
    - [Perturbative Vacuum Correlation Functions](QFT-en-part-03.md#perturbative-correlation-functions)
    - [Nonperturbative Vacuum Correlation Functions](QFT-en-part-03.md#nonperturbative-correlation-functions)
  - [4.5 LSZ Reduction Formula](QFT-en-part-03.md#lsz-reduction)
  - [4.6 Cross Sections and Decay Rates](QFT-en-part-04.md#cross-sections-and-decay-rates)
- [5. The Standard Model](QFT-en-part-04.md#qft-ch5)
  - [5.1 Yang–Mills Theory](QFT-en-part-04.md#yang-mills)
    - [Lie Group](QFT-en-part-04.md#lie-group)
    - [Local Gauge Symmetry](QFT-en-part-04.md#local-gauge-symmetry)
  - [5.2 Higgs Boson](QFT-en-part-04.md#higgs-boson)
    - [General Higgs Lagrangian](QFT-en-part-04.md#higgs-lagrangian)
  - [5.3 Fermions and Bosons in the Standard Model](QFT-en-part-04.md#sm-fermions)
    - [Basis of the Gauge-Index Space](QFT-en-part-04.md#gauge-index-basis)
    - [Basis of the Generation-Index Space](QFT-en-part-04.md#generation-index-basis)
    - [Flavor Gauge Symmetry](QFT-en-part-04.md#flavor-gauge-symmetry)
  - [5.4 $`W^\pm`$, $`Z^0`$, $`\gamma`$: Electroweak Theory](QFT-en-part-04.md#electroweak-theory)
    - [Gauge Symmetry $`SU(2)_L\times U(1)_Y`$ ](QFT-en-part-04.md#electroweak-gauge-symmetry)
    - [Interaction](QFT-en-part-04.md#electroweak-interaction)
  - [5.5 Gluon $`g`$: Quantum Chromodynamics](QFT-en-part-04.md#qcd)
    - [Gauge Symmetry $`SU(3)_c`$ ](QFT-en-part-04.md#qcd-gauge-symmetry)
- [6. New Physics Beyond the Standard Model](QFT-en-part-05.md#qft-ch6)
  - [6.1 Seesaw Mechanism](QFT-en-part-05.md#seesaw-mechanism)
    - [Type-I Seesaw](QFT-en-part-05.md#type-i-seesaw)
    - [Type-II Seesaw](QFT-en-part-05.md#type-ii-seesaw)
    - [Type-III Seesaw](QFT-en-part-05.md#type-iii-seesaw)
    - [Leptogenesis](QFT-en-part-05.md#leptogenesis)
  - [6.2 $`U(1)_{L_\mu-L_\tau}`$ Gauge Symmetry](QFT-en-part-05.md#lmu-ltau-gauge-symmetry)
- [7. Renormalization](QFT-en-part-05.md#qft-ch7)
  - [7.1 Forest Formula](QFT-en-part-05.md#forest-formula)
    - [Basic Definitions of Graphs](QFT-en-part-05.md#graph-definitions)
    - [$`\mathcal{L}_{CT}`$ and R-Operation Recursion Formula](QFT-en-part-05.md#r-operation-recursion)
  - [7.2 QED Renormalization](QFT-en-part-05.md#qed-renormalization)
- [8. Cosmology](QFT-en-part-05.md#qft-ch8)
  - [8.1 Geometry of the Universe](QFT-en-part-05.md#geometry-of-the-universe)
    - [Experimental Facts](QFT-en-part-05.md#cosmology-experimental-facts)
    - [FLRW Metric](QFT-en-part-05.md#flrw-metric)
  - [8.2 Evolution of the Universe](QFT-en-part-05.md#evolution-of-the-universe)
    - [Dynamics](QFT-en-part-05.md#cosmology-dynamics)
    - [Dark Matter](QFT-en-part-05.md#dark-matter)
    - [Dark Energy](QFT-en-part-05.md#dark-energy)
    - [Cosmic Evolution](QFT-en-part-05.md#cosmic-evolution)
  - [8.3 Boltzmann Equation](QFT-en-part-06.md#boltzmann-equation)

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


**Transformations**

- **Transformation**: a map on paths that applies the same diffeomorphism of $`\mathrm{Conf}`$ to $`C(t)`$ at each time $`t`$,

```math
\left.
\begin{aligned}
\Phi:\{\text{paths}\}&\to\{\text{paths}\},\\
C&\mapsto C'=\Phi(C).
\end{aligned}
\right.
\tag{1.8}
```

For a general map on paths, $`\Phi(C)(t)`$ may depend on the entire path $`C`$. Here we consider only pointwise transformations for which a single diffeomorphism $`\phi:\mathrm{Conf}\to\mathrm{Conf}`$ gives $`\Phi(C)(t)=\phi(C(t))`$ for every path $`C`$ and every time $`t`$. Within this class, the correspondence is one-to-one because evaluating $`\Phi`$ on the constant path $`C_q(t)=q`$ recovers $`\phi(q)=\Phi(C_q)(t)`$.

In coordinates, $`C'_a(t)=\phi_a(C(t))`$, so the velocities transform as

```math
\left.
\dot C'_a(t)=\sum_{b=1}^n\frac{\partial\phi_a}{\partial q_b}\bigl(C(t)\bigr)\,\dot C_b(t).
\right.
\tag{1.9}
```

**Symmetry Transformations**

- **Symmetry transformation**: an  transformation $`\Phi`$ under which the action of every path is invariant,

```math
\left.
S[\Phi(C)]=S[C]\quad\text{for every path }C.
\right.
\tag{1.10}
```

Substituting the transformed path into the action gives

```math
\left.
S[\Phi(C)]=\int_{t_0}^{t_f}dt\,L\bigl(C'(t),\dot C'(t),t\bigr).
\right.
\tag{1.11}
```

Using the velocity transformation (1.9), we can write the symmetry condition (1.10) as

```math
\left.
L\!\left(\phi(x),\frac{\partial\phi}{\partial q}(x)\,y,t\right)=L(x,y,t)
\qquad\text{for all }(x,y,t)\in\mathrm{Conf}\times\mathbb R^n\times\mathbb R.
\right.
\tag{1.12}
```

Thus invariance of the action under $`\Phi`$ for every path on every time interval is equivalent to pointwise invariance of the Lagrangian under $`\phi`$.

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

**[Theorem]**
Suppose a Lie group $`G`$ acts smoothly on paths by internal transformations that preserve the action $`S`$. For each one-parameter subgroup of $`G`$ with infinitesimal generator $`X`$ on $`\mathrm{Conf}`$, the quantity $`\mathcal Q(x,y,t)=\sum_{a=1}^n\frac{\partial L}{\partial y_a}(x,y,t)\,X_a(x)`$ is constant along every solution of the Euler–Lagrange equations.


**[Proof]**

Fix a one-parameter subgroup $`g(\lambda)`$ of $`G`$. Its action on $`\mathrm{Conf}`$ sends $`x`$ to $`x'=\phi_\lambda(x)`$ and induces the path transformation $`\Phi_\lambda : C\mapsto\phi_\lambda\circ C`$. 





At $`\lambda=0`$, $`\phi_0=\mathrm{id}`$, and the generator has components

```math
\left.
\left.\frac{\partial(\phi_\lambda)_a(x)}{\partial\lambda}\right|_{\lambda=0}
=:X_a(x).
\right.
\tag{1.14}
```


By (1.12), the corresponding velocity variation is

```math
\left.
\left.\frac{\partial y'_a}{\partial\lambda}\right|_{\lambda=0}
=\sum_{b=1}^n\frac{\partial X_a}{\partial q_b}(x)\,y_b.
\right.
\tag{1.15}
```

Near $`\lambda=0`$, the transformed position is $`x'=x+\lambda X(x)+O(\lambda^2)`$, with components $`x'_a=x_a+\lambda X_a(x)+O(\lambda^2)`$ ;
the transformed velocity has components $`y'_a=y_a+\lambda\sum_{b=1}^n\frac{\partial X_a}{\partial q_b}(x)\,y_b+O(\lambda^2)`$.

Substituting the expansions for $`x'`$ and $`y'`$ into (1.12) gives

```math
\left.
L\!\left(x+\lambda X(x)+O(\lambda^2),\,
y+\lambda\frac{\partial X}{\partial q}(x)\,y+O(\lambda^2),\,t\right)
=L(x,y,t).
\right.
\tag{1.16a}
```

Then the coefficient of $`\lambda`$ must vanish, giving

```math
\left.
\sum_{a=1}^n\left[
\frac{\partial L}{\partial x_a}(x,y,t)\,X_a(x)
+\frac{\partial L}{\partial y_a}(x,y,t)
\sum_{b=1}^n\frac{\partial X_a}{\partial q_b}(x)\,y_b
\right]=0
\right.
\tag{1.16b}
```

for every $`(x,y,t)\in\mathrm{Conf}\times\mathbb R^n\times\mathbb R`$.

Along a solution $`\bar C`$, the product rule and the Euler–Lagrange equations (1.7) give

```math
\left.
\begin{aligned}
\frac{d}{dt}\mathcal Q\bigl(\bar C(t),\dot{\bar C}(t),t\bigr)
&=\sum_{a=1}^n\biggl[
\frac{d}{dt}\Bigl(\frac{\partial L}{\partial y_a}\Big|_{\bar C}\Bigr)X_a\bigl(\bar C(t)\bigr)
+\frac{\partial L}{\partial y_a}\Big|_{\bar C}\frac{d}{dt}X_a\bigl(\bar C(t)\bigr)\biggr]\\
&=\sum_{a=1}^n\biggl[
\frac{\partial L}{\partial x_a}\Big|_{\bar C}\,X_a\bigl(\bar C(t)\bigr)
+\frac{\partial L}{\partial y_a}\Big|_{\bar C}\sum_{b=1}^n\frac{\partial X_a}{\partial q_b}\bigl(\bar C(t)\bigr)\,\dot{\bar C}_b(t)\biggr]\\
&=0,
\end{aligned}
\right.
\tag{1.17}
```

where the last equality is (1.16b) evaluated at $`x=\bar C(t)`$ and $`y=\dot{\bar C}(t)`$. $`\square`$

**Example. Spatial translations and momentum**

If $`L`$ is independent of the Cartesian coordinate $`x_b`$, translations along $`\mathbf e_b`$ are a symmetry.

```math
\left.
T_\lambda(q)=q+\lambda\mathbf e_b,\qquad
T_\lambda\circ T_h=T_{\lambda+h},\qquad X_a=\delta_{ab}.
\right.
\tag{1.18}
```

```math
\left.
\mathcal Q=\sum_a\frac{\partial L}{\partial y_a}\delta_{ab}
=\frac{\partial L}{\partial y_b}=p_b,\qquad
\frac{dp_b}{dt}\Big|_{\bar C}=0.
\right.
\tag{1.19}
```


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
\tag{1.20}
```

- **Solutions**: smooth curves $`C:I\to M`$, with $`I\subset\mathbb R`$ an open interval, such that

```math
\left.
\dot C_A(t)=F_A\bigl(C(t)\bigr),\qquad A=1,\ldots,N.
\right.
\tag{1.21}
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
\tag{1.22}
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
\tag{1.23}
```

The volume of the image evolves according to

```math
\left.
\frac{d}{dt}\mathrm{vol}\bigl(\Phi_t(D)\bigr)
=\frac{d}{dt}\int_Dd^Nz\,\det J_t
=\int_{\Phi_t(D)}d^Nz\,\sum_{A=1}^N\frac{\partial F_A}{\partial z_A}.
\right.
\tag{1.24}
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
f:M&\to\mathbb R,\\
z&\mapsto f(z).
\end{aligned}
\right.
\tag{1.25}
```

The canonical coordinates $`q_a,p_a:M\to\mathbb R`$ are themselves observables.

- **Dynamical structure**:
  - the Poisson bracket of two observables $`f,g:M\to\mathbb R`$, defined in canonical coordinates by

    $`\displaystyle \{f,g\}_{\mathrm{PB}}:=\sum_{a=1}^{n}\left(\frac{\partial f}{\partial q_a}\frac{\partial g}{\partial p_a}-\frac{\partial f}{\partial p_a}\frac{\partial g}{\partial q_a}\right).`$

  - the Hamiltonian, a smooth function

```math
\left.
\begin{aligned}
H:M&\to\mathbb R,\\
z&\mapsto H(z),
\end{aligned}
\right.
\tag{1.26}
```

with no explicit time dependence.

- **Solutions**: smooth curves $`C:I\to M`$, with $`I\subset\mathbb R`$ an open interval, such that

```math
\left.
\frac{d}{dt}q_a\bigl(C(t)\bigr)=\frac{\partial H}{\partial p_a}\bigl(C(t)\bigr),\quad
\frac{d}{dt}p_a\bigl(C(t)\bigr)=-\frac{\partial H}{\partial q_a}\bigl(C(t)\bigr)
\qquad\Longleftrightarrow\qquad
\frac{d}{dt}f\bigl(C(t)\bigr)=\{f,H\}_{\mathrm{PB}}\bigl(C(t)\bigr)\quad\text{for all }f.
\right.
\tag{1.27}
```

<br><br>

<a id="hamiltonian-symmetry"></a>
#### Symmetries and Noether's Theorem

**Transformations**

- **Transformation**: a diffeomorphism with no explicit time dependence,

```math
\left.
\begin{aligned}
\phi:M&\to M,\\
z&\mapsto\phi(z).
\end{aligned}
\right.
\tag{1.28}
```

The transformed canonical coordinates are

```math
\left.
Q_a:=q_a\circ\phi,\quad P_a:=p_a\circ\phi.
\right.
\tag{1.29}
```

For any observable $`f:M\to\mathbb R`$, its value at the transformed state is

```math
\left.
(f\circ\phi)(z)=f\bigl(\phi(z)\bigr)
=f\bigl(Q_1(z),\ldots,Q_n(z),P_1(z),\ldots,P_n(z)\bigr).
\right.
\tag{1.30}
```


**Symmetry Transformations**

- **Symmetry transformation**: a transformation $`\phi`$ that preserves both the Poisson bracket and the Hamiltonian,

```math
\left.
\begin{aligned}
&\text{(i)}\quad\{f\circ\phi,\,g\circ\phi\}_{\mathrm{PB}}=\{f,g\}_{\mathrm{PB}}\circ\phi\quad\text{for all }f,g,\\
&\text{(ii)}\quad H\circ\phi=H.
\end{aligned}
\right.
\tag{1.31}
```

A transformation satisfying (i) is a canonical transformation. Replacing $`f,g`$ by $`f\circ\phi^{-1},g\circ\phi^{-1}`$ shows that (i) is equivalent to $`\{\phi_*f,\phi_*g\}_{\mathrm{PB}}=\phi_*\{f,g\}_{\mathrm{PB}}`$; (ii) is equivalent to $`\phi_*H=H`$, i.e. $`H(\phi(z))=H(z)`$ for all $`z\in M`$.

Write $`z_A`$, $`A=1,\ldots,2n`$, for all phase-space coordinates and $`Z_A:=z_A\circ\phi`$. By the chain rule,

```math
\left.
\begin{aligned}
\{f\circ\phi,\,g\circ\phi\}_{\mathrm{PB}}
&=\sum_{A,B}\Bigl(\frac{\partial f}{\partial z_A}\circ\phi\Bigr)\Bigl(\frac{\partial g}{\partial z_B}\circ\phi\Bigr)\{Z_A,Z_B\}_{\mathrm{PB}},\\
\{f,g\}_{\mathrm{PB}}\circ\phi
&=\sum_{A,B}\Bigl(\frac{\partial f}{\partial z_A}\circ\phi\Bigr)\Bigl(\frac{\partial g}{\partial z_B}\circ\phi\Bigr)\{z_A,z_B\}_{\mathrm{PB}}.
\end{aligned}
\right.
\tag{1.32}
```

The brackets $`\{z_A,z_B\}_{\mathrm{PB}}`$ are constants, and $`f=z_A`$, $`g=z_B`$ pick out a single term, so (i) holds if and only if $`\{Z_A,Z_B\}_{\mathrm{PB}}=\{z_A,z_B\}_{\mathrm{PB}}`$. By (1.106), (i) is equivalent to

```math
\left.
\{Q_a,Q_b\}_{\mathrm{PB}}=\{P_a,P_b\}_{\mathrm{PB}}=0,\qquad
\{Q_a,P_b\}_{\mathrm{PB}}=\delta_{ab}.
\right.
\tag{1.33}
```

A symmetry transformation maps solutions to solutions. Let $`C`$ be a solution and $`C':=\phi\circ C`$. Applying (1.27) to $`f\circ\phi`$, then (ii) and (i),

```math
\left.
\begin{aligned}
\frac{d}{dt}f\bigl(C'(t)\bigr)
&=\{f\circ\phi,\,H\}_{\mathrm{PB}}\bigl(C(t)\bigr)\\
&=\{f\circ\phi,\,H\circ\phi\}_{\mathrm{PB}}\bigl(C(t)\bigr)
=\{f,H\}_{\mathrm{PB}}\bigl(C'(t)\bigr)
\end{aligned}
\right.
\tag{1.34}
```

for every $`f`$, so $`C'`$ is a solution by (1.27).

**Conserved Quantities**

- **Conserved quantity**: an observable $`f`$ such that $`f\bigl(C(t)\bigr)`$ is independent of $`t`$ for every solution $`C`$.

(1.27) is (1.21) with $`N=2n`$ and $`F_A=\{z_A,H\}_{\mathrm{PB}}`$. Since a solution passes through each point of $`M`$, (1.27) shows that $`f`$ is a conserved quantity if and only if

```math
\left.
\{f,H\}_{\mathrm{PB}}=0.
\right.
\tag{1.35}
```

**Noether's Theorem**

Let $`\phi_\lambda`$, $`\lambda\in\mathbb R`$, be a one-parameter subgroup of symmetry transformations:

- $`\phi_\lambda\circ\phi_\mu=\phi_{\lambda+\mu}`$ for all $`\lambda,\mu\in\mathbb R`$; in particular $`\phi_0=\mathrm{id}`$;
- $`(\lambda,z)\mapsto\phi_\lambda(z)`$ is smooth.

Define the generator

```math
\left.
\begin{aligned}
X:M&\to\mathbb R^{2n},\\
z&\mapsto\frac{\partial\phi_\lambda(z)}{\partial\lambda}\Big|_{\lambda=0},
\end{aligned}
\right.
\tag{1.36}
```

so that $`\phi_\lambda`$ is the flow of $`X`$. If $`M`$ is simply connected, there is a smooth function $`G:M\to\mathbb R`$, unique up to an additive constant, with

```math
\left.
X_A=\{z_A,G\}_{\mathrm{PB}},\qquad A=1,\ldots,2n,
\right.
\tag{1.37}
```

and

```math
\left.
\{G,H\}_{\mathrm{PB}}=0,
\right.
\tag{1.38}
```

so $`G`$ is a conserved quantity.

**Proof**

Write $`\omega_{AB}:=\{z_A,z_B\}_{\mathrm{PB}}`$. By (1.105)–(1.106) it is constant and invertible, and $`\{f,g\}_{\mathrm{PB}}=\sum_{A,B}\omega_{AB}\frac{\partial f}{\partial z_A}\frac{\partial g}{\partial z_B}`$. Define $`Y`$ by $`X_A=\sum_B\omega_{AB}Y_B`$. Differentiate (i) with $`f=z_A`$, $`g=z_B`$, and (ii), with respect to $`\lambda`$ at $`\lambda=0`$:

```math
\left.
\begin{aligned}
0&=\{X_A,z_B\}_{\mathrm{PB}}+\{z_A,X_B\}_{\mathrm{PB}}
=\sum_{C,D}\omega_{AC}\,\omega_{BD}\Bigl(\frac{\partial Y_D}{\partial z_C}-\frac{\partial Y_C}{\partial z_D}\Bigr),\\
0&=\sum_A\frac{\partial H}{\partial z_A}\,X_A.
\end{aligned}
\right.
\tag{1.39}
```

Since $`\omega`$ is invertible, $`\partial Y_D/\partial z_C=\partial Y_C/\partial z_D`$. On a simply connected $`M`$ this gives $`Y_B=\partial G/\partial z_B`$ for a smooth $`G`$, unique up to a constant, i.e. (1.37). The second line of (1.39) is then $`\sum_A\frac{\partial H}{\partial z_A}\{z_A,G\}_{\mathrm{PB}}=\{H,G\}_{\mathrm{PB}}=0`$, which is (1.38). $`\square`$

**(1) Time Evolution and Energy**

Taking $`f=H`$ in (1.35), $`\{H,H\}_{\mathrm{PB}}=0`$, so $`H`$ is a conserved quantity. With $`G=H`$, (1.37) gives $`X_A=\{z_A,H\}_{\mathrm{PB}}=F_A`$, so the subgroup generated by $`H`$ is the time evolution $`\Phi_t`$ of (1.22).

**(2) Translations and Momentum**

Let $`M=\mathbb R^{2n}`$ and fix $`k\in\mathbb R^n`$. Take $`\phi_\lambda(q,p)=(q+\lambda k,\,p)`$. Then $`Q_a=q_a+\lambda k_a`$ and $`P_a=p_a`$ satisfy (1.33), and $`\phi_\lambda`$ is a symmetry transformation if and only if $`H(q+\lambda k,p)=H(q,p)`$ for all $`\lambda`$, i.e. $`\sum_ak_a\,\partial H/\partial q_a=0`$. Here $`X=(k,0)`$, and (1.37) holds with

```math
\left.
G=\sum_{a=1}^nk_a\,p_a,
\right.
\tag{1.40}
```

which is therefore conserved.

- For $`k`$ the $`b`$-th unit vector, the condition is $`\partial H/\partial q_b=0`$, and $`p_b`$ is conserved. For example, for $`H=\sum_ap_a^2/2m`$ every $`p_a`$ is conserved.
- For $`N`$ particles, $`q=(\mathbf x_1,\ldots,\mathbf x_N)`$ and $`p=(\mathbf p_1,\ldots,\mathbf p_N)`$, take $`k=(\mathbf e,\ldots,\mathbf e)`$. The conserved quantity is then $`\sum_{A=1}^N\mathbf e\cdot\mathbf p_A`$, the component of the total momentum along $`\mathbf e`$.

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
\tag{1.41}
```

with $`D(\Lambda_1)D(\Lambda_2)=D(\Lambda_1\Lambda_2)`$ for all $`\Lambda_1,\Lambda_2\in SO(1,3)^+`$.

**Lie Algebra Representations**

For $`X,Y\in\mathfrak o(1,3)`$,

```math
\left.
\rho(X):=\frac{d}{dt}D(e^{tX})\Big|_{t=0}.
\right.
\tag{1.42}
```

Exponentiating gives

```math
\left.
D(e^{X})=e^{\rho(X)}.
\right.
\tag{1.43}
```

The differential preserves the Lie bracket,

```math
\left.
\rho([X,Y])=[\rho(X),\rho(Y)].
\right.
\tag{1.44}
```

(1.42)–(1.44) hold with any Lie group $`G`$ and its Lie algebra $`\mathfrak g`$ in place of $`SO(1,3)^+`$ and $`\mathfrak o(1,3)`$: a representation $`D`$ of $`G`$ induces a representation $`\rho`$ of $`\mathfrak g`$, a linear map $`\rho:\mathfrak g\to M_n(\mathbb C)`$ satisfying (1.44). This defines a map $`D\mapsto\rho`$ from the representations of $`G`$ to the representations of $`\mathfrak g`$.

- If $`G`$ is connected, the map is injective: every element of $`G`$ is a finite product of exponentials $`e^X`$, $`X\in\mathfrak g`$, so by (1.43) $`D`$ is determined by $`\rho`$.
- If $`G`$ is simply connected, the map is bijective: every representation of $`\mathfrak g`$ is induced by exactly one representation of $`G`$.

**Representations of $`\mathfrak o(1,3)`$**

By (0.37), $`J^i`$ and $`K^i`$ form a basis of $`\mathfrak o(1,3)`$, with commutators

```math
\left.
[J^i,J^j]=\epsilon_{ijk}J^k,\qquad
[J^i,K^j]=\epsilon_{ijk}K^k,\qquad
[K^i,K^j]=-\epsilon_{ijk}J^k.
\right.
\tag{1.45}
```

Let $`\rho`$ be a representation of $`\mathfrak o(1,3)`$, and define

```math
\left.
\begin{aligned}
A^i&:=\frac i2\bigl(\rho(J^i)+i\rho(K^i)\bigr),\\
B^i&:=\frac i2\bigl(\rho(J^i)-i\rho(K^i)\bigr).
\end{aligned}
\right.
\tag{1.46}
```

By (1.44) and (1.45),

```math
\left.
[A^i,A^j]=i\epsilon_{ijk}A^k,\qquad
[B^i,B^j]=i\epsilon_{ijk}B^k,\qquad
[A^i,B^j]=0.
\right.
\tag{1.47}
```

Conversely, (1.46) gives

```math
\left.
\rho(J^i)=-i\bigl(A^i+B^i\bigr),\qquad
\rho(K^i)=B^i-A^i,
\right.
\tag{1.48}
```

and for any matrices $`A^i`$, $`B^i`$ satisfying (1.47), (1.48) defines a representation $`\rho`$ of $`\mathfrak o(1,3)`$. 

By (1.47), $`-iA^i`$ and $`-iB^i`$ are two commuting representations of $`\mathfrak o(3)\cong\mathfrak{su}(2)`$, the Lie algebra spanned by the $`J^i`$ with the first relation in (1.45). A representation of $`\mathfrak o(1,3)`$ is therefore the same as two commuting representations of $`\mathfrak{su}(2)`$ on the same space.

The irreducible representations of $`\mathfrak{su}(2)`$ are $`V_j`$, $`j=0,\tfrac12,1,\ldots`$, with $`\dim V_j=2j+1`$ and basis $`|j,m\rangle`$, $`m=-j,\ldots,j`$. Let $`-iS^i_{(j)}`$ be the representation on $`V_j`$, so that $`S^3_{(j)}|j,m\rangle=m|j,m\rangle`$. Up to a change of basis, every finite-dimensional irreducible representation of $`\mathfrak o(1,3)`$ is $`V_{j_1}\otimes V_{j_2}`$ with

```math
\left.
A^i=S^i_{(j_1)}\otimes I_{2j_2+1},\qquad
B^i=I_{2j_1+1}\otimes S^i_{(j_2)},
\right.
\tag{1.49}
```

and every finite-dimensional representation is a direct sum of these. For $`X=\sum_i\theta^iJ^i+\sum_ib^iK^i`$ as in (0.37), (1.48) gives $`\rho(X)=-\sum_i(b^i+i\theta^i)A^i+\sum_i(b^i-i\theta^i)B^i`$, where the two sums commute, so by (1.49)

```math
\left.
e^{\rho(X)}=e^{-\sum_i(b^i+i\theta^i)S^i_{(j_1)}}\otimes e^{\sum_i(b^i-i\theta^i)S^i_{(j_2)}}.
\right.
\tag{1.50}
```

The irreducible representation (1.49) is denoted

```math
\left.
(j_1,j_2),\qquad j_1,j_2\in\{0,\tfrac12,1,\tfrac32,\ldots\},\qquad\dim=(2j_1+1)(2j_2+1).
\right.
\tag{1.51}
```

**Rotation by $`2\pi`$**

By (1.48), $`\rho(J^3)=-i(A^3+B^3)`$, so on $`(j_1,j_2)`$

```math
\left.
e^{2\pi J^3}=I_4,\qquad
e^{2\pi\rho(J^3)}=e^{-2\pi i(A^3+B^3)}=(-1)^{2(j_1+j_2)}I_n.
\right.
\tag{1.52}
```

So $`D(e^X):=e^{\rho(X)}`$ is a representation of $`SO(1,3)^+`$ only for integer $`j_1+j_2`$. For half-integer $`j_1+j_2`$ it is defined only up to sign; for the Dirac field, $`\Lambda_{\frac12}=-I_4`$ at $`\theta^3=2\pi`$.

**Projective Representations**

- **Projective representation of $`SO(1,3)^+`$**: a map $`D:SO(1,3)^+\to GL(n,\mathbb C)`$ with

```math
\left.
D(\Lambda_1)D(\Lambda_2)=c(\Lambda_1,\Lambda_2)\,D(\Lambda_1\Lambda_2),\qquad
c(\Lambda_1,\Lambda_2)\in\mathbb C\setminus\{0\}.
\right.
\tag{1.53}
```

On $`(j_1,j_2)`$ with half-integer $`j_1+j_2`$, choose for each $`\Lambda`$ one $`X`$ with $`e^X=\Lambda`$ and let $`D(\Lambda):=e^{\rho(X)}`$. Then

```math
\left.
D(\Lambda_1)D(\Lambda_2)=\pm D(\Lambda_1\Lambda_2),
\right.
\tag{1.54}
```

as shown after (1.61), so $`D`$ is a projective representation of $`SO(1,3)^+`$. No rescaling $`D(\Lambda)\to c(\Lambda)D(\Lambda)`$ with $`c(\Lambda)\in\mathbb C\setminus\{0\}`$ makes it a representation: $`e^{\pi J^1}`$ and $`e^{\pi J^2}`$ commute, while their images $`\pm e^{\pi\rho(J^1)}`$ and $`\pm e^{\pi\rho(J^2)}`$ anticommute,

```math
\left.
e^{\pi\rho(J^1)}e^{\pi\rho(J^2)}=-\,e^{\pi\rho(J^2)}e^{\pi\rho(J^1)},
\right.
\tag{1.55}
```

which follows from $`e^{\pi J^1}J^2e^{-\pi J^1}=-J^2`$, (1.44), and (1.52) with $`J^3`$ replaced by $`J^2`$.

**The Group $`SL(2,\mathbb C)`$**

```math
\left.
SL(2,\mathbb C):=\{g\in GL(2,\mathbb C)\mid\det g=1\}.
\right.
\tag{1.56}
```

For $`x\in\mathbb R^4`$, the matrix $`x\cdot\sigma:=x_\mu\sigma^\mu=x^0I_2-\mathbf x\cdot\boldsymbol\sigma`$ is Hermitian with $`\det(x\cdot\sigma)=x_\mu x^\mu`$, and every Hermitian $`2\times2`$ matrix has this form. For $`g\in SL(2,\mathbb C)`$, the matrix $`g\,(x\cdot\sigma)\,g^\dagger`$ is Hermitian, linear in $`x`$, and has the same determinant, so

```math
\left.
g\,(x\cdot\sigma)\,g^\dagger=:\bigl(\Lambda(g)x\bigr)\cdot\sigma
\right.
\tag{1.57}
```

defines $`\Lambda(g)\in O(1,3)`$. It satisfies

```math
\left.
\Lambda(g_1g_2)=\Lambda(g_1)\Lambda(g_2),\qquad
\Lambda(g_1)=\Lambda(g_2)\iff g_1=\pm g_2;
\right.
\tag{1.58}
```

the second relation holds because $`\Lambda(g)=I_4`$ requires $`gg^\dagger=I_2`$ and $`g\sigma^i=\sigma^ig`$, so $`g=\pm I_2`$.

On $`(\tfrac12,0)`$, $`A^i=\sigma^i/2`$ and $`B^i=0`$, so by (1.48), for $`X=\sum_i\theta^iJ^i+\sum_ib^iK^i`$ as in (0.37), $`\rho(X)=-\tfrac12(\mathbf b+i\boldsymbol\theta)\cdot\boldsymbol\sigma`$. These are all the traceless matrices in $`M_2(\mathbb C)`$. By (0.10), $`\rho(X)\,(x\cdot\sigma)+(x\cdot\sigma)\,\rho(X)^\dagger=(Xx)\cdot\sigma`$, so

```math
\left.
\Lambda\bigl(e^{-\frac12(\mathbf b+i\boldsymbol\theta)\cdot\boldsymbol\sigma}\bigr)=e^{X}.
\right.
\tag{1.59}
```

Since $`SL(2,\mathbb C)`$ and $`SO(1,3)^+`$ are connected, $`g\mapsto\Lambda(g)`$ maps $`SL(2,\mathbb C)`$ onto $`SO(1,3)^+`$, and by (1.58) it is two-to-one.

$`SL(2,\mathbb C)`$ is simply connected, so every representation $`\rho`$ of $`\mathfrak o(1,3)`$ gives a representation $`D`$ of $`SL(2,\mathbb C)`$ with

```math
\left.
D\bigl(e^{-\frac12(\mathbf b+i\boldsymbol\theta)\cdot\boldsymbol\sigma}\bigr)=e^{\rho(X)}.
\right.
\tag{1.60}
```

On $`(\tfrac12,0)`$, $`D(g)=g`$. On $`(j_1,j_2)`$, since $`-I_2=e^{-i\pi\sigma^3}`$, (1.52) gives

```math
\left.
D(-I_2)=(-1)^{2(j_1+j_2)}I_n.
\right.
\tag{1.61}
```

For integer $`j_1+j_2`$, $`D(g)`$ depends only on $`\Lambda(g)`$, and $`D(\Lambda(g)):=D(g)`$ is a representation of $`SO(1,3)^+`$. For half-integer $`j_1+j_2`$, the $`D(\Lambda)`$ of (1.54) is $`D(g)`$ for one of the two $`g`$ with $`\Lambda(g)=\Lambda`$, and $`D(-g)=-D(g)`$, so $`D(\Lambda_1)D(\Lambda_2)=D(g_1g_2)=\pm D(\Lambda_1\Lambda_2)`$, which is (1.54).

<br><br>

<a id="field-definition"></a>
#### Definition of Fields

**Definition**

```math
\left.
\text{Field}:\text{Spacetime}\longrightarrow\text{Vector Space},
\right.
\tag{1.62}
```

```math
\left.
\Psi:\mathbb R^4\longrightarrow\mathbb R^n\ \text{or}\ \mathbb C^n
\right.
\tag{1.63}
```

Additional regularity conditions, such as $`C^\infty`$ smoothness, may be imposed.

Let $`D`$ be an $`n`$-dimensional representation of $`SL(2,\mathbb C)`$. For $`g\in SL(2,\mathbb C)`$ and $`a\in\mathbb R^4`$, write $`\Lambda:=\Lambda(g)`$, so that $`(\Lambda,a)\in ISO(1,3)^+`$. The space of fields $`\{\Psi\}`$ carries the representation

```math
\left.
\Psi\xrightarrow{\;(g,a)\;}U(g,a)\Psi,
\right.
\tag{1.64}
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
\tag{1.65}
```

It satisfies $`U(g_1,a_1)U(g_2,a_2)=U(g_1g_2,\Lambda(g_1)a_2+a_1)`$.

If $`D(-I_2)=I_n`$, then $`D(g)`$ and $`U(g,a)`$ depend on $`g`$ only through $`\Lambda`$; they are written $`D(\Lambda)`$ and $`U(\Lambda,a)`$, and $`U`$ is a representation of $`ISO(1,3)^+`$. In general, $`D(\Lambda)`$ and $`U(\Lambda,a)`$ stand for $`D(g)`$ and $`U(g,a)`$ with either of the two $`g`$ such that $`\Lambda(g)=\Lambda`$; by (1.61), they are defined up to sign on the components with half-integer $`j_1+j_2`$.

$`D`$ is recovered from $`U`$ through $`[U(g,0)\Psi](0)=D(g)\Psi(0)`$. Hence

```math
\left.
\begin{aligned}
\Psi_\alpha(x),\ \alpha=1,\ldots,n
&\quad\Longleftrightarrow\quad\text{infinite-dimensional representation }U(g,a)\\
&\quad\Longleftrightarrow\quad n\text{-dimensional representation }D(g)\text{ of }SL(2,\mathbb C).
\end{aligned}
\right.
\tag{1.66}
```

By (1.51) and (1.60), $`D`$ is a direct sum of representations $`(j_1,j_2)`$.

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
\tag{1.67}
```

in which $`\partial_\mu\Psi_\alpha`$ are independent variables, with no explicit dependence on $`x`$.

- **Action**: the functional on fields, for any bounded region $`\Omega\subset\mathbb R^4`$,

```math
\left.
S[\Psi]:=\int_\Omega d^4x\,\mathcal L\bigl(\Psi_\alpha(x),\partial_\mu\Psi_\alpha(x)\bigr).
\right.
\tag{1.68}
```

- **Solutions**: fields $`\Psi`$ at which $`S`$ is stationary under variations vanishing on $`\partial\Omega`$,

```math
\left.
\frac{d}{ds}S[\Psi+s\eta]\Big|_{s=0}=0,
\right.
\tag{1.69}
```

for every smooth $`\eta`$ with $`\eta|_{\partial\Omega}=0`$ and every $`\Omega`$.

**Conditions on the Lagrangian Density**

For the local relativistic field theories considered here, we require:

- **Lorentz invariance:** the action constructed from $`\mathcal L`$ is a Lorentz scalar.
- **Reality:** the Lagrangian density $`\mathcal L`$ is real.
- **Locality:** $`\mathcal L`$ depends only on the fields and finitely many of their derivatives at the same spacetime point.

Further mathematical restrictions may be imposed as conventional choices rather than universal axioms; ultimately, the essential requirement is agreement with physical reality, so that the Lagrangian describes or explains at least part of the real world.




**Euler–Lagrange Equations**

As in (1.6), integrating by parts in (1.69) and using $`\eta|_{\partial\Omega}=0`$, $`\Psi`$ is a solution if and only if

```math
\left.
\partial_\mu\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}
-\frac{\partial\mathcal L}{\partial\Psi_\alpha}=0.
\right.
\tag{1.70}
```

**Hamiltonian Formulation**

For a regular Legendre transformation,

```math
\left.
\pi_\alpha:=\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}.
\right.
\tag{1.71}
```

The Hamiltonian density and Hamiltonian are

```math
\left.
\mathcal H:=\pi_\alpha\dot\Psi_\alpha-\mathcal L,\qquad H=\int d^3x\,\mathcal H.
\right.
\tag{1.72}
```

Hamilton’s equations read

```math
\left.
\dot\Psi_\alpha(t,\mathbf x)=\frac{\delta H}{\delta\pi_\alpha(t,\mathbf x)}, \qquad
\dot\pi_\alpha(t,\mathbf x)=-\frac{\delta H}{\delta\Psi_\alpha(t,\mathbf x)}.
\right.
\tag{1.73}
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
\tag{1.74}
```

where the form of $`\Psi'`$ is given in (1.77) and (1.87): for $`\phi_\lambda=(\Lambda,a)`$ a Poincaré transformation, $`\Psi'=U(\Lambda,a)\Psi`$ of (1.65); for an internal transformation, $`x'=x`$ and $`\Psi'=g(\lambda)\Psi`$.

**Symmetry Transformations**

- **Symmetry transformation**: a transformation under which the action of every field is invariant for every region,

```math
\left.
S'=S\quad\text{for every }\Psi\text{ and every }\Omega,
\right.
\tag{1.75}
```

with $`S'`$ the action of $`\Psi'`$ over $`\phi_\lambda(\Omega)`$, written out in (1.79).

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
\tag{1.76}
```

is a conserved quantity, where $`\delta_0\Psi_\alpha`$ is defined in (1.77), the derivatives with respect to $`\lambda`$ are taken at $`\lambda=0`$, and the fall-off condition makes the integral converge and the surface term in (1.85) vanish.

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
\tag{1.77}
```

Here $`\Psi'`$ is the transformed field. Using the pushforward $`(\phi_\lambda)_*\Psi:=\Psi\circ\phi_\lambda^{-1}`$, we write $`\Psi'_\alpha=D_{\alpha\beta}(\Lambda)\,[(\phi_\lambda)_*\Psi]_\beta`$. Evaluating at $`x'`$ gives $`\Psi'_\alpha(x')=D_{\alpha\beta}(\Lambda)\Psi_\beta(x)`$, which is the last equality in the first line, so the first variation, $`\delta_0\Psi_\alpha`$, describes the transformation of the field itself. For $`\phi_\lambda=(\Lambda,a)`$, $`\Psi'=U(\Lambda,a)\Psi`$ by (1.65), which is the last equality in the second line. If $`\phi_\lambda`$ is not a Poincaré transformation, $`D(\Lambda)`$ is replaced by the identity and $`\delta_0\Psi_\alpha=0`$.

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
\tag{1.78}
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
\tag{1.79}
```

where $`\partial'_\mu:=\partial/\partial x'^\mu`$. The same function $`\mathcal L`$ is used in $`S'`$: the transformation acts on the field configuration and on the region $`\Omega`$, not on the Lagrangian. No property of $`\mathcal L`$ is assumed here.

Change the integration variable in $`S'`$ from $`x'`$ back to $`x`$, so that $`\phi_\lambda(\Omega)`$ becomes $`\Omega`$. To first order in $`\lambda`$,

```math
\left.
d^4x'
=\det\!\left(\frac{\partial x'^\mu}{\partial x^\nu}\right)d^4x
=\bigl(1+\partial_\mu\delta x^\mu\bigr)d^4x.
\right.
\tag{1.80}
```

The derivative transforms as

```math
\left.
\partial'_\mu
=\frac{\partial x^\nu}{\partial x'^\mu}\partial_\nu
=\partial_\mu-(\partial_\mu\delta x^\nu)\partial_\nu.
\right.
\tag{1.81}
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
\tag{1.82}
```

where the first line uses the field variation defined in (1.77). Hence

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
\tag{1.83}
```

Expanding (1.83) to first order in $`\lambda`$ gives the off-shell identity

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
\tag{1.84}
```

The second equality substitutes $`\delta_0\Psi_\alpha=\delta\Psi_\alpha+\delta x^\nu\partial_\nu\Psi_\alpha`$ from (1.78) and uses the product rule together with $`\partial_\nu\mathcal L=\frac{\partial\mathcal L}{\partial\Psi_\alpha}\partial_\nu\Psi_\alpha+\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}\partial_\nu\partial_\mu\Psi_\alpha`$; the latter holds because $`\mathcal L`$ has no explicit $`x`$-dependence.

By hypothesis, the action is invariant: $`S'=S`$. Take $`\Omega=[t_1,t_2]\times V`$ and let $`\Psi_\alpha`$ satisfy the Euler–Lagrange equations, so that the Euler–Lagrange term in (1.84) vanishes. Gauss's theorem then gives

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
\tag{1.85}
```

By the fall-off condition, the surface term vanishes as $`V\to\mathbb R^3`$. Since $`t_1`$ and $`t_2`$ are arbitrary,

```math
\left.
\int d^3x\,\biggl(
\mathcal L\,\delta x^0
+\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\delta\Psi_\alpha
\biggr)=\text{const}.
\right.
\tag{1.86}
```

Substituting $`\delta\Psi_\alpha=\delta_0\Psi_\alpha-\delta x^\nu\partial_\nu\Psi_\alpha`$ from (1.78), differentiating with respect to $`\lambda`$, and reversing the overall sign gives (1.76) for coordinate transformations.

**(B) Internal Transformation**

Now $`\phi_\lambda`$ acts trivially on spacetime, and on the field by a constant matrix $`g(\lambda)`$ with $`g(0)=I_n`$:

```math
\left.
x'^\mu=x^\mu,\qquad
\Psi'_\alpha(x)=g_{\alpha\beta}(\lambda)\,\Psi_\beta(x).
\right.
\tag{1.87}
```

Hence $`\delta x^\mu=0`$, and the two variations in (1.77) coincide: $`\delta\Psi_\alpha(x)=\delta_0\Psi_\alpha(x)=g_{\alpha\beta}(\lambda)\Psi_\beta(x)-\Psi_\alpha(x)`$. Repeating (1.79)–(1.86) with $`\delta x^\mu=0`$: in (1.80)–(1.81), $`d^4x'=d^4x`$ and $`\partial'_\mu=\partial_\mu`$; the terms containing $`\delta x^\mu`$ drop out of (1.83)–(1.85); and (1.86) becomes

```math
\left.
\int d^3x\,\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\,\delta_0\Psi_\alpha=\text{const}.
\right.
\tag{1.88}
```

Differentiating with respect to $`\lambda`$ and reversing the overall sign gives (1.76) with $`\delta x^\mu=0`$. $`\square`$

<a id="spacetime-conserved-quantities"></a>
**(1) Spacetime Translations and Energy–Momentum**

Take $`\phi_\lambda(x)=x+\lambda\epsilon`$ for a fixed $`\epsilon\in\mathbb R^4`$, so that $`\delta x^\mu=\lambda\epsilon^\mu`$, $`\Lambda=I_4`$ and $`\delta_0\Psi_\alpha=0`$. By (1.79)–(1.83), $`S'=S`$ holds because $`\mathcal L`$ has no explicit $`x`$-dependence, and (1.76) gives

```math
\left.
\mathcal Q=\epsilon^\nu\int d^3x\Bigl(\frac{\partial\mathcal L}{\partial\dot\Psi_\alpha}\partial_\nu\Psi_\alpha-\delta^0{}_\nu\mathcal L\Bigr)=\epsilon^\nu P_\nu,
\right.
\tag{1.89}
```

with the canonical energy–momentum tensor and four-momentum

```math
\left.
T^\mu{}_\nu:=\frac{\partial\mathcal L}{\partial(\partial_\mu\Psi_\alpha)}
\,\partial_\nu\Psi_\alpha-\delta^\mu{}_\nu\mathcal L, \qquad
\partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.90}
```

```math
\left.
P_\nu:=\int d^3x\,T^0{}_\nu, \qquad
\frac{dP_\nu}{dt}=0, \qquad
P_0=H.
\right.
\tag{1.91}
```

Here $`\partial_\mu T^\mu{}_\nu=0`$ holds on shell by (1.70), and $`P_0=H`$ by (1.72).

<br><br>

