# 📋 프로젝트 개요

이 프로젝트는 GitHub의 협업 기능(Issue, Milestone, Pull Request 등)을 실습하기 위한 웹 애플리케이션입니다.
Flask 기반의 간단한 웹서버를 구축하여 메뉴 화면을 구현하고, 이를 GitHub에서 단계별로 관리합니다.
주요 기능은 녹차/홍차/커피 버튼을 가진 HTML 메뉴 페이지이며, 버튼 클릭 시 주문 완료 알림이 표시됩니다.

GitHub의 `Issue`, `Milestone`, `Pull Request`, `Assignee`, `Comment`, `Close with comment` 등을 직접 사용하여 실무형 협업 흐름을 체험합니다.
또한 `README.md`, GitHub Wiki, `.gitignore`, repository visibility(Public ↔ Private), VSCode/CLI 비교 등의 문서화 및 설정도 함께 실습합니다.

---

## ✅ 사용 기술

* Python 3, Flask
* HTML5, JavaScript
* Git, GitHub (Issues, Milestones, PRs, Wiki 등)
* Visual Studio Code, Git CLI

---

## ✅ 협업 흐름 예시

* 이슈 생성 → 기능 구현 → PR 생성 → 리뷰 → PR Close 또는 Merge → 이슈 종료
* 마일스톤으로 기능 단위 묶음 관리
* 수동/자동 이슈 종료 (Resolves 키워드 또는 Close with comment)

---

## 🧪 테스트 방식

* 웹 브라우저에서 버튼 UI 확인
* 시크릿 모드에서 Private 저장소 접근 불가 여부 확인
* CLI 및 VSCode를 각각 사용하여 Git 작업 수행 비교

---
