# 강의 계획
* Java Programming Basics
    - 왜 method와 class를 사용할까? 복소수 구현을 살펴보자
        + [Complex1.java](../../blob/master/ds2016/Complex1.java), [Complex2.java](../../blob/master/ds2016/Complex2.java), [Complex3.java](../../blob/master/ds2016/Complex3.java), [Complex4.java](../../blob/master/ds2016/Complex4.java)
* Arrays and Linked Lists
    - 참고: java.util.Vector [API Doc](https://docs.oracle.com/javase/7/docs/api/java/util/Vector.html), [tutorial](https://www.google.co.kr/search?q=java+vector+tutorial)
    - Scoreboard 프로그램
        + 2 개의 java source 사용: [Scoreboard.java](../../blob/master/ds2016/Scoreboard.java), [GameEntry.java](../../blob/master/ds2016/GameEntry.java)
        + 1 개의 java source 사용: [Scoreboard1.java](../../blob/master/ds2016/Scoreboard1.java)
        + Vector를 사용한 1 개의 java source: [Scoreboard2.java](../../blob/master/ds2016/Scoreboard2.java)
    - Singly linked list (head와 tail 사용)
        + 아래는 단순한 구현부터 조금 더 복잡하지만 세련된 구현을 각각 보여주는 프로그램입니다. '''하나씩 보면서 차이를 이해한다면''' 공부에 도움이 될 것입니다.
        + 정수(integer)를 가지는 linked list의 단순한 구현
            * [OurIntSinglyLinkedList1.java](../../blob/master/ds2016/OurIntSinglyLinkedList1.java), [OurIntSinglyLinkedList1_Test.java](../../blob/master/ds2016/OurIntSinglyLinkedList1_Test.java)
        + 정수(integer)를 가지는 linked list의 구현: 생성자(constructor) 사용
            * [OurIntSinglyLinkedList2.java](../../blob/master/ds2016/OurIntSinglyLinkedList2.java), [OurIntSinglyLinkedList2_Test.java](../../blob/master/ds2016/OurIntSinglyLinkedList2_Test.java)
        + 일반적인 타입(generic)을 위한 linked list의 구현
            * Generic은 `<E>`와 같이 쓰는 방법에 대한 것입니다. Generic에 대해서 더 알고 싶다면 교재의 2.5.2절을 (또는 기타 다른 자료를) 참고하세요.
            * [OurSinglyLinkedList.java](../../blob/master/ds2016/OurSinglyLinkedList.java), [OurSinglyLinkedList_Test.java](../../blob/master/ds2016/OurSinglyLinkedList_Test.java)
        + 교재에 나와있는 구현: size를 추가로 가지고 있음
            * [SinglyLinkedList.java](../../blob/master/ds2016/SinglyLinkedList.java), [SinglyLinkedList_Test.java](../../blob/master/ds2016/SinglyLinkedList_Test.java)
* Analysis Tools
* Recursion
* Stacks and Queues
* List Abstractions
* Tree Structures
* Heaps and Priority Queues
* Hash Tables, Maps, and Skip Lists
* Search Tree Structures
* Strings and Dynamic Programming
* Sorting and Selections
* Graphs
