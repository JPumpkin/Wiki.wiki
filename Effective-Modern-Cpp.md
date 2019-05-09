# Chapter 1. Deducing Types
## Item 1: Understand template type deduction.

## Item 2: Understand auto type deduction.

## Item 3: Understand decltype.

## Item 4: Know how to view deduced types.

***
# Chapter 2. Auto
## Item 5: Prefer auto to explicit type declarations.
* auto는 반드시 초기화해야하므로 초기화되지 않는 경우가 없음
* 이식성 이슈를 피할 수 있음
    * 32/64bit OS로 인한 type size 차이를 피할 수 있음
    * ```cpp
      std::vector<int>::size_type // 이식성 예 : 32bit OS 32bit, 64bit OS 64bit
      ```
* 의도치 않은 형식 불일치로 인한 비효율성(형식 변환 발생 등) 문제를 피할 수 있음
* auto를 사용하면 리팩토링이 수월

## Item 6: Use the explicitly typed initializer idiom when auto deduces undesired types.
* auto를 사용하는 경우, 원치않는 형식이 될 수 있다
    * ```cpp
      std::vector<bool> features(const Widget& w);
      bool highPriority = features(w)[5];
      auto highPriority = features(w)[5]; // return std::vector<bool>::reference of temporary std::vector<bool> object
      // bool vs auto(std::vector<bool>::reference)
      ```
    * ```cpp
      auto someVar = expression of "invisible" proxy class type; // 피해야함.
      ```
* explicitly typed initializer idiom : 위와 같은 경우 아래 예제와 같이 명시적으로 casting
    * ```cpp
      auto highPriority = static_cast<bool>(features(w)[5]);
      auto sum = static_cast<Matrix>(m1 + m2 + m3 + m4);
      auto ep = static_cast<float>(calcEpsilon()); // 의도적인 narrowing
      ```

***
# Chapter 3. Moving to Modern C++
## Item 7: Distinguish between () and {} when creating objects.
* Uniform initialization : { }
    * narrowing conversion을 방지
    * ```cpp
      std::vector<bool> features(const Widget& w);
      bool highPriority = features(w)[5];
      auto highPriority = features(w)[5]; // return std::vector<bool>::reference of temporary std::vector<bool> object
      // bool vs auto(std::vector<bool>::reference)
      ```
## Item 8: Prefer nullptr to 0 and NULL.

## Item 9: Prefer alias declarations to typedefs.

## Item 10: Prefer scoped enums to unscoped enums.

## Item 11: Prefer deleted functions to private undefined ones.

## Item 12: Declare overriding functions override.

## Item 13: Prefer const_iterators to iterators.

## Item 14: Declare functions noexcept if they won’t emit exceptions.

## Item 15: Use constexpr whenever possible.

## Item 16: Make const member functions thread safe.

## Item 17: Understand special member function generation.

***
# Chapter 4. Smart Pointers
## Item 18: Use std::unique_ptr for exclusive-ownership resource management.

## Item 19: Use std::shared_ptr for shared-ownership resource management.

## Item 20: Use std::weak_ptr for std::shared_ptr like pointers that can dangle.

## Item 21: Prefer std::make_unique and std::make_shared to direct use of new.

## Item 22: When using the Pimpl Idiom, define special member functions in the implementation file.

***
# Chapter 5. Rvalue References, Move Semantics, and Perfect Forwarding
##

