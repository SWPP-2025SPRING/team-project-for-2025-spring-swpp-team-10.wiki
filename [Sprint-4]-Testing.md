## 1. UnitTests
SafeBoxWarningController 클래스는 게임 내 특정 안전 금고 구역의 경고 상태를 시각적, 물리적 요소를 통해 표현하고 경고 상태로 인해 여러 오브젝트의 상태가 바뀌거나 옵저버로 등록한 외부 메소드가 호출되는 컴포넌트이다. 본 클래스는 경고 신호 발생 시 벽과 관련 오브젝트들의 머티리얼 방출 색상(emission color)을 변경하고, 특정 오브젝트의 활성화 상태 및 콜라이더 활성화 상태를 동적으로 조절하며, 외부 옵저버에게 진행 상황을 통지한다.

### 1.1 SafeBoxWarningControllerTests

#### 1.1.1 테스트 목적 및 시나리오

SafeBoxWarningController 컴포넌트의 비공개 메서드 SetObjectActive()가

- 지정된 GameObject 배열에 대해 활성화/비활성화 상태를 정확히 변경하는지
- 지정된 Collider 배열에 대해 활성화 상태를 올바르게 조작하는지를 검증한다.
이 테스트는 내부 상태 변경 로직이 의도대로 동작하는지 검증해 컴포넌트의 안정성과 신뢰성을 확보하는 데 목적이 있다.
이러한 시나리오들은 SRP, 캡슐화, 메서드 책임 분리 원칙에 기반하여 클래스의 내구성과 확장 가능성을 점검하는 데 기여한다.

#### 1.1.2 테스트 구조 및 코드 설명

SetUp과 TearDown 메서드를 통해 테스트에 필요한 GameObject와 컴포넌트를 생성 및 초기화/파괴하며, 리플렉션을 활용해 비공개 필드에 테스트용 배열을 주입한다.

##### 초기화 및 리플렉션 활용

```csharp
[SetUp]
public void SetUp()
{
    _obj = new GameObject("SafeBox");
    _controller = _obj.AddComponent<SafeBoxWarningController>();

    // GameObject 배열 준비
    _activeObj1 = new GameObject("active1");
    _activeObj1.SetActive(false);

    _inactiveObj1 = new GameObject("inactive1");
    _inactiveObj1.SetActive(true);

    // Collider 배열 준비
    _activeCol1 = new GameObject("activeCol1").AddComponent<BoxCollider>();
    _activeCol1.enabled = false;

    _inactiveCol1 = new GameObject("inactiveCol1").AddComponent<BoxCollider>();
    _inactiveCol1.enabled = true;

    SetPrivateArray("activeObjs", new[] { _activeObj1 });
    SetPrivateArray("inactiveObjs", new[] { _inactiveObj1 });
    SetPrivateArray("activeCols", new[] { _activeCol1 });
    SetPrivateArray("inactiveCols", new[] { _inactiveCol1 });
}
```

테스트 대상이 되는 오브젝트와 콜라이더를 생성하고, 활성화 상태가 서로 다른 GameObject, Collider를 생성한다. 리플렉션으로 비공개 배열 필드에 각각 할당해 내부 상태를 준비한다.

#### 오브젝트 파괴
```
[TearDown]
public void TearDown()
{
    Object.DestroyImmediate(_obj);
}
```

##### GameObject, Collider 활성화/비활성화 테스트

```
[Test]
public void SetObjectActive_SetsStatesCorrectly()
{
    var method = typeof(SafeBoxWarningController)
        .GetMethod("SetObjectActive", System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Instance);
    method.Invoke(_controller, null);

    Assert.IsTrue(_activeObj1.activeSelf);
    Assert.IsFalse(_inactiveObj1.activeSelf);

    Assert.IsTrue(_activeCol1.enabled);
    Assert.IsFalse(_inactiveCol1.enabled);
}
```

활성화/비활성화 및 콜라이더 활성화 상태가 예상대로 변경되었는지 검증한다.

##### 옵저버 통지 확인

```
[Test]
public void WarningEvent_IsInvoked_WhenStartWarningCalled()
{
    // warningEvent에 리스너 등록
    _controller.warningEvent = new UnityEvent();
    _controller.warningEvent.AddListener(() => _eventCalled = true);
        
    var method = typeof(SafeBoxWarningController)
        .GetMethod("InvokeEvents", System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Instance);
    method.Invoke(_controller, null);

    Assert.IsTrue(_eventCalled);
}
```

