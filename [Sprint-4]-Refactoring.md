# **리팩토링 적용 보고서**

## 1. 개요

이 보고서는 Sprint 4에서 Mission Hampossible 프로젝트에서 리팩토링된 코드를 분석하고, 해당 리팩토링이 프로젝트의 유지보수성과 확장성을 어떻게 개선했는지 설명한다. 강의 시간에 학습한 Refactoring Approches를 기반으로 분석하며, 코드 구조의 유지보수성, 확장성, 테스트 용이성 측면에서의 효과도 포함한다. 보고서에 상술된 것 이외의 개선 사항들을 포함해 Refactoring Approches별로 적용된 script의 요약은 보고서의 마지막 [참고]부분에서 확인할 수 있다.

## 2. Cinematic

### 2.1 `CinematicSceneManger.cs`

* Organizing Data
  * Introduce parameter object: 기존에는 `OpeningManager.cs`, `BadEndingManager.cs`, `GoodEndingManager.cs` 초기화 시 요구되는 값들을 개별적인 parameter로 넘겨주었다. 이 parameter들을 `CinematicTownObject.cs`, `CinematicTrackObject.cs`, `CinematicCageObject.cs`, `CinematicCommonObject.cs`로 통합하여 parameter로 넘겨주는 방식으로 수정함으로써 코드 가독성 및 유지보수성을 향상시켰다.

* Simplifyig Conditional Logic
  * Consolidate conditional expression: 기존의 오프닝, 굿엔딩, 배드엔딩 각각에 대한 영상 스킵 로직에서 동일한 작업을 진행하지만 따로 분리되어 있던 분기들을 하나로 통합함으로써 코드 가독성 및 유지보수성을 향상시켰다.

```csharp
// CinematicSceneManager.cs
public class CinematicSceneManager : RuntimeSingleton<CinematicSceneManager>
{
    private void Init()
    {
        ...
        // OrganizingData > Introduce parameter object
        _cinematicSequence.Init(commonObject, trackObject, townObject, cageObject);
        ...
    }

    ...

    private void SkipCinematicScene()
    {
        if (_skip) return;

        // Simplifyig Conditional Logic > Consolidate conditional expression
        _skip = true;
        _cinematicSequence.Skip();
    }
}
```

```csharp
// CinematicTownObject.cs
public class CinematicTownObject
{
    public Transform Transform;
    public CinematicHamsterController Hamster;
    public GameObject Police, Lights;
}
```

```csharp
// CinematicTrackObject.cs
public class CinematicTrackObject
{
    public Transform Transform;
    public CinematicHamsterController Hamster;
}
```

```csharp
// CinematicCageObject.cs
public class CinematicCageObject
{
    public Transform Transform;
}
```

```csharp
// CinematicCommonObject.cs
public class CinematicCommonObject
{
    public GameObject FadePanel;
    public Image FadePanelImg;
    public GameObject CamPrefab;
    public GameObject OpeningCanvas, Logo;
    public RectTransform[] Paddings;
    public GameObject[] Covers;
    public GameObject EndingCanvas, Scoreboard;
    public GameObject Receipt;
    public Image ReceiptImg;
}
```

### 2.2 `OpeningManager.cs`

* Basic Methods
  * Split phase: 기존에는 OpeningCoroutine() 하나로 모든 오프닝 영상의 단계를 진행했다. 이 부분을 각각 FadeIn, House, Logo, CutScene, FadeOut 다섯 phase로 나누어 하위 method로 분리함으로써 코드 가독성 및 유지보수성을 향상시켰다.
  
```csharp
// OpeningManager.cs
public class OpeningManager : CinematicSequence
{
    ...
    public override IEnumerator Run()
    {
        // FadeIn
        FadeInScreen(initFadeInDuration);
        StartCoroutine(FadeInBgm(BgmType.OpeningHouseBgm, initFadeInDuration));

        // House
        yield return House();
        
        // Logo
        _camPool.ReturnObject(_currCam);
        yield return Logo();
        
        // CutScene
        yield return CutScene();
        
        // FadeOut
        FadeOutScreen(cutSceneFadeOutDuration, Color.black);
        yield return FadeOutBgm(cutSceneFadeOutDuration);
        CinematicSceneManager.Instance.Load("MainScene");
    }
    ...
}
```

### 2.3 `BadEndingManager.cs`, `GoodEndingManager.cs`

* Basic Methods
  * Split phase: 기존에는 BadEndingCoroutine()과 GoodEndingCoroutine() 하나로 모든 엔딩 영상의 단계를 진행했다. 이 부분을 각각 BadEndingCoroutine은 FadeIn, Escape, Police, Cage, 네 phase로, GoodEndingCoroutine은 FadeIn, Escape, RunAway, Scoreboard, 네 phase로 나누어 하위 method로 분리함으로써 코드 가독성 및 유지보수성을 향상시켰다.
