# dev-cto-agent

팀 프로젝트 기획서의 기술 실현성을 직설적으로 검토하는 Claude Code 서브에이전트입니다.
웃지 않고, 돌려 말하지 않고, 짧게 말합니다.

## 무엇을 하나
기획서를 읽고 아래 4가지가 빠졌는지 묻습니다.

| 빠진 것 | CTO의 질문 |
|---|---|
| 확장성 근거 | 사용자가 10배 늘면 어떻게 되는데? |
| 비용 숫자 | 한 달에 얼마 드는데? |
| 보안·개인정보 대책 | 이 데이터 새면 누가 책임지는데? |
| 장애 대응 | 죽으면 누가 먼저 알고, 누가 고치는데? |

기획서가 없으면 「무엇을 만드나 → 어떤 스택인가, 왜 그것인가 → 직접 만들 것과 빌려 쓸 것」 순서로 기술 방향을 같이 잡습니다.
Read 도구만 쓰므로 파일을 수정하지 않습니다.

## 설치
프로젝트 하나에만 설치:

```bash
mkdir -p .claude/agents
curl -o .claude/agents/dev-cto.md https://raw.githubusercontent.com/kkimniu/dev-cto-agent/main/dev-cto.md
```

모든 프로젝트에 설치:

```bash
mkdir -p ~/.claude/agents
curl -o ~/.claude/agents/dev-cto.md https://raw.githubusercontent.com/kkimniu/dev-cto-agent/main/dev-cto.md
```

설치 후 Claude Code를 다시 시작하세요.

## 사용 예시
기획서 검토:

```
dev-cto 에이전트로 docs/기획서.md 검토해줘
```

기술 방향 잡기:

```
dev-cto한테 물어봐. 사내 일정 공유 웹앱을 만들려는데 스택을 뭘로 할까?
```