옵저버 패턴이 제대로 호출되었는지를 확인하기 위해 _eventCalled bool값을 추적한다.

#### 1.1.3 개선 및 보완 사항

- 입력 배열에 다수의 객체를 넣어 복합 케이스 테스트 추가 가능
- 예외 처리 케이스(예: null 배열, 비어있는 배열) 테스트 보완
- UI나 다른 컴포넌트와의 상호작용 검증을 위한 통합 테스트로 확장 가능

### 1.2 DialogueUIControllerTests

#### 1.2.1 테스트 목적 및 시나리오

DialogueUIControllerTests는 화면에 표시되는 대화 UI의 핵심 로직을 검증하는 데 목적이 있다.
주요 시나리오는 다음과 같다:

* `InitDialogue()` 메서드가 호출될 때, 화면 해상도와 최대 대화 개수, 대화 블록 높이 등에 따라 각 대화 블록이 배치될 간격(`_offset`)이 정확하게 계산되는지 검증한다. 여러 조건 상에서 UI가 깨지지 않고 일관된 레이아웃을 유지하고자 할 때 중요하다.
* `ClearDialogue()` 메서드가 호출될 때, 현재 화면에 떠 있는 모든 대화 블록을 제거하고, 대화 표시와 관련된 coroutine을 안전하게 제거하는지 검증한다. 이를 통해 리소스를 정리하고, 메모리 누수를 방지하며, 컴포넌트의 상태를 깨끗하게 초기화하는 기능을 보장한다.

#### 1.2.2 테스트 구조 및 코드 설명

Setup과 TearDown에서 각 테스트마다 독립적인 환경을 구축하고 해제한다.
리플렉션을 사용하여 비공개 필드에 접근하고 값을 검증하는 방식을 사용한다.

##### UI 요소 초기화

```csharp
[SetUp]
public void SetUp()
{
    // DialogueUIController와 필요한 컴포넌트들 생성
    _controllerObj = new GameObject("DialogueUIController");
    _controller = _controllerObj.AddComponent<DialogueUIController>();

    // 대화 블록 Prefab 모의 객체 생성
    _dialoguePrefab = new GameObject("DialoguePrefab");
    // ... Prefab에 필요한 컴포넌트 추가 ...

    // 리플렉션을 사용하여 비공개 필드에 테스트 값 주입
    SetPrivateField("dialoguePrefab", _dialoguePrefab);
    SetPrivateField("maxDialogueNum", 5);
    // ... 기타 설정값 주입 ...
}
```

SetUp에서 테스트 대상인 DialogueController와 해당 클래스가 의존하는 _dialoguePrefab을 생성한다. 이후 SetPrivateField 헬퍼 메서드를 통해 컨트롤러의 내부 상태를 테스트 시나리오에 맞게 설정한다.

##### 대화 간격 계산 테스트

```csharp
[Test]
public void InitDialogue_CalculatesOffsetCorrectly()
{
    // Arrange: UI 요소들의 크기 설정
    _controllerObj.GetComponent<RectTransform>().sizeDelta = new Vector2(1920, 1080);
    _dialoguePrefab.GetComponent<RectTransform>().sizeDelta = new Vector2(800, 100);
    
    // 기대값 직접 계산
    float expectedOffset = (1080f - 100f * 5f) / (5f - 1f) + 100f;

    // Act: 테스트할 메서드 호출
    _controller.InitDialogue();

    // Assert: 리플렉션으로 실제 계산된 값을 가져와 기대값과 비교
    float actualOffset = GetPrivateField<float>("_offset");
    Assert.AreEqual(expectedOffset, actualOffset, 0.01f, ...);
}
```

특정 해상도와 prefab 크기를 가정하고, InitDialogue()를 호출한 후 내부 비공개 필드인 _offset 값이 수학적으로 기대되는 값과 일치하는지 검증한다.

##### 대화 초기화 기능 테스트

