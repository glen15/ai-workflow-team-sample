# AI Workflow Team Sample

AI 워크플로우 수업에서 팀 GitHub 협업을 연습하기 위한 예시 저장소입니다.

이 저장소는 완성된 제품을 만드는 곳이 아니라, 팀원이 함께 변경을 남기고 검토하는 방식을 연습하는 공간입니다.

## 이번 팀 프로젝트의 목표

- 작은 문서 변경을 브랜치에서 작업합니다.
- 커밋과 PR로 변경 이유를 설명합니다.
- 팀 repo에는 공식 기록을 남깁니다.
- 개인 LLM-Wiki에는 내가 이해한 맥락과 진행 로그를 남깁니다.

## 팀원이 남길 수 있는 기여

| 기여 유형 | 파일 예시 |
|---|---|
| 내 역할 소개 | `docs/members/{github-id}.md` |
| 참고 자료 정리 | `docs/references/{topic}.md` |
| 팀 작업 규칙 보강 | `docs/team-rules.md` |

## 팀원 기록

- [glen15](docs/members/glen15.md): 팀 repo 구조와 PR 흐름 정리

## 브랜치 이름 규칙

```text
사용자/에이전트/작업내용
```

예시:

```text
glen15/codex/add-member-note
dxm-glen/kiro/add-reference-note
```

## PR에서 확인할 것

- 변경 목적이 한 가지인지 확인합니다.
- 민감정보가 포함되지 않았는지 확인합니다.
- 출처나 참고 링크가 필요한 곳에 남아 있는지 확인합니다.
- 다음 사람이 이어갈 부분이 적혀 있는지 확인합니다.

## 개인 LLM-Wiki에 남길 것

팀 repo에는 팀이 함께 볼 공식 기록을 남깁니다.
개인 LLM-Wiki에는 내가 다음 작업을 이어가기 위해 필요한 맥락을 남깁니다.

예시:

```md
## 오늘 남긴 팀 기록
- 브랜치:
- 커밋:
- PR:

## 내가 이해한 맥락
-

## 다음 작업에서 에이전트에게 먼저 읽힐 파일
- 팀 repo: README.md
- 팀 repo: 내가 수정한 문서
- 개인 위키: 10-projects/{team-project}/progress.md
```
