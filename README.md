# answer-skills

Claude Code 스킬 모음. 한 스킬 = `skills/<이름>/SKILL.md` 한 폴더.

## 스킬 목록

| 스킬 | 설명 |
| --- | --- |
| [proj-start](skills/proj-start/SKILL.md) | 새 프로젝트 폴더 생성 — `docs/projects/<이름>/` + README 초안(OKF frontmatter) + 프로젝트 목록 등재 + 델타 저널 기록 |

## 키트

| 키트 | 설명 |
| --- | --- |
| [consulting](kits/consulting/README.md) | 컨설팅·영업·마케팅 환경용 오버레이 — 개발 용어 숨기기 + "세션 종료" 한 마디로 저장·공유 |

## 설치

스킬 폴더를 자기 워크스페이스의 `.claude/skills/`(또는 전역 `~/.claude/skills/`)에 복사한다.

```bash
git clone https://github.com/answer-chan/answer-skills.git
cp -r answer-skills/skills/proj-start <워크스페이스>/.claude/skills/
```

## 전제

`proj-start`는 아래 워크스페이스 구조를 가정한다. 없으면 해당 단계를 건너뛰거나 경로를 맞춰 쓴다.

- `docs/projects/README.md` (프로젝트 목록)
- `templates/doc-template.md`, `.claude/rules/{folder-structure,doc-writing,commit-convention}.md`
- `memory/journal/` (델타 저널), `.claude/skills/kb-lint/` (점검 단계)
