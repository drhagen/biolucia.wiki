This is a design specification for a model structure designed to be more extensible than Kronecker models. This design spec originally was written using "the new model" everywhere. This was becoming a pain. I now understand why new things get code names. I will be referring to this structure as code name "Biolucia" for lack of a better name. Whether or not this ever gets implemented in a way that can be merged into Kronecker is remains to be. The goal is to design a replacement for the `.u`, `.y`, `.k`, `.s`, `.q`, `.h` interface that sits between the model functions and the analysis functions. This interface is baked into the relationship between models, experimental conditions, and observations. Changing this interface would break all of Kronecker at a huge level, but I'm not going to concern myself with that here. Maybe it will be "Kronecker 2.0". Maybe it will be "Biolucia 1.0". But how would we design a biological modeling toolbox if we started from scratch today? Can we cover more use cases easier without losing functionality that currently exists in Kronecker?

## Models
"Biolucia systems" refers to both models and the model variant held by an experimental condition. The main aspect of a Biolucia system is a vector of named components. Components are (1) constant (the only kind that can be fit), (2) rules (simple expressions of other components), (3) states (which have an initial condition and an ODE expression and a vector of doses (which has a time and an expression of other components)).

A model is intended to capture the part of a biological system that is invariant to the experimental conditions. The line between model and conditions is admittedly a bit fuzzy.

```
Model
  .parts: Array[Component]
  .events: Array[Event]

Component of Constant|Rule|State
  .name: String

Constant
  .name: String
  .value: Float64
  .additive: Boolean

Rule
  .name: String
  .value: PiecewiseAnalytic
  .additive: Boolean

State
  .name: String
  .initial: Initial
  .doses: Array[Dose]
  .ode: Ode

Initial
  .value: AnalyticExpression
  .additive: Boolean

Dose
  .time: Float64 # This could be an expression of Constants
  .value: AnalyticExpression

Ode
  .value: PiecewiseAnalytic
  .additive: Boolean

Event
  .trigger: PiecewiseAnalytic
  .direction: down|up  # This could be eliminated if we forced users to use -1 for one direction
  .include_jumps: Boolean
  .effects: Array[Effect]

Effect
  .target: String
  .value: PiecewiseAnalytic

PiecewiseAnalytic
  .segments: Array[AnalyticSegment]

AnalyticSegment
  .start: Float64 # Could be expression of Constants
  .stop: Float64 # Could be expression of Constants
  .expression: AnalyticExpression
```

> **Why is everything `PiecewiseAnalytic` instead of arbitrary functions?** Because ODE integrators require analytic expressions between known discontinuities. I think this is the most general function that can be differentiated and integrated.

> **Why is there a separate initial condition?** For normal simulation, an initial condition is identical to a dose given at time 0. However, when running to steady-state these are quite different. Kronecker handles this by having different types of experiments. I cannot think of a way out of this.

> **Aren't constants a subset of rules?** Yes, except that gradients and fitting can only be applied to constant components. I could let gradients be applied against any component and simply force them to be constant like the fitting algorithm applying its own variant. But if it could vary what value would be used? The value at x(0)? What about when `SteadyStateExperiment`s are applied?

> **Why isn't there a "both" for an effect-driving events?** It interacts badly with triggers that don't cross, but just barely touch. I'm not sure if this is meaningful in a floating point situation anyway, except for doses resetting a value exactly to a particular value. It is trivial to emulate it by adding two events both up and down.

> **Why don't events have names?** The reason that parts have names is so that they can be referred to by other parts so that math can be done on them. They also have names so that they can be referred to in the output of a simulation to get the values are particular times. It is not clear what value an event should have at any particular time. There are two possibilities: (1) number of events up to that time, or (2) time of last event with NaN at time 0. Any event could have a effect that records either of these (`last_event = t`, `n_events += 1`). It is not clear if events should automatically store either of these.

> **Is there a way to remove events or doses?** Not directly. The event or dose will have to depend on a state and that state will have to be zeroed-out in order to emulate removal by a variant.

## Experiments
Experimental conditions conceptually capture the different situations under which the system of interest can be studied.

```
Experiment
  .simulate: Model => Simulation

InitialValueExperiment satisfies Experiment
  .simulate: Model => Simulation
  .variant: Model

SteadyStateExperiment satisfies Experiment
  .simulate: Model => Simulation
  .starter: Model
  .variant: Model

PeriodicExperiment satisfies Experiment
  .simulate: Model => Simulation
  .period: Float64 # Can this be determined automatically?
  .variant: Model
```


