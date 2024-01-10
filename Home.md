## Intoduction

### Main concepts

This framework provides a toolkit for implementing architectures of application systems. The foundation of the framework is an event-driven system built around isolated data containers.

Basic usage:

``` kotlin
// 1) define event
data class SetLong(val new: Long) : StrictEvent
// 2) define scope with name - "example"
scopeBuilder("example") {
    resources { // 3) resource configuration block
        register { // 4) the configuration block of a specific resource with the Long type
            flowResource(120L)
        }
    }
    containers {
        container<Long> {
            bindToResource()
        }
    }
    threads {
        eventThread<SetLong>() bind { state: Long, event ->
            event.new
        }
    }
}
```


