# Experiment Results

Here is the markdown table generated from your results:

| Experiment            | Model    | Strategy     | Accuracy   | F1-Macro   | Precision  | Recall     | F1 cls-1   | Prec cls-1 | Rec cls-1  |
| -----------------------| ----------| --------------| ------------| ------------| ------------| ------------| ------------| ------------| ------------|
| **BERT_oversampling** | BERT     | oversampling | **0.9415** | **0.9282** | 0.9193     | **0.9385** | **0.8972** | 0.8650     | **0.9319** |
| BERT_class_weight     | BERT     | class_weight | 0.9408     | 0.9266     | **0.9210** | 0.9327     | 0.8943     | 0.8748     | 0.9147     |
| BERT_none             | BERT     | none         | 0.9384     | 0.9240     | 0.9170     | 0.9319     | 0.8909     | 0.8659     | 0.9174     |
| IndoBERT_class_weight | IndoBERT | class_weight | 0.9384     | 0.9233     | 0.9198     | 0.9269     | 0.8892     | 0.8772     | 0.9015     |
| IndoBERT_none         | IndoBERT | none         | 0.9381     | 0.9226     | 0.9203     | 0.9250     | 0.8880     | 0.8799     | 0.8962     |
| IndoBERT_oversampling | IndoBERT | oversampling | 0.9381     | 0.9222     | 0.9219     | 0.9226     | 0.8871     | **0.8860** | 0.8883     |

## Explanation

The table above presents the performance metrics of two different language models (`BERT` and `IndoBERT`) tested across three class imbalance handling strategies (`none`, `class_weight`, and `oversampling`).

### Key Takeaways:

1. **Overall Best Performance**: 
   The **BERT** model combined with the **oversampling** strategy (`BERT_oversampling`) achieved the highest overall metrics, including the highest Accuracy (`94.15%`), F1-Macro (`92.82%`), and Recall (`93.85%`). It also performed the best on predicting the minority class (`cls-1`), achieving the highest F1 score (`89.72%`) for that specific class.

2. **Model Comparison (BERT vs IndoBERT)**: 
   In this specific experiment, the base `BERT` model consistently outperformed the `IndoBERT` model across all tested strategies. Even the baseline `BERT` model without any strategy (`BERT_none`) performed as well as or better than the best `IndoBERT` configuration.

3. **Impact of Imbalance Strategies**:
   - **For BERT**: Applying strategies to handle class imbalance improved performance. Both `oversampling` and `class_weight` outperformed the baseline (`none`). Between the two, `oversampling` yielded slightly better results than `class_weight`.
   - **For IndoBERT**: The strategies had very little impact on the results. The performance remained almost identical whether using `class_weight`, `none`, or `oversampling` (varying by less than 0.05% in accuracy). 

In conclusion, if you are selecting the best configuration for deployment based on these results, **BERT with oversampling** is the recommended choice as it provides the highest accuracy and the most robust handling of class 1.
