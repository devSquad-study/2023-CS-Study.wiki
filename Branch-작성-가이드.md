> 작성자 : 🦅 팬시

## Branch

* Git의 `Branch`는 커밋 사이를 가볍게 이동할 수 있는 어떤 **포인터** 같은 것임.

* `Branch`에 대한 명령어는 [Git 브랜치 명령어 정리](https://fancy96.github.io/Git-Docs-3-Branch/)에 가서 확인하길 바람.

### Branch 구분

* 기본적으로 **main**에 작성하지 말 것.

* 새로 Branch 명을 생성해서 해당 Branch로 이동한 후, PR를 보내서 Merge 할 것.

* 새로 Branch 명을 만들 때에는 다음과 같은 **규칙**에 따라 만들 것.

```
readme/{}
feat/{}
refactor/{}
fix/{}

{ } 안에는 issues 번호를 적을 것. -> ex) feat/123
```