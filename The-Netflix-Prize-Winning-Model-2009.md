## Dataset and problem
The dataset consisted of 5-star ratings on 17770 movies and 480189 anonymous users, the total number of ratings is 100480507. This dataset was split into a training and qualifying set, with the qualifying set further subdivided into a test and quiz set. The goal of the contest was to predict the qualifying set (size: 2817131 samples) and achieve a RMSE score of at least 0.8563 on the quiz subset, to improve on Netflix's existing model "Cinematch" by 10% [[1](https://www.asc.ohio-state.edu/statistics/dmsl/GrandPrize2009_BPC_BigChaos.pdf)][[2](https://web.archive.org/web/20090924184639/http://www.netflixprize.com/community/viewtopic.php?id=1537)].

## Prize History:
* 2007 Progress Prize - BellKor [[3](https://pzs.dstu.dp.ua/DataMining/recom/bibl/ProgressPrize2007_KorBell.pdf)]
* 2008 Progress Prize - BellKor in BigChaos [[4](https://web.archive.org/web/20120216094744/http://www.netflixprize.com/assets/ProgressPrize2008_BellKor.pdf)][[5](https://web.archive.org/web/20120216094722/http://www.netflixprize.com/assets/ProgressPrize2008_BigChaos.pdf)]
* 2009 Grand Prize - BellKor's Pragmatic Chaos[[2](https://www.asc.ohio-state.edu/statistics/dmsl/GrandPrize2009_BPC_BigChaos.pdf)]

## BellKor's Pragmatic Chaos
The final model was a blended ensemble of over 100 predictive models, mainly based on:
* Matrix Factorization (SVD, SVD++)
* Restricted Boltzmann Machines (RBMs)
* Neighborhood Models (KNN)
* Ensemble Learning / Blending