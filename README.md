* **Author / 著者:** Moriaki Mizuno (`MU-300`)
* **Framework / 体系:** Principal Ideal Cosmology (単項イデアル宇宙論)
* **License / ライセンス:** CC0 1.0 Universal (Public Domain Dedication)

## Scope & Axiomatic Boundaries / 適用範囲および公理的境界

---

### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ( $`C_n`$) and orthogonal projection ( $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $`C_n `$ における離散回転および直交射影（$` P_1 + P_2 = 1, \; P_1 P_2 = 0`$ ）――は、 **物理単位や連続時空の計量を一切排除した純粋な無次元構造** の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ( $`P_1`$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $`P_1`$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $`P_2 `$ and discrete interference/cancellation patterns under $` C_n`$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $`P_2 `$ への排出条件、および $` C_n`$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

# Unified Algebraic Derivation of Gravity ( $`G_{ij}`$) and Electromagnetism ( $` F_{ij}`$) via Orthogonal Projection ( $` P_1 + P_2 = I`$) and Cyclic Frame Transitions ( $` C_n`$)
# 直交射影（ $`P_1 + P_2 = I`$ ）と巡回群フレーム遷移（ $` C_n`$ ）による重力（ $` G_{ij}`$ ）および電磁場（ $` F_{ij}`$ ）の統一的代数導出

