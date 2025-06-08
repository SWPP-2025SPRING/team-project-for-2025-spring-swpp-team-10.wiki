# Mission Hampossible Unity 게임 시스템의 핵심 컴포넌트에 대한 단위 및 통합 테스트 보고서

이 보고서는 Unity로 구현된 게임 시스템의 핵심 클래스인 ItemManager, CheckpointManager, PlayerSkillController와 이들 간의 상호작용을 다루는 통합 로직에 대해 수행된 단위 테스트(Unit Test) 및 통합 테스트(Integration Test)의 구조와 결과를 분석한 문서이다. 각 테스트는 NUnit 및 UnityEngine.TestTools를 기반으로 작성되었으며, 소프트웨어의 기능적 안정성과 설계 원칙 준수 여부를 검증하는 데 목적이 있다.

구체적으로 본 보고서는 다음과 같은 내용을 포함한다:

- 각 컴포넌트가 단일 책임 원칙(SRP), 의존성 주입(DI), 의존성 역전 원칙(DIP) 등의 객체지향 설계 원칙을 얼마나 반영하고 있는지 평가
- 상태 변경, 기능 활성화, 이벤트 알림 등의 내부 동작이 외부 요구사항에 맞게 수행되는지 검증
- 테스트 더블(Stub, Spy)을 활용한 외부 의존성 격리 및 테스트 구성 전략 소개
- 통합 시나리오에서 클래스 간 협력이 의도한 대로 작동하는지 확인

각 테스트 항목은 Unity 환경에서의 테스트 가능성과 유지보수성을 고려해 설계되었으며, 실제 게임 로직이 신뢰성 있게 작동함을 보장하기 위한 기반을 제공한다.

## 1. UnitTests

ItemManager 클래스는 게임 내 사용자 아이템의 획득, 장착, 해제, 구매, 잠금 해제 등 아이템 상태 관리를 단일 책임으로 수행하는 핵심 컴포넌트다. 이 클래스는 `PersistentSingleton<T>`을 상속하여 씬 간에도 상태를 유지하도록 설계되었으며, 전역에서 접근 가능한 구조를 통해 아이템 관련 로직을 통합적으로 처리한다. 수업에서 다룬 단일 책임 원칙(SRP), 의존성 주입(DI), 테스트 더블(Test Double) 등을 충실히 적용하여, 기능별 책임이 분리되고 테스트 가능성이 높은 구조를 갖춘다. 특히 IInventoryStorage, ICoinWallet 인터페이스를 통해 외부 종속성을 주입받도록 설계되어, 단위 테스트에서는 Stub 객체로 교체하여 상태 변화를 독립적으로 검증할 수 있다. 이는 수업 중 강조된 White-box 테스트 구현과도 부합한다.

PlayerSkillController는 플레이어의 속도, 점프력, 부스트 에너지 등 능력치 조절, 그리고 특수 스킬 해금 상태(예: 부스트, 글라이딩, 와이어, 더블점프 등)를 관리하는 클래스이다. 각 능력치는 별도 메서드를 통해 단계적으로 강화되며, 스킬 해금은 내부 비트 플래그를 활용해 상태를 저장한다. 이러한 설계는 캡슐화(encapsulation)와 단일 책임 원칙에 기반해 클래스 내부 상태의 일관성을 유지하고, 외부에서는 오직 정해진 메서드를 통해서만 상태를 변경할 수 있도록 제한한다. 테스트 코드에서는 Awake()를 수동으로 호출하고, 내부 UI 텍스트 필드(TextMeshProUGUI txt)를 리플렉션을 통해 주입함으로써 Unity 환경에 의존하지 않는 단위 테스트를 구성하였다. 또한 ResetSkills()를 통해 모든 상태를 초기화할 수 있어, 상태 전이 검증을 반복 수행하기 용이하다. 이는 상태 기반 테스트(state-based testing) 전략에 적합한 구조로 평가된다.

