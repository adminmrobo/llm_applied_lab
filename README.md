**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# LLM 공식에서 GPT-6까지 · 응용편

「LLM 공식에서 GPT-6까지」 본편 뒤에 잇는 응용편 연구실 해설입니다. 비전공 독자가 버튼을 눌러 보며 따라오도록 만들었습니다. 목차: [index.html](https://adminmrobo.github.io/llm_applied_lab/)

| 편 | 제목 | 형식 | 페이지 |
|---|---|---|---|
| A1 | RAG 연구실 — 사서가 찾아온 문장으로 LLM이 답한다 | 1:1 대결 (초파리 vs 주판봇) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.html) |
| A2 | 미세조정 연구실 — 회사의 답변 양식을 몸에 익히는 LLM | 팀 대항전 3라운드 (초파리·시아 vs 주판봇·모아) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.html) |
| A3 | 평가 연구실 — 「10문항 중 9개」는 얼마나 믿을 만한가 | 개인전 리그 4인, 미공개 X1~X3 블라인드 심사 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.html) |
| A4 | 에이전트 연구실 — 도구를 쓰고, 확인하고, 멈출 줄 아는 AI | 협동 레이드 (여섯 식구 전원, 한 명씩 빼 보기) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.html) |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 편마다 구성
- **A1**: LLM 혼자 답하기 → 키워드 검색 → 임베딩과 코사인 유사도 → 청크와 상위 k개 → RAG 완성. 대결 「글자로 찾을까, 뜻으로 찾을까」(주판봇 승, 3/8 대 7/8).
- **A2**: 퓨샷 예시 → 지도 미세조정(손실 −ln p와 무게 고치기) → 학습률·에포크·기록 실수(과적합) → LoRA. 팀 대항전: 정확도 11 대 12, 호출당 글자 432 대 26, 규칙이 바뀐 날 3 대 0 → 미세조정 팀 2:1.
- **A3**: EM·F1 → 블라인드 쌍대 비교와 엘로 점수 → LLM 심판의 위치·길이 편향 → 신뢰구간과 문항 수. 리그: 사람 심사 1위 모아(22승), 초파리·주판봇 공동 2위(18승), 한 번 본 LLM 심판의 1위는 주판봇.
- **A4**: 도구 호출 → ReAct 고리와 걸음 예산 → 곱해지는 실수와 확인 → 프롬프트 주입과 세 겹 안전장치. 레이드: 시아(확인)가 빠지면 기대 해결 5.64 → 4.13건으로 가장 크게 무너짐.

가상 회사 Pebble Lamp Co.의 문서·문의·주문·답변·심사표는 모두 설명용 예시 데이터입니다.

## 폴더
- `A?_*.html` — 한 파일로 완결된 해설 페이지 (지식 색인 `#kg`, 온톨로지·서지 꾸러미 `#export`, 픽셀 깨짐 보정 코드 px-fix v1 포함)
- `src/shared/` — A2~A4 공용 틀 (스타일, 캐릭터·용어·퀴즈·지식 색인·꾸러미 스크립트, 조립 `build_page.py`, 지식 색인 도구 `kgkit.py`)
- `src/A2`~`src/A4` — 편마다 `body.html`(본문), `page.js`(실험), `core.js`(계산, node로 검산 가능), `gen.py`·`data.json`(예시 데이터), `kg_def.py`(지식 색인·서지), `sprites.txt`(쓰는 표정 그림)
- `src/verify_numbers.js` — 본문에 적은 숫자 105개를 다시 계산해 확인 (`node src/verify_numbers.js`)
- `docs/` — 그림 명세서·표지 지시문(`IMG_COVER_A2_A4.md`), 페르소나 평가(`PERSONA_A2_A4.md`), A1 문서
- `genspark_A1`~`genspark_A4` — Genspark 그림 요청문, `genspark_refs/` — 참고 그림 8장과 공통 블록
- `kg/` — 편마다 지식 그래프 JSON

## 만들기
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1은 `src/build.py`(옛 방식)로 만듭니다.

