## Multi-threading

- [Never use java.util.Timer in Java EE](http://stackoverflow.com/a/7499769)
- [Multithreaded code and concurrency](https://github.com/junit-team/junit4/wiki/multithreaded-code-and-concurrency)
- [How to find a concurrency bug with java?](http://www.planetgeek.ch/2009/08/25/how-to-find-a-concurrency-bug-with-java/)

## Callables that rename threads

You want to submit a Callable to a thread pool executor. When the Callable is executed, you want to append a unique ID to the thread name.

Looks like the perfect opportunity to use some AspectJ magic. You find this useful [cheat sheet](http://blog.espenberntsen.net/2010/03/20/aspectj-cheat-sheet/).

Define this annotation:
```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ThreadRename {
    String suffix();
}
```

It's possible to define a pointcut that extracts a field on an annotation. Work in progress:
```java
Object around(): execution(@domain.whatever.ThreadRename * *(..)){
    final String threadName = Thread.currentThread().getName();
    try {
        Thread.currentThread().setName(threadName + "-ID=");
        return proceed();
    } finally {
        Thread.currentThread().setName(threadName);
    }
}
```

At this point you remember that annotation fields can only be set to constant values.

Keep it simple.
```java
public abstract class ThreadRenamingCallable<V> implements Callable<V> {
 
    private final String suffix;
 
    public ThreadRenamingCallable(String suffix) {
        this.suffix = suffix;
    }
 
    public abstract V get() throws Exception;
 
    @Override
    public final V call() throws Exception {
        final String threadName = Thread.currentThread().getName();
        try {
            Thread.currentThread().setName(threadName + suffix);
            return get();
        } finally {
            Thread.currentThread().setName(threadName);
        }
    }
}
```
Interestingly:
- [Guava](https://github.com/google/guava) as of 18.0 does not already have this class.
- As of April 29, 2015, there is one public project containing [the exact same class with the exact same name](https://github.com/druid-io/druid/blob/d05032b98a01724773014f2689b1498b44a8e1d0/common/src/main/java/io/druid/common/guava/ThreadRenamingCallable.java).