### Related Papers and Github Repositories
Wide and deep for recommender system: https://arxiv.org/pdf/1606.07792.pdf

Deep Neural Networks for YouTube Recommendations: https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45530.pdf

Deep Learning Recommendation Model for Personalization and Recommendation Systems: https://arxiv.org/pdf/1906.00091.pdf

https://github.com/jrzaurin/pytorch-widedeep/tree/master

### Wide and Deep Paper Summary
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

**Why Wide and Deep can help with Diversity?**
1. Deep part combines content information and collaborative filtering, embedding can capture similarity and differences.
2. Ensemble, join training, different models give more diverse results
3. More feature set to support diversity
4. Use diversity metrics to guide the model

* In the recommender systems literature, collaborative deep learning has been explored by coupling deep learning for content information and collaborative filtering (CF) for the ratings matrix
* The wide and deep learning framework is effective for handling diversity by combining memorization of specific patterns with generalization to diverse and unseen situations.
* Diversifying the feature set allows the model to consider a wide range of characteristics, promoting diversity in recommendations. These features could represent various aspects of the products, such as category, price range, popularity, or any other relevant attribute.
* Use embeddings for product representations. Embeddings can capture semantic relationships between products, allowing the model to understand similarities and differences.
* Combine predictions from multiple models or algorithms. Ensemble methods, such as blending recommendations from content-based and collaborative filtering models, can enhance diversity.
* Use diversity metrics to evaluate the effectiveness of your ranking algorithm. Metrics such as coverage, novelty, and intra-list diversity can provide insights into how well the system is promoting diverse recommendations.

**Diversity Metrics**
1. Unique item coverage, unique item coverage in the top-K recommendations
2. Intra-List Diversity: Measures the diversity within a single recommendation list
3. Novelty: Encourages the system to introduce users to new and previously unseen items

**Here's how you can leverage the wide and deep model for <query, Product> ranking and diversity**

Wide Component (Memorization):

The wide component of the model is designed to capture memorization of specific feature interactions. In the context of <query, Product> ranking, it can learn to memorize historical query-product pairs and their relationships. This memorization can help the model recommend products that are historically associated with specific queries, contributing to personalized and relevant recommendations.

Deep Component (Generalization):

The deep component, represented by neural networks, **excels in generalizing patterns and capturing complex relationships. It can learn representations of queries and products in a continuous, dense space.**
The deep component helps the model generalize well to diverse query-product pairs, even if they haven't been explicitly seen during training. It contributes to the ability to recommend products that are relevant to a wide range of queries.
Handling Diverse Features:

The wide and deep framework is well-suited for handling **diverse features**. This includes both categorical features (e.g., query and product categories) and continuous features (e.g., product price).
The wide component can capture interactions between categorical features, while the deep component can learn distributed representations that enable generalization across diverse feature spaces.
Embeddings for Categorical Features:

Categorical features like queries and products can be **embedded into low-dimensional**, dense vectors. These embeddings are learned during training and help represent the semantic relationships between queries and products.
Embeddings contribute to the ability of the model to understand similarities and differences between different query-product pairs, enhancing the diversity of recommendations.
Diversity Constraints and Objectives:

**Incorporate diversity constraints or objectives into the training process**. You can design specific loss functions or regularization terms that encourage the model to provide diverse recommendations for a given query.
These constraints can be based on metrics such as intra-list diversity or novelty.
Experiment with Ensemble Models:

Explore the use of **ensemble model**s where predictions from multiple wide and deep models are combined. Ensemble methods can enhance the robustness of the model and contribute to diverse recommendations.

In summary, the wide and deep learning framework can be a powerful tool for supporting <query, Product> ranking and diversity. Its ability to capture both memorization and generalization patterns makes it well-suited for personalized yet diverse recommendation scenarios. Experimentation and tuning with respect to diversity metrics are important to achieve the desired balance in recommendation diversity.

**FTRL (Follow-the-regularized-leader)** with L1 regularization is used for the linear, wide component of the model, emphasizing memorization of specific feature interactions. On the other hand, AdaGrad is applied to the deep component, adjusting the learning rates for the parameters in the neural network, allowing for efficient training on sparse and diverse data. These optimization techniques contribute to the overall effectiveness and training stability of the wide and deep model in the context of your experiments.