## ADRs(Architecture Decision Records)

ADR은 구조(Architecture)적인 결정(Decision)에 대한 기록(Records)입니다.

ADR은 다음의 내용을 포함합니다.
  * 제안 이유
  * 결정 이유
  * 결과

#### 왜 작성해야하는가

* 미래의 당신을 위해
* 당신의 동료를 위해
* 미래의 동료를 위해

## 작성 위치

구조적인 결정을 한 조직에 따라 작성 위치가 달라집니다.

#### 전체 개발 관련
* [dev-common wiki](https://github.com/linewalks/dev-common/wiki)

#### 포지션별

* [프론트엔드 fe-common wiki](https://github.com/linewalks/fe-common/wiki)
* [백엔드 be-common wiki](https://github.com/linewalks/be-common/wiki)

#### 프로젝트별

* 개발 관련
  * 개발자 사이의 구조 결정인 경우, github wiki 이용

* 개발 외
  * 기획자 또는 디자이너가 관여해야하는 구조의 경우, Confluence 페이지를 이용

## 작성 방법

ADR의 제목과 본문은 다음 가이드를 지키며 작성합니다.

### 언어
  * 한국어
  * 단어 영어 허용
  * 템플릿에 포함된 항목명 영어 허용

### 문투
  * 1순위: 술어 없이
    * ~~로 결정
    * ~~ 요청
  * 2순위: ~음 (1순위로 해결안되는 것들)
    * ~~로 결정함
    * ~~ 요청함

### 항목
  * 날짜 YYYY-MM-DD
  * Status
    * Proposed 제안됨 (논의 진행 중)
    * Accepted 제안 수용됨
    * Deprecated 더 이상 사용하지 않지만, 기존 코드에 남아 있을수 있음
    * Superceded 대체됨
  * Context
    * 제안 이유
  * Decision
    * 결정 사항 (어떤 이유로 결정했는지)
  * Consequences
    * 결정에 따라 
      * 어떻게 수정해야하는지
      * 어떤 영향이 있는지
      * 누가 작업해야하는지
  * References
    * 참조할 링크 (이슈, 문서, 외부 등등)


## References

[(Github Blog) Why Write ADRs](https://github.blog/2020-08-13-why-write-adrs)