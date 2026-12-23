# 안녕하세요, 정성오입니다

충북대학교 소프트웨어학부에서 공부하며 백엔드 개발자를 준비하고 있습니다. 배운 것은 직접 만들어 보고, 만들면서 아쉬웠던 점은 다음 프로젝트에서 고칩니다.

## 프로젝트

### [차곡](https://github.com/woowangthon/WOOWANGTHON_TEAM_12_ETC)

쌓아 둔 기록에서 경험을 뽑아 지원서에 쓰게 해 주는 서비스입니다. 교내 해커톤 2026 AI 우왕톤에서 소프트웨어학 최우수상을 받았습니다. 5명 중 팀장으로 기획을 맡고, AI 서버와 백엔드의 주요 기능을 만들었습니다.

- 경험을 잘못 고쳐도 되돌릴 수 있게 수정 이력을 남겼습니다. 본문과 이력은 한 트랜잭션으로 저장합니다.
- 분석에 수십 초가 걸려 요청과 분리했습니다. 도중에 서버가 꺼진 작업은 다시 켜질 때 실패로 바꿔 재시도하게 했습니다.
- AI가 붙인 근거가 원본에 정말 있는지는 코드로 대조합니다.

Java 25, Spring Boot 4, JPA, PostgreSQL, FastAPI

[서비스](https://app-woowang.miroda.live) | [문서](https://github.com/woowangthon/WOOWANGTHON_TEAM_12_ETC) | [백엔드](https://github.com/woowangthon/WOOWANGTHON_TEAM_12_BE) | [AI 서버](https://github.com/woowangthon/WOOWANGTHON_TEAM_12_AI) | [프론트엔드](https://github.com/woowangthon/WOOWANGTHON_TEAM_12_FE)

### [RecipeMate](https://github.com/person3113/recipemate)

레시피를 보고 재료를 같이 사는 공동구매 서비스입니다. 5명 중 팀장으로 기획과 백엔드를 맡았습니다.

- 쿼리 로그를 보다가 댓글마다 작성자와 좋아요 수를 따로 조회하는 N+1 문제를 찾았습니다. 묶어서 한 번에 가져오게 바꿨습니다.
- 수업이 끝난 뒤 AWS EC2와 RDS에 직접 배포해 봤습니다. 지금은 내려 두었습니다.

Java, Spring Boot, JPA, PostgreSQL, Thymeleaf

### [이어봄](https://github.com/ieobom-team/ieobom)

주간보호센터 직원의 업무 인수인계 서비스입니다. 멋쟁이사자처럼 대학 14기 중앙 해커톤에서 만들었습니다. 6명 중 팀장으로 기획과 백엔드를 맡았습니다.

- 여러 직원이 같은 업무를 동시에 눌러도 한 명만 맡게 했습니다. 담당자가 비어 있을 때만 바뀌는 UPDATE 한 문장을 쓰고, 동시에 요청하는 테스트로 확인했습니다.

Java, Spring Boot, JPA, MySQL, Flyway

### [추천 서비스 부하 실험](https://github.com/person3113/cbnu-frontier-rag-finops)

혼자 한 한 학기 과제입니다. 직접 만든 큐와 Kafka를 같은 조건에서 비교하고 결과를 리포트로 남겼습니다.

## 개발할 때

코드는 주로 Claude Code와 Codex로 씁니다. 무엇을 왜 만들지와 지킬 기준은 제가 정하고, 테스트와 실제 실행으로 결과를 확인합니다.
