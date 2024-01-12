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
    containers { // 5) containers configuration block
        container<Long> { // 6) the configuration block of a specific container with the Long type
            bindToResource()
        }
    }
    threads { // 7) event-threads configuration block
        eventThread<SetLong>() bind { state: Long, event -> // 8) event handler
            event.new
        }
    }
}
```

The following example demonstrates the creation of a scope (2) named "example." The name of the scope serves as a unique key used to access that particular scope. Inside the configuration block of the scope, there are configuration blocks for the components of the scope (3) (5) (7).


The resources block (3) describes the configuration of resources. The role of resources in the system is to provide pre-configured data of a known type. Currently, there is a restriction that a resource must be unique within a single scope. There is a type of resource that provides access not to a specific value but to a stream of data values of a specified type (4). Information about resources and their types will be further detailed in other sections.

Event threads are a mechanism for declaring and configuring event handlers (7). Each handler expects messages of a specific type (1) (6). Details about event handling methods will be provided later.
