# OPINIONDIGEST Framework

Opinion set of a review r: `O_r = {(o_i, pol_i, a_i)}` (opinion phrases, polarity, aspect categories)

Step 1: opinion extraction using a pre-trained tagging model

Step 2: opinion selection
- opinion merging: for each o in O_e, iterate through existing cluster greedily added to the first where average word embedding of opinion phrase are similar cos(v_i, v_i) >= theta, or a new cluster, with Repr(C_i) closest to centroid.
- opinion ranking:
- opinion filtering (opt):



Step 3: summary generation
