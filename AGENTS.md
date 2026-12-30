# Working on ENC-KK

This repository contains study materials for the 2026 Czech cybercrime course. These instructions apply throughout the repository.

## Language and scope

- Write `README.md` and `AGENTS.md` in English. Keep all other study materials, including new notes, PDF text, examples, captions and bookmarks, in Czech.
- Preserve Czech diacritics, original filenames and official legal citations. Use UTF-8 for text files.
- Treat `class/` and the original course PDFs at the repository root as source material. Leave them unchanged unless the user asks to edit them.
- Keep the two student guides in `exam-prep/`. The longer Czech notes are in `notes/kyberkriminalita-2026.md`. The English README is the repository index and should not be exported as a study guide.

## Check the sources

- Use [the exam outline](Zkušební%20okruhy%202026.pdf) to check coverage of all 14 topics and 51 subtopics. Keep the official topic numbers even when two topics share a page.
- Check examples against the four seminar decks in [class](class/) and the ten [reading-week questions](class/otázky%20k%20čtecímu%20týdnu.docx). Label proposed answers as examples unless the course gives an official solution.
- Cite [Seminar 1, slide 2](class/Seminář%201%20-%20Kyberkriminalita.pptx) for grading and confirmed exam rules. Distinguish instructor guidance reported by the user from rules stated in the files. Permission to consult legislation alone does not establish permission to use a study guide.
- For legal updates, verify the relevant Czech or EU provision against an authoritative source. Check when it applies and explain any difference from the lecture material. For deadlines, state who must act, who receives the report and what starts the clock.

## Write for a beginner

- Use plain Czech, short sections and concrete examples. Explain a technical term or abbreviation when it first appears. State the rule in everyday language before citing the provision.
- Keep the oral guide concise, roughly 10–11 pages. Give the student a starting sentence, a key distinction, an example and a question with a short answer they can cover.
- Organize the practical guide by scenario. Separate established facts, missing evidence, the applicable rule and a reasoned conclusion. Show which fact would change the answer.
- Keep essential explanations available offline. Use links for navigation and optional source checks.

## Verify changes

- Check `git status --short` before editing. Preserve unrelated work and keep temporary exports outside the repository.
- For Markdown changes, verify relative links, including paths with spaces and Czech characters. Update the README if guide names, page counts or shortcuts change.
- For PDF changes, check page counts with `pdfinfo`, extract text with `pdftotext -layout` and inspect rendered pages. Check Czech characters, table wrapping, clipped text, bookmarks and internal links. Test the topic buttons in the oral guide and the contents and footer links in the practical guide.
- Check the final diff with `git diff --check` and review untracked files with `git status --short`. Report any remaining gaps or checks you could not run.
