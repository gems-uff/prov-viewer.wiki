Prov Viewer provides a vertex collapse feature to aid in the analysis of the graph, allowing a manual collapse of selected vertices in order to compact the graph size by grouping the selected vertices together in a single summarized vertex. Another usage of the collapse feature is to group activities related to the same agent, allowing the user to see all the influences and changes that the agent did throughout his tasks. 

The summarize vertex has its size and shape based on the original vertices. If all the vertices belong to the same type, then the summarized vertex will use the same shape. However, if there is an _agent vertex_ in the collapsed group, then the summarized vertex shape will be of an _agent vertex_. Otherwise (if there are _activities_ and _entities vertices_) the shape will be of an _activity vertex_. The size of the collapsed vertex is related to the number of vertices that composes the summarized vertex. The more vertices in the collapse group, the bigger the resulting summarized vertex will be.

# Vertex Summarization
The summarized information is displayed as follow: For String values, it shows all different values separated by a comma (e.g., String_Value1, String_Value2, String_Value3). For attributes with numeric values in a collapse group composed of two vertices, Prov Viewer shows the average value for that attribute followed by the minimum and maximum values. Otherwise (collapse group containing more than two vertices), it displays the average value followed by the five-number summary (minimum value, 1st quartile, median, 3rd quartile, maximum value). The summarization information also includes the types of vertices and their respective numbers that composes the summarized vertex. The figures below illustrate the tooltip for a single vertex, for two vertices, and for more than two vertices:


![Vertex Tooltip](https://cloud.githubusercontent.com/assets/5375876/13535651/1c850278-e21a-11e5-87a4-a9842f2703f7.png) 

![Duo Collapse Tooltip](https://cloud.githubusercontent.com/assets/5375876/13535644/1c580e76-e21a-11e5-9a2e-e76f319a20a8.png)
 
![Multiple Collapse Tooltip](https://cloud.githubusercontent.com/assets/5375876/13535648/1c7ba322-e21a-11e5-88eb-2940dbfbdef5.png)
 

# Edge Summarization
Similar edges (i.e., same type) that have the same target and type are also grouped together when collapsing vertices. The collapsed edge’s information (i.e., color, thickness, and value) is computed by summing or averaging the values of the participating edges, depending on their type. For example, Prov Viewer can use the sum function for edges representing expenses and the average function for edges representing percentage. However, the user needs to parameterize each edge. Otherwise, Prov Viewer will always use the default sum function.  The figure below shows an example of collapsing edges that occurred when collapsing two different groups of vertices. Note that the colors for each edge changed after the collapse due to the new maximum value (from the sum of the collapsed edges).

![Edge Summarization](https://cloud.githubusercontent.com/assets/5375876/13535646/1c713be4-e21a-11e5-8a72-bb5fc4bcec54.png)
 
# Manual Collapse

The following subsection describes how to use the collapse and filters features.

## Collapse Agent

Collapsing all the agent's activities into a single vertex:

1. Selected the desired **Agent vertex**

2. Press the **CollapseAgent** button in the interface

The figure below illustrates an example of this type of collapse. Notice that all _activities_ related to the _agent_ was merged with the _agent vertex_. The _agent vertex_ size changed after the collapse. The size is related to the number of vertices that compose the summarized vertex.

![Collapsed Agent](https://cloud.githubusercontent.com/assets/5375876/13535645/1c58c802-e21a-11e5-9bd5-f253a49aa32e.png)

 
## Collapse
Do the following steps in order to use the manual collapse function:

1. Set the **Mouse Mode** to _Picking_

2. Select the desired vertices by dragging the mouse to select a group of vertices or adding one by one by holding the _SHIFT_ key from the keyboard

3. Press the **Collapse** button in the interface

4. (Optional) In order to undo a collapse, select the desired collapsed vertex and press the **Expand** button in the interface

# Temporal Filter
Prov Viewer also offers another simple vertex filter based on temporal information. The user defines the desired temporal range (e.g., start time and end time) for visualization and it hides all vertices that are outside the selected range. The figure below shows an example of the temporal filter, hiding vertices from the original graph (left) with time (which can be seen by the rows) greater than four and lesser than two.


![Temporal Filter Example](https://cloud.githubusercontent.com/assets/5375876/13535652/1c8bfa88-e21a-11e5-8162-17ba1b124a57.png) 


The following steps are required to use the temporal filter:

1. Activate the **Temporal Filter** button in the interface

2. Set the lower limiter in the corresponding text box

3. Set the upper limiter in the corresponding text box

 
![Temporal Filter Interface](https://cloud.githubusercontent.com/assets/5375876/13535653/1c8c4326-e21a-11e5-87a3-b2fe7b1c6a9d.png)

# Automatic Inference
Prov Viewer offers an automatic collapse feature to highlight the relevant information in the provenance graph by summarizing the tracked data. This automatic collapse groups sequential information that has similar values or represents the same state, allowing the user to quickly identify relevant information or state transitions. However, this collapse currently uses only one vertex attribute (the same attribute used in the displayed color scheme) to define similarity.

The collapse process compares each vertex with its neighbor to omit similar states. If the vertices’ values are similar for the specific attribute being analyzed, then they can be collapsed into a single vertex. Vertices are considered similar if they are neighbors and their values for the specified attribute are within one standard deviation difference. Since the goal is to combine all similar states, it is necessary to go beyond the vertex direct neighbor. If any of the vertices in the collapse group have an edge to a vertex outside of the collapse group and that vertex has a similar attribute value to those in the group, then it is added to the collapse group. Thus, the collapse group will keep growing until a significant change of state is detected. The figures below illustrate an example of our similarity collapse for the gathered provenance data from a racing car doing multiple laps in a racing-track. Note that the collapse preserves the notion of different laps (differently from the merge feature) and that the collapsed vertices (with varying sizes according to the number of collapsed vertices) have similar speeds. This allows the analyst to detect behavior patterns and locations where the driver had more difficulties.

Original Graph:

![Original Graph](https://cloud.githubusercontent.com/assets/5375876/13535647/1c7257fe-e21a-11e5-8935-26841ad37aa7.png)
 
Collapsed Graph:
 
![Similarity Graph](https://cloud.githubusercontent.com/assets/5375876/13535649/1c801f38-e21a-11e5-89b4-7740129c6064.png)

## Using the automatic collapse
It is necessary to follow the steps below in order to use the similarity collapse offered by Prov Viewer:

1. **Generate Facts**: Click the _Generate Facts_ button in the interface. This step will generate the facts base in prolog based in the current displayed graph.

2. **Initialize Prolog**: Click the _Initialize Prolog_ button in the interface. This step will load the generated fact base from step 1 and Prov Viewer's rule base.

3. **Set the desired attribute**: Select the desired attribute to be evaluated by changing the _Attribute Status_ to the corresponding attribute. The _Attribute Status_ defines the attribute to be used in the similarity collapse.

4. **Set the edge type**: Write the name of the type of edge to be used for the collapse. Only one type is allowed. This field is case sensitive.

5. **Similarity Collapse**: Click the _Similarity Collapse_ button to make the collapse.

 
![Similarity Collapse Interface](https://cloud.githubusercontent.com/assets/5375876/13535650/1c81cd2e-e21a-11e5-85c0-637c3a57e90e.png)