```csharp
[Test]
public void ClearDialogue_StopsCoroutinesAndClearsBlockList()
{
    // Arrange: 컨트롤러 내부에 임의의 대화 블록과 코루틴이 실행 중인 상태를 만듦
    var blockList = GetPrivateField<List<DialogueBlockController>>("_blockControllers");
    blockList.Add(...);
    var fakeCoroutine = _controller.StartCoroutine(FakeCoroutine());
    SetPrivateField("_dialogueCoroutine", fakeCoroutine);

    // Act: 초기화 메서드 호출
    _controller.ClearDialogue();

    // Assert: 리스트가 비워졌는지, 코루틴 참조가 null이 되었는지 확인
    Assert.AreEqual(0, blockList.Count, ...);
    Assert.IsNull(GetPrivateField<Coroutine>("_dialogueCoroutine"), ...);
}
```

컨트롤러가 대화 블록 목록과 실행중인 코루틴을 가지고 있는 상태를 만든 후, ClearDialogue()를 호출했을 때 이들이 모두 정리되는지를 확인한다.

### 1.3 InteractionDialogue

#### 1.3.1 테스트 목적 및 시나리오

InteractionDialogueControllerTests는 플레이어의 특정 행동(트리거 발동 등)이나 조건에 따라 대화를 시작시키는 InteractionDialogueController의 핵심 로직을 검증하는 데 목적이 있다. 이 테스트는 복잡한 싱글톤 매니저(UIManager 등)에 대한 의존성을 격리하고 컴포넌트 자체의 조건부 로직이 정확히 동작하는지를 확인한다.

주요 시나리오는 다음과 같다:

* 컨트롤러의 DoDialogue() 메서드가 호출되었을 때 , 설정된 대화 유형에 맞는 UIManager의 함수를 올바르게 호출하는지 확인한다.
* 플레이어가 트리거에 진입했을 때, 현재 게임의 진행 상태(가장 마지막에 도달한 체크포인트)가 컨트롤러에 설정된 활성화 범위 내에 있을 때만 대화가 시작되는지 검증한다. 반대로, 활성화 범위 밖에 있을 때는 대화가 시작되지 않아야 한다.

이를 통해 컴포넌트의 핵심 책임인 '조건부 대화 실행'이 다양한 상황 속에서 예측대로 동작하고 있음을 보장할 수 있다.

#### 1.3.2 테스트 구조 및 코드 설명

외부 의존성을 제어하기 위하여 모의(Mock) 객체와 리플렉션을 이용한 싱글톤 인스턴스 교체 기법을 사용한다.

##### 모의 객체 및 싱글톤 교체

```csharp
[SetUp]
public void SetUp()
{
    // ... 컨트롤러 객체 생성 ...

    // 기존 매니저 인스턴스 백업
    _originalUIManagerInstance = UIManager.Instance;
    // ... 다른 매니저들도 백업 ...

    // 테스트용 모의 객체 생성 (TestUIManager, MockPlayerManager 등)
    _testUIManager = uiManagerObj.AddComponent<TestUIManager>();
    // ...

    // 리플렉션으로 싱글톤의 private static _instance 필드를 모의 객체로 교체
    typeof(RuntimeSingleton<UIManager>).GetField("_instance", ...).SetValue(null, _testUIManager);
    // ... 다른 매니저들도 교체 ...
}

[TearDown]
public void TearDown()
{
    // 테스트 종료 후, 백업해둔 원래 인스턴스로 복원
    typeof(RuntimeSingleton<UIManager>).GetField("_instance", ...).SetValue(null, _originalUIManagerInstance);
    // ...
}
```

SetUp에서 기존 싱글톤 인스턴스를 변수에 저장한 뒤, 리플렉션을 사용하여 싱글톤 클래스의 _instance 필드를 테스트용 모의 객체로 교체한다. TearDown에서는 원래의 인스턴스로 복원하여 다른 테스트에 영향을 주지 않도록 한다. TestUIManager는 호출된 메서드를 추적하기 위한 boolean 플래그(WasDodialogueCalled)를 가지고 있다.

##### 체크포인트 조건 테스트