## 출처
- A1: Lewis 외 (2020) RAG · Johnson 외 FAISS · LangChain RetrievalQA · ML Tut RAG 인포그래픽
- A2: Hu 외 (2021) LoRA · Ouyang 외 (2022) InstructGPT · Brown 외 (2020) GPT-3
- A3: Rajpurkar 외 (2016) SQuAD · Zheng 외 (2023) LLM-as-a-Judge · Chiang 외 (2024) Chatbot Arena
- A4: Yao 외 (2023) ReAct · Schick 외 (2023) Toolformer · Greshake 외 (2023) 간접 프롬프트 주입

캐릭터 그림: adminmrobo/fruitfly-lab-expressions (캐릭터 설정·그림 저작권 안상선)

글 · 안상선 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (주)M-Robo 대표

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo

---

<a id="en"></a>

# From the LLM Formula to GPT-6 · Applied series

A lab-guide applied edition that follows the main series "From the LLM formula to GPT-6." Built so non-specialist readers can press the buttons and follow along. Table of contents: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.en.html)

| chapter | Title | Format | Pages |
|---|---|---|---|
| A1 | RAG Lab — the LLM answers from sentences the librarian fetched | 1-on-1 showdown (Fruit Fly vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.en.html) |
| A2 | Fine-tuning Lab — teaching an LLM to take on a company's answer format | Team match, round 3 (Fruit Fly & Sia vs AbaBot & Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.en.html) |
| A3 | Evaluation Lab — How much can you trust "9 out of 10 right"? | Individual league, 4 players, blind judging of secret X1–X3 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.en.html) |
| A4 | Agent Lab — An AI that uses tools, checks itself, and knows when to stop | Co-op raid (all six members, remove one at a time) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.en.html) |

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you're moved to that language's edition. Opening a translated address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## What each edition covers
- **A1**: LLM answering alone → keyword search → embeddings and cosine similarity → chunks and top-k → complete RAG. Showdown "Find by letters, or by meaning?" (AbaBot wins, 3/8 vs 7/8).
- **A2**: few-shot examples → supervised fine-tuning (loss −ln p and adjusting weights) → learning rate, epochs, and logging mistakes (overfitting) → LoRA. Team match: accuracy 11 vs 12, characters per call 432 vs 26, 3–0 on the day the rules changed → fine-tuning team wins 2:1.
- **A3**: EM and F1 → blind pairwise comparison and Elo scores → position and length bias in LLM judges → confidence intervals and number of items. League: human judges rank Moa first (22 wins), Fruit Fly and AbaBot tie for second (18 wins), and the first place for the LLM judge that was seen once is AbaBot.
- **A4**: tool calls → the ReAct loop and step budget → compounding errors and verification → prompt injection and three layers of safeguards. Raid: without Sia (verification), expected solves drop from 5.64 to 4.13 cases, the biggest collapse.

The documents, inquiries, orders, replies, and scoring sheets from the fictional company Pebble Lamp Co. are all sample data made for explanation.

## Folder
- `A?_*.html` — self-contained lab guide pages (knowledge index `#kg`, ontology & bibliography package `#export`, including the pixel-artifact fix code px-fix v1)
- `src/shared/` — shared frame for A2–A4 (styles, scripts for characters, glossary, quizzes, knowledge index, and package; assembly `build_page.py`; knowledge index tool `kgkit.py`)
- `src/A2`–`src/A4` — per edition: `body.html` (body text), `page.js` (experiments), `core.js` (calculations, verifiable with node), `gen.py` and `data.json` (sample data), `kg_def.py` (knowledge index and bibliography), `sprites.txt` (character images used)
- `src/verify_numbers.js` — recalculates the 105 numbers given in the text (`node src/verify_numbers.js`)
- `docs/` — image specs and cover prompts (`IMG_COVER_A2_A4.md`), persona review (`PERSONA_A2_A4.md`), A1 documents
- `genspark_A1`–`genspark_A4` — Genspark image request texts, `genspark_refs/` — 8 reference images and shared blocks
- `kg/` — knowledge graph JSON for each edition

## Building
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 is built with `src/build.py` (the older method).

## Sources
- A1: Lewis et al. (2020) RAG · Johnson et al. FAISS · LangChain RetrievalQA · ML Tut RAG infographic
- A2: Hu et al. (2021) LoRA · Ouyang et al. (2022) InstructGPT · Brown et al. (2020) GPT-3
- A3: Rajpurkar et al. (2016) SQuAD · Zheng et al. (2023) LLM-as-a-Judge · Chiang et al. (2024) Chatbot Arena
- A4: Yao et al. (2023) ReAct · Schick et al. (2023) Toolformer · Greshake et al. (2023) indirect prompt injection

