# Nutriva Social Media Agent (n8n)

Takes one idea, writes posts for LinkedIn, X and Instagram in the Nutriva brand voice,
makes one matching image, and emails it to a human for approval. Only approved posts
are saved to a content calendar (Google Sheet). Nothing is saved before a yes.

**Brand:** Nutriva (@nutriva_bfest2027), protein bars from a student team, launched at B-Fest 2027.
**Demo video (2 min):** https://www.loom.com/share/8c9484ec3cf84ab2b8fe954d951e1566

## How it works

### Main workflow (`workflows/nutriva-social-agent.json`)

```mermaid
flowchart TD
    A["Idea"] --> B["Brand Voice Card<br/>Python"]
    B --> C["Write Drafts<br/>Gemini + structured output"]
    C --> D{"X post 280+ characters?"}
    D -- yes --> E["Increment Retry Count"]
    E --> F{"3 retries done?"}
    F -- yes --> G["Stop and Error"]
    F -- no --> H["Shorten X post<br/>Gemini"]
    H --> I["Rebuild Full Draft"]
    I --> D
    D -- no --> J["Final Drafts"]
    J --> K["Image Prompt<br/>Gemini"]
    K --> L["Image URL<br/>Pollinations, 1080x1080"]
    L --> M["Get image"]
    M --> N["Send for approval<br/>Gmail: Approve / Disapprove"]
    N --> O{"Approved?"}
    O -- yes --> P[("Save to calendar<br/>Google Sheets")]
    O -- no --> Q["Nothing is saved"]
```

### Eval workflow (`workflows/nutriva-eval.json`)

```mermaid
flowchart TD
    A["Ideas<br/>10 ideas"] --> B["Brand Voice Card"]
    B --> C["Write Drafts<br/>Gemini, 30 posts"]
    C --> D["Drafts"]
    D --> E["Judge<br/>Gemini tone score 1-5"]
    D --> F["Merge<br/>by position"]
    E --> F
    F --> G["Check Drafts<br/>5 checks per post"]
    G --> H["Summary<br/>pass rate"]
```

## How to run it (fresh machine)

Tested on **n8n 2.40.7 (self-hosted)** with Python Code nodes working.

1. **Import** both files from `workflows/` (Workflow menu → Import from File).
2. **Create 3 credentials** in n8n (Credentials → New). No keys are stored in this repo.
   - **Google Gemini (PaLM) API:** key from https://aistudio.google.com/apikey
   - **Gmail OAuth2**
   - **Google Sheets OAuth2**
3. Open every node with a red warning and **select your credential**: the Gemini model
   nodes, Send for approval and save to calendar.
4. **Make the calendar sheet.** Create a Google Sheet with these headers in row 1:
   `post_at | idea | linkedin | x | instagram | image_url | status`
   Then pick it in the **save to calendar** node.
5. In **Send for approval**, set **To** to your own email.
6. In the **Idea** node, type an idea. Click **Execute workflow**.
7. The run pauses at Send for approval. Open the email **on the same computer that runs
   n8n** (the buttons link to localhost). Click **Approve**: a row appears in the sheet.
   Click **Disapprove**: nothing is saved.

To run the evaluation: open **Nutriva Eval**, select the Gemini credential on its 2 model
nodes, click **Execute workflow** (about 3 minutes), and read the **Summary** node.

## Brand voice

- Human-readable brief: `prompts/voice.md`
- Used by the workflow: the **Brand Voice Card** Code node (Python). It holds the tone,
  "always" rules, "never" words and rules, real example lines from the brand's Instagram bio,
  image colours, and length/hashtag limits per platform. The writing prompt reads everything
  from this card, so the voice can change without touching the rest of the workflow.

## Evaluation

10 ideas → 30 drafts (3 per idea). Each draft is checked against the brand checklist.
A draft passes only if **all 5 checks** pass.

| Check                                                                             | How          | Passed          |
| --------------------------------------------------------------------------------- | ------------ | --------------- |
| Length fits the platform (LinkedIn 300-1300, X 60-279, Instagram 120-2200)        | code         | 30/30           |
| No word from the Never list                                                       | code         | 30/30           |
| Rules: max 2 emojis, no em dash, hashtags only at the end, hashtag count in range | code         | 29/30           |
| Ends with a question or call to action                                            | code         | 28/30           |
| On brand: judge score 4 or more out of 5                                          | Gemini judge | 17/30           |
| **All 5 checks passed**                                                           |              | **15/30 (50%)** |

**Summary node output:**

![Eval summary](eval/Summary.png)

**Per-draft results (Check Drafts node):**

