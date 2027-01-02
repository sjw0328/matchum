<img src="https://raw.githubusercontent.com/sjw0328/matchum/main/docs/banner.svg" width="100%" alt="matchum. Offline Korean spell checker for Python.">

<div align="center">

**A rule-based Korean spell checker for Python that runs locally.**

By [Juwon Seo](https://github.com/sjw0328) · [Korean](https://github.com/sjw0328/matchum/blob/main/README.ko.md) · [Changelog](https://github.com/sjw0328/matchum/blob/main/README.MD#changelog)

[![PyPI](https://img.shields.io/pypi/v/matchum?style=flat-square&color=111111)](https://pypi.org/project/matchum/)
[![Python](https://img.shields.io/pypi/pyversions/matchum?style=flat-square&color=111111)](https://pypi.org/project/matchum/)
[![Downloads](https://static.pepy.tech/personalized-badge/matchum?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=BLACK&left_text=downloads)](https://pepy.tech/projects/matchum)
[![License: MIT](https://img.shields.io/badge/License-MIT-111111?style=flat-square)](https://github.com/sjw0328/matchum/blob/main/LICENSE)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15483/baseline)](https://www.bestpractices.dev/en/projects/15483/baseline-1)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.23531936-111111?style=flat-square)](https://doi.org/10.5281/zenodo.23531936)

</div>

<table>
<tr>
<td width="250" align="center"><h3>About 2,500</h3>rules</td>
<td width="250" align="center"><h3>0</h3>dependencies</td>
<td width="250" align="center"><h3>Offline</h3>runs locally</td>
<td width="250" align="center"><h3>3.9+</h3>Python</td>
</tr>
</table>

- Designed to work without connecting to an external service.
- Uses only the Python standard library.
- Puts avoiding wrong corrections of normal words (false positives) first. Spellings that are open to judgement are not corrected, only reported as warnings.
- Includes a compatibility layer, so existing `py-hanspell` code can move over by changing one import line.

> **This is an early (0.x) version.**
> It only detects spellings covered by its registered rules and does not understand context.
> It can miss errors and make wrong corrections, so use the results for reference only and make the final decision yourself.
> The API and the rules may change between versions without notice.

## Used by

<table>
<tr>
<th width="250" align="left">Project</th>
<th width="500" align="left">About</th>
<th width="250" align="left">Features used</th>
</tr>
<tr><td><b><a href="https://github.com/hwisu/shift-space">shift-space</a> by hwisu</b></td><td>Checker for mixed Korean and English documents (Python library and command line)</td><td>Korean checking engine, custom rules, final consonant detection</td></tr>
</table>

<sub>Projects confirmed to use matchum in a public repository. This does not mean a partnership or endorsement. To add or remove an entry, open an [issue](https://github.com/sjw0328/matchum/issues).</sub>

## Install

```bash
pip install matchum
```

Developed and tested on Python 3.9 and later.

## Usage

### Basics

```python
from matchum import check

r = check("몇일 뒤에 연락할께요. 나도 할수있다.")

r.checked   # '며칠 뒤에 연락할게요. 나도 할 수 있다.'
r.errors    # 3

for c in r.corrections:
    print(c.original, "→", c.suggestion, "|", c.message)
```

Use `fix` when you only need the corrected text. It applies corrections repeatedly when one word has several errors.

```python
from matchum import fix

fix("안됬어요. 할수밖에없었어요.")   # '안됐어요. 할 수밖에 없었어요.'
```

Main attributes of `Result`:

<table>
<tr>
<th width="300" align="left">Attribute</th>
<th width="700" align="left">Contents</th>
</tr>
<tr><td><code>original</code></td><td>Original text</td></tr>
<tr><td><code>checked</code></td><td>Corrected text (<code>ERROR</code> level only, see below)</td></tr>
<tr><td><code>corrections</code></td><td>List of <code>Correction</code> (position in the original, original spelling, suggestion, rule ID, message, level, category)</td></tr>
<tr><td><code>errors</code></td><td>Number of detections</td></tr>
<tr><td><code>as_dict()</code></td><td>Returns the above as a dict</td></tr>
</table>

<details>
<summary><b>Correction levels</b></summary>
<br>

<table>
<tr>
<th width="250" align="left">Level</th>
<th width="500" align="left">Meaning</th>
<th width="250" align="left">Applied to <code>checked</code></th>
</tr>
<tr><td><code>ERROR</code></td><td>Rules for spellings that are wrong regardless of context</td><td>Yes</td></tr>
<tr><td><code>WARNING</code></td><td>Spellings that can be right depending on context (loanwords, double passives, etc.)</td><td>Only with <code>check(text, apply_warnings=True)</code></td></tr>
</table>

</details>

<details>
<summary><b>Custom settings</b></summary>
<br>

```python
from matchum import Checker, Category, WordRule

checker = Checker(
    ignore=["됬"],                       # original spellings to leave alone
    words=["쫒아전자"],                   # your own words (brands, names); overlapping corrections are skipped
    disabled=["spacing.002", "loan"],    # rule IDs or group names to turn off (loan = all loanwords)
    categories=[Category.SPELLING],      # check only some categories (SPELLING / SPACING / STYLE)
).add_rule(WordRule("my.001", "어케", "어떻게"))

checker.check("어케 됬어").checked   # '어떻게 됬어'
```

URLs, email addresses, hashtags, mentions and backtick code are not checked by default. `Checker(skip=None)` checks everything.

</details>

<details>
<summary><b>py-hanspell compatibility layer</b></summary>
<br>

```python
# from hanspell import spell_checker
from matchum import spell_checker

result = spell_checker.check("몇일 뒤에 봐요")
result.checked      # '며칠 뒤에 봐요'
result.as_dict()
```

It imitates the return format; the results can differ from the original library.
The per-word status in `words` is an approximation.

</details>

### Command line

```bash
matchum "몇일 뒤에 연락할께요"
matchum -f draft.txt --json
echo "할수있다" | matchum

matchum -f draft.txt notice.md --diff     # show what would change as a diff
matchum -f draft.txt --fix                # edit the file in place (keep a backup)
matchum -f draft.txt --errors-only        # leave warnings out
matchum -f draft.txt --no-spacing --disable loan --ignore 됬 --words words.txt
```

The `--words` file lists one protected word per line (text after `#` is a comment).

The exit code is 1 when something is detected, 0 when nothing is, and 2 when a file cannot be read or written.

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

## Rules (as of 0.4.0, about 2,500)

<table>
<tr>
<th width="300" align="left">Category</th>
<th width="700" align="left">Examples</th>
</tr>
<tr><td>되/돼 and inflected forms</td><td>됬→됐, 치뤘다→치렀다, 담궜다→담갔다, 서슴치→서슴지</td></tr>
<tr><td>Adverbs</td><td>곰곰히→곰곰이, 깊숙히→깊숙이, 여지껏→여태껏</td></tr>
<tr><td>Nouns and idioms</td><td>윗층→위층, 눈꼽→눈곱, 순대국→순댓국, 실업율→실업률</td></tr>
<tr><td>Endings</td><td>할께→할게, 하던지 말던지→하든지 말든지, 책이예요→책이에요</td></tr>
<tr><td>Past tense final consonants</td><td>봣다→봤다, 먹엇다→먹었다, 모르겟다→모르겠다</td></tr>
<tr><td>Particles and roles</td><td>책를→책을, 서울으로→서울로, 학생으로써→학생으로서, 하므로써→함으로써</td></tr>
<tr><td>Spacing</td><td>할수있다→할 수 있다, 너때문에→너 때문에, 하지않다→하지 않다, 두번째→두 번째, 해야한다→해야 한다</td></tr>
<tr><td>Loanwords (WARNING)</td><td>메세지→메시지, 컨텐츠→콘텐츠</td></tr>
<tr><td>Context dependent (WARNING)</td><td>바램, 일부로, 잊혀지다, 뒤쳐지다</td></tr>
</table>

Auxiliary verbs that Korean orthography also allows to be written without a space (`먹어보다`, `할만하다`, etc.) are not treated as errors.
The full list is in the rule tables of `matchum.py`.

### What it does not cover

- Spellings that depend on meaning (로서/로써, 맞추다/맞히다, 든지/던지, etc.) are covered only partly, where the neighboring words tell them apart.
- Errors with no registered rule
- Sentence-level grammar, word order and style

## About the rule data

The correction pairs were written with reference to the current Korean orthography, the standard language rules and the loanword orthography. The correction messages are original.
The package does not contain external dictionaries or corpora. Public dictionaries and corpora were used for comparison when reviewing the rules.
The rules of this library are not rulings of an official body and may differ from the actual standard when the norms are revised.

## Reporting problems and contributing

Please report wrong corrections (false positives) and missed errors as GitHub issues.
Whether and when issues and pull requests are answered or accepted is up to the maintainer.

<details>
<summary><b>Rights in contributions</b></summary>
<br>

By submitting an issue, pull request, rule data, code, documentation or similar ("contribution") to this repository, the contributor is deemed to agree to the following.

1. The contribution is distributed under this project's MIT License, and the maintainer may modify, redistribute and relicense it.
2. The contributor has the right to submit the contribution, and it does not infringe the copyrights, patents, trade secrets or other rights of third parties.
3. The contributor does not submit explanations, example sentences or data copied from other dictionaries, spell checkers, websites, books or similar.
4. If a dispute with a third party arises from a contribution, the contributor is responsible for it.
5. The contributor may not demand payment or attribution for a contribution. The maintainer decides whether and how it is used.

The Korean text is in [README.ko.md](https://github.com/sjw0328/matchum/blob/main/README.ko.md).

</details>

<details>
<summary><b>Reporting a false positive or a missed error</b></summary>
<br>

Please include in the issue:

- The input sentence
- The actual result (output of `matchum --json "sentence"`)
- The expected result and the reason

Do not post sentences that contain personal or sensitive information.

</details>

<details>
<summary><b>Adding rules</b></summary>
<br>

1. Most rules are one line, `(wrong spelling, correction[, options])`, in the dictionary-style rule tables of `matchum.py`.
2. If the wrong spelling can appear as part of another normal word, use the `word_start` or `exceptions` option.
3. Put spellings that can be right depending on context in the `_CONTEXT` table (WARNING).
4. Write the correction message yourself.
5. Add examples to `CASES` (corrections) and `CLEAN` (false positive guards) in `test_matchum.py`.

</details>

<details>
<summary><b>Tests</b></summary>
<br>

```bash
pip install pytest
pytest
```

</details>

### Security reports

For anything that looks like a security problem, please use the contact in [SECURITY.md](https://github.com/sjw0328/matchum/blob/main/SECURITY.md) instead of a public issue.

- This project is maintained by one person on a non-profit basis.
- Whether and when reports are answered or fixed is up to the maintainer. There is no fixed handling period.
- Fixes may be made only in the latest version.

This software is provided "AS IS" under the MIT License.

## No affiliation

This project is not affiliated with the National Institute of Korean Language, NAVER or the `py-hanspell` project, and has not been approved or supported by them.
The names mentioned belong to their respective owners.

<a name="변경-이력"></a>

## Changelog

### 0.4.0

- Rules expanded from about 1,200 to about 2,500 (inflected forms, adverbs, vocabulary, 사이시옷, idioms, loanwords, endings, spacing)
- New ending rules: `-이어도/-이어야`, `-더라고`, `돼도`, `잔치를 벌이다`, `마음을 졸이다`, `화를 삭이다`, and more
- New spacing rules: `-ㄹ수록`, `-ㄹ지`, `-ㄴ 지 3년`, `-는 데에`, `몇 년`, `수십 명`, `그때·이곳`, `마음속`, attaching `까지·마다`, `너무 좋다`, and more
- Candidates that overlapped with normal spellings such as `확고히`, `세무서와` and `머무릅니다` were removed or given exceptions after comparison with public corpora and a dictionary word list
- Added a test that the correction of a word rule is not changed again by another rule

### 0.3.0

- **False positives fixed**: normal spellings were being changed, such as `분들께→분들게`, `유통채널→유통째널`, `방역활동→방역할동`, `말께→말게`, `실수도→실 수도`, `묻지마→묻지 마`, `나카지마→나카지 마`
- Added a word boundary check, so a wrong spelling that spans the joint of two words is not corrected
- Removed rules that changed dictionary words such as `꼽슬꼽슬` and `혼꾸멍나다`; fixed rules that corrected to a wrong form, such as `감기가 낳지`
- New rules: past tense final consonants (`봣다`), particles (`책를`), 로서/로써, `-이었-/-이에요`, `-려고`, `-어야 하다`, `-게 되다`, spacing of dependent nouns and units, 사이시옷, and more
- Added `fix()`, `Checker(words=, skip=)` and group names for `disabled`
- Command line: several files, `--fix`, `--diff`, `--github`, `--errors-only`, `--no-spacing`, `--ignore`, `--disable`, `--words`
- Added a pre-commit hook
- Support for text with decomposed letters (NFD, for example from macOS), faster checking
- When a warning and a correction overlap, the correction now takes priority
- A sentence ending in `않되` is now corrected to `안 돼` instead of `안 되`

<details>
<summary><b>0.2.0</b></summary>
<br>

- Rules expanded from about 230 to about 770 (inflected forms, adverbs, vocabulary, 사이시옷, -율/-률, loanwords, endings, spacing)
- Included some of the standard/non-standard pairs still in use from the 1988 standard language rules (Ministry of Education notice)
- New spacing rules: `때문`, `-ㄹ 수밖에`, `것 같다`, `-지 않다`, `-고 싶다/있다`, attaching particles, and more
- Fixed false positives in existing rules (`전문가만이`, `계속비로서`, `보잘것없다`, `깔때기`, `껄껄`, `구지레하다`, etc.)
- The position right after a digit now counts as the start of a word (prevents a false positive on `1일부로`)

</details>

<details>
<summary><b>0.1.1 (2026-10-14)</b></summary>
<br>

- Particles in correction messages now match the final consonant (`'며칠'이`, `'안 되'가`)
- Added a spacing rule for `안 하다` (안하기로 → 안 하기로)
- Detects the form `-ㄹ께라고` (연락할께라고 → 연락할게라고)
- Fixed exception words being applied wrongly inside other words (끝날것 → 끝날 것)
- Fixed package settings so the README shows on the PyPI page

</details>

<details>
<summary><b>0.1.0 (2026-10-13)</b></summary>
<br>

- First public version (234 rules, py-hanspell compatibility layer, command line tool)

</details>

## Citation

Archived on Zenodo. See `CITATION.cff` in the repository ("Cite this repository" on the right side of GitHub).

- DOI for all versions: [10.5281/zenodo.23531936](https://doi.org/10.5281/zenodo.23531936)
- DOI for 0.1.3: [10.5281/zenodo.23531937](https://doi.org/10.5281/zenodo.23531937)

## License

MIT License (see the LICENSE file in the repository)

This software is provided "AS IS", without any express or implied warranty, including merchantability, fitness for a particular purpose and non-infringement.
The author and contributors are not liable for damages or disputes arising from the use of or inability to use this software.
If you use the results for document submission, publishing, exams, legal or official documents or similar, you are responsible for the outcome.

## Author

Juwon Seo (OMEGA SYSTEMS) · [GitHub @sjw0328](https://github.com/sjw0328) · <https://pinnn.me/@seodes105>
