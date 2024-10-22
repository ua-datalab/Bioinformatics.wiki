# Applications of AI/ML in Bioinformatics

<br>
<br>
<p align="center">
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/31/Architectural_details_of_AlphaFold_2.png/1920px-Architectural_details_of_AlphaFold_2.png" width="700">
</p>
<br>

---
>[!important]
> :clock1: **Schedule**
> - 3:00pm-3:10pm: Welcome and introduction to the topic 
> - 3:10pm-3:40pm: What is Machine Learning (and how can we apply it in biology/bioinformatics?)
> - 3:40pm-4:00pm: Real world applications of AI/ML in Bioinformatics (tools and applications)

>[!important]
> :white_check_mark: **Expected Outcomes**
> - Understanding what Machine Learning is
> - Exposure to topics of interest

<br>


***

## Deep Learning in Bioinformatics

Modern biology heavily relies on data from advanced techniques. For precision medicine to be effective, we need to properly analyze this data. [Tools from bioinformatics and artificial intelligence](https://en.wikipedia.org/wiki/Machine_learning_in_bioinformatics) are essential in transforming big data into actionable information.

* [Information science](https://en.wikipedia.org/wiki/Information_science) focuses on how to collect, organize, and share information, covering areas like [library science](https://en.wikipedia.org/wiki/Library_and_information_science) and [data management](https://en.wikipedia.org/wiki/Data_management), with uses in education and business.
* [Artificial intelligence (AI)](https://en.wikipedia.org/wiki/Artificial_intelligence) mimics human thinking in machines, performing tasks like [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition) and [decision-making](https://en.wikipedia.org/wiki/Decision-making), and is widely used in healthcare and self-driving cars.
* [Machine learning (ML)](https://en.wikipedia.org/wiki/Machine_learning), a part of AI, helps computers learn from data to make predictions without direct programming, applied in areas like [protein structure](https://en.wikipedia.org/wiki/Protein_structure) and [disease diagnosis](https://en.wikipedia.org/wiki/Medical_diagnosis).
* [Deep learning (DL)](https://en.wikipedia.org/wiki/Deep_learning), a type of ML, uses [neural networks](https://en.wikipedia.org/wiki/Neural_network) to process data in layers, greatly improving AI's ability to perform tasks like [image](https://en.wikipedia.org/wiki/Computer_vision) and [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition) with high accuracy.

<img src="https://github.com/ua-datalab/Bioinformatics/blob/main/images/Relationship_bioinformatics.png?raw=true" width=640>

Deep learning algorithms excel at tasks such as image and speech recognition, text generation, and robotic control. By learning complex patterns from raw data, these algorithms have significantly advanced artificial intelligence capabilities.


<details>

<summary>Click to Expand: What is Machine Learning?</summary>

<p align="center">
    <img src="https://camo.githubusercontent.com/137bcde24fca6e67d77324537f4ba9c568e4433ecd0226cf9013ac8126b193a8/68747470733a2f2f692e766173336b2e626c6f672f3777312e6a7067" width="600">
</p>

[Machine learning](https://en.wikipedia.org/wiki/Machine_learning), a branch of artificial intelligence, develops algorithms that learn from data to make predictions or decisions. It's widely applied in fields like image recognition, natural language processing, autonomous vehicles, and medical diagnosis ([Acosta et al., 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b2-tjb-47-06-366)).

Machine learning algorithms require numeric data, typically represented as matrices of samples and features. When data isn't numeric, feature engineering transforms it into usable numeric features ([Roe et al., 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b74-tjb-47-06-366)).

High-quality, accurate, and representative data is crucial for machine learning algorithms to learn correct patterns and make accurate predictions ([Habehh and Gohel, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b36-tjb-47-06-366)). Expert-crafted features, designed by domain specialists, can enhance algorithm performance, especially with limited training data ([Lin et al., 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b57-tjb-47-06-366)).

Common machine learning algorithms include ([Hastie et al., 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b37-tjb-47-06-366); [Jovel and Greiner, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b42-tjb-47-06-366)):

- [Linear regression](https://en.wikipedia.org/wiki/Linear_regression): Finds best-fit lines for variable relationships
- [Logistic regression](https://en.wikipedia.org/wiki/Logistic_regression): Predicts event probabilities
- [Decision trees](https://en.wikipedia.org/wiki/Decision_tree_learning): Uses binary decisions for predictions
- [Random forest](https://en.wikipedia.org/wiki/Random_forest): Combines multiple decision trees
- [Support vector machines](https://en.wikipedia.org/wiki/Support_vector_machine): Finds optimal separating hyperplanes
- [Neural networks](https://en.wikipedia.org/wiki/Neural_network_(machine_learning)): Uses interconnected nodes to learn complex patterns

In summary, machine learning is a versatile tool requiring numeric, high-quality data and sometimes expert-crafted features. Various algorithms are available to address different problems.

([**Overview of Machine Learning**](https://github.com/clizarraga-UAD7/Workshops/wiki/An-Overview-of-Machine-Learning-Algorithms)).

</details>

<details>

<summary>Click to Expand: What is Deep Learning?</summary>

<img src="https://github.com/ua-datalab/Bioinformatics/blob/main/images/NeuralNetwork.png" width=640>

Neural networks, introduced decades ago, have evolved from simple structures to deep neural networks with multiple layers. Modern deep learning models typically consist of input, hidden, and output layers, leveraging increased computational power to handle more complex architectures.

The input layer receives raw data or features, with each node representing a data point. Hidden layers transform this data into abstract representations, with multiple layers defining the "depth" of the network. The output layer produces the final prediction based on the processed information.

Deep learning models are trained by adjusting connection weights to minimize errors, often using large labeled datasets and optimization techniques like backpropagation and gradient descent. Model architecture is typically chosen empirically for each specific task.

Unlike traditional machine learning, deep learning automatically detects higher-level features. This can lead to reduced explainability, which is particularly important in fields like healthcare where understanding decision-making processes is crucial ([Sarker, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b78-tjb-47-06-366); [the Precise4Q consortium et al., 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC11045206/#b90-tjb-47-06-366)).

([**Overview of Deep Learning Algorithms**](https://github.com/clizarraga-UAD7/Workshops/wiki/Overview-of-Deep-Learning-Algorithms)).

</details>


<img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/JPM_MLAI.png" width=840>

**Differences between machine learning using traditional algorithms and machine learning using deep neural networks.**

  | **ML** | **DL**
-- | -- | --
[Algorithms](https://en.wikipedia.org/wiki/Algorithm) | Many different ([SVM](https://en.wikipedia.org/wiki/Support_vector_machine), [Decision Trees](https://en.wikipedia.org/wiki/Decision_tree_learning), [kNN](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm), ...) | Defined by architecture ([RNN](https://en.wikipedia.org/wiki/Recurrent_neural_network), [GAN](https://en.wikipedia.org/wiki/Generative_adversarial_network), [LSTM](https://en.wikipedia.org/wiki/Long_short-term_memory), ...)
Data size | Can work well with smaller inputs | Requires large amount of data
Performance | Typically extremely fast | Computational complexity depends on the architecture
Features | Hand-crafted | Can be learned
Preprocessing | Significant effort | Can be trained on raw data
[Fine tuning](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning)) | Setting the algorithm parameters | Can be performed automatically during training
Complexity | Typical simple mathematical models | Depends on the architecture (highly flexible)
Transparency | Typically transparent | Hard to transparently show decision making
[Explainability](https://en.wikipedia.org/wiki/Explainable_artificial_intelligence) | Typically explainable | Hard to show the reasoning process



***

---
---

## Real World Applications

<p align="center">
    <img src="https://besjournals.onlinelibrary.wiley.com/cms/asset/8d221383-9cc3-4f63-a6c9-0a760e368e11/mee313329-fig-0003-m.jpg" width="600">
</p>

### [Machine learning algorithms to infer trait-matching and predict species interactions in ecological networks](https://paperswithcode.com/paper/machine-learning-algorithms-to-infer-trait)

---

### [RNA-seq assistant: machine learning based methods to identify more transcriptional regulated genes](https://link.springer.com/article/10.1186/s12864-018-4932-2)

---

### [Large-scale machine learning-based phenotyping significantly improves genomic discovery for optic nerve head morphology](https://paperswithcode.com/paper/large-scale-machine-learning-based)

---

### [AlphaFold](https://golgi.sandbox.google.com/about)

<p align="center">
    <img src="https://github.com/google-deepmind/alphafold/blob/main/imgs/casp14_predictions.gif?raw=true" width="400">
</p>

---

### [deepvariant](https://github.com/google/deepvariant)

---
---
