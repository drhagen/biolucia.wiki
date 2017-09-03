`t`: the time, a scalar.

`k`: the parameters, a vector of length `nk`.

`x(t, x, k)`: the states of the ODE, an implicit function returning a vector of length `nx`, which is obtained as the solution to the initial value problem below.

`x0(k)`: the initial conditions, a function returning a vector of length `nx`

`f(t, x, k)`: the ODE system, a function returning a vector of length `nx`.

`y(t, x, k)`: the output of the system, a function returning a vector of length `ny`.

`d(t, x, k)`: the dose, a function returning a vector of length `nx`. This function is needs only to be defined at prespecified dose times.

`e_i(t, x, k)`: the event detector, a function returning a scalar. There are `ne` event detectors. Associated with each event is a direction.

`j_i(t, x, k)`: the event effect, a function returning a vector of length `nx`. Each one is associated with a specific `e_i`.

### Supplying discontinuities and doses

For the purpose of Biolucia, a discontinuity is a time point where any derivative has a discontinuity, i.e. where `f` is not smooth. Where there are discontinuities, the integration must be done piece-wise or the integrator cannot guarantee the accuracy of the solution. While a Biolucia model can only only be defined with a finite number of discontinuities, the Biolucia integrable can support infinite discontinuities (like a sawtooth function) because discontinuities are provided via an object that returns on demand the discontinuities required for simulation up to a certain time point. For any time point, it must be possible to return the time of the next discontinuity. Discontinuities other than those at fixed time points are not supported. Currently, `f` must be right-continuous; it remains to be decided if this restriction is desirable or if the integration should completely jump over the discontinuity.

Like discontinuities, only a finite number of doses can be defined on a Biolucia model but an infinite number of doses can be defined for a Biolucia integrable. Unlike discontinuities, it is only necessary to be able provide doses up to and including a time point.

### Solving

Between doses, events, and discontinuities, the states `x` are obtained by solving the initial value problem:
```
x(0) = x0(k)
dx/dt = f(t, x, k)
```

The jacobian `df/dx(t, x, k)` is supplied to the integrator to increase the efficiency of stiff integrations.

The integration is bounded an epsilon before any discontinuity. The integration is immediately restarted at the discontinuity.

The integration is also stopped and restarted at any dose time. The state of the system at restart is the value returned by `d`.

If any event detector function changes sign to matches its direction, then the event is said to have fired. Integration halts and is restarted after applying the corresponding `j_i` function.

### Outputs

There is one output for each `Component` of the model. For `State`s, the corresponding value in `x` is merely echoed. For `Constant`s that are parameters, the value in `k` is echoed. `Constant`s that are not parameters are merely constant. And `Rule`s are calculated according to their function.

The output vector is also indexable by the string name rather than by position. This way, outputs can be used in any particular order and not all outputs need to be evaluated at any particular time.