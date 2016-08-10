[ex1]=============================================================================

#include <stdio.h>			// compiler에게 "이 프로그램은 표준입출력을 사용하고 있다" 라고 알려주는 역할

main()				// C언어의 기본 함수. entry point가 되는 곳.
{				// 프로그램의 scope. 여는 brace.
	printf("Hello, World\n");
}				// 닫는 brace



* main 함수가 프로그램의 main stream..
* C언어의 명령어 실행은 항상 위에서부터 아래로 '순차적으로' 실행된다.
=================================================================================




===========================
main 함수의 원형

1). int main()


2). int main( int argc, char *argv[] )


ex). 아래는 표준이 아님. 좋지 않은 방법들.
	void main()		// (X)
	void main(void)		// (X)

	int main(void)
===========================





[ex2]=============================================================================
다음 예제는 [ex1]과 같은 출력을 내 줄 수 있다.
#include <stdio.h>

main()
{
	printf("Hello, ");
	printf("World");
	printf("\n");
}

* 하지만, 위와 다르게 3개의 명령이 차례로 실행된 경우이다.
* 너무 빠르게 세 명령어를 지나가기 때문에 한꺼번에 실행되는 것처럼 보이지만,
* 한꺼번에 세 문장이 실행되는 것이 아니라는 것!!


아래 예제를 컴파일해보면 printf가 한꺼번에 실행되는 것이 아니라는 것을 눈으로 볼 수 있다.
#include <stdio.h>

main()
{
	printf("Hello, ");
	fflush(NULL);
	sleep(1);

	printf("World");
	fflush(NULL);
	sleep(1);

	printf("\n");
	fflush(NULL);
	sleep(1);

}
=================================================================================





#######################################
컴파일 에러
	== 문법적인 오류..
	error message를 보고 수정하면 됨.

1). waring / notice
	경고, 잠재적인 오류

	first.c:4: warning: incompatible implicit declaration of built-in function 'printf'
	------- --                ------------------------------------------------------------------------
	파일   줄                 경고 내용

	* 맨 첫번째 경고를 해결하면, 그 밑의 경고들이 따라서 해결되는 경우가 많음.

2). error
	실행할 수 없을 정도의 오류 ( 반드시 수정을 해줘야 함. )

	first.c:9: error: redefinition of 'main'
	first.c:4: error: previous definition of 'main' was here
	------- --            -----------------------------------------------
	파일    줄	         오류 내용

	first.c: In function 'main':
	first.c:15: error: expected ';' before 'sleep'
	이와 같은 경우, error가 난 15번째 줄 부근에서 오류를 찾아내면 된다.

########################################





[ex3]==============================================================================
화씨온도를 섭씨온도로 변환하는 예제이다.
변수와 산술식을 학습한다.

#include <stdio.h>

/* print Fahrenheit-Celsius table
    for fahr = 0, 20, ... , 300 */
main()
{
	int fahr, celsius;
	int lower, upper, step;

	lower = 0; 		// lower limit of temperature table
	upper = 300;		// upper limit
	step = 20;		// step size

	fahr = lower;
	while ( fahr <= upper ) {
		celsius = 5 * ( fahr - 32 ) / 9;
		printf("%d\t%d\n", fahr, celsius);
		fahr = fahr + step;
	}
}

--[ 짚고 넘어가기 ]--
* indentation ( 들여쓰기 ) 가 매우 중요함. 코드가 길어지면 길어질수록 indentation이 안 돼있으면 디버깅이 어려워진다.
* 가독성을 높이기 위해서 ( 괄호 ) 안에 한 칸씩 띄어쓰는 습관도 좋다.
-----------------------

1). 주석 ( comment )

	/* ... */	: 여러 줄 		
	// 	: 한 줄

	보통, 프로그램을 시작할 때 프로그램의 이력 ( 수정날짜, 개발자, ... ) 을 남기는 용도로 쓰인다.
	변수나 함수의 의미를 주석으로 남기는 경우가 있지만, 되도록이면 주석으로 의미를 달기보다는 ***좋은 네이밍***을 하는 것이 좋다.

