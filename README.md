
광운대학교 소프트웨어학부 22학번 강지원 입니다.

프로그래밍과 소프트웨어 개발에 관심을 가지고 다양한 언어와 기술을 학습하고 있으며, 수업과 팀 프로젝트를 통해 배운 내용을 실제 프로그램으로 구현하는 경험을 쌓고 있습니다.

## 🛠️ Skills & Technologies

### Programming Languages
- **Python** — 객체지향 프로그래밍, 데이터 처리
- **C / C++** — 포인터, 자료구조, 클래스 및 메모리 관리
- **JavaScript** — 웹서비스 팀 프로젝트 개발 경험

### Operating Systems & Development Environment
- **Linux (Ubuntu)** — CLI, Shell Script, GCC, Makefile, GDB
- **Windows** — Visual Studio, Visual Studio Code
- **Git / GitHub** — 버전 관리 및 팀 프로젝트 협업

### Computer Science
- Object-Oriented Programming (객체지향 프로그래밍)
- Data Structures & Algorithms (자료구조 및 알고리즘)
- System Programming (시스템 프로그래밍)
- Computer Architecture (컴퓨터 구조)
- Data Processing (데이터 처리)

### Additional Experience
- AWS EC2 기반 Linux 서버 환경 구성
- 외부 API를 활용한 웹서비스 개발

## 📜 Certifications

| 자격증 | 발급기관 | 합격일 |
| --- | --- | --- |
| **SQLD** · SQL 개발자 | 한국데이터산업진흥원 | 2026.12.04 |
| **ADsP** · 데이터 분석 준전문가 | 한국데이터산업진흥원 | 2026.11.20 |

## 💻 Projects

### Warehouse Optimizer | 창고 재고 관리 및 상품 배치 최적화
**2026학년도 2학기 | 자료구조실습 개인 프로젝트 · 완료**

자주 출고하는 상품을 입구 가까이에 배치하면 이동 거리를 얼마나 줄일 수 있는지 비교하기 위해 C++20 콘솔 프로그램을 개발했습니다. 같은 창고에서 상품 배치나 수집 순서를 바꿔 가며 비용과 경로를 비교할 수 있습니다.

**주요 구현 기능**
- 이진 탐색 트리(BST), 원형 큐, 스택, 연결 리스트를 직접 구현해 상품 검색, 주문 처리, 실행 취소, 작업 기록에 활용
- 너비 우선 탐색(BFS)으로 장애물을 피하는 최단 경로를 찾고, 동적 계획법으로 주어진 방문 순서에서 왕복 거리가 가장 짧은 수집 위치 조합을 계산
- 선반의 수용량과 상품별 출고 빈도를 고려해 일부 상품만 옮기는 방법과 전체를 재배치하는 방법을 추천

**평가 결과** · 기본 10×10 창고에서 동일한 재고 12종을 전체 재배치한 결과, 배치 비용이 **1,352 → 327로 75.81% 감소**했습니다. 배치 비용은 상품별 출고 빈도와 입구에서 선반까지의 편도 거리를 곱해 합산한 값입니다.

**사용 기술** · C++20, GNU Make, Linux (Ubuntu), WSL2

🔗 [Warehouse Optimizer 저장소](https://github.com/kjw817/Warehouse-Optimizer) · [경로 탐색 및 재배치 코드](https://github.com/kjw817/Warehouse-Optimizer/blob/main/planner.hpp)

### Touch A+ | 사용자 맞춤형 대중교통 안내 웹서비스
**2026.04 – 2026.06 | 팀 프로젝트**

기존 대중교통 길찾기 서비스가 이용자의 보행 속도나 탑승 상황을 충분히 반영하지 못한다는 점에서 출발한 프로젝트입니다. 사용자의 이동 속도와 출발 지연 시간 등을 고려하여 **빠른 탑승과 여유로운 탑승 중 원하는 방식을 선택**할 수 있는 웹서비스를 개발했습니다.

**담당 역할 및 구현 기능**
- JavaScript 기반 백엔드 개발 참여
- ODsay API를 활용한 대중교통 경로 탐색 기능 연동
- 사용자 이동 속도 및 출발 지연 시간을 반영하는 맞춤형 기능 개발
- 웹서비스 UI 문구 및 기능 개선

**사용 기술:** JavaScript, Node.js, Express, 외부 API

🔗 [웹서비스 바로가기](https://touch-a-plus-ifyv.onrender.com/)

### 서울체육맵 | 서울시 공공체육시설 검색·시각화
**2026학년도 2학기 | 5인 팀 프로젝트 · 완료**

서울시와 국민체육진흥공단의 공공 API를 활용해 체육시설을 자치구·종목·시설명으로 검색하고 예약 일정을 확인할 수 있는 웹서비스를 개발했습니다. ‘체육시설 현황’에서는 서울 25개 자치구의 시설 분포를 지도와 그래프로 비교할 수 있습니다.

**담당 역할 및 구현 기능**
- `FacilityAnalyzer`에서 자치구별·시설 유형별 등록 건수와 선택한 시설이 가장 많은 자치구를 집계
- `get_summary()`에서 한 번 집계한 결과를 통계 카드·지도·그래프가 함께 사용하도록 개선해 중복 계산을 줄임
- 지도에서 자치구에 마우스를 올리면 등록 건수 상위 5개 시설 유형과 나머지 유형의 비중을 원형 그래프로 보여주는 툴팁 구현
- 지도 툴팁 테스트를 보강하고 자치구별 막대그래프의 축 레이블과 정렬을 개선

**사용 기술** · Python, Streamlit, Pillow, Git/GitHub

🔗 [서울체육맵 바로가기](https://seoul-sports-map.streamlit.app/) · [팀 저장소](https://github.com/kw-oop-team-project/oop-team-project) · [통계 분석 코드](https://github.com/kw-oop-team-project/oop-team-project/blob/main/src/facility_analyzer.py)

## 📚 Currently Learning

- Python 및 C++ 프로그래밍
- 자료구조와 알고리즘
- 객체지향 설계
- 시스템 프로그래밍
- 데이터 처리 및 분석

---

*꾸준히 배우고 직접 구현하면서 개발 경험을 쌓아가고 있습니다.*
<!--
**kjw817/kjw817** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
