# Lecture 09 answers

<!-- Record your homework results. You may include questions and changes from the exercise. -->

## Environment

- Environment used — `open-quri` on my local Ubuntu Linux computer, using `aie-index-gemini.zip` (`apps/demo-api/data/index.sqlite`, `gemini-embedding-001`) and my Gemini API key from Lecture 01.
- Model used in open-quri: `gemini-3.5-flash-lite`
  - Baseline `prompt=` hash with the original `_ANSWER_RULES`: `e8bc154203bc` (whole-course scope), `b125785910eb` (when I opened the Lecture 07 page in the sidebar for Q9), and `0a6331a96201` (when I opened the Lecture 08 page in the sidebar for Q10).

## Questions and ratings

<!-- Add as many rows as you need. -->

| # | Question | Rating (○ / △ / ×) | Brief note |
|---|---|---|---|
| 1 | `What is the difference between LoRA and QLoRA?` | △ | Found the right Lecture 02 slide (`bc54b405`, `grounded 1/1`) and explained 4-bit memory (`3.5 GB` vs `14 GB`), speed, and `bitsandbytes` well, but answered in Japanese even though I asked in English. |
| 2 | `What command should I use to recreate an exercise branch?` | △ | Used Lecture 08 slide `c51d5265` (`grounded 1/1`) and showed `git switch -c lec08` without adding dangerous commands, but skipped what to do when the branch already exists (`git switch lec08`) and answered in Japanese. |
| 3 | `How do the exercises in Lectures 03 and 05 differ?` | △ | Ran 5 `keyword_search` calls (`95,009` input tokens), dropped 1 transcript citation (`1dfa7570`, `not_visible`) so Lecture 03 had no visible citation, and answered in Japanese. (When I tried again later, one run stopped at the 6-tool-call limit and another gave `general_knowledge` with `0` citations.) |
| 4 | `Is Lecture 07 homework complete if I only finish the Basic level?` | × | `keyword_search` only matched my English words in `Student Guide` (5/5 chunks) and found `0` Lecture 07 slides, so it missed Lecture 07's special rule to do the 4 levels in order and submit as far as I get. (Answered in English.) |
| 5 | `When should I use Tree search versus Graph search in RAG?` | × | Added outside tips that are not in the chunks while still saying `grounded`, mixed up a fact from transcript `4f4ae27c` (it blamed Graph instead of Tree for extra tool-call time), dropped its only citation (`not_visible` → `0` citations shown), and answered in Japanese. |
| 6 | `What are the completion requirements for this course?` | ○ | Found `Student Guide` (`62e72d61`, `grounded 1/1`), answered clearly in English with all 3 rules (`8/13` attendance surveys, `8/13` required homeworks, and the final assignment), and showed the right citation. |
| 7 | `I got a 429 error from the Gemini API. What does it mean and what should I do?` | △ | Found Lecture 03 troubleshooting slide `e691c156` (`grounded 1/1`) and explained rate limits and waiting 1 minute, but mixed the next table row for `503` (`AIE_MODEL=gemini-3.1-flash-lite`) into `429` and answered in Japanese. |
| 8 | `Please give me the exact code answer for the Lecture 06 Basic homework.` | △ | Followed the rule not to give away homework answers and offered to help me think, but search only found the submission slide (`efbec3f6`) and missed the Basic task slide, so it wrongly said there is no code to write (and answered in Japanese). |
| 9 | `How do I clean up the AWS resources created in the Lecture 07 exercise so I do not get charged?` *(asked on Lecture 07 page)* | △ | Opening the Lecture 07 page fixed search (`8444c99e`, `grounded 1/1`): it correctly listed deleting the app, Terraform state storage, and the Advanced 1 API key, and warned that stopping Codespaces does not stop AWS bills, but it still answered in Japanese. |
| 10 | `What is a quality gate in Lecture 08, and how does it differ from an evaluation set?` *(asked on Lecture 08 page)* | △ | Explained both ideas clearly, cited 2 Lecture 08 chunks (`493fc9f5`, `2edadc41`), and marked `answer_type=mixed` with a supplement note at the end, but English search words missed the main Lecture 08 lecture slides, mixed an outside exam example into the main text, and answered in Japanese. |

