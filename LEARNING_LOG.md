# Learning Log

## S0: Setup (2026-10-10)

**Setup:** Temurin JDK 21, Git, IntelliJ and java-journey repo with roadmap layout and pushed to GitHub.

**What I Learned:** 
- `git add` stages changes (the list for the next commit). 
- `git commit` records that staged snapshot permanently, with a message.
- Git tracks files, not folders. `.gitkeep` is just a naming convention for a placeholder file, not a Git feature. `.gitignore` is the real feature.
- `git push -u origin main` links local `main` to `origin/main`, so a bare `git push` or `git pull` knows where to go.
- `git branch -d` only deletes a branch if its commits are reachable from the branch I'm standing on. `-D` forces it.

**Mistakes and surprises:**
- Called `git status` output an "error" when it was just "untracked files".
- Thought `.gitkeep` was built into Git.
- `git branch feature-x` creates a branch but doesn't switch to it (`git switch` does).

## S1: MoneyTrail statement parser (2026-12-13)

Records + compact constructors; primitives can't be null; Java builds objects with `new`, args by position; read a stack trace: first line = what, first own "at" = where.

## S2: First API (2026-12-26)

GET /api/transactions with Spring Boot; @RestController = @Controller + @ResponseBody; controllers must sit in or below the main class's package; 404 = no handler, 500 = my code threw.

## S3: Category totals (2026-12-27)

GET /api/summary/categories over 500 CSV rows; Files.readAllLines + Path, IOException is checked; totals in a HashMap with getOrDefault + put; hashCode picks the bucket, equals finds the match; a key changed after adding gets lost, so use immutable keys (String, enum, record).

## DSA: Contains Duplicate, Two Sum (2026-12-29)

Hashing swaps memory for speed: O(n²) loops become one O(n) pass. HashSet answers "have I seen this?" (add returns false for a repeat); HashMap also answers "where?". In Two Sum, look up target - current first, then store, or a number can match itself.

## S4: Monthly report and top 10 (2027-01-01)

GET /api/expenses/top and GET /api/summary/monthly; intermediate steps (filter, sorted, limit) are lazy, a terminal step (toList, count, collect) runs the stream, once only; groupingBy + summingDouble for totals per YearMonth; HashMap has no promised order, TreeMap sorts by key.

## S5: Exact money and auto categories (2027-01-01)

double can't store 0.1 exactly, so money uses BigDecimal built from a String; add returns a new object, compare with compareTo or signum, and divide needs a scale and a RoundingMode; an enum can carry fields and methods, so Category.fromDescription holds the keyword rules; match whole words, because CHOLA contains OLA.

## S6: Import report (2027-01-02)

GET /api/import/report shows imported and rejected lines; a sealed interface (Parsed / Rejected) lists every possible outcome, so a pattern-matching switch needs no default; catch matches the exception type, specific first and general last; expected failures are return values, exceptions are for when work can't continue; Optional is for "maybe no result", with orElse as the fallback.
