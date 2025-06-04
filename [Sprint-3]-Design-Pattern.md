## **디자인 패턴 적용 보고서**

### **1. 개요**

[작성 예정] 

----------
### **2. Singleton Pattern**

Singleton 패턴은 특정 클래스의 인스턴스가 단 하나만 존재하도록 보장하며, 전역적으로 접근할 수 있도록 하는 디자인 패턴이다. 프로젝트 전반에서 일관된 상태를 유지하고 데이터 관리의 효율성을 높이는 데 주로 사용됩니다. 공통 싱글톤 패턴 클래스를 만들어 각 매니저들이 이를 상속하도록 구현했습니다. 씬 전환 시 파괴 여부에 따라 두 가지 유형의 싱글톤을 사용한다.

-   **Singleton 도입 목적**:
    -   상태의 일관성 보장
    -   어디서든 간편하게 접근 가능한 데이터 관리 허브
    -   중복 인스턴스 방지 및 메모리 안정성 향상

### **2.1 `(TODO) 관련 Class 명`
- TODO: 설명 및 적용 부분 
- TODO: 간략한 코드 

- 'LaserShootBluePool.cs', 'LaserShootYellowPool.cs' : 개별 레이저탄 오브젝트를 오브젝트풀링으로 관리하는 스크립트이다. 각 레이저 대포에서는 본 스크립트를 호출하여 해당하는 색깔의 레이저탄을 얻고 관리할 수 있다. 여러 레이저 대포에서 쉽게 접근하도록 하기 위해 싱글톤으로 구현했다.
    - GameObject obj = LaserShootBluePool.Instance.GetObject();
    - LaserShootBluePool.Instance.ReturnObject(gameObject);

----------
### **3. Observer pattern

Observer pattern은 객체의 상태 변화를 주시하는 관찰자들에게 자동으로 알림을 보내는 디자인 패턴이다. 특정 객체의 상태가 변경되면, 해당 객체를 관찰하고 있던 모든 관찰자들에게 변경 사항을 알려주는 방식이다. 객체와 관찰자 모두 서로에게 직접적으로 의존하지 않으면서도 정보를 전달할 수 있다는 특징이 있다.

### **3.1 관련 Class 명
 - 'CheckpointManager.cs'와 'INextCheckpointObserver.cs' : checkpoint가 활성화되어 진행도가 업데이트되면 NotifyProgressUpdated()와 NotifyTargetChanged()를 호출하여 각각 INextCheckpointObserver에서 OnCheckpointProgressUpdated와 OnNextCheckpointChanged를 호출한다. 다른 스크립트에서 이 인터페이스를 사용하여 진행도 변화 시 이벤트에 대한 구체적인 내용을 구현할 수 있다.

- 'OnTriggerEvent.cs' : 트리거 영역에 Enter/Exit할 때 호출할 유니티이벤트들을 등록할 수 있다.
```
    void OnTriggerEnter(Collider other)
    {
        if (!other.CompareTag("Player"))
            return;

        **enterEvent?.Invoke();**

        if (destroyAfterEvent)
            Destroy(gameObject);
        else if (disableOnlyColliderAfterEvent)
            foreach (Collider col in GetComponents<Collider>())
                col.enabled = false;
    }
```

- 'SafeBoxWarningController.cs' : 금고를 열었을 때 호출할 유니티이벤트들을 등록할 수 있다.
```
    public void StartWarning()
    {
        ~~~
        **warningEvent?.Invoke();**
        ~~~
    }
```

----------

### **4. Factory Method Pattern 

----------

### **5. Facade Pattern**


    
----------

### **6. Strategy Pattern – 플레이어 액션 전략**

----------

### **7. SRP 및 모듈화**

- 'SetTransformScale.cs' : 오브젝트의 스케일을 원하는 대로 조정하는 public 함수 제공
    - public void SetScaleZero() 
    - public void SetScaleZeroAndDelete()
    - public void SetScaleFromZero(float scale)

- 'DestroyObject.cs' : 스크립트에 등록된 여러 오브젝트들을 Destroy하는 public 함수 제공
    - GameObject[] destroyObjs
    - public void OnDestroy()

- 'SetResetPoint.cs' : 오브젝트의 위치를 ResetPoint로 조정하는 public 함수 제공
```
    // Transform resetPoint를 인스펙터에 위치시키고 함수 호출 
    private void OnTriggerEnter(Collider other)
    {
        if (!other.CompareTag("Player"))
            return;

        GoToResetPoint();
    }

    public void GoToResetPoint()
    {
        PlayerManager.Instance.transform.position = resetPoint.position;
    }
```

- 'SimpleRotate.cs' : 특정 축을 기준으로 회전하는 기능을 제공
```
    // rotationAxis, rotationSpeed 변수를 기준으로 Update함수에서 회전
    void Update()
    {
        transform.Rotate(rotationAxis.normalized, rotationSpeed * Time.deltaTime);
    }
```

- 'FollowController.cs' : follow 트랜스폼을 등록하여 해당 오브젝트의 위치와 동기화하는 스크립트이다. 바로 동기화되거나, 자연스럽게 위치를 이동시키는 옵션이 있다. 
```
    void FixedUpdate()
    {
        if (_rigid != null)
        {
            if (isLerp)
                _rigid.MovePosition(Vector3.Lerp(_rigid.transform.position,
                                                follow.position + offset,
                                                lerpSpeed * Time.deltaTime));
            else
                _rigid.MovePosition(follow.position + offset);
        }
        else
        {
            if (isLerp)
                transform.position = Vector3.Lerp(transform.position,
                                                  follow.position + offset,
                                                  lerpSpeed * Time.deltaTime);
            else
                transform.position = follow.position + offset;
        }
    }
```

SetTransformScale.cs, DestroyObject.cs, SetResetPoint.cs, SimpleRotate.cs 등은 각각 **명확한 하나의 책임(SRP)** 을 갖는 스크립트로 분리되어 있으며,
이러한 구조는 SOLID 원칙 중 **단일 책임 원칙(SRP)** 을 잘 실현하고 있다.

또한, 유니티의 이벤트 기반 시스템(특히 OnTriggerEnter)과의 연계를 통해
각 기능을 재사용성 높게 활용할 수 있어, SOLID 원칙 중 **개방-폐쇄 원칙(OCP)** 도 자연스럽게 적용되고 있다.

----------

### **8. 결론**

작성 예정 