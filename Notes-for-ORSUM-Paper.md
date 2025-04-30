# 1 Introduction

* Discussions in scientific documents are nuanced and multi-faceted
  * Multiple viewpoints may coexist and no single opinion dominates
* Most abstractive product opinion summarization datasets are synthetic
  * Redundant cut-and-paste extracts built by combining extracted snippets or by sampling
* Scientific meta-reviews
  * Controversies
  * Consensuses
  * Decision making
* ORSUM dataset
  * Open-sourced paper and meta-reviews from OpenReview
  * 15,062 meta-reviews and 57,536 reviews from 47 conference venues
  * Large-scale real-world data, enabling applications of supervised abstractive summarization methods and more fine-grained textual analysis
  * Structured content, including ratings on presence of agreements/disagreements, strengths/weaknesses, and multi-turn discussions, will benefit related tasks.
* Distinct challenges
  * Decision Consistency
  * Discussion Involvement
* Proposed prompting method: Checklist-guided Iterative Introspection
* Proposed evaluation framework: reference-free LLM-based metrics on key quality aspects of meta-reviews

# 2 Related Work
* Three stages of opinion summarization:
  * aspect extraction: identifies specific features
  * polarity identification: assesses the sentiment towards each aspect
  * summary generation: compiles aspects and sentiments
* Unsupervised abstractive approaches are validated to be more fluent, informative, coherent, and concise than traditional extractive summaries
* Synthetic pseudo-summaries in the product review domain: detached from real-world distributions, possibly irrelevant or inconsistent with input documents, and ignoring important underlying details
* MReD focuses on structure-controlled text generation, while ORSUM provides a prompting-based solution, with broader evaluations

# 3 Task Formation
* Task of Scientific Opinion Summarization
  * Given: a research paper’s title, abstract, and set of reviews
  * Generates: a meta-review, summarizing the reviews’ opinions, to make a decision recommendation for acceptance or rejection
  * Entails: 
    * Summarizing the paper’s key strengths and weaknesses
    * Explicitly evaluating whether the strengths surpass the weaknesses

# 4 Dataset

