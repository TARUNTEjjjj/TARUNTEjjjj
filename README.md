<!--
  The images below are generated: edit profile.json (banner text, tech stack) and run
  `python3 scripts/build.py` locally to redraw the banner and stack. The activity card is
  not shown here; scripts/build.py explains how to preview it or bring it back.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Tarun Tej — 3D maps, scientific software and AI code review" src="assets/header-light.svg" width="100%">
</picture>

## About me

I’m Tarun Tej. I build interactive maps and scientific tools with **TypeScript, WebGL2, Python and C++20**. My projects range from exploring a city in 3D to checking the last digit of a repeating decimal. I also build native macOS tools with SwiftUI.

At Outlier and Mercor, I compare model responses, review AI-generated code and design prompts that expose reasoning errors. I’m interested in opportunities in scientific computing, machine learning, systems programming, interactive graphics and AI evaluation.

[Portfolio](https://tarun-tej.pages.dev/) · [Repositories](https://github.com/TARUNTEjjjj?tab=repositories) · [Contribution grid](https://github.com/TARUNTEjjjj?tab=overview#js-contribution-activity-description)

## StormSignal · From globe to street level

[![Chennai at zoom 16.7 in StormSignal, showing mapped buildings around Jawaharlal Nehru Stadium](assets/stormsignal-chennai.png)](https://stormsignal-weather.pages.dev/)

[Open StormSignal](https://stormsignal-weather.pages.dev/) · [Review the changes](https://github.com/TARUNTEjjjj/stormsignal/compare/16ec1bb7933b49374c26ac3d31d3076a44fcd377...7ec61d2b4e5d2189f78f32aed7fd77e65bbb2814) · [Map coverage and tests](https://github.com/TARUNTEjjjj/stormsignal/blob/main/docs/street-map-and-capacity.md)

Open **Full workspace → Explore 3D buildings**. Zoom to level 20, switch between the tilted and overhead views, then return to the globe. The street map uses [OpenFreeMap](https://openfreemap.org/), [OpenMapTiles](https://openmaptiles.org/) and [OpenStreetMap](https://www.openstreetmap.org/copyright). Building coverage varies and heights may be estimated.

I spread out automatic warning checks and limited the number of simultaneous requests to upstream feeds. When India’s SACHET service returns an HTML index, StormSignal checks the linked XML bulletins before showing a warning. It flags stale regional coverage as unverified.

<details>
<summary>Globe view and verification</summary>

[![StormSignal’s weather globe showing NASA imagery over North America](https://raw.githubusercontent.com/TARUNTEjjjj/stormsignal/main/docs/images/aurora-globe-desktop.jpg)](https://stormsignal-weather.pages.dev/)

The globe uses three.js, custom shaders and NASA imagery. Data saver mode skips the 3D scene and background polling. Offline mode keeps dated briefings available.

I ran 890 automated tests and checked the live Chennai view with a mouse and emulated touch. The warning parser now spends less time reading unrelated districts while still validating the whole XML document. In a local Worker test, average CPU time on a 1 MB feed fell from 16.0 ms to 5.9 ms. Cold starts can take longer.

The warning handler also passed a local test of 25,000 follow-up requests over 35 seconds with simulated providers. These tests measure specific parts of the app. Live user capacity depends on the network, device graphics and data providers. [Measurements and limitations](https://github.com/TARUNTEjjjj/stormsignal/blob/main/docs/deployment.md)

</details>

## Interactive projects

The live links open the published builds. Vedaris is still in preview while device and accessibility checks are pending.

| Project | Recent work | Try it |
| --- | --- | --- |
| [Attention Atlas](https://github.com/TARUNTEjjjj/attention-atlas) | Step through a network, switch to a top view and recover the scene after a graphics reset. | [Live](https://attention-atlas.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/attention-atlas/compare/f992ecc9eee0ad89a7340fa8d36e6f884b60693f...9b909dffc41f75f0fcae650f8d415e4e974dc9fc) |
| [Avenquellis](https://github.com/TARUNTEjjjj/avenquellis-web) | Restore the 3D camera, cancel question generation and recover offline files. Hosted grading and handwriting share a daily AI allowance. | [Live](https://avenquellis.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/avenquellis-web/compare/8a1686961fa1a8dd353000144ddb61b20d9e17ea...496c6bfbb250d41024d612bd19950fbd6899eff8) |
| [Axiom SAT Math](https://github.com/TARUNTEjjjj/axiom-sat) | Resume one-finger rotation after a pinch and keep timed grading consistent across tabs. [Merged update](https://github.com/TARUNTEjjjj/axiom-sat/pull/18) | [Live](https://axiom-sat.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/axiom-sat/compare/2e4536c1aeaeaed75858c9bc53a7a810b0ae576f...912476a84b874aa77d9382de303e95977358db18) |
| [Forge Learning Academy](https://github.com/TARUNTEjjjj/forge-learning-academy) | Pause the 3D map offscreen and recover the Python runtime after a failed file check. All 16 hosted Python scenarios passed. | [Live](https://forge-learning-academy.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/forge-learning-academy/compare/22a4d485dc9ab3fb47b0bb37b98bddad6eb6d4b2...3875134e8c431561bb11745766b660b9ef5e0914) |
| [Neural Math Lab](https://github.com/TARUNTEjjjj/neural-math-lab) | Explore 3D loss surfaces and track lessons across tabs in the same browser. The Python implementation includes numerical gradient checks. | [Live](https://neural-math-lab.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/neural-math-lab/compare/d0e6425e84960c526211d4a8a279e00367087e6a...8645226cca6fe257b9fd18769d89e3b5d6e14b5e) |
| [3D Portfolio](https://github.com/TARUNTEjjjj/tarun-tej-portfolio) | Orbit with the keyboard and keep filters through reloads. The optional compressed 3D library transfer fell from 422 KB to 140 KB. | [Live](https://tarun-tej.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/tarun-tej-portfolio/compare/962aff2d21acf794089000bcf7966bb34c969ae6...55e94975bd5964187684583a49f0635a505dedef) |
| [Vedaris JEE](https://github.com/TARUNTEjjjj/vedaris-jee) | Saved papers and figures survive app updates when their content is unchanged. Submission counts follow edits. Paper choices and subject scores have accessible descriptions. All 45 automated browser checks passed. Human reviews are pending. | [Preview](https://5aad7ac5.vedaris-jee.pages.dev/) · [Diff](https://github.com/TARUNTEjjjj/vedaris-jee/compare/9da6c5eeaada5181807072775df897186c56becc...13e5822ce23568ead3c27ea6d8eef233143a0fe3) |

## Systems, mathematics and developer tools

| Project | What changed |
| --- | --- |
| [PocketKV](https://github.com/TARUNTEjjjj/pocketkv) | Reused a snapshot buffer while checking individual records and made the CLI report invalid arguments and failed writes consistently. [Diff](https://github.com/TARUNTEjjjj/pocketkv/compare/c08a14534314fe371c1010c8dd4d80d6e59960bc...8547eb07397cd026b0daf6508c547517c0a33d52) |
| [AxiomMath](https://github.com/TARUNTEjjjj/axiom-math) | Fixed recurring decimals whose cycles end exactly at the 64-digit limit and checked concurrent evaluation. [Diff](https://github.com/TARUNTEjjjj/axiom-math/compare/1e70df03a9e92d543b82e5cc4ca7b4b4bd9c14db...6f616cae4a27a942e90cdc76c3a181d0ced214e8) |
| [Avenquellis Question Engine](https://github.com/TARUNTEjjjj/avenquellis-question-engine) | Separated practice questions from solution validation. Compared 25,000 seeded results with the previous implementation. [Diff](https://github.com/TARUNTEjjjj/avenquellis-question-engine/compare/13a3f1216cd9764fd2669d4331f0d2bb379eff47...0832c6354550778d8bd735d279cd744f4079c374) |
| [Avenquellis Proof Grader](https://github.com/TARUNTEjjjj/avenquellis-proof-grader) | Stopped unnecessary work when a client disconnects and rejected truncated messages before diagnostics. [Diff](https://github.com/TARUNTEjjjj/avenquellis-proof-grader/compare/5bf9f5cefceb19b516393ba877489bc82360e008...b75e5c0879c97795ffaeab9e3d785b02b141a2c5) |
| [Forge for Mac](https://github.com/TARUNTEjjjj/forge-macos) | Bounded journal lookups, added cancellation and clarified which drafts a backup omits. Tested search with 20,000 saved sessions. [Diff](https://github.com/TARUNTEjjjj/forge-macos/compare/3834557a6598495f2a74b6d2dcdda1970ba537cf...89b881bda438dce766c35af8697547af5f486803) |
| [Fraction.js · my fork](https://github.com/TARUNTEjjjj/Fraction.js) | Corrected negative half ties in `roundTo`, checked TypeScript overloads and made repeat builds reproducible. These changes are in my fork. [Diff](https://github.com/TARUNTEjjjj/Fraction.js/compare/9aa0f355e5d6c25d10bce7a7ab25a3a4bd074942...92b00931707941d7f677025c240e8655ba8cb5cc) |

## Selected contributions

- **mathjs** — I reported that `1 m to cm + 2 m to km` failed to parse. A maintainer merged a fix into the `v16` branch with regression tests for both `to` and `in`. [My report](https://github.com/josdejong/mathjs/pull/3747#discussion_r4604486082) · [Maintainer’s acknowledgment](https://github.com/josdejong/mathjs/issues/1305#issuecomment-7017071324) · [Merged fix and tests](https://github.com/josdejong/mathjs/pull/3880)
- **Chart.js 4.6.3** — I suggested testing that an axis keeps ticks whose label callback returns `0`, an empty string, an empty array, or a multiline label. A maintainer added the regression test, and the change shipped in 4.6.3. [My review](https://github.com/chartjs/Chart.js/pull/12401#discussion_r4604534084) · [Maintainer’s test](https://github.com/chartjs/Chart.js/pull/12401#issuecomment-7224419849) · [Release notes](https://github.com/chartjs/Chart.js/releases/tag/v4.6.3)
- **Marked** — I found a Markdown parser change that silently replaced a literal tab inside a quoted code block. The merged fix includes an exact-output regression test based on my example. [My review](https://github.com/markedjs/marked/pull/4222#discussion_r4604204966) · [Author’s fix and test](https://github.com/markedjs/marked/pull/4222#discussion_r4604733319)
- **StormSignal** — I fixed warning cancellations that could hide a different alert, preserved the highest severity when combining duplicates, and corrected incomplete map outlines and the 24-hour forecast comparison. [Merged changes and regression tests](https://github.com/TARUNTEjjjj/stormsignal/pull/38)

<details>
<summary>More upstream reviews and acknowledgments</summary>

- **mathjs expression trees** — In an AI-assisted review, I found that `reassociate` skipped sums inside arrays and other nested expressions. I also reported two errors in the TypeScript declarations. The maintainer fixed all three on the PR branch. [My review](https://github.com/josdejong/mathjs/pull/3805#pullrequestreview-5944552169) · [Maintainer’s confirmation](https://github.com/josdejong/mathjs/pull/3805#issuecomment-7004421320)
- **Chart.js** — I checked which points survive when a chart’s final bucket contains tied minima or maxima. The PR author added tests for ties and for extrema arriving in either order. [My review](https://github.com/chartjs/Chart.js/pull/12341#discussion_r4604533708) · [Author’s follow-up](https://github.com/chartjs/Chart.js/pull/12341#discussion_r4752455411)
- **Apache ECharts** — I supplied the Kathmandu case that exposed a missing date-axis tick after a historical time change. The author added the case to the tests and corrected how the axis resets to midnight. [Fix and regression test](https://github.com/apache/echarts/pull/21832#discussion_r4616135905)
- **date-fns** — I suggested historical Monrovia and Dublin dates that exposed a sign error in timezone offsets. The author added both to the regression suite. [Author’s test results](https://github.com/date-fns/date-fns/pull/4461#discussion_r4610347806)
- **Mermaid** — I reported that square brackets in flowchart labels parsed differently depending on the node shape. The PR author documented the lexer fix and five tests for trapezoid and ellipse labels. [Review and follow-up](https://github.com/mermaid-js/mermaid/pull/8812#discussion_r4706719196)

</details>

## Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img alt="Tech stack: Python, C++, C, TypeScript, JavaScript, SwiftUI, React, WebGL2 / GLSL, WebAssembly, HTML5, CSS, NumPy, pandas, PyTorch, scikit-learn, CMake, Node.js, Git, GitHub" src="assets/stack-light.svg" width="100%">
</picture>

## GitHub activity

[View my contribution history](https://github.com/TARUNTEjjjj?tab=overview#js-contribution-activity) · [Browse my pull requests](https://github.com/pulls?q=is%3Apr+author%3ATARUNTEjjjj) · [Profile renderer and tests](https://github.com/TARUNTEjjjj/TARUNTEjjjj)

GitHub keeps the contribution calendar below this profile up to date. I also maintain the tools that draw the banner and technology cards. The latest changes catch incomplete pagination, duplicate dates and invalid counts before a snapshot is used.

<p align="right"><sub>Cards drawn by <a href="scripts/build.py">scripts/build.py</a> · most logos via <a href="https://simpleicons.org">Simple Icons</a> (C++, Python and pandas: their owners' official logos); HTML5 logo by W3C and Git logo by Jason Long, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a> · <a href="THIRD_PARTY_NOTICES.md">all credits</a></sub></p>

<details>
<summary>Preview and validate profile cards locally</summary>

Run `python3 scripts/build.py --check` to render and validate the banner and
stack without changing files. Use `--output-dir /path/to/preview` for a separate
preview directory, and `--data scripts/sample-stats.json` to include activity
cards without network access; that sample shows the snapshot format. A `--data`
preview goes to `preview/`, which git ignores, unless `--output-dir` names
another directory, and never into `assets/`. `--today YYYY-MM-DD` chooses the
day, by default the snapshot's last one. The chosen day bounds contribution
calendar totals and streaks; other aggregate counts retain the snapshot values.
All cards are rendered and checked as SVG before any are written, and individual
files are replaced atomically. `python3 -m unittest discover -s tests -v` exercises
these offline paths; pull requests run the same checks without a write token.

</details>

## GitHub resource collection

Explore the project-specific [resource catalog](resources/README.md): curated references, star-ranked discovery, dated source metadata, cached failure recovery and an optional read-only server API. The catalog snapshot is updated manually rather than by scheduled GitHub Actions; hosted sites still follow their existing deployment process.