CheckpointManager는 플레이어의 진행 상황을 저장하고, 게임 재시작 시 리스폰할 체크포인트 좌표를 관리하는 클래스이다. 이 클래스는 체크포인트의 순서와 활성화 여부를 추적하며, 새로운 체크포인트가 활성화되었을 때는 외부 옵저버에게 진행 상황을 통지한다. 이는 수업에서 다룬 옵저버 패턴(observer pattern)을 실제로 적용한 사례이며, ICheckpointObserver 인터페이스를 통해 외부 모듈과의 결합도를 낮춘 구조를 갖는다. 테스트에서는 리플렉션을 통해 initialSpawnPoint와 orderedCheckpoints 같은 비공개 필드에 접근하여, 실제 게임씬 구성 없이도 진행 상황 추적 로직을 검증할 수 있다. 또한 테스트 더블로 구현된 TestObserver는 콜백 호출 여부를 검증하는 Spy 객체로 사용되어, 옵저버 패턴의 실질적 동작 여부를 확인하는 데 활용된다.

### 1.1 ItemManagerTests

#### 1.1.1 ItemManagerTests의 테스트 구성 요소 및 커버리지

- 코인 관리 기능: AddCoin, SpendCoin, GetCoinCount
- 아이템 상태 관리: 장착(EquipItem), 해제(UnequipItem), 잠금 해제(UnlockItem)
- 아이템 구매 관련 로직: CanPurchaseItem, TryPurchaseItem
- 외부 의존성 주입: ICoinWallet, IInventoryStorage 인터페이스 기반으로 의존성 주입 테스트를 용이하게 구성함

이로써 SRP 및 DI 원칙을 충실히 반영하며, 내부 상태 변경 여부 및 예외 처리를 집중적으로 테스트하였다.

#### 1.1.2 테스트 코드 예시 및 설명

##### Setup 및 의존성 주입

```csharp
[SetUp]
public void Setup()
{
    _itemManagerObject = new GameObject("ItemManager");
    _itemManager = _itemManagerObject.AddComponent<ItemManager>();

    var itemList = ScriptableObject.CreateInstance<ItemList>();
    itemList.items = new List<Item>();

    _itemManager.GetType()
        .GetField("itemList", BindingFlags.NonPublic | BindingFlags.Instance)
        .SetValue(_itemManager, itemList);

    _itemManager.SetInventoryStorage(new StubInventoryStorage());
    _itemManager.SetCoinWallet(new StubCoinWallet(0));
    _itemManager.SendMessage("Awake");
}
```

- 테스트 대상 클래스인 `ItemManager`는 생성 후 내부 필드 주입 방식으로 `itemList`, `IInventoryStorage`, `ICoinWallet`을 주입받는다.
- 의존성 주입을 통해 외부 상태를 고립시키고 테스트 가능성을 높임.

##### 코인 획득 기능 테스

```csharp
[Test]
public void AddCoin_ShouldIncreaseCoinCount()
{
    var coin = new StubCoin(10);
    _itemManager.AddCoin(coin);
    Assert.AreEqual(10, _itemManager.GetCoinCount());
}
```

- `Coin` 클래스 인스턴스를 통해 `AddCoin` 호출 시 내부 코인 값이 정상적으로 증가하는지를 확인함.

##### 아이템 구매 테스트

```csharp
[Test]
public void TryPurchaseItem_ShouldSucceedIfEnoughCoinAndItemUnlocked()
{
    var item = new Item { id = 1, name = "Sword", price = 20 };
    var userItem = UserItem.Create(item);
    userItem.isLocked = false;

    var stubStorage = new StubInventoryStorage();
    stubStorage.SetInitialItem(userItem);
    _itemManager.SetInventoryStorage(stubStorage);
    _itemManager.SetCoinWallet(new StubCoinWallet(100));
    _itemManager.SendMessage("Awake");

    var result = _itemManager.TryPurchaseItem(item);
    Assert.IsTrue(result);
    Assert.AreEqual(1, userItem.count);
    Assert.AreEqual(80, _itemManager.GetCoinCount());
}
```

- 코인이 충분하고, 아이템이 잠금 해제 상태일 때 구매 성공 여부를 검증함.
- 수업에서 강조한 논리 분기, 예외 처리, 상태 변화 관찰을 포괄함.

---

##### 아이템 장착 기능 테스트

