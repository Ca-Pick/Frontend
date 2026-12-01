# 🍰 Ca.pick (케이크 픽)

![Ca.pick 썸네일](./docs/images/thumbnail.png)

취향 태그로 원하는 디자인의 케이크를 쉽게 찾는 맞춤형 큐레이션 서비스입니다.

원하는 디자인의 케이크를 찾으려면 인스타그램 계정을 하나하나 뒤져봐야 하는 불편이 있었어요.
Ca.pick은 질문과 취향 태그를 고르면 그에 맞는 케이크와 가게를 추천하고, 가게 위치까지 지도로 보여줘요.

- SWYP 웹 14기 8팀
- 진행 기간: 2026.06 ~ 2026.07

> ℹ️ 현재 백엔드 서버 운영이 종료되어 서비스에 접속해도 데이터가 표시되지 않아요.
> 아래 [주요 기능](#주요-기능)의 데모 GIF로 실제 동작을 확인할 수 있어요.

<br>

## 목차

1. [사용자 흐름](#사용자-흐름)
2. [주요 기능](#주요-기능)
3. [기술 스택](#기술-스택)
4. [폴더 구조](#폴더-구조)
5. [실행 방법](#실행-방법)
6. [트러블슈팅](#트러블슈팅)
7. [팀원](#팀원)
8. [개발 컨벤션](#개발-컨벤션)

<br>

## 사용자 흐름

```mermaid
flowchart TD
    Home["홈<br/>가게 큐레이션"] --> Question["취향 질문<br/>지역 → 대상·형태 → 색감·분위기 → 장식"]
    Question --> Result["추천 결과<br/>태그 기반 검색"]
    Result --> Detail["케이크 상세<br/>가게 정보·지도"]
    Detail --> Like["좋아요"]
    Like -- 비로그인 --> Login["소셜 로그인"]
    Login -. 로그인 후 원래 화면으로 복귀 .-> Like
    Like --> Saved["저장함<br/>모아보기·필터"]
    Home -. 카드 상세 바텀시트 .-> Like
```

<br>

## 주요 기능

### 1. 홈 / 추천 큐레이션

![홈 데모](./docs/videos/home.gif)

- 홈 화면에서 케이크 가게 큐레이션 노출
- 인스타그램 임베드로 가게 소개 콘텐츠 확인
- 카드 상세 바텀시트에서 정보 확인 및 좋아요
- 하단 탭 내비게이션, 캐러셀 인디케이터

### 2. 취향 기반 케이크 추천 / 지도 기반 위치 확인

![추천/지도 데모](./docs/videos/order.gif)

- 질문(Chip) 선택으로 취향 파악
- 태그 검색으로 원하는 케이크 스타일 탐색
- 단계별(Step) 흐름으로 추천 결과 확인
- Kakao Maps SDK로 케이크 가게 위치 표시
- 검색 결과 없음 상태 처리

### 3. 좋아요 / 저장

![좋아요/저장 데모](./docs/videos/saved.gif)

- 하트 토글로 관심 있는 케이크/가게 저장
- 저장 목록 페이지에서 모아보기 및 필터링
- 저장 항목이 없을 때 안내 화면 제공

### 4. 로그인 / 인증 / 마이페이지

![로그인/마이페이지 데모](./docs/videos/mypage.gif)

- 로그인 폼을 통한 인증
- 로그인이 필요한 페이지 접근 시 리다이렉트 처리
- 인증된 사용자만 접근 가능한 라우트 보호
- 프로필 정보 확인
- 이용약관 및 개인정보처리방침 열람

<br>

## 기술 스택

**Core**
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)

**UI**
![MUI](https://img.shields.io/badge/MUI-9-007FFF?logo=mui&logoColor=white)
![Emotion](https://img.shields.io/badge/Emotion-11-DB7093?logo=css3&logoColor=white)
![Pretendard](https://img.shields.io/badge/Pretendard-Font-000000)

**서버 상태 / 데이터**
![React Query](https://img.shields.io/badge/TanStack%20Query-5-FF4154?logo=reactquery&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1-5A29E4?logo=axios&logoColor=white)

**기타**
![React Router](https://img.shields.io/badge/React%20Router-7-CA4245?logo=reactrouter&logoColor=white)
![Kakao Maps SDK](https://img.shields.io/badge/Kakao%20Maps-SDK-FFCD00?logo=kakaotalk&logoColor=black)

**Deploy**
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

- **TanStack Query**: 추천·검색·상세·저장 목록을 쿼리 단위로 캐싱하고, 좋아요 상태를 여러 화면의 캐시에 함께 반영
- **MUI + Emotion**: 공통 컴포넌트와 `theme.palette` 기반 테마로 화면 간 디자인 일관성 유지
- **Kakao Maps SDK**: 추천 결과의 케이크 가게 위치를 지도에 표시

<br>

## 폴더 구조

```
src/
├── api/                # API 요청 및 서비스 로직
├── assets/             # 이미지, 아이콘 등 정적 리소스
├── components/         # 공통 컴포넌트 (BottomTabNavigation, KakaoMap, HeartToggle 등)
├── constants/          # 상수 값
├── hooks/               # 커스텀 훅 (queries 포함)
├── pages/
│   ├── Home/            # 홈 (추천 큐레이션)
│   ├── Login/            # 로그인
│   ├── MyPage/           # 마이페이지 (약관, 개인정보처리방침 포함)
│   ├── OrderCreate/       # 취향 기반 추천 플로우
│   └── Saved/             # 저장(좋아요) 목록
├── theme/               # MUI 테마 설정
├── types/                # 공통 타입 정의
└── utils/                # 유틸 함수
```

<br>

## 실행 방법

> 데이터는 모두 백엔드 API에서 받아오기 때문에, 화면에 데이터를 표시하려면 백엔드 서버가 실행 중이어야 해요.

### 1. 의존성 설치

```bash
npm install
```

### 2. 환경변수 설정

`.env.example`을 복사해 `.env.local`을 만들고 값을 채워주세요.

```bash
cp .env.example .env.local
```

| 변수 | 설명 | 예시 |
|---|---|---|
| `VITE_API_BASE_URL` | 백엔드 API 주소 | `http://localhost:8080/api` |
| `VITE_API_TIMEOUT` | API 요청 타임아웃(ms) | `10000` |
| `VITE_OAUTH_BASE_URL` | 소셜 로그인(OAuth) 서버 주소 | `http://localhost:8080` |
| `VITE_KAKAO_MAP_KEY` | 카카오맵 JavaScript 키 ([Kakao Developers](https://developers.kakao.com) > 앱 설정 > 앱 키) | - |

### 3. 실행

```bash
npm run dev       # 개발 서버 실행
npm run build     # 프로덕션 빌드
npm run preview   # 빌드 결과 미리보기
npm run lint      # 린트
```

<br>

## 트러블슈팅

### 소셜 로그인 후 원래 보던 화면으로 돌아오지 않는 문제

- **문제**: 소셜 로그인은 항상 사이트 루트(`/`)로만 돌아와서, 상세 화면에서 좋아요를 누르다 로그인하면 보던 화면과 누르려던 좋아요가 사라졌어요.
- **해결**: 로그인 전에 목적지 URL과 대기 중인 좋아요 동작을 `localStorage`에 저장하고, 로그인 후 `LoginRedirectGate`가 서버에서 로그인 여부를 확인한 뒤에만 좋아요를 반영하고 원래 화면으로 이동시키도록 했어요.
- 이동 전에 히스토리를 `/`로 확정해, 뒤로가기 시 만료된 OAuth 인증 페이지로 튕기지 않도록 했어요.

### 화면마다 좋아요 상태가 다르게 보이는 문제

- **문제**: 로그아웃 후에도 하트가 채워진 채로 남거나, 저장함에서 예전에 저장한 항목의 하트가 비어 보였어요. 저장 목록 캐시를 좋아요 동작마다 부분적으로만 채우고 있었고, 로그아웃 시에는 저장 목록 캐시만 지웠기 때문이에요.
- **해결**: 로그인 상태일 때 전체 저장 목록을 한 번 받아오도록 바꾸고, 로그아웃 시 좋아요 정보가 담긴 추천·검색·상세 캐시까지 함께 지우도록 했어요.

<br>

## 팀원

| 이름 | 역할 | 담당 |
|---|---|---|
| [@tjgus2](https://github.com/tjgus2) | Frontend | |

<br>

## 개발 컨벤션

자세한 코드/컴포넌트 컨벤션은 [DEVELOPMENT_GUIDELINES.md](./DEVELOPMENT_GUIDELINES.md) 문서를 참고해주세요.

- 페이지는 섹션 단위 컴포넌트로 분해
- 가능한 모든 곳에 MUI 컴포넌트 사용
- 컬러는 하드코딩 없이 `theme.palette` 값 사용
- `sx` prop 최소화
