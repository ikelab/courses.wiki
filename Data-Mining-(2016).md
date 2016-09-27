This class introduces basic concept of data mining and trains students to have ability of handling practical data using data mining technique. R is adopted to conduct the study. The class also provides techniques related to big data, which can be used in real practices.

### Text
* (S) 서민구, "[R을 이용한 데이터 분석 실무](http://r4pda.co.kr/)," 길벗, 2014
* (Z) Yanchang Zhao, [R and Data Mining: Examples and Case Studies](http://www.rdatamining.com/docs/RDataMining-book.pdf), 2015

### References
* (B) 배도선, 이낙영 외, "통계학 이론과 응용," 청문각, 2004

### Grading
* 출석(10%), 숙제(15%), 중간고사(25%), 기말고사(25%), 텀 프로젝트(15%), 기타(10%)

#### 숙제평가 #1 (9/27 수업시간, 전산실)
* [[문제|DM2016 Assignment Evaluation #1]]
  * 채점 기준(각 문제 당)
    * 1점: 관련 코드가 조금이라도 있으면
    * 2점: 관련 코드가 있으면(예: 1번 문제에서 Exercise 3-2의 해답을 붙여놓은 경우)
    * 3점: 문제에 적절한 노력이 보이면
    * 4점: 완벽에 조금 모자라면
    * 5점: 완벽하면
* [여기](http://plms.pusan.ac.kr/mod/assign/view.php?id=70473)에 작성한 코드를 제출해주세요.
* [Assignment](#assignment) 2~4의 숙제 점수를 평가함
* 범위: [Assignment](#assignment) 2~4
  * Assignment 3의 문제들과 유사한 것을 두 문제 출제
     * 예: 행의 개수 `r`과 `c`를 argument로 입력 받아 다음과 같은 `r`-by-`c` 행렬을 만드는 `ex1(r, c)` 함수를 작성하시오.
  ```r
  > ex1(5, 9)
       [,1] [,2] [,3] [,4] [,5] [,6] [,7] [,8] [,9]
  [1,]    9    8    7    6    5    4    3    2    1
  [2,]    0    9    8    7    6    5    4    3    2
  [3,]    0    0    9    8    7    6    5    4    3
  [4,]    0    0    0    9    8    7    6    5    4
  [5,]    0    0    0    0    9    8    7    6    5
  ```
  * Assignment 4의 교재 내용을 약간 변형하여 두 문제 출제
     * 예: iris에서 versicolor 종에 대한 자료 중 Sepal.Length가 평균보다 큰 행만 뽑아내는 함수 `ex2()`를 작성하시오. 이때 Sepal.Length와 Sepal.Width만 결과에 포함되게 하시오.
  * 추가로 전반적인 응용 능력을 확인하는 문제 하나 출제

### Resources
* [RDataMining.com: R and Data Mining](http://www.rdatamining.com/)
* [27 Free Data Mining Books](http://www.dataonfocus.com/21-free-data-mining-books/)
* [R-Fiddle](http://www.r-fiddle.org/)

### 읽을 거리
* [아버지 떠올리며 어르신 C형간염 진료 매진했을 뿐인데](http://media.daum.net/society/welfare/newsview?newsid=20160925192454519)
* [현재가 된 인공지능과 당신의 이야기](https://storyfunding.daum.net/project/4273)

### Schedule (tentative)
1. [Tan et al., Data Mining: Introduction](http://www-users.cs.umn.edu/~kumar/dmbook/dmslides/chap1_intro.ppt)
1. (S) 1장. R 프로그래밍을 위한 환경 준비하기
1. (S) 2장. 데이터 타입
1. (S) 3장. R 프로그래밍
  * ~~07. 객체의 불변성~~, ~~08. 모듈 패턴~~
    * 참고: 취소선(~~이런 것~~)은 수업 시간에 다루지 않는 내용을 표시합니다. 그렇다고 중요하지 않다는 것은 아닙니다. 개별적으로 공부하는 것을 추천하며, 그렇지 않더라도 필요할 때 찾아보기를 바랍니다. 수업 후반에 필요해지면 다시 보도록 하겠습니다.
1. (S) 4장. 데이터 조작 I
  * ~~02. 파일 입출력~~
  * 04. apply 계열 함수: apply(), ~~lapply(), sapply(), tapply(), mapply()~~
    * 참고: 생략한 내용들은 R 프로그램밍을 잘 하기 위해 중요한 것들입니다. 뒤에 필요할 때 같이 볼 예정입니다.
    * 참고: 모르는 함수 또는 명령어가 나오면, 종이책을 가지고 있다면 제일 마지막 "찾아보기"를 확인하고, PDF 문서를 가지고 있다면 검색(Ctrl-F) 기능을 사용해서 설명을 찾아보면 됩니다. 물론 Google이 최고입니다.
  * ~~08. 데이터 프레임 컬럼 접근~~
  * ~~11. 편리한 처리를 위한 데이터의 재표현, 12. MySQL 연동~~
1. (S) ~~5장. 데이터 조작 II~~
1. (S) 6장. 그래프
1. (S) 7장. [통계분석](https://nbviewer.jupyter.org/urls/dl.dropbox.com/s/40nak4fxec7p3we/s07.ipynb)
  * 04. 분할표: 분할표 작성, 합/비율의 계산, 독립성 검정, ~~피셔의 정확 검정, 맥니마 검정~~
  * 06. 상관 분석: 피어슨 상관 계수, ~~스피어만 상관 계수, 켄달의 순위 상관 계수, 상관 계수 검정~~
  * 07. 추정 및 검정: 일표본 평균, 독립 이표본 평균, ~~짝지은 이표본 평균, 이표본 분산, 일표본 비율, 이표본 비율~~
1. (S) 8장. 선형회기
1. (S) 9장. 분류알고리즘 I: 데이터 탐색, 전처리, 모델 평가 방법 설정
1. (S) 10장. 분류알고리즘 II: 기계 학습 알고리즘
1. (Z) Clustering
1. (Z) Outlier detection
1. (Z) Time series analysis and mining
1. (Z) Association rules
1. (Z) Social network analysis

### 선택
* [모든 수강생](http://ike.ie.pusan.ac.kr/cgi-bin/sequence_c.py?a=강재철,권민국,김근순,김민웅,김보성,김서영,김소담,김재혁,김정욱,김주연,동슈징,민영준,박성문,박원주,박진형,샤빙,신후철,원초롱,이하준,임지원,정성화,정종원,정진환,최수현,홍상우)

### Assignment
1. (9/6 수업시간까지) Tan et al.의 Data Mining: Introduction 및 관련 자료(아무거나) 읽기
  * 임의로 지정된 학생이 자료 또는 데이터 마이닝 관련 내용 질문
  * (숙제 점수로 채점하지 않음)
1. (9/8 수업시간까지) (S) "2장 데이터 타입" 공부
  * 강의시간에 질의응답 후, 임의로 지정된 학생이 문제 풀이와 설명
  * 다음 주 변수 이름으로 적절한 것은?
    * `a`, `2a`, `a2`, `x.y`, `.2`, `.x`, `a-b`
  * 다음의 벡터를 만드시오:
    * (1, 2, 3, ..., 19, 20)
    * (20, 19, ..., 2, 1)
    * (1, 2, 3, ..., 19, 20, 19, 18, ..., 2, 1)
      * 참고: `identical(c(c(1,2), c(2,3)), c(1,2,2,3)) == TRUE`
    * (4, 6, 3)를 만들고 `tmp` 변수에 저장하시오.
    * (4, 6, 3, 4, 6, 3, ..., 4, 6, 3), 여기서 4는 10번 반복
  * 벡터 v를 ("a", "b", "c", ..., "j")로 하자(참고: `letters`를 확인해볼 것).
    * `v`의 길이를 구하시오.
    * 3번 째 값이 무엇인지 보이시오.
    * `v`로부터 ("c", "d", "e", "f") 벡터를 만드시오.
    * `v`에서 "b"와 "c"를 제외한 새로운 벡터를 만드시오.
  * 숫자를 저장한 벡터 `x`에 대하여:
    * 모든 요소에 3을 곱한 결과를 보이시오.
    * 모든 요소 각각을 10에서 나눈 결과를 보이시오.
  * `x.lis <- list(a=1:10, b=letters[1:3], b=matrix(1:10,ncol=2))`를 고려하자.
    * `x.lis$a`와 `x.lis$b`는 각각 무엇인가?
    * `x.lis[3]`과 `x.lis[[3]]`은 각각 무엇인가?
    * `x.lis[3]`과 `x.lis[[3]]`의 타입은 각각 무엇인가?
  * 1부터 9까지의 수로 구성된 3x3 행렬 `A`를 만드시오.
    * 1행과 2행만 보이시오.
    * 3열만 보이시오.
    * 1행, 3행, 1열, 3열의 값만 추출하시오.
  * 3x3 단위행렬(identity matrix) `B`를 만드시오(참고: `diag()`).
    * `B`와 `A`의 [element-wise](http://www.statmethods.net/advstats/matrix.html) 덧셈, 뺄셈, 곱셉, 나눗셈을 수행하시오.
    * `A`와 `B`가 같은 행렬인지 확인하시오(element-wise 아님, 즉, `A == B`아님).
  * 다음의 연립방정식의 해를 구하려한다: x + y - z = 0, 2x - y + 3z = 9, x + 2y + z = 8
    * 위의 연립방정식을 A &middot; w = b의 행렬로 표시할 때 `A`와 `b`를 만드시오.
    * `A`의 역행렬을 구하여 w를 구하시오.
    * `solve()`를 사용하여 w를 구하시오.
    * `A`와 w의 곱이 `b`가 맞는지 확인하시오.
  * `A <- matrix(1:9, ncol=3)`와 `B <- matrix(9:1, ncol=3)`를 고려하자.
    * `A[`xxx`, `yyy`]`의 xxx와 yyy에 무엇을 적어넣으면 그 결과가 `B`와 같아지는가?
  * 다음의 데이터 프레임을 고려하자: `d <- data.frame(x=c(1, 2, 3, 4, 5), y=c(2, 4, 6, 8, 10))`
    * `d`에 ('M', 'F', 'M', 'F', 'M')의 값을 가지는 컬럼 z를 추가하시오.
    * `d`의 컬럼 y만 보이시오.
    * `d`의 2번째 행 3번째 열에 있는 값을 보이시오.
    * `d`에서 1행부터 3행까지 y와 z 컬럼만 선택해서 보이시오.
1. (9/13 수업시간까지) Grinberg, Reed, [Programming Exercises for R](http://www2.warwick.ac.uk/fac/sci/statistics/staff/academic-research/reed/rexercises.pdf)에서
  * Exercises 1. Vector
  * Exercises 2. Matrices
  * Exercises 3. Simple Functions
  * (S)의 3장을 공부하고, 4장에서 관련된 내용을 찾아보세요(`apply()`, `sapply()` 등)
1. (9/20) (S) 6장까지 위 [Schedule](#schedule-tentative)에 지정된 범위 내용 공부

### Term Project
* (추후 일정 공지)
