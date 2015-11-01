To directly write a Biolucia model, we can define a model file like this. It for writing ODE models, and is not particularly effective at writing biological models because it cannot process reactions as single units:

```
# The * indicates initial condition
A* = 1
B* = 2
C* = 0

kon = 0.1
koff = 0.2

# The ' indicates an ODE
A' = - kon * A * B + koff * C
B' = - kon * A * B + koff * C
C' = kon * A * B - koff * C
```

This model has 5 parameters `A`, `B`, `C`, `kon`, `koff`.

This model could be written slightly differently:

```
A* = 1
B* = 2
C* = 0

# The right-hand side is a decimal literal, so these are Constants
kon = 0.1
koff = 0.2

# The right-hand side is an expression, so this is a Rules
equilibrium_reaction = - kon * A * B + koff * C
A' = equilibrium_reaction 
B' = equilibrium_reaction 
C' = -equilibrium_reaction 
```

This is all one has to write to create a variant that changes the initial condition of `A`:
```
A* = 2
```

This is what one has to write to model an experimental technique that slowly destroys a little bit of `C` while measuring it:
```
# The += sets the additive flag, which prevents the ODE from overwriting the existing one
C' += - 0.05 * C
```
