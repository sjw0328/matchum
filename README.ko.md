<img src="https://raw.githubusercontent.com/sjw0328/matchum/main/docs/banner.svg" width="100%" alt="matchum. Offline Korean spell checker for Python.">

<div align="center">

**로컬에서 동작하는 규칙 기반 한국어 맞춤법 검사 파이썬 라이브러리입니다.**

matchum is a rule-based, offline Korean spell checker for Python. It is designed to run locally using only the standard library, and includes a compatibility layer for code written against `py-hanspell`. Early (0.x) version; results are for reference only.

만든 사람 [Juwon Seo (서주원)](https://github.com/sjw0328) · [English](https://github.com/sjw0328/matchum/blob/main/README.MD) · [변경 이력](https://github.com/sjw0328/matchum#변경-이력)

[![PyPI](https://img.shields.io/pypi/v/matchum?style=flat-square&color=111111)](https://pypi.org/project/matchum/)
[![Python](https://img.shields.io/pypi/pyversions/matchum?style=flat-square&color=111111)](https://pypi.org/project/matchum/)
[![Downloads](https://static.pepy.tech/personalized-badge/matchum?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/matchum)
[![License: MIT](https://img.shields.io/badge/License-MIT-111111?style=flat-square)](https://github.com/sjw0328/matchum/blob/main/LICENSE)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15483/baseline)](https://www.bestpractices.dev/en/projects/15483/baseline-1)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.23531936-111111?style=flat-square)](https://doi.org/10.5281/zenodo.23531936)

</div>

<table>
<tr>
<td width="250" align="center"><h3>약 2,500개</h3>규칙</td>
<td width="250" align="center"><h3>0개</h3>의존성</td>
<td width="250" align="center"><h3>오프라인</h3>로컬에서 동작</td>
<td width="250" align="center"><h3>3.9+</h3>파이썬</td>
</tr>
</table>

- 외부 서비스에 접속하지 않는 방식으로 설계되었습니다.
- 파이썬 표준 라이브러리만 사용합니다.
- 정상 단어를 잘못 고치는 일(오탐)을 줄이는 것을 우선합니다. 판단이 갈리는 표기는 고치지 않고 경고로만 알리도록 했습니다.
- 기존 `py-hanspell` 코드를 import 한 줄만 바꿔 옮길 수 있는 호환 계층을 포함합니다.

> **개발 초기(0.x) 버전입니다.**
> 등록된 규칙에 해당하는 표기만 검출하며, 문맥을 이해하지 않습니다.
> 검출 누락과 잘못된 교정이 있을 수 있으므로, 결과는 참고용으로만 사용하고 최종 판단은 사용자가 직접 하시기 바랍니다.
> 버전이 올라가면서 API와 규칙이 예고 없이 바뀔 수 있습니다.

## 사용 프로젝트 (Used by)

<table>
  <thead>
    <tr>
      <th width="220" align="left">프로젝트</th>
      <th width="440" align="left">소개</th>
      <th width="340" align="left">활용 기능</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/hwisu/shift-space"><b>shift&#8209;space</b></a><br><sub>hwisu</sub></td>
      <td>한글·영어 혼용 문서 검사 도구<br>(파이썬 라이브러리·명령줄)</td>
      <td>한국어 검사 엔진<br>사용자 규칙 확장<br>받침 판별</td>
    </tr>
  </tbody>
</table>

<sub>공개 저장소에서 사용이 확인된 프로젝트이며, 제휴나 보증을 뜻하지 않습니다. 등재·삭제 요청: [이슈](https://github.com/sjw0328/matchum/issues)</sub>

## 설치

```bash
pip install matchum
```

Python 3.9 이상에서 개발·테스트했습니다.

## 사용법

### 기본

```python
from matchum import check

r = check("몇일 뒤에 연락할께요. 나도 할수있다.")

r.checked   # '며칠 뒤에 연락할게요. 나도 할 수 있다.'
r.errors    # 3

for c in r.corrections:
    print(c.original, "→", c.suggestion, "|", c.message)
```

고친 문장만 필요하면 `fix`를 씁니다. 한 어절에 오류가 겹친 경우 여러 번 적용합니다.

```python
from matchum import fix

fix("안됬어요. 할수밖에없었어요.")   # '안됐어요. 할 수밖에 없었어요.'
```

`Result`의 주요 속성은 다음과 같습니다.

<table>
<tr>
<th width="300" align="left">속성</th>
<th width="700" align="left">내용</th>
</tr>
<tr><td><code>original</code></td><td>원문</td></tr>
<tr><td><code>checked</code></td><td>교정문 (<code>ERROR</code> 수준만 반영, 아래 참고)</td></tr>
<tr><td><code>corrections</code></td><td><code>Correction</code> 목록 (원문 위치, 원래 표기, 제안, 규칙 ID, 메시지, 수준, 분류)</td></tr>
<tr><td><code>errors</code></td><td>검출 건수</td></tr>
<tr><td><code>as_dict()</code></td><td>위 내용을 dict로 반환</td></tr>
</table>

<details>
<summary><b>교정 수준</b></summary>
<br>

<table>
<tr>
<th width="250" align="left">수준</th>
<th width="500" align="left">의미</th>
<th width="250" align="left"><code>checked</code> 반영</th>
</tr>
<tr><td><code>ERROR</code></td><td>문맥과 관계없이 틀린 표기로 등록된 규칙</td><td>반영</td></tr>
<tr><td><code>WARNING</code></td><td>문맥에 따라 맞을 수도 있는 표기 (외래어, 이중 피동 등)</td><td><code>check(text, apply_warnings=True)</code>일 때만 반영</td></tr>
</table>

</details>

<details>
<summary><b>사용자 설정</b></summary>
<br>

```python
from matchum import Checker, Category, WordRule

checker = Checker(
    ignore=["됬"],                       # 교정하지 않을 원문 표기
    words=["쫒아전자"],                   # 사용자 단어 (상호·인명 등). 겹치는 교정을 하지 않음
    disabled=["spacing.002", "loan"],    # 끌 규칙 ID 또는 묶음 이름 (loan = 외래어 전체)
    categories=[Category.SPELLING],      # 특정 분류만 검사 (SPELLING / SPACING / STYLE)
).add_rule(WordRule("my.001", "어케", "어떻게"))

checker.check("어케 됬어").checked   # '어떻게 됬어'
```

주소(URL)·메일·해시태그·멘션·백틱 코드는 기본적으로 검사하지 않습니다. `Checker(skip=None)`이면 모두 검사합니다.

</details>

<details>
<summary><b>py-hanspell 호환 계층</b></summary>
<br>

```python
# from hanspell import spell_checker
from matchum import spell_checker

result = spell_checker.check("몇일 뒤에 봐요")
result.checked      # '며칠 뒤에 봐요'
result.as_dict()
```

반환 형식을 비슷하게 맞춘 것이며, 검사 결과는 원래 라이브러리와 다를 수 있습니다.
`words` 항목의 어절별 상태는 근사값입니다.

</details>

### 명령줄

```bash
matchum "몇일 뒤에 연락할께요"
matchum -f 원고.txt --json
echo "할수있다" | matchum

matchum -f 원고.txt 공지.md --diff        # 바뀔 내용을 diff로 확인
matchum -f 원고.txt --fix                 # 파일을 직접 고침 (되돌릴 수 있게 백업 권장)
matchum -f 원고.txt --errors-only         # 경고는 빼고 보고
matchum -f 원고.txt --no-spacing --disable loan --ignore 됬 --words 단어.txt
```

`--words` 파일에는 보호할 단어를 한 줄에 하나씩 적습니다 (`#` 뒤는 주석).

검출이 있으면 종료 코드 1, 없으면 0, 파일을 읽거나 쓰지 못하면 2를 반환합니다.

<details>
<summary><b>pre-commit</b></summary>
<br>

```yaml
repos:
  - repo: https://github.com/sjw0328/matchum
    rev: v0.4.0
    hooks:
      - id: matchum
```

</details>

<details>
<summary><b>GitHub Actions</b></summary>
<br>

```yaml
- run: pip install matchum
- run: matchum --github --errors-only -f README.md
```

</details>

## 규칙 구성 (0.4.0 기준, 규칙 약 2500개)

<table>
<tr>
<th width="300" align="left">분류</th>
<th width="700" align="left">예시</th>
</tr>
<tr><td>되/돼·활용형</td><td>됬→됐, 치뤘다→치렀다, 담궜다→담갔다, 서슴치→서슴지</td></tr>
<tr><td>부사</td><td>곰곰히→곰곰이, 깊숙히→깊숙이, 여지껏→여태껏</td></tr>
<tr><td>명사·성어</td><td>윗층→위층, 눈꼽→눈곱, 순대국→순댓국, 실업율→실업률</td></tr>
<tr><td>어미</td><td>할께→할게, 하던지 말던지→하든지 말든지, 책이예요→책이에요</td></tr>
<tr><td>과거형 받침</td><td>봣다→봤다, 먹엇다→먹었다, 모르겟다→모르겠다</td></tr>
<tr><td>조사·자격</td><td>책를→책을, 서울으로→서울로, 학생으로써→학생으로서, 하므로써→함으로써</td></tr>
<tr><td>띄어쓰기</td><td>할수있다→할 수 있다, 너때문에→너 때문에, 하지않다→하지 않다, 두번째→두 번째, 해야한다→해야 한다</td></tr>
<tr><td>외래어 (WARNING)</td><td>메세지→메시지, 컨텐츠→콘텐츠</td></tr>
<tr><td>문맥 의존 (WARNING)</td><td>바램, 일부로, 잊혀지다, 뒤쳐지다</td></tr>
</table>

한글 맞춤법에서 붙여 쓰는 것도 허용하는 보조 용언(`먹어보다`, `할만하다` 등)은 오류로 보지 않습니다.
전체 목록은 `matchum.py`의 규칙 표에서 확인할 수 있습니다.

### 다루지 못하는 것

- 뜻으로 갈리는 표기 (로서/로써, 맞추다/맞히다, 든지/던지 등)는 앞뒤 말로 구별되는 일부만 다룹니다.
- 규칙에 등록되지 않은 오류
- 문장 단위의 문법·어순·문체

## 규칙 데이터에 관하여

교정 쌍은 현행 한글 맞춤법·표준어 규정·외래어 표기법을 참고해 작성했으며, 교정 메시지는 직접 작성했습니다.
배포물에는 외부 사전이나 말뭉치가 들어 있지 않습니다. 규칙을 점검할 때는 공개된 사전·말뭉치와 대조했습니다.
이 라이브러리의 규칙은 공식 기관의 판정이 아니며, 어문 규범이 개정되면 실제 기준과 달라질 수 있습니다.

## 문제 신고·기여

잘못된 교정(오탐)이나 누락된 오류는 GitHub 이슈로 알려 주세요.
이슈와 PR에 대한 응답·반영 여부와 시점은 메인테이너의 판단에 따릅니다.

<details>
<summary><b>기여물의 권리</b></summary>
<br>

이 저장소에 이슈, PR, 규칙 데이터, 코드, 문서 등(이하 "기여물")을 제출하면 기여자는 다음에 동의한 것으로 봅니다.

1. 기여물은 이 프로젝트의 MIT License로 배포되며, 메인테이너는 이를 수정·재배포·재라이선스할 수 있습니다.
2. 기여자는 기여물을 제출할 권리를 가지고 있으며, 제3자의 저작권·특허·영업비밀 등을 침해하지 않습니다.
3. 다른 사전, 맞춤법 검사기, 웹사이트, 서적 등의 해설문·예문·데이터를 복사해 제출하지 않습니다.
4. 기여물로 인해 제3자와 분쟁이 생기면 그 책임은 기여자에게 있습니다.
5. 기여물에 대한 보상이나 표기는 요구할 수 없으며, 반영 여부와 방식은 메인테이너가 정합니다.

</details>

<details>
<summary><b>오탐·누락 신고</b></summary>
<br>

이슈에 아래 내용을 적어 주세요.

- 입력 문장
- 실제 결과 (`matchum --json "문장"` 출력)
- 기대 결과와 근거

개인정보나 민감한 내용이 포함된 문장은 올리지 마세요.

</details>

<details>
<summary><b>규칙 추가</b></summary>
<br>

1. 대부분의 규칙은 `matchum.py`의 사전형 규칙 표에 `(오표기, 교정어[, 옵션])` 한 줄을 넣어 만듭니다.
2. 오표기가 다른 정상 단어의 일부로 나올 수 있으면 `word_start` 또는 `exceptions` 옵션을 씁니다.
3. 문맥에 따라 맞을 수도 있는 표기는 `_CONTEXT` 표(WARNING)에 넣습니다.
4. 교정 메시지는 직접 작성합니다.
5. `test_matchum.py`의 `CASES`(교정 케이스)와 `CLEAN`(오탐 방지 케이스)에 예문을 추가합니다.

</details>

<details>
<summary><b>테스트</b></summary>
<br>

```bash
pip install pytest
pytest
```

</details>

### 보안 관련 신고

보안상 문제로 판단되는 사항은 공개 이슈 대신 seodes105@gmail.com 으로 알려 주세요.

- 이 프로젝트는 개인이 비영리로 관리합니다.
- 응답 여부, 응답 시점, 수정 여부와 시점은 메인테이너의 판단에 따르며, 정해진 처리 기한은 두지 않습니다.
- 수정 사항은 최신 버전에만 반영될 수 있습니다.

이 소프트웨어는 MIT License에 따라 "있는 그대로(AS IS)" 제공됩니다.

## 관련 없음 고지

이 프로젝트는 국립국어원, 네이버, `py-hanspell` 프로젝트와 관련이 없으며, 이들로부터 승인이나 지원을 받지 않았습니다.
언급된 이름은 각 소유자의 것입니다.

## 변경 이력

### 0.4.0

- 규칙 약 1,200개 → 약 2,500개로 확대 (활용형·부사·어휘·사이시옷·관용구·외래어·어미·띄어쓰기)
- 어미 규칙 추가: `-이어도/-이어야`, `-더라고`, `돼도`, `잔치를 벌이다`, `마음을 졸이다`, `화를 삭이다` 등
- 띄어쓰기 규칙 추가: `-ㄹ수록`, `-ㄹ지`, `-ㄴ 지 3년`, `-는 데에`, `몇 년`, `수십 명`, `그때·이곳`, `마음속`, `까지·마다` 붙여 쓰기, `너무 좋다` 등
- 공개 말뭉치와 사전 단어 목록에 대조해 `확고히`, `세무서와`, `머무릅니다` 등 정상 표기와 겹치는 후보를 빼거나 예외 처리
- 사전형 규칙의 교정어가 다른 규칙으로 다시 바뀌지 않는지 확인하는 테스트 추가

### 0.3.0

- **오탐 수정**: `분들께→분들게`, `유통채널→유통째널`, `방역활동→방역할동`, `말께→말게`, `실수도→실 수도`, `묻지마→묻지 마`, `나카지마→나카지 마` 등 정상 표기를 고치던 문제
- 오표기가 두 단어의 이음매에 걸친 경우 교정하지 않도록 단어 경계 검사 추가
- `꼽슬꼽슬`, `혼꾸멍나다` 등 사전에 오른 말을 고치던 규칙 삭제, `감기가 낳지` 등 잘못된 활용으로 고치던 규칙 수정
- 규칙 추가: 과거형 받침(`봣다`), 조사(`책를`), 로서/로써, `-이었-/-이에요`, `-려고`, `-어야 하다`, `-게 되다`, 의존명사·단위 띄어쓰기, 사이시옷 등
- `fix()`, `Checker(words=, skip=)`, 묶음 단위 `disabled` 추가
- 명령줄: 여러 파일, `--fix`, `--diff`, `--github`, `--errors-only`, `--no-spacing`, `--ignore`, `--disable`, `--words`
- pre-commit 훅 추가
- 자모가 분리된 글(NFD, macOS 등) 지원, 검사 속도 개선
- 경고와 교정이 겹치면 교정을 우선하도록 변경
- `않되`로 문장이 끝나면 `안 되` 대신 `안 돼`로 교정

<details>
<summary><b>0.2.0</b></summary>
<br>

- 규칙 약 230개 → 약 770개로 확대 (활용형·부사·어휘·사이시옷·-율/-률·외래어·어미·띄어쓰기)
- 표준어 규정(1988년 문교부 고시)의 표준어/비표준어 대응 중 현재도 쓰이는 표기 일부를 반영
- 띄어쓰기 규칙 추가: `때문`, `-ㄹ 수밖에`, `것 같다`, `-지 않다`, `-고 싶다/있다`, 조사 붙여 쓰기 등
- 기존 규칙 오탐 수정 (`전문가만이`, `계속비로서`, `보잘것없다`, `깔때기`, `껄껄`, `구지레하다` 등)
- 숫자 바로 뒤도 단어 첫머리로 보도록 변경 (`1일부로` 오탐 방지)

</details>

<details>
<summary><b>0.1.1 — 2026-10-14</b></summary>
<br>

- 교정 메시지의 조사를 받침에 맞게 표시 (`'며칠'이`, `'안 되'가`)
- `안 하다` 띄어쓰기 규칙 추가 (안하기로 → 안 하기로)
- `-ㄹ께라고` 형태 검출 (연락할께라고 → 연락할게라고)
- 예외 단어가 다른 단어 안에 있을 때 잘못 적용되던 문제 수정 (끝날것 → 끝날 것)
- PyPI 페이지에 README가 표시되도록 패키지 설정 수정

</details>

<details>
<summary><b>0.1.0 — 2026-10-13</b></summary>
<br>

- 첫 공개 버전 (규칙 234개, py-hanspell 호환 계층, 명령줄 도구)

</details>

## 인용

Zenodo에 보관되어 있습니다. 인용 정보는 저장소의 `CITATION.cff`(GitHub 오른쪽의 "Cite this repository")를 참고하십시오.

- 모든 버전 DOI: [10.5281/zenodo.23531936](https://doi.org/10.5281/zenodo.23531936)
- 0.1.3 DOI: [10.5281/zenodo.23531937](https://doi.org/10.5281/zenodo.23531937)

## 라이선스

MIT License (저장소의 LICENSE 파일 참고)

이 소프트웨어는 "있는 그대로(AS IS)" 제공되며, 상품성·특정 목적 적합성·비침해를 포함한 어떠한 명시적·묵시적 보증도 하지 않습니다.
이 소프트웨어의 사용 또는 사용 불능으로 발생하는 손해나 분쟁에 대해 저작자와 기여자는 책임을 지지 않습니다.
검사 결과를 문서 제출, 출판, 시험, 법적·공식 문서 등에 사용할 경우 그 결과에 대한 책임은 사용자에게 있습니다.

## 만든 사람

서주원 (Juwon Seo, OMEGA SYSTEMS) · [GitHub @sjw0328](https://github.com/sjw0328) · <https://pinnn.me/@seodes105>
라이선스 문의: seodes105@gmail.com
