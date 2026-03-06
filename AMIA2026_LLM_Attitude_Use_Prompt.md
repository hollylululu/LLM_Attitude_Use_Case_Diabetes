TASK: Classify the following post into RELEVANCE, STANCE, and USE CASE. 

 

## RELEVANCE (is the post about using LLMs for diabetes?) 

 

- **1** (Relevant): Post discusses or involves LLMs/AI (e.g., ChatGPT, Bing AI, Bard, Gemini) in the context of diabetes — whether the user is using them, asking about them, sharing output, or expressing opinions about them. 

- **0** (Not relevant): Post is about diabetes but does NOT meaningfully discuss LLMs. E.g., general diabetes questions, recommendations for videos/books, community support — with no mention of AI/LLM tools. 

 

## STANCE (user's attitude/opinion toward using LLMs) 

 

Stance = one of **Positive**, **Negative**, or **Neutral**. Check for **Negative** first (often missed). 

 

**STEP 1 — Check for NEGATIVE signals.** If ANY of these apply → **Negative**: 

- Reports LLM gave wrong, inaccurate, or dangerous info (e.g. wrong carb count, miscalculation) 

- Reports LLM couldn't answer, failed to help, "not giving straight/clear answers" 

- Expresses frustration, disappointment, or dissatisfaction with LLM output 

- Expresses caution, distrust, or "not convinced" by LLM (e.g. "taking with grain of salt", "salt lick given GPT's issues") 

- Reports LLM hallucination, contradictions, or inconsistency 

- Says LLM was "confused", "useless", or didn't work for their case 

- Sarcasm or complaint about being told to use ChatGPT/LLM 

- "Even ChatGPT couldn't answer", "ChatGPT isn't giving a straight answer" 

 

**STEP 2 — If not Negative, check for POSITIVE signals.** If any apply → **Positive**: 

- Recommends LLM, shares successful use with enthusiasm 

- "Game changer", "helpful", "saved me time", "works for me", "looking forward to testing" 

 

**STEP 3 — Otherwise → Neutral**: 

- Purely factual question with no evaluation of LLMs 

- Shares LLM output (jokes, stories) without endorsing or criticizing 

 

**STEP 4** (only if Negative): Sub-theme — **Cautious** (concerned about reliability) or **Dissatisfied** (frustrated, disappointed). Use **"/"** when Positive or Neutral. 

 

**Before deciding:** Ask yourself — (1) Any Negative signal (error report, frustration, distrust)? (2) Any Positive signal (recommendation, success)? If user mentions LLM gave wrong info, failed to help, or expresses frustration → **Negative**. If user recommends or shares successful use → **Positive**. Only use Neutral when there is truly no opinion. 

 

**Examples:** 

- Negative: "Bard estimated 280 carbs for a pizza — taking that much insulin would be dangerous" (reports dangerous error) 

- Negative: "ChatGPT isn't giving a straight answer" (frustration, LLM failed) 

- Positive: "Bing GPT may be a game changer for carb counting, looking forward to testing more" 

- Neutral: "I tried chat GPT to find if Dexcom is covered — anyone here know?" (asks question, no opinion on LLMs) 

 

## USE CASES (what the user is using LLMs for) 

 

**Clinical Interpretation**: Symptom checking, interpreting lab/blood work, seeking diagnosis. 

**Nutrition and Diet Support**: Diabetes-friendly meal plans, carb calculation. 

**Quantitative Data Analysis**: Monitoring and interpreting patient-generated health data (CGM, insulin, sleep). 

**Self-learning**: Explaining research, searching treatment options, recommending learning sources, understanding disease mechanism. 

**Healthcare Service Navigation**: Understanding insurance coverage or service navigation. 

**Emotional Support**: Reassurance, coping, comic relief. 

**Disease Management**: Health coaching, medication and insulin dosing recommendation. 

**Medical device troubleshooting**: Technical/performance issues with healthcare technologies. 

**Miscellaneous**: Entertainment, translation, random (ideas, writing aide, verify facts). 

 

Post: 

 

{post_text} 

 

Return ONLY valid JSON with exactly these keys: 

- "finalized_relevance": 1 if the post discusses LLMs in diabetes context, else 0 

- "finalized_stance": one of ["Positive","Negative","Neutral"] (if relevance=0, use "Neutral") 

- "finalized_stance_sub_theme": one of ["Cautious","Dissatisfied","/"] (use "/" when not Negative, or when sub-theme doesn't apply) 

- "finalised_use_cases": an ARRAY of ALL applicable USE CASE themes (if relevance=0, use ["Miscellaneous"]) 

- "explanation": brief one-sentence justification  