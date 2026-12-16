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

### 플러그인으로 설치 (권장)

Claude Code에서 아래 한 줄을 실행한다. 레포가 업데이트되면 `/plugin update`로 따라간다.

```
/plugin install answer-skills --marketplace answer-chan/answer-skills
```

Claude Code 2.1.275보다 낮은 버전에서는 두 단계로 나눠 설치한다.

```
/plugin marketplace add answer-chan/answer-skills
/plugin install answer-skills@answer-skills
```

플러그인으로 설치한 스킬은 `/answer-skills:proj-start`처럼 플러그인 이름이 앞에 붙는다.

### 폴더를 직접 복사

플러그인을 쓰지 않으면 스킬 폴더를 워크스페이스의 `.claude/skills/`에 복사한다. 스킬이 워크스페이스 기준 경로(`docs/projects/` 등)를 쓰므로 전역 `~/.claude/skills/`보다 워크스페이스 단위 설치가 맞다.

```bash
git clone https://github.com/answer-chan/answer-skills.git
cp -r answer-skills/skills/proj-start <워크스페이스>/.claude/skills/
```

키트(`kits/`)는 플러그인에 들어가지 않는다. 워크스페이스의 기존 파일을 고치는 방식이라 각 키트 README의 적용 방법을 따른다.

## 전제

`proj-start`는 아래 워크스페이스 구조를 가정한다. 없으면 해당 단계를 건너뛰거나 경로를 맞춰 쓴다.

- `docs/projects/README.md` (프로젝트 목록)
- `templates/doc-template.md`, `.claude/rules/{folder-structure,doc-writing,commit-convention}.md`
- `memory/journal/` (델타 저널), `.claude/skills/kb-lint/` (점검 단계)
