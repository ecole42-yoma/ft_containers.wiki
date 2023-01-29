https://en.cppreference.com/w/cpp/container -> Thread Safety Part
---

# Thread Safety
1. All container functions can be called concurrently by different threads on different containers.

2. All const member functions can be called concurrently by different threads on the same container.

3. Different elements in the same container can be modified concurrently by different threads, except for the elements of std::vector<bool>.

4. Iterator operations (e.g. incrementing an iterator) read, but do not modify the underlying container, and may be executed concurrently with operations on other iterators on the same container, with the const member functions, or reads from the elements.

5. Elements of the same container can be modified concurrently with those member functions that are not specified to access these elements.

6. In any case, container operations (as well as algorithms, or any other C++ standard library functions) may be parallelized internally as long as this does not change the user-visible results.