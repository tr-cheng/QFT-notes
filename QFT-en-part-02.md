> English, part 2/6 · [Complete file](QFT.md) · [1](QFT-en-part-01.md) · [2](QFT-en-part-02.md) · [3](QFT-en-part-03.md) · [4](QFT-en-part-04.md) · [5](QFT-en-part-05.md) · [6](QFT-en-part-06.md)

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
\tag{1.92}
```

- **Hessian**: the symmetric matrix

```math
\left.
W_{ab}:=\frac{\partial^2L}{\partial\dot q_a\,\partial\dot q_b}(q,\dot q),\qquad a,b=1,\ldots,n.
\right.
\tag{1.93}
```

- **Regular and singular Lagrangians**: $`L`$ is regular if $`\det W\neq0`$ on $`\mathrm{Conf}\times\mathbb R^n`$, and singular otherwise. For a singular $`L`$ we assume that $`\mathop{\rm rank}\nolimits\,W=r<n`$ is constant.

If $`L`$ is regular, (1.92) can be solved for the velocities, $`\dot q=\dot q(q,p)`$, and

```math
\left.
H(q,p):=\sum_{a=1}^np_a\,\dot q_a(q,p)-L\bigl(q,\dot q(q,p)\bigr)
\right.
\tag{1.94}
```

is the Hamiltonian (1.26) of [Section 1.2](QFT-en-part-01.md#hamiltonian-formalism). In the rest of this section $`L`$ is singular.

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
\tag{1.95}
```

Indices $`\mu,\nu`$ run over the remaining values $`r+1,\ldots,n`$. By the implicit function theorem, the first $`r`$ equations of (1.92) can be solved locally for $`\dot q_1,\ldots,\dot q_r`$:

```math
\left.
\dot q_a=\varphi_a(q,p_b,\dot q_\mu),\qquad a=1,\ldots,r,
\right.
\tag{1.96}
```

where $`p_b`$ and $`\dot q_\mu`$ stand for $`(p_1,\ldots,p_r)`$ and $`(\dot q_{r+1},\ldots,\dot q_n)`$.

Substituting (1.96) into the remaining equations of (1.92) gives

```math
\left.
p_\mu=\frac{\partial L}{\partial\dot q_\mu}\bigl(q,\varphi(q,p_b,\dot q_\nu),\dot q_\nu\bigr)=:g_\mu(q,p_b,\dot q_\nu),
\right.
\tag{1.97}
```

and one can further show that $`g_\mu`$ does not depend on $`\dot q_\nu`$, as follows.

Differentiating the identity $`p_b=\frac{\partial L}{\partial\dot q_b}(q,\varphi,\dot q_\nu)`$ with respect to $`\dot q_\nu`$ gives $`\sum_{a=1}^rW_{ba}\frac{\partial\varphi_a}{\partial\dot q_\nu}=-W_{b\nu}`$, hence

```math
\left.
\frac{\partial}{\partial\dot q_\nu}\frac{\partial L}{\partial\dot q_\mu}\bigl(q,\varphi,\dot q\bigr)
=W_{\mu\nu}+\sum_{a=1}^rW_{\mu a}\frac{\partial\varphi_a}{\partial\dot q_\nu}
=W_{\mu\nu}-\sum_{a,b=1}^rW_{\mu a}\bigl(W^{-1}\bigr)_{ab}W_{b\nu}=0,
\right.
\tag{1.98}
```

with $`(W^{-1})_{ab}`$ the inverse of the block (1.95). The last expression is the Schur complement of that block in $`W`$, which vanishes since $`\mathop{\rm rank}\nolimits\,W=r`$.

- **Primary constraints**:

```math
\left.
\chi_\mu(q,p):=p_\mu-g_\mu(q,p_b)=0,\qquad\mu=r+1,\ldots,n.
\right.
\tag{1.99}
```

The $`n`$ equations (1.92) are equivalent to (1.96) together with (1.99). The constraints (1.99) involve only $`(q,p)`$ and define the constraint surface in phase space, the image of the map $`(q,\dot q)\mapsto(q,p(q,\dot q))`$.

- **Weak equality**: $`F\approx G`$ means that the phase-space functions $`F`$ and $`G`$ agree on the constraint surface.

**Canonical Hamiltonian**

Define

```math
\left.
H_c:=\sum_{a=1}^np_a\dot q_a-L(q,\dot q),
\right.
\tag{1.100}
```

with (1.96) substituted for $`\dot q_1,\ldots,\dot q_r`$, so that $`H_c`$ is a function of $`(q,p,\dot q_\mu)`$. By (1.96), (1.97) and (1.99),

```math
\left.
\frac{\partial H_c}{\partial\dot q_\nu}
=\sum_{a=1}^r\Bigl(p_a-\frac{\partial L}{\partial\dot q_a}\Bigr)\frac{\partial\varphi_a}{\partial\dot q_\nu}
+p_\nu-\frac{\partial L}{\partial\dot q_\nu}
=\chi_\nu(q,p),
\right.
\tag{1.101}
```

which is independent of $`\dot q_\mu`$ and vanishes on the constraint surface. Hence $`H_c`$ is independent of $`\dot q_\mu`$ on the constraint surface, where by (1.99) it is a function of $`(q,p_1,\ldots,p_r)`$ alone.

By (1.99), every phase-space point obtained from $`(q,\dot q)`$ satisfies the primary constraints. Thus every physical trajectory must lie on the primary constraint surface.

Let $`H_0(q,p_1,\ldots,p_r)`$ denote the value of $`H_c`$ on this surface. If we use the same expression as a Hamiltonian on the full phase space, Hamilton's equations give

```math
\left.
\dot q_\mu=\frac{\partial H_0}{\partial p_\mu}=0,
\qquad \mu=r+1,\ldots,n.
\right.
\tag{1.102}
```

Yet the momentum equations (1.92) leave these velocities undetermined. Using $`H_0`$ alone would therefore impose an extra condition on the motion. The values of $`H_c`$ on the primary constraint surface alone do not determine the Hamiltonian evolution.

**Total Hamiltonian and Consistency**

Let $`H_c`$ be the canonical Hamiltonian and $`u^\mu(t)`$ the multipliers of the primary constraints $`\chi_\mu`$ in (1.99).

```math
\left.
H_T=H_c+\sum_{\mu=r+1}^{n}u^\mu(t)\chi_\mu.
\right.
\tag{1.103}
```

Each constraint $`\chi`$ must be preserved in time. This requires

```math
\left.
\dot\chi=\frac{\partial\chi}{\partial t}
+\{\chi,H_T\}_{\mathrm{PB}}\approx0.
\right.
\tag{1.104}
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
\tag{1.105}
```

In canonical coordinates this gives

```math
\left.
\{q_a,p_b\}_{\mathrm{PB}}=\delta_{ab}.
\right.
\tag{1.106}
```

Let $`\chi_A`$ run over all constraints, including primary, secondary and any higher constraints. Their common zero set is the final constraint surface. A constraint is first class if its Poisson bracket with each $`\chi_A`$ vanishes on this surface. After separating all first-class combinations, the remaining second-class constraints $`\chi_a^{\mathrm{sc}}`$ have an invertible bracket matrix:

```math
\left.
\{\chi^{\mathrm{fc}},\chi_A\}_{\mathrm{PB}}\approx0
\quad\text{for all }A.
\right.
\tag{1.107}
```

The second-class constraints have the bracket matrix

```math
\left.
C_{ab}:=\{\chi_a^{\mathrm{sc}},\chi_b^{\mathrm{sc}}\}_{\mathrm{PB}},
\qquad
\det C\ne0.
\right.
\tag{1.108}
```

**Dirac Bracket**

```math
\left.
\{F,G\}_{\mathrm D}
:=\{F,G\}_{\mathrm{PB}}
-\sum_{a,b}\{F,\chi_a^{\mathrm{sc}}\}_{\mathrm{PB}}
(C^{-1})_{ab}\{\chi_b^{\mathrm{sc}},G\}_{\mathrm{PB}}.
\right.
\tag{1.109}
```

For each second-class constraint this gives

```math
\left.
\{F,\chi_a^{\mathrm{sc}}\}_{\mathrm D}=0.
\right.
\tag{1.110}
```

