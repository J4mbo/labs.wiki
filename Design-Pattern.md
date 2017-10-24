## what is Design-pattern?
> 디자인 패턴은 자주 사용하는 설계 형태를 정형화해서 이를 유형별로 설계 템플릿을 만들어둔 것을 말한다. 디자인 패턴을 사용하면 효율성과 재사용성을 높일 수 있다.

> 디자인 패턴은 알고리즘처럼 프로그램 코드로 변환하여 바로 사용할 수 있는 것은 아니지만 유사한 상황에서 구조적인 문제를 해결할 수 있는 방안을 제시해준다. 결국 디자인 패턴은 많은 개발자들이 경험으로 체득한 설계 지식을 검증하고 이를 추상화하여 일반화한 템플릿이라 하겠다.
[네이버 지식백과] 디자인 패턴의 이해 (쉽게 배우는 소프트웨어 공학, 2015. 11. 30., 한빛아카데미(주))

## GoF Design-pattern
- 에릭 감마(Erich Gamma), 리처드 헬름(Richard Helm), 랄프 존슨(Ralph Johnson), 존 블리시데스(John Vlissides)가 제안한 GoF(Gang of Four)의 디자인 패턴
- 목적에 따라 생성, 구조, 동작(행위) 패턴으로 나뉜다.

### 생성 패턴
> 객체를 생성하는 것과 관련된 패턴.

- singleton
- prototype
- builder
- factory method
- abstraction factory

### 구조 패턴
> 프로그램 내의 자료구조나 인터페이스 구조 등 프로그램의 구조를 설계하는 데 많이 활용될 수 있는 패턴. 복잡한 형태의 구조를 갖는 시스템을 개발하기 쉽게 만들어주는 패턴이 바로 구조 패턴이다. 따라서 구조 패턴을 이용하면 새로운 기능을 가진 복합 객체를 효과적으로 작성할 수 있다.

- adapter
- composite
- bridge
- decorator
- facade
- flyweight
- proxy

### 동작(행위) 패턴
> 반복적으로 사용되는 객체들의 상호작용을 패턴화한 것으로, 클래스나 객체들이 상호작용하는 방법과 책임을 분산하는 방법을 정의. 행위 패턴은 여러 가지 행위 관련 패턴을 사용하여 독립적으로 일을 처리하고자 할 때 사용한다. 즉 행위 패턴은 메시지 교환과 관련된 것으로, 객체들 간의 행위나 알고리즘 등과 관련된 패턴을 말한다.

- template method
- interpreter
- iterator
- observer
- strategy
- visitor
- chain of responsibility
- command
- mediator
- state
- memento