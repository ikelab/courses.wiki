This class introduces basic concept of data mining and trains students to have ability of handling practical data using data mining technique. R is adopted to conduct the study. The class also provides techniques related to big data, which can be used in real practices.

### Text
* (S) 서민구, [R을 이용한 데이터 분석 실무](http://r4pda.co.kr/), 길벗, 2014
* (Z) Yanchang Zhao, [R and Data Mining: Examples and Case Studies](http://www.rdatamining.com/docs/RDataMining-book.pdf), 2015

## Resources
* [RDataMining.com: R and Data Mining](http://www.rdatamining.com/)
* [27 Free Data Mining Books](http://www.dataonfocus.com/21-free-data-mining-books/)
* [R-Fiddle](http://www.r-fiddle.org/)

### Grading
* 출석(10%), 숙제(15%), 중간고사(25%), 기말고사(25%), 텀 프로젝트(15%), 기타(10%)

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
1. (S) 7장. 통계분석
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

### Assignment
1. (9/6) Tan et al.의 Data Mining: Introduction 및 관련 자료(아무거나) 읽기
  * 임의로 지정된 학생이 자료 또는 데이터 마이닝 관련 내용 질문
  * (숙제 점수로 채점하지 않음)
1. (9/8) (S) "2장 데이터 타입" 공부
  * 강의시간에 질의응답 후, 임의로 지정된 학생이 문제 풀이와 설명
  * 다음의 벡터를 만드시오:
    * (1, 2, 3, ..., 19, 20)
    * (20, 19, ..., 2, 1)
    * (1, 2, 3, ..., 19, 20, 19, 18, ..., 2, 1)
    * (4, 6, 3)를 만들고 `tmp` 변수에 저장하시오.
    * (4, 6, 3, 4, 6, 3, ..., 4, 6, 3) where there are 10 occurrences of 4.
  * 벡터 v = ("a", "b", "c", "d", "e", "f", "g")가 주어졌을 때:
    * v의 길이를 구하시오.
    * 3번 째 값이 무엇인지 보이시오.
    * v로부터 ("c", "d", "e", "f") 벡터를 만드시오.
    * "b"와 "c"를 제외한 새로운 벡터를 만드시오.
  * 숫자를 저장한 벡터 `x`에 대하여:
    * 모든 요소에 3을 곱한 결과를 보이시오.
    * 모든 요소 각각을 10에서 나눈 결과를 보이시오.
  * 1부터 9까지의 수로 구성된 3x3 행렬 `y`를 만드시오.
    * 1행과 2행만 보이시오.
    * 3열만 보이시오.
    * 1행, 3행, 1열, 3열의 값만 추출하시오.
  * 3x3 단위행렬(identity matrix) `z`를 만드시오.
    * `z`와 `y`의 component-wise 덧셈, 뺄셈, 곱셉, 나눗셈을 수행하시오.
    * `y`의 역행렬을 구하시오.
  * 다음의 연립일차방정식의 해를 구하시오:
    * x + y - z = 0
    * 2x - y + 3z = 9
    * x + 2y + z = 8

### Term Project
* (추후 일정 공지)
