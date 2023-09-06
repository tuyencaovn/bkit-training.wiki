# Java 8 Stream API
![Stream API](https://www.jadeglobal.com/sites/default/files/inline-images/Introduction-to-Java-8-Stream-API-info.jpg)
## What Stream API?
Stream represents a sequence of objects from a source, which supports aggregate operations.

**Sequence of elements** − A stream provides a set of elements of specific type in a sequential manner. A stream gets/computes elements on demand. It never stores the elements.

**Source** − Stream takes Collections, Arrays, or I/O resources as input source.

**Aggregate operations** − Stream supports aggregate operations like filter, map, limit, reduce, find, match, and so on.

**Pipelining** − Most of the stream operations return stream itself so that their result can be pipelined. These operations are called intermediate operations and their function is to take input, process them, and return output to the target. collect() method is a terminal operation which is normally present at the end of the pipelining operation to mark the end of the stream.

**Automatic iterations** − Stream operations do the iterations internally over the source elements provided, in contrast to Collections where explicit iteration is required.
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
