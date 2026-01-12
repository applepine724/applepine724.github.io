# 음악 달력 앱

매일매일 듣는 음악을 기록할 수 있는 달력 형식의 웹 애플리케이션입니다.

## 기술 스택

- **Next.js 14** - React 프레임워크
- **TypeScript** - 타입 안정성
- **Tailwind CSS** - 유틸리티 기반 CSS
- **iTunes Search API** - 음악 검색

## 주요 기능

- 📅 달력 형식의 음악 기록
- 🎵 iTunes API를 통한 음악 검색
- 💾 로컬 스토리지에 데이터 저장
- 🎨 이미지 레퍼런스 기반의 미니멀 디자인

## 설치 및 실행

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev

# 프로덕션 빌드
npm run build
npm start
```

## 프로젝트 구조

```
src/
├── app/
│   ├── layout.tsx       # 루트 레이아웃
│   ├── page.tsx         # 메인 페이지
│   └── globals.css      # 전역 스타일
└── components/
    ├── Navigation.tsx   # 상단 네비게이션 바
    ├── FilterBar.tsx     # 필터 바
    ├── Calendar.tsx      # 달력 컴포넌트
    ├── CalendarDay.tsx   # 날짜 셀 컴포넌트
    └── MusicSearchModal.tsx # 음악 검색 모달
```

## 컴포넌트 설명

### Navigation
상단 네비게이션 바 (뒤로가기, 제목, 더보기 메뉴)

### FilterBar
필터 아이콘 바 (전체, 즐겨찾기, 달력, 위치)

### Calendar
월별 달력 그리드와 네비게이션

### CalendarDay
개별 날짜 셀 (원형 디자인, 이미지 오버레이)

### MusicSearchModal
음악 검색 및 선택 모달

## 디자인 특징

- 깔끔한 미니멀 디자인
- 원형 날짜 요소
- 이미지가 있는 날: 이미지 위에 흰색 날짜 숫자 오버레이
- 이미지가 없는 날: 흰색 원에 회색 숫자
- 반응형 레이아웃