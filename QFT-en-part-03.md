> English, part 3/6 · [Complete file](QFT.md) · [1](QFT-en-part-01.md) · [2](QFT-en-part-02.md) · [3](QFT-en-part-03.md) · [4](QFT-en-part-04.md) · [5](QFT-en-part-05.md) · [6](QFT-en-part-06.md)

<a id="canonical-quantization"></a>
<a id="canonical-commutation-relations"></a>
### 2.2 Canonical Quantization

Consider a field $`\phi:\mathbb R^4\to\mathbb R^n`$ without Dirac constraints, with components $`\phi_a`$.

The Lagrangian density is a smooth function

```math
\left.
\begin{aligned}
\mathcal L:\mathbb R^n\times(\mathbb R^n)^4&\to\mathbb R,\\
(x,y^\mu)&\mapsto\mathcal L(x,y^\mu),
\end{aligned}
\right.
\tag{2.26}
```

where $`y^\mu\in\mathbb R^n`$, $`\mu=0,\ldots,3`$.

Write $`\mathcal L|_\phi`$ and $`\frac{\partial\mathcal L}{\partial y^\mu_a}\big|_\phi`$ for $`\mathcal L`$ and its partial derivatives evaluated at $`\bigl(\phi(x),\partial_\mu\phi(x)\bigr)`$; they are functions of $`x`$.

The Lagrangian is

```math
\left.
L(t):=\int d^3x\,\mathcal L|_\phi(t,\mathbf x).
\right.
\tag{2.27}
```

At each fixed time, the field values form an infinite set of generalized coordinates:

```math
\left.
i\longleftrightarrow(a,\mathbf x),
\qquad
q_i(t)\longleftrightarrow\phi_a(t,\mathbf x).
\right.
\tag{2.28}
```

**Conjugate momentum**

The momentum density conjugate to $`\phi_a(t,\mathbf x)`$ is

```math
\left.
\pi_a(t,\mathbf x)
:=
\frac{\partial\mathcal L}{\partial y^0_a}\Big|_\phi(t,\mathbf x).
\right.
\tag{2.29}
```

**Poisson brackets and commutation relations**

The classical fields obey the equal-time canonical Poisson brackets

```math
\left.
\begin{aligned}
\{\phi_a(t,\mathbf x),\pi_b(t,\mathbf y)\}_{\mathrm{PB}}
&=\delta_{ab}\delta^{(3)}(\mathbf x-\mathbf y),\\
\{\phi_a(t,\mathbf x),\phi_b(t,\mathbf y)\}_{\mathrm{PB}}
&=\{\pi_a(t,\mathbf x),\pi_b(t,\mathbf y)\}_{\mathrm{PB}}=0.
\end{aligned}
\right.
\tag{2.30}
```

Canonical quantization promotes the fields and their conjugate momenta to operators and replaces these fundamental Poisson brackets according to

```math
\left.
\{\ ,\ \}_{\mathrm{PB}}
\longrightarrow
\frac{1}{i}[\ ,\ ].
\right.
\tag{2.31}
```

Thus,

```math
\left.
\begin{aligned}
[\hat\phi_a(t,\mathbf x),\hat\pi_b(t,\mathbf y)]
&=i\,\delta_{ab}\delta^{(3)}(\mathbf x-\mathbf y),\\
[\hat\phi_a(t,\mathbf x),\hat\phi_b(t,\mathbf y)]
&=[\hat\pi_a(t,\mathbf x),\hat\pi_b(t,\mathbf y)]=0.
\end{aligned}
\right.
\tag{2.32}
```

Here $`\delta_{ab}\delta^{(3)}(\mathbf x-\mathbf y)`$ generalizes the Kronecker delta $`\delta_{ij}`$ to the field labels $`(a,\mathbf x)`$.

<br><br>

<a id="free-real-scalar-field-quantization"></a>
#### Quantization of the Free Real Scalar Field

For a free field of mass $`m`$, use the Lorentz-invariant measure $`d\Pi_{\mathbf p}`$ and positive-energy four-momentum $`p`$:

