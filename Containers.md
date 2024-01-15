Containers are an abstraction over a certain variable. Since the architecture for which this framework is used is not explicitly defined, there are several approaches to interacting with containers.

1. Retrieving the current value of the variable.
2. Obtaining a stream of states for the variable, with the option to subscribe to this stream.

Based on this, the most optimal way to initialize a container is wrapping it around an observable resource.

```kotlin
scopeBuilder(name) {
    resources {
        register { // 1) register observable resource 
            cacheJsonResource("int", 1, Json)
        }
    }

    containers {
        container<Int> {
            bindToResource() // bind to resource with type Int
            coroutineScope { // сonfiguring the coroutine scope where data updates
                CoroutineScope(Dispatchers.IO)
            }
            watcher { // сonfiguring watcher for outer state
                Logger.d("STATE_START") { it.toString() }
            }
        }
    }
}
```


## Transforms and state types

It is also worth noting the existence of two states for the container. The internal state reflects the state of the resource wrapped by the container. Even in cases where the container is created without specifying a resource using the function `container(initial) { ... }`, the resource is implicitly created. All modifications to the container's state interact with the internal state.

The need for allocating an external state is driven by the ability to interact with containers through the transformation mechanism. This mechanism applies a certain rule to the container's state, modifying it. The result of these interactions is the external state of the container. The calculation of the new external state occurs when the state of any of the interacting containers changes.

Example:
```kotlin
containers {
   container<Long> {
      bindToResource()
   }
   container<Int> {
      bindToResource()
      transform { other: Long, current ->
          current * other.toInt()
      }
   }
}
```