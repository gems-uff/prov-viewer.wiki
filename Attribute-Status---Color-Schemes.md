
The attribute status feature allows different graph visualizations to represent the data. This feature use color schemes to paint the graph's vertices with different colors based on attribute evaluation, allowing the user to easily identify situations where the desired attribute value fluctuates throughout the provenance data.

# Vertex Color

When selecting the desired attribute, all vertices with the specified status have their colors changed according to their respective values. Prov Viewer adopts the traffic light scale to paint vertices and currently there are two different traffic light schemes available: type 1 and type2.

## type1

The type1 traffic light scheme indicates the status of the variable using three base colors and their gradients: 

- **Red**: Normally represents low or bad values.

- **Yellow**: Normally represents intermediary values.

- **Green**: Normally represents high or good values.

- **Color Gradient**: Represents values that are between two of the three basic colors.

An example of a color scheme is shown below with values varying from 0 to 10 in an increasing order.

![type 1 traffic Light scheme](https://cloud.githubusercontent.com/assets/5375876/13366969/7ac989b0-dcbd-11e5-91dc-1d0bfa3e5612.png)

## type2

The type2 traffic light scheme indicates the status of the variable using two base colors and their gradients: 

- **White**: Represents the zero and all values near it will tend to white.

- **Green/Red**: Represents values that are far from the zero. Green is used for positive values and Red is used for negative values.

An example of this color scheme is shown below with values varying from 0 to 10 (green) in an increasing order and values from 0 to -10 (red).

![type 2 traffic light color scheme](https://cloud.githubusercontent.com/assets/5375876/15713481/fe2e4eb0-27ec-11e6-90c8-241ad0aa283c.png)

# Color Schemes Configuration
All color schemes evaluates a single attribute and uses the following parameters (unless specified otherwise):
- **attribute**: the name of the attribute to be analyzed in the vertices.

- **values**: this parameter is used by some of the _color schemes_. Please consult which property uses this optional parameter. This field may contain multiple values in the format of a single string, separating values by a blank space. Ex: _architect programmer manager_

- **goodvalue**: the value limiter to compose the colors (green). This field is optional and if not informed, the tool will use the maximum value for the attribute.

- **badvalue**: the value limiter to compose the colors (red). This field is optional and if not informed, the tool will use the minimum value for the attribute.

- **restrictedAttribute**: parameter used by the _Restricted_ property. Only evaluates **_attribute_** if the vertex also has **_restrictedAttribute_** with value being equal to **_restrictedValue_**.

- **restrictedValue**: parameter used by the _Restricted_ property.

- **trafficLightType**: defines the gradient type for the scheme. It can be either **type1 **or **type2**

- **isInverted**: invert the color scheme used in vertices. If TRUE, positive values will be red and negative will be green.

# Color Schemes Properties

The color schemes properties available in Prov Viewer are described below. A color schema can have more than one property. Please refer to the [Configuration](https://github.com/gems-uff/prov-viewer/wiki/Tool-Configuration#color-schemes) Section for the combinations available in Prov Viewer.

-  **Default Schema**: This schema is the default visualization schema and colors vertices using the _PROV_ property.  Furthermore, it consults with the optional [Activity Color configuration](https://github.com/gems-uff/prov-viewer/wiki/Tool-Configuration#activity-color) to color all activities with the enumerated labels to their respective colors. Please refer to the [Configuration](https://github.com/gems-uff/prov-viewer/wiki/Tool-Configuration) Section for more information.
-  **Default Vertex Schema**: This schema colors vertices from the **Activity** and **Entity** types. This schema is used by Prov Viewer during _automatic tool configuration_. It automatically detects the maximum and minimum values for the attribute.

-  **Activity**: This property will only evaluate vertices from the **Activity** type.

-  **Entity**: This property will only evaluate vertices from the **Entity** type.

-  **PROV**: This property will paint the graph with the standard PROV colors.

-  **Restricted**: Only colors vertices that respect the **_restrictedAttribute_** and **_restrictedValue_** parameters.

-  **Multi**: This property is similar to the [Activity Color configuration](https://github.com/gems-uff/prov-viewer/wiki/Tool-Configuration#activity-color). It generates a different color for each value in **_values_** and color each vertex that has the attribute **_attribute_** and any value in the  **_values_** field.

-  **Vector**: This property considers the attribute's value to be a vector in the format of _(x, y, z)_ and derives the RGB color based on the X, Y, and Z values.

-  **Graph**: This property is used for [graphs merged](https://github.com/gems-uff/prov-viewer/wiki/Graph-Merge) within the tool to color vertices according to their original graphs. Red vertices in the merged graph belong exclusively to the first graph, while grey vertices represent common vertices (i.e., merged vertices) from both graphs, and green vertices belong exclusively to the second graph.