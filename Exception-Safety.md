# [Exception Saftey](https://www.stroustrup.com/3rd_safe.pdf)

```
void locked_foo()
{
    Mutex m = new Mutex;
    lock(m);    // lock the mutex
    foo();      // do processing
    unlock(m);  // unlock the mutex
}
```
> If foo() throws an exception, then locked_foo() exits via exception unwinding, unlock(m) is never called and the mutex is not released. This is a fatal problem with this code.

<br>

## [RAII](https://en.cppreference.com/w/cpp/language/raii)
**RAII is scoped destruction, and the example can be fixed by providing a Lock struct with a destructor that gets called upon the exit of the scope:**
```
struct Lock
{
    Mutex m;

    this(Mutex m)
    {
        this.m = m;
        lock(m);
    }

    ~this()
    {
        unlock(m);
    }
}

void locked_foo()
{
    Mutex m = new Mutex;
    auto l = Lock(m);
    foo();  // do processing
}
```
> The RAII solution often requires the creation of an extra dummy struct, which is both a lot of lines of code to write and a lot of clutter obscuring the control flow logic. This is worthwhile to manage resources that must be cleaned up and that appear more than once in a program, but it is clutter when it only needs to be done once. 

<br>

#### What is RAII
> Resource Acquisition Is Initialization or RAII, is a C++ programming technique which binds the life cycle of a resource that must be acquired before use (allocated heap memory, thread of execution, open socket, open file, locked mutex, disk space, database connection—anything that exists in limited supply) to the [lifetime](https://en.cppreference.com/w/cpp/language/lifetime) of an object.

#### RAII can be summarized as follows:

* encapsulate each resource into a class, where
  * the constructor acquires the resource and establishes all class invariants or throws an exception if that cannot be done,
  * the destructor releases the resource and never throws exceptions;
* always use the resource via an instance of a RAII-class that either
  * has automatic storage duration or temporary lifetime itself, or
  * has lifetime that is bounded by the lifetime of an automatic or temporary object

<br>

## [try-finally]()
**The try-finally solution to the same problem looks like:**
```
void locked_foo()
{
    Mutex m = new Mutex;
    lock(m);        // lock the mutex
    try
    {
        foo();      // do processing
    }
    finally
    {
        unlock(m);  // unlock the mutex
    }
}
```
> The try-finally solution separates the unwinding code from the setup, and it can often be a visually large separation. Closely related code should be grouped together.
<br>


## [Scope Guard Statement](https://dlang.org/spec/statement.html#ScopeGuardStatement)
[Scope Exit](https://en.cppreference.com/w/cpp/experimental/scope_exit)

**The scope guard statement is a better approach:**
```
void locked_foo()
{
    Mutex m = new Mutex;

    lock(m);                // lock the mutex
    scope(exit) unlock(m);  // unlock on leaving the scope

    foo();                  // do processing
}
```

#### What is [scope guard statement](https://dlang.org/spec/statement.html#ScopeGuardStatement) is:
```
write("1");
{
    write("2");
    scope(exit) write("3");
    scope(exit) write("4");
    write("5");
}
writeln();
```
`12543`


<br>

## Ref
[Dlang - Exception Safety](https://dlang.org/articles/exception-safe.html)

[Strou strup - Why doesn't C++ provide a "finally" construct?](https://www.stroustrup.com/bs_faq2.html#finally)