TOPSIS-Based Selection of Best Pre-trained Model for Text Summarization


Objective
To rank multiple pre-trained text summarization models and determine the best model based on:
ROUGE performance metrics
Inference time
Model size


Models Evaluated
 The pre-trained models which  were considered:
facebook/bart-large-cnn
google/pegasus-cnn_dailymail
t5-large
facebook/bart-base
t5-base

Evaluation Criteria
Criterion	Description	Type

ROUGE-1	Unigram overlap score	Benefit

ROUGE-2	Bigram overlap score	Benefit

ROUGE-L	Longest common subsequence	Benefit

Inference Time (ms)	Average prediction time	Cost

Model Size (MB)	Storage requirement	Cost

Benefit criteria: Higher values are better

Cost criteria: Lower values are better


Weights Assigned

To prioritize summarization quality, the following weights were used:
Criterion	Weight
ROUGE-1	0.30
ROUGE-2	0.30
ROUGE-L	0.20
Inference Time	0.10
Model Size	0.10



 TOPSIS Steps used

Construct the decision matrix
Normalize the decision matrix
Apply weights to normalized values
Identify ideal best and ideal worst solutions
Calculate separation measures
Compute TOPSIS closeness coefficient
Rank models based on TOPSIS score

Result

## TOPSIS Ranking Results

Based on the computed TOPSIS scores, the models are ranked from best to worst

![TOPSIS Ranking of Text Summarization Models](graph2_11feb.png)


Technologies Used
Python

NumPy

Pandas

Matplotlib

Google Colab


