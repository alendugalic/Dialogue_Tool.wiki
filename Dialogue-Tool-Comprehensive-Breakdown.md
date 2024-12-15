1. Node Script
Purpose: The Node script defines the behavior and properties of individual nodes in the graph. It represents a single unit that contains information about the node's name, its position, and its connections to other nodes via edges. It stores data regarding how nodes are structured, initialized, and serialized for persistence.

Linked To:

Graph System: This script is crucial in creating and managing the graph structure, where each node acts as an element.

Edge Management: It is directly linked to the script responsible for creating connections between nodes (edges), which are typically defined in the graph system. The Node script needs to interact with these edges to define connections between nodes.

Where to Modify:
Node Creation: Changes to the node’s properties such as name, position, or how nodes interact with each other should be handled here.

Serialization: This script handles how nodes are saved or loaded from storage, so adjustments related to node serialization (e.g., how nodes are saved in a file) need to be made here.

Display: Any modifications to how nodes are visually displayed (e.g., size, color) or initialized in the user interface should be added or modified in this script.

Functionality:
Storing Node Data: Each node contains a name, position, and reference to connected nodes. These elements form the core data for building a graph.

Interactivity with Edges: The Node script ensures that each node knows what other nodes it's connected to. These connections are stored as edges.

Error Handling: In the context of multiple nodes with the same name, the script sets error styles and handles the count of repeated node names.

2. Group Script

Purpose: The Group script manages the collection of nodes grouped together in the graph. It defines properties like the group’s title and the nodes assigned to each group. It also handles the creation, removal, and renaming of groups.

Linked To:

Node Management: Each group is tied to one or more nodes. Modifications to node groupings or the addition/removal of nodes from groups are directly handled by this script.

Graph System: Like nodes, groups are part of the graph system. Changes to how groups interact with the graph, including adding/removing nodes, should be adjusted here.

Error Handling: The Group script interacts with error handling for repeated group names (similar to nodes) and displays them accordingly.

Where to Modify:

Group Creation: Any changes related to how groups are created or how new nodes are assigned to groups should be made here.

Group Removal and Renaming: This script is responsible for handling the removal or renaming of groups. If there are changes to how groups are handled or serialized, they should be adjusted here.

Styling and Error Handling: Modify how groups are visually represented, including error states (e.g., duplicated group titles).

Functionality:

Grouping Nodes: This script allows the grouping of nodes based on shared properties. Nodes can be added or removed from groups, and their connection to the group is reflected in the graph structure.

Group Title Changes: When a group is renamed, the title is sanitized (removes whitespace and special characters) to ensure consistent naming conventions.
Error Handling for Groups: When multiple groups share the same name, the system tracks the number of repeated names and visually highlights them.

3. Edge Script
Purpose: The Edge script manages the connections between nodes. It represents the links that connect nodes in the graph and defines how these links are created, modified, or removed.

Linked To:

Node Script: Each edge connects two nodes. This script references nodes via their input and output properties. Changes in how edges interact with nodes should be managed here.

Graph System: Edges are part of the graph system, and any changes related to how edges are handled in the overall graph (e.g., creation, deletion) should be made here.

Choice Data: The Edge script interacts with choice data (e.g., DSChoiceSaveData) to assign specific IDs and maintain links between nodes and their connections.

Where to Modify:

Edge Creation and Removal: Any changes related to how edges are created or removed, especially when new nodes are added or deleted, should be implemented here.
Choice Data Handling: If you need to adjust how choices are stored or how data flows between edges and nodes (e.g., in dialogue systems), the edge script is where changes should occur.

Functionality:

Edge Connections: The Edge script defines the connectivity between nodes. Each edge links an input node (source) and an output node (destination), forming the connections in the graph.

Choice Data Assignment: When a new edge is created, the script assigns or updates the NodeID in the DSChoiceSaveData, ensuring that choices made in dialogue flow correctly.

Edge Removal: If an edge is removed, the script clears the associated NodeID in the choice data, ensuring that the flow between nodes is not broken.

4. GraphView Script
Purpose: The GraphView script manages the overall view and interaction with the graph, such as handling changes in the graph layout, adding or removing nodes, or updating connections (edges) dynamically.

