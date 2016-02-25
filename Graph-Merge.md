Our provenance visualization tool also proposes a feature to merge two provenance graphs in order to generate a single unified provenance graph. The merge process combines the current displayed graph with another graph (chosen by the user) to generate a single unified graph for visualization. The merge process is composed of four steps: (1) vertex matching, which selects pairs of vertices from the graphs; (2) similarity verification between vertices, which receives two vertices from the first step and informs if they are similar. Vertices are considered similar if they belong to the same vertex type and have the same properties (or similar numeric values) within a configurable margin of error; (3) merge vertices that were considered similar in the previous step; and (4) creation of the unified graph for visualization, which only occurs after the matching process is over.

The figures below illustrate the graph merge of two distinct graphs from the same domain, generating the third graph. Red vertices represent vertices from the first graph, green vertices represent vertices from the second graph, and gray vertices represent vertices common to both graphs. 

![Graph 01](https://cloud.githubusercontent.com/assets/5375876/13334991/8fa3187c-dbed-11e5-8d0e-a4f571f20d14.png)

![Graph 02](https://cloud.githubusercontent.com/assets/5375876/13334992/8fbaeb82-dbed-11e5-9847-f62151a222ec.png)

![Merged Graph](https://cloud.githubusercontent.com/assets/5375876/13334993/8fbf3214-dbed-11e5-9568-844d4305305a.png)
 
Red vertices in the merged graph belong exclusively to the first graph (left), while grey vertices represent common vertices (i.e., merged vertices) from both graphs, and green vertices belong exclusively to the second graph. This graph merge feature is useful when analyzing multiple sessions or trials by detecting common sections. Merged vertices from this feature also provide similar summarized information using the five-number summary.
# Similarity

To be described in the future.

# 2	Matching Method

To be described in the future.

# 3	Merge Configuration

Not supported yet. Currently, Prov Viewer uses the default merge configuration, which matches vertices that has 95% of similarity.

A merge configuration file will be created in the future, allowing the user to define the threshold and/or error margin for each type of attribute and inform acceptable values when dealing with attributes that uses String instead of numbers.