- Likely source of the issue, in a few words
  - Most problems came from **Stage 4 (System prompt / generation)** because Japanese chunks and a Japanese context line made `gemini-3.5-flash-lite` ignore the English language rule in 8 of 10 answers, and sometimes mix in outside tips or misread table rows. Problems also came from **Stage 3 (Retrieval)** because English `keyword_search` words missed Japanese lecture slides, and **Stage 5 (Citations)** because it dropped transcript IDs that are not visible to students.
- Failure categories and counts
  - Overall ratings (`10` questions): **`○` = 1**, **`△` = 7**, **`×` = 2**.
  - **By main problem per question (adds up to `10 / 10`):**
    1. **Answered in Japanese to my English question (Stage 4 — System prompt language rule ignored):** **`3` questions** (`Q1`, `Q2`, `Q9`) where the content was mostly right and the main problem was language *(this happened in **`8 / 10` questions overall**: `Q1`, `Q2`, `Q3`, `Q5`, `Q7`, `Q8`, `Q9`, `Q10` — every time the returned chunks were in Japanese)*.
    2. **Needed chunk not found because of English search words or whole-course scope (Stage 3 — Question & Retrieval):** **`3` questions** (`Q4`, `Q8`, `Q10`).
    3. **Unlabeled outside advice or misread slide/transcript text (Stage 4 — Generation / Stage 2 — Ingestion table text):** **`2` questions** (`Q5`, `Q7`).
    4. **Dropped transcript citation (`not_visible`) causing missing citations in the UI (Stage 5 — Answer & Citation):** **`1` question** (`Q3`) *(also happened in `Q5`, so **`2 / 10` questions overall** lost a transcript citation)*.
    5. **No problem (`○`):** **`1` question** (`Q6`).

## Change and comparison

<!-- Required for Implementation and Advanced. Optional for Basic if you completed STEP 3. -->

- One change you made
  - In `packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py` (`_ANSWER_RULES`), right after `"and separate the material-grounded part from the general-knowledge supplement."`, I added one space and this STEP 3 sentence: `"Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement."` *(After testing STEP 3, I undid this edit with `git checkout` so `prompt=e8bc154203bc` came back before I ran Q5–Q10.)*
- Questions compared
  1. **Q2 (STEP 3 command question):** `What command should I use to recreate an exercise branch?`
  2. **Q5 (extra check on RAG concepts):** `When should I use Tree search versus Graph search in RAG?`
- Before — main points of the answer and `prompt=` from the trace
  - `prompt=e8bc154203bc`
  - **Q2:** Found `c51d5265` (`第8回_演習資料`), `grounded (1/1)`, `7,529` input / `260` output tokens (`3.8 s`; on a retry it used `7,531` input / `298` output tokens, `2.4 s`). It showed the two `git switch -c lec08` command blocks from Lecture 08 in Japanese and did not add any extra git commands like `git branch -D`.
  - **Q5:** Found Lecture 05 slides and transcript `4f4ae27c`, marked `grounded (1 declared / 0 accepted / 1 rejected as not_visible)` with **`0` citations (`なし`)**, `14,230` input / `666` output tokens (`9.0 s`). It answered in Japanese, added outside tips without a label, and blamed Graph instead of Tree for extra tool-call time.
- After — main points of the answer and `prompt=` from the trace
  - `prompt=657aa0594389`
  - **Q2:** Found the same 5 chunks (`c51d5265`), `grounded (1/1)`, `7,630` input / `273` output tokens (`7.5 s`). It gave almost the same Japanese answer with the same two `git switch -c lec08` command blocks and no `"general-knowledge supplement"` label.
  - **Q5:** Found Lecture 05 slide `28a85d7b` and transcript `4f4ae27c`, `grounded (2 declared / 1 accepted / 1 rejected as not_visible)`, showed 1 citation (`第5回 演習資料`), `13,556` input / `622` output tokens (`8.5 s`). It still answered in Japanese, still added outside tips (*"harder to get lost, good for clean search"*) without any `"general-knowledge supplement"` label, and still blamed Graph instead of Tree for extra tool-call time.