```math
\left.
E_{\mathbf p}=\sqrt{\mathbf p^2+m^2},\qquad p^0=E_{\mathbf p},\qquad d\Pi_{\mathbf p}:=\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}.
\right.
\tag{2.33}
```

The free field has the mode expansion

```math
\left.
\hat\phi_I(x)=\int d\Pi_{\mathbf p}\left(\hat a_{\mathbf p}e^{-ip\cdot x}+\hat a_{\mathbf p}^\dagger e^{+ip\cdot x}\right).
\right.
\tag{2.34}
```

The vacuum is normalized to one. The creation operators define covariantly normalized one-particle states:

```math
\left.
[\hat a_{\mathbf p},\hat a_{\mathbf q}^\dagger]=2E_{\mathbf p}(2\pi)^3\delta^{(3)}(\mathbf p-\mathbf q),\qquad
[\hat a_{\mathbf p},\hat a_{\mathbf q}]=[\hat a_{\mathbf p}^\dagger,\hat a_{\mathbf q}^\dagger]=0.
\right.
\tag{2.35}
```

The vacuum and one-particle states satisfy

```math
\left.
\hat a_{\mathbf p}|0\rangle=0,\qquad |\mathbf p\rangle:=\hat a_{\mathbf p}^\dagger|0\rangle.
\right.
\tag{2.36}
```

Their inner product is

```math
\left.
\langle\mathbf p|\mathbf q\rangle=2E_{\mathbf p}(2\pi)^3\delta^{(3)}(\mathbf p-\mathbf q).
\right.
\tag{2.37}
```

Normal ordering, denoted by colons, places creation operators to the left of annihilation operators. With the vacuum energy subtracted,

```math
\left.
:\hat H_0:=\int d\Pi_{\mathbf p}\,E_{\mathbf p}\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p},\qquad
:\hat{\mathbf P}:=\int d\Pi_{\mathbf p}\,\mathbf p\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}.
\right.
\tag{2.38}
```

The number operator is

```math
\left.
\hat N=\int d\Pi_{\mathbf p}\,\hat a_{\mathbf p}^\dagger\hat a_{\mathbf p}.
\right.
\tag{2.39}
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

Using the spinors and their normalization in [Section 1.7](QFT-en-part-02.md#dirac-field), the operators $`\hat b_{\mathbf p}^s`$ and $`\hat c_{\mathbf p}^s`$ annihilate particles and antiparticles, respectively:

```math
\left.
\hat\psi_I(x)=\sum_{s=1}^{2}\int d\Pi_{\mathbf p}\left(\hat b_{\mathbf p}^s u^s(p)e^{-ip\cdot x}+\hat c_{\mathbf p}^{s\dagger}v^s(p)e^{+ip\cdot x}\right).
\right.
\tag{2.40}
```

Fermionic quantization uses anticommutators; $`\alpha,\beta`$ below are Dirac component indices. All mode anticommutators not displayed vanish, and both annihilation operators annihilate $`|0\rangle`$.

```math
\left.
\{\hat b_{\mathbf p}^r,\hat b_{\mathbf q}^{s\dagger}\}=\{\hat c_{\mathbf p}^r,\hat c_{\mathbf q}^{s\dagger}\}=2E_{\mathbf p}(2\pi)^3\delta^{rs}\delta^{(3)}(\mathbf p-\mathbf q).
\right.
\tag{2.41}
```

The equal-time field anticommutators are

```math
\left.
\begin{aligned}
\{\hat\psi_{I,\alpha}(t,\mathbf x),\hat\psi_{I,\beta}^\dagger(t,\mathbf y)\}&=\delta_{\alpha\beta}\delta^{(3)}(\mathbf x-\mathbf y),\\
\{\hat\psi_{I,\alpha}(t,\mathbf x),\hat\psi_{I,\beta}(t,\mathbf y)\}&=0.
\end{aligned}
\right.
\tag{2.42}
```

Fermionic normal ordering includes a minus sign for every interchange of fermionic operators. The normal-ordered energy, momentum, and net fermion number are

```math
\left.
\begin{aligned}
:\hat H_0:&=\sum_s\int d\Pi_{\mathbf p}\,E_{\mathbf p}\left(\hat b_{\mathbf p}^{s\dagger}\hat b_{\mathbf p}^s+\hat c_{\mathbf p}^{s\dagger}\hat c_{\mathbf p}^s\right),\\
:\hat{\mathbf P}:&=\sum_s\int d\Pi_{\mathbf p}\,\mathbf p\left(\hat b_{\mathbf p}^{s\dagger}\hat b_{\mathbf p}^s+\hat c_{\mathbf p}^{s\dagger}\hat c_{\mathbf p}^s\right).
\end{aligned}
\right.
\tag{2.43}
```

The net fermion number is

```math
\left.
\hat Q:=\int d^3x:\hat\psi_I^\dagger\hat\psi_I:
=\sum_s\int d\Pi_{\mathbf p}\left(\hat b_{\mathbf p}^{s\dagger}\hat b_{\mathbf p}^s-\hat c_{\mathbf p}^{s\dagger}\hat c_{\mathbf p}^s\right).
\right.
\tag{2.44}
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

