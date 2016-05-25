#### [[Data Structure (2016) HW1~6 점수]] (5월18일 수정)

# 공지!!! 다시 채점: 중간 고사 문제 6번
* 이유
    * (c)의 정답이 (-, -, -, -, 9, false, -, 9, -, 2, 7, -, 6, 2, 1)입니다. 현재 (..., 5, 1, 3)을 정답으로 잘못 채점해놓은 상태입니다.
    * (a), (b), (c)의 정답을 표시할 때, return 값이 없는 method를 실행하는 경우 '-'를 사용하여 표시하였는데, 그렇게 하지 않아도 문제 없습니다. 하지만 채점할 때 '-' 등으로 return 값이 없는 것을 표시하지 않아 감점된 경우가 있습니다.
    * 채점 기준에 맞춰 일관적으로 점수가 부여되지 않은 경우를 발견했습니다. 즉, 동일한 답안을 작성했는데 다른 점수를 받은 경우가 있었습니다.
* 절차
    * **5월24일(화) 수업시간까지 답안지를 저에게 제출해주세요.**
    * 제출된 답안지에 한해 다시 채점하고 성적을 정정한 후 돌려주겠습니다.

## 강의 개요
### 평가
* 출석(10%), 과제물(15%), 퀴즈(15%), 중간고사(30%), 기말고사(30%)

## 강의 계획

* Java Programming Basics
    - 왜 method와 class를 사용할까? 복소수 구현을 살펴보자
        + [Complex1.java](../blob/master/ds2016/Complex1.java?ts=4), [Complex2.java](../blob/master/ds2016/Complex2.java?ts=4), [Complex3.java](../blob/master/ds2016/Complex3.java?ts=4), [Complex4.java](../blob/master/ds2016/Complex4.java?ts=4)
