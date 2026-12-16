# kits/consulting — 컨설팅·영업·마케팅 환경 세팅

개발자가 아닌 담당자가 쓰는 워크스페이스를 위한 오버레이. 두 가지를 바꾼다.

1. **쉬운 말로 대화**: 커밋·푸시·frontmatter 같은 개발 용어를 사용자에게 노출하지 않는다.
2. **"세션 종료" 한 마디로 저장·공유까지**: 중간 확인 없이 끝내고, 예외 3가지에서만 멈춘다.

이 레포의 `proj-start` 스킬과는 독립이다. 둘 다 `.claude/` 구조의 워크스페이스를 가정한다.

## 구성

| 파일 | 넣을 위치 | 방식 |
| --- | --- | --- |
| `rules/plain-language.md` | `.claude/rules/plain-language.md` | 새 파일 복사 |
| `snippets/session-end-addendum.md` | `.claude/workflows/session-end.md` 맨 끝 | 내용 덧붙이기 |

그 밖에 손으로 고칠 곳이 두 군데 있다.

- `CLAUDE.md`의 룰 표에 한 줄 추가 (세션 시작 때 자동으로 읽히는 파일이 `CLAUDE.md`뿐이라 등재해야 룰이 적용된다).
  ```
  | [plain-language.md](.claude/rules/plain-language.md) | 쉬운 말 대화 규칙 (개발 용어 금지·대응표) | 사용자와 나누는 모든 응답 |
  ```
- `.claude/rules/commit-convention.md`에 영역 목록이 비어 있으면(`{{커밋 영역 목록}}`) 그 줄을 다음 문장으로 바꾼다.
  ```
  커밋 영역은 쓰지 않는다. 항상 `docs: <변경 내용 요약>` 형식을 쓴다.
  ```

## 적용 전 확인

두 번 적용하면 덧붙인 내용이 중복된다. 먼저 아래를 확인한다.

| 확인 | 결과에 따라 |
| --- | --- |
| `.claude/rules/plain-language.md`가 있는가 | 있으면 복사를 건너뛴다 (원본과 다르면 차이를 사용자에게 알린다) |
| `.claude/workflows/session-end.md`에 `## 비개발자 모드` 제목이 있는가 | 있으면 덧붙이기를 건너뛴다 |
| `CLAUDE.md` 룰 표에 `plain-language.md` 줄이 있는가 | 있으면 추가를 건너뛴다 |
| `commit-convention.md`에 `{{커밋 영역 목록}}`이 남아 있는가 | 없으면(이미 영역이 정해져 있으면) 고치지 않는다 |

### `session-end.md`가 없을 때

덧붙임 절은 기존 세션 종료 절차를 **덧씌우는** 내용이라 혼자서는 동작하지 않는다. 새 파일로 만들지 말고 멈춘 뒤 사용자에게 알린다. 워크스페이스에 세션 종료 절차가 따로 있으면 그 파일 끝에 덧붙이고, 덧붙임 안의 상대 링크(`../rules/...`)를 그 위치에 맞게 고친다.

`commit-convention.md`가 없을 때도 같은 방식으로 처리한다. 새로 만들지 않고 알린다.

## 적용 방법

대상 워크스페이스에서 Claude에게 이렇게 말하면 된다. Claude가 위 확인부터 하고 필요한 곳만 고친다.

> https://github.com/answer-chan/answer-skills 의 `kits/consulting/README.md` 대로 이 워크스페이스를 세팅해줘.

직접 하려면 (위 확인을 먼저 한 뒤):

```bash
git clone https://github.com/answer-chan/answer-skills.git /tmp/answer-skills
W=<워크스페이스>
[ -f "$W/.claude/rules/plain-language.md" ] || cp /tmp/answer-skills/kits/consulting/rules/plain-language.md "$W/.claude/rules/"
[ -f "$W/.claude/workflows/session-end.md" ] && ! grep -q '^## 비개발자 모드' "$W/.claude/workflows/session-end.md" \
  && cat /tmp/answer-skills/kits/consulting/snippets/session-end-addendum.md >> "$W/.claude/workflows/session-end.md"
```

그다음 위의 `CLAUDE.md`·`commit-convention.md` 두 곳을 고친다.

## 적용 후 확인

- `CLAUDE.md` 룰 표에 `plain-language.md` 줄이 한 번만 있다.
- `session-end.md`에 `## 비개발자 모드`가 한 번만 있다.
- 새 세션에서 "세션 종료"라고 말했을 때 중간에 "커밋할까요?"를 묻지 않고, 보고에 해시·브랜치명이 없다.

## 알아 둘 것

- 답변 끝에 뜨는 "커밋할까요?" 같은 버튼은 이 오버레이가 아니라 앱 설정이다. **Settings → Code**의 *Summary and next steps*를 사용자가 직접 끈다.
- 워크스페이스가 별도 키트에서 배포되는 구조라면, 배포 원본에도 같은 변경을 반영해야 다음 재배포 때 덮어써지지 않는다.
