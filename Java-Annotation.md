# Annotation Basics
* Annotations are used to provide supplemental information about a program. 
  * Annotations start with `@`.
  * Annotations do not change the action of a compiled program.
  * Annotations help to associate metadata (information) to the program elements i.e. instance variables, constructors, methods, classes, etc.
  * Annotations are not pure comments as they can change the way a program is treated by the compiler.
  * Annotations basically are used to provide additional information, so could be an alternative to XML and [Java marker interface](https://www.baeldung.com/java-marker-interfaces#marker-interface) ( interfaces without any methods or fields).

* Annotation Categories
  * Marker Annotations
  ```java
  @Target(ElementType.TYPE)
  @Retention(RetentionPolicy.RUNTIME)
  public @interface CSV {}

  @CSV
  public class XYZClient {
    ...
  }

  public class TestMarkerAnnotation {
    public static void main(String[] args) {
     XYZClient client = new XYZClient();
     Class clientClass = client.getClass();

       if (clientClass.isAnnotationPresent(CSV.class)){
        System.out.println("Write client data to CSV.");
       } else {
        System.out.println("Write client data to Excel file.");
       }
    }
  }
  ```
  * Single-Value Annotations
  ```java
  @Target(ElementType.TYPE)
  @Retention(RetentionPolicy.RUNTIME)
  public @interface SingleValueAnnotationCompany {
    String value() default "ABC";
  }
  ```
  * Full Annotations
  ```java
  @Target(ElementType.TYPE)
  @Retention(RetentionPolicy.RUNTIME)
  public @interface Company{
    String name() default "ABC";
    String city() default "XYZ";
  }
  ```

* Hierarchy of Annotations in Java 

![https://media.geeksforgeeks.org/wp-content/uploads/20211110125455/JavaAnnotations.jpg](https://media.geeksforgeeks.org/wp-content/uploads/20211110125455/JavaAnnotations.jpg)

# Built-in Annotation
* General Purpose Annotation
  * @Override
:mark a method that exists in a parent class, but that we want to override in a child class.
  ```java
  public class ParentClass {
    public String getName() {...}
  }

  public class ChildClass extends ParentClass {
    @Override
    public String getname() {...}
  }
  ```
  * @Deprecated
: marker annotation to mark that a method or type has been replaced with newer functionality.
  ```java
  @Deprecated(since = "4.5", forRemoval = true)
  public void testLegacyFunction() {

    System.out.println("This is a legacy function");
  }
  ```
  * @SafeVarArgs

  [https://www.tutorialspoint.com/what-is-heap-pollution-in-java-and-how-to-resolve-it](https://www.tutorialspoint.com/what-is-heap-pollution-in-java-and-how-to-resolve-it)

  ```java
  @SafeVarargs
  private void printStringSafeVarargs(List<String>... testStringLists) {
    for (List<String> testStringList : testStringLists) {
      for (String testString : testStringList) {
        System.out.println(testString);
      }
    }
  }
  ```
  * @SuppressWarnings
  :indicates we want to ignore certain warnings from a part of the code

  [https://docs.oracle.com/en/java/javase/17/docs/specs/man/javac.html](https://docs.oracle.com/en/java/javase/17/docs/specs/man/javac.html)
  ```java
  @SuppressWarnings({"unchecked"})
  public class SafeVarargsTest {

    private void printString(String test1, String test2) {
      System.out.println(test1);
      System.out.println(test2);
    }

    private void printStringVarargs(String... tests) {
      for (String test : tests) {
        System.out.println(test);
      }
    }
    ....
  ```
  * @FunctionalInterface
  ```java
  @FunctionalInterface
   public interface Adder { 
       // compiler complains that the interface is not a SAM
       int add(int a, int b)
       int div(int a, int b);
   }

   Adder adder = (a, b) -> a + b;
  ```
* Meta Annotations
  * @Inherited
: to make our annotation propagate from an annotated class to its subclasses.
  ```java
  @Inherited
  @Target(ElementType.TYPE)
  @Retention(RetentionPolicy.RUNTIME)
  public @interface InheritedAnnotation {
  }

  @InheritedAnnotation
  public class BaseClass {
  }

  public class DerivedClass extends BaseClass {
  }
  ...
  ```
  * @Documented
  : by default, Java annotations are not shown in the documentation created using the Javadoc tool
  ```java
  @Documented
  @interface CustomAnnotation {
    String value();
  }

  @CustomAnnotation("CA")
  public class DocumentedAnnotation {}
  ```
  <img src="https://github.com/tuyencaovn/bkit-training/blob/master/doucment-annotaion.png" data-canonical-src="https://github.com/tuyencaovn/bkit-training/blob/master/doucment-annotaion.png" width="400" />

  * @Target
   <img src="https://github.com/tuyencaovn/bkit-training/blob/master/target-annotation.png" data-canonical-src="https://github.com/tuyencaovn/bkit-training/blob/master/target-annotation.png" width="600" />

  > If an @Target meta-annotation is not present on an annotation type T , then an annotation of type T may be written as a modifier for any declaration except a type parameter declaration.


  * @Retention
 : annotation to say where in our program’s lifecycle our annotation applies.
    * RetentionPolicy.SOURCE – The annotation is only available in the source code and is not included in the compiled class files
    * RetentionPolicy.CLASS – The annotation is included in the compiled class files but is not accessible at runtime through reflection. (defaults)
    * RetentionPolicy.RUNTIME – The annotation is included in the compiled class files and can be accessed at runtime through reflection.
  * @Repeatable
  : defining a repeating annotation involves two steps:
    * Annotate Repeating Annotation with @Repeatable: Mark the annotation which can be repeated with @Repeatable annotation. This is a meta-annotation as it annotates an annotation.
    * Create a container annotation: Create an annotation which has an attribute which is an array of the Repeating Annotation type.
    ```java
    @Repeatable(Colors.class)
    @interface Color {
      String name();
    }

    @Retention(RetentionPolicy.RUNTIME)
    @interface Colors {
      Color[] value();
    }
    @Color(name = "red")
    @Color(name = "blue")
    @Color(name = "green")
    class Shirt {
    }
  ```
# Custom Annotations

> User-defined annotations can be used to annotate program elements, i.e. variables, constructors, methods, etc. These annotations can be applied just before the declaration of an element (constructor, method, classes, etc.). 

* We can use custom annotations to
  *  Reduce repetition,
  *  Automate the generation of boilerplate code.
  *  Catch errors at compile time such as potential null pointer checks.
  *  Customize runtime behavior based on the presence of a custom annotation.

* Syntax
```java
[Access Specifier] @interface<AnnotationName>
{         
   DataType <Method Name>() [default value];
}
```

* Rules for custom annotations before implementing user-defined annotation:
  *  AnnotationName is an interface.
  *  The parameter should not be associated with method declarations and throws clause should not be used with method declaration.
  *  Parameters will not have a null value but can have a default value.
  *  Default value is optional.
  *  The return type of method should be either primitive, enum, string, class name, or array of primitive, enum, string, or class name type.

# Building a Real-World Annotation Processor

# Reference Links
1. [https://reflectoring.io/java-annotation-processing/](https://reflectoring.io/java-annotation-processing/)

2. [https://www.baeldung.com/java-default-annotations](https://www.baeldung.com/java-default-annotations)

3. [https://www.geeksforgeeks.org/how-to-create-your-own-annotations-in-java/](https://www.geeksforgeeks.org/how-to-create-your-own-annotations-in-java/)

4. [https://www.geeksforgeeks.org/annotations-in-java/](https://www.geeksforgeeks.org/annotations-in-java/)

5. [https://riptutorial.com/java/example/19926/compile-time-processing-using-annotation-processor](https://riptutorial.com/java/example/19926/compile-time-processing-using-annotation-processor)

