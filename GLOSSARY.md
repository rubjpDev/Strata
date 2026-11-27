# Strata

Cloud-agnostic system design learning platform where Learners practice written architecture scenarios and receive structured AI mentor feedback.

## Language

**Learner**:
A person using Strata to practice system design and track their progress.
_Avoid_: User, Student, Mentee, Candidate

**Level**:
The plain-language difficulty classification of an Exercise (`Beginner`, `Intermediate`, and post-MVP `Advanced`). Exact certification mappings are Provider Lens metadata, not Level names.
_Avoid_: Tier, Track, Rank, Foundations, Associate, Professional

**Provider Lens**:
The cloud perspective (`Agnostic`, `AWS`, `GCP`, `Azure`) through which a canonical Exercise maps architecture concepts to provider-specific services and certifications.
_Avoid_: Cloud Mode, Provider Filter, Flavor

**Exercise**:
A curated system-design scenario paired with its rubric and Provider Lens mappings.
_Avoid_: Problem, Challenge, Lab, Question

**Draft**:
A Learner's editable written architecture design for an Exercise under a chosen Provider Lens before it is submitted as an Attempt.
_Avoid_: Unsubmitted Attempt, Work in Progress Answer

**Attempt**:
A Learner's written architecture design submitted for an Exercise under a chosen Provider Lens.
_Avoid_: Answer, Solution, Submission

**Evaluation**:
The AI mentor's structured rubric feedback on an Attempt, covering scores, strengths, gaps, and an improvement plan.
_Avoid_: Grade, Review, Correction, Score

**Not started**:
The progress state of an Exercise + Provider Lens pair with no Draft or Attempt.

**Drafting**:
The progress state of an Exercise + Provider Lens pair with an active Draft but no Attempt.

**Practicing**:
The progress state of an Exercise + Provider Lens pair with at least one Attempt but no passing Evaluation.

**Passed**:
The progress state of an Exercise + Provider Lens pair whose best Evaluation meets the pass threshold but not the mastery threshold.

**Mastered**:
The progress state of an Exercise + Provider Lens pair whose best Evaluation meets the mastery threshold.

## Writing style

Avoid corporate buzzwords and AI clichés. Do not use the words "gate", "gated", "gatekeeping", "delve", "unlock", or "navigate". Use plain words like "block", "restrict", "require", or "step" instead.
