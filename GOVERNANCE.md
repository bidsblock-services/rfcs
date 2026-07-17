# Osmol Governance (v1, July 2026)

## Who decides
Osmol currently has one maintainer (its founding keeper):
Ayoub Habboub / @bidsblock-services.
The maintainer may appoint co-maintainers at any time by amending this file.

## What defines the language
In order of authority:
1. The conformance suite (when it exists) — programs and their required outcomes.
2. The specification at osmol-lang/spec.
3. The reference implementation, which serves the two above and never overrules them.

## Constitutional clauses (amendable by nothing)
1. Osmol's specification, suite, and reference code remain under irrevocable open licenses.
2. Conforming implementations must honor the portability guarantee: a participant's
   membranes, models, and logs export and rehost losslessly.

## How the language changes
Anyone may propose a change by opening an RFC: a pull request to this repository
describing the change, its motivation, and its effect on the spec and suite.
Maintainers accept or decline with written reasons. Grammar and semantics changes
ship only in editions (e.g., edition 2026).

## Succession (the outlive-me clause)
If every maintainer is publicly unreachable for 12 consecutive months, stewardship
passes to the most spec-conformant actively maintained public fork, which may claim
continuity of the Osmol name. The stone belongs to whoever keeps carving it faithfully.