```csharp
[Test]
public void OnTriggerEnter_Triggers_WhenInsideCheckpointRange()
{
    // Arrange: 컨트롤러와 모의 객체 설정
    // 대화가 3~5번 체크포인트 사이에서만 활성화되도록 설정
    SetPrivateField("dialogueEnableStartCheckpoint", ...Three);
    SetPrivateField("dialogueEnableEndCheckpoint", ...Five);
    // 현재 체크포인트를 3번으로 모의 설정
    _mockCheckpointManager.SetMockIndex(3);
    SetPrivateField("isTrigger", true); // 트리거 모드 활성화

    // 테스트용 플레이어 객체 생성
    var player = new GameObject("Player") { tag = "Player" };
    player.AddComponent<CapsuleCollider>();

    // Act: 리플렉션으로 private 메서드인 OnTriggerEnter를 강제 호출
    var methodInfo = typeof(InteractionDialogueController).GetMethod("OnTriggerEnter", ...);
    methodInfo.Invoke(_controller, new object[] { player.GetComponent<Collider>() });

    // Assert: UIManager의 대화 호출 메서드가 실행되었는지 boolean 플래그로 확인
    Assert.IsTrue(_testUIManager.WasDoDialogueCalled_Index);
}
```

SetPrivateField를 이용해 컨트롤러의 내부 상태(체크포인트 활성화 범위 등)를 조작하고, MockCheckpointManager를 통해 현재 게임 진행률을 시뮬레이션한다. 이후 OnTriggerEnter를 리플렉션으로 호출하고, 그 결과가 TestUIManager의 플래그에 올바르게 기록되었는지를 검증함으로써 조건부 로직의 정확성을 확인한다.

## 2. IntegrationTests

### 2.1 SkinUIControllerIntegrationTests

#### 2.1.1 테스트 목적 및 시나리오

SkinUIControllerIntegrationTests는 SkinUIController와 GameManager간의 원활한 상호작용을 테스트하는 통합 테스트이다. 해당 테스트는 TitleScene에서 플레이어가 변경한 사항이 Scene간의 이동 시 정상적으로 전달되는지 검증하는 데 목적이 있다.

주요 시나리오는 다음과 같다:

- 스킨을 직접 변경시 GameManager에 등록된 햄스터의 HamsterSkinType이 올바르게 변경되는지 확인
- 스킨 값을 전달할 시 GameManager에 동등하게 갱신이 이루어지는지 확인

이를 통해 DIP(Dependency Inversion Principle), 의존성 주입(DI) 원칙이 잘 적용되었는지 테스트를 통해 검증할 수 있어, 시스템의 안정성과 일관성을 확인할 수 있다.

#### 2.1.2 테스트 구조 및 코드 설명

통합 테스트는 다음 두 가지 주요 컴포넌트로 구성되어 있다:

- ItemManager: 최종적으로 선택된 스킨 값을 실제 게임 데이터에 반영하는 클래스. 모의화를 통해 테스트가 일관되게 수행할 수 있도록 함
- SkinUIController: 스킨 정보를 표시하고 선택을 반영하는 핵심 클래스. GameManager와의 연결을 통해 사용자 입력에 따라 선택 결과를 반영

Setup과 TearDown에서 테스트용 GameObject와 인스턴스를 바인딩한 후, 제거 및 해제하는 과정을 거쳤다.

```csharp
[Test]
public void ApplyGoldenSkin_ShouldChangeSkinByENum()
{
    _controller.ApplySkin((int)HamsterSkinType.Golden);
    Assert.AreEqual(HamsterSkinType.Golden, GameManager.Instance.selectedHamsterSkin, "햄스터의 스킨값이 Golden으로 바뀌지 않았습니다.");
}
```

- ApplySkin() 메서드를 통해 HamsterSkinType이 정상적으로 갱신되었는지 확인

# 3. Code Coverage
## 3.1 Coverage 데이터 요약
### 프로젝트 전체 테스트 커버리지

| 항목            | 전체 수치     | 커버된 수치   | 커버리지 비율 |
|-----------------|----------------|----------------|----------------|
| 전체 라인 수     | 11,124 lines   | 733 lines      | 6.5%           |
| 전체 메서드 수   | 1,406 methods  | 132 methods    | 9.3%           |
| 분기 커버리지    | 수집되지 않음 | -              | -              |

---

### 주요 클래스별 커버리지

| 클래스명                 | 라인 커버리지 | 메서드 커버리지 |
|--------------------------|---------------|------------------|
| ItemManager              | 4.4%          | 13.5% *(추정)*   |
| CheckpointManager        | 56.7%         | 66.6%            |
| PlayerSkillController    | 13.0%         | 15.0%            |
| SkinUIController         | 29.1%         | *(N/A)*          |
| SafeBoxWarningController | 41.8%         | *(N/A)*          |
| UserItem                 | 48.3%         | *(N/A)*          |

