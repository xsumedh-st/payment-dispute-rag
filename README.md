# # Payment Dispute Q&A Assistant

Answers questions about card disputes, refunds and unauthorised charges using retrieval-augmented generation (RAG), and measures how often it is right.

**[Open the notebook](payment_dispute_rag.ipynb)**

## How it works

1. **Split** 8 US consumer-protection pages (7 CFPB, 1 FTC) into 54 paragraphs
2. **Embed** each paragraph with `all-MiniLM-L6-v2`
3. **Search** for the paragraphs closest in meaning to the question
4. **Answer** with `gemini-3.5-flash-lite`, using only those paragraphs, or say "I don't know"

## Results

Tested on 15 questions: 12 the pages answer and 3 they don't.

| Paragraphs retrieved | Correct page found | Correct answers |
|---|---|---|
| 1 | 9/12 (75%) | not tested |
| 3 | 11/12 (92%) | 13/15 (87%) |
| 5 | 12/12 (100%) | 13/15 (87%) |

All 3 unanswerable questions were correctly declined.

## What I learned

- **Finding the right page isn't enough.** Retrieving 5 paragraphs found the right page every time but fixed neither failure, because it still missed the paragraph with the answer.
- **The most serious failure was a confident one.** A question about a stolen *debit* card number was answered with the *credit* card rule, leaving out the 60-day reporting deadline.
- **Model choice mattered for reliability.** `gemini-3.8-flash` timed out repeatedly, so I switched to `gemini-3.5-flash-lite`, which replied in about 2 seconds.

## Limitations

- 15 questions, written and graded by one person
- An answer counts as right if its main fact is right, even if a detail is missing
- Question 7 copies a page heading, so it is easier than the rest

## Next steps

- Label paragraphs as credit or debit before searching
- Score the search by paragraph instead of by page

## Run it

Open the notebook in Google Colab, add a `GEMINI_API_KEY` secret, and upload the pages as `.txt` files in section 3. The notebook links to every page used.

Built with help from Claude.
