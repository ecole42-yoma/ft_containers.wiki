* [typeinfo](https://en.cppreference.com/w/cpp/header/typeinfo)

* [typeid](https://en.cppreference.com/w/cpp/language/typeid)

* [template argument deduction](https://en.cppreference.com/w/cpp/language/template_argument_deduction)

* Non-standard containers
  * https://www.boost.org/doc/libs/develop/doc/html/container/non_standard_containers.html
  * https://pvs-studio.com/en/blog/posts/0989/

---

[Red Black Tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)


* Set or Map : operator< (or >) 는 다음과 같은 조건들을 만족해야 합니다. (A 랑 B 가 다른 객체라면)
```
A < A 는 거짓

A < B != B < A

A < B 이고 B < C 이면 A < C

A == B 이면 A < B 와 B < A 둘 다 거짓

A == B 이고 B == C 이면 A == C
```

[Template Debugger](http://metashell.org/)