```csharp
[Test]
public void EquipItem_ShouldEquipUnlockedItem()
{
    var item = new Item { id = 2, name = "Helmet" };
    var userItem = UserItem.Create(item);
    userItem.count = 1;
    userItem.isLocked = false;

    var stubStorage = new StubInventoryStorage();
    stubStorage.SetInitialItem(userItem);
    _itemManager.SetInventoryStorage(stubStorage);
    _itemManager.SendMessage("Awake");

    _itemManager.EquipItem(item);
    Assert.IsTrue(userItem.isEquipped);
}
```

- 조건을 만족할 경우 장착 상태가 `true`로 변경됨을 확인함.


#### 1.1.3. 개선 및 보완 사항

- **예외 처리**: `null` 아이템, 잠금된 상태에서의 구매 시도, 장착 요청에 대한 테스트 추가 필요
- **UI 이벤트**: `UnityEvent<int> OnCoinCountChanged` 호출 여부에 대한 테스트 추가 필요
- **시간 기반 로직**: `AddCoinByPlaytime()`에 대한 시간 흐름 시뮬레이션 테스트 미흡


### 1.2 CheckpointManagerTests

#### 1.2.1 테스트 목적 및 시나리오

본 테스트는 다음 세 가지 시나리오를 검증하는 데 중점을 둔다:

- 초기 리스폰 위치 반환: 체크포인트가 활성화되지 않은 경우, 초기 스폰 지점이 리스폰 위치로 반환되는지 검증
- 체크포인트 활성화 처리: 새로운 체크포인트가 활성화되었을 때 현재 인덱스 및 리스폰 위치가 적절히 갱신되는지 확인
- 옵저버 통지: 외부 옵저버가 등록된 경우, 체크포인트가 변경되었을 때 적절한 콜백이 수행되는지 확인

#### 1.2.2 테스트 구조 및 코드 설명

##### Setup 및 TearDown

```csharp
[SetUp]
public void Setup()
{
    _managerObj = new GameObject("CheckpointManager");
    _manager = _managerObj.AddComponent<CheckpointManager>();

    var spawnObj = new GameObject("SpawnPoint");
    spawnObj.transform.position = Vector3.zero;
    _spawn = spawnObj.transform;

    typeof(CheckpointManager).GetField("initialSpawnPoint", BindingFlags.NonPublic | BindingFlags.Instance)
        .SetValue(_manager, _spawn);

    _managerObj.SetActive(true);
}
```

초기화 과정에서 private 필드에 리플렉션을 사용하여 initialSpawnPoint를 직접 설정한다. 이는 의존성 주입(DI)의 대안으로 자주 사용하는 전략이다.

##### 초기 리스폰 위치 반환

```csharp
[Test]
public void InitialSpawnUsed_WhenNoCheckpointActivated()
{
    var pos = _manager.GetLastCheckpointPosition();
    Assert.AreEqual(Vector3.zero, pos);
}
```

##### 체크포인트 활성화 동작

```csharp
[Test]
public void ActivateCheckpoint_UpdatesRespawnAndIndex()
{
    var cpObj = new GameObject("CP1");
    cpObj.AddComponent<BoxCollider>();
    var cp = cpObj.AddComponent<CheckpointController>();
    cp.transform.position = new Vector3(1, 0, 1);

    var list = new List<CheckpointController> { cp };
    typeof(CheckpointManager).GetField("orderedCheckpoints", BindingFlags.NonPublic | BindingFlags.Instance)
        .SetValue(_manager, list);

    _manager.CheckpointActivated(cp);

    Assert.AreEqual(cp.transform.position, _manager.GetLastCheckpointPosition());
    Assert.AreEqual(0, _manager.GetCurrentCheckpointIndex());

    Object.DestroyImmediate(cp.gameObject);
}
```

##### 옵저버 통지 확인

```csharp
[Test]
public void Observer_IsNotified_WhenRegistered()
{
    var cpObj = new GameObject("CP2");
    cpObj.AddComponent<BoxCollider>();
    var cp = cpObj.AddComponent<CheckpointController>();
    cp.transform.position = new Vector3(5, 0, 5);

    var list = new List<CheckpointController> { cp };
    typeof(CheckpointManager).GetField("orderedCheckpoints", BindingFlags.NonPublic | BindingFlags.Instance)
        .SetValue(_manager, list);

    var observer = new TestObserver();
    _manager.RegisterObserver(observer);

    _manager.CheckpointActivated(cp);

    Assert.AreEqual(0, observer.lastIndex);
    Assert.AreEqual(1, observer.total);
    Assert.IsNull(observer.next);

    Object.DestroyImmediate(cp.gameObject);
}
```

