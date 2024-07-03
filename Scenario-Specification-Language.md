Concretize provides an expressive high-level abstract scenario specification language to describe the requirements on the scenarios desired.

The exact, complete grammar is available at [src/language/grammar.tx](https://github.com/ArenBabikian/concretize/blob/main/src/language/grammar.tx). The language is defined using the [textX](https://textx.github.io/textX/) metalanguage, which has a syntax similar to that of [Xtext](http://www.eclipse.org/xtext/).

A specification in this language contains three parts: (1) parameters, (2) actors, and (3) constraints. In the current implementation of the tool, they need to be written in the aforementioned order.

# Parameters

At the start of the specification, you can define several parameters in the format of
```
Param <key>: <value>;
```
to specify the general setup of the generation process (which is independent from the scenario specification).

Parameters can be used to customize the following scopes:

## Approach

The parameter `approach` specifies whether to use the metaheuristic search (MHS) or the complete solver. The value can be either `"mhs"` or `"complete"`, e.g.,

```
Param approach: "mhs";
```

## Scenario Generation Process

- `map`: The map where the scenario takes place, e.g.,
```
Param map: "Town05";
```

- `num_of_scenarios`: The number of scenarios to be generated. The value has to be an integer, e.g.,
```
Param num_of_scenarios: 2;
```

### For the MHS Solver Only

- `algorithm_name`: The name of the specific metaheuristic search algorithm to be used, e.g.,
```
Param algorithm_name: "nsga2";
```

- `timeout`: The timeout for the search. The value has to be an integer denoting number of seconds.

### For the Complete Solver Only

- `junction`: The ID of the junction on the map where the behavior takes place, e.g.,
```
Param junction: 2240;
```

## Visualization

- `color_scheme`: The scheme for the colors of the actors, e.g.,
```
Param color_scheme: "default";
```

- `zoom_diagram`: Whether to zoom the diagram. The value is either `true` or `false`.

### For the Complete Solver Only

- `hide_actors`: Whether to hide actors. The value is either `true` or `false`.

- `show_maneuvers`: Whether to show maneuvers. The value is either `true` or `false`.

- `show_exact_paths`: Whether to show the exact paths. The value is either `true` or `false`.

# Actors

All actors (cars and pedestrians) that will appear in the scenarios need to be explicitly defined in this section.

For each actor, we first need to declare its type (either `Car` or `Pedestrian`) and its name (as identifiers for the constraints to reference), e.g.,

```
Car c1;
```

It is also possible to add (optional) attributes to actors, following the declaration as above. Available attributes include the following (note that in the current implementation of the tool, the attributes have to be defined in the following order):

- `isEgo` (for `Car` only): Whether the actor is the *ego* car, which, in the case of dynamic scenarios, means the (autonomous) car that is being tested and analyzed. There must be exactly one ego actor in the scenario. Analysis of simulation results will mostly emphasize the ego car. If the car is an ego car, we simply need to write `isEgo;` after the declaration, e.g.,
```
Car c1;
    isEgo;
```

- `color` (for `Car` only): If this attribute is specified, in the scenarios generated, the actor will be shown in the given color, e.g.,
```
Car c1;
    isEgo;
    color: red;
```

- `speed`: The speed the actor is at, which can be a specific constant value, a function of time, or a function of the road component, e.g.,
```
Pedestrian p1;
    speed: 5;
```

# Constraints

Constraints specify the requirements of the placement or the behavior of the actors defined, in the form of binary relations:

```
constraint(source, target);
```

There are two types of constraints: static and behavior.

## Static Constraints (for MHS Solver Only)

To generate the initial configuration of the scene, the user defines *static* constraints, which are handled by the MHS solver, including

- Position Constraints
  - `hasToLeft(source_actor, target_actor)`: The `source_actor` has the `target_actor` to the left.
  - `hasToRight(source_actor, target_actor)`: The `source_actor` has the `target_actor` to the right.
  - `hasInFront(source_actor, target_actor)`: The `source_actor` has the `target_actor` in front.
  - `hasBehind(source_actor, target_actor)`: The `source_actor` has the `target_actor` behind.

- Distance constraints
  - `distClose(source_actor, target_actor)`: The `source_actor` is close to the `target_actor`.
  - `distMed(source_actor, target_actor)`: The `source_actor` is of medium distance to the `target_actor`.
  - `distFar(source_actor, target_actor)`: The `source_actor` is far from the `target_actor`.

- Placement constraints
  - `onRegion(source_actor, target_region)`: The `source_actor` is on the `target_region`. The target can be either a *region type* (e.g., `Junction`, `Road`, `Walkable`, `Drivable`) or the ID of a *specific region* on the map.

## Behavior Constraints (for Complete Solver Only)

For the dynamic behavior that will take place as the scenario progresses, the user defines *behavior* constraints, which are handled by the complete solver, including

- `doesManeuver(source_car, target_maneuver)`: The `source_car` performs the `target_maneuver`. The target can be either a *maneuver type* (e.g., `left_turn`, `right_turn`) or the ID of a *specific maneuver*.

- `collision(source_actor, target_actor)`: The `source_actor` and the `target_actor` will collide.