Character art: adminmrobo/fruitfly-lab-expressions (character design and art copyright Ahn Sangsun)

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 从 LLM 公式到 GPT-6 · 应用篇

这是接在正篇「从 LLM 公式到 GPT-6」之后的应用篇研究室解说。为让非专业读者能点着按钮跟上而制作。目录：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.zh.html)

| 篇 | 标题 | 形式 | 页面 |
|---|---|---|---|
| A1 | RAG 实验室——LLM 根据图书管理员找来的句子作答 | 1:1 对决（果蝇 vs 算盘宝） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.zh.html) |
| A2 | 微调实验室——让 LLM 熟悉公司回答格式 | 团队对抗赛第 3 轮（果蝇·西娅 vs 算盘宝·茉雅） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.zh.html) |
| A3 | 评估实验室 —「10题中9题」到底有多可信 | 个人赛 4 人循环，未公开 X1~X3 盲审 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.zh.html) |
| A4 | 智能体实验室 — 会用工具、会确认、懂得停下的 AI | 协作团队副本（六名成员全员，逐个去掉一人查看） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.zh.html) |

## 语言

本系列可用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，会切换到对应语言版。若以译文地址进入，则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各篇构成
- **A1**：仅靠 LLM 作答 → 关键词检索 → 嵌入与余弦相似度 → 分块与前 k 个 → 完成 RAG。对决「用字找，还是用意思找」（算盘宝胜，3/8 对 7/8）。
- **A2**：少样本示例 → 监督微调（损失 −ln p 与改写权重）→ 学习率、轮数、记录失误（过拟合）→ LoRA。团队对抗赛：准确率 11 比 12，每次调用字数 432 比 26，规则变更当天 3 比 0 → 微调队 2:1 获胜。
- **A3**：EM·F1 → 盲审成对比较与 Elo 评分 → LLM 裁判的位置与长度偏置 → 置信区间与题数。循环赛：人工评审第 1 名茉雅（22 胜），果蝇与算盘宝并列第 2（18 胜），曾经看过的 LLM 裁判第 1 为算盘宝。
- **A4**：工具调用 → ReAct 循环与步数预算 → 相乘的错误与验证 → 提示注入与三道防线。副本：西娅（验证）退出时，预期解题数从 5.64 降到 4.13 件，崩溃最严重。

虚构公司 Pebble Lamp Co. 的文档、咨询、订单、回答、评分表均为说明用的示例数据。

## 文件夹
- `A?_*.html` — 单文件即可完整阅读的解说页（知识索引 `#kg`、本体·文献包 `#export`，内含像素错位修正代码 px-fix v1）
- `src/shared/` — A2~A4 共用框架（样式、角色·术语·测验·知识索引·包脚本、组装 `build_page.py`、知识索引工具 `kgkit.py`）
- `src/A2`~`src/A4` — 每篇的 `body.html`（正文）、`page.js`（实验）、`core.js`（计算，可用 node 验算）、`gen.py`·`data.json`（示例数据）、`kg_def.py`（知识索引·文献）、`sprites.txt`（所用表情图）
- `src/verify_numbers.js` — 重新计算正文中写出的 105 个数字进行核对（`node src/verify_numbers.js`）
- `docs/` — 插图说明书·封面指令（`IMG_COVER_A2_A4.md`）、人物评测（`PERSONA_A2_A4.md`）、A1 文档
- `genspark_A1`~`genspark_A4` — Genspark 插图请求文本，`genspark_refs/` — 参考插图 8 张及公共模块
- `kg/` — 每篇的知识图谱 JSON

## 制作
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 使用 `src/build.py`（旧方式）制作。

## 出处
- A1：Lewis 等 (2020) RAG · Johnson 等 FAISS · LangChain RetrievalQA · ML Tut RAG 信息图
- A2：Hu 等 (2021) LoRA · Ouyang 等 (2022) InstructGPT · Brown 等 (2020) GPT-3
- A3：Rajpurkar 等 (2016) SQuAD · Zheng 等 (2023) LLM-as-a-Judge · Chiang 等 (2024) Chatbot Arena
- A4：Yao 等 (2023) ReAct · Schick 等 (2023) Toolformer · Greshake 等 (2023) 间接提示注入