2). 변수
	== 변하는 값.

	- 크기를 가진다. ( type 을 가지기 때문에 )
	- 값을 가진다.
	- 주소를 가진다.

	[1] 선언
		- 컴파일러에게 변수의 사용을 알리는 역할

		int a;
		int b;

		int a, b;

		int a, char b; (X)
		int a; char b; (O) ... 근데 사실 이렇게 잘 안하고 따로따로 씀.

		* 선언만 하게 되는 경우에는, 그 변수에 들어가는 값을 예측할 수 없다는 문제점이 있다.
		* 변수 안에는 쓰레기값이 들어있으므로, 선언을 함과 동시에 초기화를 해주는 게 좋다.

	[1-1] 초기화
		- 변수의 선언과 동시에 값을 대입, 할당 ( assignment )

		int a = 10; 	// 정수형 변수 a 가 선언됨과 동시에 초기화가 됐다.
		
		int a;
		a = 10; 		// 변수 a 에 10이라는 값을 대입한 거지, 초기화라고 할 수 없다.

		int a, b, c = 0; (X)	// 이런 식으로 초기화 할 수 없다. 각각의 변수들을 따로 초기화 해줘야 한다.
	
	[2] 표준
		- C99 : 변수가 무조건 프로그램의 맨 앞에 선언되어야 함.
		- C11 : 변수가 중간에 선언돼도 된다.

		* 사용하는 컴파일러가 어떤 표준을 따르느냐에 따라 선언하는 방식이 다르다는 점을 알아두기.

	[3] 타입
		- 변수가 어떤 값을 담게 되는지 
	
		<문자>
		- char : 1바이트 (8비트)

		<정수>
		- short : 2바이트 (16비트)		// 하위 호환성을 위해 존재하는 타입
		- long : 4, 8바이트			// 상위 호환성을 위해 존재하는 타입
		- int : 4바이트 (32비트)
		- long long int : 8바이트		// 32비트 시스템에서 긴 숫자를 표현하기 위해 존재하는 타입

		<실수>
		- float : 4바이트			// 부동소수점
		- double : 8바이트
	
3). lvaue & rvalue 법칙

	- '=' (assign) 기준으로	왼쪽에 올 수 있는 값 (lvalue) 
			 	오른쪽에 올 수 있는 값 (rvalue)
	
	- lvalue 에는 상수가 올 수 없다.

4). loop문

	- 반복적인 실행을 위해서 쓰임.
	- 조건식이 참인 동안 반복문 안의 명령어들을 반복한다.

	- while loop

		fahr <- 0;

		while[0] : fahr <- 0, upper <- 300, true
		while[1] : fahr <- 20, upper <- 300, true
		while[2] : fahr <- 40, upper <- 300, true
		while[3] : fahr <- 60, upper <- 300, true
		...
		while[16] : fahr <- 320, upper <- 300, false


5). 연산자 우선순위

	- 연산자는 왼쪽에서 오른쪽의 순서로(우결합) 처리되는 것이 일반적이다.
	- '=' 대입연산자 는 좌결합. 오른쪽의 값을 왼쪽에 대입. / 대입연산자는 우선순위가 가장 낮다. / 오른쪽의 산술식을 먼저 연산하고나서 대입이 실행된다.


6). 정형화된 출력 ( formatting )

	- 출력의 형식을 지정

	[1] 포맷스트링
		- 변수를 출력하기 위해서 쓰인다.
		- 변수의 출력위치와 타입을 지정

		int apple = 10;
		printf("apple : apple\n");		// apple : apple
	
		printf("apple : %d\n", apple);		// apple : 10
		
		
	[2] 종류
		%d : 10진수 정수
		%u : unsigned int 10진수 양의 정수
		%l, %ul, %ull : long 타입
		%c : 문자
		%s : 문자열
		%f : 실수
		%x : 16진수
		%o : 8진수

==================================================================================






[ex4]===============================================================================
ex3의 출력 테이블 위에 heading을 출력해줘보자.


--[정답 코드]--------------------------------------------
#include <stdio.h>

main()
{
	int fahr, celsius;
	int lower, upper, step;

	lower = 0; 		// lower limit of temperature table
	upper = 300;		// upper limit
	step = 20;		// step size

	fahr = lower;
	
	printf("Fahr\tCel\n");

	while ( fahr <= upper ) {
		celsius = 5 * ( fahr - 32 ) / 9;
		printf("%d\t%d\n", fahr, celsius);
		fahr = fahr + step;
	}
}
------------------------------------------------------------

====================================================================================



[ex5]================================================================================
과제!!!!!
섭씨온도를 화씨온도로 변환하는 프로그램을 작성해보자.

#include <stdio.h>

int main()
{
	int fahr, celsius;
	int upper = 50, lower = -20, step = 5;

	celsius = lower;

	printf( "Cel\tFahr\n" );

	while ( celsius <= upper ) {
		fahr = celsius * 9 / 5 + 32;
		printf( "%d\t"d\n", celsius, fahr );
		celsius += step;
	}
	return 0;
}



===================================================================================








