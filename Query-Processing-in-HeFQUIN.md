Queries to be processed by the HeFQUIN engine are SPARQL queries that are passed to the engine in the form of `SPARQLGraphPattern` objects. Given such a query, the query processor component of the engine (captured as a `QueryProcessor` object) first invokes the query planner (`QueryPlanner`) which consists of a source planner and a query optimizer. The purpose of the source planner (`SourcePlanner`) is to create a logical query plan that presents a source assignment for the given query, and the query optimizer (`QueryOptimizer`) selects a corresponding physical query plan for the logical one, with the aim to find a physical query plan based on which the query result can be produced _efficiently_. Once the query processor component has obtained the selected physical plan, it invokes the plan compiler (`QueryPlanCompiler`) which converts the physical plan into an executable plan that can then be passed to the query execution component. This component (`ExecutionEngine`) takes care of running the executable plan and having it write the query result to a given result sink from which the result can be consumed. The remainder of this page describes the steps of the whole process and the corresponding types of query plans in more detail, and it also includes pointers to the corresponding components in the source code of HeFQUIN.

# Input to the Process
TODO

# Logical Plans and Source Assignments

The purpose of the source planner would be to produce a logical query plan that presents a source assignment for the given query; however, the source planner is not actually implemented yet and, instead, we assume that the source assignment is already specified in the given queries by means of the SERVICE feature of SPARQL. Therefore, the only task of the source planner for the moment is to create a 

# Physical Plans and Query Optimization
TODO

# Executable Plans
TODO