角色插画：adminmrobo/fruitfly-lab-expressions（角色设定·插画版权 安相善）

文：安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="ja"></a>

# LLMの公式からGPT-6まで · 応用編

「LLMの公式からGPT-6まで」本編に続く応用編の研究室解説です。非専攻の読者がボタンを押しながらついてこられるように作りました。目次：[index.html](https://adminmrobo.github.io/llm_applied_lab/index.ja.html)

| 編 | タイトル | 形式 | ページ |
|---|---|---|---|
| A1 | RAG研究室 — 司書が探してきた文でLLMが答える | 1対1対決（ショウジョウバエ vs アバボット） | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ja.html) |
| A2 | ファインチューニング研究室 — 会社の回答様式を身につけるLLM | チーム対抗戦 3ラウンド（ショウジョウバエ・シア vs アバボット・モア） | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ja.html) |
| A3 | 評価研究室 — 「10問中9問」はどれほど信用できるか | 個人戦リーグ 4人、未公開 X1〜X3 ブラインド審査 | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ja.html) |
| A4 | エージェント研究室 — 道具を使い、確認し、止まることを知るAI | 協力レイド（六人の仲間全員、一人ずつ抜いてみる） | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ja.html) |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切替：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 各編の構成
- **A1**：LLM一人で答える → キーワード検索 → 埋め込みとコサイン類似度 → チャンクと上位k件 → RAG完成。対決「文字で探すか、意味で探すか」（アバボットの勝ち、3/8 対 7/8）。
- **A2**：Few-shot例示 → 教師ありファインチューニング（損失 −ln p と重みの修正）→ 学習率・エポック・記録のミス（過学習）→ LoRA。チーム対抗戦：正解率 11 対 12、呼び出しあたりの文字数 432 対 26、ルールが変わった日 3 対 0 → ファインチューニングチーム 2:1。
- **A3**：EM・F1 → ブラインドの総当たり比較とElo点数 → LLM審判の位置・長さバイアス → 信頼区間と問題数。リーグ：人の審査1位はモア（22勝）、ショウジョウバエとアバボットの同率2位（18勝）、一度見たLLM審判の1位はアバボット。
- **A4**：道具呼び出し → ReActのループと歩数予算 → 掛け算で増える間違いと確認 → プロンプト注入と三重の安全装置。レイド：シア（確認）が抜けると期待解決数 5.64 → 4.13件と最も大きく崩れる。

架空の会社 Pebble Lamp Co. の文書・問い合わせ・注文・回答・審査表は、すべて説明用の例示データです。

## フォルダ
- `A?_*.html` — 一つのファイルで完結する解説ページ（知識索引 `#kg`、オントロジー・書誌パッケージ `#export`、ピクセルずれ補正コード px-fix v1 を含む）
- `src/shared/` — A2〜A4の共通枠（スタイル、キャラクター・用語・クイズ・知識索引・パッケージのスクリプト、組み立て `build_page.py`、知識索引ツール `kgkit.py`）
- `src/A2`〜`src/A4` — 編ごとに `body.html`（本文）、`page.js`（実験）、`core.js`（計算、nodeで検算可能）、`gen.py`・`data.json`（例示データ）、`kg_def.py`（知識索引・書誌）、`sprites.txt`（使う表情画）
- `src/verify_numbers.js` — 本文に書いた数字105個を再計算して確認（`node src/verify_numbers.js`）
- `docs/` — 画像の仕様書・表紙の指示文（`IMG_COVER_A2_A4.md`）、ペルソナ評価（`PERSONA_A2_A4.md`）、A1の文書
- `genspark_A1`〜`genspark_A4` — Genspark用の画像依頼文、`genspark_refs/` — 参考画像8枚と共通ブロック
- `kg/` — 編ごとの知識グラフJSON

## ビルド
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1は `src/build.py`（旧方式）で作ります。