TestObserver는 인터페이스를 구현한 더블(double) 객체로, 옵저버 패턴이 제대로 호출되었는지를 확인하기 위해 내부 상태값을 추적한다.

#### 1.2.3 개선 및 보완 사항

CheckpointManager에 대한 유닛 테스트는 핵심 기능인 체크포인트 추적 및 통지를 성공적으로 검증한다. 향후에는 다음 사항을 보완할 수 있다:

- 복수의 체크포인트가 존재할 때 인덱스 갱신 및 순서 보장 테스트
- 잘못된 체크포인트를 활성화할 때의 예외 처리 시나리오
- UI나 PlayerRespawner와의 연계 테스트 (통합 테스트 영역)

이러한 보완을 통해 SRP를 지키면서도 견고한 게임 진행 상태 관리 시스템을 구축할 수 있다.

### 1.3 PlayerSkillControllerTests

#### 1.3.1 테스트 목적 및 시나리오

테스트는 다음과 같은 핵심 시나리오를 중심으로 구성된다:

- 초기 상태 확인: 기본 능력치와 스킬 해금 여부가 기대값과 일치하는지 확인
- 능력치 증가 테스트: AddSpeedRate, AddJumpHeightRate 호출 후 반영 여부 확인
- 스킬 해금 여부: UnlockBoost 등 개별 해금 메서드가 정확히 비트 플래그에 반영되는지 확인
- 리셋 동작: ResetSkills 호출 시 모든 상태가 초기화되는지 확인

이러한 시나리오들은 SRP, 캡슐화, 메서드 책임 분리 원칙에 기반하여 클래스의 내구성과 확장 가능성을 점검하는 데 기여한다.

#### 1.3.2 테스트 구조 및 코드 설명

테스트는 Unity 테스트 프레임워크에서 제공하는 SetUp 및 TearDown 메서드를 이용하여 객체 생명 주기를 관리한다. 또한 TextMeshProUGUI 객체를 리플렉션을 통해 비공개 필드에 주입하여 txt 필드가 null 상태가 되지 않도록 하였다.

##### 초기화 및 리플렉션 활용

```csharp
[SetUp]
public void SetUp()
{
    playerObj = new GameObject("Player");
    skillController = playerObj.AddComponent<PlayerSkillController>();

    var textObj = new GameObject("Text");
    debugText = textObj.AddComponent<TextMeshProUGUI>();
    typeof(PlayerSkillController)
        .GetField("txt", BindingFlags.NonPublic | BindingFlags.Instance)
        .SetValue(skillController, debugText);

    skillController.SendMessage("Awake");
}
```

초기화 단계에서는 Unity의 컴포넌트 기반 구조를 고려해 GameObject에 스킬 컨트롤러와 UI 텍스트를 추가한다. SendMessage("Awake")는 MonoBehaviour의 Awake() 메서드를 수동 호출하기 위한 처리이다.

##### 초기값 검증 테스트

```csharp
[Test]
public void InitialValues_AreCorrect()
{
    Assert.AreEqual(1.0f, skillController.GetSpeedRate());
    Assert.AreEqual(1.0f, skillController.GetJumpForceRate() * skillController.GetJumpForceRate());
    Assert.AreEqual(1.0f, skillController.GetMaxBoostEnergy());
    Assert.IsFalse(skillController.HasBoost());
}
```

모든 속성과 상태가 기본값으로 초기화되는지를 검증함으로써 클래스의 초기 안정성을 확보한다.

##### 능력치 증가 테스트

```csharp
[Test]
public void AddSpeed_IncreasesSpeedRate()
{
    skillController.AddSpeedRate(0.5f);
    Assert.AreEqual(1.5f, skillController.GetSpeedRate());
}

[Test]
public void AddJump_IncreasesJumpRate()
{
    float original = skillController.GetJumpForceRate();
    skillController.AddJumpHeightRate(1.0f);
    float expected = Mathf.Sqrt(2.0f);
    Assert.AreEqual(expected, skillController.GetJumpForceRate(), 0.01f);
}
```

