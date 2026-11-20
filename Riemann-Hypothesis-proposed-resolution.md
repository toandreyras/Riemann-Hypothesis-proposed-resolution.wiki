# Vlasov Riemann Hypothesis Master System, Version 15 November 2026, V10.3/R10.3

**An Analytic–Variational–Spectral System of Reductions with a `Task 40` Zero-Free Input Layer**

---

## Epistemic status and version note

This description consolidates the Master system’s versions and incorporates the separate `Task 40` $\to$ Riemann Hypothesis integration developed in the R10.3 appendix. The proof architecture is organized around three independent closure routes:

1. the Nyman–Beurling–Báez-Duarte variational route (**C\***);
2. the Weil positivity / finite-matrix route (**D\***);
3. an independently constructed Hilbert–Pólya-type spectral route (**E\***).

`Task 40` is included as an **auxiliary analytic zero-free input**. Its proposed output can narrow the zero strip, but it does not by itself close **C\***, **D\***, or **E\***, and it does not imply RH.

---

## Abstract

Version R10.3 consolidates the analytic, variational, and spectral reductions developed in R10.1/R10.2 and adds the `Task 40` Hecke-family zero-free framework as a separate auxiliary input. The system uses the completed zeta function and the canonical coordinate $`\lambda_\rho = -i(\rho - 1/2)`$, isolates the conditional Quasi-RH strip $`1/8 \leq \Re\rho \leq 7/8`$, and formulates three independent routes to RH: Baez-Duarte distance closure, universal Weil-form positivity, and an independently constructed self-adjoint spectral realization with an exact Fredholm-determinant identity. The `Task 40` Mellin-continuation mechanism is stated with explicit exponent margins and frontier conditions, while the missing analytic estimates and global closure statements remain named open goals. The resulting document is a proof-dependency specification, not a completed proof of RH.

**Mathematical areas:** Primary: `math.NT`; Secondary: `math.LO`, `math.FA`.

The document distinguishes four kinds of statements:

- **Theorem / lemma:** follows from explicitly stated definitions and hypotheses.
- **Classical criterion:** a result from the literature; not thereby a newly completed Lean proof.
- **Conditional bridge:** a valid implication once its analytic certificates are supplied.
- **Open goal:** a global assertion that still requires a proof.

Finite numerical checks are evidence about finite instances only. They do not establish universal statements over all heights, dimensions, scales, or zeros.

---

## 0. Core notation

Let

$$
s = \sigma + it, \qquad \rho = \beta + i\gamma,
$$

and define the nontrivial zero set of the completed zeta function by

$$
Z_\zeta := \lbrace \rho \in \mathbb{C} : 0 \lt \Re\rho \lt 1,\ \xi(\rho) = 0 \rbrace. \tag{R10.3.0}
$$

For every $`\rho \in Z_\zeta`$, define the canonical spectral coordinate

$$
\lambda_\rho := -i\left(\rho - \frac{1}{2}\right) = \gamma + i\left(\frac{1}{2} - \beta\right). \tag{R10.3.1}
$$

Consequently,

$$
\Re\lambda_\rho = \gamma, \qquad \Im\lambda_\rho = \frac{1}{2} - \Re\rho, \qquad \lambda_\rho \in \mathbb{R} \iff \Re\rho = \frac{1}{2}. \tag{R10.3.2}
$$

Thus

$$
\mathrm{RH} \iff \forall \rho \in Z_\zeta,\ \Im\lambda_\rho = 0. \tag{R10.3.3}
$$

Equation (R10.3.3) is an algebraic reformulation of RH, not a proof of it.

---

## 1. Arithmetic and functional-equation layer

The completed Riemann xi-function is

$$
\xi(s) = \frac{1}{2}s(s-1)\pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right)\zeta(s). \tag{R10.3.4}
$$

It satisfies

$$
\xi(s) = \xi(1-s), \qquad \xi(\bar{s}) = \overline{\xi(s)}. \tag{R10.3.5}
$$

Therefore

$$
\rho \in Z_\zeta \Longrightarrow 1 - \rho \in Z_\zeta, \quad \bar{\rho} \in Z_\zeta, \tag{R10.3.6}
$$

with multiplicities preserved under the corresponding symmetries. Define also

$$
\Xi(z) := \xi\!\left(\frac{1}{2} + iz\right), \qquad \Xi(-z) = \Xi(z), \qquad \overline{\Xi(\bar{z})} = \Xi(z). \tag{R10.3.7}
$$

