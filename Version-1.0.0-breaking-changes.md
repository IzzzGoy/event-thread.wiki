## Resources

Now resources can be defined outside scope definition. Now it represents fabric functions for resource.
Difference between observable resource and value resource consists in ways to define resources.

```kotlin
val observebleExample by observable {
    flowResource(42)
}
val valueExample by resource {
    valueResource(42)
}
```

Using observable resource as value resource is avaible like in previos versions. 

For unwraping resources use next syntax:
```kotlin
someResource()()
/// or
someresource {
    ///pass params like in previos version.
}()
```
## Datacontaiers

With changing way to declare resources datacontainers was changed too.
```kotlin
val intContainer by datacontainer(intResource()) {  ///New way to define datacntainers
    coroutineScope {
        CoroutineScope(Dispatchers.IO)
    }
    watcher { Logger.d("TAG") { it.toString() } }
    transform(otherDC) { other, current ->          ///New way to define transforms
        current.copy(randomStaff = other)
    }
}
```

## Threads

New thread constructor with ability to pass some metadata:

```kotlin
thread<Event> {
    description { "Some event" }
    policy(Policy.public) 
}
```
Replacement for `trigger` and `bind` functions -> then { } and then(ds) { state, event -> }
```kotlin
/// Oldway
eventThread<SomeEvent>() trigger {
    AnotherEvent
} bind { state: SomeDC, event ->
    state.copy(....) 
}

///New way
thread<SomeEvent> {
///meta staff
}.then {
    AnotherEvent
}.then(someDC) { state, event ->     ///no need to provide type of state explicitly
    state.copy(....) 
}   
```

Consuming event handler now is special function operator `end`. 


```kotlin
/// Oldway
eventThread<SomeEvent> { ... }

///New way
thread<SomeEvent>().end { ... }
```