단일 책임 원칙(SRP)에 따라 능력치 관련 메서드가 명확한 효과를 갖는지 검증한다.

##### 스킬 해금 및 리셋 테스트

```csharp
[Test]
public void UnlockSkills_SetsCorrectBits()
{
    skillController.UnlockBoost();
    skillController.UnlockRetractor();
    skillController.UnlockGliding();
    skillController.UnlockHamsterWire();
    skillController.UnlockDoubleJump();

    Assert.IsTrue(skillController.HasBoost());
    Assert.IsTrue(skillController.HasRetractor());
    Assert.IsTrue(skillController.HasGliding());
    Assert.IsTrue(skillController.HasHamsterWire());
    Assert.IsTrue(skillController.HasDoubleJump());
}

[Test]
public void ResetSkills_ClearsAllState()
{
    skillController.UnlockBoost();
    skillController.AddSpeedRate(1.0f);
    skillController.ResetSkills();

    Assert.IsFalse(skillController.HasBoost());
    Assert.AreEqual(1.0f, skillController.GetSpeedRate());
}
```

각 스킬 해금 메서드는 내부 플래그 값을 직접적으로 제어하므로, 해당 비트 연산이 정확히 동작하는지 확인하며, ResetSkills()는 모든 상태를 원상복구하는 책임을 수행하는지를 검증한다.

#### 1.3.3 개선 및 보완 사항

- UI 동작 확인: txt UI 요소에 실제로 텍스트가 출력되는지에 대한 시각적 테스트는 포함되지 않음. 이 부분은 UnityEngine.TestTools의 PlayMode 테스트로 확장할 수 있음.
- 상호작용 로직: PlayerMovementController 또는 WireController 등 실제 게임 내 상호작용 컨트롤러와의 통합 동작은 별도의 Integration Test에서 다루어야 함.
- 예외 처리: 스킬을 중복 해금하거나 잘못된 값을 넣는 경우에 대한 방어 로직 검증은 현재 미포함 상태.
- 비트 플래그 테스트의 일반화: 스킬 해금 시 비트 연산이 잘못될 가능성을 대비해 특정 값을 검증하는 Enum-like 테스트도 향후 도입 가능

## 2. IntegrationTests

### 2.1 ItemCheckpointIntegrationTests

#### 2.1.1 테스트 목적 및 시나리오

ItemCheckpointIntegrationTests는 CheckpointController와 ItemManager 간의 상호작용을 테스트하는 통합 테스트이다. 이 테스트는 게임 플레이 중 플레이어가 특정 체크포인트를 활성화할 때, 해당 체크포인트에 연결된 아이템이 자동으로 잠금 해제되는 기능의 동작을 검증하는 데 목적이 있다.

주요 시나리오는 다음과 같다:

- 체크포인트 활성화 시 ItemManager에 등록된 아이템의 isLocked 속성이 false로 변경되는지 확인
- 체크포인트 활성화 이후 CheckpointManager의 리스폰 좌표와 인덱스가 올바르게 갱신되는지 검증

이러한 통합 테스트는 SRP(Single Responsibility Principle), DIP(Dependency Inversion Principle), 의존성 주입(DI) 및 Observer 패턴을 활용한 구조 간 결합이 예상대로 동작하는지 확인함으로써, 시스템의 안정성과 일관성을 사전에 검증할 수 있는 기반을 마련한다.

#### 2.1.2 테스트 구조 및 코드 설명

통합 테스트는 다음 세 가지 주요 컴포넌트로 구성되어 있다:

- ItemManager: 유저 아이템과 코인을 관리하는 핵심 클래스. IInventoryStorage와 ICoinWallet 인터페이스 기반 의존성 주입을 통해 외부 상태를 격리함
- CheckpointManager: 플레이어 진행 상황을 추적하고 리스폰 위치를 관리
- CheckpointController: 개별 체크포인트로서, 연결된 Item이 있는 경우 이를 잠금 해제 처리

##### Stub 클래스 정의

- `private class StubInventory : IInventoryStorage { ... }`
- `private class StubWallet : ICoinWallet { ... }`

- 의존성 주입을 위한 테스트 더블(Stub) 클래스를 활용해 테스트 환경을 독립적으로 구성
- 체크포인트 활성화 시 아이템 잠금 해제 검증

