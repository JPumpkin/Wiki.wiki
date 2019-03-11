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

* "a+b"를 컴파일러가 해석하는 방법
    * 모두 primitive인 경우 일반적인 덧셈
    * 둘 중 하나라도 사용자 정의 타입인 경우
        * operator+ 함수를 검색(1. 멤버 함수, 2. 일반 함수)
* Operator Overloading 구현 방법
    * 일반 함수
    ```cpp
       // 일반 함수인 경우 friend로 만드는 경우가 많음. private 멤버 접근.
       Point operator+(const Point& p1, const Point& p2) {
           Point temp;
           temp.x = p1.x + p2.x;
           temp.y = p1.y + p2.y;
           return temp;
       }
    ```
    * 멤버 함수
    ```cpp
       Point operator+(const Point& p) {
           .....
       }
    ```
    * 동시에 제공되면 멤버 함수가 호출됨.
    * a + b에서
        * a의 타입이 user type이면(p + 1) : 멤버 함수, 일반 함수 모두 구현 가능
        * a의 타입이 user type이 아니면(1 + p) : 일반 함수로만 구현 가능
* 호출 방법
```cpp
   Point p3 = p1 + p2;  // 컴파일러가 알아서 호출
   operator+(p1, p2);   // 사용자가 직접 호출
   p1.operator+(p2);    // 사용자가 직접 호출
```
* 주의사항
    * 인자가 모두 primitive이면 오버로딩 할 수 없음.
    * 오버로딩 불가 연산자:  .* :: ?: sizeof typeid static_cast dynamic_cast reinterpret_cast const_cast .(c++ 20부터 가능)
    * 멤버함수로만 오버로딩 : =, (), [], ->
    * 새로운 연산자 X, 인자 개수 변경 X, 연산자 우선순위 변경 X, 디폴트 파라메터 X
    * 재정의에서 중요 연산자 : <<, ++, [], (), ->, =

* cout, ostream
    * << overloading
    ```cpp
       ostream& operator<<(int n) { ... }    // 자신의 참조를 리턴(값을 리턴하면 복사본이 만들어짐)
       ostream& operator<<(double d) { ... } // 자신의 참조를 리턴(값을 리턴하면 복사본이 만들어짐)
    ```
    * 1998년 표준화 이전: ostream, 1998년 표준화 이후 : basic_ostream<> 탬플릿 클래스
    ```cpp
       typedef basic_ostream<char> ostream;
       typedef basic_ostream<wchar_t> wostream;
       ostream cout;
       wostream wcout;
    ```
    * 사용자 정의 타입이면 일반 함수로 연산자 오버로딩
    ```cpp
       ostream& operator<<(ostream& os, const Point& pt) { // ostream에 const를 붙이면 operator 함수 호출 불가
           .........          // 필요시 friend로 선언
           return os;
       }
    ```
    * ostream & endl
    ```cpp
       ostream& endl(ostream& os) {
           os.put('\n');
           os.flush();
           return os;
       }
       
       // endl은 함수, cout << endl;이 가능한 것은 아래와 같이 overloading되어 있기때문
       // function pointer를 넘겨받아 처리할 수 있도록 overloading
       ostream& operator<<( ostream& (*f)(ostream&) ) {
           f(*this);
           return *this;
       }
    ```

# 5. STL
* Container, Iterator, Algorithm
* Container
    * 멤버함수 이름이 동일
        * push_front(), front(), pop_front()
        * insert(), erase()
        * push_back(), back(), pop_back()
    * array, vector
    * list, forward_list
    * deque
    * set, map
    * unordered_set, unordered_map
    * stack, queue, priority_queue
* Iterator
```cpp
    vector<int> v;

    for (int i=0; i<v.size(); i++) {
        cout << v[i] << endl;         // 연속된 메모리를 사용하는 컨테이너만 가능
    }

    vector<int>::iterator p1 = v.begin();
    auto p1 = v.begin();
    auto p2 = v.end(); // 컨테이너의 마지막 그 다음을 가리킨다. 
                       //(past the end) 끝에 도달했는지 확인하는 용도.
    while (p1 != p2) {
        cout << *p1 << endl;
        p1++
    }
    auto p3 = begin(v); // 이렇게 하면 STL 컨테이너뿐만 아니라 배열에도 적용 가능해진다. (C++11)

    for (auto& n : v) {   // for (auto i : v) 로 하면 복사가 발생하므로 비효율적
        cout << n << endl;
    }
```    
* Algorithm
    * find, find_if, sort
    * accumulate, fill
    * remove (remove는 실제 삭제가 아님. 멤버함수 erase와 비교!!)

# 6. Exception
* try-catch
```cpp
#include <iostream>

int readFile() {
    FILE* f = fopen("a.txt", "rt");    
    if ( f == 0 )
        throw "FileNotFound";
        
    //....    
    fclose(f);
    return 0;
}

int main() {
    try {
        int ret = readFile();
        //....
    } catch (const char* s) {
        std::cout << s << std::endl;
        //exit(0)
    } catch (int n) {

    } catch ( ... ) {
        // ...은 모든 예외를 잡을 수 있으므로, 반드시 맨 마지막 부분에 놓여야한다.
    }

    std::cout << "main" << std::endl;
}    
```
* std::exception
```cpp
#include <iostream>

class FileNotFound : public std::exception {
public:
    virtual const char* what() const noexcept {
        // g++은 반드시 noexcept를 붙여야 컴파일 에러 발생하지 않음
        return "File Not Found";
    }
};

void foo() {
    throw FileNotFound();
}

int main() {
    try {
        foo();
//    } catch (FileNotFound e) {
//        // 이렇게 받을 수도 있고
//        std::cout << e.what() << std::endl;
//    }
    } catch (std::exception& e) {
        // 상속 관계이므로 std::exception으로 받을 수 있음.
        // 실제 exception 객체의 what으로 정상 작동하려면 참조로 받아야한다.
        // exception을 catch할 때는 반드시 참조로 받는다.
        std::cout << e.what() << std::endl;
    }
}
```
* noexcept : 컴파일러 최적화를 위해서 사용
```cpp
// old c++ 
//void foo() throw()
//void foo() 
//void foo() throw(int)

// c++ 11
//void foo()                     // 예외가 있다.
//void foo() noexcept(false)  // 예외가 있다.
//void foo() noexcept(true ) // 예외가 없다.
void foo() noexcept         // 예외가 없다.
{
}

int main() {
    try {
        foo();
    } catch (...) {
        
    }
}

/////////////////////////////////////////////////
#include <iostream>

void foo() //noexcept
{}

int main() {
    // 해당 함수에 noexcept 표기 여부에 따라 true/false 리턴
    bool b = noexcept( foo() );   
    std::cout << b << std::endl;
}
```
* Google C++ style guide에서는 exception을 사용하지 말라고 함.

# 7. Stream
* std::cin
    * cin.fail(), cin.clear(), cin.ignore()
    * std::cin >> s : 단어 입력 ("aaa bbb" -> "aaa")
    * std::getline(std::cin, s) : 문장입력