## 出典
- A1：Lewis ほか (2020) RAG · Johnson ほか FAISS · LangChain RetrievalQA · ML Tut RAG インフォグラフィック
- A2：Hu ほか (2021) LoRA · Ouyang ほか (2022) InstructGPT · Brown ほか (2020) GPT-3
- A3：Rajpurkar ほか (2016) SQuAD · Zheng ほか (2023) LLM-as-a-Judge · Chiang ほか (2024) Chatbot Arena
- A4：Yao ほか (2023) ReAct · Schick ほか (2023) Toolformer · Greshake ほか (2023) 間接プロンプト注入

キャラクター画：adminmrobo/fruitfly-lab-expressions（キャラクター設定・画の著作権 アン・サンソン）

文 · アン・サンソン (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo株式会社 代表

---

<a id="uz"></a>

# LLM formulasidan GPT-6 gacha · ilova

«LLM formulasidan GPT-6 gacha» asosiy qismidan keyingi amaliy laboratoriya sharhi. Mutaxassis bo'lmaganlar tugmalarni bosib kuzatishi uchun yaratilgan. Mundarija: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.uz.html)

| -qism | Sarlavha | Shakl | Sahifa |
|---|---|---|---|
| A1 | RAG laboratoriyasi — kutubxonachi topgan jumlalar bilan LLM javob beradi | 1:1 bellashuv (Meva pashshasi va AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.uz.html) |
| A2 | Nozik sozlash laboratoriyasi — javob shaklini tanaga oʻrgatadigan LLM | Jamoa bellashuvi 3-raund (Pashsha va Sia vs AbaBot va Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.uz.html) |
| A3 | Baholash laboratoriyasi — «10 savoldan 9 tasi» qanchalik ishonchli? | Yakkama-yakka liga 4 kishi, yashirin X1~X3 ko'r baholash | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.uz.html) |
| A4 | Agent laboratoriyasi — asbob ishlatadigan, tekshiradigan va toʻxtashni biladigan AI | Hamkorlik reydi (oltala a'zoning hammasi, birma-bir chiqarib ko'rish) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.uz.html) |

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjima tilida ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirishda brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi sahifaga o'tiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tarjima fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qismlar tarkibi
- **A1**: LLM o'zi javob berish → kalit so'z qidiruvi → embedding va kosinus o'xshashligi → bo'laklar va yuqori k ta → RAG tugallandi. Bellashuv «harf bilan topamizmi, ma'no bilan topamizmi» (AbaBot g'olib, 3/8 va 7/8).
- **A2**: Few-shot misollari → nazoratli sozlash (yoʻqotish −ln p va og'irlikni tuzatish) → o'rganish tezligi, davrlar va yozuv xatosi (haddan tashqari moslashish) → LoRA. Jamoa bellashuvi: aniqlik 11 ga 12, chaqiruvga belgi 432 ga 26, qoidalar o'zgargan kuni 3 ga 0 → sozlash jamoasi 2:1.
- **A3**: EM va F1 → ko'r juftlik taqqoslash va Elo ball → LLM hakamining o'rni va uzunlik siljishi → ishonch oralig'i va savollar soni. Liga: inson baholashida 1-o'rin Moa (22 g'alaba), Meva pashshasi va AbaBot 2-o'rinda teng (18 g'alaba), bir marta ko'rgan LLM hakamida 1-o'rin AbaBot.
- **A4**: Vosita chaqirish → ReAct halqasi va qadam byudjeti → ko'paytiriladigan xatolar va tekshirish → prompt inyeksiyasi va uch qatlam xavfsizlik. Reyd: Sia (tekshirish) chiqsa, kutilgan yechim 5.64 → 4.13 ga tushib eng ko'p buziladi.

Xayoliy kompaniya Pebble Lamp Co. ning hujjatlari, so'rovlari, buyurtmalari, javoblari va baholash jadvallari tushuntirish uchun yaratilgan namunaviy ma'lumotlardir.

## Papka
- `A?_*.html` — bitta fayldan iborat tugallangan sharh sahifalari (bilimlar indeksi `#kg`, ontologiya va bibliografiya to'plami `#export`, piksel buzilishini tuzatish kodi px-fix v1 bilan)
- `src/shared/` — A2~A4 uchun umumiy shablon (uslub, qahramonlar, atamalar, viktorina, bilimlar indeksi va to'plam skriptlari, yig'uvchi `build_page.py`, bilimlar indeksi vositasi `kgkit.py`)
- `src/A2`~`src/A4` — har qismda `body.html` (matn), `page.js` (tajriba), `core.js` (hisoblash, node bilan tekshiriladi), `gen.py` va `data.json` (namunaviy ma'lumot), `kg_def.py` (bilimlar indeksi va bibliografiya), `sprites.txt` (ishlatiladigan qahramon rasmlari)
- `src/verify_numbers.js` — matnda yozilgan 105 ta raqamni qayta hisoblab tekshiradi (`node src/verify_numbers.js`)
- `docs/` — rasm spetsifikatsiyasi va muqova ko'rsatmalari (`IMG_COVER_A2_A4.md`), persona baholash (`PERSONA_A2_A4.md`), A1 hujjati
- `genspark_A1`~`genspark_A4` — Genspark rasm so'rovlari, `genspark_refs/` — 8 ta havola rasm va umumiy blok
- `kg/` — har qism uchun bilimlar grafigi JSON

## Yaratish
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 `src/build.py` (eski usul) bilan yaratiladi.

## Manba
- A1: Lewis va boshq. (2020) RAG · Johnson va boshq. FAISS · LangChain RetrievalQA · ML Tut RAG infografikasi
- A2: Hu va boshq. (2021) LoRA · Ouyang va boshq. (2022) InstructGPT · Brown va boshq. (2020) GPT-3
- A3: Rajpurkar va boshq. (2016) SQuAD · Zheng va boshq. (2023) LLM-as-a-Judge · Chiang va boshq. (2024) Chatbot Arena
- A4: Yao va boshq. (2023) ReAct · Schick va boshq. (2023) Toolformer · Greshake va boshq. (2023) bilvosita prompt inyeksiyasi

Qahramon rasmlari: adminmrobo/fruitfly-lab-expressions (qahramon tavsifi va rasmlar mualliflik huquqi Ahn Sangsunga tegishli)

Matn · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# От формулы LLM до GPT-6 · Прикладная часть

Прикладной выпуск лабораторного разбора, продолжающий основной выпуск «От формулы LLM до GPT-6». Сделан так, чтобы читатели без технического образования могли нажимать кнопки и следовать за ходом. Оглавление: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.ru.html)

| Выпуск | Название | Формат | Страница |
|---|---|---|---|
| A1 | Лаборатория RAG — LLM отвечает по фразам, которые нашёл библиотекарь | Дуэль 1:1 (Дрозофила против АбаБота) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.ru.html) |
| A2 | Лаборатория дообучения — LLM, которая усваивает формат ответов компании | Командный турнир, раунд 3 (Дрозофила и Сия против АбаБота и Моа) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.ru.html) |
| A3 | Лаборатория оценки — насколько надёжно «9 из 10»? | Личная лига, 4 участника, слепая экспертиза X1–X3 (засекреченные) | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.ru.html) |
| A4 | Лаборатория агентов — ИИ, который использует инструменты, проверяет себя и умеет остановиться | Совместный рейд (вся шестёрка, поочерёдное исключение) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.ru.html) |

