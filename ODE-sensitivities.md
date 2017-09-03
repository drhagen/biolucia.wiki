The sensitivities advance between discontinuities, doses, and events with the following system of ODEs. Let `D` be the full derivative operator and `d` be the partial derivative operator.

```
Dx/Dk(0) = dx0/dk
D2x/dtdk(t,x,k,Dx/Dk) = df/dx(t,x,k) * Dx/Dk + df/dk(t,x,k)
```

The jacobian is supplied to integrator:

```
jacobian(D2x/dtdk)(t,x,k,Dx/Dk) = I(nk) kron df/dx(t,x,k)
```

### Discontinuities

The same discontinuities the apply to the ODE system apply to the ODE sensitivities. At discontinuities, the integration of the sensitivities is halted and restarted with the same state.

### Doses

The integration of the sensitivities is stopped for doses at the same dose times as the system. The new state of the sensitivities is given by the following equation:

```
Dx/Dk = dd/dk(t,x,k) * Dx/Dk + dd/dk(t,x,k)
```

### Events

There is no detection of events during the integration of the sensitivities. The ODE system must first be integrated and events detected in the system are converted to doses in the sensitivities. How to propagate the sensitivities through ODE events was first solved in [SloppyCell](http://sloppycell.sourceforge.net/devel.pdf) (note: equations 5 and 8 in the link contain errors).

Let `e` be the event function that fired and `j` be its effect function. Let `x_pre` be the states of the system before the effect is evaluated and `x_post` be the states after.

```
Dt/Dk = - (de/dk(t,x_pre,k) + de/dx(t,x_pre,k) * Dx/Dk) / (de/dt(t,x_pre,k) + de/dx(t,x_pre,k) * f(t,x_pre,k))

Dj/Dk = dj/dk(t,x_pre,k) + dj/dx(t,x_pre,k) * Dx/Dk + dj/dt(t,x_pre,k) * Dt/Dk + 
        + dj/dx(t,x_pre,k) * f(t,x_pre,k) * Dt/Dk

Dx/Dk = Dj/Dk - f(t,x_post,k) * Dt/Dk
```