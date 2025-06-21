# **리팩토링 적용 보고서**

## 1. 개요

이 보고서는 Sprint 4에서 Mission Hampossible 프로젝트에서 리팩토링된 코드를 분석하고, 해당 리팩토링이 프로젝트의 유지보수성과 확장성을 어떻게 개선했는지 설명한다. 강의 시간에 학습한 Refactoring Approches를 기반으로 분석하며, 코드 구조의 유지보수성, 확장성, 테스트 용이성 측면에서의 효과도 포함한다. 이어지는 글에서는 하나의 거대한 기능을 유지하면서 세부적인 코드를 리팩토링한 방식을 서술한다. Refactoring Approches별로 적용된 script는 보고서의 마지막 [참고]부분에서 확인할 수 있다.

## 2. Cinematic

### `CameraManager.cs`
* Dealing with Inheritances (Collapse hierarchy)
  * `CameraManager.cs`는 Cinematic Scene 작업 중 카메라 위치 Debugging 과정만을 위해 제작되었으므로 더 이상 아무런 기능도 사용되지 않기 때문에 삭제한다.

## 3.

## 참고: Refactoring Approches별 구분

### Basic Methods
Basic Methods는 더 명확하고 효율적인 코드를 위해 작고 점진적인 변화를 만드는 접근 방식이다. Basic Methods를 통해 리팩토링된 script는 다음과 같다.

* Extract method
  * 하나의 상위 기능을 별도의 하위 기능들로 분리
  * 적용 예시: 
* Inline method
  * 별도의 하위 기능들을 하나의 상위 기능으로 병합
  * 적용 예시:
* Extract variable
  * 복잡한 연산 과정의 variable을 여러 단계로 분리하여 표현
  * 적용 예시: 
* Inline variable
  * 여러 연산 과정을 통해 도출되는 variable을 하나의 단계로 병합하여 표현
  * 적용 예시: 
* Split phase
  * 하나의 method를 단계별로 분리하여 여러 method들로 분리
  * 적용 예시: 

### Encapsulation
Encapsulation은 class의 내부 상태를 숨기고 외부 접근으로부터 직접 액세스를 차단하여 추상화를 강화하는 접근 방식이다. Encapsulation을 통해 리팩토링된 script는 다음과 같다.

* Encapsulate variable
  * public으로 선언된 variable을 private으로 변경하고 getter, setter를 통해 접근하도록 변경
  * 적용 예시: 
* Encapsulate collection
  * public으로 선언된 collection을 private으로 변경하고 method를 통해 간접적으로 수정하도록 변경
  * 적용 예시: 
* Replace primitive with object
  * primitive 자료형의 variable을 하나의 객체로 변경하면서 관련 데이터 혹은 method를 함께 묶어냄
  * 적용 예시:
* Replace parameter with query
  * method를 호출할 때 객체 내부적으로 참조할 수 있는 값을 매개변수로 넘겨주지 않도록 수정
  * 적용 예시: 
* Extract class
  * 하나의 class가 너무 많은 데이터 저장 혹은 기능을 수행하고 있다면 여러 class로 분리
  * 적용 예시: 

### Moving Features
Moving Features는 정렬되지 않은 기능을 이동시킴으로써 책임 분담을 명확하게 하는 접근 방식이다. Moving Features를 통해 리팩토링된 script는 다음과 같다.

* 

### Organizing Data
Organizing Data는 데이터 더 일관성, 유지 및 관리 가능성을 향상하는 접근 방식이다. Organizing Data를 통해 리팩토링된 script는 다음과 같다.

### Simplifying Conditional Logic
Simplifying Conditional Logic은 여러 조건을 간단하고 명확하게 표현하는 접근 방식이다. Simplifying Conditional Logic을 통해 리팩토링된 script는 다음과 같다.

### Dealing with Inheritances
Dealing with Inheritances는 자칫 이해하기 어려운 계층 구조로 이어질 수 있는 상속(Inheritance)의 구조를 명확히 하는 접근 방식이다. Dealing with Inheritances를 통해 리팩토링된 script는 다음과 같다.
