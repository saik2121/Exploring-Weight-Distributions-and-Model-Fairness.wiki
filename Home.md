# Problem Statement
Revisiting the problem statement:
Pruning a neural network is a popular method to compress the size of the network while maintaining the accuracy. While pruning achieves outstanding results on balanced datasets, it has been shown that pruning has a disparate effect on minority classes in imbalanced datasets. The accuracy of the minority class (measured by virtue of its size), drops drastically after pruning whereas the accuracy of the majority class increases. Our investigation involves analysis of the weights which contribute to such a drastic reduction in accuracy and also explore the reasons for it.

# Introduction
* Previous studies have explored the relationship between the gradient norms, Hessians of the class group and the reduction in accuracy of the minority class [1].
* We explore the more rudimentary relationship between the weights of the Deep Neural Network and the reduction in accuracy of the minority class.
* More specifically, we study which weights contribute to the accuracy of the minority class, how the removal of those weights affect the accuracy.
* Further, we demonstrate through experiments the relationship between these weights and the structural elements of a Deep Neural Network (i.e. CNN filters and the Fully Connected Layers)

# Contributions
* We show that weights with certain magnitude have major impact on the minority class. 
* A custom Pruning Method that increases the accuracy of the majority class and decreases the accuracy of the Minority Class
* A handbook to prune Bespoke Deep Neural Networks, to mitigate the effects of pruning on minority class. 
* Demonstrate that pruning on FC Layers impacts the minority class less severely than pruning the CNN Layers.