Second-class constraints may then be imposed strongly. For fields, use functional derivatives, spatial integrals, and inverse integral kernels.

**Physical Degrees of Freedom**

For a regular system with independent constraints and gauge orbits of the expected dimension,

```math
\left.
N_{\mathrm{physical}}
=n-N_{\mathrm{first}}-\frac12N_{\mathrm{second}}.
\right.
\tag{1.111}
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
\tag{1.112}
```

The Euler–Lagrange equation is

```math
\left.
\partial_\mu\partial^\mu\phi+V'(\phi)=0.
\right.
\tag{1.113}
```

For a quadratic potential,

```math
\left.
V(\phi)=\frac12m^2\phi^2
\ \Longrightarrow\
(\partial_\mu\partial^\mu+m^2)\phi=0.
\right.
\tag{1.114}
```

```math
\left.
\pi=\dot\phi.
\right.
\tag{1.115}
```

The Hamiltonian is obtained from the density

```math
\left.
\mathcal H=\frac12\pi^2+\frac12|\boldsymbol\nabla\phi|^2+V(\phi),
\qquad
H=\int d^3x\,\mathcal H.
\right.
\tag{1.116}
```

**Complex Scalar Field**

Treat $`\phi`$ and $`\phi^*`$ as independent variables:

```math
\left.
\mathcal L=\partial_\mu\phi^*\partial^\mu\phi-m^2\phi^*\phi.
\right.
\tag{1.117}
```

The field equations are

```math
\left.
(\partial_\mu\partial^\mu+m^2)\phi=0,\qquad
(\partial_\mu\partial^\mu+m^2)\phi^*=0.
\right.
\tag{1.118}
```

The conjugate momenta are

```math
\left.
\pi_\phi=\dot\phi^*,\qquad \pi_{\phi^*}=\dot\phi.
\right.
\tag{1.119}
```

The Hamiltonian density is

```math
\left.
\mathcal H=\pi_\phi\pi_{\phi^*}
+|\boldsymbol\nabla\phi|^2+m^2|\phi|^2.
\right.
\tag{1.120}
```

**Conserved Quantities: Spacetime Symmetries**

Translations give the canonical energy–momentum tensor in (1.90):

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
\tag{1.121}
```

Conservation gives the four-momentum

```math
\left.
\partial_\mu T^\mu{}_\nu=0,\qquad
P_\nu=\int d^3x\,T^0{}_\nu,\qquad \frac{dP_\nu}{dt}=0.
\right.
\tag{1.122}
```

For either field, $`T^{\mu\nu}:=T^\mu{}_\rho\eta^{\rho\nu}`$ is symmetric. Lorentz symmetry gives the rotation and boost charges

```math
\left.
J^{\mu\nu}=\int d^3x\,
\bigl(x^\mu T^{0\nu}-x^\nu T^{0\mu}\bigr),
\qquad
\frac{dJ^{\mu\nu}}{dt}=0.
\right.
\tag{1.123}
```

Here $`P_0`$ is the energy, $`P^i`$ are the spatial momenta, $`J^{ij}`$ generate rotations, and $`J^{0i}`$ generate boosts. These conservation laws hold on shell, with convergent integrals and vanishing boundary fluxes.

**Conserved Quantities: Internal and Gauge Symmetries**

The real scalar field has no $`U(1)`$ phase symmetry of the complex-field type. The complex Lagrangian (1.117) has a global $`U(1)`$ symmetry; it is not invariant under an arbitrary local phase $`\lambda(x)`$ without a gauge field. For constant $`\lambda`$, the conserved current and charge are

```math
\left.
\phi'=e^{i\lambda}\phi.
\right.
\tag{1.124}
```

The corresponding current is

```math
\left.
j^\mu=i\bigl(\phi^*\partial^\mu\phi-\phi\,\partial^\mu\phi^*\bigr),
\qquad
\partial_\mu j^\mu=0.
\right.
\tag{1.125}
```

The conserved charge is

```math
\left.
Q=\int d^3x\,j^0.
\right.
\tag{1.126}
```


<br><br>

<a id="scalar-field-solutions"></a>
#### Solutions of the Klein–Gordon Equation

For the real field take $`V(\phi)=\tfrac12m^2\phi^2`$; the complex field in (1.117) is already free. Define $`\Box:=\partial_\mu\partial^\mu`$. A plane wave obeys

```math
\left.
(\Box+m^2)e^{\mp ip\cdot x}=(m^2-p^2)e^{\mp ip\cdot x}=0,
\qquad
p^2=m^2,\qquad
p^0=E_{\mathbf p}:=\sqrt{\mathbf p^2+m^2}>0.
\right.
\tag{1.127}
```

Using the Lorentz-invariant measure written explicitly below, a real wave packet has the expansion

```math
\left.
\phi(x)=\int\frac{d^3p}{(2\pi)^3\,2E_{\mathbf p}}
\left[a(\mathbf p)e^{-ip\cdot x}+a^*(\mathbf p)e^{+ip\cdot x}\right].
\right.
\tag{1.128}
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
\tag{1.129}
```

The coefficients are classical complex amplitudes. The real-field condition is $`b=a`$. These free-field expansions do not apply to a general nonlinear potential $`V(\phi)`$.

<br><br>

<a id="dirac-field"></a>
### 1.7 The Dirac Field $`\psi`$

<a id="lorentz-spinor-representation"></a>
#### Spinor Representation of the Lorentz Group

In the notation of [Section 1.3](QFT-en-part-01.md#lorentz-finite-representations), the left-handed Weyl spinor $`\psi_L`$ transforms as $`(\tfrac12,0)`$ and the right-handed Weyl spinor $`\psi_R`$ as $`(0,\tfrac12)`$. The four-component Dirac spinor carries their direct sum:

```math
\left.
D_{\mathrm{Dirac}}\simeq
\bigl(\tfrac12,0\bigr)\oplus\bigl(0,\tfrac12\bigr).
\right.
\tag{1.130}
```

By (1.52), a $`2\pi`$ rotation acts as $`-I_4`$ on the Dirac spinor. Its representation is single-valued on the double cover of $`SO(1,3)^+`$. On the four-vector representation $`(\tfrac12,\tfrac12)`$ the same rotation acts as $`+I_4`$.

**Weyl Basis**

The generators (1.46) span the two commuting algebras in (1.47). On $`\psi_{\mathrm W}=(\psi_L,\psi_R)^T`$, $`A^i`$ acts on the left-handed component and $`B^i`$ on the right-handed component:

```math
\left.
\begin{aligned}
A^i&=\frac12\Bigl(\frac12\epsilon_{ijk}J^{jk}+iJ^{0i}\Bigr),
&\rho_{\mathrm W}(A^i)&=\frac12\begin{pmatrix}\sigma^i&0\\0&0\end{pmatrix},\\[3pt]
B^i&=\frac12\Bigl(\frac12\epsilon_{ijk}J^{jk}-iJ^{0i}\Bigr),
&\rho_{\mathrm W}(B^i)&=\frac12\begin{pmatrix}0&0\\0&\sigma^i\end{pmatrix}.
\end{aligned}
\right.
\tag{1.131}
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
\tag{1.132}
```

Introduce the Dirac matrices $`\gamma^\mu`$ satisfying the Clifford relation $`\{\gamma^\mu,\gamma^\nu\}=2\eta^{\mu\nu}I_4`$, and define $`\gamma^5:=i\gamma^0\gamma^1\gamma^2\gamma^3`$. In terms of these matrices the generators and the finite spinor transformation are

```math
\left.
S^{\mu\nu}_{\mathrm W}=\frac i4[\gamma^\mu_{\mathrm W},\gamma^\nu_{\mathrm W}],
\qquad
D_{\mathrm W}(\Lambda)=\Lambda_{\frac12}
=\exp\Bigl(-\frac i2\omega_{\mu\nu}S^{\mu\nu}_{\mathrm W}\Bigr),
\right.
\tag{1.133}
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
\tag{1.134}
```

The noncompact Lorentz group $`SO(1,3)^+`$ has no nontrivial finite-dimensional unitary representations; in the Weyl representation, $`(S^{0i})^\dagger=-S^{0i}`$, so the finite boost matrices for nonzero rapidity are not unitary.

By (1.132), $`\Lambda_{\frac12}`$ is block diagonal: writing $`\psi=\begin{pmatrix}\psi_L\\\psi_R\end{pmatrix}`$, the left-handed and right-handed Weyl spinors $`\psi_L,\psi_R`$ transform independently. For an infinitesimal transformation, with $`\omega_{ij}=\epsilon_{ijk}\theta^k`$ and $`\omega_{0i}=b^i`$ as in (0.37),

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
\tag{1.135}
```

