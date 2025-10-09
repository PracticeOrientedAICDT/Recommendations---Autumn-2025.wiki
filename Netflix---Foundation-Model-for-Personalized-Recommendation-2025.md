Some new approaches involve using transformers: 
* [2025 blog post](https://netflixtechblog.com/foundation-model-for-personalized-recommendation-1a0bd8e02d39)
* [2023 RecSys conference presentation](https://www.youtube.com/watch?v=i5yeODpCj7M)

Summary: 
Tokenisation:
* Tokenisation of user interactions - these are aggregated from various measures to contain useful information.
    * e.g: condense watch history to just contain titles watched, discount repetitions
* BUT very large datasets from user interactions, too big for context window:
    * Sparse-attention mechanisms - extends context windows, processes long histories, long-term preferences extracted
    * Sliding-window sampling - sample overlapping windows of sequence of history for different training epochs.

To predict next interaction:
* Combine request-time features (e.g. log-in time, device, location) with post-action features from the previous step (e.g. specific show watched, duration of interaction).

Must have a cold-start element - to predict for preferences new titles with no watch history
