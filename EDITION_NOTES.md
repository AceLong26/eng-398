# Edition Verification Notes

## Manual First: Three Grounded Notes

**Philological note — Accept.** I read the facsimile and transcribed the form `avois` in the sentence beginning “J'avais droit.” The original surface supplies the spelling, and the regularized lemma `avais` is a graphemic modernization rather than a proposed change of tense or meaning.

**Historical note — Accept.** I identified `l'Empereur` by the dated letter and Louis XVI's direct reference to Vienna. The primary text supports reading it as Leopold II, ruler of the Holy Roman Empire and a key diplomatic actor in the French royal family's correspondence.

**Intertextual note — Accept.** I compared the repeated references to the Elector of Trier in the passage about justice and good neighbourliness with the later phrase `à l'époque que j'ai fixée`. The local primary transcription establishes an internal deadline and shows how Louis XVI connects the Elector, French demands, and threatened action.

## AI Verification Audit: Strict Negative Constraints

The AI pass was instructed not to add external facts, infer motives, silently normalize the diplomatic reading, or treat a secondary source as primary evidence. It could accept a claim only when a quoted lemma appeared in `docs/edition.xml`, a target ID resolved, and the note's source linked to the facsimile or to the letter transcription. It could not replace uncertain historical names or dates with guesses.

| Note | Verdict | Verification checks |
|---|---|---|
| `n1` philological | **Accept** | Quote matches `s5-w2`; `default.jpg` is the declared primary facsimile; `<choice>` preserves `orig="avois"` and `reg="avais"`; no historical claim exceeds the witnessed orthography. |
| `n2` historical | **Accept** | Quote matches `s5-w11`; `l'Empereur` is accompanied by a resolvable source pointer to the 31 December 1791 letter; the note does not assert an unsupported action or policy. |
| `n3` intertextual | **Revise** | Revised the original vague claim. The lemma and target now correspond exactly to `s10-w10`–`s10-w16`; the source confirms the internal cross-reference to the Elector at `s6-w33` and `s10-w20`. |

The first pass tended to broaden Leopold II and the Elector of Trier into sweeping diplomatic narrative. Those additions were rejected because they were not necessary to explain the passage and could not be verified against this witness. The final philological note was accepted because the diplomatic reading preserves `avois` and the regularized reading is explicit. The historical note was retained in qualified form: the letter supports the Emperor's identity in context, while the note avoids claims about secret intent. The intertextual note was revised from a claim that the phrase “refers to the time something was changed outside of this document” to a text-internal comparison of the letter's own repeated deadline and obligations.

## Reflection

I found that the AI's chief risk was not transcription error but interpretive inflation: a correct lemma could easily attract background narrative that exceeded what the manuscript actually proves. The strict constraints forced every claim back to a visible word, a resolvable TEI target, or a local primary witness. This was especially useful for the Emperor and Elector notes, where recognizable historical names invite encyclopedic explanation. I limited the apparatus to identification and textual linkage rather than speculative motive.

The philological result is the most verifiable. The manuscript transcription is not silently modified: `choice` retains `avois` and exposes `avais` in the regularized view. The source for the facsimile also gives a visible, clickable anchor. For the historical note, the dated diplomatic text and its Vienna reference establish context, but I did not present this as a complete account of European politics. For the intertextual note, the strongest evidence is internal repetition: the letter names the Elector before declaring that action depends on a fixed epoch.

The remaining limitation is that this single-page edition should not substitute for a complete manuscript or diplomatic record. The notes are intentionally restrained, and all three have exact quotes, TEI targets, responsibility credit, and primary-source pointers. XML validation and the viewer's QA report are the final checks that the apparatus is machine-resolvable.