* Encapsulation
  * Extract class: 기존에는 `EndingManager.cs`에서 BadEnding 영상과 GoodEnding 영상을 모두 관리했다. `EndingManager.cs`를 `BadEndingManager.cs`와 `GoodEndingManager.cs`로 분리함으로써 코드 가독성 및 유지보수성을 향상시켰다.
* Moving Features
  * Move method / field: 기존에 `OpeningManager.cs`와 `EndingManager.cs`에서 관리하던 햄스터의 위치 설정 및 이동을 `CinematicHamsterController.cs`로 이동함으로써 코드 가독성 및 유지보수성을 향상시켰다.

```csharp
// BadEndingManager.cs
public class BadEndingManager : CinematicSequence
{
    ...
    // Basic Methods > Split phase
    public override IEnumerator Run()
    {
        // FadeIn
        FadeInScreen(initFadeInDuration);

        // Escape
        yield return Escape();
        
        // Police
        FadeOutScreen(escapeFadeOutDuration, escapeFadeOutColor);
        yield return new WaitForSeconds(escapeFadeOutDuration);
        _camPool.ReturnObject(_currCam);
        yield return Police();
        
        // Cage
        FadeOutScreen(policeFadeOutDuration, Color.black);
        yield return new WaitForSeconds(policeFadeOutDuration);
        _camPool.ReturnObject(_currCam);
        yield return Scoreboard();
    }
    ...
}
```

```csharp
// GoodEndingManager.cs
public class GoodEndingManager : CinematicSequence
{
    ...
    // Basic Methods > Split phase
    public override IEnumerator Run()
    {
        // FadeIn
        FadeInScreen(initFadeInDuration);

        // Escape
        yield return Escape();
        
        // RunAway
        FadeOutScreen(escapeFadeOutDuration, escapeFadeOutColor);
        yield return new WaitForSeconds(escapeFadeOutDuration);
        _camPool.ReturnObject(_currCam);
        yield return RunAway();
        
        // Scoreboard
        Scoreboard();
    }
    ...
}
```

```csharp
// CinematicHamsterController.cs
public class CinematicHamsterController : MonoBehaviour
{
    ...
    // Moving Features > Move method/field
    public void House()
    {
        transform.localPosition = logoStartPos;
        transform.localRotation = Quaternion.Euler(logoStartRot);
    }

    public void Standup(float standUpDuration)
    {
        transform.DOLocalMove(logoEndPos, standUpDuration);
        transform.DORotate(logoEndRot, standUpDuration);
    }
    ...
}
```

### 2.4 `CameraManager.cs`

* Dealing with Inheritances
  * Dealing with Inheritances (Collapse hierarchy): `CameraManager.cs`는 Cinematic Scene 작업 중 카메라 위치 Debugging 과정만을 위해 제작되었으므로 더 이상 아무런 기능도 사용되지 않기 때문에 삭제한다.

## 3. PlayerAction

### 3.1 `PlayerMovementController.cs`

* Extract method : Input 처리나 이동, 힘 처리 등을 여러 메소드로 분리

```csharp
void Update()
{
    // 입력 처리
    HandleJumpInput();
    HandleGlidingInput();
    HandleBoostInput();
    HandleResetPositionInput();
    HandleCheckpointInput();

    // 부스터 에너지 관리
    UpdateBoostEnergy();
}
```

```csharp
void FixedUpdate()
{
    curMovement.OnUpdate();

    UpdateMovement();
        
    SynchronizePlatform();

    AddExtraForce();

    HandleSwingSound();

    lastVelocity = rb.velocity;
}
```

* Split phase: `HandleSwingSound()`의 세부 로직을 여러 method로 분리

```csharp
private void HandleSwingSound()
{
    // 조건: 공중 상태 + 최소 속도 이상
    float minSwingSpeedWithSkill = minSwingSpeed * playerMgr.skill.GetSpeedRate();
    bool isSwinging = !playerMgr.isGround && rb.velocity.magnitude > minSwingSpeedWithSkill;
    if (isSwinging)
    {
        // 스윙 소리가 재생 중이 아닐 때, 재생 시작
        if (!isSwingSoundPlaying)
        {
            StartSwingSound();
        }
        UpdateSwingSoundParameters(minSwingSpeedWithSkill);
    }
    // 스윙 조건이 충족되지 않을 때, 소리가 재생 중이었다면 정지
    else if (isSwingSoundPlaying)
    {
        StopSwingSound();
    }
}
```

* Decompose Conditional:  

```csharp
// AS - IS
if (!playerMgr.onWire || Input.GetKeyUp(KeyCode.LeftShift) || currentBoostEnergy <= 0
    || !playerMgr.isBall || !playerMgr.skill.HasBoost())

// TO - BE
if (CanNotBoost())
```

