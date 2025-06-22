# **디자인 패턴 적용 보고서**

## 1. 개요

이 보고서에서는 Sprint 4에서 Mission Hampossible 프로젝트에 적용된 디자인 패턴을 분석하고, 해당 패턴이 각 기능에 어떻게 활용되었는지를 설명한다. 

## 2. Singleton Pattern

Singleton 패턴은 특정 클래스의 인스턴스가 단 하나만 존재하도록 보장하고, 전역적으로 접근할 수 있도록 하는 디자인 패턴이다. 프로젝트 전반에서 일관된 상태를 유지하고, 데이터 관리의 효율성을 높이기 위해 사용된다. 공통 싱글톤 기반 클래스를 만들어 여러 매니저 클래스가 이를 상속받도록 구성했으며, 씬 전환 시 객체 유지 여부에 따라 파괴형/비파괴형 두 가지 Singleton 방식이 존재한다.

### 도입 목적

- 상태의 일관성 보장
- 어디서든 접근 가능한 중앙 데이터 허브 제공
- 중복 인스턴스 생성 방지 및 메모리 안정성 확보

### 적용 클래스


### `CinematicSceneManager.cs`

오프닝 및 엔딩 영상을 통합 관리하는 매니저 클래스. RuntimeSingleton을 상속받아 싱글톤으로 구현되어 있으며, 게임 전체에서 유일하게 존재한다.

```csharp
// RuntimeSingleton.cs
public abstract class RuntimeSingleton<T> : MonoBehaviour where T : MonoBehaviour
{
    private static T _instance;

    public static T Instance
    {
        get
        {
            if (_instance == null)
            {
                // 현재 씬에 존재하는 T 타입의 오브젝트(컴포넌트)를 찾아 반환
                _instance = FindObjectOfType<T>();

                if (_instance == null)
                {
                    var obj = new GameObject(typeof(T).Name);
                    _instance = obj.AddComponent<T>();
                }
            }
            return _instance;
        }
    }

// CinematicSceneManager.cs
public class CinematicSceneManager : RuntimeSingleton<CinematicSceneManager>

```

## 3. Strategy pattern

### 적용 클래스

### `CinematicSequence.cs`
Strategy 패턴을 활용하여 시네마틱 신의 영상 시퀀스를 `CinematicSequence.cs` 추상 클래스를 통해 구형했다. 이를 통해 시네마틱 신에서 오프닝 영상, 굿 엔딩 영상, 배드 엔딩 영상을 재생해야 할 때 서로 독립적인 전략으로 정의하고, 필요에 따라 쉽게 전환할 수 있도록 설계했다.

```csharp
// CinematicSequence.cs
public abstract class CinematicSequence : MonoBehaviour
{
    protected CinematicCommonObject Common;
    protected CinematicTownObject Town;
    protected CinematicTrackObject Track;
    protected CinematicCageObject Cage;
    public Sequence CamSequence;
    
    public abstract IEnumerator Run();
    public abstract void Skip();
    protected abstract void Init();

    ...
}

// OpeningManager.cs
public class OpeningManager : CinematicSequence

// GoodEndingManager.cs
public class GoodEndingManager : CinematicSequence

// BadEndingManager.cs
public class BadEndingManager : CinematicSequence
```


----------

### 3. Observer pattern

Observer 패턴은 특정 객체의 상태가 변경될 때 관련된 모든 관찰자들에게 자동으로 알림을 보내는 디자인 패턴이다. 이 패턴을 통해 객체 간의 느슨한 결합이 가능해지고, 유연한 이벤트 기반 구
조를 구현할 수 있다.

#### 적용 클래스 및 설명

##### `example`

### **4. SRP 및 모듈화**

SRP(단일 책임 원칙)는 하나의 클래스는 하나의 책임만 가져야 한다는 원칙이다. 즉, 클래스는 변경될 이유가 하나뿐이어야 하며, 특정 기능에만 집중해야 한다. 이 원칙을 지키면 각 클래스가 독립적이고 명확한 역할을 가지므로 유지보수성과 재사용성이 높아진다.


## 5. DIP (Dependency Inversion Principle)

DIP(의존 역전 원칙)은 고수준 모듈이 저수준 모듈에 의존하지 않고, 추상화(인터페이스)에 의존해야 한다는 원칙이다. 이를 통해 구현의 변경이 상위 모듈에 영향을 미치지 않도록 하며, 시스템의 유연성과 테스트 용이성을 극대화한다. ItemManager는 내부적으로 직접 DefaultCoinWallet이나 StubInventoryStorage와 같은 구현체에 의존하지 않고, 이들을 ICoinWallet, IInventoryStorage 라는 추상화된 인터페이스를 통해 접근함으로써 DIP를 실현하고 있다.

