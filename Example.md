#include <iostream>
#include <ostream>
using namespace std;

class String {
 private:
  char *buff;
  int size;
  static int *ref;
 protected:
 public:
  String() {

  }
  String(const char *str) {
    // malloc buff
    *ref++;
  }

  String(const String &str) {
    this->buff = str.buff;
    this->size = str.size;
    *ref++;
  }

  String &operator=(const String &str) {
    if (this != &str) {
      // not same object
      this->buff = str.buff;
      this->size = str.size;
      *ref++;
    }
    return *this;
  }

  friend ostream& operator<<(ostream& os, const String& pt) {

    return os;
  }

  ~String() {
    *ref--;
    if (*ref == 0) {
      // free buff
    }
    buff = nullptr;
  }
};

int main() {
// 1단계. 생성자, 소멸자, 화면 출력
  String s1 = "hello";
  cout << s1 << endl;
// 2단계. 복사 생성자
  String s2 = s1;
  cout << s2 << endl;
// 3단계. 대입연산자
  String s3 = "student";
  s3 = s1;
  cout << s3 << endl;
// 4단계. 자신과의 대입
  s1 = s1;
  cout << s1 << endl;
// 5단계. 디폴트 생성자
  String s4;
  cout << s4 << endl;
}