so that

```math
\left.
\begin{aligned}
\psi_L&\xrightarrow{\ \Lambda\ }\Bigl(I_2-i\boldsymbol\theta\cdot\frac{\boldsymbol\sigma}2-\mathbf b\cdot\frac{\boldsymbol\sigma}2\Bigr)\psi_L,\\
\psi_R&\xrightarrow{\ \Lambda\ }\Bigl(I_2-i\boldsymbol\theta\cdot\frac{\boldsymbol\sigma}2+\mathbf b\cdot\frac{\boldsymbol\sigma}2\Bigr)\psi_R.
\end{aligned}
\right.
\tag{1.136}
```

**Dirac Basis**

In what follows, we use the Weyl basis whenever the basis subscript is omitted.

Let $`\psi_{\mathrm D}=W_{\mathrm{DW}}\psi_{\mathrm W}`$ with $`W_{\mathrm{DW}}`$ unitary. For each Lorentz transformation, the same spinor transforms as $`\psi'_{\mathrm D}=W_{\mathrm{DW}}\psi'_{\mathrm W}=W_{\mathrm{DW}}D_{\mathrm W}(\Lambda)\psi_{\mathrm W}`$. Thus the equivalent representation in the Dirac basis is

```math
\left.
D_{\mathrm D}(\Lambda)=W_{\mathrm{DW}}D_{\mathrm W}(\Lambda)W_{\mathrm{DW}}^\dagger.
\right.
\tag{1.137}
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
\tag{1.138}
```

Differentiating (1.137) at the identity gives $`S^{\mu\nu}_{\mathrm D}=W_{\mathrm{DW}}S^{\mu\nu}_{\mathrm W}W_{\mathrm{DW}}^\dagger`$. Applying this to (1.132) gives

```math
\left.
\begin{aligned}
S^{ij}_{\mathrm D}
&=\frac12\epsilon^{ijk}\begin{pmatrix}\sigma^k&0\\0&\sigma^k\end{pmatrix},\\[3pt]
S^{0i}_{\mathrm D}
&=\frac i2\begin{pmatrix}0&\sigma^i\\\sigma^i&0\end{pmatrix}.
\end{aligned}
\right.
\tag{1.139}
```

The same change of basis gives $`\gamma^\mu_{\mathrm D}=W_{\mathrm{DW}}\gamma^\mu_{\mathrm W}W_{\mathrm{DW}}^\dagger`$ and hence $`S^{\mu\nu}_{\mathrm D}=\tfrac i4[\gamma^\mu_{\mathrm D},\gamma^\nu_{\mathrm D}]`$. From (1.134),

```math
\left.
\begin{gathered}
\gamma^0_{\mathrm D}=\begin{pmatrix}I_2&0\\0&-I_2\end{pmatrix},
\qquad
\gamma^i_{\mathrm D}=\begin{pmatrix}0&\sigma^i\\-\sigma^i&0\end{pmatrix},\\[3pt]
\gamma^5_{\mathrm D}=\begin{pmatrix}0&I_2\\I_2&0\end{pmatrix}.
\end{gathered}
\right.
\tag{1.140}
```

For the same infinitesimal rotation $`\boldsymbol\theta`$ and boost $`\mathbf b`$ as in (1.135), the transformation $`\psi'_{\mathrm D}=\Lambda_{\frac12,\mathrm D}\psi_{\mathrm D}`$ is given by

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
\tag{1.141}
```

<br><br>

<a id="dirac-lagrangian"></a>
#### Lagrangian

The Lagrangian of the Dirac Field has the following form:

```math
\left.
\mathcal L=\bar\psi\bigl(i\gamma^\mu\partial_\mu-m\bigr)\psi,
\right.
\tag{1.142}
```

where $`\psi:\mathbb R^4\to\mathbb C^4`$ is the Dirac field, $`\bar\psi:=\psi^\dagger\gamma^0`$ is its Dirac adjoint, the $`\gamma^\mu`$ are given by (0.12), and $`m`$ is the mass. 

```math
\left.
\bar\psi'(x')=\psi^\dagger(x)\Lambda_{\frac12}^\dagger\gamma^0
=\bar\psi(x)\Lambda_{\frac12}^{-1},\qquad x'=\Lambda x.
\right.
\tag{1.143}
```

Treating $`\psi`$ and $`\bar\psi`$ as independent, the Euler–Lagrange equations give the Dirac equation and its adjoint:

```math
\left.
\begin{aligned}
\bigl(i\gamma^\mu\partial_\mu-m\bigr)\psi&=0,\\
i(\partial_\mu\bar\psi)\gamma^\mu+m\bar\psi&=0.
\end{aligned}
\right.
\tag{1.144}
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
\tag{1.145}
```

Since neither momentum in (1.145) depends on a velocity, the primary constraints at each spatial point are $`\pi_\psi-i\bar\psi\gamma^0\approx 0`$ and $`\pi_{\bar\psi}\approx 0`$.

The canonical Hamiltonian is

```math
\left.
H_c=\int d^3x\,\bar\psi\bigl(-i\gamma^i\partial_i+m\bigr)\psi.
\right.
\tag{1.146}
```

With a column multiplier $`u_\psi(x)`$ and a row multiplier $`u_{\bar\psi}(x)`$, (1.103) gives the total Hamiltonian

```math
\left.
H_T=H_c+\int d^3x\,\left[
\bigl(\pi_\psi-i\bar\psi\gamma^0\bigr)u_\psi
+u_{\bar\psi}\,\pi_{\bar\psi}\right].
\right.
\tag{1.147}
```

Consistency requires $`\dot\chi\approx 0`$ for each primary constraint $`\chi`$ under the evolution generated by $`H_T`$. Using $`\dot\psi=u_\psi`$ and $`\dot{\bar\psi}=u_{\bar\psi}`$ from (1.147) and integrating by parts in space gives

```math
\left.
\begin{aligned}
\partial_t\bigl(\pi_\psi-i\bar\psi\gamma^0\bigr)
&=-i(\partial_i\bar\psi)\gamma^i-m\bar\psi-i u_{\bar\psi}\gamma^0\approx 0,\\
\partial_t\pi_{\bar\psi}
&=\bigl(i\gamma^i\partial_i-m\bigr)\psi+i\gamma^0u_\psi\approx 0.
\end{aligned}
\right.
\tag{1.148}
```

Since $`(\gamma^0)^2=I_4`$, the first condition uniquely determines $`u_{\bar\psi}`$ and the second uniquely determines $`u_\psi`$. With these multipliers, both consistency conditions hold at every point of the primary constraint surface. Hence no secondary constraints arise.

**Constraint Classification**

Write $`\chi_{1a}:=(\pi_\psi-i\bar\psi\gamma^0)_a`$ and $`\chi_{2a}:=(\pi_{\bar\psi})_a`$, where $`a=1,\ldots,4`$ labels a spinor component. At fixed time $`t`$, the matrix element in row $`(A,a)`$ and column $`(B,b)`$ is the ordinary Poisson bracket of the corresponding classical constraint components, with $`A,B=1,2`$.

```math
\left.
C_{(A,a),(B,b)}(\mathbf x,\mathbf y)
:=\{\chi_{Aa}(t,\mathbf x),\chi_{Bb}(t,\mathbf y)\}_{\mathrm{PB}}.
\right.
\tag{1.149}
```

The brackets within each group vanish. The mixed bracket is

```math
\left.
\{\chi_{1a}(\mathbf x),\chi_{2b}(\mathbf y)\}_{\mathrm{PB}}
=-i(\gamma^0)_{ba}\,\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.150}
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
\tag{1.151}
```

Since $`(\gamma^0)^2=I_4`$, both off-diagonal blocks are invertible. Thus $`C`$ has no null direction and all eight primary constraint components are second class by (1.108).

**Dirac Brackets**

In the Weyl representation $`(\gamma^0)^T=\gamma^0`$, so the matrix multiplying the delta function in (1.151) squares to $`I_8`$. The inverse kernel is therefore $`C^{-1}=C`$. The Dirac bracket (1.109) gives the following nonzero equal-time brackets among the canonical fields and momenta, up to antisymmetry.

```math
\left.
\begin{aligned}
\{\psi_a(t,\mathbf x),\bar\psi_b(t,\mathbf y)\}_{\mathrm D}
&=-i(\gamma^0)_{ab}\,\delta^{(3)}(\mathbf x-\mathbf y),\\[3pt]
\{\psi_a(t,\mathbf x),(\pi_\psi)_b(t,\mathbf y)\}_{\mathrm D}
&=\delta_{ab}\,\delta^{(3)}(\mathbf x-\mathbf y).
\end{aligned}
\right.
\tag{1.152}
```

Equivalently, since $`\pi_\psi=i\psi^\dagger`$ on the constraint surface, $`\{\psi_a(t,\mathbf x),(\psi^\dagger)_b(t,\mathbf y)\}_{\mathrm D}=-i\delta_{ab}\delta^{(3)}(\mathbf x-\mathbf y)`$.

**Physical Degrees of Freedom**

At each spatial point, the four complex components of $`\psi`$ give eight real configuration variables. With no first-class constraints and eight second-class constraints, (1.111) gives

```math
\left.
N_{\mathrm{physical}}=n-N_{\mathrm{first}}-\frac12N_{\mathrm{second}}=8-0-\frac{8}{2}=4.
\right.
\tag{1.153}
```

**Conserved Quantities: Spacetime Symmetries**

Translations give the canonical energy–momentum tensor

```math
\left.
T^\mu{}_\nu=i\bar\psi\gamma^\mu\partial_\nu\psi-\delta^\mu{}_\nu\mathcal L, \qquad \partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.154}
```

The conserved four-momentum is $`P_\nu=\int d^3x\,T^0{}_\nu`$, with $`dP_\nu/dt=0`$. Its spatial components are

```math
\left.
P_i=\int d^3x\,T^0{}_i=i\int d^3x\,\psi^\dagger\partial_i\psi,\qquad i=1,2,3.
\right.
\tag{1.155}
```

With the metric $`(+,-,-,-)`$, $`P_i=-P^i`$. The energy is

```math
\left.
P_0=\int d^3x\,\bigl(i\psi^\dagger\dot\psi-\mathcal L\bigr)
=\int d^3x\,\bar\psi\bigl(-i\gamma^j\partial_j+m\bigr)\psi=H_c.
\right.
\tag{1.156}
```

With $`T^{\mu\nu}:=T^\mu{}_\rho\eta^{\rho\nu}`$, the Lorentz charge decomposes as

```math
\left.
J^{\mu\nu}=L^{\mu\nu}+S^{\mu\nu}.
\right.
\tag{1.157}
```

The orbital part is $`L^{\mu\nu}:=\int d^3x\,(x^\mu T^{0\nu}-x^\nu T^{0\mu})`$. Substituting (1.154) and writing $`x^0=t`$ gives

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
\tag{1.158}
```

