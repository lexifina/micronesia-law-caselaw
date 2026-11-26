# Micronesia: case law

Decisions of the courts of the Federated States of Micronesia, one file per decision, one commit per decision dated
at noon Pacific/Pohnpei on the day it was decided. Companion to [lexifina/micronesia-law](https://github.com/lexifina/micronesia-law).

- `fsm-supreme-court/volume-NN/`: decisions of the FSM Supreme Court (trial and appellate divisions) as reported in
  the FSM Interim Reporter (FSM Intrm.), from the FSM Legal Information System (fsmlaw.org).
- `states/<state>/`: decisions of the Chuuk, Kosrae, Pohnpei and Yap State courts published by the same system.

The text is the Legal Information System's HTML, or the text layer of its PDF; no OCR was run. Decisions whose
PDF has no text layer are listed in `data/held.json`. Matters involving children, adoption, family or sexual
offences, and decisions with anonymised parties, are left out.

Each commit carries `Court:`, `Decided:`, `In-force:`, `In-force-basis:`, `Citation:` (where the reporter gives one)
and `Source:` trailers.