## Язык

Этот цикл доступен на корейском языке (оригинал) и ещё на шести языках.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, либо значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода, страница откроется сразу.
- Можно добавить к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав каждого выпуска
- **A1**: LLM отвечает сам → поиск по ключевым словам → эмбеддинги и косинусное сходство → чанки и топ-k → готовый RAG. Дуэль «Искать по буквам или по смыслу» (побеждает АбаБот, 3/8 против 7/8).
- **A2**: примеры few-shot → контролируемое дообучение (потеря −ln p и корректировка весов) → скорость обучения, эпохи и ошибки записи (переобучение) → LoRA. Командный турнир: точность 11 против 12, символов на вызов 432 против 26, день смены правил 3 против 0 → команда дообучения выигрывает 2:1.
- **A3**: EM и F1 → слепое попарное сравнение и рейтинг Эло → смещения LLM-судьи по позиции и длине → доверительный интервал и число вопросов. Лига: 1-е место по экспертной оценке — Моа (22 победы), 2-е место у Дрозофилы и АбаБота (по 18 побед), а 1-е место у LLM-судьи, которого смотрели один раз, — у АбаБота.
- **A4**: вызов инструментов → цикл ReAct и бюджет шагов → перемножающиеся ошибки и проверка → инъекция промпта и три слоя защиты. Рейд: без Сии (проверка) ожидаемое число решённых упало с 5.64 до 4.13 — самое сильное падение.