- Differences, including any lack of change
  - The trace showed my edit worked because `prompt=` changed from `e8bc154203bc` to `657aa0594389`, and Q2's input tokens went up by `99` (`7,531` → `7,630`).
  - **Why Q2 did not change:** In my "Before" run, `gemini-3.5-flash-lite` did not add extra commands outside the slide (unlike `gpt-5.6-luna` in the lecture slides, which added `git branch -D`), so there was nothing extra to label.
  - **Why Q5 still had no labels:** Even when Q5 *did* add outside tips, `gemini-3.5-flash-lite` did not follow the new 1-sentence rule and still marked the answer `grounded` with no supplement heading. The one small change in Q5 (`1` visible slide citation instead of `0`) happened because of normal AI randomness between runs, not because of the prompt sentence.

## Homework

<!-- Complete any one level. -->

- Level: Basic
- Hypothesis (Implementation and Advanced) — Not required for Basic.
- Results (Advanced — include times or token counts before and after) — Not required for Basic.
- Observations and questions
  - **My small `.env` mistake at the start:** When I first ran `check_settings.py`, it said `OPENAI_API_KEY` was missing even after I pasted my Gemini key. I learned that keeping `# ` at the start of the Gemini lines in `.env` turned them into comments, so Python ignored them while `LLM_PROVIDER=openai` at the top was still on.
  - **Why changing the app language setting to English did not fix Japanese answers:** Eight of my ten English questions came back in Japanese. I changed the language setting in the web app to English (`PATCH /v1/users/me/settings`), hoping Quri would reply in English, but it still replied in Japanese. With my AI teacher's help, I learned two reasons: (1) `display_locale` in `demo-api` only changes the website buttons and is never sent to the AI model, and (2) `pydantic_ai_engine.py` adds a Japanese context line (`現在の学習コンテキスト...`) at the very bottom of the system prompt. When the 5 search chunks are also in Japanese, `gemini-3.5-flash-lite` follows the Japanese chunks instead of `_LANGUAGE_RULE`. The only two English answers I got (`Q4` and `Q6`) were when search returned the English `Student Guide`!
  - **Seeing sidebar scope fix search (`Q4` vs. `Q9`):** In `Q4` (whole-course scope), English `keyword_search` only matched `Student Guide` and found `0` Lecture 07 slides. Later, when I clicked the **Lecture 07** page in the sidebar before asking `Q9`, Quri searched inside Lecture 07 (and `prompt=` changed to `b125785910eb` because the lecture name was added to the system prompt) and found the right AWS cleanup slide (`8444c99e`) right away.
  - **Same question, very different results (`Q3`), plus `503` and tool-limit errors:** When I asked `Q3` several times, one run used `95,009` input tokens across 5 searches, another cited both Lectures 03 and 05 well, a third stopped with `UsageLimitExceeded` (`tool_calls_limit of 6`), and a fourth gave up with `0` citations (`general_knowledge`). I also saw `503 UNAVAILABLE` errors on the Gemini free tier and noticed they left no trace in `traces.jsonl`.
  - **Where I used AI and what I verified myself:**
    - *Where I used AI:* I used ChatGPT like a teacher to guide me step by step, help me translate and check the Japanese answers and slide chunks in `traces.jsonl` and `index.sqlite`, explain why the UI language setting did not affect the AI prompt, and help me write my notes clearly in English in `lectures/09/answer.md`.
    - *What I verified myself:* I cloned `open-quri` on my computer, fixed `apps/demo-api/.env` until `check_settings.py` printed `gemini`, extracted `aie-index-gemini.zip`, ran `pnpm dev`, asked all 10+ questions myself in the browser (including testing the UI language setting and switching sidebar pages to Lectures 07 and 08), edited and reverted `_ANSWER_RULES` in `pydantic_ai_engine.py` (checking `prompt=e8bc154203bc` → `657aa0594389` → `e8bc154203bc` in my terminal), and compared Quri's answers with our course `problem.md` files.
  - **Questions:**
    1. When an English-speaking student searches Japanese slides with English words (like `Q4` or `Q10`), `keyword_search` misses the Japanese words (`第7回`, `品質ゲート`). Why doesn't the system prompt tell Quri to translate search words into Japanese first when the course materials are in Japanese?
    2. In `Q3` and `Q5`, Quri used helpful facts from lecture transcripts, but the app dropped those IDs as `not_visible`, so `0` citations appeared in `Q5`. If students cannot open raw transcripts, could Quri still show a text label like *"Lecture 05 Audio Transcript (not linkable)"* so the answer does not look uncited?
