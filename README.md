# Barbados: case law (private)

Judgments of the courts of Barbados, one Markdown file and one commit per judgment, dated noon America/Barbados on
the day of decision.

- `court-of-appeal/`, `high-court/`, `magistrates-courts/`, `registrars-court/` (`<year>/<yyyy-mm-dd>-<slug>.md`):
  judgments published by the Barbados Law Courts (https://www.barbadoslawcourts.gov.bb/judgments/), dated by the
  decision date the Law Courts list for each case.
- `caribbean-court-of-justice/`: appellate judgments of the Caribbean Court of Justice on appeal from Barbados
  (https://ccj.org), dated by the date of judgment printed in the judgment.

Each commit carries `Decided:`, `Decided-basis:`, `Court:`, `Text-source:`, `Source:` and `Source-sha256:` trailers.

Left out: protected matters (family, children, adoption, sexual offences, mental health, anonymised parties);
judgments with no usable text layer (no OCR is run); judgments with no date. `data/held.json` lists them (protected
cases without their names).