The spectral coordinate is chosen so that $`\Xi(\lambda_\rho) = 0`$ whenever $`\rho \in Z_\zeta`$.

---

## 2. Task 40: Hecke-family analytic layer and the Quasi-RH input

### 2.1. Hecke setting and zero frontier

Let

$$
F = \mathbb{Q}(\sqrt{-3}), \qquad \mathcal{O}_F = \mathbb{Z}[\omega], \qquad \omega = e^{2\pi i/3}, \tag{R10.3.8}
$$

and let $`\mathcal{H}_{\mathrm{prim}}`$ denote the specified family of primitive finite-order Hecke characters used in Task 40. For a character $`\eta`$, write $`L_F^S(s,\eta)`$ for the Hecke $`L`$-function with the prescribed finite set of local factors removed.

Define the rightmost zero frontier by

$$
\beta_* := \sup\!\left(\left\lbrace\frac{1}{2}\right\rbrace \cup \left\lbrace\Re\rho : L_F^S(\rho,\eta) = 0,\ \eta \in \mathcal{H}_{\mathrm{prim}},\ \frac{1}{2} \leq \Re\rho \lt 1\right\rbrace\right). \tag{R10.3.9}
$$

The family, conductor restrictions, removed local factors, and multiplicity conventions must be fixed as part of the analytic input.

### 2.2. Mellin signal and continuation contract

For an affine exponent map $`C(s) = s + c`$, define the signal

$$
f_\eta(Z) = \frac{1}{2\pi i} \int_{(2)} Z^{C(s)} e^{(s - 5/6)^2} \frac{H_\eta(s)}{L_F^S(s,\eta)}\,ds, \qquad Z \gt 0, \tag{R10.3.10}
$$

and the corresponding arithmetic probe by

$$
J_\eta(Z) = f_\eta(Z) + E_\eta(Z). \tag{R10.3.11}
$$

The analytic continuation mechanism is conditional on all of the following: holomorphy and nonvanishing of the normalization factor $`H_\eta`$ in the required domain; the low- and high-height bounds; the contour-shift and endpoint estimates; Mellin/Fourier inversion; and the identity theorem.

Assume, under a contradiction hypothesis $`\beta_* \gt \sigma_0`$, that

$$
\Delta_* := \beta_* - \sigma_0 \gt 0, \qquad 0 \lt \omega \lt \Delta_*, \qquad \sigma \gt 0, \tag{R10.3.12}
$$

and that the probe satisfies

$$
\lvert J_\eta(Z) \rvert \ll_\eta Z^{C(\sigma_0)+\omega}, \qquad \lvert J_\eta(Z) - f_\eta(Z) \rvert \ll_\eta Z^{C(\beta_*)-\sigma}. \tag{R10.3.13}
$$

Set

$$
\varepsilon_* := \min\lbrace\Delta_* - \omega, \sigma\rbrace \gt 0, \qquad D_M := \lbrace s \in \mathbb{C} : \Re s \gt \beta_* - \varepsilon_* \rbrace. \tag{R10.3.14}
$$

The two exponent estimates imply the large-$`Z`$ decay

$$
\begin{aligned}
&&\text{(R10.3.15) } f_\eta(Z) = O_\eta\left(Z^{C(\beta_\ast)-\varepsilon_\ast}\right)
\end{aligned}
$$

Provided the small-$`Z`$ and vertical-integrability hypotheses are also verified, the Mellin transform

$$
F_\eta(s) := \int_0^\infty f_\eta(Z) Z^{-C(s)}\,\frac{dZ}{Z} \tag{R10.3.16}
$$

is holomorphic on $`D_M`$. Mellin inversion initially gives, in the original half-plane of absolute convergence,

$$
F_\eta(s) = e^{(s - 5/6)^2} \frac{H_\eta(s)}{L_F^S(s,\eta)}. \tag{R10.3.17}
$$

Analytic continuation then supplies a holomorphic continuation of the reciprocal Hecke $`L`$-function across any zero lying inside $`D_M`$, provided $`H_\eta`$ is holomorphic and nonzero there. By the definition of $`\beta_*`$, a zero can be selected with real part greater than $`\beta_* - \varepsilon_*`$. The identity

$$
L_F^S(\rho,\eta)\,R_\eta(\rho) = 1 \tag{R10.3.18}
$$