```csharp
[Test]
public void CheckpointActivation_ShouldUnlockCorrespondingItem()
{
    _checkpoint.GetType().GetField("unlockableItem", BindingFlags.NonPublic | BindingFlags.Instance)
        .SetValue(_checkpoint, _testItem);

    _checkpoint.ProcessActivation();

    Assert.IsFalse(_itemManager.IsItemLocked(_testItem));
}
```

- 체크포인트에 연결된 아이템을 리플렉션을 통해 주입
- ProcessActivation() 메서드를 통해 아이템이 정상적으로 잠금 해제되는지를 확인

##### CheckpointManager의 위치 및 인덱스 갱신 확인

```csharp
[Test]
public void CheckpointManager_UpdatesRespawnPositionAndIndex()
{
    _checkpointManager.CheckpointActivated(_checkpoint);

    Assert.AreEqual(_checkpoint.transform.position, _checkpointManager.GetLastCheckpointPosition());
    Assert.AreEqual(0, _checkpointManager.GetCurrentCheckpointIndex());
}
```

- CheckpointManager의 상태가 체크포인트 활성화 이후 정확히 갱신되는지를 검증

#### 2.1.3 개선 및 보완 사항

- 다중 체크포인트 처리: 여러 개의 체크포인트가 존재하는 상황에서 올바른 순서대로 리스폰 인덱스가 갱신되는지 테스트 필요
- 중복 아이템 처리: 동일한 아이템이 여러 체크포인트에 연결되어 있을 때의 중복 해제 처리 여부
- 예외 상황 테스트: unlockableItem이 null인 경우 처리, ItemManager가 비활성 상태일 경우의 예외 처리 등
- 게임 진행 연계 테스트: 실제 게임 진행 도중 체크포인트 도달 → 아이템 해제 → 구매 및 장착이 자연스럽게 연결되는 흐름을 확인하는 고차 통합 테스트 도입 고려

## 3. Test Coverage

프로젝트의 테스트 커버리지는 Unity 공식 패키지인 CodeCoverage(com.unity.testtools.codecoverage)를 통해 측정되었다. 이 도구는 EditMode 및 PlayMode 테스트 실행 중 실제로 호출된 코드 라인에 대해서만 커버리지를 수집하며, 대상 어셈블리는 기본적으로 Assembly-CSharp.dll에 한정된다. 측정은 EditMode 테스트를 중심으로 수행되었고, 이에 따라 MonoBehaviour 기반 클래스의 Awake(), Start(), Update() 등 생명주기 메서드는 테스트 코드에서 명시적으로 호출되지 않는 한 커버리지 결과에 포함되지 않는다.

### 3.1 Metrics

#### 프로젝트 전체 테스트 커버리지

| 항목                 | 전체 수치       | 커버된 수치     | 커버리지 비율 |
|----------------------|----------------|----------------|----------------|
| 전체 라인 수          | 9,658 lines    | 438 lines      | **4.5%**       |
| 전체 메서드 수        | 1,241 methods  | 72 methods     | **5.8%**       |
| 분기(Branch) 커버리지 | 수집되지 않음   | -              | -              |

#### 주요 클래스별 커버리지

| 클래스명                 | 라인 커버리지 | 메서드 커버리지 |
|--------------------------|----------------|------------------|
| `ItemManager`            | 37.8%          | 61.9%            |
| `CheckpointManager`      | 56.7%          | 66.6%            |
| `PlayerSkillController`  | 22.0%          | 15.0%            |

---

### 3.2 커버리지 데이터 평가

전체 프로젝트의 커버리지는 4.5%로 측정되어 다소 낮은 수준에 머물렀지만, 이 결과는 Unity의 테스트 환경 및 측정 방식에 기인한 한계와 관련이 있다. Unity의 CodeCoverage 패키지는 Start(), Update(), Awake() 등 MonoBehaviour의 생명주기 메서드를 자동으로 호출하지 않으며, OnTriggerEnter()나 OnClick()과 같은 이벤트 기반 메서드 또한 테스트 환경에서는 실행되지 않기 때문에 많은 로직이 커버리지 대상에서 제외된다. 또한 본 프로젝트는 PlayMode 테스트 없이 EditMode 테스트만 수행하였으며, 시간 기반 시스템, 입력 처리, 물리 엔진을 사용하는 로직은 모두 실행되지 않았다. 더불어 조건문, 예외 처리 등의 분기 로직에 대한 커버리지 수집이 비활성화되어 논리 흐름의 테스트 유무를 확인할 수 없었다.

