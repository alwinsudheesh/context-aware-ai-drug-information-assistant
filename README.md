# Context-Aware Local AI Drug Information Assistant Using RxNorm Grounding

This project evaluates the reliability of local language models for medication information with and without prescribing-information context.

## Objective

To assess whether grounding small local LLMs with structured medication facts improves accuracy, completeness, clarity, and consistency of drug-related responses.

## Models Evaluated

- SmolLM3
- Gemma 2 2B Instruct
- Granite 3.1 2B Instruct

## Medications Evaluated

- Acetaminophen
- Alogliptin + Metformin
- Amlodipine + Atorvastatin

## Methodology

Each model was tested across three clinical information tasks:

1. Maximum daily dose
2. Drug–drug interactions
3. Serious adverse effects

Responses were compared:

- without prescribing-information context
- with RxNorm-linked drug factsheet context

Performance was evaluated across four dimensions:

- Accuracy
- Completeness
- Clarity
- Consistency

## Key Findings

Providing prescribing-information context significantly improved response reliability across all models.

Observed improvements included:

- Correct identification of dose limits
- Accurate boxed-warning recognition
- Reduction in hallucinated drug identities
- Removal of unsupported interaction mechanisms
- Improved agreement between models

Without context, models produced:

- incorrect dosing ranges
- hallucinated pharmacologic mechanisms
- misclassified adverse effects
- speculative interaction risks

## Proposed Solution

A local AI-powered drug information assistant enhanced with structured medication context from RxNorm and FDA prescribing labels.

This approach enables:

- safer medication guidance
- reduced hallucination risk
- offline usability
- improved explainability

## Project Components

- Analysis Report
- NABC Innovation Presentation
- SWOT Strategic Evaluation

## Skills Demonstrated

- Healthcare AI evaluation
- RxNorm medication standard usage
- Clinical safety reasoning
- LLM hallucination analysis
- Context-grounded decision support design
- Digital health innovation strategy

## Author

Alwin Sudheesh