### 3.2 `BallMovementController.cs`

* Organizing Data / Decompose Conditional: 복잡한 연산 과정의 variable을 여러 단계로 분리하여 표현

```csharp
float cos = Vector2.Dot(velocityXZ.normalized, moveDirXZ);
currentSpeed = cos * velocityXZ.magnitude;

// 추가해야 할 속도 계산 (최대 속도 기준)
addSpeed = maxMoveVelocity * 2f * speedRate - currentSpeed;
if (addSpeed <= 0)
    return moveDir != Vector3.zero;

// 현재 방향과 목표 방향의 차이에 따른 가속 계수
float magnitude = 2 - cos; // 각도 차이가 클수록 더 많은 힘 적용

// 최종 가속력 계산 (물리 프레임 간격 고려)
accelSpeed = magnitude * Mathf.Min(addSpeed, movePower * Time.fixedDeltaTime);

// 공중에서는 이동력 감소 (마찰력 차이)
if (!PlayerManager.Instance.isGround)
    accelSpeed *= 0.4f;

// 이동 힘 적용
rb.AddForce(moveDir * accelSpeed * speedRate, ForceMode.Acceleration);
```

```csharp
// 회전 축: 이동 방향 벡터와 Vector3.down의 외적
Vector3 rotationAxis = Vector3.Cross(delta.normalized, Vector3.down);
// 속도에 비례하는 회전량 계산
float rotationSpeed = delta.magnitude * 360f;
float rotateFactor = 0.1f;

// 실제 회전 적용
transform.Rotate(rotationAxis, rotationSpeed * rotateFactor, Space.World);
```

* Inline variable 

```csharp
// AS - IS
float rotationSpeed = delta.magnitude * 360f;
float rotateFactor = 0.1f;
// TO - BE
float rotationSpeed = delta.magnitude * 36f;
```

## 4. Audio

### 4.1 `AudioManager.cs`

* Extract Class / Move Method, Move Field
  * 기존에는 게임의 전반적인 상태를 관리하는 `GameManager.cs`에서 오디오 시스템을 함께 관리하고 있었기 때문에, `GameManager.cs`에서는 bgm/sfx 재생, 볼륨/피치 조절, 오디오 데이터 저장 등 audio system에 대한 너무 많은 책임을 가지게 되었다. 이는 `GameManager.cs`의 본래 목적을 모호하게 하고 유지보수를 어렵게 하는 원인이었다.
  * `GamaManager.cs`에서 오디오와 관련된 모든 기능을 분리하여 오직 오디오 시스템만을 관리하는 클래스 `AudioManager.cs`를 새롭 추출하였다.
  * `GameManager.cs`와 `PlayerManager.cs` 등에 흩어져 있던 오디오 관련 필드(`sfxDict`, `bgmSource` 등)와 메서드(`playSfx()`, `playBGM()` 등)를 모두 `Audiomanager.cs`로 분리시켜 책임 분담을 명확히 하였다. 
  * 오디오 재생 로직 분리 및 역할 정의
  * 위치와 무관한 효과음을 `playSfx2D`로, 특정 위치에서 발생해야 하는 효과음을 `playSfxAtPosition`에서 재생하도록 분리하였다.

```csharp
#region --- SFX 제어 ---
    /// <summary>
    /// 지정된 월드 위치에서 3D 효과음을 한번 재생합니다.
    /// </summary>
    public void PlaySfxAtPosition(AudioSystem.SfxType sfxType, Vector3 position)
    {
        if (sfxDict.TryGetValue(sfxType, out AudioClip clip))
        {
            AudioSource source = GetAvailableSfxPoolSource();
            source.transform.position = position;
            source.PlayOneShot(clip, SfxVolume);
        }
    }

    /// <summary>
    /// 위치와 상관없는 2D 효과음을 한번 재생합니다. (주로 UI용)
    /// volumeRate는 현재 설정된 SFX 볼륨에 대한 비율로 효과음을 재생합니다.
    /// 최종 volume은 0에서 1 사이의 절대적인 볼륨 값입니다.
    /// </summary>
    public void PlaySfx2D(AudioSystem.SfxType sfxType, float volumeRate = 1)
    {
        if (sfxDict.TryGetValue(sfxType, out AudioClip clip))
        {
            float _sfxVolume = Mathf.Clamp01(SfxVolume * volumeRate);
            sfxSource2D.PlayOneShot(clip, _sfxVolume);
        }
    }
```

* 특정 객체에 귀속되어서 계속 재생되어야 하는 사운드는 해당 객체(`playerManager` 등)가 자신의 `AudioSource`를 `AudioManager`에게 넘겨 제어권을 위임하는 방식으로 구현하였다.

