# 1. C++ Better Than C



# 2. Object Oriented Programming



# 3. Inheritance
```cpp
    class Shape {
    }
    class Rect : public Shape {   // public, protected, private
    }
```
* 기반 클래스 생성자 -> 파생 클래스 생성자
* 파생 클래스 소멸자 -> 기반 클래스 생성자
```cpp
    Rect r;
    Shape* s = &r;
```

* 클래스를 Downcasting할 때는 dynamic_cast를 사용하라.

* 파생 클래스에서 재정의하는 함수는 virtual로 선언하라. (dynamic_binding)
* virtual이 아닌 함수는 재정의하지 마라
* 재정의하는 함수쪽에도 virtual을 써주면 가독성 좋아진다.
* 재정의하는 함수에는 override를 붙이는 것이 좋다. (휴먼 에러 방지)
* 함수를 재정의하지 못하도록 막으려면 final 사용

* 기반 클래스의 소멸자는 반드시 virtual로 선언해야함. (dynamic_binding)

* virtual 함수
    * 가상함수 테이블로 인한 메모리 오버헤드
    * 가상함수 테이블을 가리키는 포인터로 인해 객체의 크기가 더 커진다.
    * 실제 호출시 가상함수테이블 확인으로 인해 시간이 더 걸림
    * virtual 함수는 inline 함수가 될 수 없다. (dynamic_binding)

* 순수 가상 함수, 추상 클래스(순수 가상 함수가 1개 이상)
```cpp
    virtual void draw() = 0;
```
* RTTI(Run-Time Type Information)
```cpp
    include <type_info>

    const type_info& t1 = typeid(*p);
    cout << t1.name << endl;
    const type_info& t2 = typeid(*p);
    if (t1 == t2) // 같은 타입인지 확인하는 방법
    if (typeid(n1) == typeid(n2)) 
```
* typeid(함수가 아니라 연산자임)
    * 가상함수가 없는 객체(non polymorphic type) : 컴파일타임에 포인터 타입으로 조사
    * 가상함수가 있는 객체(polymorphic type) : 런타임에 조사
    * 제대로 동작하려면 결국 가상함수가 필요함
* static_cast vs dynamic_cast
    * static_cast
        * 잘못된 downcasting을 확인할 수 없음.
        * 컴파일타임에 처리되므로 오버헤드 없음.
        * 확신이 있다면 static_cast.
    * dynamic_cast
        * 잘못된 downcasting이면 0을 리턴.
        * 런타임 수행으로 오버헤드 있음.
        * 가상 함수가 없다면 사용할 수 없음.

* 다중 상속
    * 서로 다른 기반 클래스에 동일 이름의 멤버가 있을때
    ```cpp
        class IOFile : public InputFile, public OutputFile
        
        IOFile file;
        file.open(); // error
        file.InputFile::open(); // ok
    ```
    * 다이아몬드 상속 -> virtual 상속으로 해결 가능.
    * 다중상속은 사용하지 말자.

# 4. Operator Overloading

* test
    * test
