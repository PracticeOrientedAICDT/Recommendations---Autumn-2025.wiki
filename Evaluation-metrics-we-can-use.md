Important note - most of these are offline metrics as we may not have time to a/b test with real users

## 1. **Precision@K**
- **Meaning:** Measures how many of the top-K recommended items are actually relevant to the user.
- **Example:** If 4 out of the top 10 recommended movies were actually liked, Precision@10 = 0.4.
- **Use:** Good for measuring _accuracy_ of top results.
## 2. **Recall@K**
- **Meaning:** Measures how many of the relevant items were successfully recommended within the top-K.
- **Example:** If a user liked 8 movies in total and you correctly recommended 4 of them in the top 10, Recall@10 = 0.5.
- **Use:** Good for measuring _coverage_ of user interests.
### 3. **F1-Score@K**
- **Meaning:** Harmonic mean of Precision and Recall. Balances the two.
- **Formula:** `F1 = 2 × (Precision × Recall) / (Precision + Recall)`
- **Use:** Used when both accuracy and coverage matter equally.
## 4. **NDCG@K (Normalized Discounted Cumulative Gain)**
- **Meaning:** Considers _both_ correctness and the _ranking order_ of recommended items.
- **Intuition:** Correct items appearing higher in the list contribute more to the score.
- **Use:** Evaluates how well a model ranks relevant items.
- **Scale:** 0 to 1 (higher = better).
## 5. **MAP (Mean Average Precision)**
- **Meaning:** Averages precision values across all users and all relevant items.
- **Use:** Measures overall ranking quality across a dataset.
- **Example:** Used in Zhao et al. 2018 to measure how accurately full slates (pages) were ranked.
## 6. **Hit Ratio@K (Hit Rate)**
- **Meaning:** Checks if at least one of the user’s relevant items appears in the top-K list.
- **Binary:** 1 if hit, 0 if miss — averaged over all users.
- **Use:** Simple success rate for top-K recommendation lists
## 7. **Intra-List Similarity (ILS)**
- **Meaning:** Measures _diversity_ of items in a slate.
- **Low ILS = more diverse slate.**
- **How:** Calculates similarity (e.g., by topic or genre) between items in the same list.
- **Use:** Encourages showing varied content rather than repetitive items.
## 8. **Prediction Accuracy / AUC**
- **Meaning:** Accuracy is the fraction of correctly predicted labels (e.g., satisfied vs. not satisfied).
- **AUC (Area Under ROC Curve):** Measures how well the model distinguishes between satisfied and unsatisfied users.
- **Use:** For satisfaction-prediction tasks (not ranking).
## 9. **Total Reward / Cumulative Engagement**
- **Meaning:** Used in reinforcement learning setups.
- **Reward:** Proxy for user engagement (clicks, watch-time, etc.) aggregated over interactions.
- **Use:** Evaluates long-term outcomes of slate policies rather than one-shot accuracy.
## 10. **Estimation Bias / MSE (Mean Squared Error of Reward Estimates)**
- **Meaning:** Measures how accurately an offline evaluation method predicts what would happen online.
- **Bias:** Difference between estimated and true reward.
- **MSE:** Average squared error across many predictions.
- **Use:** For validating _counterfactual evaluation_ techniques like RIPS (KDD 2020).
## 11. **Gini Index**
- **Meaning:** Measures _fairness_ or _exposure diversity_.
- Low Gini = more equal exposure across items or categories.
- **Formula:** Based on inequality in item exposure frequency.
- **Use:** Ensures that popular items don’t dominate recommendation slates.
## 12. **Average Precision**
- **Meaning:** Measures ranking performance by averaging precision values at each relevant position.
- **Use:** Common in retrieval and generation models (e.g., diffusion-based slate generation).
## 13. **BERTScore**
- **Meaning:** Semantic similarity score between generated content and reference content using BERT embeddings.
- **Use:** Checks whether generated slates (like playlists) match user-created ones in _meaning_, not just keywords.
## 14. **Diversity / Freshness Metrics**
- **Meaning:** Measures how novel or varied generated slates are across runs.
- **Freshness:** How often new or unseen items appear.    
- **Use:** Evaluates generative recommenders that produce multiple unique outputs.
