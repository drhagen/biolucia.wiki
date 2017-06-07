Biolucia uses multiple dispatch in its simulation functions in order to match models and experiments to the correct methods needed to simulate them. This makes it possible for users of Biolucia to add either new model types or new experiment types.

The `simulate` function has a monkey-patched member `dispatcher`, which is an instance of `Dispatcher` class from the `multipledispatch` package:

```
def simulate(model: Model, experiments: Union[Experiment, List[Experiment]], **kwargs):
    if isinstance(experiments, Experiment):
        return simulate.dispatcher(model, experiments, **kwargs)
    else:
        return [simulate.dispatcher(model, experiment, **kwargs) 
                for experiment in experiments]

simulate.dispatcher = Dispatcher('simulate')
```

The body of the `simulate` function delegates to this dispatcher in order to perform the actual simulation. While the `simulate` function can take either a single experiment or a list of experiments, the individual methods only work with a single experiment. New methods should be registered for every possible pair of `Model` and `Experiment` subclasses.  The `register` decorator on `dispatcher` is one way to do this. Biolucia does this for all the `Model` and `Experiment` types built in:

```
@simulate.dispatcher.register(Model, InitialValueExperiment)
def simulate_analytic_initial(model: Model, experiment: InitialValueExperiment, *,
                              final_time: float = 0.0, parameters: List[str] = ()):
    system = model.update(experiment.variant)
    return BioluciaSystemSimulation(system, final_time, parameters)
```