would then contradict $`L_F^S(\rho,\eta) = 0`$. This is the logical completion of the continuation argument **conditional on the analytic hypotheses**; the contour/Mellin bridge itself remains an open formalization obligation in Task 40 V11.1.

### 2.3. Stage parameters

The two stages use the following affine exponents and target boundaries (R10.3.19):

| Stage | $`\sigma_0`$ | $`C(s)`$ | $`C(\sigma_0)`$ |
| :---: | :---: | :---: | :---: |
| $\mathrm{I}$ | $`11/12`$ | $`s - 2/3`$ | $`1/4`$ |
| $\mathrm{II}$ | $`7/8`$ | $`s - 11/16`$ | $`3/16`$ |


Stage I uses $`\sigma_I = 1/4800`$ and $`\omega_I = \Delta_I / 2`$, where $`\Delta_I = \beta_* - 11/12 \gt 0`$ under the contradiction hypothesis. Stage II is run under

$$
0 \lt \Delta := \beta_* - \frac{7}{8} \leq \frac{1}{24}, \qquad \kappa := 2\beta_* - 1 = \frac{3}{4} + 2\Delta \leq \frac{5}{6}, \tag{R10.3.20}
$$

with the parameter choices

$$
\alpha = \frac{5}{6}, \quad h = \frac{13}{16}, \quad \ell = \frac{1}{6}, \quad \ell_x = \frac{17}{48}, \quad \ell_y = \frac{23}{48}, \tag{R10.3.21}
$$

and margins

$$
m_{\mathrm{high}} := \min\left\lbrace\frac{51}{64}\Delta, \frac{63}{800}\right\rbrace, \quad m := \frac{1}{4}\min\left\lbrace m_{\mathrm{high}}, \frac{23}{960}, \frac{13}{9600}, \frac{7}{48K}\right\rbrace, \tag{R10.3.22}
$$

where $`K \gt 0`$ is the fixed constant in the relevant height-budget estimate. Then

$$
\omega_{II} = \frac{\Delta}{2}, \qquad \sigma_{II} = \frac{m}{2} \gt 0. \tag{R10.3.23}
$$

The parameter identities and endpoint algebra have exact rational certificates in the Task 40 computational package. They do not replace the analytic estimates from which the margins must follow.

### 2.4. Transfer to the zeta zero-free region

The intended Task 40 output is

$$
Q_{7/8}: \quad \forall s \in \mathbb{C}, \quad \Re s \gt \frac{7}{8} \Longrightarrow \zeta(s) \neq 0. \tag{R10.3.24}
$$

The transfer from the Hecke-family frontier to (R10.3.24) requires the full global Hecke-to-Dirichlet factorization, including all excluded local factors and the behavior of the second Dirichlet $`L`$-factor. The split/inert Euler identities alone are not that global proof. Accordingly, (R10.3.24) is treated here as a Task 40 target/output certificate, not as a theorem established by the R10.2 master system.

### 2.5. Spectral localization from the Quasi-RH input

If $`Q_{7/8}`$ is available, then the functional equation gives

$$
\forall \rho \in Z_\zeta: \quad \frac{1}{8} \leq \Re\rho \leq \frac{7}{8}, \qquad \lvert\Im\lambda_\rho\rvert \leq \frac{3}{8}. \tag{R10.3.25}
$$

In particular,

$$
\Im(\lambda_\rho - i) \leq -\frac{5}{8}, \qquad \Im(\lambda_\rho + i) \geq \frac{5}{8}. \tag{R10.3.26}
$$

This is a strip-localization statement only. It does not imply $`\Im\lambda_\rho = 0`$, self-adjointness, Weil positivity, or any of the closure conditions **C\***, **D\***, or **E\***. The Quasi-RH layer is not needed for the direct implication $`C^* \Rightarrow \mathrm{RH}`$.

---

## 3. Variational route: Nyman–Beurling–Báez-Duarte (C\*)

### 3.1. Concrete functions and distances

For $`0 \lt a \leq 1`$ and $`0 \lt x \leq 1`$, put

$$
\phi_a(x) := \left\lbrace\frac{a}{x}\right\rbrace - a\left\lbrace\frac{1}{x}\right\rbrace, \qquad V_N := \mathrm{span}_{\mathbb{R}}\lbrace\phi_{1/k} : 2 \leq k \leq N\rbrace, \tag{R10.3.27}
$$

