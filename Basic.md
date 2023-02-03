# Ref
* Standard containers
  * [ GCC 98 ](https://github.com/gcc-mirror/gcc/blob/releases/gcc-3.1/libstdc%2B%2B-v3/include/bits/stl_vector.h)
  * [ GCC 23 ](https://github.com/gcc-mirror/gcc/blob/master/libstdc%2B%2B-v3/include/bits/stl_vector.h)
  * [ GCC docs ](https://gcc.gnu.org/onlinedocs/gcc-11.2.0/libstdc++/api/files.html)
  * [ LLVM ](https://github.com/llvm-mirror/libcxx/blob/master/include/vector)
  * [ BOOST ](https://github.com/boostorg/container/blob/develop/include/boost/container/vector.hpp)

* Non-standard containers
  * https://www.boost.org/doc/libs/develop/doc/html/container/non_standard_containers.html
  * https://pvs-studio.com/en/blog/posts/0989/

<br>

# Info
* [typeinfo](https://en.cppreference.com/w/cpp/header/typeinfo)

* [typeid](https://en.cppreference.com/w/cpp/language/typeid)

* [template argument deduction](https://en.cppreference.com/w/cpp/language/template_argument_deduction)

* [Red Black Tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)

* Set or Map : operator< (or >) 는 다음과 같은 조건을 만족 해야한다. (A 랑 B 가 다른 객체라면)
```
A < A 는 거짓

A < B != B < A

A < B 이고 B < C 이면 A < C

A == B 이면 A < B 와 B < A 둘 다 거짓

A == B 이고 B == C 이면 A == C
```

# Util
[Template Debugger](http://metashell.org/)