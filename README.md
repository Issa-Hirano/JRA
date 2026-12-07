# JRA historical race data

The JRA annual data scope is **1986–2025**. Every JRA race job from 1986 onward is marked complete in the local project database. JRA years before 1986 are incomplete.

For comparisons with NAR, use **1998–2025**: NAR's full historical coverage is not established before 1998. The earlier JRA workbooks are retained for JRA-only analysis.

## Repository contents

- `coverage.csv`: yearly count of completed JRA race jobs.
- Annual workbooks (`YYYY年_JRA.xlsx`) for 1986–2025 are maintained in the local project folder and have not yet been added to this repository.

## Coverage notes

The yearly counts come from the local project's `jobs` table and mean each registered JRA race job reached `done`. This does not guarantee every optional field in every runner record is populated. The local project database and saved source material remain the detailed source for regenerating the annual workbooks.
