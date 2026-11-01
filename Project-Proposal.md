# Benefits Eligibility Navigator — Project Proposal

## Problem Statement

Millions of eligible low-income Americans do not receive public benefits they qualify for, because eligibility rules are fragmented across many federal and state programs, each with different income thresholds, household definitions, and documentation requirements. People in need often do not know which programs apply to them, and existing eligibility screeners require users to already know program names and navigate long, jargon-heavy questionnaires per program. For example, according to the U.S. Department of Agriculture's Food and Nutrition Service, SNAP, one of the more well-known public benefits programs, served 88% of people who were estimated to be eligible in FY 2022. USDA estimated that about 38 million people were eligible each month, while approximately 34 million participated, meaning roughly 12% of eligible people—about 4 million people per month—were not participating.

This gap is not only a knowledge problem but also an uncertainty problem. Applicants rarely know their exact countable income after deductions, have irregular or seasonal earnings, or are unsure whether a given circumstance (partial disability, informal custody) meets a program's specific definition. A static rules form cannot handle this ambiguity well; it either demands precision the user doesn't have, or returns a yes/no response that fails to account for edge cases.

The Benefits Eligibility Navigator addresses these issues by letting a user describe their situation in plain language and incomplete terms, then returning a per-program likelihood of eligibility along with a plain-language explanation. It will identify programs the user may not have known to check, even when their own information is partial or approximate.

## Why AI

Eligibility rules themselves are largely deterministic and can be implemented as a lookup table. The reason this problem calls for machine learning rather than a rules engine is the gap between official criteria and what a real user can actually report:
•         Free-text input: users describe their situation in natural language, not structured fields. Extracting income, household size, employment status, and disability status from a sentence like "I lost my job last month, I have two kids, and I'm on disability." is a named-entity extraction problem, not a rules problem.
•         Incomplete and noisy information: users round numbers, skip fields, or misremember exact figures. A model trained to predict eligibility probability under missing or imprecise input can produce a useful, calibrated answer where a rules engine would simply fail or demand more data than the user has.
•         Multi-program, probabilistic output: a household can plausibly qualify for several programs at once, each with its own threshold logic. Framing this as multi-label classification with calibrated per-program probabilities (rather than binary yes/no) lets the tool communicate confidence honestly, which matters for a tool making claims about people's access to public resources.
The model will be trained on labels generated from public, codified eligibility rules (ground truth), but learns to infer likely eligibility from degraded, partial versions of that same input, which is the actual prediction task a real user presents. 

## Societal Impact

Participation gaps in public benefits programs are well documented: the USDA and other agencies routinely report that a meaningful share of SNAP-eligible households do not enroll, and similar gaps exist across unemployment insurance, WIC, and LIHEAP. Non-participation is concentrated among people least equipped to navigate fragmented bureaucracy; those working multiple jobs, without reliable internet access, or unfamiliar with program terminology, which means the access gap itself tracks existing inequity.

A tool that lowers the barrier to discovering eligibility (plain language in, plain language out, no prior knowledge of program names required) directly targets economic inclusion: helping people claim resources they are already entitled to, with no change to policy or funding required. The explanation layer (why a household does or doesn't qualify) also has an educational function, helping users understand criteria well enough to self-advocate or correct documentation issues before formally applying. By creating this tool, we aim to close the gap between eligibility and participation in public benefits programs to help people receive resources they are rightfully entitled to.

## Proposed Solution and Plan

The system will have three components: a synthetic data generator adapted to produce labeled eligibility scenarios from public program rules, a tabular classifier that outputs a per-program probability from noisy/incomplete household input, and an NLP layer that extracts structured fields from a user's free-text description. A plain-text explanation will then be generated deterministically based on the eligibility rules and this result. The app itself will be a lightweight web frontend calling an API that wraps the model pipeline, deployed as a live hosted URL. 
Because no sufficiently detailed, publicly available dataset contains household-level eligibility together with the incomplete and noisy information targeted by this project, we will construct a synthetic dataset from publicly documented eligibility rules. Complete synthetic households serve as ground truth, after which controlled degradations simulate the uncertainty present in real user-provided information.
Work is scoped to a single state's programs initially (clearly stated as a deliberate limitation) to keep eligibility-rule complexity tractable within the semester.

## Team and Scope

Given a team of 3 members, our suggested workstream split is as follows: one member on data generation and the core classifier/calibration, one on the NLP extraction and explanation layer, one on the app frontend, API, and deployment — with all three collaborating across the integration phase.

In scope: Louisiana's program set (SNAP, Medicaid, and related state-administered benefits), synthetic training data generated from public eligibility rules, a calibrated multi-label classifier, free-text input extraction, plain-language per-program explanations, a deployed web app.
Out of scope for this semester: multi-state rule coverage, real user data collection, and handling live policy changes to eligibility rules (the model is trained against a fixed rule snapshot).

