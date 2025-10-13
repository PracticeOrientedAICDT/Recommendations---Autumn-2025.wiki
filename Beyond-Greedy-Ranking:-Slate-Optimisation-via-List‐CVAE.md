[Link to the paper](https://openreview.net/pdf?id=r1xX42R5Fm), 2019

**CVAE -** List Conditional Variational Auto-Encoders, which learns the joint distribution of documents on the slate conditioned on user responses, and directly generates full slates. As of 2019 outperforms popular ranking methods consistently on various data.

Usual approach is *ranking model + candidate generation model*, CVAE combines the two steps into one. **How is it different?** Optimality can be defined as a desired user response vector on the slate. Solving the slate recommendation problem by direct slate generation differs from ranking because -  1. The entire slate is used as a training example instead of single documents, preserving numerous biases encoded into the slate that might influence user responses, 2. it does not assume that more relevant documents should necessarily be put in earlier positions in the slate at serving time. This model directly generates slates, taking into account all the relevant biases learned through training.

<img width="873" height="805" alt="Screenshot 2025-10-13 at 08 41 41" src="https://github.com/user-attachments/assets/32038fd8-117f-4ff6-b7f6-63d33e4712ff" />



**Optimal slate -** the *optimality* of a slate depends on the task. CVAE attempts to generate an optimal slate by conditioning on ideal user response **r***. Thus, author’s define mapping **R*→C** that transforms a user response vector **r** into a vector conditioning space **C** that encodes the user engagement metric they want to optimise for.

Authors tested their model on synthetic and real-world data. **Real-world data -** this data was taken from the RecSys 2015 YOOCHOOSE Challenge. This dataset consists of 9.2M user purchase sessions around 53K products. Each user sessions contains an ordered list of products on which the user clicked and if they chose to buy them.

*“Without seeing any optimal slates (Figure 6a) or slates with 4 or 5 total purchases (Figure 6b), List-CVAE can still produce close to optimal slates. Even training on slates with only 0, 1 or 2 total purchases (h= 40%), List-CVAE still surpasses the performance of all greedy baselines within 1000 steps (Figure 6c).”*

**Discussion -** The List-CVAE model moves away from the conventional greedy ranking paradigm, and provides the first conditional generative modeling framework that approaches slate recommendation problem using direct slate generation. By modeling the conditional probability distribution of documents in a slate directly, this approach not only automatically picks up the positional and contextual biases between documents at both training and inference time, but also gracefully avoids the problem of combinatorial explosion of possible slates when the candidate set is large. The framework is flexible and can incorporate different types of conditional generative models. In this paper we showed its superior performance over popular greedy and auto-regressive baseline models with a conditional VAE model.