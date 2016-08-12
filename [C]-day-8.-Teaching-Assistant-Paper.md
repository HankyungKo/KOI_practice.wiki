================================================================
==Chapter3. Control Flow==============================================
================================================================

[ Statements and Block ]

- ;	 : 문장의 끝을 나타내는 마침표 역할을 한다.
- { }	 : 영역을 나타낸다.

	* block 을 함수의 정의나, 제어문에서만 쓰이는 게 아니라, 변수의 scope를 나누기 위해서
	   함수 내에서 블록을 따로 만들어줄 수도 있다.
	:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
	#include <stdio.h>

	int main()
	{
	        int i = 10;
	        {
	                int i = 20;
	                printf("%d\n", i);		// 20
	        }
	        printf("%d\n", i);		// 10
	        return 0;
	}
	::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

[ If - Else ]

	- 기본 형태
	~~~~~~~~~~~~~
	if ( expression ) {
		statement
	} else {
		statement
	}
	~~~~~~~~~~~~~

	- 다중 조건
	~~~~~~~~~~~~~
	if ( expression ) {
		statement
	} else if ( expression ) {
		statement
	} else if (expression ) {
		statement
	} else {
		statement
	}
	~~~~~~~~~~~~~
	* 이 경우, 첫 번째 조건이 만족되면, 나머지는 실행되지 않는다.
	* 그래서 최선의 경우 1번만 실행되고, 최악의 경우 expression을 모두 다 거친다.

	
[ 예제 1 ]----------------------------------------------------------------------
// 점수가 90점 이상이면 'A'
// 점수가 80점 이상이면 'B'
// 점수가 70점 이상이면 'C'
// 그 외의 점수는 'F'
// 라고 출력하는 프로그램

#include <stdio.h>

int main()
{
	int score = 0;
	scanf("%d", &score);

	if ( score >= 90 ) {
		putchar('A');
	} else if ( score >= 80 ) {
		putchar('B');
	} else if ( score >= 70 ) {
		putchar('C');
	} else {
		putchar('F');
	}

	return 0;
}

// 순서가 바뀌면 제대로 작동하지 않는다.
// 위에서부터 차례로 조건을 보기 때문에 순서를 잘 고려해줘야 한다.

--------------------------------------------------------------------------------


[ 예제 2 ]---------------------------------------------------------------------
// 논리연산자를 이용한 다중조건문
// 변수 A의 값이 10보다 크거나,
// 변수 B의 값이 15와 같거나,
// 변수 C의 값이 20보다 작으면
// 변수 D에 100을 대입한다.

	if ( A > 10 || B == 15 || C < 20 ) {
		D = 100;
	}

* 이런 경우, 조건들의 순서에 따라 효율성이 달라진다.
* 예를 들어 앞의 조건이 참이면, 뒤의 조건은 체크하지 않는다.
* 따라서, 좀더 확률이 높은 조건을 앞쪽에 써주면 성능이 더 좋아질 수 있다.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
// 변수 A의 값이 10보다 크고,
// 변수 B의 값이 15와 같고,
// 변수 C의 값이 20보다 작으면
// 변수 D에 100을 대입한다.

	if ( A > 10 && B == 15 && C < 20 ) {
		D = 100;
	}

* 이 경우에도 거짓일 확률이 더 높은 조건을 앞쪽에 써주는 것이 성능이 더 좋다.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
// 변수 A의 값이 10보다 크고,
// 변수 B의 값이 15와 같거나,
// 변수 C의 값이 20보다 작으면
// 변수 D에 100을 대입한다.

	if ( A > 10 && B == 15 || C < 20 ) {
		D = 100;
	}

--------------------------------------------------------------------------------


[ Switch ]

	- 기본 형태
	~~~~~~~~~~~~~~~~~~~~~~~~~
	switch ( expression ) {
		case const-expr: statements1;
		case const-expr: statements2;
		...
		default: statements
	}
	~~~~~~~~~~~~~~~~~~~~~~~~~~
	- 변수의 값에 따라서 실행하는 case가 달라진다.
	- 해당하는 case가 없는 경우에 default 항목이 실행된다.

[ 예제 3 ]----------------------------------------------------------------------

#include <stdio.h>

int main()
{
        int c, i, nwhite, nother, ndigit[10];

        nwhite = nother = 0;
        for ( i = 0; i < 10; i++ ) {
                ndigit[i] = 0;
        }
        while ( ( c = getchar() ) != EOF ) {
                switch (c) {
                case '0': case '1': case '2':
                case '3': case '4': case '5':
                case '6': case '7': case '8':
                case '9':
                        ndigit[ c - '0' ]++;
                        break;
                case ' ': case '\n': case '\t':
                        nwhite++;
                        break;
                default:
                        nother++;
                }
        }
        printf("digits = ");
        for ( i = 0; i < 10; i++ ) {
                printf(" %d", ndigit[i]);
        }
        printf(", white space = %d, other = %d\n", nwhite, nother);
        return 0;
}

---------------------------------------------------------------------------------

[ 예제 4 ]----------------------------------------------------------------------
// 임의의 숫자 세 개를 비교하여 가장 큰 수를 출력하는 프로그램을 작성.
// 단, 같은 숫자는 존재하지 않는다.
// switch 문을 이용하여 작성.

#include <stdio.h>

int main()
{
        int num1, num2, num3;
        int biggest;
        scanf("%d %d %d", &num1, &num2, &num3);
        biggest = num1;

        switch( biggest / num2 ) {
                case 0:
                        biggest = num2;
        }

        switch( biggest / num3 ) {
                case 0:
                        biggest = num3;
        }
        printf("%d\n", biggest);
        return 0;
}


---------------------------------------------------------------------------------


[ 예제 5 ]----------------------------------------------------------------------
// Write a function escape(s, t) that converts characters like newline and tab
// into visible escape sequences like \n and \t as it copies the string t to s.
// Use a switch. Write a function for the other direction as well,
// converting escape sequences into the real characters.

#include <stdio.h>
#define MAXLINE 1000

void escape ( char[], char[] );

int main()
{
        char prev_str[MAXLINE] = {0, };
        char after_str[MAXLINE] = {0, };
        char c;
        int i = 0;

        while ( ( c = getchar() ) != EOF ) {
                prev_str[i++] = c;
        }
        escape(prev_str, after_str);

        printf("%s\n", after_str);
        return 0;
}

void escape ( char prev_str[], char after_str[] )
{
        int i = 0, j = 0;
        while ( prev_str[i++] != 0 ) {
                switch( prev_str[i - 1] ) {
                case '\n': after_str[j++] = '\\'; after_str[j++] = 'n'; break;
                case '\t': after_str[j++] = '\\'; after_str[j++] = 't'; break;
                default: after_str[j++] = prev_str[i - 1];
                }
        }
}



---------------------------------------------------------------------------------


================================================================
================================================================
