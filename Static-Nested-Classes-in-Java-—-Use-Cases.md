# 📘 Static Nested Classes in Java — Use Cases

<div id="java-static-class-content">

In Java, you cannot declare a **top-level class** as `static`.  
Only **nested (inner) classes** can be declared `static`.

---

## 🔹 What is a Static Nested Class?

- A **non-static inner class** has an implicit reference to its enclosing outer class.
- A **static nested class** does **not** have this reference.
- It behaves like a top-level class but is namespaced inside the outer class.

```java
class Outer {
    static class Nested {
        void display() {
            System.out.println("Inside static nested class");
        }
    }
}

public class Test {
    public static void main(String[] args) {
        Outer.Nested obj = new Outer.Nested(); // ✅ No Outer object needed
        obj.display();
    }
}
```

🔹 Real-World Use Cases
1. Builder Pattern

Used for creating immutable objects.
```Java
class Person {
    private final String name;
    private final int age;

    private Person(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
    }

    public static class Builder {
        private String name;
        private int age;

        public Builder setName(String name) {
            this.name = name;
            return this;
        }

        public Builder setAge(int age) {
            this.age = age;
            return this;
        }

        public Person build() {
            return new Person(this);
        }
    }
}
```
Usage:
```java
Person p = new Person.Builder()
                .setName("Alice")
                .setAge(25)
                .build();
```

2. Comparator Implementations

Custom sorting logic tied to a class.
```java
import java.util.*;

class Employee {
    String name;
    int salary;

    Employee(String n, int s) { name = n; salary = s; }

    static class SalaryComparator implements Comparator<Employee> {
        public int compare(Employee e1, Employee e2) {
            return Integer.compare(e1.salary, e2.salary);
        }
    }
}
```

Usage:
```Java
List<Employee> list = Arrays.asList(
    new Employee("Bob", 3000),
    new Employee("Alice", 5000)
);

Collections.sort(list, new Employee.SalaryComparator());
```

3. Helper / Utility Classes

Encapsulating constants or helpers.
```Java
class MathUtils {
    static class Constants {
        static final double PI = 3.14159;
        static final double E  = 2.71828;
    }
}
```

Usage:
```Java
System.out.println(MathUtils.Constants.PI);
```
4. Framework Internals

Java’s HashMap uses static nested classes (Node<K,V>, TreeNode<K,V>).

They don’t need direct access to outer HashMap instances, hence static.

✅ Summary

Use static nested classes when:

The class is tied to the outer class but doesn’t need its instance.

You want better encapsulation and logical grouping.

You want to save memory (no reference to outer instance).

</div> 