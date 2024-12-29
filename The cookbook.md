# Declare and consume a dependency

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Injector;

public class DeclareAndConsumeDependency {
    static class Value {
        private final long time;

        Value() {
            this.time = System.nanoTime();
        }

        public long time() {
            return time;
        }
    }

    static class Consumer implements Runnable {
        private final Value value;

        @Inject
        public Consumer(Value value) {
            this.value = value;
        }

        @Override
        public void run() {
            System.out.println(value.time());
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Value.class)
                .add(Consumer.class)
                .build();

        // Both runs below will print different values
        injector.get(Consumer.class).run();
        injector.get(Consumer.class).run();
    }
}
```

# Declare and consume a singleton dependency

```java
import jakarta.inject.Singleton;
import jakarta.inject.Inject;
import io.github.suppierk.inject.Injector;

public class DeclareAndConsumeSingletonDependency {
    @Singleton
    static class Value {
        private final long time;

        Value() {
            this.time = System.nanoTime();
        }

        public long time() {
            return time;
        }
    }

    static class Consumer implements Runnable {
        private final Value value;

        @Inject
        public Consumer(Value value) {
            this.value = value;
        }

        @Override
        public void run() {
            System.out.println(value.time());
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Value.class)
                .add(Consumer.class)
                .build();

        // Both runs below will print the same values
        injector.get(Consumer.class).run();
        injector.get(Consumer.class).run();
    }
}
```

# Declare a factory providing dependencies

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class DeclareFactory {
    // Can also be a Singleton
    static class ValueProvider {
        // Can also be a Singleton
        // Can also have a @Qualifier, for example @Named("time")
        @Provides
        Long time() {
            return System.nanoTime();
        }
    }

    static class Consumer implements Runnable {
        private final Long value;

        @Inject
        public Consumer(Long value) {
            this.value = value;
        }

        @Override
        public void run() {
            System.out.println(value);
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(ValueProvider.class)
                .add(Consumer.class)
                .build();

        // Both runs below will print different values
        // If Consumer or ValueProvider.time() declared as Singleton - will print the same values
        injector.get(Consumer.class).run();
        injector.get(Consumer.class).run();
    }
}
```

# Declare a value as a dependency

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Injector;

public class DeclareValue {
    static class Consumer implements Runnable {
        private final Long value;

        @Inject
        public Consumer(Long value) {
            this.value = value;
        }

        @Override
        public void run() {
            System.out.println(value);
        }
    }

    public static void main(String[] args) {
        // Can be another non-generic object
        // Cannot be a Collection or a Map (or a different generic object)
        final Long value = 42L;

        final Injector injector = Injector.injector()
                .add(value)
                .add(Consumer.class)
                .build();

        // Both runs below will print the same values
        injector.get(Consumer.class).run();
        injector.get(Consumer.class).run();
    }
}
```

# Replace a dependency for testing

```java
import jakarta.inject.Inject;
import io.github.suppierk.inject.Provides;
import io.github.suppierk.inject.Injector;

public class ReplaceDependency {
    static class Configuration {
        private final String value;
        
        Configuration(String value) {
            this.value = value;
        }
        
        public String value() {
            return value;
        }
    }

    // Can be also a Singleton
    static class ProductionConfiguration {
        @Provides
        Configuration configuration() {
            return new Configuration("PRODUCTION");
        }
    }
    
    // Can be also a Singleton
    static class TestConfiguration extends ProductionConfiguration {
        // Overriding is:
        // - Clear and straightforward to understand
        // - Easy to follow through Java class signature
        // - Will also carry over all the annotations from the superclass
        @Override
        Configuration configuration() {
            return new Configuration("TEST");
        }
    }

    static class Consumer implements Runnable {
        private final Configuration configuration;

        @Inject
        public Consumer(Configuration configuration) {
            this.configuration = configuration;
        }

        @Override
        public void run() {
            System.out.println(configuration.value());
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(ProductionConfiguration.class)
                .add(Consumer.class)
                .build();

        // This line will print PRODUCTION
        injector.get(Consumer.class).run();
        
        final Injector testInjector = injector.copy()
                // You can replace a class only for its descendant
                // You cannot replace a class to a completely different class
                .replace(ProductionConfiguration.class, TestConfiguration.class)
                .build();

        // This line will print TEST
        // Notice that here we are using testInjector, not injector
        testInjector.get(Consumer.class).run();
    }
}
```

# Resolve cyclic dependencies by using `Provider` / `Supplier`

```java
import jakarta.inject.Inject;
import jakarta.inject.Provider;
import java.util.function.Supplier;
import io.github.suppierk.inject.Injector;

public class CycleResolution {
    static class Hello implements Supplier<String> {
        private final World world;

        @Inject
        Hello(World world) {
            this.world = world;
        }

        @Override
        public String get() {
            return "Hello, ";
        }

        public String getComplete() {
            return get() + world.get();
        }
    }

    static class World implements Supplier<String> {
        // Can be also a Supplier<Hello>
        private final Provider<Hello> helloProvider;

        @Inject
        public World(Provider<Hello> helloProvider) {
            this.helloProvider = helloProvider;
        }

        @Override
        public String get() {
            return "World!";
        }

        public String getComplete() {
            return helloProvider.get().get() + get();
        }
    }

    public static void main(String[] args) {
        final Injector injector = Injector.injector()
                .add(Hello.class)
                .add(World.class)
                .build();

        // These lines will both print Hello, World!
        System.out.println(injector.get(Hello.class).getComplete());
        System.out.println(injector.get(World.class).getComplete());
    }
}
```