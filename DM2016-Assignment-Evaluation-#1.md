### 1. Vector
Vector `x`와 정수 `n`을 입력으로 받아 `n` 기간의 가중평균(moving average)을 구하는 함수 `fn1(x, n)`을 작성하시오. 예를 들어 `x`가 (1, 3, 5, 7, 9)일 때, `n`이 2라면 결과는 (2, 4, 6, 8)이며 `n`이 3이라면 결과는 (3, 5, 7)이 된다. 구체적인 실행 예시는 다음과 같다:
```r
> x = c(10, 18, 29, 15, 30, 12, 16, 8, 22, 14, 15, 27, 30, 23, 15)
> fn1(x, 3)
 [1] 19.00000 20.66667 24.66667 19.00000 19.33333 12.00000 15.33333 14.66667
 [9] 17.00000 18.66667 24.00000 26.66667 22.66667
> fn1(x, 6)
 [1] 19.00000 20.00000 18.33333 17.16667 17.00000 14.50000 17.00000 19.33333
 [9] 21.83333 20.66667
```
* 해답
```r
fn1 <- function(x, n) {
	rowSums(outer(1:(length(x) - n + 1), 1:n, function(i, j) {x[i + j - 1]})) / n
}
```
* 다른 해답
```r
fn1 <- function(x, n) {
	apply(sapply(1:n, function(k) {x[k:(length(x) - n + k)]}), 1, sum) / n
}
```

### 2. Matrix
주어진 `n`에 대하여 `n` 줄의 크기를 가지는 [파스칼의 삼각형](https://ko.wikipedia.org/wiki/%ED%8C%8C%EC%8A%A4%EC%B9%BC%EC%9D%98_%EC%82%BC%EA%B0%81%ED%98%95)을 만드는 함수 `fn2(n)`을 작성하시오. 구체적인 실행 예시는 다음과 같다:
```r
> fn2(3)
     [,1] [,2] [,3]
[1,]    1   NA   NA
[2,]    1    1   NA
[3,]    1    2    1
> fn2(6)
     [,1] [,2] [,3] [,4] [,5] [,6]
[1,]    1   NA   NA   NA   NA   NA
[2,]    1    1   NA   NA   NA   NA
[3,]    1    2    1   NA   NA   NA
[4,]    1    3    3    1   NA   NA
[5,]    1    4    6    4    1   NA
[6,]    1    5   10   10    5    1
```
* 해답
```r
fn2 <- function(n) {
	p = diag(n)
	p[, 1] = 1
	for (i in 3:n) {
		for (j in 2:(i - 1)) {
			p[i, j] = p[i - 1, j - 1] + p[i - 1, j]
		}
	}
	p[p == 0] = NA
	p
}
```
* 다른 해답
```r
fn2 <- function(n) {
	p = outer(0:(n - 1), 0:(n - 1), choose)
	p[p == 0] = NA
	p
}
```

### 3. Data manipulation
`iris` 데이터 세트에서 versicolor 종에 대한 자료 중 Sepal.Length가 **평균보다 1.1배 이상 큰** 행만 골라내는 함수 `fn3()`를 작성하시오. 결과는 Sepal.Length와 Sepal.Width만 포함하도록 하며, Sepal.Length와 Sepal.Width 순으로 정렬하시오. 구체적인 실행 예시는 다음과 같다:
```r
> fn3()
   Sepal.Length Sepal.Width
55          6.5         2.8
59          6.6         2.9
76          6.6         3.0
78          6.7         3.0
66          6.7         3.1
87          6.7         3.1
77          6.8         2.8
53          6.9         3.1
51          7.0         3.2
```
* 해답
  * 평균을 전체 평균이 아니라 versicolor 종의 평균을 사용해도 무방합니다.
```r
fn3 <- function() {
	x = subset(iris, Species == 'versicolor' & Sepal.Length > mean(iris$Sepal.Length) * 1.1,
		select=c(Sepal.Length, Sepal.Width))
	orderBy(~ Sepal.Length + Sepal.Width, x)
}
```

### 4. Graphing
정규분포를 따르는 난수를 생성하는 함수 `rnorm()`과 확률밀도함수를 구하는 함수 `dnorm()`을 사용하여, `n`을 입력 받아 표준정규분포에서 `n` 개의 난수를 뽑아 histogram과 표준정규분포의 확률밀도함수를 동시에 그리는 함수 `fn4(n)`을 작성하시오. 구체적인 실행 예시는 다음과 같다:
```r
> fn4(100)
```
![](https://github.com/ikelab/courses/blob/master/dm2016/fn4_100.png)
```r
> fn4(10000)
```
![](https://github.com/ikelab/courses/blob/master/dm2016/fn4_10000.png)
* 해답
```r
fn4 <- function(n) {
	hist(rnorm(n), freq=F)
	x = seq(-4, 4, 0.01)
	y = dnorm(x)
	lines(x, y)
}
```
