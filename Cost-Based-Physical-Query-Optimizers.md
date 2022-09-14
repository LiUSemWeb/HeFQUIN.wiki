(TODO: extend the description of this page; e.g., describe the cost model and what "join optimizer" means in particular) 

HeFQUIN comes with several cost-based query optimizer for its physical plans. The relevant source code can be found in the [se.liu.ida.hefquin.engine.queryproc.impl.poptimizer](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/poptimizer) package and its sub-packages.

Specifically, we currently have the following physical optimizers:

* [Greedy join optimizer](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/poptimizer/simple/GreedyJoinPlanOptimizerImpl.java)
* [Dynamic programming-based join optimizer](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/poptimizer/simple/DPBasedJoinPlanOptimizer.java)
* [Simulated annealing-based join optimizer](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/poptimizer/randomized/SimulatedAnnealing.java)
* [Randomized iterative improvement-based join optimizer](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/poptimizer/randomized/IterativeImprovementBasedQueryOptimizer.java)
* [Two-phase join optimizer that combines iterative improvement and simulated annealing](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/poptimizer/randomized/TwoPhaseQueryOptimizer.java)