Linked To:

Node and Edge Scripts: The GraphView script interacts with both Node and Edge scripts to manage how elements are displayed and modified within the graph structure.

Group Management: It’s responsible for grouping nodes and handling any changes related to node organization in the graph.

UI Interaction: The GraphView script also handles UI elements like right-click menus for adding nodes or editing elements.

Where to Modify:
Graph Layout and Interaction: If changes are needed in how nodes are visually arranged or how users interact with the graph (e.g., right-click actions, node selection), they should be handled here.

Edge and Group Updates: Modifications to how edges and groups behave when nodes are added, removed, or renamed should be managed in this script.

Functionality:

Dynamic Updates: This script updates the graph dynamically based on user input or changes in the graph structure (e.g., adding/removing nodes or edges).

Node Group Management: It handles the visual grouping of nodes and updates the graph when a node is grouped or ungrouped.

Context Menu Actions: The GraphView script includes logic for displaying context menus, allowing users to add nodes or interact with the graph via right-click actions.

5. GraphSystem Script
Purpose: The GraphSystem script manages the overall graph, including initializing nodes, handling node connections (edges), grouping nodes, and storing graph data for later use. It acts as the backbone for the graph, where nodes, groups, and edges are created and maintained.

Linked To:

Node, Edge, and Group Scripts: The GraphSystem script interacts with all the individual node, edge, and group scripts to manage the graph’s structure.

Serialization: Handles saving and loading the graph data, maintaining the structure across different sessions.

GraphView: Works alongside the GraphView script to update the graph’s visual representation when nodes or edges are added, removed, or modified.

Where to Modify:

Graph Structure Changes: Any changes to how nodes and edges are instantiated, stored, or serialized should be handled here.

Saving/Loading Data: If you need to adjust how the graph's data is saved or loaded (for example, modifying the file format or adding additional fields), make those changes here.

Graph Initialization: Any changes to the default graph structure, such as how many nodes are initially present or the properties of newly created nodes and edges, should be made in this script.

Functionality:

Graph Construction: This script handles the creation of new nodes, edges, and groups. It initializes the graph, adding nodes based on user input or data from a saved file.

Serialization and Persistence: It ensures the graph is saved and loaded correctly, storing the entire graph structure in a serialized format (e.g., JSON or XML).

Graph Updates: The GraphSystem script listens for changes in the graph (e.g., node or edge additions, deletions) and ensures that the graph's structure is updated in real-time.

6. ChoiceData Script

Purpose: The ChoiceData script is used to store the choice options available between nodes in a graph, such as decision points in a dialogue system. It manages how choices are represented, what data is passed between connected nodes, and how choices are displayed in the UI.

Linked To:

Node and Edge Scripts: This script is closely linked to both nodes and edges, as it dictates the flow of the graph based on user choices between connected nodes.

Graph System: The graph system uses the ChoiceData script to create and store decision points, ensuring each edge between nodes can represent a valid choice.

Where to Modify:
Choice Representation: Modifications to how choices are stored, represented, or updated between nodes should be handled here.
UI Updates: If changes are needed in the UI to represent different choices (e.g., changing how options are displayed to the user), this script should be updated.

Choice Data Serialization: This script is responsible for serializing choice data, so if you need to modify how choices are saved or loaded, you should do so here.

Functionality:

Storing Choice Data: This script maintains data about each choice, including the choice’s label, which node it leads to, and any relevant metadata.

UI Interaction: It facilitates the display of choice options to the user by passing data to the UI layer, which then displays it for interaction.

Edge Linking: It establishes the connection between nodes based on user choices, ensuring that each decision point properly transitions between nodes.

7. UIHandler Script

Purpose: The UIHandler script manages the user interface elements, especially those related to the graph visualization and interaction. It is responsible for updating the UI when changes occur in the graph, including the display of nodes, edges, and groups.

Linked To:

GraphSystem and GraphView: The UIHandler script interacts with these scripts to update the graph’s visual representation when changes occur.

