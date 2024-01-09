# Paper Summary

**However, deep neural networks with embeddings can over-generalize and recommend less relevant items when the user-item interactions are sparse and high-rank.**

In the context of matrix factorization or embedding-based models, "rank" refers to the number of latent factors used to represent users and items. When user-item interactions are sparse and high-rank, it means there are not many instances of users interacting with items, and the recommendation task is complex with many latent factors involved. This complexity can lead to challenges, including over-generalization and potentially recommending less relevant items due to the sparsity of interactions.

**Exploitation ([ˌeksplɔɪˈteɪʃn], exploit[ɪkˈsplɔɪt , ˈeksplɔɪt] 开发) vs exploration in recommender system**

* Exploitation suggests items to users based on the system's current knowledge about their preferences and historical interactions. It focuses on recommending items that are likely to be of immediate interest to the user.
Example: If a recommendation system knows that a user has previously enjoyed science fiction movies, exploitation would involve suggesting the latest science fiction releases or popular titles in that genre.
* Exploration introduces some level of randomness or diversity in the recommendations to discover new items or to better understand the user's evolving preferences. It aims to balance the desire to show familiar items (exploitation) with the need to introduce variety and potentially uncover hidden user preferences.

**Transitivity of Correlation**

The transitivity property in correlation implies that if there is a correlation between A and B, and between B and C, then there should also be a correlation between A and C. The process of generalization is based on the transitivity of correlation. This could mean that the model is leveraging correlations between different features to make predictions or discover patterns.