
![SCR-20231130-lzin](https://github.com/saik2121/Exploring-Weight-Distributions-and-Model-Fairness/assets/46294427/6d6de557-aa02-43af-84c0-93c6aa008696)

![SCR-20231130-lmln](https://github.com/saik2121/Exploring-Weight-Distributions-and-Model-Fairness/assets/46294427/b55765d3-169c-4b19-b323-43f419ae1241)

![SCR-20231130-lmsz](https://github.com/saik2121/Exploring-Weight-Distributions-and-Model-Fairness/assets/46294427/adccf826-f26b-4fcc-8dfc-f6ab2f052109)

# Insights

* We see that the weights at the tail end of the distribution are important for the accuracy of the minority class.
* When we us L1 pruning, as we increase the pruning percentages, we see that the tail end of the weights are pruned hence the drastic reduction in accuracy of the minority class.
* When we use the Custom Pruning Method, we see that at lower pruning percentages there is a drastic reduction in accuracy of the minority classes. This is due to the pruning of the tail end of the weights.
* At 30% pruning ratio we see that the accuracy of the minority class drops to zero.
