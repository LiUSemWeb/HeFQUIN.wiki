The main Java interface for the physical operators of HeFQUIN is called [`PhysicalOperator`](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/PhysicalOperator.java), and the relevant classes that implement this interface can be found in the [se.liu.ida.hefquin.engine.queryplan.physical.impl](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/NullaryPhysicalOp.java) package. The physical operators that we currently have are the following (look at their Javadoc comments for a detailed description):
### **[nullary operators](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/NullaryPhysicalOp.java)**
* [request](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpRequest.java)

### **[unary operators](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/UnaryPhysicalOp.java)**
* [brTPF-based bind join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpBindJoin.java)
* [FILTER-based bind join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpBindJoinWithFILTER.java)
* [UNION-based bind join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpBindJoinWithUNION.java)
* [VALUES-based bind join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpBindJoinWithVALUES.java)
* [request-based nested loops join (rNLJ)](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpIndexNestedLoopsJoin.java)
* [parallel multi-left join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpParallelMultiLeftJoin.java)
* [filter](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpFilter.java)
* [g2l](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpGlobalToLocal.java)
* [l2g](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpLocalToGlobal.java)

### **[binary operators](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/BinaryPhysicalOp.java)**
* [naive (local) nested loops join (NLJ)](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpNaiveNestedLoopsJoin.java)
* [hash join for inner join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpHashJoin.java)
* [hash join for right-outer join](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpHashRJoin.java)
* [symmetric hash join (SHJ)](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpSymmetricHashJoin.java)
* [binary union](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpBinaryUnion.java)

### **[n-ary operators](https://github.com/LiUSemWeb/HeFQUIN/tree/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/NaryPhysicalOp.java)**
* [multi-way union](https://github.com/LiUSemWeb/HeFQUIN/blob/main/src/main/java/se/liu/ida/hefquin/engine/queryplan/physical/impl/PhysicalOpMultiwayUnion.java)