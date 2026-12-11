---
name: proj-start
description: 새 프로젝트 폴더를 규칙에 맞게 만든다 — docs/projects/<이름>/ 생성, README 초안(OKF frontmatter), 프로젝트 목록 등재, 델타 저널 기록까지. 사용자가 "새 프로젝트 만들어줘", "<이름> 프로젝트 폴더 생성"이라고 할 때.
---

# proj-start — 새 프로젝트 폴더 생성

규칙: **한 프로젝트 = 한 폴더**. 근거는 folder-structure 룰(`.claude/rules/folder-structure.md`), 문서 형식은 doc-writing 룰(`.claude/rules/doc-writing.md`).

## 입력 (없는 것만 한 번에 묻는다)

| 항목 | 필수 | 비고 |
| --- | --- | --- |
| 프로젝트명 | O | kebab-case 소문자 (예: `acme-geo`, `sample-project`). 한글·대문자·공백이면 변환안을 제시하고 확인 |
| owner | O | 담당자. 추측해서 채우지 않는다 — 모르면 묻는다 |
| 고객사·기간·역할·목표 | X | 안 주면 `(미정)` |

## 절차

1. **중복 확인**: `docs/projects/<이름>/`이 이미 있으면 중단하고 보고한다 (덮어쓰기 금지).
2. **폴더 생성**: `docs/projects/<이름>/`.
3. **README 초안 작성**: `docs/projects/<이름>/README.md`. 아래 골격을 쓴다.
   - frontmatter: `type: process`, `title: <이름> 프로젝트`, `description`, `tags: [<이름>, 프로젝트]`, `timestamp: <오늘>`, `owner`, `status: 초안`
   - 본문: 한 줄 요약 / 개요(고객사·기간·역할·목표) / 현재 상태 / 폴더 구성 / 결정 사항 표 / 관련 문서(`../README.md`)
   - README가 있어야 빈 폴더가 git에 추적된다.
4. **목록 등재**: `docs/projects/README.md`의 "프로젝트 목록"에 `- [<이름>/](<이름>/) — 한 줄 소개 (기간, 역할)` 한 줄 추가. 주석 예시 줄은 남긴다.
5. **델타 저널**: `memory/journal/<오늘>.md`에 `- HH:MM [projects] <이름> 프로젝트 폴더 생성 …` 한 줄. 기록할 것은 결정·실측·실패뿐이다 (입력을 `(미정)`으로 둔 사실 등).
6. **점검**: `python3 .claude/skills/kb-lint/kb_lint.py` 로 frontmatter·카탈로그 오류 0 확인.

## 하지 않는 것

- **커밋하지 않는다.** 사용자가 요청하면 커밋 형식(`.claude/rules/commit-convention.md`)대로 `docs(projects): <이름> 프로젝트 폴더 생성`.
- 고객사 기밀·NDA 원문은 README에 적지 않는다. 필요하면 `_private/` 포인터만 남긴다.
- `_raw/`, `_private/` 등 원본 계층 폴더는 만들지 않는다 (프로젝트 폴더 안에 필요해지면 그때 사용자와 정한다).

## 종료 후

프로젝트 개요를 채울 정보가 있는지 사용자에게 묻는다. 프로젝트가 끝나면 재사용 가치가 있는 지식은 `docs/knowledge/`로 일반화해 이관한다 (폴더는 보존).