The spin angular momentum is $`S^{\mu\nu}:=\int d^3x\,\psi^\dagger\rho_{\mathrm W}(J^{\mu\nu})\psi`$. Here $`\rho_{\mathrm W}(J^{\mu\nu})=\tfrac{i}{4}[\gamma^\mu,\gamma^\nu]`$ acts on the spinor components. Using (1.132) gives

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
\tag{1.159}
```

For spatial indices $`i,j`$, the two terms are the orbital and spin angular momenta. The components $`J^{0i}`$ are the boost charges. On shell, $`dJ^{\mu\nu}/dt=0`$ for convergent integrals with vanishing boundary fluxes.

**Conserved Quantities: Internal and Gauge Symmetries**

The free Dirac Lagrangian has a global $`U(1)`$ symmetry. For constant $`\alpha`$,

```math
\left.
\psi'=e^{i\alpha}\psi,\qquad
\bar\psi'=e^{-i\alpha}\bar\psi.
\right.
\tag{1.160}
```

The associated current is

```math
\left.
j^\mu=\bar\psi\gamma^\mu\psi,\qquad \partial_\mu j^\mu=0.
\right.
\tag{1.161}
```

The conserved charge is

```math
\left.
Q=\int d^3x\,j^0=\int d^3x\,\psi^\dagger\psi,
\qquad \frac{dQ}{dt}=0.
\right.
\tag{1.162}
```

For a local phase $`\lambda(x)`$, $`\mathcal L'=\mathcal L-j^\mu\partial_\mu\lambda`$; local gauge invariance requires coupling to a gauge field.

<br><br>

<a id="weyl-spinor-solutions"></a>
#### Solutions of the Dirac Equation in the Weyl Representation

In terms of $`\psi_L,\psi_R`$, the Dirac equation (1.144) reads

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
\tag{1.163}
```

For $`m=0`$ it reduces to the Weyl equations

```math
\left.
\begin{cases}
i\bigl(\partial_t-\boldsymbol\sigma\cdot\nabla\bigr)\psi_L=0,\\
i\bigl(\partial_t+\boldsymbol\sigma\cdot\nabla\bigr)\psi_R=0.
\end{cases}
\right.
\tag{1.164}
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
\tag{1.165}
```

where $`w_L,w_R\in\mathbb C^2`$ are constant and $`p\cdot x=p^0t-\mathbf p\cdot\mathbf x`$.

**Four-Momentum Eigenvalues**

Apply $`i\gamma^\mu\partial_\mu+m`$ to the Dirac equation (1.144). With $`\Box:=\eta^{\mu\nu}\partial_\mu\partial_\nu=\partial_t^2-\nabla^2`$,

```math
\left.
\begin{aligned}
0&=\bigl(i\gamma^\mu\partial_\mu+m\bigr)\bigl(i\gamma^\nu\partial_\nu-m\bigr)\psi\\
 &=-\bigl(\tfrac12\{\gamma^\mu,\gamma^\nu\}\partial_\mu\partial_\nu+m^2\bigr)\psi
 =-\bigl(\Box+m^2\bigr)\psi.