ChoiceData: The UIHandler also facilitates the display of choice options, as it needs to update the UI with choices from the ChoiceData script.

Where to Modify:

UI Layout and Visuals: Changes to how the graph and its elements (nodes, edges, and groups) are displayed in the UI should be made here.

Node/Edge Representation: If the visual appearance of nodes or edges (e.g., size, color, labels) needs to change, modify the UIHandler script accordingly.

Choice Option Display: If modifications are needed for how choices are presented to the user (e.g., layout, font, interaction style), the UIHandler script should be updated.

Functionality:
Displaying Graph Data: It pulls data from the GraphSystem, Node, and Edge scripts and updates the user interface accordingly, ensuring that the graph structure is visually represented.

Updating UI Elements: As changes occur in the graph (e.g., new nodes, edges, or groups), this script dynamically updates the UI to reflect those changes.

Choice UI Updates: It manages the presentation of choice data, ensuring that when a user is presented with decision points, the choices are displayed correctly.

8. SerializationManager Script
Purpose: The SerializationManager script is responsible for serializing and deserializing the entire graph system, saving it to files and loading it when needed. It ensures that the graph data persists across sessions and can be loaded back in its exact state.

Linked To:

GraphSystem: The SerializationManager directly interacts with the GraphSystem script to save and load graph data.

Node, Edge, and Group Scripts: This script ensures that all the elements within the graph (nodes, edges, and groups) are properly serialized into a format that can be saved to disk.

Where to Modify:

Serialization Format: If you need to change how the data is saved (e.g., using a different file format like XML, JSON, or binary), make modifications here.

Saving/Loading Logic: If changes are required in how the graph data is loaded or saved (e.g., custom error handling or new fields), those changes should be done in this script.

Functionality:
Saving Graph Data: The script converts the entire graph structure (nodes, edges, groups) into a serialized format and saves it to a file or database.

Loading Graph Data: When the graph is loaded, this script deserializes the data and rebuilds the graph from the saved state.

Error Handling During Serialization: The script also manages errors related to data integrity during the save/load process, ensuring that the graph remains intact across sessions.


9. NodeEditor Script
Purpose: The NodeEditor script allows for interactive editing of the graph in a visual editor. This includes creating new nodes, editing existing nodes, and removing nodes, all through the editor interface.

Linked To:

GraphSystem and GraphView: The NodeEditor script works closely with these two scripts to provide a seamless user experience for modifying the graph.

UIHandler: As the editor makes changes to the graph, the UIHandler is responsible for reflecting those changes visually in the UI.

Where to Modify:

Node Editing: Any changes related to how nodes are created, deleted, or modified in the editor should be handled here.

User Interaction: If you need to modify how users interact with the editor (e.g., drag-and-drop functionality or right-click options), this should be done in the NodeEditor script.

Functionality:

Editing Nodes: The NodeEditor allows users to interactively add, edit, and delete nodes in the graph.

Drag and Drop: It may also support dragging nodes to new locations, facilitating the visual organization of the graph.

Right-Click Context Menus: It includes logic for managing context menus (e.g., right-click to delete or rename nodes).

10. ErrorManager Script

Purpose: The ErrorManager script tracks and displays errors that occur during graph creation or manipulation. It is responsible for detecting issues such as duplicate node names, invalid connections, and missing data, and for providing feedback to the user.

Linked To:

Node, Edge, and Group Scripts: The ErrorManager interacts with these scripts to identify errors in the structure and interconnections of the graph.

UIHandler: It works with the UIHandler to display error messages to the user in the interface.

Where to Modify:

Error Detection: If new error types or validation rules need to be introduced (e.g., invalid data inputs or conflicting node connections), this should be modified in the ErrorManager.

Error Display: Changes to how errors are presented to the user in the UI, such as using different colors, styles, or pop-ups, should be made here.

Functionality:

Tracking Errors: The script monitors the graph as it is being edited and flags any errors that arise, such as invalid edges or duplicate nodes.

Displaying Errors: It then communicates these errors to the UIHandler, which displays them to the user in a meaningful way.

Fixing Errors: The script may also offer suggestions for fixing errors or guide the user through resolving issues.