![Check Drafts part 1](eval/eval-1.png)
![Check Drafts part 2](eval/eval-2.png)
![Check Drafts part 3](eval/eval-3.png)
![Check Drafts part 4](eval/eval-4.png)
![Check Drafts part 5](eval/eval-5.png)

> These numbers are from the run before "delve" and "synergy" were added to the Never list.
> None of the 30 drafts used those words, so the result would be the same.
> Each run gives slightly different drafts, so a re-run will not match exactly.

**What failed and why:** almost all failures are in the on-brand check. The judge marked
down drafts that:

- use "Nutriva" only as a hashtag, not in the post itself
- invent details that aren't in the idea (for example "our week at B-Fest" or "flavor")
- stuff all three taglines in a row, which reads like a list, not a friendly voice

The "thank you for visiting" idea scored lowest (1/5), because a thank-you post has no
natural call to action and the model added details that weren't in the idea.

**Limits of this evaluation:** the judge is the same model family as the writer, so it can
be biased. The eval checks first-try drafts (before the X retry), so these numbers are
slightly harsher than what the main workflow sends. Ten ideas is a small sample.

## Cost per run

Measured from one full run of the main workflow (2 Gemini calls), using the token counts n8n shows:

| Gemini call       | Input tokens | Output tokens |
| ----------------- | ------------ | ------------- |
| Write Drafts      | 896          | 231           |
| Image Prompt      | 282          | 74            |
| **Total per run** | **1,178**    | **305**       |

Gemini 2.5 Flash paid-tier price: $0.30 per 1M input tokens, $2.50 per 1M output tokens.

|                   | Calculation        | Cost                                      |
| ----------------- | ------------------ | ----------------------------------------- |
| Input             | 1,178 × $0.30 / 1M | $0.00035                                  |
| Output            | 305 × $2.50 / 1M   | $0.00076                                  |
| **Total per run** |                    | **$0.0011** (about $1.12 per 1,000 ideas) |

- **Eval run** (20 Gemini calls, about 10× one run): roughly **$0.01**.
- **Real cost for this project: $0**, because it uses the Gemini free tier. Pollinations, Gmail and
  Google Sheets are free.
- These are estimates: token counts change a little every run, and Gemini 2.5 Flash can also use
  "thinking" tokens that are billed as output.

## Decisions

- **n8n, not Python code:** extends my Assignment 3 workflow, and the flow is easy to see and demo.
- **Model:** Gemini 2.5 Flash on the free tier. Batch size 1 with a 7 s delay in the eval to stay
  under the rate limit.
- **Retry On Fail** (3 tries, 10 s apart) on every Gemini node, because the free API sometimes
  returns "503 Service Unavailable" when it is overloaded.
- **Voice card as a Code node + `voice.md`:** one place to edit the voice, and the "never"
  list is data that the checker can test.
- **Structured output** (JSON with `linkedin`, `x`, `instagram`), so each post is a separate field.
- **X length:** code checks it (models can't count characters reliably). Up to 3 retries, then the
  workflow stops with an error instead of sending a broken post.
- **Final Drafts node:** drafts can leave the length check after a retry loop, so this node gives
  later nodes one fixed place to read the drafts from.
- **Image:** the text model writes the image prompt from the posts (subject, style, composition,
  brand colours, mood, no text), so the image matches the words. One square 1080×1080 image works
  on all 3 platforms. Generated with Pollinations (free, no API key, so no secret to leak). It is
  a public service and can be slow.
- **Approval by email** (Gmail "send and wait"): fastest to build and easiest to demo. Approve
  saves to the calendar. Disapprove saves nothing.
- **"Scheduled" = a calendar row** in Google Sheets with `post_at` set to the next day 10:00 and
  status `approved`. Real posting to LinkedIn/X needs API access, so it is out of scope.
- **Eval as a separate workflow,** so testing 10 ideas doesn't send 10 approval emails.
- **Code checks + an AI judge:** code for facts (length, words, hashtags), AI only for tone.
- **Python Code nodes without imports:** the n8n 2.x Python runner blocks standard library
  imports by default, so the checker uses plain string methods.
- **No secrets:** all keys live in n8n credentials. Exported workflows contain only credential names.
- **AI use:** the Python code in the eval's **Check Drafts** node was written by an AI coding
  assistant. The logic is mine: which checks to run, and the rules it checks against (length limits,
  banned words, emoji and hashtag rules, call to action, and a judge score of 4/5 to pass) come from
  my brand voice card and the project checklist. I tested the code on the 10-idea eval run.

## Repo

```
README.md
prompts/voice.md
workflows/nutriva-social-agent.json
workflows/nutriva-eval.json
eval/Summary.png
eval/eval-1.png ... eval/eval-5.png
```