and define the actual Hilbert-space distances

$$
d_N := \mathrm{dist}_{L^2(0,1)}(1, V_N) = \inf_{v \in V_N}\lVert 1 - v \rVert_2, \qquad N \geq 2. \tag{R10.3.28}
$$

The functions are bounded and belong to $`L^2(0,1)`$; each $`V_N`$ is finite-dimensional and closed, and $`V_N \subseteq V_{N+1}`$. Hence

$$
d_N \geq 0, \qquad d_{N+1} \leq d_N. \tag{R10.3.29}
$$

### 3.2. Mellin annihilation and Bessel obstruction

For $`0 \lt \Re s \lt 1`$, the Mellin identity is

$$
\int_0^1 \phi_a(x) x^{s-1}\,dx = \frac{a - a^s}{s}\zeta(s). \tag{R10.3.30}
$$

If $`\rho = \beta + i\gamma \in Z_\zeta`$ with $`\beta \gt 1/2`$, define

$$
k_\rho(x) := x^{\bar{\rho} - 1}. \tag{R10.3.31}
$$

Then

$$
\lVert k_\rho \rVert_2^2 = \frac{1}{2\beta - 1}, \qquad \lvert\langle 1, k_\rho \rangle\rvert^2 = \frac{1}{\lvert\rho\rvert^2}, \qquad \langle \phi_{1/k}, k_\rho \rangle = 0. \tag{R10.3.32}
$$

Cauchy–Schwarz therefore gives, for every $`N \geq 2`$,

> $$
> d_N^2 \geq c_\rho := \frac{2\beta - 1}{\beta^2 + \gamma^2} \gt 0. \tag{R10.3.33}
> $$

The obstruction is pointwise in the selected zero; no uniform positive lower bound over all zeros is asserted.

### 3.3. Closure condition and conditional theorem

The open closure condition is

$$
C^*: \quad \lim_{N \to \infty} d_N = 0. \tag{R10.3.34}
$$

The direct implication is

> $$
> \text{Concrete Mellin annihilation} + \text{Bessel bound} + C^* \Longrightarrow \mathrm{RH}. \tag{R10.3.35}
> $$

Indeed, a zero with $`\beta \gt 1/2`$ would force $`d_N^2 \geq c_\rho \gt 0`$ for all $`N`$, contradicting (R10.3.34); the symmetry $`\rho \mapsto 1 - \rho`$ excludes zeros with $`\beta \lt 1/2`$.

The classical Nyman–Beurling–Báez-Duarte criterion identifies **C\*** with RH for the correctly normalized concrete sequence. The present master system does not claim a new proof of **C\***. Its open content is to prove (R10.3.34) for the actual spaces (R10.3.27)–(R10.3.28), without assuming RH.

For finite computation, with $`e_k = \phi_{1/k}`$, define

$$
(G_N)_{jk} = \langle e_j, e_k \rangle, \qquad (b_N)_j = \langle 1, e_j \rangle. \tag{R10.3.36}
$$

When $`G_N`$ is invertible,

$$
d_N^2 = 1 - b_N^{\mathsf{T}} G_N^{-1} b_N; \tag{R10.3.37}
$$

otherwise use the Moore–Penrose pseudoinverse or exact least-squares minimization. Invertibility must not be assumed without proof.

---

## 4. Weil positivity route (D\*)

Let $`\lambda \gt 1`$, $`a = \log\lambda`$, and define the compactly supported smooth bump

$$
w(u) = \begin{cases} \exp\!\left(1 - \dfrac{1}{1 - u^2}\right), & \lvert u \rvert \lt 1, \\ 0, & \lvert u \rvert \geq 1. \end{cases} \tag{R10.3.38}
$$

Let $`P_k`$ be the Legendre polynomials and set

$$
\varphi_k^{(\lambda)}(u) = w(u/a) P_k(u/a), \qquad k = 0, \ldots, N - 1. \tag{R10.3.39}
$$

For $`\widehat{\varphi}_j(t) = \int_{\mathbb{R}} \varphi_j(u) e^{itu}\,du`$, define

$$
g_{jk}(v) = \int_{\mathbb{R}} \varphi_j(u)\varphi_k(u - v)\,du, \quad G_{jk} = g_{jk}(0), \tag{R10.3.40}
$$

