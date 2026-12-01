# Runtime validation

## Version 0.3.4

All 47 runtime tests passed with the pinned 0.3.4 writing core. Topic and draft runs loaded the nine locked files offline. A research run fetched them from the pinned public revision. All three generated run guides linked to the same verified Chinese article-pacing section.

## Version 0.3.3

All 47 runtime tests passed with the 0.3.3 core. Topic and draft preparation loaded the locked files from a local checkout. Research preparation fetched the same nine files from the pinned public revision and verified their hashes. All three generated run briefs included the scoped-edit and passage-order review prompts. The existing manifest and delivery schemas still apply. These tests cover setup and acceptance mechanics; readability is assessed on the delivered article.

## Version 0.3.2

All 47 native integration tests passed with the pinned Evidence to Article 0.3.2. The cumulative fixture preserves the prepared commission, requires renewed reviews for changed evidence, and applies the current body-length range over an older preset. The tests reject a missing plan, a mismatched retained digest, a substituted delivery, an incomplete list of physical PDF pages, an underfilled body and a Word file without a matching render receipt. A two-page synthetic PDF has a body observation on one page and a zero for references on the other. The checker verifies the actual PDF page count and the bound bytes. An identified reviewer must inspect the page content to supply the fractions.

An independent application of the workflow prepared topic, research and draft routes, verified all nine core files and accepted a two-round synthetic revision against the delivered PDF. Dropping an earlier obligation, inventing another physical page, or substituting another path with identical bytes failed acceptance. Restoring the bound records passed.

## Version 0.3.1

All 44 integration tests passed on Linux with Python 3.12.14 and the [locked Evidence to Article release](../skills/editorial-playbook/references/engine-lock.json). The suite runs the actual core checker against synthetic records. It exercises package setup and acceptance, required files and checks, output consistency, media bindings, stale hashes and the schema-2 review contract.

The teach-back regression accepts a distinct specialist on an explanatory article, rejects sharing that reviewer with prose review, and requires a scoped reason where the criterion genuinely does not apply. Review records can establish a declared assignment and artifact version. An independent synthetic run checked all three input routes against the new pin and rejected reuse of either the prose or the source reviewer as the cold reader. Only an actual unaided reading can supply the retelling and its limitations.

An earlier end-to-end exercise for the schema-2 workflow prepared topic, research and draft inputs. It accepted a complete synthetic package and rejected missing specialist or whole-article reviews, conflicting reviewer assignments across languages or deliverables, stale review evidence, legacy-schema substitution and changed dependency files. Repairing an article required current specialist records and a renewed complete read. The nine locked dependency files were also checked against the exact public revision.

The software fixtures do not represent human reader tests or publication approval. The silent MP3 fixture exercises media records only. Actual source reading, prose review, listening and rendering still require the identified people, agents and tools.

## Reproduce the software tests

Prepare a disposable directory to obtain the verified dependency, using the commands in [Start here](START-HERE.md). Then run from the repository root:

```bash
EVIDENCE_ENGINE_SOURCE=/absolute/path/to/disposable-run/.engine \
  python3 -B -m unittest discover -s tests -v
```

The suite defaults to the skill in this repository. Set `PLAYBOOK_SKILL_DIR` to test another installed copy. Without `EVIDENCE_ENGINE_SOURCE`, the suite explicitly skips; a skipped suite is not a passing execution of these integration tests. The source must match the bundled lock. No external media account or real article is needed.

The test fixtures' approvals and source claims exist only to exercise the software contract. Never reuse them as production review records.
