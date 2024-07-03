Concretize provides an expressive high-level abstract scenario specification language to describe the requirements on the scenarios desired.

The exact, complete grammar is available at [src/language/grammar.tx](https://github.com/ArenBabikian/concretize/blob/main/src/language/grammar.tx). The language is defined using the [textX](https://textx.github.io/textX/) metalanguage, which has a syntax similar to that of [Xtext](http://www.eclipse.org/xtext/).

A specification in this language contains three parts: (1) parameters, (2) actors, and (3) constraints. In the current implementation of the tool, they need to be written in the aforementioned order.

## Parameters

At the start of the specification, you can define several parameters in the format of
```
Param <key>: <value>;
```
to specify the general setup of the generation process (which is independent from the scenario specification).

Parameters can be used to customize the following scopes:

### Approach

The parameter `approach` specifies whether to use the metaheuristic search (MHS) or the complete solver. The value can be either `"mhs"` or `"complete"`, e.g.,

```
Param approach: "mhs";
```

### Scenario Generation Process

- `map`: The map where the scenario takes place, e.g.,
```
Param map: "Town05";
```

- `num_of_scenarios`: The number of scenarios to be generated. The value has to be an integer, e.g.,
```
Param num_of_scenarios: 2;
```

#### For the MHS Solver Only

- `algorithm_name`: The name of the specific metaheuristic search algorithm to be used, e.g.,
```
Param algorithm_name: "nsga2";
```

- `timeout`: The timeout for the search. The value has to be an integer denoting number of seconds.

#### For the Complete Solver Only

- `junction`: The ID of the junction on the map where the behavior takes place, e.g.,
```
Param junction: 2240;
```

### Visualization

- `color_scheme`: The scheme for the colors of the actors, e.g.,
```
Param color_scheme: "default";
```

- `zoom_diagram`: Whether to zoom the diagram. The value is either `true` or `false`.

#### For the Complete Solver Only

- `hide_actors`: Whether to hide actors. The value is either `true` or `false`.

- `show_maneuvers`: Whether to show maneuvers. The value is either `true` or `false`.

- `show_exact_paths`: Whether to show the exact paths. The value is either `true` or `false`.
