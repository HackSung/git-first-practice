# Git 첫걸음 · 상품 정보 관리 실습

**[실습 과정 한눈에 보기](./index.html)**

하나의 `shop-data` 저장소에서 상품 정보를 기록하고, 실수를 되돌리고, 배송 정책 변경을 팀과 리뷰합니다.
내려받은 HTML 파일을 같은 폴더에 둔 뒤 `index.html`을 브라우저로 열면 됩니다.

## 시작하기

**교안 폴더와 실습 저장소는 별개입니다.** 교안은 브라우저로 읽고, Git 명령은 강사 저장소 [HackSung/shop-data](https://github.com/HackSung/shop-data)를 내 GitHub 계정으로 Fork한 뒤 내 포크에서 Clone한 폴더에서 실행합니다.
Windows에서는 Git Bash, macOS에서는 터미널을 사용합니다.

**강사 준비:** 공개 [`HackSung/shop-data`](https://github.com/HackSung/shop-data) 저장소의 `main`에는 `README.md` 하나만 커밋해 둡니다. `product.json`, `categories.txt`, `discount.csv`는 교육생이 직접 만들므로 미리 올리지 않습니다.
나중에 Fork하는 사람도 같은 상태에서 시작할 수 있도록 강사 `main`으로 오는 실습 1 PR은 리뷰만 합니다. 실습 5에서는 교육생 **자기 포크 안에서만** `Create a merge commit` 방식으로 병합합니다.

## 기본 과정

| 순서 | 실습 | 완료 기준 |
|---|---|---|
| 1 | [Git 한 사이클](./git_workshop_guide.html) | 내 PC에서 만든 상품 파일이 Push 후 GitHub에 보이고, 웹에서 추가한 `memo`가 Pull 후 내 파일에도 보입니다. |
| 2 | [변경 취소와 커밋 복구](./git_undo_guide.html) | 배송비를 잘못 바꿨을 때 add 전인지, 커밋 후인지, 이미 Push했는지에 따라 되돌리는 방법을 고릅니다. |
| 3 | [브랜치와 병합](./git_branch_guide.html) | 작업 브랜치에서 만든 `shipping.txt`가 병합 전에는 `main`에 없고, 병합 후에는 보입니다. |
| 4 | [병합 충돌 해결](./git_conflict_guide.html) | 두 팀이 다르게 고친 배송 문구를 읽고, 합의한 결과를 `practice/dispatch`의 병합 커밋으로 남깁니다. |
| 5 | [PR 리뷰와 수정 반영](./git_pr_review_guide.html) | 같은 PR에 커밋 두 개가 보이는지 확인한 뒤 내 포크 안에서 병합합니다. PR이 **Merged**이고 Pull한 내 PC의 `practice/dispatch`에서 주말·공휴일 처리 문구가 보이면 완료입니다. |

### 첫 실습은 커밋 한 번으로 왕복합니다

1. **내 PC에서 기록:** `product.json`과 `categories.txt`를 만들고 두 파일만 `git add`합니다. `git diff --staged`로 내용을 확인한 뒤 첫 커밋을 만듭니다.
2. **내 GitHub에 공유:** Push 전에는 두 파일이 내 PC에만 있습니다. `git push origin main` 후 내 포크를 새로고침해 비교합니다.
3. **웹 변경 확인:** GitHub에서 `product.json`에 `memo`를 추가하고 커밋합니다. `git fetch origin` 후 `origin/main`에는 새 커밋이 보이지만 내 작업 파일은 그대로입니다.
4. **내 파일에 반영:** `git pull --ff-only origin main` 후 내 PC의 `product.json`에서도 `memo`를 찾으면 한 사이클 완료입니다. 기록이 갈라져 있다면 자동 병합하지 않고 멈춥니다.

카테고리·가격·재고를 추가하는 **C2~C4는 선택 연습**입니다. 진행한다면 웹에서 받은 `memo`는 유지하고, `discount.csv`는 C2에서 처음 만듭니다.

## 선택 과정

- **[실습 6 · merge와 rebase 비교](./git_rebase_guide.html)** — 실습 3 이후 진행할 수 있습니다. 같은 변경을 두 방식으로 합쳐 최종 파일은 같지만 커밋 그래프와 ID는 달라지는 이유를 확인합니다. Push하지 않습니다.
- **[보충 실습 · Git 도구 다섯 가지](./git_bonus_guide.html)** — 실습 1 이후 진행할 수 있습니다. 공통 준비를 한 뒤 `tag`, `stash`, `cherry-pick`, `rm`, 패치 생성·적용 중 필요한 항목을 고르세요.