\end{aligned}
\right.
\tag{1.166}
```

Substituting the plane wave (1.165) gives

```math
\left.
p^2=(p^0)^2-\mathbf p^2=m^2
\quad\Longrightarrow\quad
p^0=\pm E_{\mathbf p},\qquad
E_{\mathbf p}:=\sqrt{\mathbf p^2+m^2},
\right.
\tag{1.167}
```

while the Dirac equation (1.144) fixes the spinor on each branch,

```math
\left.
\bigl(\not p-m\bigr)w(p)=0,
\qquad
\not p:=p^\mu\gamma_\mu=p^0\gamma^0-\boldsymbol\gamma\cdot\mathbf p.
\right.
\tag{1.168}
```

**Positive-Energy Solutions $`\lvert E_{\mathbf p},\mathbf p\rangle`$**

For $`p=(E_{\mathbf p},\mathbf p)`$, the plane wave is $`\psi_+(x)=u^s(p)e^{-iE_{\mathbf p}t+i\mathbf p\cdot\mathbf x}`$.

*Rest frame.* Take $`m>0`$. At $`p=(m,\mathbf 0)`$ the phase is $`e^{-imt}`$. In the Weyl representation (0.12), (1.168) gives

```math
\left.
\begin{aligned}
\bigl(m\gamma^0-m\bigr)\begin{pmatrix}u_L(\mathbf 0)\\u_R(\mathbf 0)\end{pmatrix}
&=\begin{pmatrix}-mI_2&mI_2\\mI_2&-mI_2\end{pmatrix}
\begin{pmatrix}u_L(\mathbf 0)\\u_R(\mathbf 0)\end{pmatrix}=0\\[6pt]
\Longrightarrow\quad u_L(\mathbf 0)&=u_R(\mathbf 0).
\end{aligned}
\right.
\tag{1.169}
```

There are two independent solutions,

```math
\left.
u^s(\mathbf 0)=\sqrt m\begin{pmatrix}\xi^s\\\xi^s\end{pmatrix},\qquad s=1,2,
\right.
\tag{1.170}
```

where $`\{\xi^s\}`$ is a basis of $`\mathbb C^2`$ with $`\xi^{r\dagger}\xi^s=\delta^{rs}`$.

*Boost along $`z`$.* Take $`\omega_{03}=\eta`$ in (1.133), so that $`\mathbf p=(0,0,p^3)`$ and $`\tanh\eta=v=p^3/E_{\mathbf p}`$. Then

```math
\left.
\begin{aligned}
\Lambda_{\frac12}=e^{-i\eta S^{03}}
&=\exp\Bigl[-i\eta\Bigl(-\frac i2\Bigr)\begin{pmatrix}\sigma^3&0\\0&-\sigma^3\end{pmatrix}\Bigr]
=\begin{pmatrix}e^{-\frac12\eta\sigma^3}&0\\0&e^{\frac12\eta\sigma^3}\end{pmatrix}\\
&=\mathop{\rm diag}\nolimits \bigl(e^{-\eta/2},\,e^{\eta/2},\,e^{\eta/2},\,e^{-\eta/2}\bigr),
\end{aligned}
\right.
\tag{1.171}
```

```math
\left.
\tanh\eta=v
\ \Longrightarrow\
e^{\pm\eta}=\sqrt{\frac{1\pm v}{1\mp v}}=\frac{E_{\mathbf p}\pm p^3}{m},
\qquad
e^{\pm\eta/2}=\sqrt{\frac{E_{\mathbf p}\pm p^3}{m}}.
\right.
\tag{1.172}
```

Hence

```math
\left.
u^s(p)=\Lambda_{\frac12}u^s(\mathbf 0)
=\mathop{\rm diag}\nolimits \Bigl(\sqrt{E_{\mathbf p}-p^3},\,\sqrt{E_{\mathbf p}+p^3},\,\sqrt{E_{\mathbf p}+p^3},\,\sqrt{E_{\mathbf p}-p^3}\Bigr)
\begin{pmatrix}\xi^s\\\xi^s\end{pmatrix}.
\right.
\tag{1.173}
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
\tag{1.174}
```

*Arbitrary momentum.* For a boost along $`z`$, the two diagonal blocks of $`\sqrt m\,\Lambda_{\frac12}`$ are $`\sqrt{E_{\mathbf p}I_2\mp p^3\sigma^3}`$. Rotating the boost direction gives

```math
\left.
\sqrt m\,\Lambda_{\frac12}=\begin{pmatrix}\sqrt{p\cdot\sigma}&0\\0&\sqrt{p\cdot\bar\sigma}\end{pmatrix}.
\right.
\tag{1.175}
```

Here

```math
\left.
p\cdot\sigma:=p_\mu\sigma^\mu=p^0I_2-\mathbf p\cdot\boldsymbol\sigma,
\quad
p\cdot\bar\sigma:=p_\mu\bar\sigma^\mu=p^0I_2+\mathbf p\cdot\boldsymbol\sigma,
\right.
\tag{1.176}
```

with positive square roots. The positive-energy solutions are

```math
\left.
\psi_+(x)=u^s(p)\,e^{-ip\cdot x},\qquad
u^s(p)=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix},\qquad
p^\mu=(E_{\mathbf p},p^1,p^2,p^3).
\right.
\tag{1.177}
```

For $`p^0=E_{\mathbf p}`$, (1.168) reads

```math
\left.
\bigl(\gamma^0E_{\mathbf p}-\boldsymbol\gamma\cdot\mathbf p-m\bigr)u^s(p)=0.
\right.
\tag{1.178}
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
\tag{1.179}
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
\tag{1.180}
```

**Negative-Energy Solutions $`\lvert -E_{\mathbf p},\mathbf p\rangle`$**

For $`p=(-E_{\mathbf p},\mathbf p)`$, the plane wave is $`\psi_-(x)=\widetilde u^s(p)e^{iE_{\mathbf p}t+i\mathbf p\cdot\mathbf x}`$. Equation (1.168) gives

```math
\left.
\bigl(-\gamma^0E_{\mathbf p}-\boldsymbol\gamma\cdot\mathbf p-m\bigr)\widetilde u^s(p)=0
\quad\Longleftrightarrow\quad
\bigl(\gamma^0E_{\mathbf p}-\boldsymbol\gamma\cdot(-\mathbf p)+m\bigr)\widetilde u^s(p)=0,
\right.
\tag{1.181}
```

which is (1.178) with $`\mathbf p\to-\mathbf p`$ and $`m\to-m`$. Hence

```math
\left.
\widetilde u^s(p)=\begin{pmatrix}\sqrt{E_{\mathbf p}I_2+\mathbf p\cdot\boldsymbol\sigma}\,\xi^s\\-\sqrt{E_{\mathbf p}I_2-\mathbf p\cdot\boldsymbol\sigma}\,\xi^s\end{pmatrix}
=\begin{pmatrix}\sqrt{-p\cdot\sigma}\,\xi^s\\-\sqrt{-p\cdot\bar\sigma}\,\xi^s\end{pmatrix},
\qquad p^0=-E_{\mathbf p}.
\right.
\tag{1.182}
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
\tag{1.183}
```

**Negative-Energy Solutions $`\lvert -E_{\mathbf k},-\mathbf k\rangle`$**

We seek a four-momentum $`k`$ for which the negative-energy wave (1.183) has phase $`e^{+ik\cdot x}`$. Since $`E_{-\mathbf p}=E_{\mathbf p}`$, we can write

```math
\left.
\begin{aligned}
\psi_-(x)
&=\widetilde u^s(p)\,e^{\,iE_{\mathbf p}t-i(-\mathbf p)\cdot\mathbf x}\\
&=\widetilde u^s(p)\,e^{\,iE_{-\mathbf p}t-i(-\mathbf p)\cdot\mathbf x}.
\end{aligned}
\right.
\tag{1.184}
```

Comparing the exponent with $`ik^0t-i\mathbf k\cdot\mathbf x`$ gives $`\mathbf k=-\mathbf p`$ and $`k^0=E_{-\mathbf p}`$. Since $`p^0=-E_{\mathbf p}`$, the two four-momenta satisfy

```math
\left.
k=(E_{\mathbf k},\mathbf k)=(E_{-\mathbf p},-\mathbf p)=-p.
\right.
\tag{1.185}
```

The spinor in (1.183) is therefore evaluated at $`p=-k`$. Denoting this same spinor by $`v^s(k)`$, we obtain

```math
\left.
\psi_-(x)=\widetilde u^s(-k)\,e^{ik\cdot x}=v^s(k)\,e^{ik\cdot x}.
\right.
\tag{1.186}
```

With the same spin basis $`\xi^s`$, (1.182) gives

```math
\left.
v^s(k):=\widetilde u^s(-k)
=\begin{pmatrix}\sqrt{k\cdot\sigma}\,\xi^s\\-\sqrt{k\cdot\bar\sigma}\,\xi^s\end{pmatrix}.
\right.
\tag{1.187}
```

At $`p=-k`$, the Dirac equation (1.168) becomes $`(\not k+m)v^s(k)=0`$. Acting with $`i\partial_\mu`$ on (1.186) gives the eigenvalue $`-k_\mu=p_\mu`$, so the energy of this mode is still $`-E_{\mathbf k}`$.

</div>

**Properties of the Solutions**

For $`p=(E_{\mathbf p},\mathbf p)`$, the Weyl spinors are $`u^s(p)=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix}`$ and $`v^s(p)=\begin{pmatrix}\sqrt{p\cdot\sigma}\,\xi^s\\-\sqrt{p\cdot\bar\sigma}\,\xi^s\end{pmatrix}`$.

**(1) Orthonormality**

From (1.177), $`u^\dagger u=2E_{\mathbf p}\,\xi^\dagger\xi`$ and $`\bar uu=2m\,\xi^\dagger\xi`$. With $`\xi^{r\dagger}\xi^s=\delta^{rs}`$,

```math
\left.
\begin{aligned}
u^{r\dagger}(p)\,u^s(p)&=2E_{\mathbf p}\,\delta^{rs}, &\qquad \bar u^r(p)\,u^s(p)&=2m\,\delta^{rs},\\
v^{r\dagger}(p)\,v^s(p)&=2E_{\mathbf p}\,\delta^{rs}, &\qquad \bar v^r(p)\,v^s(p)&=-2m\,\delta^{rs}.
\end{aligned}
\right.
\tag{1.188}
```

The particle and antiparticle spinors also satisfy

```math
\left.
u^{r\dagger}(p)\,v^s(p')=v^{r\dagger}(p')\,u^s(p)=0, \qquad p':=(p^0,-\mathbf p).
\right.
\tag{1.189}
```

**(2) Completeness (Spin Sums)**

With $`\sum_s\xi^s\xi^{s\dagger}=I_2`$,

```math
\left.
\sum_s u^s(p)\,\bar u^s(p)=\not p+m,\qquad
\sum_s v^s(p)\,\bar v^s(p)=\not p-m.
\right.
\tag{1.190}
```

<br><br>

<a id="choice-of-index-s"></a>
#### Choice of Index $`s`$

The plane waves $`u^s(p)e^{-ip\cdot x}`$ and $`v^s(p)e^{+ip\cdot x}`$ are eigenfunctions of $`i\partial^\mu`$ with eigenvalues $`p^\mu`$ and $`-p^\mu`$, respectively, where $`p^0=E_{\mathbf p}`$. Each eigenvalue is twofold degenerate because the two independent choices of $`\xi^s`$ give modes with the same four-momentum. To distinguish them, we complete the set of commuting observables by choosing a spin component.

<a id="choice-of-index-s-spin-z"></a>
<div style="margin-left: 2em;">

$`\circ`$ Spin Projection Along the $`z`$-Axis

For a free Dirac mode of three-momentum $`\mathbf p`$, (1.144) gives $`H_{\mathbf p}=\boldsymbol\alpha\cdot\mathbf p+m\gamma^0`$, where $`\alpha^j:=\gamma^0\gamma^j`$. Equations (1.132) and (1.134) give the matrices in the Weyl representation. Their commutators follow from (0.8).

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
\tag{1.191}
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
\tag{1.192}
```

