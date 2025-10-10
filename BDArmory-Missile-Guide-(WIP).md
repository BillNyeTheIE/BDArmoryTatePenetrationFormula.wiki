## Modelling and Booster Definitions
Relevant Fields:
 - `boostTransform` - Name of the base transform(s) for boosters (if they exist), as well as any emitters (exhausts, etc.) used during the boost stage
 - `decoupleBoosters` - Boolean for whether or not there are boosters that should be decoupled after the boost stage
 - `boosterDecoupleSpeed` - Speed (in m/s) the boosters should be decoupled at.
 - `boosterMass` - Mass (in t) of the booster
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

`boostTransform` should be the parent of any boosters attached to the missile, as well as any baked-in particle emitters that are used during the boost stage. Any particle emitters not under `boostTransform` will be used for the cruise stage (unless otherwise specified, such as for RCS thrusters). If `decoupleBoosters` is set to true, `boostTransform` and anything attached to it will be decoupled at the end of the boost stage at a speed of `boosterDecoupleSpeed` m/s, reducing the mass of the missile by `boosterMass` t.

If you don't want to use baked-in particle emitters and want to use a pre-built exhaust prefab (like those found in the `GameData/BDArmory/Models/exhaust` folder, create transforms where you want these to be attached, orient them such that up (in Blender this would be the Z+ axis) points along the direction you want the exhaust to be in, and define it in the config via `boostExhaustTransformName`. For effects for the cruise stage, the transforms should be called `exhaustTransform` (custom transform names are not supported for this).

If a missile is intended to have RCS thrusters, these must be baked into the model using Unity. The particle emitters should be called `rcsUp`, `rcsDown`, `rcsLeft`, `rcsRight` and `rcsForward` respectively. Currently, only one particle emitter is supported for the up/down/left/right directions, however multiple `rcsForward` emitters can be used.

All BDArmory missiles are roll-stabilized, however if a specific roll orientation is desired, a transform with this orientation can be specified with `rotationTransformName`, the missile will roll to try align with this and bank into turns. If none is specified, the missile will remain in the orientation it was fired in.

