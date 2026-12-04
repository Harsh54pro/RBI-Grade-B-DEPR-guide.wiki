# Quiz Format

Quizzes are stored as simple text files so anyone can add questions and a website can display them later.

## Where files go

`/quizzes/phase1-mcq/<topic>.yml`, for example `/quizzes/phase1-mcq/monetary-policy.yml`

## Format

Each question is one entry in the file:

```yaml
- id: monetary-policy-001
  question: Which rate is the rate at which RBI lends to banks against government securities under the LAF?
  options:
    A: Reverse repo rate
    B: Repo rate
    C: Bank rate
    D: CRR
  answer: B
  explanation: Under the Liquidity Adjustment Facility, banks borrow from RBI by pledging government securities at the repo rate.
  topic: Money and Banking
  difficulty: easy
  source: RBI, Monetary Policy Statement (add the exact document and date)
```

## Rules

- **id**: topic name plus a running number, and it must be unique
- **options**: exactly four, labelled A to D
- **answer**: a single letter
- **explanation**: required. Explain why the answer is right, and ideally why the others are wrong
- **difficulty**: `easy`, `medium` or `hard`
- **source**: required. Do not add a question without one
- Keep indentation exactly as shown (use spaces, not tabs)
- Write original questions. Do not copy from paid test series or books

## Phase 2 practice questions

Use `/quizzes/phase2-descriptive-practice/<topic>.md`. Include the question, the marks it would carry, a model answer following the structure in [Writing Guidelines](Writing-Guidelines), and sources.

## Checking your work

A free tool such as yamllint.com can catch formatting mistakes. Later we may add an automatic check that flags broken files when you submit a pull request.
