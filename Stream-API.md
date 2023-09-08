## What Stream API?
A sequence of elements supporting sequential and parallel aggregate operations.
```java
int sum = widgets.stream()
  .filter(w -> w.getColor() == RED)
  .mapToInt(w -> w.getWeight())
  .sum();
```
![Stream components](https://images.viblo.asia/retina/beffbd1b-0bbc-4da7-95e1-6e67bea614dc.png)
## Why Stream API?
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

## Functional interface
**Consumer<T >**
```java
Consumer<Integer> print = num -> System.out.println(num);
print.accept(3); // 3
```

**Function<T, R>**
```java
Function<String, Integer> getLength = str -> str.length();
getLength.apply("John Doe"); // 3
```

**Predicate<T >**
```java
Predicate<Integer> checkAge = age -> age > 18;
checkAge.test(10); // false
```

**Supplier<T >**
```java
Supplier<Double> generate = () -> Math.random(100);
generate.get();
```

## Stream generation
```java
Stream.empty();
Stream.of(obj);
collection.stream();
Stream.iterate(0, n -> n + 1).limit(2);
Stream generatedStream = Stream.generate(Math::random).limit(5L);
Stream<String> lines = Files.lines("data.txt");
Stream buildedStream = Stream.builder()
            .add("Java 8")
            .add("Stream")
            .add("tutorial")
            .build();
```
## Stream characteristics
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
