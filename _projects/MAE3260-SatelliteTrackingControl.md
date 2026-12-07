---
layout: project
title: "MAE3260 Satellite Tracking Control"
description: Satellite attitude and velocity control for ground tracking
image: /assets/images/satellite-tracking/satellite-tracking-geometry.png
math: true
---

# Catching Jensen Huang Lacking: Satellite Ground-Tracking Control

**MAE 3260 – System Dynamics | Final Group Project**
**Team:** Rishabh Dholakia, Wasif Atcha, Ahmed Arif, Harrison Cai
**Topic:** Satellite attitude and velocity control

---

## Concepts and Skills Used

- ODE modeling from force and moment balances (translation and rotation)
- Laplace transforms and transfer functions
- Block diagrams with disturbance inputs
- PI and PID control, including internal feedback
- Steady-state error and disturbance rejection
- Second-order response metrics (overshoot, settling time, etc.)
- Pole placement and dominant-pole approximation
- State-space representation

## Abstract

System Dynamics allows us to analyze the control of various systems. Satellites are one such system, which require control systems in order to maintain attitude, altitude, and velocity. We can use such a system to theoretically track Jensen Huang on the Earth so long as he walks on the 2D line seen by our geosynchronous (equatorial) orbit and our planar assumptions. We analyze increasingly complex control systems of the satellite, starting with velocity control, attitude control, and then ground tracking. Closed-feedback systems are essential for satellites because of the presence of external disturbances, including radiation, atmospheric drag, and perturbations in altitude.

---

## System Overview and Mathematical Model

