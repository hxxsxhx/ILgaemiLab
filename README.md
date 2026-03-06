# 일개미랩 (ILgaemiLab) - 외국인 한국어 학습 플랫폼

AI 기반 인터랙티브 한국어 학습 플랫폼

## 프로젝트 소개

일개미랩은 외국인 한국어 학습자를 위한 맞춤형 학습 플랫폼으로, 다음과 같은 기능을 제공합니다:

- **레벨 테스트**: 초급 / 중급 / 고급 수준 진단 후 개인 맞춤 학습 경로 제공
- **학습 게임 6종**: 빙고, 십자말풀이, 초성 게임, 맞춤법 퀴즈, 타이핑 게임, 끝말잇기 등 게임 기반 한국어 학습
- **AI 말하기 연습**: RTZR STT 음성 인식 + OpenAI 기반 대화 평가 및 발음 교정
- **개미 캐릭터 육성**: 학습 활동에 따라 성장하는 나만의 개미 캐릭터 시스템

## 기술 스택

### Frontend
- Vue 3
- Vue Router
- Pinia
- Vuetify 3
- Vue i18n
- Tailwind CSS
- GSAP
- Axios

### Backend
- Node.js
- Express.js
- Sequelize ORM
- MySQL
- WebSocket (ws)
- OpenAI API
- RTZR STT API
- 국립국어원 표준국어대사전 API
- Unsplash API

## 환경 설정 및 실행 방법

### 1. 사전 준비

다음 프로그램들이 설치되어 있어야 합니다:
- Node.js (v18 이상)
- MySQL (v8 이상)
- npm 또는 yarn

### 2. 저장소 클론

```bash
git clone https://github.com/hxxsxhx/ILgaemiLab.git
cd ILgaemiLab
```

### 3. 데이터베이스 설정

MySQL에서 데이터베이스를 생성합니다:

```sql
CREATE DATABASE ilgaemin CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

또는 제공된 스크립트를 사용합니다:

```bash
mysql -u root -p < server/scripts/create-database.sql
```

### 4. Backend 설정

#### 4.1 의존성 설치

```bash
cd server
npm install
```

#### 4.2 환경 변수 설정

`server/.env.sample` 파일을 복사하여 `.env` 파일을 생성합니다:

```bash
cp .env.sample .env
```

`.env` 파일을 열어 다음 항목들을 설정합니다:

```env
PORT=3031

# 데이터베이스
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=ilgaemin

# RTZR STT API (음성 인식)
# https://console.rtzr.ai 에서 발급
RTZR_CLIENT_ID=your_rtzr_client_id_here
RTZR_SECRET_KEY=your_rtzr_secret_key_here

# OpenAI API (끝말잇기 AI 상대, AI 말하기 평가)
# https://platform.openai.com/account/api-keys 에서 발급
OPENAI_API_KEY=your_openai_api_key_here

# 국립국어원 표준국어대사전 Open API (초성 게임 / 끝말잇기 단어 검증)
# https://opendict.korean.go.kr/service/openApiInfo 에서 발급
KOREAN_DICT_API_KEY=your_korean_dict_api_key_here

# Unsplash API (빙고 게임 단어 이미지 검색)
# https://unsplash.com/developers 에서 발급
UNSPLASH_ACCESS_KEY=your_unsplash_access_key_here
```

#### 4.3 데이터베이스 초기화 및 시드 데이터 삽입

```bash
npm run setup:db
npm run seed
npm run seed:leveltest
```

#### 4.4 Backend 서버 실행

```bash
npm run dev
```

서버가 http://localhost:3031 에서 실행됩니다.

### 5. Frontend 설정

새 터미널을 열어 client 디렉토리로 이동합니다:

```bash
cd client
npm install
```

`client/` 폴더에 `.env` 파일을 생성합니다:

```env
# 백엔드 서버 주소
VITE_API_URL=http://localhost:3031

# WebSocket 서버 주소 (AI 말하기 연습 기능)
VITE_WS_URL=ws://localhost:3031
```

```bash
npm run dev
```

프론트엔드가 http://localhost:5173 에서 실행됩니다.

## API 키 발급 방법

### RTZR STT API (음성 인식)
1. https://console.rtzr.ai 접속
2. 회원가입 후 로그인
3. 새 애플리케이션 생성
4. `Client ID`와 `Secret Key`를 복사하여 `.env` 파일에 입력

### OpenAI API
1. https://platform.openai.com/account/api-keys 접속
2. "Create new secret key" 클릭
3. 생성된 키를 복사하여 `.env` 파일에 입력

### 국립국어원 표준국어대사전 Open API
1. https://opendict.korean.go.kr/service/openApiInfo 접속
2. 회원가입 후 API 이용 신청
3. 발급된 인증키를 복사하여 `.env` 파일에 입력

### Unsplash API
1. https://unsplash.com/developers 접속
2. "Your apps" → "New Application" 클릭
3. 생성된 `Access Key`를 복사하여 `.env` 파일에 입력

## 주요 기능

### 1. 레벨 테스트
- 초급 / 중급 / 고급 3단계 수준 진단
- 듣기, 어휘, 문법 유형별 문제 출제
- 테스트 결과에 따른 맞춤 학습 경로 안내

### 2. 단계별 학습
- 레벨별 표현 학습 및 예문 확인
- 학습 완료 후 최종 평가 및 오답 복습

### 3. 학습 게임 6종
- **빙고**: Unsplash 이미지 기반 단어 빙고 게임
- **십자말풀이**: 한국어 어휘 십자말풀이
- **초성 게임**: 초성 힌트로 단어 맞추기 (국립국어원 API 연동)
- **맞춤법 퀴즈**: 자주 틀리는 맞춤법 학습
- **타이핑 게임**: 한국어 타이핑 속도 및 정확도 향상
- **끝말잇기**: OpenAI 기반 AI 상대와 끝말잇기 대결

### 4. AI 말하기 연습
- RTZR STT API를 통한 실시간 음성 인식
- OpenAI 기반 대화 상대 및 발음 평가
- 직업별 시나리오 대화 연습

### 5. 오답 노트
- 학습 및 게임 중 틀린 문제 자동 저장
- 오답 모아보기 및 재학습

### 6. 개미 캐릭터 육성
- 학습 활동 참여에 따라 성장하는 개미 캐릭터
- 캐릭터 커스터마이징 (색상, 장식)

### 7. 마이페이지
- 프로필 및 아바타 관리
- 학습 통계 및 활동 기록 확인
- 오답 노트 및 학습 히스토리 조회

## 지원 언어

한국어, 영어 (UI 언어 전환 지원)

## 라이선스

이 프로젝트는 개인 포트폴리오 프로젝트입니다.

## 문의

프로젝트에 대한 문의사항이나 버그 리포트는 Issues 탭을 이용해주세요.
