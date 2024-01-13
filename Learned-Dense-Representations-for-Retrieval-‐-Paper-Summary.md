### Text Ranking
Pretrained Transformers for Text Ranking: BERT and Beyond
https://arxiv.org/pdf/2010.06467.pdf
https://aclanthology.org/2021.naacl-tutorials.1.pdf

### MT-DNN
Multi-Task Deep Neural Networks for Natural Language Understanding: https://arxiv.org/pdf/1901.11504.pdf

https://github.com/namisan/mt-dnn

### MT-BERT (baseline, v1)
MTBert: https://github.com/ABaldrati/MT-BERT

MtBERT: Aspect prediction task is useful for the retrieval task. The models that jointly learn the two types of tasks could capture commonality from both and generalize better.

MT-BERT: Fine-tuning BERT for Downstream Tasks Using
Multi-Task Learning: https://web.stanford.edu/class/cs224n/final-reports/final-report-169730024.pdf

### Multi-aspect dense retrieval (v2)
Multi-Aspect Dense Retrieval: https://dl.acm.org/doi/pdf/10.1145/3534678.3539137

A Multi-Granularity-Aware Aspect Learning Model for Multi-Aspect Dense Retrieval: https://arxiv.org/pdf/2312.02538.pdf

Reproducibility Analysis and Enhancements for multi-aspect dense retriever with aspect learning: https://arxiv.org/abs/2401.03648
https://github.com/texttron/tevatron
https://github.com/sunxiaojie99/Reproducibility-for-MADRAL
https://github.com/sunxiaojie99/Reproducibility-for-MADRAL/blob/main/src/tevatron/modeling/madr.py

### Benchmark for IR tasks
BEIR (a heterogeneous benchmark containing diverse IR tasks): https://github.com/beir-cellar/beir

### Pretrained Transformers for Text Ranking - Paper Summary
* The goal of text ranking is to generate an ordered list of texts retrieved from a corpus in response to a query for a particular task.
* Two categories of techniques: transformer models that perform reranking in multi-stage ranking architectures and learned dense representations that perform ranking directly
* The most straightforward application of transformers to text ranking is to convert the task into a text classification problem, and then sort the texts to be ranked based on the probability that each item belongs to the relevant class.
* In the context of transformers, the general setup of ranking with dense representations involves learning transformer-based encoders that convert queries and texts into dense, fixed-size vectors. In the simplest approach, ranking becomes the problem of approximate nearest neighbor (ANN) search based on some simple metric such as cosine similarity
* One key limitation of BERT is its **inability to handle long input sequences** and hence difficulty in ranking texts beyond a certain length. As with multi-stage ranking architectures, **limitations on text length and effectiveness–efficiency tradeoffs** are important considerations. It becomes increasingly difficult to **accurately capture the semantics of longer texts with fixed-sized representations**
* At a high level, there are three current approaches: apply existing transformer models with minimal modifications, adapt existing transformer models, perhaps adding additional architectural elements, and redesign transformer-based architectures from scratch.
* For text ranking, is the simple answer to build bigger models? Probably not, since ranking has important differences with many traditional NLP tasks. But if not, what are the evolving roles of zero-shot learning, distant supervision, transfer learning, domain adaptation, data augmentation, and task specific fine-tuning?