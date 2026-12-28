<a id="korean"></a>

# 축구 라인업 웹페이지

**웹 기초 실습**　HTML　[코드](#코드-따라-읽기)　[English](#english)

선발 명단에서 포지션을 고르면 해당 선수들의 소개 페이지로 이동합니다. HTML 파일 다섯 개와 로컬 이미지를 상대 경로로 연결한 초기 실습입니다.

<p align="center"><a href="main.html"><img src="best11.png" width="360" alt="메인 페이지에서 사용한 선발 라인업 이미지"></a></p>

[첫 화면](main.html) &nbsp; / &nbsp; [공격](fw.html) &nbsp; / &nbsp; [미드필드](mf.html) &nbsp; / &nbsp; [수비](df.html) &nbsp; / &nbsp; [골키퍼](gk.html)

저장소를 내려받고 같은 폴더에서 <code>main.html</code>을 열면 포지션별 페이지를 탐색할 수 있습니다.

### 코드 따라 읽기

| 순서 | 파일 | 역할과 다음 단계 |
|---|---|---|
| 1 | [main.html](main.html) | 메인 화면에서 포지션 페이지로 향하는 링크를 읽습니다. |
| 2 | [gk.html](gk.html) | 골키퍼 페이지의 이미지 경로와 메인 페이지로 돌아가는 연결을 확인합니다. |
| 3 | [df.html](df.html) | 수비수 페이지입니다. 같은 방식으로 mf.html과 fw.html도 비교합니다. |
| 4 | [mf.html](mf.html) | 미드필더 정보와 이미지가 HTML에 직접 들어가는 정적 페이지입니다. |
| 5 | [fw.html](fw.html) | 공격수 페이지입니다. HTML 수정 후 브라우저를 새로고침해 결과를 확인합니다. |

[기존 상세 튜토리얼과 원문](README.original.md)도 함께 보존했습니다.

<details><summary><b>페이지 이동과 이미지 연결 구조</b></summary>

![축구 웹사이트 탐색 구조](docs/flowcharts/football.png)

<sub>[SVG](docs/flowcharts/football.svg)</sub>

### 사이트 구성

사이트는 여러 정적 페이지로 구성되어 있습니다. 메인 페이지는 라인업을 소개하고, 링크는 독자를 포지션별 페이지로 안내합니다. 각 페이지는 HTML 구조와 로컬 경로로 참조하는 선수 이미지를 함께 사용합니다. 사이트를 구동하는 Python 애플리케이션은 없습니다. 아래의 선택적 서버는 브라우저에 파일을 제공하는 역할만 합니다.

페이지와 자산을 연결하는 방법을 익히기 위한 실습으로, 데이터를 바탕으로 라인업을 생성하는 기능은 포함하지 않습니다. 축구 콘텐츠는 탐색 구조에 구체적인 주제를 부여합니다. Sangheon Park가 초기 웹 개발 실습으로 제작했습니다.

</details>

<details><summary><b>로컬에서 열기와 원본 출처</b></summary>

브라우저에서 [main.html](main.html)을 열어 살펴볼 수 있습니다. 로컬 서버를 이용하려면 다음 명령으로 저장소 파일을 제공하면 됩니다.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

서버를 시작한 뒤 `http://127.0.0.1:8000/main.html`을 열면 사이트를 볼 수 있습니다.

포지션별 페이지는 [gk.html](gk.html), [df.html](df.html), [mf.html](mf.html), [fw.html](fw.html)입니다. 선수 이미지와 기타 제삼자 자산의 권리는 원래 권리자에게 있습니다.

구현이 궁금하다면 `main.html`에서 포지션 링크 하나를 따라가며 해당 페이지의 이미지 참조를 살펴보면 좋습니다. 사이트를 열거나 서버로 제공할 때는 원래 폴더 구조를 유지해야 합니다. 상대 링크는 페이지와 이미지가 놓인 위치에 따라 달라집니다. 빌드 도구나 백엔드를 도입하지 않고도 HTML 파일 하나만 수정해 해당 페이지를 실험할 수 있습니다.

로컬 서버 명령은 내 컴퓨터에서 사이트를 살펴보기 위한 선택지입니다. 배포 단계에 해당하지 않으며, 호스팅 서비스나 실시간 축구 데이터를 제공하는 기능은 추가하지 않습니다.

파일과 경로는 점검했습니다. 여러 브라우저 간 호환성이나 접근성 검토는 완료하지 않았으며, 이 저장소는 GitHub Pages로 배포되어 있지 않습니다.

[원본 저장소](https://github.com/sangheon47/fifaweb). 원래 이력과 저작자 표기를 유지합니다.

---

</details>

---

<a id="english"></a>

## Football lineup pages

[한국어](#korean)　[Code walkthrough](#code-walkthrough)

An early HTML exercise in relative links and local images. Open main.html in a local copy to move between the lineup and the four position pages.

### Code walkthrough

| Step | File | Role and next step |
|---|---|---|
| 1 | [main.html](main.html) | Start with links from the main page to each position. |
| 2 | [gk.html](gk.html) | Inspect goalkeeper images and navigation back to the main page. |
| 3 | [df.html](df.html) | Inspect defenders, then compare the same structure in mf.html and fw.html. |
| 4 | [mf.html](mf.html) | Midfielder information and images are embedded in a static HTML page. |
| 5 | [fw.html](fw.html) | This is the forward page; refresh the browser after editing HTML to inspect the result. |

The [original tutorial and documentation](README.original.md) remain available in full.

<details><summary><b>Implementation notes and references</b></summary>

### What is in the site

The site is organised as a set of static pages. The main page introduces the lineup, and links take the reader to the position pages. The pages combine HTML structure with locally referenced player images. There is no Python application behind the site; the optional server below only serves the files to a browser.

The exercise focuses on connecting pages and assets. It does not include data-driven lineup generation. The football content gives the navigation a concrete subject. It was created by Sangheon Park as an early web-development exercise.

</details>

<details><summary><b>Viewing the project</b></summary>

You can explore the site by opening [main.html](main.html) in a browser. To view it through a local server, use:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Once the server is running, you can view the site at `http://127.0.0.1:8000/main.html`.

The position pages are [gk.html](gk.html), [df.html](df.html), [mf.html](mf.html) and [fw.html](fw.html). Player images and other third-party assets retain their original ownership.

To understand the implementation, begin with `main.html`, follow one position link and inspect the image references in that page. Keep the original folder layout when opening or serving the site; relative links depend on where the pages and images sit. Editing one HTML file is enough to experiment with that page without introducing a build tool or backend.

The local-server command lets you view the site on your own computer. It is not a deployment step and does not provide a hosted service or add live football data.

The files and their paths have been inspected. A cross-browser or accessibility review has not been completed, and this repository is not deployed through GitHub Pages.

[Original repository](https://github.com/sangheon47/fifaweb). Original history and attribution are retained.

</details>

---

[박상헌 포트폴리오](https://github.com/oldprize47-SH)　[처음으로 ↑](#korean)
