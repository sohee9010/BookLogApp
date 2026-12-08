# 담북 (Dambook)

읽고 싶은 책, 읽는 중인 책, 다 읽은 책을 한곳에 모아 관리하는 안드로이드 독서 기록 앱입니다.

- 개발 기간: 2025.11
- 대학 수업 과제 (1인 개발)
- 사용 기술: Kotlin, Fragment, ViewPager2, RecyclerView(ListAdapter·DiffUtil), Coil, Material Components

## 만든 이유

책을 읽다 보면 읽고 싶은 책 목록은 메모장에, 읽은 책 감상은 다른 곳에 흩어지기 쉬웠습니다. 상태별로 책을 나눠 보고, 짧은 메모와 평점을 같이 남길 수 있는 앱을 직접 만들어 보고 싶었습니다.

## 주요 기능

**상태별 서재**
홈 화면을 '읽고 싶은 책 / 읽는 중 / 완독' 세 개의 탭으로 나눴습니다. ViewPager2와 TabLayout으로 탭을 구성하고, 각 탭은 RecyclerView 목록으로 보여 줍니다. 목록이 비어 있으면 안내 문구가 나옵니다.

**책 추가 · 수정 · 삭제**
오른쪽 아래 버튼으로 제목, 저자, 표지 이미지 URL, 메모, 평점을 입력해 책을 추가합니다. 추가한 책은 지금 보고 있는 탭의 상태로 저장됩니다. 상세 화면에서 정보를 수정하거나, 확인 창을 거쳐 삭제할 수 있습니다. 제목과 저자가 비어 있으면 저장되지 않습니다.

**상세 화면**
표지 이미지(Coil로 로딩), 저자, 평점, 메모를 보여 줍니다. 수정하거나 삭제하면 목록 화면에도 바로 반영됩니다(Fragment Result API).

**독서 통계**
상태별 권수와 완독한 책의 평균 평점을 보여 줍니다.

**화면 구성**
Navigation Drawer로 홈, 독서 통계, 내 정보, 설정 화면을 오갑니다.

## 프로젝트 구조

```
app/src/main/java/com/example/fragmentapp
├── MainActivity.kt          # Drawer, Fragment 전환
├── HomeFragment.kt          # 상태별 탭, 책 추가
├── adapters/                # BookAdapter, BookListPagerAdapter
├── data/BookRepository.kt   # 책 데이터 관리
├── fragments/               # 목록, 상세, 통계, 내 정보, 설정
└── models/Book.kt           # Book, BookStatus
```

## 아쉬운 점과 다음 계획

- 지금은 데이터를 앱 메모리에만 저장해서 앱을 종료하면 기록이 사라집니다. Room DB로 기기에 저장하도록 바꿀 계획입니다.
- 책 정보를 직접 입력해야 해서 번거롭습니다. 카카오 도서 검색 API로 제목만 검색해 등록할 수 있게 하려고 합니다.
- 통계가 숫자로만 표시됩니다. 월별 독서량을 그래프로 보여 주는 기능을 추가하고 싶습니다.
- 내 정보, 설정 화면은 아직 틀만 있는 상태입니다.
