---
title: "15. Final test and practical review"
date: 2026-12-01
marp: true
theme: marp-mru
paginate: true
headingDivider: 2
layout: lecture
toc: true
---

<!-- 
_class: title_slide
_paginate: skip
-->

## <!--fit-->DATA 3464: Fundamentals of Data Processing
### <!--fit-->Final test and practical review

Charlotte Curtis
December 1, 2026

## Today's goals
* Reassure you about the written test on Thursday
* Share info about the practical exam on Dec 17th
* Address any of your burning questions about remaining material

## Written test info
* 15 questions multiple choice, taken from lecture topics
* 4 long-answer questions, taken from labs and [assignment 2](/slides/a2_summary.pdf). Specifically:
  - EDA
  - Dealing with outliers and fancy encoding techniques
  - Text wrangling
  - Audio processing

## Practical test info
* You will be given some starter code and a well-behaved dataset, then asked to:
  1) Load, split, and explore it
  2) Build a processing pipeline, justifying your choices
  3) Evaluate the performance of a model (I'll tell you which one to use)
  4) Go back and make a change to try to improve (just once)
* You will also be given a copy of **your assignment 3** and asked to make some changes

## Practical test tips
* Comment your code — if you want to do something and can't get it to work, the intent is still worth part marks
* If you get into a debug spiral, switch to a different task
* Tell me why you're doing things, don't just randomly make changes. E.g:
    * (in the processing step) `# Use a plain one-hot encoder, it's a low-cardinality nominal feature`
    * (in the last step) `# add PolynomialFeatures to see if there are interaction effects`

## Examples of last year's A3 questions
* For a "Rate my Professor" based dataset: 
    * What is the percentage of "high" reviews per department?
    * Is `difficulty` related to `qualityRating`? Create an appropriate visual to answer this question.
* For a political dataset?
    * How does the class distribution compare between the NDP and UCP legislatures? Create an appropriate visual to answer this question.
    * Is there an individual speaker (or party, if not enough samples from unique speakers) that deflects the most?

## Preparation
* You may put whatever you want on your H drives — lab exercises, assignments, sample code, etc
    - I'll be hanging out in the lab this Wednesday as a drop-in help session
    - December 9th I have a practice run prepared
* You may go back through your old work and add commentary
* You should make sure you understand all your submitted work
* You should practice writing code without AI* assistance
* You should think about what questions I might ask you about your A3 dataset

<footer>*tab completion will still be available, as will library documentation</footer>

## Examples of funky code

<div data-marpit-fragment>

```python
pd.concat([df1, *other_dfs])
```

</div>

<div data-marpit-fragment>

```python
common_params = {
    "n_init": "auto",
    "random_state": random_state,
}

KMeans(n_clusters=3, **common_params)
```

</div>

<div data-marpit-fragment>

```python
plot([int(i) for i in df.index], df["YEAR"])
```

</div>

## Presentations next Tuesday
* Please sign up for a presentation time slot (link to Google Doc on D2L)
* I will take your presentations and number them accordingly to avoid logging in/out or switching display computers