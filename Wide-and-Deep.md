# Paper Summary

**However, deep neural networks with embeddings can over-generalize and recommend less relevant items when the user-item interactions are sparse and high-rank.**

In the context of matrix factorization or embedding-based models, "rank" refers to the number of latent factors used to represent users and items. When user-item interactions are sparse and high-rank, it means there are not many instances of users interacting with items, and the recommendation task is complex with many latent factors involved. This complexity can lead to challenges, including over-generalization and potentially recommending less relevant items due to the sparsity of interactions.

**Exploitation ([ˌeksplɔɪˈteɪʃn], exploit[ɪkˈsplɔɪt , ˈeksplɔɪt] 开发) vs exploration in recommender system**

* Exploitation suggests items to users based on the system's current knowledge about their preferences and historical interactions. It focuses on recommending items that are likely to be of immediate interest to the user.
Example: If a recommendation system knows that a user has previously enjoyed science fiction movies, exploitation would involve suggesting the latest science fiction releases or popular titles in that genre.
* Exploration introduces some level of randomness or diversity in the recommendations to discover new items or to better understand the user's evolving preferences. It aims to balance the desire to show familiar items (exploitation) with the need to introduce variety and potentially uncover hidden user preferences.

**Transitivity of Correlation**

The transitivity property in correlation implies that if there is a correlation between A and B, and between B and C, then there should also be a correlation between A and C. The process of generalization is based on the transitivity of correlation. This could mean that the model is leveraging correlations between different features to make predictions or discover patterns.

Memorization can be achieved effectively using cross-product transformations over sparse features, such as AND(user_installed_app=netflix, impression_app=pandora”), whose value is 1 if the user installed Netflix and then is later shown Pandora.  **One limitation of cross-product transformations is that they do not generalize to query-item feature pairs that have not appeared in the training data.**

Cross-product transformations are effective for memorization but have a drawback—they do not generalize well to query-item feature pairs that have not appeared in the training data. Suppose the training data includes instances where users have installed Netflix and were shown Pandora, leading to a memorized pattern. Now, if there's a new user who installed Netflix but hasn't been shown Pandora (an unseen combination), the model, relying solely on cross-product transformations, may struggle to generalize and predict the outcome accurately for this new scenario. In essence, while memorization helps the model capture specific patterns from the training data, the limitation arises when it encounters unseen combinations during prediction. The model might not effectively generalize to new, diverse scenarios that were not well-represented in the training data. 

**High-dimensional categorical features**

The term "high-dimensional" in this context refers to categorical features that have a large number of possible categories. For instance, a feature like "user ID" or "product ID" in a dataset with many users or products can be considered high-dimensional if there are a large number of unique IDs.