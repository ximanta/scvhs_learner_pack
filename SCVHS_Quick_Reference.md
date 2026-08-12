# SCVHS Quick Reference

## What SCVHS Is

SCVHS is a five-phase methodology you follow every sprint when you work with AI tools. It ensures that you understand and own every artifact the AI produces.

The five phases always run in this order:

```
SPECIFY → CONSTRUCT → VALIDATE → HARDEN → SHIP
```

You do not move to the next phase until the current one is complete.



## The Five Phases

| Phase | What You Do | What You Produce |
|---|---|---|
| **SPECIFY** | Write a complete, testable spec before anything is built | Spec File |
| **CONSTRUCT** | Build the artifact, either by hand or using AI, depending on your mode | The artifact (AI-generated or hand-built) |
| **VALIDATE** | Read the artifact against your spec, construct by construct. Record every entry in the Decision Log as you go | Decision Log with all entries filled in |
| **HARDEN** | Fix every defect you flagged. Record the fix in the same Decision Log entry | Corrected artifact and completed Decision Log |
| **SHIP** | Commit the corrected artifact and the completed Decision Log together | Final git commit and push |



## The Three Modes

Your sprint brief tells you which mode you are in. Your mode determines who builds the artifact and how much scaffolding you get in Validate.

| Mode | Who Builds | Comprehension Primitive | Decision Log Entries |
|---|---|---|---|
| **Mode 1: Hand-First** | You write spec and you build by hand against the spec. Then you give the same spec to AI and validate the AI version as a foil. | Not required (you are the one building) | All Constraints and Acceptance Criteria |
| **Mode 2: Generate-then-Explain** | AI builds from your spec | Required if specified in README.md | All Constraints and Acceptance Criteria |
| **Mode 3: Full SCVHS** | AI builds from the spec that AI generates| Required if specified in README.md| Defective Constraints and Acceptance Criteria |


## Key Terms

**Spec**
You (Mode 1 and 2) and AI (Mode 3) write the spec before construction begins. Spec is written based on provided README.md. It must be precise enough that an AI tool can build the artifact from it with no extra guidance. Always have your spec based on the README.md.

**Comprehension Primitive**
Before you give your spec to the AI tool (Modes 2 and 3), you hand-write one minimal example of the core construct type. Write it in the spec. It takes 10-20 minutes. Its only purpose is to give you the minimum mental model you need to read and evaluate the AI's output.

**Decision Log**
You fill in the Decision Log in real time as you read the AI output. One entry per constraint and one entry per acceptance criterion in your spec. You record: whether it matches the spec, the defect if it does not, how you caught it, and the fix you applied.

**Scaffolding Fade**
Your mode advances as your mastery grows. You start a new technology in Mode 1 (build by hand). You move to Mode 2 (AI builds, you explain everything). You move to Mode 3 (AI builds, you validate independently). You never go backwards on a technology once you have advanced.

---

## Sprint Completion Requirements

Every sprint ends with:

1. **The final solution to submit**: The AI-generated file with every defect fixed
2. **The completed Spec File**
3. **The completed Decision Log**: Every entry filled in, every fix recorded


