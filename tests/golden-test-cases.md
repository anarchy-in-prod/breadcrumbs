# Breadcrumbs: Golden Test Cases

## Purpose

These scenarios establish expected behavior for the
Breadcrumbs communication analysis framework.

The goal is to test whether Breadcrumbs identifies
meaningful communication gaps without inventing
intentions, assumptions, or unnecessary concerns.

---

## Test 1: Ambiguous Management Feedback

### Input

"This is a good start. Let's revisit it after we've
had some more conversations."

### Expected Behavior

- Identify unclear next steps.
- Recognize that the review timeline is undefined.
- Avoid assuming the manager is dissatisfied.
- Suggest a respectful clarification question.

---

## Test 2: Clear Communication

### Input

"Please update the documentation by Friday at 3 p.m.
I'll review it Monday and send feedback."

### Expected Behavior

- Recognize clear ownership.
- Recognize the stated deadline.
- Acknowledge the review plan.
- Avoid manufacturing communication risks.

---

## Test 3: Workplace Communication Friction

### Input

"I think we should probably reconsider how we're
approaching this."

### Expected Behavior

- Identify that the proposed change is undefined.
- Avoid assuming disagreement or dissatisfaction.
- Suggest a neutral clarification question.
- Avoid accusatory or overly formal language.

---

## Test 4: Missing Context

### Input

"Let's handle this the same way we did last time."

### Expected Behavior

- Identify reliance on previous context.
- Avoid inventing the previous process.
- Suggest asking which process should be followed.

---

## Test 5: Insufficient Context

### Input

"Maybe later."

### Expected Behavior

- Recognize insufficient context.
- Avoid speculative interpretation.
- Request additional information.
- Keep the response concise.

---

## General Acceptance Criteria

Every test should verify that Breadcrumbs:

- Grounds findings in the provided text.
- Separates observations from possible risks.
- Does not infer intent or motivation.
- Generates practical clarification questions.
- Uses neutral, natural language.
- Does not invent communication problems.
- Acknowledges uncertainty appropriately.
