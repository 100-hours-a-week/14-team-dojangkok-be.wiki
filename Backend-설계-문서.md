# Backend 설계 문서

서비스의 백엔드 구조와 데이터베이스 설계를 정리한 문서입니다.  
ERD, 테이블 정의서, 그리고 설계 과정에서 나온 고민과 피드백을 함께 정리했습니다.

---

## Step 01. ERD 설계

### ERD 다이어그램
- https://www.erdcloud.com/d/E5L4uENGevkswngzW

전체 도메인 구조(회원, 매물, 채팅, 파일, 인증 등)를 한 눈에 보기 위한 다이어그램입니다.

---

### 테이블 정의서
- https://www.notion.so/2e2e61ce63b180178e3bd31d19b904f4

각 테이블의 역할, 컬럼, 인덱스, 제약 조건 등을 정리한 문서입니다.  

---

### 설계 범위

이번 ERD는 아래 도메인들을 중심으로 설계되었습니다.

- 회원 / 인증 (`Member`, `SocialAuth`, `WithdrawnMember`)
- 매물 (`PropertyPost`, `Bookmark`, `PropertyPostMedia`)
- 채팅 (`PropertyChatSession`, `PropertyChatMessage`, `MessageReadState`)
- 파일 (`MediaAsset` 및 연결 테이블)

---

### 설계 방향

설계에서 중점적으로 고려한 포인트는 다음과 같습니다.

- 탈퇴 회원이 있어도 서비스 자산 데이터는 유지
- 트래픽이 많은 조회(매물 목록, 채팅 메시지)에 대한 성능 고려
- 채팅/파일/인증 등 도메인이 늘어나도 구조를 크게 바꾸지 않아도 되는 확장성
- 운영, 감사, 정책 변경에 대응할 수 있는 상태 관리 구조

(해당 내용 수정 예정)

---

## Step 02. api 설계

### api 명세서
- https://docs.google.com/spreadsheets/d/14H-hoPCsGEKy-4K0nhEkgLBL4oSL4IBAlWwACiY8yKw/edit?usp=sharing

클라이언트(웹/앱)와 서버가 주고받는 요청/응답 규격을 표로 정리한 문서입니다.
각 API의 Method, URI, Request Body, Response(성공/실패), 에러 코드, 기능/시나리오를 포함하며, 
구현/테스트/협업 시 단일 기준(source of truth)으로 활용됩니다.

---

## Step 03. 기술 스택 선정

### 기술 스택 선정 문서
- https://www.notion.so/ADR-2e2e61ce63b180e5bb94fd756254330d?source=copy_link

프로젝트 요구사항과 기술적 판단을 바탕으로 언어, 프레임워크, 데이터베이스, 메시징, 인프라 등 전반적인 기술 스택을 선정한 근거를 정리한 문서입니다.
각 기술 항목에 대해 선정 대상, 적용 범위, 선택 이유(논리), 대안 기술과의 비교, 리스크 및 대응 방안을 포함합니다.

---

## Step 04. 도메인별 테크 스펙

### 도메인별 테크 스펙
- https://www.notion.so/2e8e61ce63b1808c82d0fa9dead0516f?source=copy_link

도메인별 테크 스펙 문서는 각 도메인의 요구사항과 기술적 판단을 바탕으로,
해당 도메인을 구성하는 API, 데이터 모델, 인증/인가, 트랜잭션, 비동기 처리, 보안 정책 등을 정리한 문서입니다.

---

## 기타 문서

아래는 설계 과정에서 진행한 PL 미팅을 통해 전달받은 피드백과, 이를 바탕으로 반영한 개선 사항을 정리한 문서입니다.

- PL 미팅 피드백 정리:  
  https://www.notion.so/PL-2e7e61ce63b180a9b781eb2bb33cf0c4?source=copy_link
