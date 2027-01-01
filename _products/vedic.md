---
layout: page
title: "VEDIC / VEDIC-X: Teaching a Drone to Win a Dogfight with Math, Not Missiles"
date: 2026-11-30 10:00:00
description: How Apollonius–Singer predictive guidance, LOS-orthogonal terminal control, and latency-compensated Kalman filtering let an agile multirotor out-think — not out-accelerate — an evasive aerial target.
category: defence
importance: 7
giscus_comments: true
related_posts: false
related_publications: false
tabs: true
github: https://github.com/Dhruvacube/vedic
img: /assets/img/products/dronedogfight.jpeg
toc:
  sidebar: left
_styles: >
  .vedic-kpis {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(155px, 1fr));
    gap: 0.85rem;
    margin: 1.4rem 0 1.8rem 0;
  }
  .vedic-kpi-card {
    background: var(--global-card-bg-color);
    border: 1px solid var(--global-divider-color);
    border-top: 3px solid var(--global-theme-color);
    border-radius: 6px;
    padding: 0.85rem 1rem;
  }
  .vedic-kpi-value {
    font-size: 1.5rem;
    font-weight: 700;
    line-height: 1.2;
    color: var(--global-theme-color);
    margin-bottom: 0.25rem;
  }
  .vedic-kpi-label {
    font-size: 0.8rem;
    line-height: 1.35;
    color: var(--global-text-color-light);
    text-align: left;
  }
  .vedic-meta-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
    margin: 0.5rem 0 1.25rem 0;
  }
  .vedic-pill {
    display: inline-block;
    font-size: 0.76rem;
    font-weight: 600;
    letter-spacing: 0.02em;
    padding: 0.25rem 0.65rem;
    border-radius: 999px;
    border: 1px solid var(--global-divider-color);
    background: var(--global-card-bg-color);
    color: var(--global-text-color);
  }
  .vedic-pill-accent {
    border-color: var(--global-theme-color);
    color: var(--global-theme-color);
  }
  a.vedic-pill:hover {
    border-color: var(--global-theme-color);
    color: var(--global-theme-color);
    text-decoration: none;
  }
  #vedic_edition.tab {
    border-bottom: 2px solid var(--global-divider-color);
    margin-bottom: 1.6rem;
    margin-top: 0.75rem;
  }
  #vedic_edition.tab > li > a {
    font-size: 0.82rem;
    font-weight: 600;
    letter-spacing: 0.03em;
    padding: 10px 18px;
    border-bottom: 3px solid transparent;
    margin-bottom: -2px;
  }
  #vedic_edition.tab > li.active > a {
    color: var(--global-theme-color);
    border-bottom-color: var(--global-theme-color);
  }
  .post article blockquote {
    font-size: 0.96rem;
    background: var(--global-card-bg-color);
    border-left: 4px solid var(--global-theme-color);
    border-radius: 0 6px 6px 0;
    padding: 0.85rem 1.15rem;
    margin: 1.25rem 0;
  }
  .vedic-table-wrap {
    width: 100%;
    overflow-x: auto;
    margin: 1.2rem 0 1.5rem 0;
  }
  .post article table {
    width: 100%;
    border-collapse: collapse;
    margin: 0.5rem 0;
  }
  .post article table th,
  .post article table td {
    font-size: 0.86rem;
    padding: 0.5rem 0.65rem;
    border-bottom: 1px solid var(--global-divider-color);
    vertical-align: top;
  }
  .post article table thead th {
    border-bottom: 2px solid var(--global-divider-color);
    font-weight: 700;
    white-space: nowrap;
  }
---

Autonomous mid-air capture of non-cooperative, maneuvering micro aerial vehicles (MAVs) by an agile multirotor pursuer is fundamentally different from classical missile interception. Rotorcraft-versus-rotorcraft engagements operate at fractional speed ratios ($$\nu = \lVert v_t \rVert / v_{\max} \in [0.4, 0.9]$$), underactuated $$\mathrm{SE}(3)$$ tilt-to-translate lag, noisy range-dependent onboard sensors, and transport latency — regimes where Proportional Navigation saturates bank limits and Pure Pursuit degenerates into tail chases.

