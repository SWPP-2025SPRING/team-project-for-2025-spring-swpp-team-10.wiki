* Last update: 2025-05-18 11:15PM 

# AS-IS(of 2025-05-18 11:15) 
```sh
.
├── Animations
├── Audios
├── Editor
│   ├── ObjectPropertiesEditor.cs
│   ├── PingPongMovingPlatformControllerEditor.cs
│   └── PlayerWireControllerEditor.cs
├── Materials
├── Models
│   └── Lightning
├── NewSceneTemplatePipeline.cs
├── PhysicMaterials
├── Plugins
│   └── Demigiant
│       └── DOTween
│           ├── Editor
│           │   └── Imgs
│           └── Modules
│               ├── DOTweenModuleAudio.cs
│               ├── DOTweenModuleEPOOutline.cs
│               ├── DOTweenModulePhysics.cs
│               ├── DOTweenModulePhysics2D.cs
│               ├── DOTweenModuleSprite.cs
│               ├── DOTweenModuleUI.cs
│               ├── DOTweenModuleUnityVersion.cs
│               └── DOTweenModuleUtils.cs
├── Prefabs
│   └── Laser
├── Resources
│   ├── Materials
│   ├── Mock
│   │   └── Items
│   └── Shaders
├── Scenes
│   └── Test
│       ├── PlayerAction
│       ├── Track
│       │   └── Room1_DH
│       └── UI
├── Scripts
│   ├── Cinematic
│   │   └── CinematicSceneManager.cs
│   ├── Data
│   │   └── PlayerData.cs
│   ├── GameManager.cs
│   ├── Main
│   │   ├── Camera
│   │   │   ├── CMFreeLookSetting.cs
│   │   │   ├── CameraController.cs
│   │   │   ├── CameraTargetController.cs
│   │   │   ├── CinemachineCameraManager.cs
│   │   │   └── CinemachineColliderMultipleTags.cs
│   │   ├── FollowController.cs
│   │   ├── Item
│   │   │   ├── Item.cs
│   │   │   ├── ItemInventory.cs
│   │   │   └── ItemManager.cs
│   │   ├── MainSceneManager.cs
│   │   ├── Player Action
│   │   │   ├── GroundCheck.cs
│   │   │   ├── ModeConverterController.cs
│   │   │   ├── Movement
│   │   │   │   ├── BallMovementController.cs
│   │   │   │   ├── HamsterMovementController.cs
│   │   │   │   ├── IMovement.cs
│   │   │   │   └── PlayerMovementController.cs
│   │   │   ├── PlayerManager.cs
│   │   │   ├── PlayerMaterialController.cs
│   │   │   ├── PlayerSkillController.cs
│   │   │   └── Wire
│   │   │       ├── BallWireController.cs
│   │   │       ├── HamsterWireController.cs
│   │   │       ├── IWire.cs
│   │   │       └── PlayerWireController.cs
│   │   ├── Track
│   │   │   ├── BlinkPlatformController.cs
│   │   │   ├── CheckpointController.cs
│   │   │   ├── CheckpointManager.cs
│   │   │   ├── CoinController.cs
│   │   │   ├── DrawOutline.cs
│   │   │   ├── DrawerConfiner.cs
│   │   │   ├── FallingPlatformController.cs
│   │   │   ├── FanController.cs
│   │   │   ├── GymBallController.cs
│   │   │   ├── Laser
│   │   │   │   ├── LaserActivationManager.cs
│   │   │   │   ├── LaserController.cs
│   │   │   │   ├── LaserMovementManager.cs
│   │   │   │   └── LaserPlatformDisappearManager.cs
│   │   │   ├── MovingPlatformController.cs
│   │   │   ├── ObjectProperties.cs
│   │   │   ├── PingPongMovingPlatformController.cs
│   │   │   ├── RotateOnTrigger.cs
│   │   │   ├── SimpleGemsAnim.cs
│   │   │   ├── SlideWallController.cs
│   │   │   ├── StickyWallController.cs
│   │   │   ├── Switch
│   │   │   │   ├── KeyboardSwitchToggler.cs
│   │   │   │   ├── SwitchController.cs
│   │   │   │   ├── SwitchStateTogglerBase.cs
│   │   │   │   ├── SwitchSubscriberBase.cs
│   │   │   │   ├── SwitchSubscriberExample.cs
│   │   │   │   ├── SwitchSubscriberObjectActivator.cs
│   │   │   │   └── TriggerAreaSwitchToggler.cs
│   │   │   ├── ToasterController.cs
│   │   │   ├── TrackManager.cs
│   │   │   ├── TrampolineController.cs
│   │   │   ├── TreadmillController.cs
│   │   │   └── TreadmillTextureScroller.cs
│   │   └── UI
│   │       ├── AddFoodSkill.cs
│   │       ├── BeginnerShopExampleScript.cs
│   │       ├── BoostUIController.cs
│   │       ├── Inventory
│   │       │   ├── UI_InventoryItem.cs
│   │       │   ├── UI_InventoryItemDetailView.cs
│   │       │   └── UI_InventoryItemPopup.cs
│   │       ├── PausedMenuController.cs
│   │       ├── SkillSelectManager.cs
│   │       └── UIManager.cs
│   ├── Title
│   │   └── TitleSceneManager.cs
│   └── Utils
│       └── Logger.cs
├── Settings
├── ShaderGraphs
├── Sprites
└── TextMesh Pro
    ├── Documentation
    ├── Fonts
    ├── Resources
    │   ├── Fonts & Materials
    │   ├── Sprite Assets
    │   └── Style Sheets
    ├── Shaders
    └── Sprites
```

