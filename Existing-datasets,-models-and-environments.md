## Datasets
* MovieLens: https://grouplens.org/datasets/movielens/
    * Various sizes of ratings + users
* Kaggle Movies Dataset: 
    * https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset 
    * https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews/code
    * 26 million ratings from 270,000 users for 45,000 movies
* Flixster: 
    * Social network + ratings ? : https://service.tib.eu/ldmservice/dataset/flixster
    * Social network: https://networkrepository.com/soc-flixster.php 
    * Social network: https://datasets.syr.edu/datasets/Flixster.html 
    * Ratings: https://figshare.com/articles/dataset/Flixster-dataset_zip/5677741?file=9928717 
* IMDB database:
    * https://www.kaggle.com/datasets/krishnanshverma/imdb-movies-dataset 
* IMDB User Ratings:
    * https://ieee-dataport.org/open-access/imdb-users-ratings-dataset

## Environments (for RL)
* RecSim: https://arxiv.org/abs/1909.04847 https://github.com/google-research/recsim 

## Models/Methods
* https://github.com/NVIDIA-Merlin/Transformers4Rec
* https://github.com/lyst/lightfm
* https://github.com/recommenders-team/recommenders
    * Includes: LightFM, SASRec (transformer), etc
* LensKit https://lenskit.org/ 
* SlateQ (RL) [paper](https://www.cs.toronto.edu/~cebly/Papers/SlateQ_IJCAI_2019.pdf) – 
    * article describing implementing SlateQ in RecSim: https://medium.com/analytics-vidhya/slateq-a-scalable-algorithm-for-slate-recommendation-problems-735a1c24458c 
     * GitHub associated: https://github.com/ShishirKumar93/SlateQ 
* SlateWolpertinger (RL): [paper 1](https://dl.acm.org/doi/10.1145/3733241), [paper 2](https://dl.acm.org/doi/abs/10.1145/3604915.3608843)
    * GitHub: https://github.com/Asr419/rl_wolpertinger 
* BERT4Rec – Sequential – Predict next item in same category?
* CLIP – multimodal (image-text)
* SASRec (Self-Attentive Sequential Recommendation) - see [paper](https://arxiv.org/pdf/1808.09781)
    * Sequential recommendation: predict next user action, using previous actions
    * Model has transformer architecture: embedding layer, self-attention blocks, residual connections, dropout (randomly turn off neurons, helps with overfitting) etc
* Collaborative Filtering – see [here](https://towardsdatascience.com/recommender-systems-a-complete-guide-to-machine-learning-models-96d3f94ea748/) for explanation
* Matrix Factorisation