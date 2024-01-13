Resources are a method of obtaining pre-configured objects of a certain class for use in a specific section of code. Conceptually, this mechanism is similar to the dependency resolution mechanism, and when using it, similar architectural solutions can be employed.

## Resources types

There are two types of resources - Basic and Observable. Basic resources provide access to a pre-configured object on demand. Observable resources, on the other hand, allow access not to a single object but to a stream of states of an object of a specified type.

The main purpose of resources is to provide objects of a certain type on demand. Additionally, for its declaration, a resource may require a certain set of resources and/or additional parameters.

Conceptually, a resource is an abstraction over a certain object, providing it regardless of the actual location of the object (whether it's in the device's RAM, in a file storage, on a remote server). This allows the framework user the flexibility to expand the available set of resource implementations according to their needs.

Access to resources can be granted anywhere in the configuration, but the provision of the object provided by the resource occurs lazily at the moment of the immediate execution of the code requesting the resource.

Attention! Due to existing limitations, the declaration of resources requires each declared resource to have a unique type. Re-declaring a resource with the same type will result in the resource being overwritten.

## Basic Resources

Basic resources are an implementation of the Resource<T> interface, where T is the type of the provided object. The basic function for creating such a resource is valueResource(value: T).

Example of usage:
```kotlin
scopeBuilder("example") {
   resources {
       register {
           valueResource("Hello world!")
       }
   }
}
```

## Observable resources

Observable resources are an implementation of the ObservableResource<T> interface. The basic function for creating resources of this type is flowResource(value: T).

Example of usage:
```kotlin
scopeBuilder("example") {
   resources {
       register {
           flowResource("Hello world!")
       }
   }
}
```

According to the concept, there can be numerous diverse implementations of resources, and a complete list of available implementations within official libraries will be provided later.

## Access to resources

Access to parameters is achieved at any point in the configuration using the resource<T>() method, where T is the type of the required object.

Example:
```kotlin
data class ExampleResource(val str: String)
scopeBuilder("example") {
   resources {
       register { parameters ->
           valueResource(ExampleResource("Hello world!"))
       }
   }
////// somewhere in configuration
    resource<ExampleResource>()
//////
}
```

Use method invoke() to unwrap resource and access to object of given type.

## Parameters

According to the description above, during the declaration of resources, it is possible to specify that the required data for creating resources can be passed as parameters.

Example:
```kotlin
data class ExampleResource(val str: String)
scopeBuilder("example") {
   resources {
       register { parameters ->
           valueResource(ExampleResource(parameters.resolve<String>()))
       }
   }
////// somewhere in configuration
    resource<ExampleResource> {
        param { "Hello world!" }
    }
//////
}
```