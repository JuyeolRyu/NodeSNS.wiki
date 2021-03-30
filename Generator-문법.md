* 함수를 멈췄다가 사용자가 원할 때 다시 실행할 수 있는 JS 문법이다.
* next()를 사용해서 실행하고 yield를 사용해서 중단점을 사용할 수 있다.
* async await 문법이 나오기 전에는 yield를 사용해서 비동기 처리를 하기도 했다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdmpbXn%2Fbtq1uwDmtCV%2FI4YHj0AAVTywjjMKKd4bI1%2Fimg.png)
위와 같은 제너레이터 함수가 아니라 일반 함수라면 1,2,3이 바로 출력이 된다.
하지만 제너레이터 함수의 경우 바로 실행되지 않고 기다렸다가 gen.next()를 입력해주면 실행되게 된다.


***

그리고 제너레이터 함수 내에 yield를 사용해서 중단점을 설정해줄수 있다.
한번 next()로 실행하면 yield 중단점에서 멈추게 되고 다시 한번 next()로 실행하면 yield 다음부터 실행되게 된다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbik96J%2Fbtq1nHzROY7%2FHjpoRLwEmBXoYhcClhUHQ1%2Fimg.png)
또한 yield 에 값을 지정해 주면 value에 값이 나오는 것을 확인할 수 있다.
yield에 iterable한 값을 *를 사용하여 넣어 줄 수도 있다.
아래의 두 함수는 같은 기능을 하는 함수이다.

function* generator(){
	yield 1;
    yield 2;
    yield 3;
};
function* generator(){
	yield * [1,2,3];
};
그리고 done은 제너레이터 함수가 끝났는지 여부가 저장되었다.

