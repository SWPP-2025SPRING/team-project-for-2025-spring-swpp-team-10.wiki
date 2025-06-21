# **리팩토링 적용 보고서**

## 1. 개요

본 프로젝트는 Unity를 기반으로 한 게임에서 

이에 따라 일부 코드를 리팩토링함으로써 통해 Good Design Principle에 적합하도록 수정하였다. 주요하게 적용된 리팩토링 접근 방식은 아래와 같으며, 각각의 자세한 예시는 이어지는 항목에서 확인할 수 있다.

### Basic Methods
Basic Methods는 더 명확하고 효율적인 코드를 위해 작고 점진적인 변화를 만드는 접근 방식이다.

### Encapsulation
Encapsulation은 class의 내부 상태를 숨기고 외부 접근으로부터 직접 액세스를 차단하여 추상화를 강화하는 접근 방식이다.

### Moving Features
Moving Features는 정렬되지 않은 기능을 이동시킴으로써 책임 분담을 명확하게 하는 접근 방식이다.

### Organizing Data
Organizing Data는 데이터 더 일관성, 유지 및 관리 가능성을 향상하는 접근 방식이다.

### Simplifying Conditional Logic
Simplifying Conditional Logic은 여러 조건을 간단하고 명확하게 표현하는 접근 방식이다.

### Dealing with Inheritances
Dealing with Inheritances는 자칫 이해하기 어려운 계층 구조로 이어질 수 있는 상속(Inheritance)의 구조를 명확히 하는 접근 방식이다.

## 2. Cinematic

### `CameraManager.cs`
* Dealing with Inheritances (Collapse hierarchy)
  * `CameraManager.cs`는 Cinematic Scene 작업 중 카메라 위치 Debugging 과정만을 위해 제작되었으므로 더 이상 아무런 기능도 사용되지 않기 때문에 삭제한다.

## 3.