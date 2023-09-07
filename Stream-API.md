![Stream API](https://www.jadeglobal.com/sites/default/files/inline-images/Introduction-to-Java-8-Stream-API-info.jpg)
## What Stream API?
Stream represents a sequence of objects from a source, which supports aggregate operations.

**Sequence of elements** − A stream provides a set of elements of specific type in a sequential manner. A stream gets/computes elements on demand. It never stores the elements.

**Source** − Stream takes Collections, Arrays, or I/O resources as input source.

**Aggregate operations** − Stream supports aggregate operations like filter, map, limit, reduce, find, match, and so on.

**Pipelining** − Most of the stream operations return stream itself so that their result can be pipelined. These operations are called intermediate operations and their function is to take input, process them, and return output to the target. collect() method is a terminal operation which is normally present at the end of the pipelining operation to mark the end of the stream.

**Automatic iterations** − Stream operations do the iterations internally over the source elements provided, in contrast to Collections where explicit iteration is required.

### Sample
```java
public class StreamSample {

    public static void main(String[] args) {
        List<Person> team = Arrays.asList(new Person("Vladislav Sidlyarevich", 20),
                new Person("Ivan Sidorov", 22), new Person("Soap McTavish", 40));

        printTeamWithoutStreams(team);
        printTeam(team);
    }

    public static void printTeamWithoutStreams(List<Person> team) {
        Set<Person> freshBlood = new HashSet<>();

        for (Person person : team) {
            if (person.age <= 25) {
                freshBlood.add(person);
            }
        }

        List<Person> sortedFreshBlood = new ArrayList<>(freshBlood);
        Collections.sort(sortedFreshBlood, new Comparator<Person>() {
            @Override
            public int compare(Person o1, Person o2) {
                return Integer.compare(o1.age, o2.age);
            }
        });

        for (Person person : sortedFreshBlood) {
            System.out.println(person.name);
        }
    }

    public static void printTeam(List<Person> team) {
        team.stream()
                .filter(person -> person.age <= 25)
                .collect(Collectors.toSet())
                .stream()
                .sorted(comparing(person -> person.age))
                .forEach(person -> System.out.println(person.name));
    }

    private static class Person {
        private String name;
        private int age;

        public Person(String name, int age) {
            this.name = name;
            this.age = age;
        }
    }
}
```
## How to generate Streams?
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
**No Storage**
A stream is not a data structure that stores elements; instead, it conveys elements from a source such as a data structure, an array, a generator function, or an i/o channel, through a pipeline of computational operations.

**Functional in nature.**
An operation on a stream produces a result but does not modify its source.

**Lazy seeking**
Streams are lazy because intermediate operations are not evaluated unless a terminal operation is invoked.

**Possibly unbounded**
While collections have a finite size, streams need not. short-circuiting operations such as limit(n) or findfirst() can allow computations on infinite streams to be complete in a finite time.

**Consumable**
The elements of a stream are only visited once during the life of a stream. like an iterator, a new stream must be generated to revisit the same elements of the source.
## Stream operations
There are three types of operations in streams:
* Intermediate operations: Return another stream as a result, they can be chained together to form a pipeline of operations. (distinct, filter, map, flatMap, peek, sorted, limit, skip, unordered, parallel, sequential)
* Terminal operations: Return a single value. Terminal operations can not be chained together (allMatch, anyMatch, noneMatch, findAny, findFirst, forEach, iterator, reduce, collect)
* Short-circuiting (find, match, limit) e.g. 5 terminal commands-all match and find, and one limit command
