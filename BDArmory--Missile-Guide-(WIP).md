## Modelling
Relevant Fields:
 - `boostTransform` - Name of the base transform(s) for boosters (if they exist), as well as any emitters (exhausts, etc.) used during the boost stage
 - `decoupleBoosters` - Boolean for whether or not there are boosters that should be decoupled after the boost stage
 - `boosterDecoupleSpeed` - Speed (in m/s) the boosters should be decoupled at.
 - `boostExhaustTransformName` - Name of the transform(s) to attach the boost exhaust to (if baked in emitters are not used)
 - `boostExhaustPrefabPath` - Location in GameData where BDArmory should look for the boost exhaust prefab
 - `exhaustPrefabPath` - Location in GameData where BDArmory should look for the exhaust prefab
 - `rotationTransformName` - Name of the transform which indicates the "up" direction for things like cruise missiles
 - `deployAnimationName` - Name of the animation which should be played upon launch
 - `deployTime` - Delay in seconds before the animation should be played
 - `cruiseAnimationName` - Name of the animation which should be played when the missile enters the cruise stage
 - `cruiseDeployTime` - Delay in seconds before the cruise animation should be played
 - `flightAnimationName` - Name of the animation that should play during the flight
 - `OneShotAnim` - Boolean for whether the animation should only play once, or continuously loop
 - `fairingTransformName` - Name of the transform(s) which form a deployable fairing

BDArmory expects the part transform (or a transform called `missileTransform`) to point forwards (in Blender this would be the Y+ axis) along the direction of flight. This serves as the main orientation of the missile.

`boostTransform` should be the parent of any boosters attached to the missile, as well as any baked-in particle emitters that are used during the boost stage. If `decoupleBoosters` is set to true, `boostTransform` and anything attached to it will be decoupled at the end of the boost stage at a speed of `boosterDecoupleSpeed` m/s. If you don't want to use baked-in particle emitters and want to use a pre-built exhaust prefab (like those found in the `GameData/BDArmory/Models/exhaust` folder, create transforms where you want these to be attached, orient them such that up (in Blender this would be the Z+ axis) points along the direction you want the exhaust to be in, and define it in the config via `boostExhaustTransformName`. For the cruise stage, these transforms should be called `exhaustTransform` (custom transform names are not supported for this).

If a missile is intended to have RCS thrusters, these must be baked into the model using Unity. The particle emitters should be called `rcsUp`, `rcsDown`, `rcsLeft`, `rcsRight` and `rcsForward` respectively. Currently, only one particle emitter is supported for the up/down/left/right directions, however multiple `rcsForward` emitters can be used.

All BDArmory missiles are roll-stabilized, however if a specific roll orientation is desired, a transform oriented with the appropriate orientation can be specified with `rotationTransformName`. If none is specified, the missile will remain in the orientation it was fired in.

Animations must be baked into the part model itself, BDArmory offers 3 different types of animations, a deploy animation, a cruise deploy animation and a flight animation.
- The deploy animation, specified using `deployAnimationName`, will be played `deployTime` seconds after the missile is launched. Note that this is *independent* of the missile drop time, which determines how long the  missile should wait before it fires its boost motor.
- The cruise deploy animation, specified using `cruiseAnimationName`, will be played `cruiseDeployTime` seconds after the **cruise trigger**. This will be discussed in more depth later.
- The flight animation, specified using `flightAnimationName`, will play at the same time as the boost motor is started. This can either be a one-shot animation (by setting `OneShotAnim = true`) or it can be made to loop (for example, a propeller of some kind spinning).

BDArmory also offers support for custom fairings for **cluster missiles** (which will be discussed in depth later). The transform(s) that form this fairing should be specified in `fairingTransformName`, these will also be decoupled at `boosterDecoupleSpeed` when the missile detonates.

## **Basic Flight Dynamics**
Relevant settings:
- `GLOBAL_LIFT_MULTIPLIER` - Multiplier for lift, defaults to 0.25
- `GLOBAL_DRAG_MULTIPLIER` - Multiplier for drag, defaults to 6

