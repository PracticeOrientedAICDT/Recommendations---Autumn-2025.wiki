### Defining the research question

On the 16th of October we defined our research question to be:

`What is the best slate making model for creating varied and relevant slates?`


Flow digram for the sub-questions and areas arising from this question:

```mermaid
flowchart LR
    id1(**What is the best slate making model for creating varied and relevant slates?**) --> Evaluation & id2(Building models)
    Evaluation --> id3(Can we measure variety?) & id4(Can we measure relevance to the user?) & id5(How do we work out which model is _best_?)
    id2(Building models) --> id6(Use IMDB Database) & id7(Potential models) & id8(Categories of slates)
    id7(Potential models) --> CLIP & BERT4Rec & id9(Matrix Factorisation)
    id8(Categories of slates) --> Similarity & Nearest-neighbour & Top-K
    Top-K --> PVR
```

### Building models

The models we will build will populate the following matrix

| Model / Category     | Similarity | Nearest-neighbour | Top-K |
| -------------------- | ------------------- | --- | --- |
| Matrix Factorisation | Y | N | N |
| BERT4Rec             | Y | N | N |
| CLIP                 | N | N | N |

### Dataset to use

Initial model development (16th Oct - present)
* [Movie lens latest dataset](https://grouplens.org/datasets/movielens/latest/)

Later development
* Collated LetterBox dataset (being built by Ed)