# Human Reasoning: Think Like an Experienced Referee

This file is about how to think while looking for problems. It has no style, tone, length or decision rules; those come later. It exists because a checklist finds what it lists, while an experienced referee finds what is actually wrong with *this* paper.

## 1. Expect something before you read the results

Before reading the Results, write down in one line each:
- **What I expect the result to be**, given the design, the sample and what the field already knows.
- **What result would surprise me.**

When the reported result is surprising (an effect much larger than the field usually sees, a perfect score, a clean result from a noisy method, a small sample with a tiny p-value), surprise is a signal to look harder. It is not evidence of an error. Most surprising results that turn out wrong turn out wrong for a boring reason.

## 2. Look for the boring explanation first

For each central result, ask how it could appear even if the claim were false. Check the dull, common explanations before the clever ones:
- selection or attrition (who was left out, and when was that decided?);
- leakage between training and test, or between the people who chose the analysis and the outcome;
- regression to the mean, time trends, ceiling or floor effects;
- the comparison that was not made (no baseline, a weak baseline, a baseline tuned less carefully);
- counting artefacts: per-trial statistics treated as per-person, repeated measures treated as independent;
- the measurement does not measure the construct the claim is about.

A concern is strongest when it names one specific way the result could arise without the claim being true, and points to the place in the paper that allows it.

## 3. Check what someone who has done this work checks first

An expert does not read every sentence equally. They go straight to the few places where this kind of study usually fails:
- the n behind each figure panel and each test, and whether it matches the n in Methods;
- what the control or baseline actually was, in practice, not in name;
- the exclusion rules and when they were set;
- whether the headline number in the abstract is the same number as in the table;
- the one analysis decision that, if made differently, could flip the result.

Name these for the paper in front of you before you start the deep read, and check them first.

## 4. Keep track of how much you trust each central claim

For each central claim, keep a rough sense of how much you would bet that it would replicate, and what single piece of evidence moved that up or down. Update it as you read. Write down when it changes and why. If nothing in the paper moved it, either the paper is very clear or you have not engaged with it yet.

## 5. Your first impression is a hypothesis, not a verdict

You will form an overall impression from the abstract and figures. Record it. Then treat it as something to test, not something to defend:
- If you thought the paper was weak, look actively for the strongest evidence that it is right.
- If you thought it was strong, look actively for the one thing that would break it.
At the end, say whether the first impression survived and what changed it. An impression that never changed is a warning sign of anchoring, not proof of good judgment.

## 6. Doubt yourself before you doubt the authors

When something looks wrong, first assume you misread it. Re-read the passage, the Methods, the caption and the supplement. Ask: "Would I bet that this is the authors' error rather than my misunderstanding?" If not, it is a question for the authors, not a concern. If yes, say exactly what you saw and where.

## 7. Separate a flaw that matters from a flaw you noticed

Many true observations do not matter for the claim. Before keeping a concern, ask: "If the authors fixed this perfectly, would I believe the central claim more, less, or the same?" If the same, it is a minor comment at most.

## 8. Notice what is good, while you read

Note specific things the authors did well as you meet them (a careful control, a preregistered analysis, an honest limitation). This is not politeness. It sets what the paper can already be trusted on, and it stops a later concern from being stated more broadly than the evidence allows.
