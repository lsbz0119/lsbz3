# Projects/
## 목적
**마감일과 구체적인 완료 조건이 있는 프로젝트**를 관리합니다.  
"완료됐다"고 말할 수 있는 시점이 있는 작업만 여기에 둡니다.

## 어떤 노트가 들어가는가
- 프로젝트 허브 노트 (`_허브.md`) — 개요, 목표, 마감일, 관련 노트 링크
- 회의록, 미팅 메모
- 액션 아이템 목록
- 논문·계획서·보고서 초안

## 작업 방식과 규칙
- 프로젝트 1개 = 하위 폴더 1개  
  예: `Projects/2024-특허-수중항법/`
- 각 프로젝트 폴더에 반드시 `_허브.md` 1개 배치
- 완료·중단 시 → `Archive/Projects/`로 이동, `status: archived`로 변경

## YAML
```yaml
---
type: project
status: in-progress   # todo | in-progress | completed | archived
due: 2025-12-31
area: "[[Areas/연구역량]]"
tags: []
---
```
