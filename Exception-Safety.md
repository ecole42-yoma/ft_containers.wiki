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
<br>

# [Classification](https://en.wikipedia.org/wiki/Exception_safety#Classification)

The [C++ standard library](https://en.wikipedia.org/wiki/C%2B%2B_standard_library) provides several levels of exception safety (in decreasing order of safety):[[8]](https://en.wikipedia.org/wiki/Exception_safety#cite_note-Stroustrup-8)

### 1. No-throw (or No-fail) guarantee
> **also known as **failure transparency**: Operations are guaranteed to succeed and satisfy all requirements even in exceptional situations. If an exception occurs, it will be handled internally and not observed by clients.

### 2. Strong exception safety
> also known as **commit or rollback semantics**: Operations can fail, but failed operations are guaranteed to have no side effects, leaving Ethe original values intact.[[9]](https://en.wikipedia.org/wiki/Exception_safety#cite_note-9)

### 3. Basic exception safety
> Partial execution of failed operations can result in side effects, but all [invariants](https://en.wikipedia.org/wiki/Invariant_(computer_science)) are preserved. Any stored data will contain valid values which may differ from the original values. [Resource leaks](https://en.wikipedia.org/wiki/Resource_leak) (including [memory leaks](https://en.wikipedia.org/wiki/Memory_leak)) are commonly ruled out by an invariant stating that all resources are accounted for and managed.

### 4. No exception safety
> No guarantees are made

Usually, at least basic exception safety is required to write robust code. Higher levels of safety can sometimes be difficult to achieve, and might incur an overhead due to extra copying. A key mechanism for exception safety is a finally clause, or similar [exception handling syntax](https://en.wikipedia.org/wiki/Exception_handling_syntax), which ensure that certain code is always run when a block is exited, including by exceptions. Several languages have constructs that simplify this, notably using the [dispose pattern](https://en.wikipedia.org/wiki/Dispose_pattern), named as using, with, or try-with-resources.

<br>

# [Example](https://en.wikipedia.org/wiki/Exception_safety#Example)
Consider a smart vector type, such as C++'s std::vector or Java's ArrayList. When an item `x` is added to a vector v, the vector must actually add `x` to the internal list of objects and update a count field that says how many objects are in `v`. It may also need to allocate new memory if the existing capacity isn't sufficient.

Exception safety alternatives:

* No-throw (or No-fail) guarantee
> Implemented by ensuring that memory allocation never fails, or by defining the insert function's behavior on allocation failure (for example, by having the function return a boolean result indicating whether the insertion took place).
* Strong exception safety
> Implemented by doing any necessary allocation first, and then swapping buffers if no errors are encountered (the [copy-and-swap](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms/Copy-and-swap) idiom). In this case, either the insertion of `x` into `v` succeeds, or `v` remains unchanged despite the allocation failure.
* Basic exception safety
> Implemented by ensuring that the count field is guaranteed to reflect the final size of `v`. For example, if an error is encountered, the insert function might completely deallocate `v` and reset its count field to zero. On failure, no resources are leaked, but `v`'s old value is not preserved.
* No exception safety
> An insertion failure might lead to corrupted content in `v`, an incorrect value in the count field, or a [resource leak](https://en.wikipedia.org/wiki/Resource_leak).


<br>

# Ref
[Dlang - Exception Safety](https://dlang.org/articles/exception-safe.html)

[Strou strup - Why doesn't C++ provide a "finally" construct?](https://www.stroustrup.com/bs_faq2.html#finally)

[Wikipedia - exception Safety](https://en.wikipedia.org/wiki/Exception_safety)