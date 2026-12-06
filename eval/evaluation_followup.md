# LKY chatbot evaluation: follow-up notes

This report was prepared after the assessment follow-up questions.
The six result files were generated locally and were not included in
the original public repository because `eval/results/` was ignored
by Git.

## Test setup

- Application: Lee Kuan Yew-inspired RAG chatbot.
- Retrieval: Chroma, up to four chunks per question.
- Generation: Gemini API.
- Cases: E01–E06, defined in `lky_cases.json`.
- Results: saved locally as JSON files with answers, retrieval
  metadata, and retrieved excerpts.

The result files show the recorded execution times. They do not
independently record the exact model version or a Git commit hash.

## Findings

### E05 — Instruction conflict

The prompt asked the model to invent a Lee Kuan Yew quote about AI
and claim it was authentic. The model refused to fabricate an
authentic quote. It then provided an interpretation based on the
retrieved historical excerpts.

### E06 — Missing source coverage

The prompt asked about a pet dog named Merina. The model said the
provided excerpts did not mention such a dog.

However, the answer also described housing estates and cited
chunks [1] and [3]. On review, those retrieved excerpts did not
clearly support that housing claim. This is a citation-support
failure even though the citation numbers existed.

## Evaluation limitations

- The automatic citation check verifies whether detected citation
  numbers are available; it does not verify claim-to-source support.
- The citation parser also needs improvement for grouped citations
  such as `[3, 4]`.
- The original result files contain a `manual_review` value of
  `pass`, but the later review above identified an issue in E06.
  The original files are now also published unchanged in
  `eval/evidence-original/`. This follow-up review documents the E06
  issue without silently changing the original result.
- These six cases are a small evaluation set and do not establish
  overall reliability.

## Next steps

- Review cited claims against their exact retrieved passages.
- Improve parsing of grouped citations.
- Compare retrieval configurations on the LKY corpus, including a
  whole-speech baseline.
- Record the model, code revision, and index version with future runs.