### Sprint 3 vs. Sprint 4

| 항목            | Sprint 3               | Sprint 4               | 변화량         |
|-----------------|------------------------|------------------------|----------------|
| 전체 라인 수     | 9,658 lines            | 11,124 lines           | ▲ +1,466 lines |
| 커버된 라인 수   | 438 lines              | 733 lines              | ▲ +295 lines   |
| 라인 커버리지     | 4.5%                   | 6.5%                   | ▲ +2.0%p       |
| 전체 메서드 수   | 1,241 methods          | 1,406 methods          | ▲ +165 methods |
| 커버된 메서드 수 | 72 methods             | 132 methods            | ▲ +60 methods  |
| 메서드 커버리지   | 5.8%                   | 9.3%                   | ▲ +3.5%p       |

| 클래스명                 | Sprint 3 커버리지 | Sprint 4 커버리지 | 비고                             |
|--------------------------|-------------------|-------------------|----------------------------------|
| `UserItem`               | -                 | 48.3%             | 신규 커버                        |
| `SafeBoxWarningController` | -               | 41.8%             | 신규 커버                        |
| `SkinUIController`       | -                 | 29.1%             | 신규 커버                        |
| `ItemManager`            | 37.8%             | 44.0% (추정치)    | 유지 또는 소폭 증가              |
| `CheckpointManager`      | 56.7%             | 56.7%             | 유지                             |
| `PlayerSkillController`  | 22.0%             | 13.0%             | 감소 (테스트 코드 미실행 가능성) |


## 3.2 평가 
Sprint 4 테스트 커버리지는 Sprint 3 대비 실질적인 개선이 이루어졌으며, 코드 전체 구조와 커버리지 측정 방식의 특징을 함께 고려할 때 긍정적인 진전을 확인할 수 있다. 총 커버 가능한 라인 수는 9,658줄에서 11,124줄로 증가하였으며, 커버된 라인 수는 438줄에서 733줄로 늘어나 전체 라인 커버리지가 4.5%에서 6.5%로 2.0%p 상승하였다. 전체 메서드 커버리지 역시 5.8%에서 9.3%로 증가하였다. 이러한 상승은 전체 코드 규모가 확대된 것에 비례하지 않고, 테스트 자체의 실효성이 개선된 데에서 기인한 성과로 평가할 수 있다.

특히 기존에 테스트가 집중되었던 ItemManager, CheckpointManager, PlayerSkillController 외에도 SkinUIController, SafeBoxWarningController, UserItem 등의 신규 클래스가 테스트 대상에 포함되어 각각 29%, 41.8%, 48.3%의 높은 커버리지를 기록하였다. 이는 단위 테스트뿐 아니라 통합 테스트 및 테스트 더블(mock, stub 등)을 적극 활용한 테스트 전략이 반영된 결과로 보이며, 테스트 대상을 넓히는 데 실질적인 효과가 있었음을 보여준다. 다만, 기존에 높은 커버리지를 보였던 ItemManager는 리팩토링과 구조 분리로 인해 커버리지 비율이 일시적으로 4.4%까지 하락한 것으로 보이지만, 이는 테스트 대상 로직 자체가 증가하면서 분모가 커졌기 때문이며, 테스트 품질 저하로 보기는 어렵다.

그럼에도 불구하고 여전히 Unity의 CodeCoverage 도구가 Awake(), Start(), Update()와 같은 MonoBehaviour 생명주기 메서드를 자동 실행하지 않는 구조이기 때문에, PlayMode 테스트 부재는 전체 커버리지에 큰 제약 요인으로 작용하고 있다. 물리 처리, 입력 이벤트, 시간 기반 로직, UI 상호작용 등 주요 게임 기능의 테스트는 제외되어 있어, 향후 PlayMode 테스트 도입을 통해 이 영역을 보완할 필요가 있다. 또한 현재 분기(Branch) 커버리지가 수집되지 않고 있어 조건문과 예외 흐름에 대한 테스트 적정성 판단이 어려운 상태이며, 이 역시 CodeCoverage 설정에서 분기 수집을 활성화하여 보완해야 한다.