This is a design specification for a model structure designed to be more extensible than Kronecker models. This design spec originally was written using "the new model" everywhere. This was becoming a pain. I know understand why new things get code names. I will be referring to this structure as code name "Biolucia" for lack of a better name. Whether or not this ever gets implemented in a way that can be merged into Kronecker is remains to be. The goal is to design a replacement for the `.f`, `.u`, `.s`, etc. interface that sits between the model functions and the analysis functions. This interface is baked into the relationship between models, experimental conditions, and observations. Changing this interface would break all of Kronecker at a level that it would unrecognizable as Kronecker, but I'm not going to concern myself with that here. Maybe it will be "Kronecker 2.0". Maybe it will be "Biolucia 1.0". But how would we design a biological modeling toolbox if we started from scratch today? Can we cover more use cases easier without losing functionality that currently exists in Kronecker?

## Basic structure
"Biolucia systems" refers to both models and experimental conditions which are the same type. The main aspect of a Biolucia system is a vector of named components. Components are (1) constant (the only kind that can be fit), (2) rules (simple expressions of other components), (3) states (which have an ODE expression and a vector of doses (which has a time and an expression of other components)).

```
System
  .parts : Array[Component]

Component of Constant|Rule|State
  .name: String

Constant
  .name: String
  .value: Float64

Rule
  .name: String
  .value: PiecewiseAnalytic

State
  .name: String
  .initial: AnalyticExpression
  .doses: Array[Dose]
  .ODE: PiecewiseAnalytic

Dose
  .time: Float64 # This could be an expression of Constants
  .value: AnalyticExpression

PiecewiseAnalytic
  .parts: Array[AnalyticSegment]

AnalyticSegment
  .start: Float64
  .stop: Float64
  .expression: AnalyticExpression
```

**Why do I use `PiecewiseAnalytic` instead of arbitrary functions?** Because ODE integrators require analytic expressions between known discontinuities.

**Why is there a separate initial condition?** For normal simulation, an initial condition is identical to a dose given at time 0. However, when running to steady-state these are quite different. Kronecker handles this by having different types of experiments. I haven't figured out how to do this well in Biolucia. Maybe there needs to be a separate experimental condition type just to hold the steady-state flag...

## Simulation
While a Biolucia system may have missing components, only a system that is internally consistent can be simulated. An internally consistent Biolucia system contains all the information necessary to give every component a definite value at time from 0 to infinity, just like `m` and `con` in Kronecker currently.