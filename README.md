# 바둑 리그전 클라우드 매니저

여러 명의 참가자가 시즌별로 풀리그 바둑 대회를 운영할 수 있는 웹 프로그램입니다.
선수 등록, 자동 대진표 생성, 경기 결과 입력, 실시간 순위 확인과 카카오톡 공유용 텍스트 복사 기능을 제공합니다.

## 주요 기능

- 월별 시즌 추가 및 전환
- 참가 선수 등록과 삭제
- 풀리그(Round-Robin) 방식의 대진표 자동 생성
- 라운드별 경기 진행 및 승·패·무승부 기록
- 승수, 승률을 기준으로 실시간 순위 계산
- Firebase Realtime Database를 통한 여러 기기 간 실시간 데이터 동기화
- 카카오톡에 붙여넣기 좋은 참가자 현황 텍스트 복사
- 모바일과 데스크톱에서 사용할 수 있는 반응형 화면

## 사용 방법

1. 브라우저로 `index.html`을 엽니다.
2. 상단에서 시즌을 선택하거나 `월 추가` 버튼으로 새 시즌을 생성합니다.
3. `선수 명단` 탭에서 참가자를 등록합니다.
4. 선수는 최소 3명 이상 등록해야 대진표를 생성할 수 있습니다.
5. `대진표 및 결과` 탭에서 `대진표 자동 생성/재설정`을 누릅니다.
6. 각 경기의 `선수 승`, `무승부` 버튼으로 결과를 기록합니다.
7. `실시간 순위` 탭에서 승수와 승률을 확인합니다.

대진표는 선수 명단이 변경되면 초기화됩니다.

## 기술 구성

- HTML5
- Tailwind CSS CDN
- JavaScript ES Modules
- Firebase Realtime Database

Tailwind CSS와 Firebase SDK는 CDN을 통해 로드됩니다.

## 실행 환경

별도의 빌드 과정 없이 정적 웹 서버 또는 브라우저에서 실행할 수 있습니다.

예를 들어 Visual Studio Code의 Live Server 확장을 사용하면 로컬 웹 서버로 실행할 수 있습니다.

> 인터넷 연결이 필요하며, Firebase 연결에 실패할 경우 화면에 로컬 모드 상태가 표시됩니다.

## Firebase 설정

현재 `index.html`의 Firebase 설정은 공개 테스트용 기본 설정을 사용하며, 기본 데이터베이스 주소는 다음과 같습니다.

```javascript
const firebaseConfig = {
    databaseURL: "https://baduk-league-default-rtdb.firebaseio.com/"
};
```

실제 운영 시에는 Firebase 콘솔에서 본인 프로젝트를 생성하고 `databaseURL`을 변경한 뒤 사용하세요.
Firebase Realtime Database의 읽기 및 쓰기 규칙도 서비스 목적에 맞게 별도로 설정해야 합니다.

## 파일 구성

- `index.html`: 화면 구성과 선수, 대진표, 순위 계산 및 Firebase 연동 로직
- `README.md`: 프로그램 설명 및 사용 안내