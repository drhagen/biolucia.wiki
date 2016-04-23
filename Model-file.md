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

This is how one would define doses. Note that the initial condition is different from value at time 0, which is needed by steady-state experiments:

```
A(0) += 1
A(24) += 1
A(48) += 1
```

Here is to define a dose scheme that can be fit to data (or turned off by another variant because doses cannot themselves be deleted):

```
dose = 1
A(0) += dose
A(24) += dose
A(48) += dose
```

This is what one has to write to model an experimental technique that slowly destroys a little bit of `C` while measuring it:
```
# The += sets the additive flag, which prevents the ODE from overwriting the existing one
C' += - 0.05 * C
```

### Past references

It is entirely reasonable to allow references to specific time points in the past like this:

```
x(10) += z(9)
```

because that is identical to this:

```
temp = 0
temp(9) += z
x(10) += temp
```

In the first case, we can throw an error if the order is messed up, while in the second case the user must be careful. Also, he must create the dummy species himself. It would be nice if Biolucia did it for him.

### Delayed references

It is also possible to allow references in continuous expressions to past states like this:

```
z = y(t-1.5) + x(t-1.2)
x' = z(t-2.5)
```

Solving such systems requires a delay differential equation solver. It also requires that the system be defined before t=0. This added complexity is probably not worth adding to Biolucia.