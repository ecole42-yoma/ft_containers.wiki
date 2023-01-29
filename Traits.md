# [Iterator category](https://en.cppreference.com/w/cpp/named_req/Iterator)
[Input iterator](https://en.cppreference.com/w/cpp/named_req/InputIterator) : 전진만 가능, 한번에 하나만 읽기 가능

[Output iterator](https://en.cppreference.com/w/cpp/named_req/OutputIterator) : 전진만 가능, 한번에 하나만 쓰기 가능

[Foward iterator](https://en.cppreference.com/w/cpp/named_req/ForwardIterator) : 전진만 가능, 한번에 여러개 읽고 쓰기 가능

[Bidirectional iterator](https://en.cppreference.com/w/cpp/named_req/BidirectionalIterator) : 전/후진 모두 가능, 한번에 여러개 읽고 쓰기 가능

[Random access iterator](https://en.cppreference.com/w/cpp/named_req/RandomAccessIterator) : 반복자를 임의의 위치만큼 전/후진 가능

<br>

# [Iterator traits](https://en.cppreference.com/w/cpp/iterator/iterator_traits)
> Traits class defining properties of iterators.

|Member type|Definition|
|:---|:---|
difference_type | Iter::difference_type
value_type | Iter::value_type
pointer | Iter::pointer
reference | Iter::reference
iterator_category | Iter::iterator_category

<a href="https://cplusplus.com/reference/iterator/iterator_traits/"><img width="792" alt="image" src="https://user-images.githubusercontent.com/71107230/215325350-a642f0d2-1aab-4aff-8da7-4be1ad6b3d35.png"></a>

<br>

```
template<class Iterator>
   struct iterator_traits {
   typedef typename Iterator::iterator_category iterator_category;
   typedef typename Iterator::value_type value_type;
   typedef typename Iterator::difference_type difference_type;
   typedef typename Iterator::pointer pointer;
   typedef typename Iterator::reference reference;
   };
template<class Type>
   struct iterator_traits<Type*> {
   typedef random_access_iterator_tag iterator_category;
   typedef Type value_type;
   typedef ptrdiff_t difference_type;
   typedef Type *pointer;
   typedef Type& reference;
   };
template<class Type>
   struct iterator_traits<const Type*> {
   typedef random_access_iterator_tag iterator_category;
   typedef Type value_type;
   typedef ptrdiff_t difference_type;
   typedef const Type *pointer;
   typedef const Type& reference;
   };
```