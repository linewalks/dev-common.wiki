#### Commit 가이드

```
<타입>[적용 범위(선택 사항)]: <설명> // 최대 72 자

[본문(선택 사항)]

```

#### 타입의 종류

| Type |  SemVer | Description |
| ---- | ------ | ------------ |
| improvement | | 새로운 기능이나 버그 수정없이 현재 구현체를 개선 |
| fix | PATCH |	Bug Fix |
| feat | MINOR | 기능 추가 (간단한 API의 변경/추가) |
| BREAKING CHANGE | MAJOR | 큰 변화 (다른 파트에 큰 영향을 줄 수 있는 변경) |
| refactor | | 내부적인 리펙토링 |
| docs | | 문서 |
| test | | 테스트 코드 |
| chore | | 그외 자잘한 수정 사항들 |
| style | | formatting, missing semi colons |
| package | | package Update |

#### 적용 범위

- 무엇을 수정했는지
- 예시
  - component name, util function name, folder name
  - 그 외 file name

#### 설명

- 간략하게 현재형으로 작성
  - 'changed'나 'changes'가 아니라 'change'로 적는다.
- 첫 문자 대문자 불필요
- 문장 끝 부호(마침표나 물음표) 미사용

#### 예시

- code reivew 적용
  - improvement(Button): 변경 내용

- lint 적용
  - improvement(page): lint 적용
  - improvement(Button): lint 적용

- code style 적용
  - style(sql): sql formatter 적용

- refactor
  - refactor(Button): remove
  - refactor(Button): move to /src/com/

- package, lib 변경
  - package(MDwalks-UI): version up 11.1

#### 본문

- 간략하게 현재형
- 기존과 달라진 점
- 수정 이유


#### 이슈 번호

- 설명에 이슈 번호 포함 (#이슈번호)
- feat(Button): #234 add button feature

#### References

[MDwalks-UI](https://github.com/linewalks/MDwalks-UI/blob/develop/README.md#commit-%EA%B0%80%EC%9D%B4%EB%93%9C)<br/>
[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0-beta.4/)