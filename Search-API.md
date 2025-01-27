# Intent

Sometimes you might not be sure that the dependency exists in the `Injector` - Search API allows you to mitigate this
behavior by allowing you to look up a specific dependency and provide a fallback if it was not found.

This behavior could be also useful in the case where you know you need the dependency, but the other team which
maintains `Injector` has no capacity to add the dependency for you.

Let's take a look at the example:

```java
import io.github.suppierk.inject.Injector;
import jakarta.inject.Inject;

class DependencyFallbackTest {
    static class Value {
        private final long time;

        Value() {
            this.time = System.nanoTime();
        }

        public long get() {
            return time;
        }
    }

    static class Consumer {
        private final Value value;

        @Inject
        public Consumer(Injector injector) {
            this.value = injector
                    // Search API will return a Key to locate the dependency in the Injector
                    // Depending on the use case you might want to store the Key for later use
                    .findOne(Value.class)
                    // You will need to call Injector.get using the Key you got
                    .map(injector::get)
                    // And then handle the Optional the way you need, like providing a fallback
                    .orElse(new Value());
        }

        public long get() {
            return value.get();
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                // Here we do not declare Value as a part of the Injector
                .add(Consumer.class)
                .build();

        // Thanks to the fallback behavior, you will be able to get the result
        System.out.println(injector.get(Consumer.class).get());
    }
}
```

## API options

In a nutshell, `Injector` exposes two search methods:

- `findOne` to get an `Optional` dependency or `IllegalStateException` if there are more than one suitable dependency.
- `findAll` to get a `List` of suitable dependencies.

Both methods expect dependency `Class` as arguments and have overloads which accept additional `KeyAnnotationPredicate`

## `KeyAnnotationPredicate`

Because our dependencies have qualifying annotations, we need a way to search for those as well—this is what this class
does.

> It may seem that static factory methods are quite 'wordy'—the intent is to allow you to have static imports without
> losing the context.

```java
import io.github.suppierk.inject.query.AnnotationPredicate;
import io.github.suppierk.inject.query.KeyAnnotationsPredicate;

import jakarta.inject.Named;

class PredicatesExample {
    public static void main(String[] args) {
        // AnnotationPredicate specifies matching criteria for a specific single annotation
        AnnotationPredicate annotationPredicate = AnnotationPredicate.annotationPredicate()
                .like(Named.class).with("value", "predicateTest")
                .build();

        // KeyAnnotationsPredicate specifies matching criteria for a dependency
        final var predicate = KeyAnnotationsPredicate.keyAnnotationPredicate()
                // Similar to Stream API, also has allMatch() and noneMatch()
                .anyMatch()
                // Adds AnnotationPredicate fluently
                .having(matcher -> matcher.exactly(Named.class).with("value", "name"))
                // Adds AnnotationPredicate from a variable
                .having(annotationPredicate)
                .build();

        // Then you can use these predicates with Injector Search API
        // Unlike KeyAnnotationsPredicate.having() Injector does not offer fluent style
        // This has been done on purpose to allow users store these predicates as they see fit
        Injector.injector().build()
                .findOne(String.class, predicate)
                .orElseThrow();
    }
}
```

## `AnnotationPredicate`

Specifies how to match specific annotation, where the only part that needs explaining is `like` VS `exactly`:

- `like` means "_match if **SOME** annotation properties match with **ALL** values specified_"
- `exactly` means "_match if **ALL** annotation properties match with **ALL** values specified_"

Let's take a look at the example:

```java
import io.github.suppierk.inject.query.AnnotationPredicate;

import jakarta.inject.Qualifier;

import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

class AnnotationPredicateExample {
    // Let's define a qualifier
    @Qualifier
    @Retention(RetentionPolicy.RUNTIME)
    @interface TestQualifier {
        String value() default "";

        long number() default 1L;
    }

    // And a class which uses the qualifier
    @TestQualifier(value = "testValue", number = 100L)
    static class TestClass {}

    public static void main(String[] args) {
        // This predicate WILL match TestClass, because TestClass' TestQualifier has "value = testValue"
        AnnotationPredicate.annotationPredicate()
                .like(TestQualifier.class).with("value", "testValue")
                .build();

        // This predicate WILL NOT match TestClass, because TestClass' TestQualifier has "value = testValue"
        AnnotationPredicate.annotationPredicate()
                .like(TestQualifier.class).with("value", 1)
                .build();

        // This predicate WILL NOT match TestClass, because TestClass' TestQualifier also has "number" property
        AnnotationPredicate.annotationPredicate()
                .exactly(TestQualifier.class).with("value", "testValue")
                .build();

        // This predicate WILL match TestClass, because all TestClass' TestQualifier properties match
        AnnotationPredicate.annotationPredicate()
                .exactly(TestQualifier.class).with("value", "testValue").with("number", 100L)
                .build();
    }
}
```