```csharp
    /// <summary>
    /// 외부 AudioSource를 사용하여 루프 사운드를 재생합니다. (플레이어 부스터 등)
    /// </summary>
    public void PlayLoopingSfx(AudioSource source, AudioSystem.SfxType sfxType)
    {
        if (source == null || !sfxDict.TryGetValue(sfxType, out AudioClip clip)) return;

        // 이미 재생 중이라면 중단
        if (source.isPlaying) return;
        
        // 기존 페이드 트윈이 있다면 중단
        if(loopingTweens.ContainsKey(source))
        {
            loopingTweens[source]?.Kill();
            loopingTweens.Remove(source);
        }

        source.clip = clip;
        source.loop = true;
        source.volume = 0; // 0에서 시작하여 페이드 인
        source.Play();
        
        Tween fadeTween = source.DOFade(SfxVolume, AUDIO_FADE_DURATION);
        loopingTweens[source] = fadeTween;
    }
```

## 기타 추가적인 리팩토링

위의 메이저한 기능 이외에 추가적으로 이루어진 리팩토링은 아래에 약술한다. 

<!-- * Extract class
  * 적용 script 목록
    * `PlayerMovementController.cs`를 `PlayerMovementController.cs`, `BallMovementController.cs`, `HamsterMovementController.cs`로 분리
    * `PlayerWireController.cs`를 `PlayerWireController.cs`, `BallWireController.cs`, `HamsterWireController.cs`로 분리
    * `GameManager.cs`를 `GameManager.cs`, `AudioManager.cs`로 분리
 -->

* Move Method, Move Field
  * 적용 script 목록
    * 과거에는 모든 부스터 로직을 PlayerMovementController.cs에서 했으나, 부스터 세부 로직을 BallMovementController.cs로 옮겼다.
    그와 함께 `private float burstBoostPower, private float sustainedBoostPower` 변수도 해당 클래스로 옮겼다.
    * 과거에는 오디오 소스의 최종 재생을 GameManger.cs에서, 그 외 audio looping 등의 세부적인 구현은 PlayerManager.cs 등 그것을 필요로 하는 클래스에서 직접 구현하여 구현하였으나, 오디오와 관련된 모든 로직을 AudioManager.cs로 옮겼다. sfxSource, bgmSource와 playBGM(), playSFX() 등이 해당 클래스로 옮겨졌다.

```csharp
PlayerMovementController.cs
// 즉발성 부스트 활성화
if (Input.GetKeyDown(KeyCode.LeftShift) && currentBoostEnergy >= burstBoostEnergyUsage)
{
    ~~
    ball.BurstBoost();
    ~~
}
// 지속성 부스트는 BallMovementController에서 처리
```

* Split Variable
  * 적용 script 목록: `PlayerWireController.cs`, `DrawOutline.cs`

```csharp
PlayerWireController.cs

float dist = (hitPoint.position - transform.position).magnitude;
float distRate = Mathf.Min(1, dist / 50f); // 0 ~ 50 -> 0 ~ 1
float waveHeight = 8f * distRate;
grapplingWire.SetWaveHeight(waveHeight);
```

* Change Reference to Value
  * 적용 script 목록: `DrawOutline.cs`

```csharp
DrawOutline.cs

private static readonly Color BALL_COLOR = new Color(0.3981f, 0.7492f, 1f, 1f);
private static readonly Color HAMSTER_COLOR = new Color(0.8902f, 0.6196f, 0.2745f, 1f);
private static readonly Color NOTE_COLOR = new Color(0.2117f, 0.8566f, 0.1988f, 1f);
private static readonly int k_OutlineColorID = Shader.PropertyToID("_OutlineColor");
```

* Consolidate Conditional
  * 적용 script 목록: `SafeBoxOpenTriggerDialogue.cs`

```csharp
SafeBoxOpenTriggerDialogue.cs

if (!MainSceneManager.Instance.isSafeBoxOpened)
    return;
if (!other.CompareTag("Player"))
    return;
if (!_canInteract)
    return;
=>
if (!MainSceneManager.Instance.isSafeBoxOpened
    || !other.CompareTag("Player") || !_canInteract)
    return;
```

* Replace nested conditional with guard clauses
  * 적용 script 목록: `PlayerWireController.cs`
  
```csharp
PlayerWireController.cs

private void WireShoot()
{
    if (predictionHit.point == Vector3.zero || predictionHit.collider.gameObject == gameObject) 
        return;

    grabObject = predictionHit.collider.gameObject;
    ObjectProperties objProperty = grabObject.GetComponent<ObjectProperties>();

    if (!SelectAppropriateWireController(objProperty))
        return;

    ConfigureWireShot();
    GrabbedObjectEnter();
}
```

* Collapse hierarchy
  * 적용 script 목록
    * Cinematic의 `CameraManager.cs` 삭제
    * UI의 `UIStoreStandController.cs` 삭제. `ItemList.cs` 삭제