## 1. Strategy 패턴

- 위치: Design Patterns (1).pdf – p.32~36
- 설명: 알고리즘(예: 이동 방식)을 캡슐화하여 런타임 중 교체 가능하게 만드는 패턴. 공통 인터페이스를 기반으로 다양한 전략을 선택적으로 적용 가능.

### 적용 제안
- 파일:
  - `PlayerMovementController.cs`
  - `BallMovementController.cs`
  - `HamsterMovementController.cs`
- 설계 방향:
  - `IMovementStrategy` 인터페이스 정의
  - `BallMovement`, `HamsterMovement`를 전략 클래스로 분리
  - `PlayerMovementController`가 전략을 외부에서 주입받아 실행

---

## 2. Observer 패턴

- 위치: Design Patterns (1).pdf – p.37~41
- 설명: 상태 변화가 발생했을 때 등록된 여러 객체에게 자동으로 알림을 전파하는 패턴.

### 적용 제안
- 파일:
  - `CheckpointManager.cs`
  - `PlayerManager.cs`
  - `UIManager.cs`
- 설계 방향:
  - `PlayerManager`가 모드 변경 시 `IPlayerObserver`를 통해 UI에 알림
  - `CheckpointManager`의 `OnNextCheckpointUpdated`를 delegate → observer 목록 구조로 리팩토링

---

## 3. Composite 패턴

- 위치: Design Patterns (2).pdf – p.5~10
- 설명: 트리 구조의 계층적 오브젝트를 동일한 방식으로 처리할 수 있게 만드는 패턴.

### 적용 제안
- 파일:
  - `UIManager.cs`
  - `TrackManager.cs`
  - `UI_InventoryItem.cs`
- 설계 방향:
  - `IUIComponent` 또는 `ITrackElement` 인터페이스 정의
  - 버튼, 패널, 플랫폼 등을 동일한 API (`Render()`, `Trigger()`)로 통합 관리

---

## 4. Factory 패턴

- 위치: Design Patterns (2).pdf – p.11~15
- 설명: 객체 생성을 팩토리 클래스로 위임하여, 클라이언트는 생성 로직을 몰라도 객체를 사용할 수 있음.

### 적용 제안
- 파일:
  - `ItemManager.cs`
  - `UIManager.cs`
- 설계 방향:
  - `ItemFactory.Create(ItemType type)` → 다양한 아이템 생성
  - `PopupFactory.Create(PopupType)` → 프리팹 로딩 및 인스턴스화 담당

---

## 5. Singleton 패턴

- 위치: Design Patterns (1).pdf – p.22~24
- 설명: 전역 접근 가능한 단일 인스턴스를 제공하는 패턴.

### 적용 제안
- 파일:
  - `CheckpointManager.cs`
  - `UIManager.cs`
  - `PlayerManager.cs`
- 설계 방향:
  - 기존 `Instance` 구현을 `GenericSingleton<T>` 기반 유틸로 교체
  - `Awake()` 내 중복 방지 로직 강화

---

## 6. Facade 패턴

- 위치: Design Patterns (2).pdf – p.16~18
- 설명: 복잡한 서브 시스템을 간단한 인터페이스로 통합 제공하는 패턴.

### 적용 제안
- 파일:
  - `UIManager.cs`
  - `CinematicSceneManager.cs`
  - `MainSceneManager.cs`
- 설계 방향:
  - 내부적으로 Boost, Inventory, Popup UI 등을 통합 관리
  - 외부에서는 `ShowBoostPanel()`, `OpenInventory()` 같은 고수준 메서드만 사용

---

## 7. Decorator 패턴

- 위치: Design Patterns (2).pdf – p.19~22
- 설명: 객체에 기능을 동적으로 덧붙일 수 있게 하며, 상속 없이 기능 확장이 가능.

### 적용 제안
- 파일:
  - `UI_InventoryItem.cs`
  - `UI_InventoryItemDetailView.cs`
- 설계 방향:
  - 데코레이터 컴포넌트를 통해 UI에 글로우, 강조 등 효과 적용
  - `IUIVisualEffect` 인터페이스 정의 → 일관된 효과 처리