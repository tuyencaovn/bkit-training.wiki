# Java 8 Stream API Examples
## What Stream API?
![Stream API](https://www.jadeglobal.com/sites/default/files/inline-images/Introduction-to-Java-8-Stream-API-info.jpg)
## Samples
```java
class GenericClass<T > {
 T element;
}
```
## Ways to create stream
## Stream's properties
**Non interfering**[^1]
Stream can not modify or mutate it's source. For example in [Class](https://github.com/vlsidlyarevich/stream-api-examples/blob/master) stream will not add new values to collection.[^1]
**Streams are stateless**[^1]
Streams aren't depends on outer conditions.
## Stream operations
There is three types of operations in streams:
* Intermediate operations (distinct,filter,map,flatMap,peek,sorted,limit,skip,unordered,parallel,sequential)
* Terminal operations (allMatch,anyMatch,noneMatch,findAny,findFirst,forEach,iterator,reduce,collect)
* Short-circuiting (find*,*Match,limit) e.g. 5 terminal commands-all match and find, and one limit command
