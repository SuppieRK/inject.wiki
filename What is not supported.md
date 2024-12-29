# Generic objects as dependencies

The reason for this is the fact that most generic objects typically carry some logic specific for generic types, for
example, a `Map<Character, Integer>` by itself does not carry enough information about what is going on with this map or
which exact set of actions is allowed to perform for that map.

An example of such behavior could be modeled as:

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Injector;

public class GenericObject {
    static class Consumer implements Runnable {
        private final Map<String, String> object;

        @Inject
        public Consumer(Map<String, String> object) {
            this.object = object;
        }

        @Override
        public void run() {
            System.out.println(object);
        }
    }

    public static void main(String[] args) {
        final Map<String, String> object = Map.of("generic", "object");

        final Injector injector = Injector.injector()
                // This line will throw an exception in runtime
                .add(object)
                .add(Consumer.class)
                .build();

        injector.get(Consumer.class).run();
    }
}
```

## Mitigation

Introduce a simple, non-generic wrapper which provides enough context around the generic object use case.

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Injector;

import java.util.ArrayList;
import java.util.Map;

public class GenericObjectCorrected {
    static class Value {
        private final Map<String, String> object;

        Value() {
            this.object = Map.of("generic", "object");
        }

        // Custom logic specific for the Map use case
        public List<String> joinEntries() {
            final List<String> result = new ArrayList<>(object.size());

            for (Map.Entry<String, String> entry : object.entrySet()) {
                result.add(entry.getValue() + "/" + entry.getKey());
            }

            return result;
        }
    }

    static class Consumer implements Runnable {
        private final Value object;

        @Inject
        public Consumer(Value object) {
            this.object = object;
        }

        @Override
        public void run() {
            object.joinEntries().forEach(System.out::println);
        }
    }

    public static void main(String[] args) {
        final Value object = new Value();

        final Injector injector = Injector.injector()
                // This line will NOT throw an exception in runtime
                .add(object)
                .add(Consumer.class)
                .build();

        injector.get(Consumer.class).run();
    }
}
```

# `@Qualifier` annotations on top of the classes when class is exposed as its supertype without `@Qualifier`

The reason for this is the fact that it would jeopardize `Injector` instantiation:

- `Injector` is supposed to be immutable, creating keys as dependencies are added by introspecting `Class` definition.
- To find correct `Key` definition is this scenario, `Injector` would have to create an instance of the class, which
  under certain circumstances might not be the desired behavior (e.g., lazy instantiation to optimize startup).

An example of such behavior could be modeled as:

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class SuperclassWithoutQualifier {
    @Named("example")
    static class Example implements Runnable {
        @Override
        public void run() {
            System.out.println("Running!");
        }
    }

    static class Provider {
        // Providing a superclass of the Example class
        @Provides
        Runnable example() {
            return new Example();
        }
    }

    static class Consumer implements Runnable {
        private final Runnable runnable;

        // Here we attempt to inject a superclass of Example
        // while expecting to pick up @Named from the Example itself
        @Inject
        public Consumer(@Named("example") Runnable runnable) {
            this.runnable = runnable;
        }

        @Override
        public void run() {
            runnable.run();
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Provider.class)
                .add(Consumer.class)
                // This line will throw an exception in runtime
                .build();

        injector.get(Consumer.class).run();
    }
}
```

## Mitigation

Move `@Qualifier` annotation closer to the actual type definition:

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class SuperclassWithoutQualifierCorrected {
    // Qualifier removed from here
    static class Example implements Runnable {
        @Override
        public void run() {
            System.out.println("Running!");
        }
    }

    static class Provider {
        // And placed here instead
        @Provides
        @Named("example")
        Runnable example() {
            return new Example();
        }
    }

    static class Consumer implements Runnable {
        private final Runnable runnable;

        @Inject
        public Consumer(@Named("example") Runnable runnable) {
            this.runnable = runnable;
        }

        @Override
        public void run() {
            runnable.run();
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Provider.class)
                .add(Consumer.class)
                // This line will NOT throw an exception in runtime
                .build();

        injector.get(Consumer.class).run();
    }
}
```

# Liskov-style dependency lookups

The reason to avoid this behavior is its ambiguity—_how can the developer be sure that the correct instance will be
injected?_

