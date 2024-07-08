Logical plans of HeFQUIN are FedQPL expressions [1]. Hence, the logical operators that HeFQUIN uses are the FedQPL operators. The main interface for these operators is called [`LogicalOperator`](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/LogicalOperator.java). Their implementations can be found in the [se.liu.ida.hefquin.engine.queryplan.logical.impl](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl) package and include:

### [Nullary Operators](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/NullaryLogicalOp.java)
* [req](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpRequest.java)

### [Unary Operators](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/UnaryLogicalOp.java)
* [tpAdd](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpTPAdd.java)
* [tpOptAdd](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpTPOptAdd.java)
* [bgpAdd](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpBGPAdd.java)
* [bgpOptAdd](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpBGPOptAdd.java)
* [gpAdd](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpGPAdd.java)
* [gpOptAdd](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpGPOptAdd.java)
* [filter](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpFilter.java)
* [g2l](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpGlobalToLocal.java)
* [l2g](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpLocalToGlobal.java)

### [Binary Operators](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/BinaryLogicalOp.java)
* [join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpJoin.java)
* [rightjoin](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpRightJoin.java)
* [union](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpUnion.java)

### [N-ary Operators](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/NaryLogicalOp.java) 
* [mj](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpMultiwayJoin.java)
* [mlj](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpMultiwayLeftJoin.java)
* [mu](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/logical/impl/LogicalOpMultiwayUnion.java)

[1] Sijin Cheng and Olaf Hartig: [FedQPL: A Language for Logical Query Plans over Heterogeneous Federations of RDF Data Sources](http://olafhartig.de/files/ChengHartig_FedQPL_iiWAS2020_Extended.pdf). In Proceedings of the 22nd International Conference on Information Integration and Web-based Applications & Services (iiWAS), 2020.