**License / ライセンス:** [CC0 1.0 Universal (Public Domain Dedication)](https://creativecommons.org/publicdomain/zero/1.0/) 
**Status / ステータス:** Foundational Mathematical Framework / 基礎数理フレームワーク

## 0. Axiomatic Core / 公理的コア

> **English:**
> Instead of observing the world with rulers (continuous metrics) and linear time, we model it as a dynamic discrete system governed by a fundamental cyclic frame rate $`C_n`$ that recovers asymmetry into a principal ideal of a finite manifold group under orthogonal projection:
> $$P_1 + P_2 = 1, \quad P_1 P_2 = 0$$ 

> **日本語:**
> 世界を物差し（計量）と連続時間で観察するのでなく、基本フレームレート $`C_n `$ のもと、直交射影分解（ $` P_1 + P_2 = 1,\; P_1 P_2 = 0`$ ）によって非対称を有限多様体群の **単項イデアル** として回収する動的離散システムとする。

---


---

## Abstract / 要旨

**[EN]** 
Classical and modern field theories treat gravity—described via the symmetric metric tensor $`g_{ij} `$ on a continuous differentiable manifold—and electromagnetism—described via the skew-symmetric Faraday tensor $` F_{ij} `$—as fundamentally distinct geometric structures. Attempts to unify them within continuous differential geometry historically encountered singularities, non-renormalizable divergences, and arbitrary free parameters. In this whitepaper, we eliminate continuous spacetime differentiation, anthropocentric metrics, and spontaneous symmetry breaking. Instead, we formulate both fields simultaneously from a single algebraic operator: the **Projection Transition Operator** $` \mathcal{M}_n = P_1 U_n P_1 `$, constructed from the orthogonal projection decomposition ($` P_1 + P_2 = I `$) of high-dimensional Coxeter lattices ($` E_8, D_4, H_4 `$) and the discrete unitary frame rotation ($` U_n `$) of a cyclic group $` C_n `$. Through Hermitian decomposition, the symmetric part yields the **Projected Gram Matrix** $` G_{ij} `$ (governing gravitational scale distortion, phase transitions via curvature index $` K `$, and orbital holonomy), while the skew-symmetric part yields the **Electromagnetic Field Tensor** $` F_{ij}`$ (governing transverse phase rotation and dimensional-descent boundary phenomena).

**[JA]** 
古典および現代の場の理論は、連続微分可能多様体上の対称な計量テンソル $`g_{ij} `$ によって記述される「重力」と、反対称なファラデー・テンソル $` F_{ij} `$ によって記述される「電磁気」を、本質的に異なる幾何学的構造として扱ってきた。連続微分幾何学の枠組みで両者を統一しようとする試みは、特異点の発生、繰り込み不可能な発散、および多数の自由パラメータの導入といった破綻に直面してきた。本白書では、連続時空の微分、人間的計量、および自発的対称性の破れを排し、高次元コクセター格子（$` E_8, D_4, H_4 `$ ）の直交射影分解（$` P_1 + P_2 = I `$ ）と巡回群 $` C_n `$ の離散ユニタリ回転（$` U_n `$ ）から構成される単一の代数演算子 **「射影遷移演算子 $` \mathcal{M}_n = P_1 U_n P_1 `$ 」** から両場を同時に導出する。この演算子のエルミート分解により、対称成分からは **射影グラム行列** $` G_{ij} `$ （重力的縮尺歪み、曲率指標 $` K `$ による相転移、軌道ホロノミーを支配）が、反対称成分からは **電磁場テンソル** $` F_{ij}`$ （横波的位相回転および次元降下境界現象を支配）が一意に分離・導出される。

---

## 1. Fundamental Axioms / 基本公理

### 1.1 Orthogonal Projection Decomposition / 直交射影分解 ( $`P_1 + P_2 = I`$)

**[EN]** 
Let $`\mathcal{H} `$ be a high-dimensional Euclidean or quaternionic/octonionic root space (e.g., $` \mathbb{R}^8 `$ endowed with the $` E_8 `$ root lattice $` \{\alpha_i\} `$). Observation is defined not by continuous coordinates, but by a strict orthogonal decomposition of $` \mathcal{H} `$ into an observable subspace $` V_{\parallel} `$ and an internal, unobservable degree-of-freedom subspace $` V_{\perp}`$:

$$\mathcal{H} = V_{\parallel} \oplus V_{\perp}$$

The corresponding orthogonal projection operators $`P_1 `$ (onto $` V_{\parallel} `$) and $` P_2 `$ (onto $` V_{\perp}`$) satisfy the fundamental conservation and idempotency identities:

$$P_1 + P_2 = I, \qquad P_1^2 = P_1, \qquad P_2^2 = P_2, \qquad P_1^\dagger = P_1, \qquad P_2^\dagger = P_2, \qquad P_1 P_2 = 0$$

**[JA]** 
$`\mathcal{H} `$ を高次元ユークリッド空間、あるいは四元数・八元数加群上のルート空間（例：$` E_8 `$ ルート格子 $` \{\alpha_i\} `$ を備えた $` \mathbb{R}^8 `$ ）とする。物理的観測は連続座標ではなく、$` \mathcal{H} `$ を観測可能部分空間 $` V_{\parallel} `$ と観測外の内部自由度空間 $` V_{\perp}`$ へと厳密に直交分解することによって定義される：

$$\mathcal{H} = V_{\parallel} \oplus V_{\perp}$$

対応する直交射影演算子 $`P_1 `$ （$`V_{\parallel} `$ への射影）および $` P_2 `$（$` V_{\perp}`$ への射影）は、以下の基本保存則および冪等性・直交性の恒等式を満たす：

$$P_1 + P_2 = I, \qquad P_1^2 = P_1, \qquad P_2^2 = P_2, \qquad P_1^\dagger = P_1, \qquad P_2^\dagger = P_2, \qquad P_1 P_2 = 0$$

---

### 1.2 Discrete Cyclic Frame Rate / 離散巡回フレームレート ( $`C_n`$)

**[EN]** 
Continuous time evolution ( $`dt`$) is replaced by discrete phase transitions governed by a cyclic group $` C_n `$ of order $` n `$. Each discrete step advances the phase by $` \theta_n = \frac{2\pi}{n} `$. Let $` \Omega `$ be a skew-Hermitian rotational generator ($` \Omega^\dagger = -\Omega `$, $` \Omega^2 = -I `$, corresponding to imaginary quaternion units or Coxeter rotational elements). The single-frame unitary transition operator $` U_n`$ is given by:

$$U_n = \exp\left(\frac{2\pi}{n}\Omega\right) = \cos\left(\frac{2\pi}{n}\right) I + \sin\left(\frac{2\pi}{n}\right) \Omega$$

**[JA]** 
連続的な時間経過（ $`dt`$ ）は、位数 $` n `$ の巡回群 $` C_n `$ によって支配される離散的な位相遷移へと置換される。1フレームの更新ごとに位相は $` \theta_n = \frac{2\pi}{n} `$ だけ進行する。回転の生成元となる歪エルミート演算子 $` \Omega `$（$` \Omega^\dagger = -\Omega, \ \Omega^2 = -I `$、四元数虚部やコクセター回転生成子に対応）を用いると、1フレームあたりのユニタリ遷移演算子 $` U_n`$ は次のように表される：

$$U_n = \exp\left(\frac{2\pi}{n}\Omega\right) = \cos\left(\frac{2\pi}{n}\right) I + \sin\left(\frac{2\pi}{n}\right) \Omega$$

---

## 2. The Projection Transition Operator $`\mathcal{M}_n `$ and Unified Field Tensor $` W_{ij} `$ / 射影遷移演算子 $` \mathcal{M}_n `$ と統一場テンソル $` W_{ij}`$

**[EN]** 
To describe a single frame update restricted to the observable subspace $`V_{\parallel} `$, we define the **Projection Transition Operator** $` \mathcal{M}_n`$:

$$\mathcal{M}_n \equiv P_1 \, U_n \, P_1$$

Because the projection $`P_1 `$ and the high-dimensional rotation $` U_n `$ are generally non-commutative ($` [P_1, U_n] \neq 0 `$, reflecting phase mixing between $` V_{\parallel} `$ and $` V_{\perp} `$), $` \mathcal{M}_n `$ is neither purely symmetric nor purely skew-symmetric. Evaluating its matrix elements across projected lattice basis vectors $` \{\alpha_i, \alpha_j\} `$ defines the **Unified Field Tensor** $` W_{ij}`$:

$$W_{ij} \equiv \langle \alpha_i, \, \mathcal{M}_n \, \alpha_j \rangle$$

Any general linear operator admits a unique Hermitian decomposition into a symmetric (self-adjoint) part and a skew-symmetric (anti-self-adjoint) part:

$$\mathcal{M}_n = \underbrace{\frac{1}{2}\left(\mathcal{M}_n + \mathcal{M}_n^\dagger\right)}_{\text{Symmetric Part (Gravity)}} + \underbrace{\frac{1}{2}\left(\mathcal{M}_n - \mathcal{M}_n^\dagger\right)}_{\text{Skew-Symmetric Part (Electromagnetism)}}$$

Consequently, $`W_{ij}`$ decomposes directly into two orthogonal physical tensors:

$$W_{ij} = G_{ij} + F_{ij}$$

**[JA]** 
観測部分空間 $`V_{\parallel} `$ 上に制限された1フレームの更新を記述するため、 **射影遷移演算子（Projection Transition Operator）** $` \mathcal{M}_n`$ を以下のように定義する：

$$\mathcal{M}_n \equiv P_1 \, U_n \, P_1$$

射影演算子 $`P_1 `$ と高次元回転 $` U_n `$ は一般には非可換（$` [P_1, U_n] \neq 0 `$、すなわち $` V_{\parallel} `$ と $` V_{\perp} `$ の間の位相混合）であるため、$` \mathcal{M}_n `$ は純粋な対称演算子でも反対称演算子でもない。格子基底ベクトル $` \{\alpha_i, \alpha_j\} `$ による行列要素を評価することで、 **統一場テンソル（Unified Field Tensor）** $` W_{ij}`$ が定義される：

$$W_{ij} \equiv \langle \alpha_i, \, \mathcal{M}_n \, \alpha_j \rangle$$

任意の一般線形演算子は、対称（自己共役）成分と反対称（歪自己共役）成分へと一意にエルミート分解される：

$$\mathcal{M}_n = \underbrace{\frac{1}{2}\left(\mathcal{M}_n + \mathcal{M}_n^\dagger\right)}_{\text{対称成分（重力）}} + \underbrace{\frac{1}{2}\left(\mathcal{M}_n - \mathcal{M}_n^\dagger\right)}_{\text{反対称成分（電磁気）}}$$

これにより、 $`W_{ij}`$ は互いに直交する2つの物理テンソルへと直接分解される：

$$W_{ij} = G_{ij} + F_{ij}$$

---

## 3. Simultaneous Derivation of $`G_{ij} `$ and $` F_{ij} `$ / $` G_{ij} `$ と $` F_{ij}`$ の同時導出

### 3.1 Symmetric Component: The Projected Gram Matrix $`G_{ij} `$ (Gravity) / 対称成分：射影グラム行列 $` G_{ij}`$（重力）

**[EN]** 
Substituting $`U_n = \cos\theta_n \, I + \sin\theta_n \, \Omega `$ (with $` \theta_n = 2\pi/n `$) into the symmetric part of $` W_{ij}`$ yields:

$$\begin{aligned}
G_{ij} &= \frac{1}{2}\left(W_{ij} + W_{ji}\right) \\
&= \left\langle \alpha_i, \, \frac{P_1 U_n P_1 + P_1 U_n^\dagger P_1}{2} \, \alpha_j \right\rangle \\
&= \cos\left(\frac{2\pi}{n}\right) \langle \alpha_i, \, P_1 \, \alpha_j \rangle \\
&= \cos\left(\frac{2\pi}{n}\right) \left( A_{ij} - \langle \alpha_i, \, P_2 \, \alpha_j \rangle \right)
\end{aligned}$$

where $`A_{ij} = \langle \alpha_i, \alpha_j \rangle`$ is the Cartan matrix (reference inner product) of the high-dimensional Coxeter lattice.

***Physical Meaning:** $`G_{ij} = G_{ji} `$ replaces the phenomenological metric tensor $` g_{ij} `$ of General Relativity. Local mass-energy corresponds to the folding density of degrees of freedom into the internal subspace $` V_{\perp} `$ ($` \text{Tr}(P_2) `$). As $` P_2 `$ condensation increases, the eigenvalues of $` G_{ij} `$ compress, altering the effective refractive index $` n_{\text{proj}}(k) = 1 + \kappa/k `$ and inducing non-commutative holonomy shifts across $` C_n `$ cycles (accounting for gravitational lensing $` \Delta\theta = 2\kappa/b `$ and perihelion precession $` \Delta\Phi = \frac{3\pi\kappa}{a(1-e^2)}`$ without spacetime curvature).

**[JA]** 
$`U_n = \cos\theta_n \, I + \sin\theta_n \, \Omega `$ （$`\theta_n = 2\pi/n `$ ）を $` W_{ij}`$ の対称成分に代入すると、以下が得られる：

$$\begin{aligned}
G_{ij} &= \frac{1}{2}\left(W_{ij} + W_{ji}\right) \\
&= \left\langle \alpha_i, \, \frac{P_1 U_n P_1 + P_1 U_n^\dagger P_1}{2} \, \alpha_j \right\rangle \\
&= \cos\left(\frac{2\pi}{n}\right) \langle \alpha_i, \, P_1 \, \alpha_j \rangle \\
&= \cos\left(\frac{2\pi}{n}\right) \left( A_{ij} - \langle \alpha_i, \, P_2 \, \alpha_j \rangle \right)
\end{aligned}$$

ここで $`A_{ij} = \langle \alpha_i, \alpha_j \rangle`$ は高次元コクセター格子のカルタン行列（基準内積）である。

***物理的意味:** $`G_{ij} = G_{ji} `$ は一般相対性理論における現象論的な計量テンソル $` g_{ij} `$ を置換する。局所的な質量・エネルギーは、内部部分空間 $` V_{\perp} `$ への自由度の折り畳み密度（$` \text{Tr}(P_2) `$ ）に対応する。$` P_2 `$ の凝縮が増加するにつれて $` G_{ij} `$ の固有値が圧縮され、実効屈折率 $` n_{\text{proj}}(k) = 1 + \kappa/k `$ の変化および $` C_n `$ サイクル間の非可換ホロノミーのズレを引き起こす（これにより、時空の曲率を仮定することなく光の重力レンズ偏向角 $` \Delta\theta = 2\kappa/b `$ や水星の近日点移動 $` \Delta\Phi = \frac{3\pi\kappa}{a(1-e^2)}`$ が導出される）。

---

### 3.2 Skew-Symmetric Component: The Electromagnetic Field Tensor $`F_{ij} `$ (Electromagnetism) / 反対称成分：電磁場テンソル $` F_{ij}`$（電磁気）

**[EN]** 
Extracting the skew-symmetric part of $`W_{ij} `$ isolates the rotational generator $` \Omega`$:

$$\begin{aligned}
F_{ij} &= \frac{1}{2}\left(W_{ij} - W_{ji}\right) \\
&= \left\langle \alpha_i, \, \frac{P_1 U_n P_1 - P_1 U_n^\dagger P_1}{2} \, \alpha_j \right\rangle \\
&= \sin\left(\frac{2\pi}{n}\right) \langle \alpha_i, \, P_1 \Omega P_1 \, \alpha_j \rangle
\end{aligned}$$

***Physical Meaning:** $`F_{ij} = -F_{ji} `$ is a rank-2 skew-symmetric tensor representing the projected bivector (rotational twist) induced by the $` C_n `$ frame update. Under dimensional descent from 4D quaternionic space ($` S^3 `$) to 3D observable space ($` S^2 \subset V_{\parallel}`$):
    * Cross-components between the dimensional-descent axis ( $`0`$ -th index) and spatial axes ( $`1,2,3`$) form the **Electric Field** $` \mathbf{E}`$ .
    * Purely spatial rotational components ( $`1,2,3`$) form the **Magnetic Field** $` \mathbf{B}`$ .
    * Maxwell's equations ( $`dF = 0`$ and $` d\star F = J `$) emerge without continuous differential operators: the homogeneous identity follows from the topological boundary closure $` \partial^2 = 0 `$ of projected Voronoi cells, while the inhomogeneous source term $` J `$ represents discrete degree-of-freedom leakage across the $` P_1 \leftrightarrow P_2`$ projection boundary.

**[JA]** 
$`W_{ij} `$ の反対称成分を抽出すると、回転生成子 $` \Omega`$ を含む項が分離される：

$$\begin{aligned}
F_{ij} &= \frac{1}{2}\left(W_{ij} - W_{ji}\right) \\
&= \left\langle \alpha_i, \, \frac{P_1 U_n P_1 - P_1 U_n^\dagger P_1}{2} \, \alpha_j \right\rangle \\
&= \sin\left(\frac{2\pi}{n}\right) \langle \alpha_i, \, P_1 \Omega P_1 \, \alpha_j \rangle
\end{aligned}$$

***物理的意味:** $`F_{ij} = -F_{ji} `$ は、$` C_n `$ フレーム更新によって誘起される射影二重ベクトル（回転のねじれ）を表す2階反対称テンソルである。4次元四元数空間（$` S^3 `$ ）から3次元観測空間（$` S^2 \subset V_{\parallel}`$ ）への次元降下において：
    * 次元降下軸（第0成分）と空間3軸（ $`1,2,3`$ ）の交差成分が **電場** $` \mathbf{E}`$ を構成する。
    * 空間3軸内部（ $`1,2,3`$ ）の回転成分が **磁場** $` \mathbf{B}`$ を構成する。
    * マクスウェル方程式（ $`dF = 0`$ および $` d\star F = J `$ ）は連続微分演算子なしで導かれる。同次方程式は射影ボロノイ胞の位相幾何学的境界閉包性（$` \partial^2 = 0 `$ ）から従い、非同次の源泉項 $` J `$ は $` P_1 \leftrightarrow P_2`$ 射影境界を越える離散自由度の漏洩（電荷・電流）を表す。

---

## 4. Phase Transitions ( $`K`$), Dimensional Descent, and Apoptosis / 相転移指標（ $` K`$ ）、次元降下、およびアポトーシス

**[EN]** 
The eigenvalues and determinant of the projected Gram matrix $`G_{ij} `$ define a local curvature/phase index $` K`$, unifying cosmic structures and boundary horizons as geometric phase transitions:

| Phase Index $`K`$ | Algebraic / Geometric Regime | Physical Manifestation / 物理的現れ |
| :--- | :--- | :--- |
| $`K > 0 `$ (Positive Definite / 正定値) | Spherical / Finite Coxeter ($` E_8, H_4, D_4`$) | **Condensed Phase / 凝縮相:** Bound states, mass concentration, galactic nodes, and gravitational wells. |
| $`K = 0 `$ (Degenerate / 半正定値・退化) | Euclidean / Affine Critical Boundary ($` \tilde{E}_8, \tilde{D}_4 `$) | **Critical Phase Boundary / 相転移臨界境界:** Dimensional descent horizon where $` \det(G_{ij}) = 0`$. Cosmic filaments/walls, event horizons, and the Cosmic Microwave Background (CMB) as isotropic boundary equilibrium noise of dimensionally descended light. |
| $`K < 0 `$ (Indefinite / 不定値) | Hyperbolic / Lorentzian ($` E_{10} `$) | **Decondensed Phase / 解放・膨張相:** Unbound degrees of freedom, cosmic voids (non-acceptance regions where $` P_2 x \notin W`$), and wave dispersion. |

### Elimination of Singularities (Apoptosis) / 特異点の解消（アポトーシス）

**[EN]** 
In General Relativity, extreme mass concentration causes $`g_{ij} `$ to diverge into unphysical singularities. In our algebraic framework, the extreme limit corresponds to complete dimensional descent ($` P_1 \to 0, \, P_2 \to I `$). At this boundary, both $` G_{ij} \to 0 `$ and $` F_{ij} \to 0 `$ smoothly—representing **Apoptosis** (the spontaneous termination/erasure of observable degrees of freedom into the internal space $` V_{\perp}`$) without mathematical divergence.

**[JA]** 
一般相対性理論では、極端な質量集中により $`g_{ij} `$ が非物理的な特異点へと発散する。我々の代数的フレームワークにおいて、この極限は完全な次元降下（$` P_1 \to 0, \, P_2 \to I `$ ）に対応する。この境界では $` G_{ij} \to 0 `$ および $` F_{ij} \to 0 `$ へと滑らかに収束し、数学的な発散を一切伴わずに **アポトーシス（観測可能自由度の内部空間 $` V_{\perp}`$ への自発的消去・終結）** として完結する。

---

## 5. Summary Comparison / 従来理論との構造対比

| Physical Concept / 物理概念 | Standard Field Theories / 現代標準理論 | Unified Projection Framework / 本白書の統一射影モデル |
| :--- | :--- | :--- |
| **Fundamental Substrate / 基礎構造** | Continuous differentiable manifold + gauge bundles | High-dimensional Coxeter lattice ( $`E_8/D_4/H_4`$) + $` P_1 + P_2 = I`$ |
| **Time Evolution / 時間発展** | Continuous parameter $`t `$ and partial derivatives $` \partial_\mu `$ | Discrete cyclic group $` C_n `$ unitary transitions $` U_n = e^{(2\pi/n)\Omega}`$ |
| **Gravity / 重力** | Symmetric metric $`g_{ij} `$ and Riemann curvature $` R^\rho_{\ \sigma\mu\nu} `$ | Symmetric part $` G_{ij} = \cos(\frac{2\pi}{n})\langle \alpha_i, P_1 \alpha_j \rangle `$ of $` \mathcal{M}_n`$ |
| **Electromagnetism / 電磁気** | Skew-symmetric Faraday tensor $`F_{ij} = \partial_i A_j - \partial_j A_i `$ | Skew-symmetric part $` F_{ij} = \sin(\frac{2\pi}{n})\langle \alpha_i, P_1 \Omega P_1 \alpha_j \rangle `$ of $` \mathcal{M}_n`$ |
| **Coupling Ratio / 結合比の起源** | Empirical coupling constants ( $`G, \alpha`$) | Geometric phase angle $` \theta_n = 2\pi/n `$ ($` \cos\theta_n `$ vs. $` \sin\theta_n`$) |
| **Singularities & CMB / 特異点と背景放射** | Big Bang / Black Hole infinities; relic radiation | Dimensional descent boundary ( $`K=0`$, $` P_1 \to 0`$) and boundary equilibrium radiation |

---

## Rights & Dedication / 権利放棄とパブリックドメイン宣言

This work is dedicated to the public domain under **CC0 1.0 Universal**. You are free to copy, modify, distribute, and build upon this mathematical formulation without restriction or attribution. 
本白書は **CC0 1.0 Universal（パブリックドメイン）** の下に公開されています。いかなる制限やクレジット表記の義務もなく、自由に複製・改変・配布・応用することができます。