* Arrays and Linked Lists
    - 참고: java.util.Vector [API Doc](https://docs.oracle.com/javase/7/docs/api/java/util/Vector.html), [tutorial](https://www.google.co.kr/search?q=java+vector+tutorial)
    - Scoreboard 프로그램
        + 2 개의 java source 사용: [Scoreboard.java](../blob/master/ds2016/Scoreboard.java?ts=4), [GameEntry.java](../blob/master/ds2016/GameEntry.java?ts=4)
        + 1 개의 java source 사용: [Scoreboard1.java](../blob/master/ds2016/Scoreboard1.java?ts=4)
        + Vector를 사용한 1 개의 java source: [Scoreboard2.java](../blob/master/ds2016/Scoreboard2.java?ts=4)
    - Singly linked list (head와 tail 사용)
        + 아래는 단순한 구현부터 조금 더 복잡하지만 세련된 구현을 각각 보여주는 프로그램입니다. **하나씩 보면서 차이를 이해한다면** 공부에 도움이 될 것입니다.
        + 정수(integer)를 가지는 linked list의 단순한 구현
            * [OurIntSinglyLinkedList1.java](../blob/master/ds2016/OurIntSinglyLinkedList1.java?ts=4), [OurIntSinglyLinkedList1_Test.java](../blob/master/ds2016/OurIntSinglyLinkedList1_Test.java?ts=4)
        + 정수(integer)를 가지는 linked list의 구현: 생성자(constructor) 사용
            * [OurIntSinglyLinkedList2.java](../blob/master/ds2016/OurIntSinglyLinkedList2.java?ts=4), [OurIntSinglyLinkedList2_Test.java](../blob/master/ds2016/OurIntSinglyLinkedList2_Test.java?ts=4)
        + 일반적인 타입(generic)을 위한 linked list의 구현
            * Generic은 `<E>`와 같이 쓰는 방법에 대한 것입니다. Generic에 대해서 더 알고 싶다면 교재의 2.5.2절을 (또는 기타 다른 자료를) 참고하세요.
            * [OurSinglyLinkedList.java](../blob/master/ds2016/OurSinglyLinkedList.java?ts=4), [OurSinglyLinkedList_Test.java](../blob/master/ds2016/OurSinglyLinkedList_Test.java?ts=4)
        + 교재에 나와있는 구현: size를 추가로 가지고 있음
            * [SinglyLinkedList.java](../blob/master/ds2016/SinglyLinkedList.java?ts=4), [SinglyLinkedList_Test.java](../blob/master/ds2016/SinglyLinkedList_Test.java?ts=4)
* Analysis Tools
* Recursion
* Stacks and Queues
* ~~List Abstractions~~
    * Java의 linked list class ([java.util.LinkedList](https://docs.oracle.com/javase/7/docs/api/java/util/LinkedList.html))와 iterator ([java.util.ListIterator](https://docs.oracle.com/javase/7/docs/api/java/util/ListIterator.html))의 사용: [ListIter.java](../blob/master/ds2016/ListIter.java?ts=4)
    * 교재에 있는 position 사용: [ListPos.java](../blob/master/ds2016/ListPos.java?ts=4), [LinkedPositionalList.java](../blob/master/ds2016/LinkedPositionalList.java?ts=4), [Position.java](../blob/master/ds2016/Position.java?ts=4), [PositionalList.java](../blob/master/ds2016/PositionalList.java?ts=4)
* Tree Structures
    * 연습문제: R-8.6, R-8.7(a), R-8.12, R-8.19, R-8.20
        * Quiz: 5월17일(화) 16:30~16:40 (정확히 16:40에 제출해야 합니다.)
        * Breadth-first traversal은 수업시간에 추가로 설명하겠습니다.
    * Binary tree traversal 구현 (debug trace 꼭 해보세요!)
        * Linked structure: [Traverse.java](../blob/master/ds2016/Traverse.java?ts=4)
        * Array representation: [TraverseArr.java](../blob/master/ds2016/TraverseArr.java?ts=4)
    * [Cannibals and missionaries problem](https://en.wikipedia.org/wiki/Missionaries_and_cannibals_problem): [Puzzle_MC.java](../blob/master/ds2016/Puzzle_MC.java?ts=4)
* Heaps and Priority Queues
    * ~~9.5 Adaptable Priority Queue~~ (범위 아님)
    * 연습문제: R-9.1, R-9.2, R-9.4, R-9.5, R-9.9, R-9.12, R-9.13, R-9.15, R-9.22
        * Quiz: 5월24일(화) 16:30~16:40
* Hash Tables, Maps, and Skip Lists
    * ~~10.5 Sets, Multisets, and Multimaps~~ (범위 아님)
    * 연습문제: R-10.3, R-10.4, R-10.5, R-10.6, R-10.8, R-10.16, R-10.21, R-10.29
        * Quiz: 5월2일(목) 16:30~16:40
* Search Tree Structures
    * 범위: 11.1, 11.2, 11.3, 11.6.1, 11.6.2
    * 연습문제: R-11.2, R-11.4, R-11.7, R-11.8, R-11.12, R-11.20(a)(b)(c), R-11.25
* Strings and Dynamic Programming
* Sorting and Selections
* Graphs


## 참고

* [Interactive Tutorial](https://www.google.co.kr/search?newwindow=1&espv=2&q=java+interactive+tutorial Java)
* [Advent of Code](http://adventofcode.com)

## Assignment

* 제출 주소: [[http://bsclab.pusan.ac.kr]]
* 참고: 회원가입 필요
* 문의처: 510-1482
* 모든 숙제는 특별한 언급이 없는 경우 __*.java 파일만 제출__

#### [[Data Structure (2016) HW1~6 점수]] (5월18일 수정)

### H/W 7: Using stacks -- postfix evaluation

* 기한: 5월2일(월)
* 중간고사 문제 8번, postfix notation으로 된 수식을 계산하는 method를 구현하시오.
    * [ExprEval.java](../blob/master/ds2016/ExprEval.java?ts=4)의 `calcPostFix()` method 완성
    * `Double` element를 가지는 stack을 사용
    * Queue는 [java.util.Queue](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html)임: push, pop, top operation을 수행하는 method의 이름을 확인할 것
	* 참고: [google: infix to postfix](https://www.google.co.kr/search?q=infix+to+postfix)
	* Debugging technique

### H/W 1~6는 4월24일까지만 제출 가능합니다. 그 이후에 제출하면 점수를 받을 수 없습니다.

### H/W 6: Linked list application -- polynomials

* 기한: 4월11일(월)
* 다음과 같은 하나의 변수 x를 가지는 polynomial(다항식)의 덧셈을 계산해서 출력하는 프로그램을 작성해보자.
```
f = x^4 + 2x^3 + 3x^2 + 4x + 5
g = -2x^3 - 2x - 3
h = f + g = x^4 + 3x^2 + 2x + 2
h = g + f = x^4 + 3x^2 + 2x + 2
h + g = x^4 - 2x^3 + 3x^2 - 1
```
* Polynomial은 circularly linked list로 표현한다.
    * List의 node는 하나의 term을 표현한다.
    * Term 각각의 coefficient와 exponent는 정수이며, coefficient는 0이 아니고 exponent는 음이 아니다.
    * List에서 term은 exponent가 큰 것에서 작은 순으로 연결된다.
    * List는 항상 -1을 exponent로 갖는 특별한 마지막 node를 가지며, 그 node를 `last`로 가리킨다.
        * 아무런 term이 없는(즉, 0을 나타내는) polynomial은 그 특별 node만 가진다.
* List로 표현한 polynomial 덧셈 방식
    * 수업 시간에 논의
* 할 일: 위의 덧셈 방식을 따라서 [Polynomial.java](../blob/master/ds2016/Polynomial.java?ts=4)의 `accumulate()` method를 완성하자. 완성 후 실행하면 위와 동일한 결과를 얻을 수 있다.
    * 제출: 자신이 완성한 Polynomial.java 파일
    * 이 method는 `this` object에 `other` object를 더하는 역할을 한다.
	* 예를 들어, `this`가 (x + 1)이고 `other`이 (x^2 - 1)이라면, 이 method를 수행하고 나면 `this`는 (x^2 + x)가 되고 `other`은 변하지 않는다.
	* 두 polynomial을 더하는 `add()` method는 이 `accumulate()` method를 사용하여 구현된다.
* 알고리즘: `accumulate()`

1. `other`의 제일 첫 node를 `t`라 하고, `this`의 마지막 특수 node `last`를 `q0`라 하고, `q0`의 다음 node를 `q`라 한다.
1. `t`와 `q`가 모두 특수 node를 가리키고 있지 않으면(즉, 모든 term을 더한 것이 아니면) 다음을 수행한다(`while`):
    1. If `t`의 exponent가 `q`의 exponent보다 작으면 다음을 수행:
        1. `q`와 `q0`를 각각 그 다음 node (`next`)를 가르키게 한다.
    1. Else if `t`의 exponent가 `q`의 exponent보다 크면 다음을 수행:
        1. `q0`와 `q` 사이에 `t`와 동일한  coefficient와 exponent를 가지는 새로운 node 삽입한다.
        1. `q0`를 새로 삽입된 node를 가리키게 한다.
        1. `t`를 그것의 다음 node를 가리키게 한다.
    1. Else (`t`의 exponent가 `q`의 exponent와 같음) 다음을 수행:
        1. `q`의 coeffient에 `t`의 coeffient를 더한다.
        1. If `q`의 coeffient가 0이면 다음을 수행:
            1. `q`가 가리키는 node를 삭제한다. (즉, `q`와 `q0.next`를 `q` 다음 node를 가리키게 한다.)
        1. `t`를 그것의 다음 node를 가리키게 한다.

* 보너스 과제: 위의 `accumulate()`를 조금만 수정하면 polynomial의 곱셈도 쉽게 할 수 있다. 곱셈까지 계산하는 [Polynomial2.java](../blob/master/ds2016/Polynomial2.java?ts=4)의 `accumulate()` method를 완성하자.
    * 제출: 자신이 완성한 Polynomial2.java 파일
    * 곱셈 방식: 수업 시간에 논의
        * 힌트: `t.expon`대신 `t.expon + mul_expon`을, `t.coeff`대신 `t.coeff * mul_coeff` 사용
    * 완성 후 실행하면 아래와 같은 결과를 얻을 수 있다:
```
f = x^4 + 2x^3 + 3x^2 + 4x + 5
g = -2x^3 - 2x - 3
h = f + g = x^4 + 3x^2 + 2x + 2
h = g + f = x^4 + 3x^2 + 2x + 2
h + g = x^4 - 2x^3 + 3x^2 - 1
q = x^2 - 2x + 1
q = fq = x^6 - 6x + 5
```

### H/W 5: Matrix class implementation

* 기한: 4월4일(월)
* [Matrix.java](../blob/master/ds2016/Matrix.java?ts=4)에서 `sub()`, `mul(double)`, `mul(Mat)`, `det()` 함수를 완성하여, 실행하면 아래와 같이 정확한 계산값을 출력하도록 만드시오.
```
a =
  [1.0  1.0]
  [1.0  2.0]
b =
  [-2.0  -1.0]
  [-2.0  -1.0]
c = a + b =
  [-1.0  0.0]
  [-1.0  1.0]
d = a - b =
  [3.0  2.0]
  [3.0  3.0]
e = d * -1 = (a - b) * -1 =
  [-3.0  -2.0]
  [-3.0  -3.0]
f = c * e = (a + b) * ((a - b) * -1) =
  [3.0  2.0]
  [0.0  -1.0]
x = |f| = |c * e| = |(a + b) * ((a - b) * -1)| = -3.0
```
* 제출: 자신이 완성한 Matrix.java 파일

### H/W 4: Object instantiation and referencing

* 기한: 3월30일(수)
* [Rogue.java](../blob/master/ds2016/Rogue.java?ts=4)에서 `myDungeon()` 함수의 내용을 바꿔 임의로 만들어지는 것과 똑같은 던전을 만드시오.
    - 프로그램을 수정하여 다시 올렸습니다(3월25일 오전10시). 문제(버그 등)가 있으면 알려주세요.
* 실행한 후, 자신의 학번을 입력하고, 1, 2, 3을 입력해보세요. 3을 입력하고 축하를 받으면 숙제를 제출하면 됩니다.
    - 주의: `package ds;`
    - `myDungeon()` 함수를 읽어보고 조금씩 바꾸어보면 어떻게 동작하는지 알 수 있습니다.
* 제출: 자신이 작성한 `myDungeon()` 함수가 들어있는 Rogue.java 파일
* 참고
    - [Roguelike](https://en.wikipedia.org/wiki/Roguelike) games
    - [Map generation](https://www.google.co.kr/search?q=roguelike+map+generation) for roguelike

### H/W 3: User interaction and control flow

* 기한: 3월23일(수)
* 다음과 같이 **숫자 맞추기** 게임(1부터 100까지)을 하는 Guess.java를 작성해서 제출하시오.
<pre>
Guess? 50
More than 50.
Guess? 75
More than 75.
Guess? 88
Less than 88.
Guess? 81
More than 81.
Guess? 85
Less than 85.
Guess? 83
That's right! It is 83.
</pre>

* 숙제를 통해 배울 수 있는 것
    - 키보드 입력과 화면 출력을 통한 사용자와 상호작용
    - 반복문과 조건문의 사용을 통한 효과적인 프로그래밍

* **알고리즘**(차근차근)
    1. 임의의 수를 만들기 위해 `java.util.Random` object를 하나 만들어 `r`이라 한다.
    1. 사용자가 맞추어야 하는 정수를 1에서 100까지 중에서 하나 임의로 만들어(`r` 사용) `target`에 기억해둔다.
    1. 숫자를 여러 번 입력 받기 위해 `java.util.Scanner` object를 하나 만들어 `s`라 한다(`System.in`을 사용해 만듦).
    1. 다음을 계속 반복해서 수행한다: --- (1)
        1. 화면에 "Guess?"를 출력한다.
        1. 사용자로 부터 숫자를 입력받아(`s` 사용) `input`에 기억한다.
        1. 사용자가 맞췄다면, 즉, `input`이 `target`과 같다면, 다음을 실행한다:
            1. (1)로 계속 반복하는 것을 즉시 그만둔다.
        1. 만일 `target`이 `input`보다 작다면 다음을 수행한다: --- (2)
            1. "Less than (사용자가 입력한 수)."를 출력한다.
        1. (2)가 아니라면 다음을 수행한다:
            1. "More than (사용자가 입력한 수)."를 출력한다.
    1. "That's right! It is (기억하고 있는 수)."를 출력한다.

* 참고
    - 1부터 10까지 숫자 중 하나를 ''맞추기만'' 하는 프로그램, XXX.java:
```java
public class XXX {

	public static void main(String[] args) {
		java.util.Random r = new java.util.Random();
		int target = r.nextInt(10) + 1;

		java.util.Scanner s = new java.util.Scanner(System.in);

		while (true) {
			System.out.print("Guess? ");
			int input = s.nextInt();

			if (input == target) {
				break;
			}
			
			System.out.println("No.");
		}

		System.out.println("That's right! It is " + target + ".");

		s.close();
	}
}
```
* **알고리즘**(간략)
    1. `r` &larr; 새로운 `java.util.Random`의 object.
    1. `target` &larr; `r.nextInt(100) + 1`.
    1. `s` &larr; `System.in`을 사용해 만든 새로운 `java.util.Scanner`의 object.
    1. while True:
        1. 화면에 "Guess?" 출력.
        1. `input` &larr; `s.nextInt()`.
        1. if `input` == `target`:
            1. break.
        1. if `target` < `input`:
            1. 화면에 "Less than (사용자가 입력한 수)." 출력.
        1. else:
            1. 화면에 "More than (사용자가 입력한 수)." 출력.
    1. 화면에 "That's right! It is (기억하고 있는 수)." 출력.

* **(권장) 숙제하는 알고리즘**
    1. `state` &larr; 0.
    1. 다음을 반복한다:
        1. 아래 "**알고리즘**(차근차근)"만 보고 숙제를 해본다.
        1. if 마쳤다:
            1. break.
        1. 아래 "**알고리즘**(간략)"도 같이 보고 해본다.
        1. if 마쳤다:
            1. break.
        1. if `state` == 0:
            1. 아래 "참고" 프로그램을 공부한다.
            1. `state++`.
        1. else if `state` == 1:
            1. "참고" 프로그램을 아래 "**알고리즘**(차근차근)"을 기반으로 안 보고 짜본다.
            1. `state++`.
        1. else:
            1. 친구에게 답이 어떻게 되는지 물어봐서 설명을 잘 듣고 이해한다.
            1. `state` &larr; 0.

### H/W 2: Array 활용

* 이번에는 [촬영을 하지 말아주세요](http://st.depositphotos.com/1054619/4338/v/950/depositphotos_43383903-Photography-prohibited.jpg).
* 기한: 3월16일(수)
* [Birthday problem ~~(paradox)~~](https://en.wikipedia.org/wiki/Birthday_problem)
* 몇 명의 사람이 있는지 입력 받아, 몇 쌍이 같은 생일을 가지는지 출력해보자. 예를 들면,
```
몇 명? 30
1 쌍이 같은 생일을 가집니다.
```
* 만일 세 사람이 있다고 한다면?
```java
import java.util.Random;

public class XXX {

    public static void main(String[] args) {
        Random r = new Random();
        int d1 = r.nextInt(365);
        int d2 = r.nextInt(365);
        int d3 = r.nextInt(365);
        
        int m = 0;
        if (d1 == d2) {
            m++;
        }
        if (d1 == d3) {
            m++;
        }
        if (d2 == d3) {
            m++;
        }
        System.out.println(m + " 쌍이 같은 생일을 가집니다.");
    }
}
```
* 만일 네 사람이라면? 다섯 사람이라면? ...
    - 코드의 길이가 어떻게 증가하나?
    - Array를 사용하면 쉬움!

* **알고리즘**(어떻게 할지 차근차근 써보자)
    1. 사람 명수를 입력 받아 `n`에 기억한다.
    1. 각 사람의 생일을 기억할 수 있도록 크기가 `n`인 정수(integer) array를 만들어 `D`라 한다.
    1. 난수를 만들기 위해 `Random` class의 instance를 하나 만들어 `r`이라 한다.
    1. 정수 `i`를 0부터 `(n - 1)`까지 변화시키면서(for-loop) `i` 번째 사람의 생일을 임의로 생성하는 다음 코드를 실행한다:
        1. 난수 생성 object `r`을 사용하여 0부터 364까지에서 임의의 수를 만들어 `D[i]`에 넣는다.
    1. 생일이 같은 쌍이 몇 개 있을지 기억할 정수 변수 `m`을 선언하고 0으로 초기화한다.
    1. 모든 가능한 쌍 `(i, j)`의 생일을 비교하여 같으면, 즉 `D[i] == D[j]`이면, `m`을 1만큼 증가시킨다.
    1. 몇 쌍이 같은 생일을 가지는지 `m`을 출력한다.

* 참고: 입력받은 개수만큼 0에서 364까지의 난수(random number)를 만들어 array에 저장한 후, 출력하는 프로그램, YYY.java
```java
import java.util.Scanner;
import java.util.Random;

public class YYY {

    public static void main(String[] args) {
        System.out.print("몇 개? ");
        Scanner s = new Scanner(System.in);
        int n = s.nextInt();

        int[] D = new int[n];
        Random r = new Random();
        for (int i = 0; i < n; i++) {
            D[i] = r.nextInt(365);
        }
        
        for (int i = 0; i < n; i++) {
            System.out.println((i + 1) + " 번째 난수: " + D[i]);
        }
    }
}
```

* 구체적으로, 위 **알고리즘**의 6번은:
    1. 정수 변수 i를 0에서부터 `(n - 2)`까지 변화시키면서 아래를 수행한다(for-loop):
        1. 정수 변수 j를 `(i + 1)`에서부터 `(n - 1)`까지 변화시키면서 아래를 수행한다(for-loop):
            1. 만일 `D[i] == D[j]`이면 아래를 수행한다(if-statement):
                1. `m`을 1 증가시킨다.

* **알고리즘**을 조금 더 간략하게 다시 써보면:
    1. `n` &larr; 키보드로 입력.
    1. `D` &larr; 크기가 `n`인 integer array.
    1. `r` &larr; 새로운 `Random` class의 object.
    1. for `i` &larr; 0, 1, ..., `(n - 1)`:
        1. `D[i]` &larr; `r.nextInt(365)`.
    1. `m` &larr; 0.
    1. for `i` &larr; 0, 1, ..., `(n - 2)`:
        1. for `j` &larr; `(i + 1)`, `(i + 2)`, ..., `(n - 1)`:
            1. if `D[i] == D[j]`:
                1. `m` &larr; `m` + 1.
    1. `m` 출력.

### H/W 1: Hello World

* 기한: 3월9일(수)
* [Eclipse](http://www.eclipse.org) 설치
* 제출물
    1. Hello world 프로그램 작성 후 제출
        - 멋진 문구를 만들어 주세요~
        - **주의: *.java 파일만 제출!!**
    1. 위 프로그램이 실행된 화면을 캡처하여 제출