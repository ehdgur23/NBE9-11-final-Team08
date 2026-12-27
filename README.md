# PlayLearn

PlayLearn은 강의를 구매해 수강하고, 스터디에서 학습 기록을 공유하며 AI 피드백을 받을 수 있는 **온라인 교육 플랫폼**입니다.

2026 프로그래머스 데브코스 백엔드 최종 팀 프로젝트 · [팀 저장소](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08) · [ehdgur23의 기여 내역](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pulls?q=is%3Apr+is%3Amerged+author%3Aehdgur23)

## 담당 영역 · 장바구니부터 수강권 발급까지

저는 [장바구니](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/45)와 [주문](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/70) API를 개발하고, 결제 화면에 [토스페이먼츠](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/320)와 [NICEPAY](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/416)를 연동했습니다. 두 결제사의 테스트 환경에서 결제 승인 후 수강권이 자동으로 발급되는지 확인했습니다.

| 상황 | 처리 방식 | 관련 PR |
| --- | --- | --- |
| 결제 버튼을 여러 번 누름 | 주문별로 동시 요청을 제어하고, 같은 요청이 다시 오면 기존 결제 결과를 반환합니다. | [중복 요청 방지](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/281) |
| 승인 도중 연결이 끊김 | 결제 결과가 불분명하면 재결제를 막고, 결제사의 승인 내역을 다시 조회해 주문 상태를 갱신합니다. | [결제 결과 복구](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/287) |
| 결제 후 수강권 발급 실패 | 결제 성공과 발급 요청을 함께 저장해 두었다가 수강권 발급만 다시 시도합니다. | [수강권 자동 발급](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/373) |