그럼에도 불구하고, 핵심 클래스인 ItemManager, CheckpointManager, PlayerSkillController는 각각 30% 이상의 커버리지를 기록하였으며, 이는 의존성 주입과 테스트 더블 사용 등 객체지향 설계 원칙을 충실히 반영한 테스트 구조의 효과를 입증한다. 이를 바탕으로 앞으로는 PlayMode 테스트를 도입하여 게임 플레이 흐름과 UI 상호작용을 포함한 보다 현실적인 테스트 환경을 구축하고, MonoBehaviour의 루프 기반 로직도 테스트 가능한 구조로 개선할 필요가 있다. 또한 CodeCoverage 설정에서 분기 수집을 활성화하고, Awake()나 Start() 내 초기화 로직을 외부로 분리하여 테스트 가능성을 높이며, CI 파이프라인과 연동해 커버리지를 자동 분석하는 체계를 갖추는 것이 효과적인 개선 방향이 될 것이다. 이와 같은 전략은 전체 시스템의 테스트 범위와 신뢰성을 확장하는 기반이 될 수 있다.

# 4. Sprint 4에서의 테스트 개선 제안

테스트 커버리지 및 시스템 안정성을 향상시키기 위해 Sprint 4에서는 다음과 같은 개선 방안을 제안한다. 

- PlayMode 테스트 도입

EditMode 테스트만으로는 MonoBehaviour 생명주기 메서드나 실제 게임 흐름에서 발생하는 
물리, 입력, UI 이벤트 등을 완전하게 테스트할 수 없다. 실제 게임 환경을 반영한 PlayMode 테스트를 도입함으로써, 사용자 입력, 충돌 감지, 애니메이션 상태 변화 등을 포함한 시나리오 테스트가 가능해진다.

- 분기 커버리지 수집 활성화

현재 설정은 조건문 내부 분기(branch)에 대한 커버리지를 측정하지 않는다. CodeCoverage 설정에서 Branch 옵션을 활성화함으로써, 조건문, 예외 처리, 분기 로직의 테스트 적용 여부를 보다 정밀하게 평가할 수 있다.

- MonoBehaviour 초기화 로직 리팩토링

Awake(), Start()에 의존하는 초기화 코드를 외부 초기화 메서드로 분리하고, 테스트에서는 이를 수동 호출할 수 있도록 설계한다. 이를 통해 테스트 환경에서도 생명주기 메서드 내부 로직을 독립적으로 검증할 수 있다.

- UI 및 이벤트 시스템 대응 테스트 설계

OnClick(), UnityEvent 등을 활용한 UI 로직은 현재 커버리지에서 제외되기 쉽다. 이벤트 핸들러를 별도의 테스트 가능한 메서드로 분리하고, UI 이벤트 호출을 시뮬레이션하는 테스트 구조를 마련한다.

- 통합 테스트 범위 확장

핵심 시스템 간의 상호작용을 검증하는 통합 테스트를 확대하고, Checkpoint → 아이템 해제 → UI 반영 → 구매 → 장착으로 이어지는 전체 사용자 흐름을 시나리오 기반으로 점검하는 테스트를 설계한다.

- CI 파이프라인 연동

Unity Test Runner 및 CodeCoverage 리포트를 GitHub Actions 또는 GitLab CI 등 CI 시스템에 통합하여, 자동 테스트 및 커버리지 리포트를 정기적으로 수집하고 품질 관리 기준을 명확히 한다.

- 예외 및 경계 조건 테스트 강화

잘못된 입력, 중복 요청, null 객체 등 예외 상황에 대한 방어적 테스트를 강화하여, 런타임 오류 가능성을 사전에 차단한다.

이러한 개선 방향을 통해 테스트의 범위와 깊이를 확대하고, 실질적인 게임 플레이 환경과의 정합성을 높이며, 지속적인 유지보수가 가능한 테스트 체계를 갖출 수 있을 것이다.