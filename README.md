# 🍚 집밥PICK [![Backend CI](https://github.com/hyeseon1020/zipbob_back/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/hyeseon1020/zipbob_back/actions/workflows/backend-ci.yml)

> 고민은 짧게, 집밥은 맛있게.

<p align="center">
  <img src="assets/images/logo/zipbob_pick_logo.png" alt="집밥PICK 로고" width="220" />
</p>

오늘 뭐 먹을지 고민될 때 메뉴를 추천받고 레시피를 볼 수 있는 앱입니다. <br>
Flutter 앱에서는 메뉴를 찾고 즐겨찾기에 담을 수 있고, <br>
관리자 웹에서는 새 메뉴를 올리고 레시피와 이미지를 수정할 수 있습니다.

[웹 체험](https://zipbob-web.vercel.app/) · [포트폴리오](https://dongin-portfolio.vercel.app/#zipbob) · [백엔드 저장소](https://github.com/hyeseon1020/zipbob_back) · [ERD](https://www.erdcloud.com/d/3aFinoeCdppLGQ8Na)

[주요 기능](#-주요-기능) · [담당 핵심 파트](#-담당-핵심-파트) · [기술 스택 및 배포](#-기술-스택-및-배포) · [문제 → 해결 → 검증](#-문제--해결--검증) · [테스트 및 CI](#-테스트-및-ci) · [로컬 실행](#-로컬-실행)

<br>

### 📌 주요 기능

#### 메뉴 탐색 흐름

```mermaid
flowchart LR
    HOME["홈"] --> SEARCH["메뉴 검색"]
    HOME --> PICK["무작위·조건 추천"]
    SEARCH --> RECIPE["레시피 상세"]
    PICK --> RECIPE
    RECIPE -->|"로그인 회원"| FAVORITE["즐겨찾기 등록"]
    RECIPE -->|"로그인 회원"| HISTORY["최근 본 레시피 자동 기록"]
```

<table>
  <thead>
    <tr>
      <th width="145" align="center">사용자</th>
      <th width="654" align="left">주요 기능</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>비회원</strong></td>
      <td>메뉴명 검색·카테고리 필터, 무작위 추천<br>카테고리·음식 특징을 조합한 조건 추천, 레시피 상세</td>
    </tr>
    <tr>
      <td align="center"><strong>로그인 회원</strong></td>
      <td>이메일 인증·계정 복구, 내 정보 조회·닉네임 변경<br>즐겨찾기 등록·해제, 최근 본 레시피 5개</td>
    </tr>
    <tr>
      <td align="center"><strong>관리자</strong></td>
      <td>가입 추이·인기 메뉴 대시보드, 레시피 등록·수정과 이미지 업로드<br>카테고리·음식 특징 관리, 회원 검색</td>
    </tr>
  </tbody>
</table>

<br>

### 📌 담당 핵심 파트

> 회원 인증과 즐겨찾기 API를 만들고, 관리자 웹 개발과 Flutter 화면 연동을 맡았습니다. <br> 백엔드 테스트와 CI도 설정했습니다.

#### 담당 기능 간 연결

```mermaid
flowchart LR
    APP["Flutter 화면 연동"] --> AUTH["JWT·이메일 인증"]
    AUTH --> PERSONAL["즐겨찾기·최근 기록 API"]
    ADMIN["관리자 웹"] --> OPERATIONS["메뉴·이미지·공통코드 관리"]
    ADMIN --> DASH["운영 대시보드"]
    AUTH --> TEST["백엔드 자동 검증"]
    PERSONAL --> TEST
    OPERATIONS --> TEST
```

#### 1) 회원 인증

JWT로 로그인하고, Access Token이 만료되면 Refresh Token으로 갱신합니다. 로그아웃하면 서버에서 Refresh Token을 폐기합니다. <br>
가입할 때와 아이디를 찾거나 비밀번호를 재설정할 때 이메일로 본인을 확인합니다.

[Flutter 인증 처리](lib/services/auth_service.dart) · [Refresh Token 서비스](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/service/RefreshTokenService.java) · [이메일 인증 서비스](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/service/EmailVerificationService.java)

<br>

#### 2) 즐겨찾기·최근 본 레시피

즐겨찾기를 추가하거나 지우는 API와 최근 본 레시피를 불러오는 API를 만들었습니다. <br>
JWT에서 회원 ID를 확인해 본인 기록만 조회하고 바꿀 수 있게 했습니다. 최근 본 레시피는 회원마다 최신 5개만 남깁니다.

[Flutter 즐겨찾기 서비스](lib/services/like_service.dart) · [최근 본 레시피 서비스](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/service/RecentRecipeService.java)

<br>

#### 3) 관리자 기능

관리자 웹에서는 메뉴를 등록·수정하고 이미지를 교체할 수 있습니다. 카테고리와 음식 특징도 관리합니다. <br>
대시보드에는 가입 추이와 인기 메뉴를 표시했습니다.

[관리자 메뉴 서비스](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/admin/service/AdminMenuService.java) · [대시보드 서비스](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/admin/service/AdminDashboardService.java)

<br>

#### 4) Flutter 화면 연동·자동 검증

Flutter 주요 화면에서 Spring Boot API를 호출해 실제 메뉴와 회원 기록을 불러오도록 연결했습니다. <br>
JUnit·MockMvc·PostgreSQL 테스트를 작성하고, PR을 올리면 GitHub Actions에서 테스트와 빌드가 돌도록 설정했습니다.

[Flutter 홈 화면](lib/screens/home_screen.dart) · [GitHub Actions 워크플로](https://github.com/hyeseon1020/zipbob_back/blob/main/.github/workflows/backend-ci.yml)

<br>

### 📌 기술 스택 및 배포

<table>
  <thead>
    <tr>
      <th width="145" align="center">구분</th>
      <th width="485" align="left">기술</th>
      <th width="169" align="left">배포·실행 환경</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>프론트엔드</strong></td>
      <td>Flutter · Dart · Material 3<br><code>http</code> · <code>flutter_secure_storage</code></td>
      <td>Vercel · Flutter Web</td>
    </tr>
    <tr>
      <td align="center"><strong>백엔드·관리자 웹</strong></td>
      <td>Java 21 · Spring Boot 4.1.1<br>Spring Security · Spring Data JPA · Thymeleaf</td>
      <td>Render · Docker</td>
    </tr>
    <tr>
      <td align="center"><strong>데이터베이스</strong></td>
      <td>PostgreSQL</td>
      <td>Neon</td>
    </tr>
    <tr>
      <td align="center"><strong>테스트·CI</strong></td>
      <td>Gradle · JUnit 5 · Mockito · MockMvc</td>
      <td>GitHub Actions</td>
    </tr>
  </tbody>
</table>

#### 서비스 배포 흐름

```mermaid
flowchart TD
    USER["사용자 브라우저"] -->|"웹 화면 접속"| FRONT["Vercel · Flutter Web"]
    FRONT -->|"REST API 호출 · 회원 요청은 Bearer JWT"| BACK["Render · Spring Boot · Docker"]
    ADMIN["관리자 브라우저"] -->|"Thymeleaf 화면 · 세션 · CSRF"| BACK
    BACK -->|"회원·메뉴·레시피 데이터 조회·저장"| DB[("Neon · PostgreSQL")]
    BACK -->|"인증 메일 발송"| MAIL["Brevo SMTP"]
```

Spring Boot 서버 한 곳에서 앱 API와 관리자 웹을 함께 운영합니다. <br>
Spring Security 필터 체인을 나눠 앱 API는 JWT로, 관리자 웹은 세션과 `ADMIN` 권한으로 접근을 확인합니다. 

<br>

서버는 메뉴 이미지 파일을 지정된 디렉터리에 저장합니다. <br>
모바일 앱은 보안 저장소에 보관한 토큰으로 로그인 상태를 복원합니다. 웹은 토큰을 메모리에 두기 때문에 새로고침하면 다시 로그인해야 합니다.

<br>

### 📌 문제 → 해결 → 검증

#### 1) 동시 토큰 갱신과 이전 토큰 재사용

```mermaid
flowchart LR
    A["여러 API가 동시에 401 응답"] --> B["Flutter에서 갱신 요청 공유"]
    B --> C["서버에서 행 잠금 후 토큰 교체"]
    C --> D["검증 · 1건 성공, 1건 401"]
```

- **문제 상황** 토큰이 만료됐을 때 즐겨찾기와 최근 본 레시피를 같이 열면 두 요청 모두 `401`을 받을 수 있습니다. <br> 둘 다 재발급을 시도하면 서버에 같은 Refresh Token이 두 번 들어갑니다.
- **해결 코드** Flutter의 `AuthService._refresh()`는 진행 중인 재발급을 `_refreshing`에 두고 두 요청이 같은 결과를 기다리게 합니다. <br> 새 Access Token을 받으면 각자 원래 API를 한 번 다시 호출합니다. 서버는 `findByTokenHashForUpdate()`로 해당 토큰 행을 잠근 뒤, 같은 트랜잭션에서 기존 토큰을 지우고 새 토큰을 저장합니다.
- **검증** PostgreSQL에 같은 Refresh Token으로 재발급 요청 두 건을 동시에 보내는 테스트를 세 번 돌렸습니다. <br> 매번 한 건만 성공하고 나머지는 `401`을 받았습니다. 성공한 요청이 받은 새 토큰으로 다시 갱신하는 것도 확인했습니다.

[Flutter 인증 코드](lib/services/auth_service.dart) · [서버 토큰 처리](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/service/RefreshTokenService.java) · [동시 재발급 통합 테스트](https://github.com/hyeseon1020/zipbob_back/blob/main/src/integrationTest/java/com/zipbob/zipbob_backend/service/RefreshTokenConcurrencyIntegrationTest.java)

<br>

#### 2) 이미지 교체 중 DB와 파일의 불일치

```mermaid
flowchart LR
    A["새 이미지 저장 후 DB 변경"] --> B{"트랜잭션 결과"}
    B -->|"커밋"| C["기존 파일 정리"]
    B -->|"롤백"| D["새 파일 정리"]
    C --> E["검증 · DB 참조와 실제 파일 일치"]
    D --> E
```

- **문제 상황** 새 이미지를 디스크에 저장한 뒤 DB 업데이트에 실패하면 DB는 이전 이미지 정보를 가리킵니다. <br> 이때 기존 파일을 미리 지웠다면 화면에서 이미지가 깨지고, 새 파일은 연결된 메뉴 없이 남습니다.
- **해결 코드** `AdminMenuService`에서 새 이미지를 다른 이름으로 저장했습니다. <br> DB가 커밋되면 `afterCommit()`에서 기존 파일을 지웁니다. 롤백되면 `afterCompletion()`에서 새 파일을 지웁니다.
- **검증** 정상 교체에서는 커밋 전까지 기존 파일이 남아 있고, 커밋 후 지워지는지 확인했습니다. <br> 롤백 테스트에서는 새 파일을 저장하고 DB를 변경한 뒤 일부러 예외를 냈고, 기존 이미지 정보와 파일은 남고 새 파일만 지워지는지 확인했습니다.

[관리자 메뉴 서비스](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/admin/service/AdminMenuService.java) · [이미지 교체 통합 테스트](https://github.com/hyeseon1020/zipbob_back/blob/main/src/integrationTest/java/com/zipbob/zipbob_backend/admin/service/AdminMenuImageReplaceIntegrationTest.java) · [DB·파일 롤백 통합 테스트](https://github.com/hyeseon1020/zipbob_back/blob/main/src/integrationTest/java/com/zipbob/zipbob_backend/admin/service/AdminMenuRollbackIntegrationTest.java)

<br>

#### 3) 중복 즐겨찾기와 회원별 기록 격리

```mermaid
flowchart LR
    A["같은 회원이 같은 메뉴를 두 번 등록"] --> B["인증 정보에서 회원 ID 확인"]
    B --> C["회원·메뉴가 같으면 추가 저장 생략"]
    C --> D["검증 · 1건만 저장, 다른 회원 기록 유지"]
```

- **문제 상황** 같은 메뉴를 연달아 등록하면 같은 회원의 즐겨찾기가 두 번 저장될 수 있습니다. <br> 삭제할 때 메뉴 ID만 기준으로 삼으면 그 메뉴를 담은 다른 회원의 기록까지 지워질 수 있습니다.
- **해결 코드** `LikeController`가 로그인 정보에서 회원 ID를 가져옵니다. <br> `LikeRepository.insertIfAbsent()`는 `ON CONFLICT (user_id, menu_id) DO NOTHING`으로 이미 저장된 조합이면 건너뜁니다. <br> 조회와 삭제에도 회원 ID 조건을 넣었습니다.
- **검증** 같은 회원으로 같은 메뉴를 두 번 등록해도 DB에는 한 건만 남았습니다. <br> 두 회원이 같은 메뉴를 담은 뒤 한 명이 삭제했을 때, 다른 한 명의 기록은 그대로 남았습니다.

[즐겨찾기 컨트롤러](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/controller/LikeController.java) · [즐겨찾기 저장 쿼리](https://github.com/hyeseon1020/zipbob_back/blob/main/src/main/java/com/zipbob/zipbob_backend/repository/LikeRepository.java) · [즐겨찾기 통합 테스트](https://github.com/hyeseon1020/zipbob_back/blob/main/src/integrationTest/java/com/zipbob/zipbob_backend/repository/LikeRepositoryIntegrationTest.java)

<br>

### 📌 테스트 및 CI

#### 백엔드 GitHub Actions 흐름

```mermaid
flowchart LR
    TRIGGER["PR·main/dev push"] --> BUILD["Java 21 빌드·기본 테스트"]
    BUILD --> SCHEMA["PostgreSQL 18 스키마 적용"]
    SCHEMA --> INTEGRATION["통합 테스트"]
    INTEGRATION --> REPORT["테스트 리포트 보관"]
    BUILD -.->|"실패 시에도 보관"| REPORT
```

- **백엔드** JUnit·MockMvc로 인증과 HTTP 응답을 확인합니다. 토큰 동시 갱신과 DB 제약조건은 PostgreSQL 통합 테스트에서 확인합니다. <br>
  PR을 올리거나 `main`·`dev`에 푸시하면 GitHub Actions에서 Java 21로 빌드하고 기본 테스트와 PostgreSQL 18 통합 테스트를 돌립니다. <br> 테스트 결과는 실행 페이지에 남습니다. <br>
  [백엔드 CI 실행 이력](https://github.com/hyeseon1020/zipbob_back/actions/workflows/backend-ci.yml)
- **프론트** 정적 분석은 `flutter analyze`로 실행합니다. <br>
  `flutter test test/api_connection_test.dart`는 백엔드의 `GET /api/test`와 테스트 데이터가 필요합니다. [프론트 테스트 코드](test)

<br>

### 📌 로컬 실행

1. [백엔드 실행 안내](https://github.com/hyeseon1020/zipbob_back#-로컬-실행)에 따라 JDK 21, PostgreSQL, 초기 데이터를 준비하고 Spring Boot를 실행합니다. <br> 이메일 인증을 확인하려면 SMTP 설정도 필요합니다.
2. Dart SDK `^3.13.4`에 맞는 Flutter SDK를 준비하고 아래 명령을 실행합니다.

```bash
git clone https://github.com/WONDongin/zipbob_app.git
cd zipbob_app
flutter pub get
flutter run -d chrome --web-port 3000
```

Chrome은 `http://localhost:8080`, Android 에뮬레이터는 `http://10.0.2.2:8080`에 연결합니다. <br>
Chrome 실행 시 백엔드 CORS에 `http://localhost:3000`을 허용합니다. <br>
실제 기기에서 다른 주소로 연결할 때는 `--dart-define=API_BASE_URL=http://<개발-PC-IP>:8080`을 지정합니다. [API 주소 설정](lib/config/api_config.dart)