Relevant fields:
- `aero` - Boolean value, all missiles that use aerodynamics should have this set to true.
- `liftArea` - Area used in lift equation, note that the BD missile lift coefficient curve goes up to a maximum value of 1.5. Also used for drag if no `dragArea` is set. Note that the units are in 1000 m² due to legacy config compatibility reasons, so any area taken from a real missile needs to be divided by 1000.
- `dragArea` - Area used in drag equation. Same note as above.
- `steerMult` - Multiplies the ° of error in the pointing direction to get the control torque.
- `maxTorque` - Maximum control torque in kN-m.
- `torqueRampUp` - Used to slowly increase maximum available torque post-launch, up to `maxTorque`, in kN-m/s.
- `aeroSteerDamping` - Damping torque, given in units of kN-m / (radians / s). Is multiplied with the missile's current angular velocity.
- `maxAoA` - Maximum missile angle of attack (AoA) in °
- `thrust` - Missile thrust for the boost stage in kN
- `boostTime` - Time in seconds that the boost stage should fire for
- `cruiseThrust` - Missile thrust for the cruise stage in kN
- `cruiseTime` - Time in seconds that the cruise stage should fire for
- `cruiseDelay` - Time in seconds to wait after the boost stage before firing the cruise stage
- `cruiseRangeTrigger` - Range in m from the target at which the cruise stage should fire (defaults to -1 which disables this function, intended for use with missiles that fire a motor when approaching the target).\
- `spoolEngine` - Boolean, should the missile take time to get up to maximum thrust?
- `maxTurnRateDPS` - Turn rate of missiles in °/s. For atmospheric missiles, used as a general guideline for the AI to understand the maneuverability of the missile. For exo-atmospheric missiles see the [Orbital Flight Dynamics](## Orbital Flight Dynamics) section.
- `optimumAirspeed` - Average missile flight velocity in m/s. Used in lead calculation and range estimation for the AI.
- `useSimpleDrag` - Boolean, determines whether or not to use the full aerodynamic model or a simplified version (for things like bombs)
- `simpleDrag` - Drag coefficient for the simple drag model. Gets multiplied with 0.008 * `partMass` (as an analogy for the drag area) in the drag equation.
- `deployedDrag` - Drag coefficient for the simple drag model after the deploy animation plays.
- `simpleStableTorque` - Multiplier for AoA and drag to get the restorative torque applied.

The engine of all missiles, atmospheric and orbital, is defined via `thrust`, `boostTime`, `cruiseThrust`, `cruiseTime`, `cruiseDelay` and `cruiseRangeTrigger`. The boost motor has a thrust of `thrust` kN and will fire for `boostTime` seconds. After this, the missile will wait for `cruiseDelay` seconds. If `cruiseRangeTrigger` is set, then the missile will check for if the target is closer than `cruiseRangeTrigger` meters before firing the cruise motor, otherwise, the missile will fire the cruise motor immediately after `cruiseDelay`. The cruise motor has a thrust of `cruiseThrust` kN and will fire for `cruiseTime` seconds. If the engine should take some time to get to the maximum thrust `spoolEngine` should be set to true.

The aerodynamic forces on a missile are dependent on two values, `liftArea` and `dragArea`. Most missiles (especially in legacy mods) won't specify a separate `dragArea`, in these cases `liftArea` is used for both. The equation for the forces on the missile are the normal lift and drag equations:

$$L = ½ \rho v^2 * \text{liftArea}*\text{GLOBAL\textunderscore LIFT\textunderscore MULTIPLIER} *C_L(AoA)$$

$$D = ½ \rho v^2 * \text{dragArea}*\text{GLOBAL\textunderscore DRAG\textunderscore MULTIPLIER} *C_D(AoA)$$

where $C_L(AoA)$ and $C_D(AoA)$ are the lift and drag coefficients at the missile's current AoA. Because the units of force in KSP are kN, `liftArea` and `dragArea` work out to be in terms of 1000 m² rather than something like m².

All atmospheric missiles use a simple proportional controller for flight control, the steering error in degrees, that is the angle between the forward vector and the target vector, is multiplied by `steerMult` to determine how much torque the missile should use to turn towards the desired target. This torque is the **control torque**. Higher `steerMult` values will result in a faster response by the missile, however, it also leads to the missile potentially overshooting the target and turning further than necessary, which in turn leads to oscillations. Look up proportional control theory for more details on this. `steerMult` is generally best kept as low as possible while still allowing the missile to maneuver as desired. The missile will try to point towards the target while staying below `maxAoA`.

Because the missile, like an arrow, is aerodynamically stable, there is a torque on the missile that wants to steer it towards the velocity/prograde vector, the flight controller also applies a torque to cancel this out, this torque is the **compensation torque**. The control torque is added with the compensation torque to get the final torque applied to the missile.

The total torque of the missile is limited by `maxTorque`. If the summed torque exceeds `maxTorque`, then first the control torque is reduced until the total torque is below `maxTorque`, if this isn't enough and the compensation torque still exceeds `maxTorque`, then it will be reduced until it is below `maxTorque`. While the missile is limited to stay below this point, at high speeds and low altitudes (or with a low enough `maxTorque` value) it is possible for this limit to occur at a very low AoA. In this case, `steerMult` values that worked well at higher AoA values may cause oscillations that can lead to the missile going out of control. As with all games (and simulations, for the most part), KSP takes a timestepping approach to simulate physics, meaning that we break time down into little steps and move forwards one steps at a time. Because of this, if the oscillations take less time to happen than each step, the controller may not have time to react to the changes, and the oscillations may get worse. If you see your missile losing control at high speeds and low AoA, particularly at low altitudes, and you see the torque value maxing out, first try reducing `steerMult` if possible. If this doesn't help, either try reducing the top speed of the missile, or increasing the `maxTorque`. If you still want the missile to be limited in performance at high speeds, check out `gLimit` in the [Advanced Atmospheric Flight Dynamics](## Advanced Atmospheric Flight Dynamics) section.

`maxTorque` is ramped up after launch using `torqueRampUp`, which is multiplied with the time after launch to get the current torque, until you reach `maxTorque`. Lower values allow for the missile to start maneuvering slowly after launch.

`maxTurnRateDPS` and `optimumAirspeed` are primarily used for AI decision-making (aside from orbital missiles). Missiles with higher `maxTurnRateDPS` will be prioritized by the AI for targeting aerial targets. It should be set to a value representatitive of the performance of the missile, remember that the turn rate of a vehicle is:
$$\dot\theta = \frac{a}{v}$$
where $a$ is the centripetal acceleration of the vehicle and $v$ is its velocity. For missiles, take the g capability of the missile, multiply it by 9.81 m/s and divide that by the `optimumAirspeed` of the missile to get a rough number you can use for `maxTurnRateDPS`. `optimumAirspeed` is used for missile dynamic range determination, firing lead determination and also for missile evasion. It should be the average expected speed of the missile.

## Orbital Flight Dynamics

## Advanced Atmospheric Flight Dynamics
Relevant Fields:
- `maxTorqueAero` - Aerodynamic torque, given in units of kN-m / Pa (of dynamic pressure).

`maxTorqueAero` represents the torque provided by aerodynamic control surfaces on the missile, replacing the legacy `maxTorque` which, when working on advanced missile configs, represents thrust-vectoring torque. The equation used is:
$$\tau_\text{aerodynamic} = ½ \rho v^2 * \text{maxAeroTorque}$$
Because this grows with velocity squared, generally it's a good idea to either set it based on desired torque at `optimumAirspeed` at sea level (where $\rho = 1.225 m^3$), or to set it based on desired torque at a minimum control speeed. Missiles with `maxAeroTorque` set will not generally be torque limited at higher speeds and `gLimit` should be used to limit the missile's maneuverability at high speeds.