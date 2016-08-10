자바 표준 Collections


1. collection이란
	배열을 통해 연속된 공간에 데이터를 수집하는 것을 컬렉션이라고 할 수 있다.
	하지만 배열을 사용할 시, 초기 생성할 때 지정된 크기만큼만 공간이 할당되고, 그 공간이 다 활용되지 않더라도 메모리를 차지하고 있는 메모리의 낭비가 발생하거나, 초기 선언했던 	크기 이상으로는 배열에 데이터를 추가할 수 없다는 한계가 있다.
	컬렉션 클래스를 이용하면 배열의 한계를 보완하고 메모리의 활용도를 높일 수 있다.
	배열이 단순 용량적인 측면의 데이터 저장 공간이라면, 컬렉션은 자료구조적인 측면의 데이터 저장 공간이라고 할 수 있다.

2. 자바 Collections Framework
	컬렉션 프레임워크를 이해하기 위한 핵심 인터페이스로는 List, Set, Map 이 있다.
	
	리스트 ( List ) 는 순서가 있는 컬렉션이고,
	셋 ( Set ) 은 중복되지 않은 객체를 모아두기 위한 컬렉션이다.

	리스트나 셋이 순서나 집합적인 개념의 인터페이스라면, 맵은 검색의 개념이 가미된 인터페이스이다.

	맵 ( Map ) 은 데이터를 삽입할 때 키와 값의 형태로 삽입되며, 키를 이용해서 값을 얻을 수 있는 특징이 있다.

￼

	List 하위 클래스로는 다음과 같은 클래스들이 있다.
		— ArrayList
		— Vector
		— LinkedList
		— Stack
	Set 의 하위 클래스로
		— HashSet
		— SortedSet
		— TreeSet
	Map 의 하위 클래스로
		— HashMap
		— HashTable
	

3. Collections 인터페이스의 메서드

	boolean add(Object o)				// o를 컬렉션에 추가
	boolean addAll(Collection c)			// c 안의 객체들을 컬렉션에 추가
	void clear()						// 컬렉션이 가지고 있는 모든 객체들을 삭제
	boolean contains(Object o)			// o가 컬렉션에 있으면 true, 없으면 false
	boolean containsAll(Collection c)		// c 안의 객제들이 컬렉션 안에 있으면 true, 없으면 false
	boolean equals(Object o)				// o와 동일한 컬렉션인지 확인
	int hashCode()						// 컬렉션의 hashCode를 리턴
	boolean isEmpty()					// 비어있는지 확인
	Iterator iterator()					// 컬렉션을 Iterator화 해서 그 값을 리턴
	boolean remove(Object o)				// o가 컬렉션 안에 있으면 삭제
	boolean remove(Collection c)			// c 안의 객체들이 컬렉션 안에 있으면 삭제
	boolean retainAll(Collection c)			// c 안의 객체들과 동일한 객체만 남기고 나머지를 삭제
	int size()							// 컬렉션 안의 객체 수를 리턴
	Object[] toArray()					// 컬렉션 안의 객체들을 배열로 리턴
	Object[] toArray(Object[] a)			// a 를 컬렉션 안에 포함시킨 후 컬렉션을 배열로 리턴



4. Iterator 인터페이스

	Collection 의 데이터를 받아 반복처리 하기 위한 인터페이스

	사용 예시

	HashSet<String> hs = new HashSet<String>();		// String 객체들이 담기는 HashSet hs 생성
	hs.add(“고한경”);							// hs에 새로운 객체 추가
	hs.add(“신선혜”);
	hs.add(“강수지”);
	hs.add(“김수민”);
	
	System.out.println(hs);						// toString() 메소드가 반환되어 hs 안의 객체들이 출력된다.
	System.out.println(hs.size());					// hs의 객체 수가 반환. 현재는 4가 출력된다.

	// Iterator : 자료구조 클래스의 데이터를 받아 반복처리하기 위한 인터페이스
	// .iterator() 메소드를 이용해 Iterator 객체를 반환할 수 있다.
	Iterator<String> iter = hs.iterator();

	while( iter.hasNest() ) {
		System.out.println( iter.next() );
	}
	// 이런식으로 이용할 수 있다.
	// hashMap에는 순서가 없으니 아마 “고한경”, “신선혜”, “강수지”, “김수민”이 순서 상관없이 출력될 것이다.


￼
******* 혹시나 잊어버렸을까 추가하는 내용 *********

인터페이스란?
	추상클래스 ( Abstract Class ) 에서는 추상메서드, 일반메서드 모두 가질 수 있지만,
	인터페이스에서는 오로지 추상메서드만을 가짐.

	그 말은, 필요한 함수가 선언만 되고 인터페이스 내부에서 정의되지 않는다는 말임.

	따라서 해당 인터페이스를 implement하는 클래스들에서 인터페이스 내부에 선언된 메서드들을 재정의 (Override)해서 사용해야 함.
	
자바에서 인터페이스를 쓰는 이유?
	기억할지 모르겠지만 C++에서는 다중상속이 가능했음.
	즉, 하나의 클래스가 부모클래스로 여러 클래스를 상속할 수 있었던 거임.
	하지만 다중상속을 할 경우,
	부모클래스들이 같은 이름을 가지는 변수, 혹은 함수를 가질 때 해당 변수가 모호해지는 문제가 생길 수 있음.

	그래서 이런 다중상속의 기능만을 가져오고, 모호함을 버리기 위해 자바에서 채택한게 인터페이스임.

	하나의 클래스가 여러개의 인터페이스를 implement할 수 있기 때문에 다중상속과 비슷한 역할을 할 수 있고,
	인터페이스 내에서 어떠한 정의도 하지 않기 때문에 모호성을 없앨 수 있음.

여기서 Collections를 인터페이스라고 하는 이유
	위에 쓴 Collections 인터페이스 내부의 메서드들이 선언만 돼있고, 정의는 안돼있는거다.
	그래서 그 하위에 있는 ArrayList나 HashMap같은 클래스들에서 해당 메서드들이 오버라이드되어서 정의되었다.
	그래야 각각의 다른 자료구조에서 (비슷한 의미를 가지는 메서드들이) 각각 상황에 맞게 정의될 수있기 때문이다.
	그래도 우리는 Collections 인터페이스에 어떤 이름의 메서드들이 선언되어있는지만 알면, 
	그러니까 각각의 메서드들이 정확히 어떻게 구현되어있는지 신경쓰지 않아도
	실제 코드를 작성하는데는 아무 문제가 없기 때문에 이번에 우리는 Collections 인터페이스에서 제공하는 메서드들의 이름과 역할을 공부했다.

*****************************************************
