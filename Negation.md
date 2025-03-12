# Negation 

### Papers
- [CONDAQA: A Contrastive Reading Comprehension Dataset for
Reasoning about Negation](https://aclanthology.org/2022.emnlp-main.598.pdf) 

  - Summary: Creates a dataset that has question-answer pairs focused on negation including varying negation cues. Data derived from wikipedia containing negation. Workers paraphrase, modify scope, and undo negation. Workers then create questions about implications then answer these to get the QA pairs.  do
  - Future work: It is noted in Sec. 6 that the model is not sensitive to changes in scope edits (i.e. when the true label and the edit label are different then the model preforms well, if the true label and the scope edit label are different then the model does bad). Increase sensitivity to scope edits. 
> Contributions: CondaQA dataset, consistency metric, fine-tuned models