Документы, запросы, заказы, ответы и оценочные таблицы вымышленной компании Pebble Lamp Co. — демонстрационные данные для объяснения.

## Папка
- `A?_*.html` — самодостаточные страницы разбора в одном файле (указатель знаний `#kg`, пакет онтологии и библиографии `#export`, код исправления пикселей px-fix v1)
- `src/shared/` — общие шаблоны A2–A4 (стили, скрипты персонажей, терминов, викторин, указателя знаний и пакета, сборка `build_page.py`, инструмент указателя `kgkit.py`)
- `src/A2`–`src/A4` — для каждого выпуска: `body.html` (текст), `page.js` (эксперименты), `core.js` (расчёты, проверяемые в node), `gen.py` и `data.json` (демоданные), `kg_def.py` (указатель знаний и библиография), `sprites.txt` (используемые изображения персонажей)
- `src/verify_numbers.js` — перепроверка 105 чисел из текста (`node src/verify_numbers.js`)
- `docs/` — спецификация изображений и текст обложек (`IMG_COVER_A2_A4.md`), оценка персонажами (`PERSONA_A2_A4.md`), документы A1
- `genspark_A1`–`genspark_A4` — запросы для генерации изображений в Genspark, `genspark_refs/` — 8 эталонных изображений и общие блоки
- `kg/` — JSON графа знаний для каждого выпуска

## Сборка
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 собирается через `src/build.py` (прежний способ).

## Источник
- A1: Lewis и др. (2020) RAG · Johnson и др. FAISS · LangChain RetrievalQA · инфографика ML Tut RAG
- A2: Hu и др. (2021) LoRA · Ouyang и др. (2022) InstructGPT · Brown и др. (2020) GPT-3
- A3: Rajpurkar и др. (2016) SQuAD · Zheng и др. (2023) LLM-as-a-Judge · Chiang и др. (2024) Chatbot Arena
- A4: Yao и др. (2023) ReAct · Schick и др. (2023) Toolformer · Greshake и др. (2023) непрямая инъекция промпта

Изображения персонажей: adminmrobo/fruitfly-lab-expressions (настройки персонажей и авторские права на изображения — Ан Сансун)

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# LLM từ công thức đến GPT-6 · Phần ứng dụng