Developed at [Creative Net](https://thecreativenet.in), **VEDIC** (_Velocity-Extended Dynamic Interceptor Control_) began as a kinematic velocity-pursuit architecture published at [**IEEE SPACE 2026**](https://ieeexplore.ieee.org/document/11741958) (DOI: [`10.1109/SPACE70111.2026.11741958`](https://doi.org/10.1109/SPACE70111.2026.11741958), hereafter **VEDIC-C**) and has now been substantially upgraded into **VEDIC-X** — an estimation-coupled predictive guidance and terminal control framework submitted to _IEEE Transactions on Aerospace and Electronic Systems (TAES)_.

<div class="vedic-meta-bar">
  <a class="vedic-pill vedic-pill-accent" href="https://github.com/Dhruvacube/vedic" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i>&nbsp; GitHub · Dhruvacube/vedic</a>
  <a class="vedic-pill" href="https://ieeexplore.ieee.org/document/11741958" target="_blank" rel="noopener">VEDIC v1 · IEEE Xplore (#11741958)</a>
  <a class="vedic-pill" href="https://doi.org/10.1109/SPACE70111.2026.11741958" target="_blank" rel="noopener">DOI: 10.1109/SPACE70111.2026.11741958</a>
</div>

<div class="vedic-kpis">
  <div class="vedic-kpi-card">
    <div class="vedic-kpi-value">95.9%</div>
    <div class="vedic-kpi-label">Overall sub-meter capture (R<sub>cap</sub> = 1.0 m) across 15,000 Monte Carlo runs</div>
  </div>
  <div class="vedic-kpi-card">
    <div class="vedic-kpi-value">96.2%</div>
    <div class="vedic-kpi-label">Capture rate against adversarial reactive terminal break-turns (vs. 33.4% APN)</div>
  </div>
  <div class="vedic-kpi-card">
    <div class="vedic-kpi-value">1.73 m</div>
    <div class="vedic-kpi-label">Median closest approach on full 12-state SE(3) 6-DOF quadrotor dynamics</div>
  </div>
  <div class="vedic-kpi-card">
    <div class="vedic-kpi-value">&lt; 140 FLOPs</div>
    <div class="vedic-kpi-label">Strict O(1) per-cycle cost — zero matrix inversions, zero loops, C/C++ autocode ready</div>
  </div>
</div>

Use the tabs below to explore the upgraded **VEDIC-X** journal formulation, compare **V1 vs. V2** side by side, or read the preserved **VEDIC-C (IEEE SPACE 2026)** conference write-up.

{% tabs vedic_edition %}

{% tab vedic_edition VEDIC-X (Extended TAES Research) %}

<div class="vedic-meta-bar">
  <span class="vedic-pill vedic-pill-accent">VEDIC-X · Upgraded Framework</span>
  <span class="vedic-pill">IEEE Trans. Aerospace &amp; Electronic Systems (Special Section on IEEE SPACE 2026)</span>
  <a class="vedic-pill" href="https://github.com/Dhruvacube/vedic" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i>&nbsp; Dhruvacube/vedic</a>
</div>

## Why VEDIC-C needed an upgrade: three post-conference pathologies

The preliminary conference controller (**VEDIC-C**) succeeded in deterministic 3-DOF test cases evaluated at a generous 10 m proximity threshold. However, formal mathematical analysis and post-conference 12-state 6-DOF flight logs (`flight_logs/mission_202607*`, mean sensor detection rate 92.4%, closest-approach scatter 3.02–12.96 m) exposed three fundamental failure modes when operating at physical sub-meter capture radii ($$R_{\mathrm{cap}} \le 1.0\text{ m}$$) across arbitrary $$360^\circ$$ encounter geometries:

### 1. Fixed-point TTI truncation bias (Proposition 1)

Approximating time-to-intercept via a single fixed-point step $$\Phi_L(\tau) = \lVert r + L v_t \tau \rVert_2 / v_{\max}$$ exhibits a sharp global Lipschitz contraction modulus $$\kappa = L \nu$$. Along retreating trajectories ($$v_t = \nu v_{\max}\hat{r}$$), one-step iteration underestimates the true constant-velocity intercept time $$\tau^\star = R / [v_{\max}(1 - \nu)]$$ by the exact relative fraction:

$$
\frac{\lvert \tau_1 - \tau^\star \rvert}{\tau^\star} = \bigl\lvert (L - 1)\nu - L\nu^2 \bigr\rvert
$$

With $$L = 1.05$$, this already produces a **47.9% TTI underestimate at $$\nu = 0.70$$** (severe under-leading against fast evaders) while introducing a 5% steady bias at low $$\nu$$ and ignoring correlated target acceleration.

### 2. High-aspect full-velocity blending singularity (Proposition 2)

Inside the terminal window $$\tau \le \tau_{\mathrm{crit}}$$, VEDIC-C linearly blended lead pursuit $$v_{\mathrm{dir}}$$ with the _full_ target velocity vector $$\hat{v}_t$$ via $$v_{\mathrm{blend}}^{\mathrm{C}}(\gamma) = (1 - \gamma)v_{\mathrm{dir}} + \gamma \hat{v}_t$$. Whenever the encounter lies in an opposing or oblique hemisphere ($$\hat{r}^\top v_t < 0$$):

- In a collinear head-on pass ($$v_t = -\nu v_{\max}\hat{r}$$), $$v_{\mathrm{blend}}^{\mathrm{C}}(\gamma^\star) = 0$$ at $$\gamma^\star = \frac{1}{1+\nu} \in (\tfrac{1}{2}, 1)$$, triggering an **instantaneous $$180^\circ$$ command reversal**.
- Across any geometry, as $$\gamma \to 1^-$$ under ideal velocity tracking, the instantaneous slant-range rate becomes:

$$
\dot{R}\Big|_{\gamma = 1} = \bigl(\lVert v_t \rVert_2 - v_{\max}\bigr)\bigl(\hat{r}^\top \hat{v}_t\bigr)
$$

Because $$\lVert v_t \rVert_2 < v_{\max}$$, $$\dot{R} > 0$$ (**active range opening!**) whenever $$\hat{r}^\top \hat{v}_t < 0$$, and $$\dot{R} = 0$$ (stalled closure) whenever $$\hat{v}_t \perp \hat{r}$$.

> **The Kalman paradox in VEDIC-C:** Proposition 2 explains a striking empirical anomaly in our benchmark — pairing the conference guidance law with a _cleaner_ Kalman velocity estimate (`VEDIC-C (CV-KF)`) actually _lowers_ capture rate from 37.3% to 30.1% compared to noisy finite differencing. Smoother $$\hat{v}_t$$ drives the pursuer more coherently into the repulsive $$\dot{R} > 0$$ turn-away regime!

### 3. Finite-difference noise amplification and transport latency

Exponential moving-average (EMA) differentiation of noisy position measurements amplifies variance by $$2\sigma_k^2 / T_s^2$$, fails to estimate target acceleration $$\hat{a}_t$$, and lags behind true target state by $$\Delta_{\mathrm{lat}} + \tau_{\mathrm{EMA}}$$. At $$\lVert v_t \rVert = 12\text{ m/s}$$ and $$\Delta_{\mathrm{lat}} = 80\text{ ms}$$, uncompensated spatial lag $$v_t \Delta_{\mathrm{lat}} \approx 0.96\text{ m}$$ nearly equals the entire 1.0 m capture radius.

**VEDIC-X** resolves all three pathologies from first principles while preserving strict $$\mathcal{O}(1)$$ embedded execution complexity.

## Engagement kinematics and 12-state SE(3) multirotor plant

In a local North-East-Down (NED) inertial frame $$\mathcal{F}_I$$ ($$e_3 = [0, 0, 1]^\top$$, altitude $$h = -p_z$$), define relative position $$r \triangleq p_t - p_b$$, slant range $$R \triangleq \lVert r \rVert_2$$, unit line-of-sight (LOS) vector $$\hat{r} \triangleq r / R$$, and orthogonal LOS projectors:

$$
P_\perp(\hat{r}) \triangleq I_3 - \hat{r}\hat{r}^\top, \qquad P_\parallel(\hat{r}) \triangleq \hat{r}\hat{r}^\top
$$

Any vector $$w \in \mathbb{R}^3$$ decomposes uniquely into radial scalar $$w_\parallel = \hat{r}^\top w$$ and transverse component $$w_\perp = P_\perp(\hat{r})w \in \hat{r}^\perp$$, yielding the exact 3-D spherical-polar engagement kinematics:

$$
\dot{R} = v_{t,\parallel} - v_{b,\parallel}, \qquad \dot{\hat{r}} = \frac{v_{t,\perp} - v_{b,\perp}}{R}, \qquad \omega_{\mathrm{LOS}} = \frac{r \times (v_t - v_b)}{R^2}
$$

For an X-configuration quadrotor of mass $$m$$, thrust ceiling $$T_{\max} = 4 f_{\max}$$, bank/tilt limit $$\theta_{\lim} = \min\{\theta_{\max}, \arccos(mg / T_{\max})\}$$, and combined quadratic-plus-parasitic rotor drag $$F_{\mathrm{drag}}(v_b) = -\bigl(\tfrac{1}{2}\rho C_d A_{\mathrm{ref}}\lVert v_b \rVert_2 + c_p m\bigr)v_b$$, horizontal force balance $$F_{h,\max} = mg\tan\theta_{\lim}$$ yields the exact closed-form physical speed ceiling:

$$
v_{\max} = \frac{-c_p m + \sqrt{(c_p m)^2 + 2\rho C_d A_{\mathrm{ref}} m g \tan\theta_{\lim}}}{\rho C_d A_{\mathrm{ref}}}
$$

which recovers the conference drag ceiling $$\sqrt{2mg\tan\theta_{\lim}/(\rho C_d A_{\mathrm{ref}})}$$ as $$c_p \to 0$$ and caps lateral acceleration at $$a_{\max} = g\tan\theta_{\lim}$$. VEDIC-X is synthesized against the two-pole saturated inner velocity-acceleration cascade ($$\tau_v$$ velocity tracking time constant, $$\tau_a$$ attitude/motor lag) and validated directly on the full **12-state $$\mathrm{SE}(3)$$ rigid-body equations** with $$4 \times 4$$ X-frame motor mixing, first-order ESC/rotor lag $$\tau_{\mathrm{mot}}\dot{f}_i = f_{i,\mathrm{cmd}} - f_i$$, and cascaded roll/pitch/yaw/altitude PID loops.

## Pillar 1 — Closed-form Apollonius–Singer intercept prediction

Instead of fixed-point iteration, **Theorem 1** solves the exact constant-velocity Apollonius collision condition $$\lVert r + v_t \tau \rVert_2 = v_{\max}\tau$$ in closed form and augments it with a bounded Gauss–Markov (Singer) maneuver displacement model.

For any $$R > 0$$ and $$\lVert v_t \rVert_2 < v_{\max}$$, squaring the collision condition yields a quadratic with strictly positive discriminant across every aspect angle $$\theta \in [0, \pi]$$ and a unique positive root:

$$
\tau_{\mathrm{apo}}(r, v_t) = \frac{r^\top v_t + \sqrt{(r^\top v_t)^2 + \bigl(v_{\max}^2 - \lVert v_t \rVert_2^2\bigr)\lVert r \rVert_2^2}}{v_{\max}^2 - \lVert v_t \rVert_2^2}
$$

Modeling target acceleration as a zero-mean Singer process $$\dot{a}_t(s) = -\frac{1}{\tau_m}a_t(s) + w_a(s)$$ with maneuver correlation time $$\tau_m > 0$$ and current acceleration estimate $$\hat{a}_t$$, double integration of $$\mathbb{E}[a_t(s) \mid \hat{a}_t] = \hat{a}_t e^{-s/\tau_m}$$ gives the expected target position at horizon $$\tau$$:

$$
\mathbb{E}[p_t(\tau)] = p_t + v_t \tau + \psi_{\tau_m}(\tau)\hat{a}_t, \qquad \psi_{\tau_m}(\tau) \triangleq \tau_m^2\left(e^{-\tau/\tau_m} - 1 + \frac{\tau}{\tau_m}\right)
$$

> **Why Singer displacement beats naive $$\tfrac{1}{2}\hat{a}_t\tau^2$$ extrapolation:** At long range ($$R = 120\text{ m}$$, $$\tau \approx 10\text{ s}$$) against a turning drone with $$\lVert \hat{a}_t \rVert = 5\text{ m/s}^2$$, naive constant-acceleration extrapolation projects a $$\tfrac{1}{2}\lVert \hat{a}_t \rVert\tau^2 = 250\text{ m}$$ displacement — an absurd aim point for an evader whose velocity vector rotates boundedly. By contrast, $$\psi_{\tau_m}(\tau) = \tfrac{1}{2}\tau^2 - \frac{\tau^3}{6\tau_m} + \mathcal{O}(\tau^4)$$ recovers exact $$\tfrac{1}{2}\hat{a}_t\tau^2$$ acceleration lead in the terminal second ($$\tau \ll \tau_m$$) while growing only **linearly** ($$\sim \tau_m \hat{a}_t \tau$$) at long range.

Evaluating $$\tau_0 = \tau_{\mathrm{apo}}(r, \hat{v}_t)$$ (with smooth fallback to $$\lVert r \rVert_2 / v_{\max}$$ if transient noise yields $$\lVert \hat{v}_t \rVert_2 \ge v_{\max}$$), VEDIC-X computes $$p_{\mathrm{pred},0} = \hat{p}_t + \hat{v}_t\tau_0 + \psi_{\tau_m}(\tau_0)\hat{a}_t$$, refines the horizon once via $$\tau = \lVert p_{\mathrm{pred},0} - p_b \rVert_2 / v_{\max}$$, and forms the far-field pursuit command:

$$
p^\star = \hat{p}_t + \hat{v}_t \tau + \psi_{\tau_m}(\tau)\hat{a}_t, \qquad v_{\mathrm{far}} = v_{\max}\frac{p^\star - p_b}{\lVert p^\star - p_b \rVert_2}
$$

## Pillar 2 — Singularity-free LOS-orthogonal terminal control and ISS stability

The physical objective of terminal corridor denial is **not** to match the target's radial velocity $$v_{t,\parallel}$$ (which opposes $$v_{b,\parallel}$$ in a head-on intercept), but to **null the LOS rotation rate** $$\dot{\hat{r}} = (v_{t,\perp} - v_{b,\perp}) / R$$ (parallel navigation) while driving $$\dot{R}$$ as negative as the airframe speed ceiling permits.

To pre-compensate inner velocity-loop phase lag $$\tau_v$$ during sustained target turns, VEDIC-X projects the lag-compensated effective target velocity onto $$\hat{r}^\perp$$, caps transverse speed allocation at $$\eta v_{\max}$$ ($$\eta = 0.95 \in (\nu, 1)$$) to guarantee a strict radial closing reserve, and assigns the exact Pythagorean complement strictly along $$+\hat{r}$$:

$$
v_{t,\mathrm{eff}} \triangleq \hat{v}_t + \tau_v \hat{a}_t, \qquad v_{\perp,\mathrm{raw}} \triangleq P_\perp(\hat{r})v_{t,\mathrm{eff}} = v_{t,\mathrm{eff}} - \bigl(\hat{r}^\top v_{t,\mathrm{eff}}\bigr)\hat{r}
$$

$$
v_{\perp,\mathrm{cmd}} = v_{\perp,\mathrm{raw}} \cdot \min\!\left(1,\, \frac{\eta v_{\max}}{\max(\lVert v_{\perp,\mathrm{raw}} \rVert_2, \epsilon)}\right), \qquad v_{\parallel,\mathrm{cmd}} = \sqrt{v_{\max}^2 - \lVert v_{\perp,\mathrm{cmd}} \rVert_2^2} \ge v_{\max}\sqrt{1 - \eta^2} > 0
$$

$$
v_{\mathrm{term}} = v_{\perp,\mathrm{cmd}} + v_{\parallel,\mathrm{cmd}}\,\hat{r}
$$

Because both $$\hat{r}^\top v_{\mathrm{far}} > 0$$ and $$\hat{r}^\top v_{\mathrm{term}} = v_{\parallel,\mathrm{cmd}} > 0$$ lie strictly in the open forward LOS half-space across all $$360^\circ$$ aspects, blending them over $$\gamma(\tau) = \mathrm{clip}(1 - \tau / \tau_{\mathrm{crit}}, 0, 1)$$,

$$
v_{\mathrm{cmd}} = v_{\max}\frac{(1 - \gamma(\tau))v_{\mathrm{far}} + \gamma(\tau)v_{\mathrm{term}}}{\bigl\lVert (1 - \gamma(\tau))v_{\mathrm{far}} + \gamma(\tau)v_{\mathrm{term}} \bigr\rVert_2}
$$

is $$C^0$$-continuous, strictly non-degenerate (denominator never vanishes), and completely free of the Proposition 2 singularity. Outside $$\tau > \tau_{\mathrm{crit}}$$, tactical energy-floor protection clamps $$v_{\mathrm{cmd},z} \leftarrow \min(0, v_{\mathrm{cmd},z})$$ against fast diving evaders ($$\lVert \hat{v}_t \rVert_2 / v_{\max} > 0.85$$ when $$-p_{b,z} < h_{\mathrm{tac}}$$), releasing the clamp inside $$\tau \le \tau_{\mathrm{crit}}$$ for unobstructed 3-D terminal capture.

### Coupled finite-time closure and transverse ISS (Theorem 2)

Moving beyond the frozen-boundary, zero-acceleration analysis of [1], **Theorem 2** establishes rigorous coupled stability under first-order inner-loop lag $$\tau_v \dot{v}_b = v_{\mathrm{term}} - v_b$$ and bounded target jerk $$\lVert j_t(t) \rVert_2 \le j_{t,\max}$$:

**1. Transverse Input-to-State Stability (ISS):** On $$\tilde{e}_\perp \triangleq P_\perp(\hat{r})(v_b - v_t - \tau_v a_t)$$, the Lyapunov candidate $$V(\tilde{e}_\perp) = \tfrac{1}{2}\lVert \tilde{e}_\perp \rVert_2^2$$ satisfies $$\dot{V} \le -\frac{1}{\tau_v}\lVert \tilde{e}_\perp \rVert_2^2 + \tau_v \lVert \tilde{e}_\perp \rVert_2 \lVert j_t \rVert_2$$, yielding the ultimate tracking bound:

$$
\limsup_{t \to \infty} \bigl\lVert v_{b,\perp}(t) - v_{t,\perp}(t) - \tau_v a_{t,\perp}(t) \bigr\rVert_2 \le \tau_v^2 j_{t,\max}
$$

For any constant-acceleration turn ($$j_t \equiv 0$$), the feedforward term $$\tau_v a_t$$ drives $$v_{b,\perp}(t) \to v_{t,\perp}(t)$$ exponentially at rate $$1/\tau_v$$ with **zero steady-state lag error** ($$\tau_v \dot{e}_\perp = -e_\perp$$).

**2. Guaranteed finite-time range closure:** Whenever radial velocity tracking error $$\lvert v_{b,\parallel} - v_{\parallel,\mathrm{cmd}} \rvert \le \delta_\parallel$$ satisfies $$c_{\min} \triangleq v_{\max}(\sqrt{1 - \eta^2} - \nu) - \delta_\parallel > 0$$, slant range decreases strictly monotonically ($$\dot{R}(t) \le -c_{\min} < 0$$), guaranteeing capture $$R(t_c) \le R_{\mathrm{cap}}$$ in finite time:

$$
t_c - t_0 \le \frac{R(t_0) - R_{\mathrm{cap}}}{c_{\min}}
$$

## Pillar 3 — Latency-compensated CA-KF and O(1) embedded cycle

Onboard relative sensors (mmWave radar, 3-D LiDAR, or stereo/CNN vision) deliver discrete position measurements $$z_k = p_t(t_k - \Delta_{\mathrm{lat}}) + \nu_k$$ at period $$T_s = 1/f_g$$ corrupted by range-growing noise $$\sigma_k = \sigma_0 + \sigma_1 \lVert p_t(t_k - \Delta_{\mathrm{lat}}) - p_b(t_k) \rVert_2$$, processing delay $$\Delta_{\mathrm{lat}}$$, and Bernoulli packet dropouts ($$b_k \sim \mathrm{Bernoulli}(1 - p_{\mathrm{drop}})$$).

To achieve minimum-variance state estimation with negligible microcontroller overhead, VEDIC-X runs **three decoupled Constant-Acceleration Kalman Filters (CA-KF)** sharing a single $$3 \times 3$$ covariance matrix $$P_k \in \mathbb{R}^{3 \times 3}$$ over stacked delayed states $$X_k = [p_{t,\mathrm{del}}, v_{t,\mathrm{del}}, a_{t,\mathrm{del}}] \in \mathbb{R}^{3 \times 3}$$ under exact continuous-time white-jerk process covariance $$Q_{\mathrm{CA}}(q_{\mathrm{CA}}, T_s)$$:

- **Inversion-free rank-1 update:** With observation row $$H = [1, 0, 0]$$, a valid return ($$b_k = 1$$) updates all three axes simultaneously using scalar innovation variance $$S_k = P_{k \mid k-1}^{(1,1)} + \hat{\sigma}_k^2$$ — requiring **zero matrix inversions**. During missed detections ($$b_k = 0$$), the filter coasts via $$(X_k, P_k) = (X_{k \mid k-1}, P_{k \mid k-1})$$.
- **Exact transport-delay forward propagation:** Before invoking guidance, the delayed posterior state is propagated forward across $$\Delta_{\mathrm{lat}}$$:

$$
\hat{p}_t = \hat{p}_{t,\mathrm{del}} + \hat{v}_{t,\mathrm{del}}\Delta_{\mathrm{lat}} + \tfrac{1}{2}\hat{a}_{t,\mathrm{del}}\Delta_{\mathrm{lat}}^2, \qquad \hat{v}_t = \hat{v}_{t,\mathrm{del}} + \hat{a}_{t,\mathrm{del}}\Delta_{\mathrm{lat}}, \qquad \hat{a}_t = \hat{a}_{t,\mathrm{del}}
$$

Across 300 weaving trajectories with $$\Delta_{\mathrm{lat}} = 80\text{ ms}$$ and 5% dropouts, this cuts 3-D position RMSE by **more than 55%** (from 2.6–3.9 m under `FD + EMA` down to $$\approx 1.35\text{ m}$$, matching the raw sensor noise floor $$\sigma(R)$$) and cuts 3-D velocity RMSE by **65%** (down from 8.5–13.0 m/s) while supplying real-time $$\hat{a}_t$$. The entire estimation-plus-guidance cycle executes in **fewer than 140 scalar floating-point operations** with zero dynamic memory allocation and zero iterative loops, preserving direct Simulink Coder C/C++ autocode compatibility:

```text
Algorithm 1: VEDIC-X Estimation-Coupled Guidance Cycle (O(1), < 140 scalar FLOPs)
Input:  Pursuer (p_b, v_b), delayed sensor return (z_k, b_k), step T_s, latency Delta_lat,
        params (v_max, tau_v, tau_m, tau_crit, eta = 0.95, h_min, h_tac)
Output: Inertial velocity reference v_cmd in R^3

// 1. Decoupled CA-KF Update & Transport-Delay Propagation
X_{k|k-1} <- F_CA * X_{k-1};   P_{k|k-1} <- F_CA * P_{k-1} * F_CA^T + Q_CA
if b_k == 1 then
    sigma_k <- sigma_0 + sigma_1 * ||z_k - p_b||_2
    S_k     <- P_{k|k-1}^{(1,1)} + sigma_k^2;   K_k <- P_{k|k-1} * H^T / S_k
    X_k     <- X_{k|k-1} + (z_k - X_{k|k-1} * H^T) * K_k^T
    P_k     <- (I_3 - K_k * H) * P_{k|k-1}
else
    (X_k, P_k) <- (X_{k|k-1}, P_{k|k-1})                       // Dropout coasting
(p_hat_t, v_hat_t, a_hat_t) <- PropagateDelay(X_k, Delta_lat)  // Eq. (35)

// 2. Closed-Form Apollonius-Singer Prediction
r     <- p_hat_t - p_b;   R <- ||r||_2;   r_hat <- r / max(R, eps)
tau_0 <- tau_apo(r, v_hat_t)                                   // Exact quadratic root
p_0   <- p_hat_t + v_hat_t * tau_0 + psi_{tau_m}(tau_0) * a_hat_t
tau   <- ||p_0 - p_b||_2 / v_max
p*    <- p_hat_t + v_hat_t * tau   + psi_{tau_m}(tau)   * a_hat_t
v_far <- v_max * (p* - p_b) / ||p* - p_b||_2

// 3. Singularity-Free LOS-Orthogonal Terminal Control
if tau < tau_crit then
    gamma        <- (tau_crit - tau) / tau_crit
    v_{t,eff}    <- v_hat_t + tau_v * a_hat_t
    v_{perp,raw} <- (I_3 - r_hat * r_hat^T) * v_{t,eff}
    v_{perp,cmd} <- v_{perp,raw} * min(1, eta * v_max / max(||v_{perp,raw}||_2, eps))
    v_{par,cmd}  <- sqrt(v_max^2 - ||v_{perp,cmd}||_2^2)
    v_term       <- v_{perp,cmd} + v_{par,cmd} * r_hat
    v_cmd        <- v_max * ((1 - gamma)*v_far + gamma*v_term) / ||(1 - gamma)*v_far + gamma*v_term||_2
else
    v_cmd <- v_far
    if ||v_hat_t||_2 / v_max > 0.85 and p_{b,z} > -h_tac then
        v_{cmd,z} <- min(0, v_{cmd,z})                         // Tactical energy reserve
return v_cmd
```

## Experimental evaluation: 23,000+ Monte Carlo and 12-state SE(3) 6-DOF trials

We benchmarked VEDIC-X using common random numbers against **Pure Pursuit (CV-KF)**, **PN ($$N=4$$, CV-KF)**, **APN ($$N=4$$, CA-KF)**, **VEDIC-C (FD-EMA)** [SPACE 2026], and **VEDIC-C (CV-KF)**. Nominal physical parameters model an agile 1.5 kg interceptor ($$v_{\max} = 20.0\text{ m/s}$$, $$v_{z,\max} = 8.0\text{ m/s}$$, $$\theta_{\lim} = 45^\circ$$, $$a_{\max} = 9.81\text{ m/s}^2$$, $$\tau_v = 0.35\text{ s}$$, $$\tau_a = 0.12\text{ s}$$, $$f_g = 20\text{ Hz}$$, $$\Delta_{\mathrm{lat}} = 80\text{ ms}$$, $$p_{\mathrm{drop}} = 5\%$$) pursuing evaders at $$\nu = 0.60$$ ($$12\text{ m/s}$$, $$a_{t,\max} = 6.0\text{ m/s}^2$$) uniformly sampled across all $$360^\circ$$ encounter aspects at a strict **$$R_{\mathrm{cap}} = 1.0\text{ m}$$** continuous-time capture radius across five evasive target classes: _Straight (with 3-D vertical weave)_, _Sustained Turn_, _Sinusoidal Weave_, _Poisson Bang-Bang Jink_, and _Adversarial Reactive Break-Turn_.

### Main 15,000-trial Monte Carlo benchmark (2,500 trials per law)

| Guidance & Estimator         | Straight (%) | Turn (%) | Weave (%) | Jink (%) | Break (%) | Overall $$P_{\mathrm{cap}}$$ (%) | Med. $$d_{\mathrm{fp}}$$ (m) | P90 $$d_{\mathrm{fp}}$$ (m) | Med. $$t_c$$ (s) | Med. Effort ($$\text{m}^2/\text{s}^3$$) |
| ---------------------------- | ------------ | -------- | --------- | -------- | --------- | -------------------------------- | ---------------------------- | --------------------------- | ---------------- | --------------------------------------- |
| Pure Pursuit (CV-KF)         | 99.8         | 61.8     | 69.0      | 62.2     | 0.0       | 58.6                             | 4.37                         | 11.63                       | 14.86            | 1661                                    |
| PN, $$N = 4$$ (CV-KF)        | 95.6         | 38.8     | 64.6      | 33.6     | 13.6      | 49.2                             | 1.03                         | 6.89                        | 8.80             | 331                                     |
| APN, $$N = 4$$ (CA-KF)       | 89.0         | 42.8     | 43.8      | 25.2     | 33.4      | 46.8                             | 1.09                         | 5.77                        | 8.62             | 838                                     |
| VEDIC-C (FD-EMA) [SPACE '26] | 77.8         | 9.0      | 41.2      | 50.8     | 7.8       | 37.3                             | 1.98                         | 5.40                        | 11.87            | 2162                                    |
| VEDIC-C (CV-KF)              | 44.4         | 11.4     | 34.4      | 52.4     | 8.0       | 30.1                             | 2.69                         | 5.08                        | 12.90            | 2683                                    |
| **VEDIC-X (Proposed)**       | **100.0**    | **91.0** | **97.4**  | **95.0** | **96.2**  | **95.9**                         | **0.89**                     | **2.78**                    | **12.38**        | **784**                                 |

Key takeaways from the 15,000-run benchmark:

- **Dominant capture across every maneuver class:** VEDIC-X achieves **95.9% overall sub-meter capture** (95% Wilson CI: $$[95.1\%, 96.6\%]$$), outperforming PP (58.6%), PN (49.2%), APN (46.8%), and VEDIC-C (37.3%). Against adversarial reactive break-turns — where PP collapses to 0.0%, PN to 13.6%, APN to 33.4%, and VEDIC-C to 7.8% — VEDIC-X sustains **96.2%** capture.
- **Tightest first-pass accuracy + multi-pass recovery at 64% lower effort:** When missile-style PN/APN miss on their high-closing-speed pass, lateral saturation prevents turnaround within 40 s. VEDIC-X achieves the tightest first-pass miss distribution (median $$d_{\mathrm{fp}} = 0.89\text{ m}$$, P90 $$2.78\text{ m}$$) _and_ rapidly re-establishes an Apollonius collision triangle if a violent Poisson jink perturbs the first pass, while expending **64% less median control effort** than VEDIC-C (`784` vs. `2162` $$\text{m}^2/\text{s}^3$$).

### Parametric robustness across off-nominal envelopes

- **Target-to-pursuer speed ratio $$\nu \in [0.40, 0.88]$$:** As $$\nu$$ rises toward 0.80, PN and APN drop below 20% capture due to insufficient lateral load-factor margin. VEDIC-X sustains **$$> 80\%\text{–}95\%$$ capture** across $$\nu \in [0.40, 0.75]$$ and still captures nearly half of maneuvering evaders even at near-parity speed $$\nu = 0.88$$ ($$17.6\text{ m/s}$$ target vs. $$20.0\text{ m/s}$$ pursuer).
- **Sensor transport latency $$\Delta_{\mathrm{lat}} \in [0, 200]\text{ ms}$$:** At 200 ms delay ($$4\times$$ the guidance sample period), uncompensated PN and APN lose over half their effectiveness ($$42\% \to 18\text{–}24\%$$), whereas CA-KF delay propagation keeps VEDIC-X **above 92%** across the entire $$[0, 200]\text{ ms}$$ span.
- **Inner-loop velocity lag $$\tau_v \in [0.15, 0.80]\text{ s}$$:** Confirming Theorem 2, $$\tau_v \hat{a}_t$$ lag feedforward preserves **$$> 93\%$$ capture** across more than a fivefold variation in airframe response time.

### Component-wise ablation study (1,000 maneuvering trials)

| Variant                                        | Overall $$P_{\mathrm{cap}}$$ (%) | 1st-Pass Hit (%) | Med. $$d_{\mathrm{fp}}$$ (m) | P90 $$d_{\mathrm{fp}}$$ (m) | Med. Effort ($$\text{m}^2/\text{s}^3$$) |
| ---------------------------------------------- | -------------------------------- | ---------------- | ---------------------------- | --------------------------- | --------------------------------------- |
| **VEDIC-X (Full)**                             | **95.1**                         | **47.9**         | **1.04**                     | **2.72**                    | **907**                                 |
| w/o Singer accel. (CV-KF)                      | 94.5                             | 35.6             | 1.41                         | 4.65                        | 783                                     |
| w/o Apollonius TTI (1-FP)                      | 95.2                             | 44.1             | 1.17                         | 3.05                        | 956                                     |
| w/o Terminal phase ($$\gamma \equiv 0$$)       | 94.8                             | 47.5             | 1.04                         | 2.71                        | 924                                     |
| Conf. full-vel. blend (Eq. 20)                 | 42.2                             | 20.2             | 2.08                         | 4.23                        | 2935                                    |
| w/o Lag feedforward ($$\tau_v \hat{a}_t = 0$$) | 94.5                             | 46.8             | 1.07                         | 2.76                        | 940                                     |
| w/o Latency comp. ($$\Delta_{\mathrm{lat}}$$)  | 98.9                             | 44.6             | 1.10                         | 2.57                        | 919                                     |

Reverting LOS-orthogonal terminal control back to the conference full-velocity blend triggers the single largest collapse — dropping overall capture from **95.1% to 42.2%** and more than tripling control effort (`2935` vs. `907`). Removing Singer maneuver displacement or exact Apollonius TTI degrades first-pass hit accuracy (`47.9%` $$\to$$ `35.6%` and `44.1%`) and inflates median first-pass miss distance (`1.04 m` $$\to$$ `1.41 m` and `1.17 m`).

### Full 12-state SE(3) 6-DOF rigid-body quadrotor validation (300 flights)

To directly test actuator bandwidth, non-small-angle Euler kinematics, individual rotor saturation ($$f_{\max} = 8.0\text{ N}$$ per motor, $$\eta_{\mathrm{TW}} = 2.17$$), ESC spin-up lag ($$\tau_{\mathrm{mot}} = 0.05\text{ s}$$), and quadratic + parasitic drag ($$C_d = 0.47$$, $$A_{\mathrm{ref}} = 0.04\text{ m}^2$$, $$c_p = 0.02\text{ s}^{-1}$$), we ran 75 randomized all-aspect 6-DOF flights per guidance law across all five evader classes:

| Guidance Law             | $$P(R_{\min} \le 1.5\text{ m})$$ (%) | $$P(R_{\min} \le 2.5\text{ m})$$ (%) | Median $$R_{\min}$$ (m) | P90 $$R_{\min}$$ (m) |
| ------------------------ | ------------------------------------ | ------------------------------------ | ----------------------- | -------------------- |
| PN, $$N = 4$$ (CV-KF)    | 0.0                                  | 0.0                                  | 22.38                   | 97.94                |
| APN, $$N = 4$$ (CA-KF)   | 0.0                                  | 1.3                                  | 25.61                   | 79.67                |
| VEDIC-C (FD) [SPACE '26] | 17.3                                 | 46.7                                 | 2.57                    | 4.13                 |
| **VEDIC-X (Proposed)**   | **40.0**                             | **78.7**                             | **1.73**                | **3.38**             |

VEDIC-X cuts median 6-DOF closest approach by **32.9%** relative to VEDIC-C (`1.73 m` vs. `2.57 m`) and outperforms PN (`22.38 m`) and APN (`25.61 m`) by over an order of magnitude, achieving **78.7% capture within a 2.5 m net-deployment envelope**.

## What comes next for VEDIC-X

- **Geometric $$\mathrm{SE}(3)$$ collective-thrust compensation:** The remaining gap between the 3-DOF cascade median (`0.89–1.04 m`) and 12-state 6-DOF median (`1.73 m`) stems primarily from uncompensated $$1/(\cos\phi\cos\theta)$$ vertical thrust coupling at $$45^\circ$$ tilt saturation — making geometric $$\mathrm{SE}(3)$$ thrust allocation a direct path to tighter sub-meter 6-DOF capture.
- **Outdoor PX4 Hardware-in-the-Loop (HIL) net-capture trials:** Deploying the autocoded Simulink C++ pipeline onto PX4 companion computers for live outdoor physical net-capture experiments.
- **Cooperative multi-pursuer task allocation:** Extending the closed-form Apollonius–Singer time-to-go metric to decentralized multi-interceptor target assignment.

{% endtab %}

{% tab vedic_edition V1 vs. V2 Upgrade Matrix %}

<div class="vedic-meta-bar">
  <span class="vedic-pill vedic-pill-accent">Architectural Evolution</span>
  <span class="vedic-pill">VEDIC-C (IEEE SPACE 2026) &rarr; VEDIC-X (IEEE TAES Extended)</span>
</div>

## How every conference limitation was resolved in VEDIC-X

In the original IEEE SPACE 2026 paper and post below, three open engineering bottlenecks were called out explicitly — noisy state estimation without Kalman filtering, unmodeled roll/pitch actuator bandwidth, and high-aspect terminal geometry. The table below maps how each subsystem evolved from **VEDIC-C** to **VEDIC-X**:

| Subsystem / Metric                  | VEDIC-C (IEEE SPACE 2026 Baseline)                                                   | VEDIC-X (Upgraded TAES Architecture)                                                                                                                      | Why It Matters                                                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Speed Ceiling $$v_{\max}$$**      | Quadratic drag balance only ($$c_p = 0$$)                                            | Exact quadratic + linear rotor-induced parasitic drag ($$c_p > 0$$) closed-form root                                                                      | Prevents command over-saturation against real rotor profile drag                                                   |
| **Time-to-Intercept (TTI)**         | 1-step fixed-point iteration $$\Phi_L(\tau)$$ with ad hoc over-lead $$L = 1.05$$     | Exact closed-form **Apollonius quadratic root** $$\tau_{\mathrm{apo}}(r, \hat{v}_t)$$ (Theorem 1)                                                         | Eliminates up to 47.9% TTI truncation bias at $$\nu = 0.70$$ and 5% steady bias                                    |
| **Maneuver Lead Prediction**        | Zero-acceleration straight-ray extrapolation ($$\hat{p}_t + \hat{v}_t \tau L$$)      | **Bounded Singer Gauss–Markov** acceleration displacement $$\psi_{\tau_m}(\tau)\hat{a}_t$$                                                                | Captures $$\tfrac{1}{2}\hat{a}_t\tau^2$$ short-range lead without quadratic long-range blow-up                     |
| **Terminal Corridor Control**       | Full-velocity vector blend $$(1-\gamma)v_{\mathrm{dir}} + \gamma\hat{v}_t$$          | **LOS-orthogonal decomposition** on $$\mathrm{span}(\hat{r}) \oplus \hat{r}^\perp$$ + lag feedforward $$\tau_v \hat{a}_t$$                                | Eliminates $$180^\circ$$ head-on reversal singularity and $$\dot{R} > 0$$ range divergence                         |
| **Stability Guarantees**            | Uncoupled lateral Lyapunov decay under frozen zero-acceleration target               | **Coupled finite-time range closure** + **Transverse ISS** under target jerk $$j_t$$ & lag $$\tau_v$$                                                     | Explicit terminal error bound $$\tau_v^2 j_{t,\max}$$ and zero lag for constant-$$a_t$$ turns                      |
| **Onboard State Estimator**         | First-order finite difference + EMA smoothing, zero delay compensation               | **Decoupled 3-state CA-KF** (range-scaled $$\sigma_k$$, 5% dropout coasting, exact $$\Delta_{\mathrm{lat}}$$ propagation)                                 | Cuts 3-D position RMSE by $$>55\%$$ and velocity RMSE by $$65\%$$; sustains $$>92\%$$ capture at 200 ms delay      |
| **Embedded Compute Cost**           | $$\mathcal{O}(1)$$ Simulink primitives                                               | **$$< 140$$ scalar FLOPs** ($$\mathcal{O}(1)$$, zero matrix inversions, zero loops)                                                                       | Drop-in compatible with 20–50 Hz Simulink Coder C/C++ PX4 companion deployment                                     |
| **Validation Fidelity**             | 5 deterministic 3-DOF profiles, $$10.0\text{ m}$$ kill radius, $$0\text{ ms}$$ delay | **23,000+ randomized $$360^\circ$$ Monte Carlo runs** at **$$R_{\mathrm{cap}} = 1.0\text{ m}$$** + **300 full 12-state $$\mathrm{SE}(3)$$ 6-DOF flights** | Strict continuous-time sub-meter physical capture verification under realistic drag, ESC lag, and motor saturation |
| **Sub-Meter All-Aspect Capture**    | 37.3% overall (7.8% vs. reactive break-turns)                                        | **95.9% overall** (**96.2%** vs. reactive break-turns)                                                                                                    | $$+58.6$$ percentage-point gain across all $$360^\circ$$ aspects with **64% lower control effort**                 |
| **12-State 6-DOF Closest Approach** | 2.57 m median (46.7% within 2.5 m)                                                   | **1.73 m median** (**78.7%** within 2.5 m net envelope)                                                                                                   | 32.9% tighter rigid-body miss distance under full X-frame motor mixing and PID attitude loops                      |

{% endtab %}

{% tab vedic_edition VEDIC-C (SPACE 2026 Original) %}

<div class="vedic-meta-bar">
  <span class="vedic-pill">Archived Original Post · July 2026</span>
  <a class="vedic-pill vedic-pill-accent" href="https://ieeexplore.ieee.org/document/11741958" target="_blank" rel="noopener">IEEE Xplore · Doc #11741958</a>
  <a class="vedic-pill" href="https://doi.org/10.1109/SPACE70111.2026.11741958" target="_blank" rel="noopener">DOI: 10.1109/SPACE70111.2026.11741958</a>
</div>

> **Archival Note:** Below is the complete original article and preliminary conference formulation (**VEDIC** / **VEDIC-C**) as published in _2026 IEEE Space, Aerospace and Defence Conference (SPACE)_ ([IEEE Xplore](https://ieeexplore.ieee.org/document/11741958) · [DOI](https://doi.org/10.1109/SPACE70111.2026.11741958)), preserved in full so readers can trace the baseline 7-stage Stateflow architecture and Simulink digital-twin study alongside the upgraded **VEDIC-X** framework in the first tab.

Autonomous counter-drone interception is a deceptively hard problem. Everyone's first instinct is "just point the interceptor at the target and go faster" — but multirotors rarely have a speed advantage over each other, and classical missile guidance laws assume one. This post walks through **VEDIC** (Velocity-Extended Dynamic Interceptor Control), a purely kinematic guidance law I developed at [Creative Net](https://thecreativenet.in) for autonomous "Hunter-Killer" drone-on-drone interception, and the Simulink digital twin used to validate it.

The published IEEE SPACE 2026 paper is available on **[IEEE Xplore](https://ieeexplore.ieee.org/document/11741958)** ([`10.1109/SPACE70111.2026.11741958`](https://doi.org/10.1109/SPACE70111.2026.11741958)) and linked at the bottom of this post.

## The problem with borrowing missile guidance

The textbook answer to "how do I intercept a moving target" is **Proportional Navigation (PNG)**, the guidance law used in essentially every modern air-to-air missile. PNG commands lateral acceleration proportional to how fast the line-of-sight to the target is rotating:

$$
a_c = N \cdot V_c \cdot \dot{\lambda}
$$

where $$N$$ is the navigation constant, $$V_c$$ is closing velocity, and $$\dot{\lambda}$$ is the line-of-sight rotation rate. PNG works beautifully — as long as the interceptor has a large speed and acceleration margin over the target, typically cited around 3:1. That assumption collapses the moment you're chasing a target multirotor with roughly the _same_ thrust-to-weight ratio as your interceptor.

The naive alternative, pure pursuit (always steer straight at the target), fails in the opposite way: it degenerates into an endless tail chase. If the target weaves or turns sharply, a pure-pursuit interceptor can never close the last few meters.

VEDIC sits between these two failure modes. Instead of reacting to line-of-sight rate like PNG, or blindly chasing the target's current position like pure pursuit, it **predicts where the target will be**, aims at that point, and — critically — knows when to stop predicting and start blocking.

## Bounded autonomy: a 7-stage FSM, not a black box

Because this has to run under real Rules of Engagement, the system is built on a "Bounded Autonomy" philosophy rather than an end-to-end learned policy. High-level "Brain" logic runs on an NVIDIA Jetson; low-level "Reflexes" (attitude stabilization, motor mixing) stay on a Pixhawk flight controller. Between the two sits a deterministic **7-stage Finite State Machine**, implemented natively as a Simulink Stateflow chart:

- **S1 — Takeoff:** climb to a tactical altitude to bank potential energy.
- **S2 — Search:** constant yaw-rate sweep to maximize sensor coverage.
- **S3 — Track:** close distance at nominal cruise speed once the target is acquired.
- **S4 — Engage:** triggered once range drops below $$R_{\mathrm{engage}}$$; VEDIC guidance takes full authority.
- **S5 — RTL:** autonomous return-to-launch on target neutralization or geofence breach.
- **S6 — Complete:** simulation/mission terminates.

A hysteresis timer keeps the FSM from chattering between Track and Search on momentary sensor dropouts.

## How VEDIC actually computes an intercept

### Step 1 — how fast can the interceptor even go?

Before projecting anything forward in time, VEDIC has to know its own dynamic speed ceiling $$v_{\max}$$. This isn't a fixed spec-sheet number — it's derived from a force balance between maximum thrust and quadratic aerodynamic drag:

$$
v_{\max} = \sqrt{\frac{2mg \tan(\arccos(mg / T_{\max}))}{\rho C_d A}}
$$

Feeding this dynamically-derived ceiling back into the guidance solver keeps commanded velocities inside what the airframe can physically deliver, which matters a lot for avoiding integral windup in the low-level PID loops.

### Step 2 — predicting the intercept point (without solving a differential equation)

Exact time-to-intercept (TTI) requires solving a nonlinear differential equation if the target's path is curved. VEDIC sidesteps this by treating the target's short-term future as a straight ray and running a **two-step fixed-point iteration**:

$$
TTI_0 = \frac{\lVert \vec{R}_{\mathrm{rel}} \rVert}{v_{\max}}, \qquad
p_{\mathrm{pred},0} = \hat{p}_t + \hat{v}_t \cdot (TTI_0 \cdot L)
$$

$$
TTI_1 = \frac{\lVert p_{\mathrm{pred},0} - p_b \rVert}{v_{\max}}, \qquad
p^* = \hat{p}_t + \hat{v}_t \cdot (TTI_1 \cdot L)
$$

The lead-aggressiveness gain $$L$$ (empirically $$L = 1.05$$) deliberately over-leads the target by ~5% to compensate for the interceptor's own rotational inertia. Monte Carlo testing showed that a **single refinement pass** — two iterations total — converges more than sufficiently for a 20 Hz control loop, and it keeps the whole computation at strict $$O(1)$$ worst-case execution time, which matters for hard-real-time certification.

### Step 3 — Terminal Corridor Denial (the actual trick)

Here's the part that separates VEDIC from a slightly-smarter pure-pursuit law. Pure lead-pursuit still fails against a target that jinks hard in the final moments: the interceptor arrives at its predicted point either slightly early or slightly late, and its own angular momentum means it can't correct in time — the classic PNG overshoot.

Instead of trying to out-turn a last-second evasion, VEDIC **stops trying to intercept a point and starts matching the target's heading**, blending smoothly into a "wall" that slides alongside the target's escape plane rather than slicing through it:

$$
\gamma(TTI_1) =
\begin{cases}
0 & TTI_1 > \tau_{\mathrm{crit}} \\
\dfrac{\tau_{\mathrm{crit}} - TTI_1}{\tau_{\mathrm{crit}}} & TTI_1 \le \tau_{\mathrm{crit}}
\end{cases}
$$

$$
\vec{v}_{\mathrm{cmd}} = \frac{(1-\gamma)\vec{v}_{\mathrm{dir}} + \gamma \hat{v}_t}{\lVert (1-\gamma)\vec{v}_{\mathrm{dir}} + \gamma \hat{v}_t \rVert} \cdot v_{\max}
$$

As $$\gamma \to 1$$ in the terminal window (typically $$\tau_{\mathrm{crit}} \in [0.8, 1.2]$$ s), the command collapses to $$\vec{v}_{\mathrm{cmd}} = \hat{v}_t \cdot (v_{\max}/\lVert \hat{v}_t \rVert)$$ — pure heading-matching, no more corner-cutting.

This is provably stable, not just empirically nice: a Lyapunov candidate $$V(e_v) = \tfrac{1}{2}e_v^T e_v$$ on the lateral velocity error gives

$$
\dot{V}(e_v) = -\frac{1}{\tau_{\mathrm{resp}}}\lVert e_v \rVert^2 \le 0,
$$

so the relative lateral velocity error asymptotically converges to zero even against an acute snap-turn.

### Step 4 — don't run out of altitude

Multirotors can't glide. A target that dives hard can bait an interceptor into trading away its altitude reserve, leaving nothing left if the target then climbs back out. VEDIC tracks a kinetic energy ratio $$E_r = \lVert \hat{v}_t \rVert / v_{\max}$$ and, above a threshold, clips downward velocity commands to preserve a "tactical high ground" until the terminal dive is actually warranted.

## Validating it in Simulink

The whole architecture was implemented twice inside MATLAB/Simulink as a cross-check: once as interpreted `MATLAB Function` blocks wired to `Stateflow.EMCharts` (fast to iterate, but prone to artificial algebraic loops that needed unit-delay breaks to resolve), and once fully decompiled into native Simulink primitives — summers, dot products, discrete integrators, comparators — which passed strict C/C++ autocoding checks for eventual deployment to PX4/Pixhawk hardware.

A Monte Carlo batch simulator ($$\Delta t = 0.05$$ s, 90 s engagement envelope, 10 m kill radius) ran the interceptor against five evasion profiles:

| Target Pattern | Time-to-Kill (s) | Min Range (m) | Peak $$E_r$$ | Status |
| -------------- | ---------------- | ------------- | ------------ | ------ |
| Figure-8       | 16.4             | 0.06          | 0.82         | HIT    |
| Circle         | 14.0             | 0.04          | 0.81         | HIT    |
| Random         | 29.0             | 0.09          | 0.75         | HIT    |
| Straight Dash  | 29.1             | 0.03          | 0.95         | HIT    |
| Evasive (Sine) | 15.4             | 0.18          | 0.88         | HIT    |

100% intercept rate, sub-0.2 m miss distance across every profile — close enough that a proximity warhead becomes optional rather than necessary. The straight-dash case took the longest simply because closing velocity was minimized; VEDIC correctly recognized no lateral maneuvering was needed and settled into a tail chase. The sine-weave case had the highest miss distance, but Corridor Denial kept the interceptor from overshooting the way a classic PNG law would.

## Where this breaks (on purpose, said out loud)

A few honest limitations, since a proof-of-concept is only useful if you're clear about what it hasn't proven yet:

- **Sensor noise:** the model uses zero-mean Gaussian noise; real optical tracking has structured, non-Gaussian error from lighting and occlusion. An EKF is the obvious next step for the velocity estimate VEDIC leans on so heavily.
- **Actuator bandwidth:** the first-order velocity lag model doesn't capture what happens if the target's maneuver frequency exceeds the interceptor's actual roll/pitch bandwidth.
- **1-vs-1 only:** there's no inter-agent coordination yet, so naively extending this to swarm-vs-swarm would cause redundant trajectories and blue-on-blue collisions. Repulsive potential fields are the planned fix.

## What's next

Follow-on work is aimed at Extended Kalman Filtering for vision-based state estimation and Hardware-in-the-Loop testing ahead of live flight trials on PX4.

{% endtab %}

{% endtabs %}

---

## GitHub, Publications & Citations

- **Code Repository:** **[Dhruvacube/vedic](https://github.com/Dhruvacube/vedic)**
- **VEDIC v1 — IEEE SPACE 2026 (VEDIC-C):** **[IEEE Xplore Document #11741958](https://ieeexplore.ieee.org/document/11741958)** · **DOI:** **[10.1109/SPACE70111.2026.11741958](https://doi.org/10.1109/SPACE70111.2026.11741958)**
- **VEDIC v2 — Upgraded Journal Manuscript (VEDIC-X):** Submitted to _IEEE Transactions on Aerospace and Electronic Systems (TAES)_, Special Section on Extended Papers from IEEE SPACE 2026

**Cite this work (Upgraded Journal Formulation & Published IEEE SPACE 2026 Precursor):**

```bibtex
@article{shaw2026vedicx,
  title   = "{VEDIC-X}: Apollonius--Singer Predictive Guidance and {LOS}-Orthogonal Terminal Control for Agile Multirotor Pursuit",
  author  = {Shaw, Dhruva},
  journal = {IEEE Transactions on Aerospace and Electronic Systems},
  year    = {2026},
  note    = {Submitted to the Special Section on Extended Papers from the 2026 IEEE Space, Aerospace and Defence (SPACE) Conference}
}

@inproceedings{shaw2026vedic,
  title     = "Autonomous Drone Dogfight Using the {VEDIC} Algorithm: Velocity-Extended Dynamic Interceptor Control",
  author    = {Shaw, Dhruva},
  booktitle = {2026 IEEE Space, Aerospace and Defence Conference (SPACE)},
  address   = {Bengaluru, India},
  month     = jul,
  year      = {2026},
  doi       = {10.1109/SPACE70111.2026.11741958},
  url       = {https://ieeexplore.ieee.org/document/11741958}
}
```

<script>
  window.addEventListener("load", function () {
    var $ = window.jQuery;
    if (!$) return;

    $(".post article table").each(function () {
      if (!$(this).parent().hasClass("vedic-table-wrap")) {
        $(this).wrap('<div class="vedic-table-wrap"></div>');
      }
    });

    function syncVedicToc() {
      var $nav = $("#toc-sidebar");
      if (!$nav.length || !window.Toc) return;

      var $panes = $('ul.tab-content[data-name="vedic_edition"] > li');
      if ($panes.length) {
        $panes.each(function () {
          var isActive = $(this).hasClass("active");
          $(this)
            .find("h1, h2, h3, h4, h5, h6")
            .each(function () {
              if (isActive) {
                $(this).removeAttr("data-toc-skip");
              } else {
                $(this).attr("data-toc-skip", "");
              }
            });
        });
      }

      $nav.empty();
      window.Toc.init($nav);
      if ($.fn.scrollspy) {
        $("body").scrollspy("refresh");
      }
      if (window.MathJax && typeof window.MathJax.typesetPromise === "function") {
        window.MathJax.typesetPromise();
      }
    }

    setTimeout(syncVedicToc, 30);
    $(document).on("click", "ul#vedic_edition.tab > li > a", function () {
      setTimeout(syncVedicToc, 30);
    });
  });
</script>