강의별로 반복하던 [수강권 중복 검사](https://github.com/prgrms-be-devcourse/NBE9-11-final-Team08/pull/214)도 개선했습니다. 이제는 여러 강의를 한 번에 주문해도 보유한 수강권을 한 번만 조회합니다.

[결제 화면 코드](frontend/components/checkout/checkout-view.tsx) · [결제 처리 테스트](backend/src/test/java/com/team08/backend/domain/payment/service/PaymentTransactionServiceTest.java) · [수강권 발급 테스트](backend/src/test/java/com/team08/backend/domain/payment/outbox/PaymentSuccessOutboxTransactionServiceTest.java)

## 주요 기능

- **강의 탐색과 수강** — 카테고리와 키워드로 강의를 찾고, 강의별 진도를 확인하거나 마지막으로 본 강의를 이어서 학습합니다.
- **스터디** — 학습 기록을 작성하고, 멤버들이 새로 올린 글이나 수강 현황을 실시간 피드에서 확인합니다.
- **AI 피드백** — 스터디에 작성한 글을 바탕으로 잘한 점과 보완할 점을 짚고 다음 학습 활동을 제안합니다.

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| [백엔드](backend/build.gradle.kts) | Java 17, Spring Boot, Spring Data JPA, Spring Security, Spring AI |
| [프론트엔드](frontend/package.json) | Next.js, React, TypeScript, Tailwind CSS |
| [데이터베이스와 캐시](infra/compose/compose.yaml) | MySQL, Redis |
| [배포](.github/workflows/backend-image.yml) | Docker Compose, GitHub Actions, AWS EC2, Nginx, Terraform |

## 실행 및 배포

<details>
<summary><strong>로컬에서 실행하기</strong> · Docker Compose와 Node.js</summary>

Docker Compose와 Node.js, npm을 준비하고 저장소 루트에서 Bash로 실행합니다. 환경 파일이 이미 있다면 복사 단계를 건너뜁니다.

**1. 환경 파일 준비**

```bash
cp infra/compose/.env.example infra/compose/.env
cp frontend/.env.example frontend/.env.local
```

- `infra/compose/.env`의 `change-me` 예시 값을 개발용으로 교체합니다. `JWT_SECRET`은 32바이트 이상으로 설정합니다.
- 예시 강좌와 스터디를 보려면 비어 있는 개발용 DB에서 처음 실행할 때 `APP_DATA_INIT_MODE=simple`을 추가합니다.
- `frontend/.env.local`의 `NEXT_PUBLIC_API_BASE_URL` 기본값은 `http://localhost:8080`입니다. 백엔드 포트를 바꾸면 이 주소도 맞춥니다.

**2. 백엔드와 데이터베이스 실행**

```bash
docker compose --env-file infra/compose/.env -f infra/compose/compose.yaml up --build -d
docker compose --env-file infra/compose/.env -f infra/compose/compose.yaml ps
curl http://localhost:8080/actuator/health
```

MySQL과 Redis는 Compose 내부 네트워크에서 실행됩니다. 백엔드가 기동하면 상태 확인 요청에 `UP`이 표시됩니다.

**3. 프론트엔드 실행**

```bash
cd frontend
npm ci
npm run dev
```

[로컬 화면](http://localhost:3000)에서 강의를 선택하고 **Mock 결제**로 주문과 수강권 발급을 확인할 수 있습니다. 결제사 테스트 창을 사용하려면 각 사의 테스트 키를 설정해야 합니다. [개발 환경](backend/src/main/resources/application-dev.yaml)에서는 AI 피드백에 모의 응답을 사용합니다.

</details>

<details>
<summary><strong>AWS EC2 배포하기</strong> · Terraform, HTTPS, 블루·그린 배포</summary>

**인프라 준비**

AWS 자격 증명, Terraform 1.7 이상, SSH 키 쌍, 도메인, GHCR에 공개한 백엔드 이미지가 필요합니다. 다음 명령은 비용이 발생하는 AWS 리소스를 생성합니다.

```bash
cd infra/terraform
cp terraform.tfvars.example terraform.tfvars
# terraform.tfvars에서 admin_cidr, admin_cidr2, public_key_path 설정
terraform init
terraform apply
cd ../..
```

기본 구성은 EC2 `t3.medium` 한 대에서 Nginx, Certbot, MySQL, Redis와 Spring Boot 컨테이너 두 개를 실행합니다. 외부에서는 SSH와 HTTP, HTTPS 포트로만 접근합니다. Terraform 상태 파일과 운영 환경 파일은 저장소에 커밋하지 않습니다.

**첫 배포와 HTTPS 설정**

1. API 도메인의 DNS A 레코드를 Terraform 출력값 `server_elastic_ip`로 지정합니다.
2. 아래 명령의 자리표시자를 실제 값으로 바꿔 저장소 루트에서 실행합니다. 처음에는 서버에 `/opt/team08/compose/.env`를 생성한 뒤 중단합니다.

   ```bash
   ./infra/scripts/deploy-bluegreen.sh <server-elastic-ip> <ssh-private-key> <image-tag>
   ```

3. 서버의 `.env`에 운영용 접속 정보와 `BACKEND_IMAGE`, `DOMAIN`, `CERTBOT_EMAIL`, `IS_COOKIE_SECURE=true`를 설정합니다. 최초 `BACKEND_UPSTREAM`은 `backend-blue:8080`입니다. 위 배포 명령을 다시 실행합니다.
4. DNS 전파가 끝나면 서버에서 최초 인증서를 발급합니다. 아래 스크립트는 하루 두 번 인증서 갱신 여부를 확인하는 작업도 등록합니다.

   ```bash
   ssh -i <ssh-private-key> ubuntu@<server-elastic-ip>
   cd /opt/team08
   ./scripts/bootstrap-https.sh
   ```

**이후 배포**

새 이미지 태그로 같은 [배포 스크립트](infra/scripts/deploy-bluegreen.sh)를 실행합니다. 서버 내부의 블루(`8081`)와 그린(`8082`) 중 현재 트래픽을 받지 않는 컨테이너를 먼저 시작합니다. `/actuator/health` 확인에 성공하면 배포 스크립트가 Nginx의 연결 대상을 새 컨테이너로 전환하고 현재 활성화된 컨테이너를 기록합니다.

팀의 [Backend Image](.github/workflows/backend-image.yml) 워크플로는 `main` 브랜치에서만 실행됩니다. GitHub Actions로 배포할 때는 저장소 시크릿 `PROD_APP_PUBLIC_IP`, `PROD_SSH_PRIVATE_KEY`를 설정하고 `deploy=true`를 선택합니다. 이 포크의 `dev` 브랜치에서는 해당 작업을 건너뜁니다.

</details>
