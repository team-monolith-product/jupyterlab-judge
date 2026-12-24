[team-monolith:begin]: #

주석은 작성하지 않는다.

보안 검사는 작업과 검증을 마친 뒤 PR당 한 번만 요청한다.

### 커밋 메세지

커밋 메세지의 상세에 해당 작업을 유발시킨 인간의 프롬프트 원문을 그대로 작성한다
이는 해당 자산의 권위를 파악하기 위해 매우 중요한 절차이다.

예:

```
Change .ai file anchor point definition

Human Prompt: 모든 ai 파일이 중앙을 기준점으로 삼도록 통일해줘.
```

[team-monolith:end]: #

# AGENTS.md — jupyterlab-judge

Working guide for AI agents and developers. This document holds only the
discipline that code cannot express. For everything else:

- What this extension is, how to build and test it: [README.md](README.md)
- Integration tests (Galata): [ui-tests/README.md](ui-tests/README.md)
- Releasing: [RELEASE.md](RELEASE.md)

## Extension points

- `IProblemProvider` is meant to be provided by the embedding application;
  the bundled `HardCodedProblemProvider` is a fallback used for standalone
  development and Galata tests.

## Versioning discipline

- `@jupyterlab/*` packages are federated singletons: pin dependencies and
  resolutions to the matrix measured from the target lab version's monorepo
  tag — never guess sub-package versions.

## Verification

We verify with tsc, eslint, prettier, stylelint, jest, pytest, and Galata;
GitHub Actions runs all of them on every PR. Locally you can run the same
checks scoped down (`jlpm build:check`, `jlpm lint:check`, `jlpm test`).
After opening or updating a PR, ensure every GitHub Action succeeds.

## Language

Write everything — comments, commits, PRs — in English.
