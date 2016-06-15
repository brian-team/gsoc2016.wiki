LEMS exporter - first attempt
=====

Here I describe shortly my implementation of Brian2 code to LEMS
file exporter.

Main functionality is in `create_lems_model` - function as input takes
Brian2 network or collects elements themselves and returns `lems.Model`.

```Python
    model = lems.Model()

    if type(network) is not Network:
        net = Network(collect(level=1))
    else:
        net = network

```

At the beginning of our model we add some units as Constants because all values taken
by LEMS statements need to be unitless. That's the way to overcome this problem.
Currently only those units are speicified which were needed. Next step would
be to create separate file with definition of most important units in similar way.

```Python
    model.add_constant(lems.Constant('mV', '0.001', 'voltage', symbol='mV'))
    model.add_constant(lems.Constant('ms', '0.001', 'time', symbol='ms'))    
```

Then we come to the main loop of the function. We iterate over all objects,
but consider only those of type `NeuronGroup`. At the beginning we create
`ComponentType`.

```Python
    for e, obj in enumerate(net.objects):
        if not type(obj) is NeuronGroup:
            continue
        ct_name = "neuron{}".format(e+1)
        component_type = lems.ComponentType(ct_name)
```

We gather all parameters from namespace. Current - working version - is implemented
as `namespace` dictionary. Only when we move to the *code generation mechanism*
that part will be changed.

```Python
        for param in _determine_parameters(obj.namespace):
            component_type.add(param)
```

Next, we add some common things for each neuron, like `spike` port.

```Python
        component_type.add(lems.EventPort(name='spike', direction='out'))
```

Next we create `Dynamics` starting from object definition and distinguishing
between differential equations and other types which do not need exposure.

```Python
        dynamics = lems.Dynamics()
        ng_equations = obj.user_equations
        for var in ng_equations:
            if ng_equations[var].type == DIFFERENTIAL_EQUATION:
                dim_ = _determine_dimension(ng_equations[var].unit)
                sv_ = lems.StateVariable(var, dimension=dim_, exposure=var)
                dynamics.add_state_variable(sv_)
                component_type.add(lems.Exposure(var, dimension=dim_))
            elif ng_equations[var].type in (PARAMETER, SUBEXPRESSION):
                if var == NOT_REFRACTORY:
                    continue
                dim_ = _determine_dimension(ng_equations[var].unit)
                sv_ = lems.StateVariable(var, dimension=dim_)
                dynamics.add_state_variable(sv_)
```

Initializing state variables on start.

```Python
        onstart = lems.OnStart()
        for var in obj.equations.names:
            if var in (NOT_REFRACTORY, LAST_SPIKE):
                continue
            init_value = obj.namespace['init'][var]  # initializers will be removed in the future
            if type(init_value) != str:
                init_value = brian_unit_to_lems(init_value)
            onstart.add(lems.StateAssignment(var, init_value))
        dynamics.add(onstart)
```

Next we add differential equation to our `Dynamics`

```Python
        for var in obj.user_equations.diff_eq_names:
            td = lems.TimeDerivative(var, renderer.render_expr(str(ng_equations[var].expr)))
```

But we need to consider two separate cases:

- with refractoriness

Here we create two regimes: *integrating* and *refractory*, also
specifying condition after *lastspike*. For some reason we need to assign
*lastspike* every time on start of *refractory* regime. I tried approach with
assigning it at the end of *integrating* but didn't work out.

```Python
            if obj._refractory:
                # if refractoriness, we create separate regimes
                # - for integrating
                integr_regime = lems.Regime(INTEGRATING, dynamics, True)  # True -> initial regime
                integr_regime.add_time_derivative(td)
                for spike_flag, oc in _event_builder(obj.events, obj.event_codes):
                    if spike_flag:
                        # if spike occured we make transition to refractory regime
                        oc.add_action(lems.Transition(REFRACTORY))
                    integr_regime.add_event_handler(oc)
                dynamics.add_regime(integr_regime)
                # - for refractory
                refrac_regime = lems.Regime(REFRACTORY, dynamics)
                # we make lastspike variable and initialize it
                refrac_regime.add_state_variable(lems.StateVariable(LAST_SPIKE, dimension='time'))
                oe = lems.OnEntry()
                oe.add(lems.StateAssignment(LAST_SPIKE, 't'))
                refrac_regime.add(oe)
                # after time spiecified in _refractory we make transition
                # to integrating regime
                ref_oc = lems.OnCondition('t .gt. ( {0} + {1} )'.format(LAST_SPIKE, brian_unit_to_lems(obj._refractory)))
                ref_trans = lems.Transition(INTEGRATING)
                ref_oc.add_action(ref_trans)
                refrac_regime.add_event_handler(ref_oc)
                dynamics.add_regime(refrac_regime)
```

- without refractoriness

In that case we add `td` directly to dynamics and don't care about *lastspike*.

```Python
                # here we add events directly to dynamics
                for spike_flag, oc in _event_builder(obj.events, obj.event_codes):
                    dynamics.add_event_handler(oc)
                dynamics.add_time_derivative(td)
```

Finally we can add component defined by `ComponentType` above and add all parameters
from `namespace` to it.

```Python
        component_type.dynamics = dynamics
        # adding component to the model
        model.add_component_type(component_type)
        obj.namespace.pop("init", None)                # filter out init
        model.add(lems.Component("n{}".format(e+1), ct_name, **obj.namespace))
```


Furthermore, two objects deserve more attention: `lems_units` and `lems_dims`. Both are defined
by a function implemented in `supporting` submodule. From `NeuroMLCoreDimensions`
we read all accepted by NeuroML dimensions and units. If those are not supported
we raise errors. In the future we could define our own dimension/unit in that case.

```Python
nml_dims = read_nml_dims(nmlcdpath=nmlcdpath)
nml_units = read_nml_units(nmlcdpath=nmlcdpath)
```

**TODO:**

- change exporter structure to class - it will allow to build lems and neuroml
models separately and merge it together;

- ~~build xml file with Constants~~

- support for unknown unit/dimension

- automatic tests ??