$$
a_j^\pm = \int_{\mathbb{R}} \varphi_j(u) e^{\pm u/2}\,du, \quad P_{jk} = a_j^- a_k^+ + a_j^+ a_k^-, \tag{R10.3.41}
$$

$$
A_{jk} = \frac{1}{2\pi} \int_{\mathbb{R}} \widehat{\varphi}_j(t) \overline{\widehat{\varphi}_k(t)} \, \Re\psi\!\left(\frac{1}{4} + \frac{it}{2}\right) dt, \tag{R10.3.42}
$$

$$
S_{jk} = \sum_{n \geq 2} \frac{\Lambda(n)}{\sqrt{n}} \big[g_{jk}(\log n) + g_{jk}(-\log n)\big], \quad M_N(\lambda) = P - (\log\pi)G + A - S. \tag{R10.3.43}
$$

Compact support implies that only terms with $`n \leq \lambda^2`$ can contribute to the prime-power sum. The target universal positivity statement is

$$
D^*: \quad \forall \lambda \gt 1\ \forall N \geq 1, \quad M_N(\lambda) \succeq 0. \tag{R10.3.44}
$$

The required bridge is

$$
\text{Exact Weil normalization} + \text{autocorrelation criterion} + \text{test-class density} + \text{continuity} + D^* \Longrightarrow \mathrm{RH}. \tag{R10.3.45}
$$

The open obligations are: exact reconciliation with a fixed Weil explicit-formula convention; convergence of the zero sum and archimedean integral; density of the bump-polynomial span in the required $`C^r`$ topology; continuity of the Weil quadratic form; and universal PSD for all $`(\lambda, N)`$. Finite positive eigenvalue tests do not establish (R10.3.44).

---

## 5. Independent spectral route (E\*)

The spectral route requires a Hilbert space $`\mathcal{H}`$ and an operator $`A`$ constructed independently of the unknown zeta zeros, such that

$$
A = A^*, \qquad A \gt 0, \qquad A^{-1} \text{ is compact}, \qquad A^{-2} \text{ is trace class}. \tag{R10.3.46}
$$

The corresponding Fredholm determinant is

$$
\Delta_A(z) := \det(I - z^2 A^{-2}). \tag{R10.3.47}
$$

The exact target identity is

$$
E^*: \quad \Delta_A(z) = \frac{\Xi(z)}{\Xi(0)} = \frac{\xi(1/2 + iz)}{\xi(1/2)}, \tag{R10.3.48}
$$

including equality of zero multiplicities and the absence of extraneous factors or cancellations. Since the spectrum of a self-adjoint operator is real, (R10.3.48) would force every zero of $`\Xi`$, hence every $`\lambda_\rho`$, to be real. Therefore

> $$
> E^* \Longrightarrow \mathrm{RH}. \tag{R10.3.49}
> $$

The operator, its domain, self-adjointness, compactness, trace-class property, and determinant identity are all open construction obligations. Defining a diagonal operator on $`\ell^2`$ using the unknown zero ordinates is not an independent realization.

---

## 6. Certificate bridges and proof-dependency structure

The `Task 40` output and the RH closure routes are connected by two distinct certificate transformations:

$$
\mathsf{Task40}_{7/8} \xrightarrow{F_{40}} \mathsf{Strip}_{3/8} \times \mathsf{Gap}_{5/8}, \tag{R10.3.50}
$$

$$
(\mathsf{MellinAnnihilation}_{BD}, \mathsf{Bessel}_{BD}, C^*) \xrightarrow{G_{BD}} \mathrm{RH}. \tag{R10.3.51}
$$

Here $`F_{40}`$ is the coordinate/functional-equation implication (R10.3.24)–(R10.3.26), while $`G_{BD}`$ is the variational closure implication (R10.3.33)–(R10.3.35). These are proof-dependency maps between certificates. They are not claimed to be a formally constructed object of `CategoryTheory.Functor` in Lean.

There is no valid implication

$$
Q_{7/8} \not\Longrightarrow C^*, \qquad Q_{7/8} \not\Longrightarrow D^*, \qquad Q_{7/8} \not\Longrightarrow E^*.
$$


There is no valid implication

$$
Q_{7/8} \not\Longrightarrow C^*, \qquad Q_{7/8} \not\Longrightarrow D^*, \qquad Q_{7/8} \not\Longrightarrow E^*, \qquad Q_{7/8} \not\Longrightarrow \mathrm{RH} \tag{R10.3.52}
$$

