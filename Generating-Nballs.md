## Generating Nballs

During this step, balls in high dimensions will be generated. 

### Input:
The input of this step is the following:
* **Set of words:**  You can either choose one of the predefined samples or just enter your words in English only.
* **Word embeddings:** You have to give a path to file which contains the word embedding. In case you don't have this file you can downlod from [here](https://drive.google.com/open?id=1Liu7AynOXXv7gWXVs4npuKAZeSygbGWQ). The file provided in the previous link taken from [GloVe](https://nlp.stanford.edu/projects/glove/) (6B tokens, 400K vocab, uncased, 50d).

### Output:
* **Nballs:** A file contains the balls in high dimensions with the tree structure perfectly encoded. The file can be found in the data folder inside the project.