Đây là phần giải thích phòng thí nghiệm ứng dụng nối tiếp phần chính «LLM từ công thức đến GPT-6». Được làm để độc giả không chuyên có thể bấm thử và đi theo. Mục lục: [index.html](https://adminmrobo.github.io/llm_applied_lab/index.vi.html)

| Phần | Tiêu đề | Hình thức | Trang |
|---|---|---|---|
| A1 | Phòng thí nghiệm RAG — LLM trả lời bằng câu mà thủ thư tìm được | Đối đầu 1:1 (Ruồi giấm vs AbaBot) | [A1_rag_lab.html](https://adminmrobo.github.io/llm_applied_lab/A1_rag_lab.vi.html) |
| A2 | Phòng thí nghiệm tinh chỉnh — LLM học khuôn trả lời của công ty | Đồng đội 3 vòng (Ruồi giấm·Sia vs AbaBot·Moa) | [A2_finetune_lab.html](https://adminmrobo.github.io/llm_applied_lab/A2_finetune_lab.vi.html) |
| A3 | Phòng thí nghiệm đánh giá — «9 trên 10 câu» đáng tin đến đâu | Giải cá nhân 4 người, chấm mù X1~X3 chưa công bố | [A3_eval_lab.html](https://adminmrobo.github.io/llm_applied_lab/A3_eval_lab.vi.html) |
| A4 | Phòng thí nghiệm tác tử — AI biết dùng công cụ, kiểm tra và dừng đúng lúc | Đột kích hợp tác (cả sáu thành viên, thử bỏ từng người) | [A4_agent_lab.html](https://adminmrobo.github.io/llm_applied_lab/A4_agent_lab.vi.html) |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/llm_applied_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc từng phần
- **A1**: LLM trả lời một mình → tìm kiếm từ khóa → embedding và cosine similarity → đoạn văn bản và top-k → hoàn thành RAG. Đối đầu «tìm bằng chữ hay bằng nghĩa» (AbaBot thắng, 3/8 so với 7/8).
- **A2**: Ví dụ few-shot → tinh chỉnh có giám sát (hàm mất mát −ln p và sửa trọng số) → tốc độ học, số epoch, lỗi ghi chép (quá khớp) → LoRA. Đồng đội 3 vòng: độ chính xác 11 so với 12, ký tự mỗi lần gọi 432 so với 26, ngày đổi quy tắc 3 so với 0 → đội tinh chỉnh thắng 2:1.
- **A3**: EM·F1 → so sánh cặp mù và điểm Elo → độ lệch vị trí và độ dài của LLM chấm → khoảng tin cậy và số câu hỏi. Giải đấu: người chấm xếp hạng 1 là Moa (22 thắng), Ruồi giấm và AbaBot đồng hạng 2 (18 thắng), còn người xếp hạng 1 theo LLM chấm một lần là AbaBot.
- **A4**: Gọi công cụ → vòng ReAct và ngân sách bước → lỗi nhân lên và kiểm tra → tiêm lệnh và ba lớp phòng thủ. Đột kích: nếu thiếu Sia (kiểm tra), số giải quyết kỳ vọng giảm từ 5,64 xuống 4,13 yêu cầu, là mức sụp đổ lớn nhất.

Tài liệu, yêu cầu, đơn hàng, câu trả lời và bảng chấm của công ty giả định Pebble Lamp Co. đều là dữ liệu minh họa.

## Thư mục
- `A?_*.html` — trang giải thích hoàn chỉnh trong một tệp (chỉ mục tri thức `#kg`, gói bản thể học · thư mục `#export`, mã sửa lỗi vỡ pixel px-fix v1)
- `src/shared/` — khung dùng chung cho A2~A4 (kiểu dáng, script nhân vật·thuật ngữ·câu đố·chỉ mục tri thức·gói, lắp ráp `build_page.py`, công cụ chỉ mục tri thức `kgkit.py`)
- `src/A2`~`src/A4` — mỗi phần có `body.html` (nội dung), `page.js` (thí nghiệm), `core.js` (tính toán, có thể kiểm chứng bằng node), `gen.py`·`data.json` (dữ liệu minh họa), `kg_def.py` (chỉ mục tri thức·thư mục), `sprites.txt` (tranh biểu cảm dùng)
- `src/verify_numbers.js` — tính lại 105 con số trong nội dung để kiểm tra (`node src/verify_numbers.js`)
- `docs/` — bản đặc tả tranh·chỉ dẫn ảnh bìa (`IMG_COVER_A2_A4.md`), đánh giá theo persona (`PERSONA_A2_A4.md`), tài liệu A1
- `genspark_A1`~`genspark_A4` — yêu cầu tranh Genspark, `genspark_refs/` — 8 tranh tham khảo và khối chung
- `kg/` — đồ thị tri thức JSON cho từng phần

## Cách tạo
```
cd src
python3 shared/build_page.py A2   # A3, A4도 같음 (캐릭터 팩 경로: 환경 변수 LAB_PACK)
node verify_numbers.js
```
A1 được tạo bằng `src/build.py` (cách cũ).

## Nguồn
- A1: Lewis và cộng sự (2020) RAG · Johnson và cộng sự FAISS · LangChain RetrievalQA · infographic ML Tut RAG
- A2: Hu và cộng sự (2021) LoRA · Ouyang và cộng sự (2022) InstructGPT · Brown và cộng sự (2020) GPT-3
- A3: Rajpurkar và cộng sự (2016) SQuAD · Zheng và cộng sự (2023) LLM-as-a-Judge · Chiang và cộng sự (2024) Chatbot Arena
- A4: Yao và cộng sự (2023) ReAct · Schick và cộng sự (2023) Toolformer · Greshake và cộng sự (2023) tiêm lệnh gián tiếp

Tranh nhân vật: adminmrobo/fruitfly-lab-expressions (thiết lập nhân vật và bản quyền tranh thuộc Ahn Sangsun)

Bài viết · Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc M-Robo