An example of such behavior could be modeled as:

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class LiskovStyle {
    static class Example implements Runnable {
        @Override
        public void run() {
            System.out.println("Running!");
        }
    }

    static class Provider {
        @Provides
        Example example() {
            return new Example();
        }
    }

    static class Consumer implements Runnable {
        private final Runnable runnable;

        // Here we are injecting some abstract Runnable instead of Example
        @Inject
        public Consumer(Runnable runnable) {
            this.runnable = runnable;
        }

        @Override
        public void run() {
            runnable.run();
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Provider.class)
                // This line will throw an exception in runtime
                .add(Consumer.class)
                .build();

        injector.get(Consumer.class).run();
    }
}
```

## Mitigation

Expose the correct type to be injected marked with appropriate `@Qualifier` annotations:

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class LiskovStyleCorrected {
    static class Example implements Runnable {
        @Override
        public void run() {
            System.out.println("Running!");
        }
    }

    static class Provider {
        // Using qualifier here
        @Provides
        @Named("example")
        Runnable runnable() {
            return new Example();
        }
    }

    static class Consumer implements Runnable {
        private final Runnable runnable;

        // Using qualifier annotation at the injection place
        @Inject
        public Consumer(@Named("example") Runnable runnable) {
            this.runnable = runnable;
        }

        @Override
        public void run() {
            runnable.run();
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Provider.class)
                // This line will NOT throw an exception this time
                .add(Consumer.class)
                .build();

        injector.get(Consumer.class).run();
    }
}
```

# Inject all classes belonging to a type

The reason to avoid this behavior is its ambiguity again, similar to the Liskov-style injection.

This usage pattern elevates previous issue to a new level - while it might be useful to implement patterns like strategy
or chain of responsibility (e.g. by leveraging additional annotations like `@Order`) in the majority of cases it would
be much clearer and preferable to have a class which implements the desired behavior that would be easier to test.

An example of such behavior could be modeled as:

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class AllClassesOfType {
    static class Example implements Runnable {
        @Override
        public void run() {
            System.out.println("I should run!");
        }
    }

    static class AnotherExample implements Runnable {
        @Override
        public void run() {
            System.out.println("I should run too!");
        }
    }

    static class Provider {
        @Provides
        Example example() {
            return new Example();
        }

        @Provides
        AnotherExample anotherExample() {
            return new AnotherExample();
        }
    }

    static class Consumer implements Runnable {
        private final Set<Runnable> runnables;

        // Here we are injecting all abstract Runnables
        @Inject
        public Consumer(Set<Runnable> runnables) {
            this.runnables = runnables;
        }

        @Override
        public void run() {
            runnables.forEach(Runnable::run);
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Provider.class)
                // This line will throw an exception in runtime
                .add(Consumer.class)
                .build();

        injector.get(Consumer.class).run();
    }
}
```

## Mitigation

Introduce intermediate class

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

import java.util.Set;

public class AllClassesOfTypeCorrected {
    static class Example implements Runnable {
        @Override
        public void run() {
            System.out.println("I should run!");
        }
    }

    static class AnotherExample implements Runnable {
        @Override
        public void run() {
            System.out.println("I should run too!");
        }
    }

    static class Provider {
        @Provides
        Example example() {
            return new Example();
        }

        @Provides
        AnotherExample anotherExample() {
            return new AnotherExample();
        }
    }

    static class Gatherer {
        private final Set<Runnable> runnables;

        // Explicitly declare dependencies you want to consume
        // Here you can perform the logic you need, like filtering unnecessary dependencies or 
        // establishing an order of execution
        @Inject
        public Gatherer(
                Example example,
                AnotherExample anotherExample
        ) {
            this.runnables = Set.of(
                    example,
                    anotherExample
            );
        }

        public Set<Runnable> runnables() {
            return runnables;
        }
    }

    static class Consumer implements Runnable {
        private final Gatherer gatherer;

        // Here we are injecting Gatherer which handles the case we need
        @Inject
        public Consumer(Gatherer gatherer) {
            this.gatherer = gatherer;
        }

        @Override
        public void run() {
            gatherer.runnables().forEach(Runnable::run);
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Provider.class)
                .add(Gatherer.class)
                // This line will NOT throw an exception in runtime
                .add(Consumer.class)
                .build();

        injector.get(Consumer.class).run();
    }
}
```