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

## Transforms

