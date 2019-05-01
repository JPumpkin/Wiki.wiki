# Item 5: Prefer auto to explicit type declarations.
* auto는 반드시 초기화해야하므로 초기화되지 않는 경우가 없음
* 이식성 이슈를 피할 수 있음
    * 32/64bit OS로 인한 type size 차이를 피할 수 있음
    * 예: std::vector<int>::size_type - 32bit OS 32bit, 64bit OS 64bit
* 의도치 않은 형식 불일치로 인한 비효율성 문제를 피할 수 있음
* auto를 사용하면 리팩토링이 수월
