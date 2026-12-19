# Security Policy

보안 취약점을 발견하셨다면 공개 이슈에 상세 재현 절차를 올리지 말고, 비공개 채널로 먼저 알려주시기 바랍니다.

## Supported Versions

현재 `main` 브랜치의 최신 커밋만 보안 패치 대상으로 유지합니다.

## Reporting a Vulnerability

1. GitHub의 **Security → Report a vulnerability** (Private Vulnerability Reporting) 기능을 통해 제보해 주세요.
2. 취약점 위치, 영향 범위, 최소 재현 방법(실제 개인정보·시크릿 제외)을 함께 적어주세요.
3. 접수 후 영업일 기준 가능한 한 빠르게 1차 확인 및 대응 일정을 안내해 드립니다.

## Contributor Security Checklist

- 커밋 전 API 키, 토큰, 비밀번호, 개인키, 인증서, `.env` 파일이 포함되지 않았는지 반드시 확인하세요.
- 개인 이메일, 사설 네트워크 주소, 내부 전용 설정 경로를 코드·문서·테스트에 넣지 마세요.
- 의도적으로 넣은 가짜 테스트 문자열은 즉시 식별 가능하도록 명백한 플레이스홀더(`example`, `dummy`)를 사용하세요.
