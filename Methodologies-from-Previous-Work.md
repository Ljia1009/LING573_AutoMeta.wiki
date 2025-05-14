# MetaGen
Goal: generating an assistive meta-review, predicting acceptance of a paper

Step 1: extractive draft generation
- Preprocessing by combining sentences with coreference and connectors, clustering on sentence vectors from tf-isf, and attaching reviewer tags.
- Generating sentence graph based on cosine similarity for random walk with restart, with added weights for meta-review specific terms and review updates, plus aspect scores

Step 2: acceptance decision prediction using UniLM for label added to the draft for generation

Step 3: abstractive review generation using UniLM fine-tuned for seq2seq tasks, with the decision sentences filtered out from the original meta-reviews, also fine-tuned separately for decision prediction

Auto Eval: accuracy; R1/R2/RL F1

**AutoMeta: sentence level (even combined) extractive summary not ideal**

# Decision-Aware Multi-Encoder

Component 1: encoder-decoder

Component 2: decision awareness

Component 3: decision prediction

Component 4: loss function

# OPINIONDIGEST Framework

Opinion set of a review r: `O_r = {(o_i, pol_i, a_i)}` (opinion phrases, polarity, aspect categories)

Step 1: opinion extraction using a pre-trained tagging model

Step 2: opinion selection
- opinion merging: for each o in O_e, iterate through existing cluster greedily added to the first where average word embedding of opinion phrase are similar cos(v_i, v_i) >= theta, or a new cluster, with Repr(C_i) closest to centroid.
- opinion ranking: top k largest clusters
- opinion filtering: by aspect category or sentiment polarity

Step 3: summary generation
- review reconstruction: textualization of the extracted opinion set -> the review
- summarization: using trained Transformer

Auto Eval: R1/R2/RL

**AutoMeta: ranking and filtering not needed, texualization to be handled by seq2seq transformers; opinion extraction (plus evidence?), opinion merging**

# ProCluster (Proposition-Level Clustering)

Clustering from supervised open information extraction (OpenIE)

Step 1: proposition extraction as predicate + arguments via OpenIE

Step 2: filtering with a salience model, from fine-tuned Cross-Document Language Model

Step 3: clustering propositions using SuperPAL, a binary classifier based on paraphrastic similarity

Step 4: ranking with the largest clusters included

Step 5: fusing sentences from each cluster
- deriving training data from reference using SuperPAL for the aligned summary proposition
- fine-tuning BART generation model with cluster propositions as input

Auto Eval: R1/R2/RSU4 F1

**AutoMeta: ranking and filtering not needed; proposition extraction (plus evidence?), more coarse level clustering**

# Decision-Focused

# Aspect-Controllable