This system is a satellite in orbit where the goal is to track a person on Earth. We choose to have the satellite in geosynchronous orbit, meaning a point (said person's house) is always right under the satellite. We want the satellite to point towards some reference angle, which is calculated from the position on Earth. We need to control our angle response to point in the right direction, and our velocity to stay in the same geosynchronous orbit.

We make some assumptions for our formulation:

- Circular orbit at h = 35,786 km
- The translational and rotational velocities are decoupled
- 2D single-axis rotation

![Satellite in geosynchronous orbit pointing at a ground target, showing θ, θ_ref and θ_e]({{ site.baseurl }}/assets/images/satellite-tracking/satellite-tracking-geometry.png)

### Relevant Parameters

**Orbit and geometry**

| Symbol | Meaning | Value |
|---|---|---|
| h | Geosynchronous altitude above Earth's surface | 35,786 km |
| R_E | Earth radius | 6,371 km |
| r | Orbit radius (R_E + h) | 42,164 km |
| v_ref | Velocity needed to stay in geosynchronous orbit | 3.075 km/s |
| θ | Angle of satellite | |
| θ_ref | Angle corresponding to target | |
| θ_e | Error in angle between satellite and target | |

**Satellite**

| Symbol | Meaning |
|---|---|
| m | Satellite mass |
| J | Moment of inertia about the pointing axis |
| J_w | Wheel inertia |
| F_d | Disturbance force applied on satellite |
| τ_d | Disturbance torque applied on satellite |

### Open-Loop Models

Using basic force and moment balances with Newton's second law, we formulate the open-loop ODEs for both the translational velocity and angular position.

**Translation:**

![Open-loop translation: m v̇ = F + F_d]({{ site.baseurl }}/assets/images/satellite-tracking/open-loop-translation.png)

**Rotation:**

![Open-loop rotation: J θ̈ = −J_w ω̇_w + τ_d]({{ site.baseurl }}/assets/images/satellite-tracking/open-loop-rotation.png)

### Closed-Loop Models

For translation, we pick a PI controller. We add integral control to remove the steady-state error, since it is important for us to be mostly at our reference velocity so we stay in geosynchronous orbit. We don't add derivative control because our velocity is a first-order system, so there's no overshoot to damp.

![PI closed-loop velocity equation]({{ site.baseurl }}/assets/images/satellite-tracking/pi-closed-loop.png)

For rotation, we pick a PID controller. We need the integral control to remove the steady-state error that would be induced by the disturbances. We also need derivative control because this is a second-order system, so we need K_d to induce "damping" and prevent large overshoot and unending oscillations.

![PID closed-loop attitude equation]({{ site.baseurl }}/assets/images/satellite-tracking/pid-closed-loop.png)

---

## Determining Reference Values and Justification of Internal Feedback Control

The design of our closed-loop control system largely depends on the operational requirements of our satellite. Our satellite is designed for Earth-surface tracking from a geosynchronous orbit. This simplifies velocity control in our two-dimensional model, as the reference orbital velocity remains constant at approximately 3.07 km/s. As established in the governing equations, we use proportional-integral (PI) control for orbital velocity regulation in the presence of external disturbances.

Unlike the orbital velocity reference, the attitude reference is not necessarily constant and can vary with time as the observation target moves along Earth's surface. Determining the reference attitude is therefore a guidance problem rather than a control problem. The desired attitude is supplied by a separate guidance subsystem that uses available positional information, while onboard sensors provide measurements for estimating the satellite's actual attitude and angular velocity.

For the purposes of designing our feedback control system, we assume that both the satellite's orbital position and the position of the observation target on Earth's surface are known. We use the Earth Surface Tracking attitude reference mode described by Pereira and Fialho [1, Sec. IV-B] to determine the desired satellite orientation relative to the observation target. Since our two-dimensional model restricts motion to the equatorial plane, only the relative longitude of the observation target is required, allowing us to determine the reference attitude using simple trigonometric relationships.

![Reference attitude geometry: θ_r = atan2(R_e sin β, R_s − R_e cos β)]({{ site.baseurl }}/assets/images/satellite-tracking/reference-attitude-geometry.png)

We implement proportional-integral-derivative (PID) control with internal feedback for attitude regulation and conventional PI control for orbital velocity regulation. For the PID controller, the internal feedback formulation applies proportional and derivative control directly to the system outputs and their derivatives, while integral control acts on the accumulated tracking error.

The primary motivation for incorporating internal feedback for attitude control is to eliminate finite zeros from the reference-to-output transfer functions without altering their characteristic equations. Since zeros can significantly influence transient response characteristics, eliminating them allows for more accurate predictions of settling time and overshoot based on pole locations. This facilitates controller design through dominant-pole placement, particularly for the third-order closed-loop attitude subsystem, which can be approximated as a second-order system through appropriate placement of its non-dominant pole. Internal feedback also avoids abrupt proportional and derivative control responses to sudden changes in the reference attitude.

Although PID control is commonly employed in regulation problems involving fixed reference values, it can also be implemented for time-varying references, provided that the reference changes sufficiently slowly relative to the dominant time constant of the closed-loop system. Given the large orbital altitude of a geosynchronous satellite, we assume that the motion of the observation target produces relatively slow variations in the desired attitude. Under this assumption, fixed-gain PID control with internal feedback is considered appropriate for our preliminary model. However, its tracking performance must be verified through numerical simulation, as eliminating finite zeros does not inherently improve time-varying reference tracking. More advanced tracking techniques may be considered for demanding tracking requirements but are beyond the scope of this course.

---

## State-Space Representation

The governing equations of motion and the feedback control laws above are combined into a closed-loop state-space representation. The original physical system has three states: angular position, angular velocity, and orbital velocity. Integral control in both subsystems introduces two additional states representing the accumulated attitude and velocity tracking errors, resulting in a fifth-order closed-loop system.

The distinction between internal feedback for attitude control and conventional PI control for orbital velocity is reflected in the structure of the state-space matrices. The proportional and derivative feedback terms are incorporated into the state matrix. While the reference attitude influences the system exclusively through its integral state, the reference velocity influences the system through both proportional and integral control, introducing an additional nonzero entry in the input matrix. External disturbance forces and torques enter through the translational and rotational equations of motion, respectively.

Under the assumptions of planar motion, constant satellite mass and moment of inertia, and a fixed orbital radius, the rotational and translational dynamics are modeled independently. Although the reference attitude may vary with time, the state-space matrices remain constant, so the system is linear time-invariant (LTI).

The state-space representation allows for the analysis of closed-loop stability, reference tracking, disturbance rejection, and transient response. The decoupled structure also allows the controller gains for each subsystem to be determined independently through pole placement, and eliminating finite zeros through internal feedback means the reference-to-output transient response is characterized primarily by the closed-loop pole locations.

![State vector, input vector, output, and A matrix]({{ site.baseurl }}/assets/images/satellite-tracking/state-space-model.png)

![B, C, and D matrices]({{ site.baseurl }}/assets/images/satellite-tracking/state-space-matrices.png)

---

## Vehicle Dynamics and Satellite Disturbance

Satellite dynamics in three dimensions require a lot of bookkeeping. Since we make a 2D assumption, the ODEs can be vastly simplified.

We first define our reference frame. Following *Attitude Determination and Control System Simulation for Low Earth Orbit CubeSats* by Vinícius Álvares Pereira and Fabio de Oliveira Fialho [1], we use the Earth surface tracking reference frame, which the authors argue is the best frame for a satellite tracking objects (or in our case, a human) on Earth's surface.

![Earth's surface tracking reference frame (Fig. 9 from Pereira and Fialho [1])]({{ site.baseurl }}/assets/images/satellite-tracking/earth-surface-tracking-frame.png)

We take the XY plane as the plane in which our satellite orbits the Earth in geosynchronous orbit, and apply the 3D Euler equations to this frame:

$$
\begin{aligned}
T_x &= J_x\dot{\omega}_x + \omega_y\omega_z\,(J_z - J_y)\\
T_y &= J_y\dot{\omega}_y + \omega_x\omega_z\,(J_x - J_z)\\
T_z &= J_z\dot{\omega}_z + \omega_x\omega_y\,(J_x - J_y)
\end{aligned}
$$

Ordinarily these equations introduce many terms to account for the control. In the 2D approximation, most terms go to zero and we are left with a single ODE governing the satellite:

![2D simplification of the Euler equations: T_z = J_z ω̇_z]({{ site.baseurl }}/assets/images/satellite-tracking/euler-2d-simplification.png)

We are left with $$T_z = J_z\,\dot{\omega}_z$$, where $$J_z$$ is the satellite's moment of inertia about the z axis and $$\dot{\omega}_z$$ is its angular acceleration about the z axis.

To rotate the satellite for tracking, we model a reaction wheel inside it. The 3D reaction wheel equation is:

$$
\dot{\boldsymbol{\omega}}_s = \boldsymbol{J}_s^{-1}\left[\boldsymbol{T}_d - \boldsymbol{T}_w - \boldsymbol{\omega}_s \times \left(\boldsymbol{J}_s\boldsymbol{\omega}_s + \boldsymbol{h}_w\right)\right]
$$

This again introduces many terms, which we simplify as follows:

![Reaction wheel simplification to J_s ω̇_s = T_dz − J_w ω̇_w]({{ site.baseurl }}/assets/images/satellite-tracking/reaction-wheel-simplification.png)

Here h is angular momentum, the subscripts s and w denote the satellite and reaction wheel, T_d is the disturbance torque, and T_w is the reaction wheel torque. The $$J_w\dot{\omega}_w$$ term equals the control torque T_c from the closed-loop model. The result combines the first ODE with the reaction wheel ODE, so we still have only one differential equation for the satellite.

### Solar Radiation Disturbance Torque

The next step is to determine the disturbance torque T_dz. True disturbance forces and torques in space are complex, so we simplify with the following assumptions:

1. Light reflected off the solar panels does not diffuse (does not scatter randomly)
2. Satellite panels absorb 85% of light and reflect 15%
3. Satellite distance from the Sun is always 1 AU = 149,597,893 km
4. Tangential (drag) force from solar radiation is negligible
5. Planar 2D (XY plane)
6. Rigid body with constant inertia
7. Solar radiation is the only disturbance; gravitational, magnetic, and all other disturbances (including sensor noise) are negligible
8. Constant solar flux
9. No eclipses (never in Earth's shadow)
10. Only the front face of the satellite is lit (no forces on the backside of the solar panels)
11. Force acts at a single center of pressure
12. Incidence angle depends only on the satellite's orbital position

We start from the NASA JPL model by R. M. Georgevic, *Mathematical Model of the Solar Radiation Force and Torques Acting on the Components of a Spacecraft* [2], and simplify it using the assumptions above. The starting equations are:

$$
F_I = F_N\cos\theta, \qquad F_N = \frac{K_{SRP}}{r_{SP}^2}\,S, \qquad K_{SRP} = 1.0227\times10^{17}\ \text{kg·m/s}^2
$$

These assume both perpendicular and tangential components of solar radiation on the satellite. Ignoring the tangential component per our assumptions, the equations simplify to:

$$
P_I = F_I\cos\theta = F_N\cos^2\theta, \qquad P_R = \beta\gamma F_N\cos^2\theta
$$

$$
F_D = \frac{2\gamma}{3}(1-\beta)\,F_N\cos\theta
$$

The total perpendicular force is:

$$
P_N = P_I + P_R + F_D
$$

Substituting the variables into this equation gives:

![Perpendicular solar radiation force P_N and torque τ = r P_N]({{ site.baseurl }}/assets/images/satellite-tracking/srp-perpendicular-force.png)

τ is the torque from the perpendicular solar radiation force P_N. β is the fraction of specularly (non-diffusely) reflected photons, which equals 1 by assumption 1. γ is the fraction of photons reflected off the satellite, which equals 0.15 by assumption 2. θ is the incidence angle of the solar rays on the satellite.

Substituting these values gives a much simpler result:

![Simplified P_N = 1.15 F_N cos²ψ and τ = 1.15 r F_N cos²ψ]({{ site.baseurl }}/assets/images/satellite-tracking/srp-simplified.png)

We use ψ instead of θ here to avoid confusion with θ in the equations of motion. F_N is:

![F_N = K_SRP S / r_SP²]({{ site.baseurl }}/assets/images/satellite-tracking/srp-flux-force.png)

where S is the satellite surface area exposed to solar radiation. To define ψ, we use the final assumption in the list:

![ψ = ω₀ t + ψ₀]({{ site.baseurl }}/assets/images/satellite-tracking/incidence-angle.png)

where ω₀ is the orbital angular velocity of the satellite (about 7.29 × 10⁻⁵ rad/s) and ψ₀ is the initial orbital angle. Substituting into the disturbance torque gives:

![Disturbance torque τ_d = 1.15 r F_N cos²(ω₀ t + ψ₀)]({{ site.baseurl }}/assets/images/satellite-tracking/disturbance-torque.png)

which we substitute into the satellite ODE:

![Attitude ODE with disturbance: J_z ω̇_z = 1.15 r F_N cos²(ω₀ t + ψ₀) − J_w ω̇_w]({{ site.baseurl }}/assets/images/satellite-tracking/attitude-ode-with-disturbance.png)

Here r is the distance from the center of mass to the center of pressure. It would be 0 if the two coincided, but we do not make that assumption.

---

## Controller Design and Transfer Functions

The system is decoupled into two independent closed control loops: a PID controller for attitude and a PI controller for speed. PID is used for attitude because this measurement must be more precise and stable; at geosynchronous altitude, small attitude errors become large ground-distance errors.

- **Attitude (PID):** the integral acts on the error, while the P and D terms act on the measured angle.
- **Velocity (PI):** both terms act on the error.
- **Disturbances:** τ_d and F_d enter the loops, arising from solar radiation effects.
- **Plant transfer functions (G and H):** map input torques/forces to their respective outputs.

![Attitude PID block diagram with internal feedback]({{ site.baseurl }}/assets/images/satellite-tracking/attitude-pid-block-diagram.png)

![Velocity PI block diagram]({{ site.baseurl }}/assets/images/satellite-tracking/velocity-pi-block-diagram.png)

![Plant transfer functions: G(s) = 1/(J s²), H(s) = 1/(m s)]({{ site.baseurl }}/assets/images/satellite-tracking/plant-transfer-functions.png)

---

## Gain Selection

From the closed-loop system we write the closed-loop transfer functions. Noteworthy behaviors:

- Zero steady-state error
- The attitude controller is a third-order loop

![Attitude closed-loop transfer functions Θ/Θ₀ and Θ/τ_d]({{ site.baseurl }}/assets/images/satellite-tracking/attitude-closed-loop-tfs.png)

![Velocity closed-loop transfer functions V/V₀ and V/F_d]({{ site.baseurl }}/assets/images/satellite-tracking/velocity-closed-loop-tfs.png)

Using these, we can find the system poles for a given satellite mass and moment of inertia under design constraints. Velocity control is less critical — the only requirement is a short settling time to reach geosynchronous velocity — so we focus on tuning attitude control.

To track a small target, we want very small overshoot (~3%), a damping ratio of 0.7–0.95 to lock on quickly, and a settling time of ~5–15 s. Small overshoot is the priority, since a small angular overshoot is a large distance error on the ground and would produce messy data for the first few seconds. We meet these constraints by tuning the controller gains to move the poles left while keeping their imaginary parts small.

Because the attitude loop has both first-order and second-order dynamics, we approximate it as second-order by choosing the real pole p fast enough that its settling time is small compared with the dominant pair:

$$
\frac{5}{p} < \frac{1}{\zeta\omega_n}
$$

A worked solution for the gains, targeting < 3% overshoot and < 10 s settling time:

![Gain selection: ζ = 0.9, ω_n = 0.5, p = 3 → K_I = 0.75J, K_p = 2.95J, K_D = 3.9J]({{ site.baseurl }}/assets/images/satellite-tracking/gain-selection.png)

This does not account for the satellite's saturation torque (usually quite small) or the step magnitude. A 10 km ground sweep corresponds to a 0.016° step; based on the web app from previous group work and assuming max torque scales linearly with step size, the maximum torque stays below 1 N·m for a satellite with J = 5000 kg·m².

---

## References

1. V. Á. Pereira and F. de O. Fialho, "Attitude determination and control system simulation for low Earth orbit CubeSats: An implementation of reference generation, control strategies, and data management layers," engrXiv preprint 8500. [Online]. Available: https://engrxiv.org/preprint/view/8500/13796
2. R. M. Georgevic, "Mathematical model of the solar radiation force and torques acting on the components of a spacecraft," Jet Propulsion Laboratory, California Institute of Technology, Pasadena, CA, USA, Tech. Memo. 33-494, Oct. 1971.
