# 🧩 Unity 프로젝트 형상관리 전략

## 🎯 목적

- 소형 팀 또는 학부 프로젝트에서 **빠르고 안정적인 개발 흐름 유지**
- **충돌 최소화**, **간편한 협업**, **반복 테스트에 최적화**
- Unity 특성(씬, 프리팹, 에셋 등)에 맞는 Git 전략 수립

---

## 🌿 Branching Rule: 간소화된 Trunk-Based Development

- `main`: 배포 및 데모용 안정된 브랜치
- `feature/*`: 기능 개발용 브랜치 (짧은 생명주기 유지)

> 예시:
> - `feature/wire-swing`
> - `feature/checkpoint-ui`

---

## 📝 Commit Rule: 명확하고 일관된 메시지 작성

- **형식**: `[태그] 기능 요약`
- **태그 예시**:
  - `[feat]`: 새로운 기능 추가
  - `[fix]`: 버그 수정
  - `[refactor]`: 코드 리팩토링
  - `[ui]`: UI 변경
  - `[docs]`: 문서 수정

> 예시:
> - `[feat] 와이어 스윙 기능 구현`
> - `[fix] 체크포인트 충돌 오류 수정`

---

## 🔄 Pull Request Rule: 팀 내 리뷰 필수

- **팀별 리뷰 규칙**:
  - `PlayerAction`, `Track`, `UI` 팀은 **팀 내 다른 1명의 리뷰어 승인 필수**
- **Assignee의 승인**이 완료되어야 merge 가능

> 참고: [GitHub의 브랜치 보호 규칙 설정 방법](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)

---

## 🔀 Merge Rule: 스크럼 마스터에 의한 병합

- 모든 Pull Request는 **스크럼 마스터**가 최종 병합 수행
- 병합 방법은 팀의 Git 기록 관리 방침에 따라 선택:
  - **Squash and Merge**: 커밋 기록을 하나로 합쳐 깔끔한 히스토리 유지
  - **Merge Commit**: 개별 커밋을 유지하여 상세한 변경 이력 보존

> 참고: [GitHub의 병합 방법 설정 가이드](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges)

---

## 🛠 Unity 프로젝트 특화 설정

### `.gitignore` 설정

Unity 프로젝트에 적합한 `.gitignore` 예시: