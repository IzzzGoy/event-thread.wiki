
Event handlers or Event Threads are methods for processing events that enter the scope. They are implemented as a list of handlers for a specific type of event. Event processing is done by sequentially passing the event object to each handler in the list.

## Events

There is a single global marker interface describing an event: Event. This interface is subdivided into two other marker interfaces: StrictEvent and ExtendableEvent. StrictEvent implies that event handlers processing events of this type will expect an object of only the specified event type. On the other hand, ExtendableEvent provides the ability to use a single handler for all events implementing this type.
```kotlin
data object FirstEvent : StrictEvent
open class OtherEvent : ExtendableEvent
data class ThirdEvent(val filed: String) : OtherEvent()
data class FourEvent(val filed: String) : OtherEvent()

scopeBuilder("name") {
    threads {
        eventThread<FirstEvent>() { 
            //Will work
        }
        eventThread<OtherEvent>() { 
            //Will be executed for OtherEvent itself but can process ThirdEvent and FourEvent too
        }
    }
}
```

The reason for such division lies in optimizing event processing and the ability to provide users with a more versatile toolkit for fine-tuning the scope and its behavior.

## Events impact

Currently, there are several types of event processing:

1. Basic.
2. Trigger.
3. Mutation.
4. Interaction.

The basic event handler is declared once (at the current moment) and provides access to the event as an argument to the handler function. Since all processing occurs in the context of the event bus, this handler allows interaction with it. The suggested use case is testing the functionality of the event thread. For other scenarios, it is recommended to use different types of handlers depending on the task specification.

Example:
```kotlin
eventThread<Event> {
    // handler
}
```


A Trigger is a handler that, upon completion, must return an event that will be executed next. This forms a chain of interactions within the scope. Additionally, this type of handler serves as a means to describe branching logic in the process. Recommended use cases include describing business logic and handling one-time events.

Example:
```kotlin
eventThread<Event>() trigger { event ->
    if(someFunction(event.payload)) {
        FirstEvent
    } else {
        SecondEvent
    }
}
```

Mutation is a type of event handler that, unlike a trigger, generates a new state for the data container. Consequently, it processes not only the event but also the current internal state of the container. Based on this, the use case for this handler is to modify the state of a container, which will then notify all its subscribers of the new state.

Example:
```kotlin
resources {
    register {
        cacheJsonResource("int", 1, Json)
    }
}
containers {
    container<Int> {
        bindToResource()
        coroutineScope {
            CoroutineScope(Dispatchers.Main.immediate)
        }
        watcher {
            Logger.d("STATE_START") { it.toString() }
        }
    }
}

threads {
    eventThread<SetInt>() bind { state: Int, event ->
        state + event.int
    }
    eventThread<Counter>() bind { state: Int, _ ->
        state + 1
    }
}

```
Interaction is an extremely specific type of event handler. It possesses all the properties of the basic handler but also has access to the current internal state of a specific container. Recommendations for usage are the same as for the basic handler.

Example:
```kotlin
eventThread<Event>() tap { state: Int, event ->
    // handler
}
```
