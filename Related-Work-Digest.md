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

**AutoMeta: opinion extraction (plus evidence?), opinion merging**

# Proposition-Level Clustering

# Decision-Focused

# Aspect-Controllable
