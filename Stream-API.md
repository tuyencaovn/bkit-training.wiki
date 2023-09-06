# Java 8 Stream API
## What Stream API?
![Stream API](https://www.jadeglobal.com/sites/default/files/inline-images/Introduction-to-Java-8-Stream-API-info.jpg)
## Samples
```java
class GenericClass<T > {
 T element;
}
```
## Ways to create stream
```java
Stream.empty();
Stream.of(obj);
collection.stream();
Stream.iterate(0, n -> n + 1).limit(2);
Stream generatedStream = Stream.generate(Math::random).limit(5L);
Stream buildedStream = Stream.builder()
            .add("Java 8")
            .add("Stream")
            .add("tutorial")
            .build();
```
## Stream's properties
**Non interfering**

Stream can not modify or mutate it's source. For example in [Class](https://github.com/vlsidlyarevich/stream-api-examples/blob/master) stream will not add new values to collection.

**Streams are stateless**


Streams aren't depends on outer conditions.
## Stream operations
There is three types of operations in streams:
* Intermediate operations (distinct,filter,map,flatMap,peek,sorted,limit,skip,unordered,parallel,sequential)
* Terminal operations (allMatch,anyMatch,noneMatch,findAny,findFirst,forEach,iterator,reduce,collect)
* Short-circuiting (find*,*Match,limit) e.g. 5 terminal commands-all match and find, and one limit command