from the stated hypotheses alone. In particular, the strip $`\lvert\Im\lambda_\rho\rvert \leq 3/8`$ does not imply $`\Im\lambda_\rho = 0`$.

---

## 7. Minimal proof core

The current master system has three independent possible closure paths:

> $$
> \begin{aligned}
> &\mathsf{Mellin}_{BD} + \mathsf{Bessel}_{BD} + C^* \Longrightarrow \mathrm{RH}, \\
> &\mathsf{WeilBridge} + D^* \Longrightarrow \mathrm{RH}, \\
> &E^* \Longrightarrow \mathrm{RH}.
> \end{aligned} \tag{R10.3.53}
> $$

Task 40 supplies an auxiliary zero-free input and localization certificate; it is not a fourth completed RH closure route. A proof is complete only when at least one closure goal and every bridge used by that route have been proved independently.

---

## 8. Lean 4 / Mathlib architecture

The formal development is modular. The `R10.2` baseline uses the following modules/contracts:

| Module | Formal content | Status |
| :--- | :--- | :--- |
| `R10/Basic.lean` | Nontrivial-zero predicate, $`\lambda_\rho`$, algebraic coordinate identities | Elementary lemmas |
| `R10/QRHBridge.lean` | Conditional reflection of the $`7/8`$ zero-free boundary | Conditional theorem |
| `R10/NBBridge.lean` | Bessel lower bound and closure certificate $`\Rightarrow`$ RH | Conditional theorem; concrete $`L^2`$ instance remains required |
| `R10/MatrixBridge.lean` | Universal matrix PSD plus density/continuity bridge | Abstract certificate composition |
| `R10/SpectralBridge.lean` | Independent self-adjoint spectral certificate $`\Rightarrow`$ RH | Abstract certificate; operator not constructed |
| `R10/OpenGoals.lean` | Named goals **C\***, **D\***, **E\*** | Open propositions |

The `Task 40` / `R10.3` integration adds:

| Module | Formal content | Status |
| :--- | :--- | :--- |
| `Task40/FrontierBridge.lean` | Frontier-aware reciprocal-continuation contract | Conditional interface |
| `R10/Task40Output.lean` | $`Q_{7/8}`$ and spectral-strip consequences | Coordinate/strip implications |
| `R10/BaezDuarteClosure.lean` | Bessel certificate plus density closure $`\Rightarrow`$ RH | Conditional theorem |
| `R10/Main.lean` | Assembly of Task 40 localization and the independent **C\*** closure branch | Conditional composition |
| `R10/Audit.lean` | `#print axioms` for designated theorems | Audit source; execution/build receipt required |

The `Task 40` `V10.3` source package additionally contains `Basic.lean`, `ContinuationCore.lean`, `HeightChoice.lean`, `StageParameters.lean`, `EndpointCertificate.lean`, `QuadraticTransfer.lean`, `MellinContinuation.lean`, `Proposition2_1.lean`, `Lemma20_2_Full.lean`, `StageI_Analytic.lean`, `StageII_Analytic.lean`, and `Task40_Main.lean`. Several of the latter are interfaces or proof candidates rather than completed formalizations of the analytic estimates. No claim of a successful `R10.3` kernel build is made here; the earlier recorded environment did not have Lean/Lake available.

---

## 9. Auxiliary geometric and arithmetic realizations

The earlier V7 architecture included Scaling Site, absolute geometry over $`\mathbb{F}_1`$, Arakelov, perfectoid, Tannakian, Poincaré/Lefschetz, and spectral-counting blocks. In `R10.3` these are retained only as auxiliary research directions unless and until their objects, maps, domains, positivity statements, and exact trace/determinant identities are independently defined and proved.

For example, a future geometric realization would need to specify an actual Hilbert space and a densely defined operator before asserting

$$
\mathcal{H}_{\mathrm{spec}} \cong H^1(X_{\mathrm{Scaling}}, \mathcal{O}), \qquad D_{\mathrm{Scaling}} = D_{\mathrm{Scaling}}^*. \tag{R10.3.54}
$$

Likewise, a proposed Arakelov quadratic form must be explicitly defined and its positivity proved before it can be used as the Weil or spectral bridge. Formal resemblance to these structures is not itself a proof dependency.

---

## 10. Open goals and acceptance criteria