Let $`\lambda_s`$ denote the spin projection for the basis spinor $`\xi^s`$. Equation (1.192) gives $`\lambda_1=+\tfrac12`$ and $`\lambda_2=-\tfrac12`$. The rest spinors (1.170) and (1.187) form a simultaneous eigenbasis of $`H_{\mathbf 0}`$ and $`S^3`$.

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
\tag{1.193}
```

Each pair of eigenvalues $`(\pm m,\lambda_s)`$ selects one spin state at $`\mathbf p=\mathbf 0`$. Boosting these states gives the basis at momentum $`p`$ with the same rest-frame spin label $`s`$.

</div>

<a id="choice-of-index-s-helicity"></a>
<div style="margin-left: 2em;">

$`\circ`$ Helicity

For a plane wave of three-momentum $`\mathbf p\neq\mathbf 0`$, helicity is the spin projection along $`\mathbf p`$. Write $`h_{\mathbf p}`$ for its matrix on that momentum eigenspace. In the Weyl representation (1.191),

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
\tag{1.194}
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
\tag{1.195}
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
\tag{1.196}
```

For momentum along $`+z`$, $`\theta=0`$ and these spinors reduce to (1.192). At $`\mathbf p=\mathbf 0`$ the projection axis is undefined.

Use the same $`\xi^s`$ from (1.196) in $`u^s(p)`$ and $`v^s(p)`$, with $`p=(E_{\mathbf p},\mathbf p)`$. Since $`\mathbf p\cdot\boldsymbol\sigma`$ acts on $`\xi^s`$ as $`2\lambda_s|\mathbf p|`$, (1.177) and (1.187) give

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
\tag{1.197}
```

The phase $`e^{-ip\cdot x}`$ has momentum $`\mathbf p`$, while $`e^{+ip\cdot x}`$ has momentum $`-\mathbf p`$. Both spinors in (1.197) have spin projection $`\lambda_s`$ along $`\mathbf p`$. For the second wave, helicity is measured along $`-\mathbf p`$, so $`h_{-\mathbf p}=-h_{\mathbf p}`$. The joint eigenvalue equations are

```math
\left.
\begin{aligned}
H_{\mathbf p}u^s(p)&=+E_{\mathbf p}\,u^s(p), &
h_{\mathbf p}u^s(p)&=+\lambda_s u^s(p),\\
H_{-\mathbf p}v^s(p)&=-E_{\mathbf p}\,v^s(p), &
h_{-\mathbf p}v^s(p)&=-\lambda_s v^s(p).
\end{aligned}
\right.
\tag{1.198}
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
\tag{1.199}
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
\tag{1.200}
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
\tag{1.201}
```

**Chirality**

```math
\left.
\gamma^5\begin{pmatrix}\psi_L\\0\end{pmatrix}=-\begin{pmatrix}\psi_L\\0\end{pmatrix},
\qquad
\gamma^5\begin{pmatrix}0\\\psi_R\end{pmatrix}=\begin{pmatrix}0\\\psi_R\end{pmatrix}.
\right.
\tag{1.202}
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
\tag{1.203}
```

**Vector and Axial Currents**

```math
\left.
j^\mu:=\bar\psi\gamma^\mu\psi,\qquad
j^{\mu5}:=\bar\psi\gamma^\mu\gamma^5\psi.
\right.
\tag{1.204}
```

The Euler–Lagrange equation of (1.142) for $`\psi`$ is $`-i\partial_\mu\bar\psi\gamma^\mu-m\bar\psi=0`$. Together with (1.144),

```math
\left.
\partial_\mu j^\mu=(\partial_\mu\bar\psi)\gamma^\mu\psi+\bar\psi\gamma^\mu\partial_\mu\psi
=im\bar\psi\psi-im\bar\psi\psi=0
\quad\Longrightarrow\quad
\int d^3x\,\bar\psi\gamma^0\psi=\text{const}.
\right.
\tag{1.205}
```

**Helicity**

```math
\left.
h:=\frac{\mathbf p}{|\mathbf p|}\cdot\mathbf S,\qquad
\mathbf S:=\frac12\begin{pmatrix}\boldsymbol\sigma&0\\0&\boldsymbol\sigma\end{pmatrix}.
\right.
\tag{1.206}
```

For $`\mathbf p=(0,0,p^3)`$ with $`p^3>0`$, the spinors (1.174) satisfy $`h\,u^1=\frac12u^1`$ and $`h\,u^2=-\frac12u^2`$.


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
\tag{1.207}
```

The Proca Lagrangian is

```math
\left.
\mathcal L=-\frac14F_{\mu\nu}F^{\mu\nu}
+\frac12m^2A_\mu A^\mu.
\right.
\tag{1.208}
```

```math
\left.
\partial_\mu F^{\mu\nu}+m^2A^\nu=0,
\qquad
\partial_\mu A^\mu=0,
\qquad
(\partial_\mu\partial^\mu+m^2)A^\nu=0.
\right.
\tag{1.209}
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
\tag{1.210}
```

The equal-time canonical bracket is

```math
\left.
\{A_\mu(\mathbf x),\Pi^\nu(\mathbf y)\}_{\mathrm{PB}}
=\delta_\mu{}^\nu\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.211}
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
\tag{1.212}
```

**Second-Class Constraints**

```math
\left.
\chi_1:=\Pi^0\approx0, \qquad
\chi_2:=\partial_i\Pi^i+m^2A_0\approx0.
\right.
\tag{1.213}
```

Their equal-time bracket is

```math
\left.
\{\chi_1(\mathbf x),\chi_2(\mathbf y)\}_{\mathrm{PB}}
=-m^2\delta^{(3)}(\mathbf x-\mathbf y).
\right.
\tag{1.214}
```

The number of physical degrees of freedom per point is

```math
\left.
N_{\mathrm{physical}}=4-\frac22=3.
\right.
\tag{1.215}
```

Preserving $`\chi_2`$ fixes $`u=\sum_i\partial_iA_i`$; there are no further constraints.

Here $`\chi_1`$ is primary and $`\chi_2`$ is secondary; both are second class.

**Reduced Hamiltonian**