Animations must be baked into the part model itself, BDArmory offers 3 different types of animations, a deploy animation, a cruise deploy animation and a flight animation.
- The deploy animation, specified using `deployAnimationName`, will be played `deployTime` seconds after the missile is launched. Note that this is *independent* of the missile drop time, which determines how long the  missile should wait before it fires its boost motor.
- The cruise deploy animation, specified using `cruiseAnimationName`, will be played `cruiseDeployTime` seconds after the **cruise trigger**. This will be discussed in [Basic Flight Dynamics](#basic-flight-dynamics).
- The flight animation, specified using `flightAnimationName`, will play at the same time as the boost motor is started. This can either be a one-shot animation (by setting `OneShotAnim = true`) or it can be made to loop (for example, a propeller of some kind spinning).

BDArmory also offers support for custom fairings for **cluster missiles** (which will be discussed in depth later). The transform(s) that form this fairing should be specified in `fairingTransformName`, these will also be decoupled at `boosterDecoupleSpeed` when the missile detonates.

## **Basic Flight Dynamics**
Relevant settings:
- `GLOBAL_LIFT_MULTIPLIER` - Multiplier for lift, defaults to 0.25
- `GLOBAL_DRAG_MULTIPLIER` - Multiplier for drag, defaults to 6

Relevant fields:
- `aero` - Boolean value, all missiles that use aerodynamics should have this set to true.
- `liftArea` - Area (in 1000 m²) used in lift equation, note that the BD missile lift coefficient curve goes up to a maximum value of 1.5. Also used for drag if no `dragArea` is set. Note that the units are in 1000 m² due to legacy config compatibility reasons, so any area taken from a real missile needs to be divided by 1000.
- `dragArea` - Area used in drag equation. Same note as above.
- `steerMult` - Multiplies the ° of error in the pointing direction to get the control torque.
- `maxTorque` - Maximum control torque (in kN-m).
- `torqueRampUp` - Increase in available torque per second (in kN-m/s). Used to slowly increase maximum available torque post-launch, up to `maxTorque`.
- `aeroSteerDamping` - Damping torque, given in units of kN-m / (radians / s). Is multiplied with the missile's current angular velocity.
- `maxAoA` - Maximum missile angle of attack (AoA) (in °)
- `thrust` - Missile thrust (in kN) for the boost stage
- `boostTime` - Time (in s) that the boost stage should fire for
- `cruiseThrust` - Missile thrust (in kN) for the cruise stage
- `cruiseTime` - Time (in s) that the cruise stage should fire for
- `cruiseDelay` - Time (in s) to wait after the boost stage before firing the cruise stage
- `cruiseRangeTrigger` - Range (in m) from the target at which the cruise stage should fire (defaults to -1 which disables this function, intended for use with missiles that fire a motor when approaching the target).
- `spoolEngine` - Boolean, should the missile take time to get up to maximum thrust?
- `maxTurnRateDPS` - Turn rate of missiles (in °/s). For atmospheric missiles, used as a general guideline for the AI to understand the maneuverability of the missile. For exo-atmospheric missiles see the [Orbital Flight Dynamics](#orbital-flight-dynamics) section.
- `optimumAirspeed` - Average missile flight velocity (in m/s). Used in lead calculation and range estimation for the AI.
- `useSimpleDrag` - Boolean, determines whether or not to use the full aerodynamic model or a simplified version (for things like bombs)
- `simpleDrag` - Drag coefficient for the simple drag model. Gets multiplied with 0.008 * `partMass` (as an analogy for the drag area) in the drag equation.
- `deployedDrag` - Drag coefficient for the simple drag model after the deploy animation plays.
- `simpleStableTorque` - Multiplier for AoA and drag to get the restorative torque applied.

The engine of all missiles, atmospheric and orbital, is defined via `thrust`, `boostTime`, `cruiseThrust`, `cruiseTime`, `cruiseDelay` and `cruiseRangeTrigger`. The boost motor has a thrust of `thrust` kN and will fire for `boostTime` seconds. After this, the missile will wait for `cruiseDelay` seconds. If `cruiseRangeTrigger` is set, then the missile will check for if the target is closer than `cruiseRangeTrigger` meters before firing the cruise motor, otherwise, the missile will fire the cruise motor immediately after `cruiseDelay`. The cruise motor has a thrust of `cruiseThrust` kN and will fire for `cruiseTime` seconds. If the engine should take some time to get to the maximum thrust `spoolEngine` should be set to true.

The aerodynamic forces on a missile are dependent on two values, `liftArea` and `dragArea`. Most missiles (especially in legacy mods) won't specify a separate `dragArea`, in these cases `liftArea` is used for both. The equation for the forces on the missile are the normal lift and drag equations:

$$L = ½ \rho v^2 * \text{liftArea}*\text{GLOBAL\\_LIFT\\_MULTIPLIER} * C_L(AoA)$$

$$D = ½ \rho v^2 * \text{dragArea}*\text{GLOBAL\\_DRAG\\_MULTIPLIER} * C_D(AoA)$$

where $C_L(AoA)$ and $C_D(AoA)$ are the lift and drag coefficients at the missile's current AoA. Because the units of force in KSP are kN, `liftArea` and `dragArea` work out to be in terms of 1000 m² rather than something like m².

All atmospheric missiles use a simple proportional controller for flight control, the steering error in degrees, that is the angle between the forward vector and the target vector, is multiplied by `steerMult` to determine how much torque the missile should use to turn towards the desired target. This torque is the **control torque**. Higher `steerMult` values will result in a faster response by the missile, however, it also leads to the missile potentially overshooting the target and turning further than necessary, which in turn leads to oscillations. Look up proportional control theory for more details on this. `steerMult` is generally best kept as low as possible while still allowing the missile to maneuver as desired. The missile will try to point towards the target while staying below `maxAoA`.

Because the missile, like an arrow, is aerodynamically stable, there is a torque on the missile that wants to steer it towards the velocity/prograde vector, the flight controller also applies a torque to cancel this out, this torque is the **compensation torque**. The control torque is added with the compensation torque to get the final torque applied to the missile.

The total torque of the missile is limited by `maxTorque`. If the summed torque exceeds `maxTorque`, then first the control torque is reduced until the total torque is below `maxTorque`, if this isn't enough and the compensation torque still exceeds `maxTorque`, then it will be reduced until it is below `maxTorque`. While the missile is limited to stay below this point, at high speeds and low altitudes (or with a low enough `maxTorque` value) it is possible for this limit to occur at a very low AoA. In this case, `steerMult` values that worked well at higher AoA values may cause oscillations that can lead to the missile going out of control. As with all games (and simulations, for the most part), KSP takes a timestepping approach to simulate physics, meaning that we break time down into little steps and move forwards in time in these steps. Because of this, if the oscillations take less time to happen than each step, the controller may not have time to react to the changes, and the oscillations may get worse. If you see your missile losing control at high speeds and low AoA, particularly at low altitudes, and you see the torque value maxing out, first try reducing `steerMult` if possible. If this doesn't help, either try reducing the top speed of the missile, or increasing the `maxTorque`. If you still want the missile to be limited in performance at high speeds, check out `gLimit` in the [Advanced Atmospheric Flight Dynamics](#advanced-atmospheric-flight-dynamics) section.

To try and mitigate any oscillations, `aeroSteerDamping` may be used. This is completely independent of `maxTorque` and acts to oppose the missile's angular velocity. You can think of it as placing the missile in molasses, the faster it tries to turn, the more it resists. While this can allow for higher `steerMult` values to be used without oscillations, it **cannot** solve problems with the missile losing control at high speeds and low AoA, as it cannot react fast enough.

`maxTorque` is ramped up after launch using `torqueRampUp`, which is multiplied with the time after launch to get the current torque, until you reach `maxTorque`. Lower values allow for the missile to start maneuvering slowly after launch.

`maxTurnRateDPS` and `optimumAirspeed` are primarily used for AI decision-making (aside from orbital missiles). Missiles with higher `maxTurnRateDPS` will be prioritized by the AI for targeting aerial targets. It should be set to a value representatitive of the performance of the missile, remember that the turn rate of a vehicle is:

$$\dot\theta = \frac{a}{v}$$

where $a$ is the centripetal acceleration of the vehicle and $v$ is its velocity. For missiles, take the g capability of the missile, multiply it by 9.81 m/s and divide that by the `optimumAirspeed` of the missile to get a rough number you can use for `maxTurnRateDPS`. `optimumAirspeed` is used for missile dynamic range determination, firing lead determination and also for missile evasion. It should be the average expected speed of the missile.

For bombs, sometimes it's desireable not to use the full aerodynamic system, in which case `liftArea` can be set to 0 and instead, `useSimpleDrag` may be set to true. This allows for more accurate bomb trajectory estimation, as the simplified model is not dependent on the orientation of the bomb. The equation for drag here is:

$$D = ½ \rho v^2 * 0.008 * \text{partMass} * \text{simpleDrag} $$

where `simpleDrag` is used as a pseudo-drag coefficient and $0.008 * \text{partMass}$ is used as a pseudo-dragArea. Stability is provided by `simpleStableTorque` which applies a torque of:

$$\tau = D * \frac{\text{AoA}}{20} * \text{simpleStableTorque} $$

to oppose any deviation from the prograde/velocity vector. If the bomb has a deploy animation, like the SnakeEye bomb in BDA+, `deployedDrag` replaces `simpleDrag` after the deploy animation.

## Advanced Motor Configuration

Relevant Fields:
- `useFuel` - Boolean value, whether or not missiles should burn fuel
- `boosterFuelMass` - Mass of the booster fuel (in t) (**NOTE** for decoupling boosters, `boosterMass` is the dry weight of the booster and should *NOT* include this)
- `cruiseFuelMass` - Mass of the cruise motor fuel (in t)

If the missile should burn fuel as it fires its motor, `useFuel` should be set to true and `boosterFuelMass` and `cruiseFuelMass` should be specified. When a missile has these parameters set, the right click menu in the hangar will detail the missile's $\delta v$. Note that if one of the motors doesn't burn fuel (by setting its fuel mass to 0), it will **not** contribute to the $\delta v$ readout, even if it provides the missile with $\delta v$. If the missile throttles its motor, it will not burn for `boostTime`/`cruiseTime` but instead for however long the fuel lasts.

## Orbital Flight Dynamics

Relevant Fields:
- `maxTurnRateDPS` - For orbital missiles, this represents the maximum turn rate of the missile in °/s.
- `hasRCS` - Boolean, must be set to true if the missile has RCS thrusters
- `rcsThrust` - Thrust provided by the RCS thrusters in kN.

Orbital missiles, compared to atmospheric ones, are fairly simple. The boost and cruise stage configuration is identical to that of atmospheric missiles, as covered above. The missile will be able to use its RCS thrusters up until the end of the cruise stage.

## Advanced Atmospheric Flight Dynamics
Relevant Fields:
- `liftArea`/`dragArea` - Can have multiple values for boost, cruise (if `decoupleBoosters` is true), boost deploy (if a `deployAnimation` exists) and cruise deploy (if `cruiseDeployAnimation` exists).
- `maxTorqueAero` - **NEW FIELD** - Aerodynamic torque, given in units of kN-m / Pa (of dynamic pressure), multiple values for boost, cruise, boost deploy and cruise deploy
- `deployedLiftInCruise` - **NEW FIELD** - Boolean, whether or not to use the deployed values in the cruise stage
- `maxTorque` - Can have multiple values for boost, cruise and post-thrust stages
- `steerMult` - Can have multiple values for boost and cruise
- `gLimit` - Missile normal g limit
- `gMargin` - Allowable error in gLimit for aerodynamic efficiency

To differentiate from thrust-vectoring missiles, `maxTorqueAero` was added to BDA+. It represents the torque provided by aerodynamic control surfaces on the missile, replacing the legacy `maxTorque` which, when working on advanced missile configs, represents thrust-vectoring torque. The equation used is:

$$\tau_\text{aerodynamic} = ½ \rho v^2 * \text{maxAeroTorque}$$

Because this grows with velocity squared, generally it's a good idea to either set it based on desired torque at `optimumAirspeed` at sea level (where $\rho = 1.225 m^3$), or to set it based on desired torque at a minimum control speeed. Missiles with `maxAeroTorque` set will not generally be torque limited at higher speeds and `gLimit` should be used to limit the missile's maneuverability at high speeds.

For advanced aerodynamic models, `liftArea`, `dragArea`, `maxTorqueAero`, `maxTorque` and `steerMult` all support multiple values to specify the missile's flight model at different stages in flight, formatted as comma separated numbers.

For the aerodynamic terms, `liftArea`, `dragArea` and `maxTorqueAero`, you can input up to 4 values. The first value is used in the boost stage, then, if a booster is dropped (via `decoupleBoosters`), the second value will be used. The third and fourth values are **added** to the current `liftArea`/`dragArea`/`maxTorqueAero` when the deploy animation and cruise deploy animation play. If the boost deploy values should *also* be used in the cruise stage (for example, if the missile doesn't drop a booster, or if the cruise deploy animation deploys a separate pair of wings that don't replace the deploy animation's) then `deployedLiftInCruise` should be set to true, otherwise the value is lost once the boost stage is over. Note that if you don't want to use one of the values, you can simply set it to -1 or 0, but you cannot skip a value, I.E. if your missile doesn't drop a booster but it does have a deploy animation, you still have to write `1,-1,1`.

You can input up to 3 values in `maxTorque`, as it is used to represent thrust-vectoring or some kind of RCS attitude control system. The first value is used during the boost stage, the second during the cruise stage and the third after the cruise stage ends.

For `steerMult`, as missile mass and characteristics might change between the boost and cruise stages, you can input two values, the first is used during the boost stage and the second is used after the boost stage ends.

Missiles can make use of the g-limiter by setting a `gLimit`, this will also enable advanced guidance behavior, where there different guidance laws can fly the missile based on g-commands which allow for much more efficient flight profiles. While the missile flight model will stall at 30° of AoA, while the motor is still firing, some missiles have enough thrust to pull higher g-loads than what would be possible purely aerodynamically by going to higher AoAs. This however, comes at the cost of stalling the missile and massively increasing drag, `gMargin` allows the missile to under-steer up to `gMargin` g's in order to remain aerodynamically efficient. When a g-command that exceeds the maximum g's the missile can pull while remaining efficient by more than `gMargin`is requested, the missile will be allowed to make that tighter turn. Generally speaking, it is better to use a more efficient guidance profile than to rely upon `gMargin`, however.

## Maneuver Envelope Plotter

It's difficult to wrap one's mind around a missile's maneuver capability from just the equations of parameters. To allow mod authors to more easily understand the limits of their missiles, the `BDArmoryMissileManeuverEnvelopePlotter.py` script was created. Found in the `GameData/BDArmory/Scripts` folder, this python code provides a text-UI based plotter for a given missile's various performance parameters.

To run the file, the user must install Python, numpy and matplotlib, if you're unfamiliar with this process there are many tutorials online which detail this process for your specific OS. Once installed, simply run the file like any other Python script. This will lead to the main screen. The program comes preloaded with a config based on the default AIM-120 in BDArmory and `GLOBAL_LIFT_MULTIPLIER` and `GLOBAL_DRAG_MULTIPLIER` values that reflect the default BDArmory settings.

The plotter uses a simplified Kerbin atmospheric model, which approximates Kerbin's atmospheric density up to an altitude of 37,000 m. For use with other bodies (or modified Kerbin atmospheres), the function on line 66 of the file must be modified to reflect the desired atmosphere.

To plot the graphs, use the `plot` or `p` command, which will first perform the necessary calculations and then plot the 5 different graphs the program offers: the achievable g-loading, instantaneous turn rate, AoA limit, required torque, and torque margin. These are plotted for altitudes from 0 m up to `maxAltitude` and airspeeds from 0 m/s up to `maxAirspeed`, with `numAlt` being the number of altitude intervals to plot at and `numAirspeed` being the number of airspeed intervals to plot at. Note that larger numbers here will slow down the calculation! If desired, instead of 3D plots, 2D plots at a specific altitude or airspeed are also available by setting `numAlt` or `numAirspeed` to 1, which will plot a 2D curve at the given `maxAltitude` or `maxAirspeed`. Note that for airspeeds less than 100 m/s we don't plot the instantaneous turn rate as this leads to considerable spikes that make understanding the rest of the graph difficult.

The achievable g-loading plot is the main output of this program, this shows how many g's the missile can pull at a given altitude and airspeed, which corresponds to its maneuverability at those conditions, higher g's being better. To increase a missile's g capability, there are two options, either increase the `liftArea` or, for missiles with high thrust still firing their motors, increase the `maxAoA`. Both options increase drag (if no separate `dragArea` is used, if one is used, the former option doesn't increase drag), generally speaking the latter option will severely increase drag, however.

The instantaneous turn rate plot shows what the missile's maximum turn rate in °/s at a given altitude and airspeed. Higher is better, of course. You will notice that the maximum is actually often at lower altitudes and airspeeds for most BDA missiles under thrust. Recall that the instantaneous turn rate of a missile is:

$$\dot\theta = \frac{a}{v}$$

where $a$ is the acceleration and $v$ is the velocity. Intuitively, this makes sense, the faster you go, the more force you need to turn. For high thrust missiles still firing their motors, this means that at low speeds, they can make incredibly tight turns (how useful this is, however, is a different story). You will see, though, that as speed increases, at some point, the lift force becomes much greater than the engine thrust and it can counteract this inverse proportionality, and the turn rate will start increasing again. With a `gLimit`, however, this is only up to a certain point, when you reach the missile's `gLimit` and your missile has to decrease its turn rate to avoid exceeding `gLimit`. Careful balancing of `liftArea`, `thrust` and `gLimit` will allow you to adjust the missile's flight performance to your liking.

The max AoA plot is fairly straightforwards. It represents the max allowable AoA of the missile at any given condition, when not g-limited or torque limited, the missile will be limited to `maxAoA`. At higher airspeeds and lower altitudes, either the g or torque limiter will activate and clamp that limit down.

As previously discussed, torque is another limiting factor for missile maneuverability. Understanding the limitations brought on by `maxTorqueAero` can be difficult, and coming up with good values for it even moreso. To that end, the program will plot both the required torque for max instantaneous turn rate at given conditions, and, to allow a better understanding of when a missile is torque limited, the torque margin. The torque margin plot shows how much excess torque is available to the missile, at points where this plot reads 0, the missile becomes torque limited. By inputing an excess `maxTorque` value, you can read the required torque plot to give you an idea of how much torque you need at a given altitude/airspeed and inform your choice of `maxTorqueAero`. Then, you can test this value out with your desired `maxTorque` value, and see if the performance meets your requirements.

An additional plot will appear if your missile encounters conditions where it may potentially lose control, primarily at higher speeds and lower altitudes. This plot is not an absolute indicator of a potential problem, but you should test fire your missile at these conditions and see if the controller is able to keep the missile under control.