* **C\* — Variational closure.** Construct the actual distances (R10.3.28) and prove $`d_N \to 0`$, with the Mellin identity and Bessel bound formalized for the concrete functions.
* **D\* — Weil positivity.** Prove the exact explicit-formula normalization, density and continuity bridge, and $`M_N(\lambda) \succeq 0`$ for every $`\lambda \gt 1`$, $`N \geq 1`$.
* **E\* — Independent spectral realization.** Construct $`(\mathcal{H}, A)`$ independently of the zeros and prove all operator hypotheses and (R10.3.48), including multiplicities.
* **Task 40 analytic obligations.** Prove the full Mellin-continuation bridge; both Stage I and Stage II uniform estimates; the zero selection near $`\beta_*`$; the Hecke-to-Dirichlet transfer; and the exact local-factor and nonvanishing conditions. In `V11`, several of these are still represented by interfaces.
* **Lean acceptance criteria.** Every theorem claimed as kernel-verified must compile under the pinned Lean/Mathlib versions. The audit must publish all `#print axioms` outputs, confirm the absence of `sorryAx`, record the exact toolchain and Mathlib revision, and archive `lake-manifest.json`, `stdout`/`stderr`, and source hashes. A successful compile verifies only the propositions actually encoded; it does not certify omitted analytic hypotheses.

---

## 11. Final status

`R10.3` is a consolidated research specification. Its strongest presently justified content consists of exact algebraic reductions, the conditional Bessel-obstruction argument, the conditional zero-free strip localization, and explicitly typed proof obligations for the Weil and independent spectral routes. The full Task 40 analytic output, **C\***, **D\***, and **E\*** remain open in the current package.

Accordingly, `R10.3` is not a completed proof of the Riemann Hypothesis. Its purpose is to provide a precise, auditable map from established conditional implications to the remaining global mathematical obligations, without replacing any open goal by an undeclared assumption.

---

## References and links

[1] **Vlasov, A. (2026).** *Vlasov–Quasi-Riemann Hypothesis Resolution*, Version V7, 7 October 2026.
https://github.com/toandreyras/Riemann-Hypothesis-proposed-resolution/wiki/Proposed-Resolution-of-the-Riemann-Hypothesis%0A%5B1%5D%20

[2] **Vlasov, A. (2026).** *Riemann Hypothesis Master system V10*, 12 November 2026. Analytic–variational system of reductions.

[3] **SAIR (2026).** *Mathathon: Old Problems, New Proofs. Quasi-Riemann Hypothesis* https://competition.sair.foundation/competitions/mathathon/problems/40

[4] **Vlasov, A. (2026).** *A Formal Bridge from a Quasi‐Riemann Zero‐Free Region*, V10.3, 15 November 2026. 
https://github.com/toandreyras/Formal-Bridge-from-a-Quasi-Riemann/wiki/A-Formal-Bridge-from-a-Quasi%E2%80%90Riemann-Zero%E2%80%90Free-Region `Task 40`
Note: `Task 40` {Formal Bridge} → *RH Integration*, R10.3’s appendix.

[5] **Nyman, B. (1950).** *On the One-Dimensional Translation Group and Semi-Group in Certain Function Spaces*.

[6] **Beurling, A. (1955).** A closure problem related to the Riemann zeta-function. *Proceedings of the National Academy of Sciences*, 41, 312–314.

[7] **Báez-Duarte, L. (2003).** A strengthening of the Nyman–Beurling criterion for the Riemann hypothesis. *Atti Accademia Nazionale dei Lincei, Rendiconti Lincei Matematica e Applicazioni*, 14(1), 5–11.

[8] **Weil, A. (1952).** Sur les formules explicites de la théorie des nombres premiers.

[9] **Connes, A. (1999).** Trace formula in noncommutative geometry and the zeros of the Riemann zeta function. *Selecta Mathematica*, 5, 29–106.

[10] **Connes, A., & Consani, C. (2017).** Geometry of the Scaling Site. *Selecta Mathematica*, 23, 1803–1850.

[11] **Connes, A., & Consani, C. (2021).** Weil positivity and trace formula, the archimedean place. *Selecta Mathematica*, 27, Article 77.


**Document status:** Research specification and proof-dependency map. This document does **not** claim a completed proof of the Riemann Hypothesis.


---

## Licensing

The source code and mathematical formulas in this repository are licensed under the GNU Affero General Public License v3 (AGPL-3.0). The text content is licensed under the CC BY-NC 4.0 License. November, 15 2026


