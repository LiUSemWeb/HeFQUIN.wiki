(TODO: extend the description on this page)

HeFQUIN uses a heuristics-based query optimizer for its logical plans. The relevant source code can be found in the [se.liu.ida.hefquin.engine.queryproc.impl.loptimizer](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/loptimizer) package and its sub-packages.

Heuristics that are currently implemented:
* [Union pull-up](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryproc/impl/loptimizer/heuristics/UnionPullUp.java)

Heuristics still to be implemented:
* [Filter push-down](https://github.com/LiUSemWeb/HeFQUIN/issues/241)