Eliminating $`\Pi^0`$ and $`A_0`$ gives

```math
\left.
A_0=-\frac{\partial_i\Pi^i}{m^2}.
\right.
\tag{1.216}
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
\tag{1.217}
```

**Conserved Quantities: Spacetime Symmetries**

For the canonical variables $`A_\mu`$, translations give

```math
\left.
T^\mu{}_\nu=-F^{\mu\rho}\partial_\nu A_\rho-\delta^\mu{}_\nu\mathcal L, \qquad \partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.218}
```

```math
\left.
P_\nu=\int d^3x\,T^0{}_\nu, \qquad \frac{dP_\nu}{dt}=0.
\right.
\tag{1.219}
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
\tag{1.220}
```

These are conserved on shell, with convergent integrals and vanishing boundary fluxes.

**Conserved Quantities: Internal and Gauge Symmetries**

For $`m>0`$, the mass term breaks the Maxwell gauge symmetry $`A_\mu\mapsto A_\mu+\partial_\mu\lambda(x)`$. The real Proca field has no complex $`U(1)`$ phase symmetry, so this model has no corresponding phase charge. Its constraint $`\partial_i\Pi^i+m^2A_0=0`$ is second class, as in (1.213)–(1.214).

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
\tag{1.221}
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
\tag{1.222}
```

Their polarization sum is

```math
\left.
\sum_{r=1}^3\epsilon_r^\mu(p)\epsilon_r^{\nu*}(p)
=-\eta^{\mu\nu}+\frac{p^\mu p^\nu}{m^2}.
\right.
\tag{1.223}
```


At rest, one may take $`\epsilon_r^\mu=(0,\mathbf e_r)`$ for an orthonormal spatial basis $`\mathbf e_r`$. For $`\mathbf p\ne0`$, choose $`\mathbf e_1,\mathbf e_2`$ perpendicular to $`\mathbf p`$, with $`\mathbf e_a\cdot\mathbf e_b=\delta_{ab}`$. With $`E_{\mathbf p}=\sqrt{\mathbf p^2+m^2}`$, a basis with two transverse and one longitudinal polarization is

```math
\left.
\epsilon_a^\mu(p)=(0,\mathbf e_a)\quad(a=1,2),
\qquad
\epsilon_3^\mu(p)=\left(\frac{|\mathbf p|}{m},
\frac{E_{\mathbf p}}{m}\frac{\mathbf p}{|\mathbf p|}\right).
\right.
\tag{1.224}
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
\tag{1.225}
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
\tag{1.226}
```

The field equation is

```math
\left.
\partial_\mu F^{\mu\nu}=0.
\right.
\tag{1.227}
```

The local gauge transformation is

```math
\left.
A_\mu'=A_\mu+\partial_\mu\lambda(x).
\right.
\tag{1.228}
```

**Hamiltonian and First-Class Constraints**

```math
\left.
\Pi^\mu=F^{\mu0}.
\right.
\tag{1.229}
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
\tag{1.230}
```

The primary and secondary constraints are

```math
\left.
\chi_1:=\Pi^0\approx0, \qquad
\chi_2:=\partial_i\Pi^i\approx0.
\right.
\tag{1.231}
```

Both constraints are first class:

```math
\left.
\{\chi_a(\mathbf x),\chi_b(\mathbf y)\}_{\mathrm{PB}}=0,
\qquad
a,b=1,2.
\right.
\tag{1.232}
```

The number of physical degrees of freedom per point is

```math
\left.
N_{\mathrm{physical}}=4-2=2.
\right.
\tag{1.233}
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
\tag{1.234}
```

The Hamiltonian for the transverse field is

```math
\left.
H_{\mathrm{physical}}
=\int d^3x\left[
\frac12\sum_i(\Pi^i)^2+\frac14\sum_{i,j}(F_{ij})^2
\right]\ge0.
\right.
\tag{1.235}
```

The remaining canonical variables are transverse.

**Conserved Quantities: Spacetime Symmetries**

The canonical energy–momentum tensor and four-momentum are

```math
\left.
T^\mu{}_\nu=-F^{\mu\rho}\partial_\nu A_\rho-\delta^\mu{}_\nu\mathcal L, \qquad \partial_\mu T^\mu{}_\nu=0.
\right.
\tag{1.236}
```

```math
\left.
P_\nu=\int d^3x\,T^0{}_\nu, \qquad \frac{dP_\nu}{dt}=0.
\right.
\tag{1.237}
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
\tag{1.238}
```

These charges are conserved on shell when the integrals converge and boundary fluxes vanish. The canonical densities depend on the gauge; the integrated charges are invariant under gauge transformations whose boundary terms vanish.

**Conserved Quantities: Internal and Gauge Symmetries**

The local transformation in (1.228) gives a Noether identity and the Gauss constraint. For smooth source-free fields on all of $`\mathbb R^3`$,

```math
\left.
\partial_\nu\partial_\mu F^{\mu\nu}\equiv0.
\right.
\tag{1.239}
```

The Gauss constraint reads

```math
\left.
\partial_i\Pi^i=0.
\right.
\tag{1.240}
```

The electric flux through a sphere at infinity is

```math
\left.
Q_{\mathrm{el}}:=\lim_{R\to\infty}\oint_{|\mathbf x|=R}\Pi^i\,dS_i=0.
\right.
\tag{1.241}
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
\tag{1.242}
```

The residual gauge freedom is

```math
\left.
A_\mu\mapsto A_\mu+\partial_\mu\lambda,
\qquad
\partial_\mu\partial^\mu\lambda=0
\quad\text{(residual gauge freedom).}
\right.
\tag{1.243}
```


**Plane Waves and Physical Polarizations**

For a plane wave $`A^\mu(x)=\epsilon^\mu(p)e^{-ip\cdot x}`$ in Lorenz gauge,

```math
\left.
p^2=0,
\qquad
p^0=|\mathbf p|>0.
\right.
\tag{1.244}
```

The polarization obeys

```math
\left.
p_\mu\epsilon^\mu=0.
\right.
\tag{1.245}
```

Residual gauge transformations identify

```math
\left.
\epsilon^\mu\sim\epsilon^\mu+\lambda p^\mu.
\right.
\tag{1.246}
```

In the last expression, $`\lambda`$ is an arbitrary complex coefficient of a residual plane-wave gauge transformation. The constraint and this equivalence leave two physical polarizations. A Coulomb-gauge basis satisfies

```math
\left.
\epsilon_r^0(p)=0,\qquad
\mathbf p\cdot\boldsymbol\epsilon_r(p)=0,\qquad
\boldsymbol\epsilon_r^*(p)\cdot\boldsymbol\epsilon_s(p)=\delta_{rs},
\qquad r,s=1,2.
\right.
\tag{1.247}
```

Their spatial polarization sum is

```math
\left.
\sum_{r=1}^2\epsilon_r^i(p)\epsilon_r^{j*}(p)
=\delta^{ij}-\frac{p^ip^j}{|\mathbf p|^2}.
\right.
\tag{1.248}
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
\tag{1.249}
```

The $`a_r(\mathbf p)`$ are classical complex amplitudes. Other gauge representatives follow by adding $`\partial^\mu\lambda(x)`$.

<br><br>

<a id="qft-ch2"></a>
## 2. Operator Quantization


The first viewpoint in [Section 1.4](QFT-en-part-01.md#classical-dynamics) naturally leads to Operator quantization: spatial position labels the degrees of freedom, while time remains the evolution parameter. 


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
\frac{d \hat O}{dt} - \frac{\partial \hat O}{\partial t} = 0
\right.
\tag{2.1}
```

Hence

```math
\left.
\frac{d\hat q_i}{dt}=\frac{\partial\hat q_i}{\partial t}=0,
\qquad
\frac{d\hat p_i}{dt}=\frac{\partial\hat p_i}{\partial t}=0.
\right.
\tag{2.2}
```

The time dependence of the states comes from the dynamics; as one of the axioms of quantum mechanics, it is given by the celebrated Schrödinger equation

```math
\left.
i\frac{\partial}{\partial t}|\psi_S(t)\rangle=\hat H_S|\psi_S(t)\rangle.
\right.
\tag{2.3}
```

