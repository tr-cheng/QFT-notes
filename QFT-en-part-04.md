> English, part 4/6 · [Complete file](QFT.md) · [1](QFT-en-part-01.md) · [2](QFT-en-part-02.md) · [3](QFT-en-part-03.md) · [4](QFT-en-part-04.md) · [5](QFT-en-part-05.md) · [6](QFT-en-part-06.md)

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

Since $`\bar\psi_1\gamma^\mu\psi_2=\overline{P_L\psi_1}\gamma^\mu P_L\psi_2+\overline{P_R\psi_1}\gamma^\mu P_R\psi_2`$ by (1.203), the $`A_\mu^{\mathrm{em}}`$ terms combine into the Dirac fields $`l:=l_L+E_R`$, $`u:=u_L+u_R`$ and $`d:=d_L+d_R`$. 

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

This is the internal transformation (1.87) with $`g`$ now depending on $`x`$. The quark fields transform as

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