Following the second viewpoint in [Section 1.4](QFT-en-part-01.md#classical-dynamics), $`t`$ is replaced by $`x^\mu`$.

**Principle**

- **Configuration space**: $`\mathrm{Conf}=\mathbb R^n`$.
- **Dynamical structure**: the Lagrangian density

```math
\left.
\begin{aligned}
\mathcal L:\mathbb R^n\times(\mathbb R^n)^4&\to\mathbb R,\\
(x,y^\mu)&\mapsto\sum_{a=1}^n\frac12y_a^\mu y_{a\mu}-V(x),
\end{aligned}
\right.
\tag{3.29}
```

in which $`y^\mu\in\mathbb R^n`$, $`\mu=0,\ldots,3`$, and $`V:\mathbb R^n\to\mathbb R`$ is smooth.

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

In the path integral the field takes the place of the path: a path (3.30) is a classical field (1.63) restricted to $`[t_i,t_f]\times\mathbb R^3`$. Paths are therefore denoted by $`\Psi`$, and the integrals below are over field configurations.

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

Take $`n=1`$, $`\mathrm{Conf}=\mathbb R`$ and $`V(\phi)=\frac12m^2\phi^2+\frac1{3!}\lambda\phi^3`$ in (3.29), and denote the path $`\Psi`$ of (3.30) by $`\phi`$. With $`\Box:=\partial_\mu\partial^\mu`$ as in (1.127),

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

Closing the $`p^0`$ contour of (0.66) in the lower half-plane for $`x^0>0`$ and in the upper half-plane for $`x^0<0`$, around the poles $`p^0=\pm(E_{\mathbf p}-i\varepsilon')`$ with $`E_{\mathbf p}`$ as in (2.33) and $`\varepsilon'\to0^+`$,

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

For $`S_0`$ the vacuum is $`|0\rangle`$ of (2.36). At $`t=0`$ the Schrödinger-picture operators are $`\hat\phi(\mathbf x)=\hat\phi_I(0,\mathbf x)`$ and $`\hat\pi(\mathbf x)=\partial_0\hat\phi_I(0,\mathbf x)`$ by (4.2) and (1.115). Inverting (2.34), and acting with $`\hat\pi(\mathbf x)`$ as $`-i\,\delta/\delta\Phi(\mathbf x)`$ on $`\langle\Phi|0\rangle`$,

```math
\left.
\hat a_{\mathbf p}=\int d^3x\,e^{-i\mathbf p\cdot\mathbf x}\bigl[E_{\mathbf p}\hat\phi(\mathbf x)+i\hat\pi(\mathbf x)\bigr].
\right.
\tag{3.59}
```

The vacuum condition in the field basis reads

```math
\left.
0=\langle\Phi|\hat a_{\mathbf p}|0\rangle=\int d^3x\,e^{-i\mathbf p\cdot\mathbf x}\Bigl[(\mathcal E\Phi)(\mathbf x)+\frac{\delta}{\delta\Phi(\mathbf x)}\Bigr]\langle\Phi|0\rangle\quad\text{for all }\mathbf p.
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

The Proca Lagrangian (1.208) is singular, $`\Pi^0=0`$ in (1.210), and its constraints (1.213) are second class (1.214).

**Reduced Phase Space**

By (1.211), $`\{\chi_1(\mathbf x),\chi_1(\mathbf y)\}_{\mathrm{PB}}=\{\chi_2(\mathbf x),\chi_2(\mathbf y)\}_{\mathrm{PB}}=0`$, so with (1.214), $`(C^{-1})_{11}=(C^{-1})_{22}=0`$. Among $`\{A_j,\chi_a\}_{\mathrm{PB}}`$ and $`\{\Pi^j,\chi_a\}_{\mathrm{PB}}`$, only $`\{A_j,\chi_2\}_{\mathrm{PB}}\neq0`$. Hence (1.109) gives

```math
\left.
\{A_j(\mathbf x),\Pi^k(\mathbf y)\}_{\mathrm D}=\delta_j{}^k\delta^{(3)}(\mathbf x-\mathbf y),\qquad
\{A_j(\mathbf x),A_k(\mathbf y)\}_{\mathrm D}=\{\Pi^j(\mathbf x),\Pi^k(\mathbf y)\}_{\mathrm D}=0.
\right.
\tag{3.71}
```

With (1.213) imposed strongly, $`\Pi^0=0`$ and $`A_0`$ is given by (1.216). The canonical variables are $`A_j,\Pi^j`$, and the Hamiltonian (1.217) splits as $`H_{\mathrm{red}}=H_\Pi+H_A`$:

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

with $`\mathcal H_{\mathrm{red}}`$ the integrand of (1.217).

**Constraints in the Measure**

At each $`t_k`$, $`0\le k\le N`$, insert $`1=\int\mathcal D\Pi^0\,\delta[\Pi^0]\int\mathcal DA_0\,\delta[A_0+\partial_j\Pi^j/m^2]`$, where $`\mathcal DA_0\,\mathcal D\Pi^0:=\prod_{\mathbf x}dA_0(\mathbf x)\,d\Pi^0(\mathbf x)`$ and $`\delta[f]:=\prod_{\mathbf x}\delta(f(\mathbf x))`$. On the support, $`\Pi^0\dot A_0=0`$, and the integrand $`\mathcal H_c`$ of $`H_c`$ in (1.212) equals $`\mathcal H_{\mathrm{red}}`$. Pointwise, $`\delta(A_0+\partial_j\Pi^j/m^2)=m^2\delta(\chi_2)`$, and by (1.214), $`|\det C|^{1/2}=\prod_{\mathbf x}m^2`$. Hence

```math
\left.
K(\Phi_f,\Phi_i)=\int_{\Phi_i}^{\Phi_f}\mathcal DA_\mu\,\mathcal D\Pi^\mu\,|\det C|^{1/2}\,\delta[\chi_1]\,\delta[\chi_2]\,
\exp\Bigl(i\int d^4x\,\bigl[\Pi^\mu\dot A_\mu-\mathcal H_c\bigr]\Bigr),
\right.
\tag{3.76}
```

with only $`A_j`$ fixed at $`t_i`$ and $`t_f`$. For general second-class constraints, (3.76) holds with $`\chi_1,\chi_2`$ replaced by the $`\chi_a^{\mathrm{sc}}`$ and $`C`$ by (1.108).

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

The $`\Pi^j`$ integrals are Gaussian with field-independent coefficients, as in (3.24). By (1.208),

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

which reduces to the $`\hat U_I(t,0)`$ of (4.6) at $`t_0=0`$; when $`\hat H`$ has no explicit time dependence, $`\hat U_S(t,t_0)=e^{-i\hat H(t-t_0)}`$ by (2.4). Since $`[\hat V_I(t_1),\hat V_I(t_2)]\neq0`$ in general, case (3) of [Section 2.1](QFT-en-part-02.md#schrodinger-picture) applies, and by (2.11)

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