Note that the form of $`\hat H_S`$ in the equation may change with time; accordingly, the solution of the Schrödinger equation takes three forms.

(1) $`\frac{\partial \hat H_S}{\partial t} = 0`$ 



```math
\left.
|\psi_S(t)\rangle=e^{-i\hat H_S(t-t_0)}\,|\psi_S(t_0)\rangle .
\right.
\tag{2.4}
```

where the exponential of an operator is defined by the power series:

```math
\left.
e^{\hat O}:=\sum_{n=0}^{\infty}\frac{1}{n!}\,\hat O^n.
\right.
\tag{2.5}
```

(2) $`\frac{\partial\hat H_S}{\partial t}\neq0`$, but $`[\hat H_S(t),\hat H_S(t')]=0`$ for all $`t,t'`$

```math
\left.
|\psi_S(t)\rangle=\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)\,|\psi_S(t_0)\rangle ,
\right.
\tag{2.6}
```

where

```math
\left.
\langle \psi_1 | \int_{t_0}^{t}d\tau\,\hat H_S(\tau) |  \psi_2  \rangle  := \int_{t_0}^{t}d\tau\,\langle\psi_1 |\hat H_S(\tau)|\psi_2\rangle
\right.
\tag{2.7}
```

One can show that

```math
\left.
\langle \psi_1 | [\int_{t_0}^{t}d\tau\,\hat H_S(\tau)]^n |  \psi_2  \rangle  = \int_{t_0}^{t}...\int_{t_0}^{t}d\tau_1 ... d\tau_n\,\langle\psi_1 |\hat H_S(\tau_1)...\hat H_S(\tau_n)|\psi_2\rangle
\right.
\tag{2.8}
```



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
&=-i\hat H_S(t)\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr).
\end{aligned}
\right.
\tag{2.10}
```

With these formulas one verifies that the solution indeed has the form given above.



(3) $`[\hat H_S(t),\hat H_S(t')]\neq0`$ for some $`t,t'`$

```math
\left.
|\psi_S(t)\rangle=\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)\,|\psi_S(t_0)\rangle ,
\right.
\tag{2.11}
```

where the time-ordered exponential is defined by the series (the Dyson series):

```math
\left.
\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)
:=\sum_{n=0}^{\infty}\frac{(-i)^n}{n!}\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_n\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)],
\right.
\tag{2.12}
```

The time-ordered product $`\mathcal T`$ orders the operators with time decreasing from left to right:

```math
\left.
\mathcal T[\hat H_S(\tau_1)\hat H_S(\tau_2)]
:=\theta(\tau_1-\tau_2)\,\hat H_S(\tau_1)\hat H_S(\tau_2)+\theta(\tau_2-\tau_1)\,\hat H_S(\tau_2)\hat H_S(\tau_1),
\right.
\tag{2.13}
```

The case of $`n`$ operators is analogous.

One can show that

```math
\left.
\frac{\partial}{\partial t}\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_n\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)]
=n\,\hat H_S(t)\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_{n-1}\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_{n-1})],
\right.
\tag{2.14}
```

Hence

```math
\left.
\begin{aligned}
\frac{\partial}{\partial t}\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr)
&=\sum_{n=1}^{\infty}\frac{(-i)^n}{n!}\,n\,\hat H_S(t)\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_{n-1}\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_{n-1})]\\
&=-i\hat H_S(t)\,\mathcal T\exp\Bigl(-i\int_{t_0}^{t}d\tau\,\hat H_S(\tau)\Bigr).
\end{aligned}
\right.
\tag{2.15}
```

If $`[\hat H_S(t),\hat H_S(t')]=0`$ for all $`t,t'`$, then $`\mathcal T`$ can be dropped and the above reduces to case (2); if they do not commute, the second equality of the power identity in case (2) fails and $`\mathcal T`$ must be kept.

This series can be obtained by integrating the Schrödinger equation and iterating:

```math
\left.
\begin{aligned}
|\psi_S(t)\rangle
&=|\psi_S(t_0)\rangle-i\int_{t_0}^{t}d\tau_1\,\hat H_S(\tau_1)\,|\psi_S(\tau_1)\rangle\\
&=\Bigl[1+(-i)\int_{t_0}^{t}d\tau_1\,\hat H_S(\tau_1)
+(-i)^2\int_{t_0}^{t}d\tau_1\int_{t_0}^{\tau_1}d\tau_2\,\hat H_S(\tau_1)\hat H_S(\tau_2)+\cdots\Bigr]|\psi_S(t_0)\rangle ,
\end{aligned}
\right.
\tag{2.16}
```

where the $`n`$-th term is integrated over $`t\ge\tau_1\ge\cdots\ge\tau_n\ge t_0`$, with operators at later times to the left.

$`\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)]`$ is symmetric under permutations of $`\tau_1,\ldots,\tau_n`$; the cube $`[t_0,t]^n`$ splits into $`n!`$ regions according to the ordering of the $`\tau_i`$, each contributing equally, and on $`\tau_1>\cdots>\tau_n`$ the time-ordered product is the ordered product.

Hence

```math
\left.
\int_{t_0}^{t}d\tau_1\int_{t_0}^{\tau_1}d\tau_2\cdots\int_{t_0}^{\tau_{n-1}}d\tau_n\,
\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)
=\frac1{n!}\int_{t_0}^{t}d\tau_1\cdots\int_{t_0}^{t}d\tau_n\,
\mathcal T[\hat H_S(\tau_1)\cdots\hat H_S(\tau_n)],
\right.
\tag{2.17}
```

Substituting this gives the defining series of the time-ordered exponential.

**Evolution Operator**

In each case the solution is linear in $`|\psi_S(t_0)\rangle`$:

```math
\left.
|\psi_S(t)\rangle=\hat U_S(t,t_0)\,|\psi_S(t_0)\rangle,
\right.
\tag{2.18}
```

where
```math
\left.
i\frac{\partial}{\partial t}\hat U_S(t,t_0)=\hat H_S(t)\,\hat U_S(t,t_0),
\qquad
\hat U_S(t_0,t_0)=1.
\right.
\tag{2.19}
```

The evolution operator $`\hat U_S(t,t_0)`$ is the operator exponential acting on $`|\psi_S(t_0)\rangle`$ in the three cases above.

It is easy to show that
```math
\left.
\hat U_S(t_2,t_0) = \hat U_S(t_2,t_1) \hat U_S(t_1,t_0)
\right.
\tag{2.20}
```

```math
\left.
\hat U_S(t,t_0)^\dagger  \hat U_S(t,t_0) = \hat 1
\right.
\tag{2.21}
```


```math
\left.
\hat U_S(t,t_0)^\dagger = \hat U_S(t_0,t)
\right.
\tag{2.22}
```

<br><br>

<a id="heisenberg-picture"></a>
#### Heisenberg Picture

**The dynamics is carried entirely by the operators; states do not evolve in time.**

The Heisenberg picture is obtained from the Schrödinger picture by the transformation

```math
\left.
\begin{gathered}
|\psi_H(t)\rangle:=\hat U_S(t,0)^\dagger\,|\psi_S(t)\rangle=|\psi_S(0)\rangle,\\[4pt]
\hat O_H(t):=\hat U_S(t,0)^\dagger\,\hat O_S(t)\,\hat U_S(t,0).
\end{gathered}
\right.
\tag{2.23}
```

Since the pictures are taken to coincide at $`t=0`$, we abbreviate $`\hat U_S(t,0)`$ as $`\hat U_S`$ below.

The two pictures give the same expectation values

```math
\left.
\langle\psi_H(t)| \hat O_H(t) |\psi_H(t)\rangle =
\langle\psi_H(t)|\hat U_S^\dagger \hat U_S \hat O_H(t) \hat U_S^\dagger \hat U_S|\psi_H(t)\rangle=\langle\psi_S(t)|\hat O_S(t)|\psi_S(t)\rangle
\right.
\tag{2.24}
```

We now compute the time dependence of states and operators in the Heisenberg picture

```math
\left.
\begin{aligned}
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

In cases (1) and (2), $`\hat U_S(t,0)`$ commutes with $`\hat H_S(t)`$, so $`\hat H_H(t)=\hat H_S(t)`$.



<br><br>

