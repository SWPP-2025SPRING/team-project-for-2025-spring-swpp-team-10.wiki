# 🌿 Branching Strategy
<img src="https://github.com/user-attachments/assets/d0d7983c-8c70-483f-af48-6533c314a0ae" width="400px" />

빠르게 개발하고, 자주 통합하는 게 목적이므로  **Trunk-Based Development**를 사용한다. 


## 🌱 Branching Strategy: 브랜치 종류

| 브랜치 | 용도 |
|--------|------|
| `main` | 안정된 코드, 배포 및 데모 용도 |
| `feature/*` | 기능 개발용 브랜치 (단명, 빠르게 머지) |
| `asset/*` | 에셋 추가용 브랜치 (PR 즉시 머지) |

## Branching Strategy: 브랜치 네이밍
- `feature/기능이름` 형식으로 생성
- 명확하게 어떤 기능인지 드러나게 작성

```bash
# example

git checkout -b feature/wire-swing
git checkout -b feature/ui-checkpoint
git checkout -b feature/player-boost
```

## 쾌적한 작업을 위한 주의사항
1. 별도의 develop 브랜치를 두지 않고 main만을 관리하므로 작동하지 않는 코드를 main에 병합하지 않도록 주의할 것!(당연히 main에 직접적인 push도 X)
2. feature 브랜치와 main 브랜치의 diff가 너무 커지지 않도록 자주 병합할 것!


# 📝 Commit Rule

- **형식**: `[태그] 기능 요약`
- 기본적으로 명확하고 일관된 메시지를 작성

## Commit Rule: Commit Tag
- `[feat]`: 새로운 기능 추가
- `[fix]`: 버그 수정
- `[refactor]`: 코드 리팩토링
- `[ui]`: UI 변경
- `[docs]`: 문서 수정
- `[asset]`: 에셋 추가

예시: 

  ```bash
  git commit -m "[feat] 와이어 스윙 기능 구현"
  git commit -m "[fix] 햄스터 메쉬 버벅이는 문제 수정" 
  git commit -m "[docs] README spring 1 TODO 업데이트"
  ```

---

# 🔄 Pull Request Rule
- PR은 템플릿에 맞추어 작성한다. 
- Asset 추가를 제외한 소스 코드 변경은 **Assignee의 승인**이 완료되어야 merge 가능
  - Asset만 변경한 PR은 `asset` 라벨을 단다
- assignee는 리뷰는 PR이 열린 이후 **3일**이 지나기 전에 리뷰한다. 
- assignee의 approve가 이루어진 PR은 **스프린트 마스터**가 머지한다. 
- 머지는 squash 없이 진행한다. 

## Assignee 지정 방식
- `PlayerAction`, `Track` 팀은 **팀 내 작업자 이외 1명이 assignee**가 된다.
- `UI` 팀은 1명이므로 적절히 TEAM 10의 멤버 중 1명을 돌아가며 assignee로 지정한다.

## 추가로 알아두면 좋을 것? 
- LGTM (Looks Good To me): 크게 달 코멘트가 없을때
- NIT(nitpick): 상대가 크게 무게를 두지 않아도 되는 피드백일때