## Simulations
While a Biolucia system may have missing components, only a system that is internally consistent can be integrated. A model may anticipate a particular component to be supplied by an experiment, and the variant in an experiment may refer to components in the model. Just like `m` and `con` in Kronecker currently, a model and an experiment provide all the information necessary to give a value to every component of the system from 0 to infinity.

`Experiment.simulate` provides a `Simulation` object that lazily integrates to any needed value from 0 to infinity. To efficiently regenerate previously queried timepoints, it stores the entire solution much in the way that `SimulateSystem(m,con,tF)` does in Kronecker. This would useful for playing around at the command line.

```
Simulation
  .matrix_values(when: Float64, which: String) -> Float64
  .matrix_values(when: Float64, which: Array[String]) -> Array[Float64]
  .matrix_values(when: Array[Float64], which: String) -> Array[Float64]
  .matrix_values(when: Array[Float64], which: Array[String]) -> Array[Array[Float64]]
  .matrix_values(when: Float64) -> Array[Float64]
  .matrix_values(when: Array[Float64]) -> Array[Array[Float64]]
```

As a side note, this also eats all the computational cost of combining the model with the experimental variant and recompiling, a cost which will be nontrivial in Biolucia. Biolucia will at least need to save these systems in order to do things like fitting, which requires doing repeated simulations with similar systems. More likely, Biolucia will probably require some kind of application-wide memoization of compiled systems in order to be fast.

> **What should happen if a system is not internally consistent?** (1) throw an error, (2) provide 0 for all undefined names, (3) provide NaN for all undefined names, (4) delete components with invalid references. (1), (3), and (4) are safe. It would be pretty easy to write a function that converted a model from (1) to either (2), (3), or (4), but I think that the behavior of (3) might be useful if someone was quickly testing a part of a large model and did not want to supply all the complimentary components. I lean toward (1).

> **Why is `when` before `which`?** There is a sensible default for `which` (everything), but not a sensible default for `when` because the integrations have not yet been performed. Also, numpy is in row major order so it is more sensible for each time point to be a row because the time points are how they are fetched. The first parameter should refer to the row index (time) and the second parameter should refer to the column index (observable). This will also fit nicer into a table that has the species names as column names. Because of the natural default, this is how the arguments to `observationAll`'s object in Kronecker work, though it flips the output matrix because Matlab is in column major order.


## Observations
The mathematically meaningful definition of observation schemes is that they take a simulation and define a probability distribution on a vector of measurements. Strictly speaking the measurements do not have be discrete, but the math is super hard if they are continuous, the computation super hard if they are continuous, continuous observations are not very useful in practice, and they can be emulated through discretization anyway.

```
Observation
  .probability(simulation: Simulation, measurements: Array[Float64]) -> Float64
  .sample(simulation: Simulation) -> Array[Float64]
```

Observations can have covariance and technically any distribution so they cannot be built up solely from individual measurements. However, observation schemes can always be easily combined by multiplying the probabilities.

It is not clear how much of the internals can be computed automatically with analytic derivatives. It may not be trivial to efficiently sample from an analytic expression. If the analytic expressions have the same form as those in models, then this requires one variable for each observation point, which may get kind of tedious even if automatically generated. The analytic expressions could be expanded to allow array calculus, which would reduce the amount of expression manipulation that needed to be done. But if array variable were allowed in systems, it would complicate the simulation without much benefit. We probably need to allow array calculus in observation schemes, but not let it cross into simulations.

### Fisher information
In Kronecker, the Fisher information is a method of the observation scheme that has the sensitivities as its only argument. This was because the Fisher information was added before the probability and is not needed once we have that and its derivatives. The Fisher information matrix is an expectation with respect to parameters of the second order derivative with respect to parameters of log_probability:

```
F(k) = E(logp_dkdk(ybar(k), ybar_dk(k), ybar_dkdk(k)), k)
```

We typically assume that the Fisher information is approximately constant over the parameter space and compute only the point estimate. The `fisher_information` function should take a flag that chooses between a point estimate (the default) and a Monte Carlo computation of the full Fisher information. Either way, this may or may not require the second order derivatives, but that's the beauty of the simulation object—the observation will only query `system_curvature` if it needs it.