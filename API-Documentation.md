# Data Sources
//TODO
* hwloc
* caps-numa-benchmark

# Data Parsers
## hwloc
    int parseHwlocOutput(Node* n, std::string topoPath);
Uploads an existing output (XML output of hwloc) to the topology. The output can be generated either via the CLI (`lstopo --of XML`) or the hwloc API (as shown in examples/matmul.cpp, line 175).

'n' is the pointer to the Node to which the topology information should be uploaded.

'benchmarkPath' is the path (including filename) to the benchmark output.

returns 0 upon success, >0 on error (a message is printed to cerr).

The parser does parses only subset of the information to build the topology (will be extended in the future as needed). Currently, the parsed object types are:
* Machine
* Package
* Cache, L3Cache, L2Cache, L1Cache
* NUMANode
* Core
* PU

Example: `ret = parseHwlocOutput(n, "example_data/skylake_hwloc.xml");`

## caps-numa-benchmark
    int parseCapsNumaBenchmark(Component* rootComponent, string benchmarkPath, string delim);
Uploads an existing output (CSV output of the `caps-numa-benchmark`) to the topology. The topology (e.g. provided by hwloc) must be present before uploading the benchmark results, as it will be attached to this topology information.

'rootComponent' is the Component to which the benchmark is related. Expected is component of type Node.

'benchmarkPath' is the path (including filename) to the benchmark output.

'delim' is the delimiter in the CSV input file (usually a semicolon).

returns 0 upon success, >0 on error (a message is printed to cerr).

Example:  `ret = parseCapsNumaBenchmark((Component*)n, "example_data/skylake_caps_numa_benchmark.out", ";");`

# Internal representation

## Components

There are several Component Types. The Components have a class hierarchy structure, so that child components share parent's functionality and attributes. Each component is of one of the following types:

* **Component** (generic)
  * **Topology** (the root of an HPC system)
  * **Node** (HPC system nodes)
  * **Chip** (a building block of a node. It may represent a CPU socket, a GPU, a NIC or any other chip)
  * **Subdivision** (a generic grouping within the system)
    * **NUMA** regions(a special and frequently-occurring case of subdivisions grouping memory locations)
  * **Cache** (different levels of caches)
  * **Core** (a physical processing core or a block of compute units)
  * **Thread** (a hardware thread, i.e., what a Linux OS considers a ‘CPU’. Moreover, it is used to represent a compute unit on other chips)
  * **Memory** (main memory or a part of it regardless of the technology)
  * **Storage** (a data storage device)

### Class Component 

A generic component type, all other components inherit properties and methods of this one.

Attribute componentType set to SYS_SAGE_COMPONENT_NONE (is not expected to be used in normal use-cases)

#### Creating components and inserting them to Component tree

    Component(int _id, string _name, int _componentType);
Sets an id, name, and componentType to component

    Component();
Sets id=0, name="unknown", and componentType=SYS_SAGE_COMPONENT_NONE to component

    void InsertChild(Component * child);
Inserts pointer to child Component in the component tree (pushes back at the end of the "vector<Component*> children" member)

    void SetParent(Component* parent);
Set 'parent' as parent Component in the component tree (pointer is stored)

#### Printing Component Tree (mainly for debugging purposes)

    void PrintSubtree();
Prints out the subtree of the selected Component in a hierarchical format (including given component).

    void PrintSubtree(int level);
Prints out the subtree of the selected Component in a hierarchical format (including given component). 2*'level' spaces are printed on each line as a basis indentation.

    void PrintAllDataPathsInSubtree();
//TODO define in DataPaths

In BFS order, traverse the subtree (including given component).

If DataPaths related to given component found, print id of the component and print -- 1) all outgoing Data Paths and 2) all incoming Data Paths -- related to given component.

Format of Printing DataPaths is defined in DataPath.

#### Retrieving basic properties

    string GetName()
Returns "name"

    int GetId()
Returns "id"

    int GetComponentType()
Returns Component Type of given instance (SYS_SAGE_COMPONENT_....)

    string GetComponentTypeStr()
Returns Component Type of given instance as a string

    vector<Component*>* GetChildren()
Returns pointer to std::vector containing all the children Components (empty vector if no children)

    Component* GetParent()
Returns pointer to parent Component (or NULL if root)

#### Traversing the Component tree, retrieving tree-related information

    Component* GetChild(int _id)
Returns pointer to a first (direct) child Component found that has matching id (NULL if not found)

    Component* FindSubcomponentById(int id, int componentType)
Returns pointer to a first Component found in the subtree with matching id and Component Type (NULL if not found)

Example: my_cpu->FindSubcomponentById(0, SYS_SAGE_COMPONENT_THREAD) -> returns a HW thread id 0

    Component* FindParentByType(int componentType)
Returns pointer to a first Component going up the component tree that has a matching Component Type (check the parent, parent's parent, parent's parent's parent,...)

    int GetNumThreads()
Returns the number of Components of type SYS_SAGE_COMPONENT_THREAD in the subtree

    int GetTopoTreeDepth()
Returns the height of the subtree of the components (1=leaf, 2=has children, 3=children have children,...)

    void GetComponentsNLevelsDeeper(vector<Component*>* outArray, int depth)
'depth' specifies how many levels down the subtree should be looked at.

'outArray' (optput argument) points an to existing vector that shall be filled with the results

Inserts all Components 'depth' levels down the subtree to outArray (which is returned as an output argument) (i.e. when depth is 2, only childrens' children are inserted)

    void GetSubcomponentsByType(vector<Component*>* outArray, int componentType)
'componentType' specifies the Component Type

'outArray' (optput argument) points to an existing vector that shall be filled with the results

Inserts all Components of given componentType in the subtree to outArray (which is returned as an output argument)

    void GetSubtreeNodeList(vector<Component*>* outArray)
'outArray' (optput argument) points to an existing vector that shall be filled with the results

Inserts all Components in the subtree to outArray, i.e. it returns 'flattened' version of the subtree

#### Data Paths related to the Component

    void AddDataPath(DataPath* p, int orientation)
Inserts the pointer to DataPath p to the list of Data Paths related to this Component.

'orientation' defines which list of DataPaths it should be inserted in:

orientation=SYS_SAGE_DATAPATH_OUTGOING->insert to list of outgoing DataPaths

orientation=SYS_SAGE_DATAPATH_INCOMING->insert to list of incoming DataPaths

    vector<DataPath*>* GetDataPaths(int orientation)
Returns a pointer to the list of DataPaths related to given component
'orientation' defines which list of DataPaths should be returned:
	orientation=SYS_SAGE_DATAPATH_OUTGOING->return the list of outgoing DataPaths
	orientation=SYS_SAGE_DATAPATH_INCOMING->return the list of incoming DataPaths

#### Other attributes

    map<string,void*> metadata;//TODO rename to 'attributes'
std::map with additional attributes -- the key should contain the name of the attribute, and the value a pointer to whatever piece of data is stored there

'map<string,void*> metadata' is a public class member, therefore can be directly accessed (no getters/setters needed)


***
All of the following Component Types contain all the data and functionality of class Component (parent class)
### Class Topology
Function: Root of the topology (data center)

Attribute componentType set to SYS_SAGE_COMPONENT_TOPOLOGY

	Topology()
Sets id=0, name="topology", and componentType=SYS_SAGE_COMPONENT_TOPOLOGY to the component (of class Topology)

### Class Node
Function: Compute node

Attribute componentType set to SYS_SAGE_COMPONENT_NODE

    Node();
Sets id=0, name="sys-sage node", and componentType=SYS_SAGE_COMPONENT_NODE to the component (of class Node)

    Node(int _id);
Sets id=_id, name="sys-sage node", and componentType=SYS_SAGE_COMPONENT_NODE to the component (of class Node)

    int UpdateL3CATCoreCOS() 

:warning: (Only if compiled with CAT_AWARE functionality, only for Intel CPUs)

Creates/updates (bidirectional)DataPaths between all cores (class Thread) and their L3 segment (class Cache). The DataPaths of type SYS_SAGE_DATAPATH_TYPE_L3CAT contain the COS id ('attributes' with key "CATcos", value is of type uint64_t*) and the open L3 cache ways ('attributes' with key "CATL3mask", value is of type uint64_t*) to contain the current settings.

### Class Storage
Function: Representation of a data storage unit.

Attribute componentType set to SYS_SAGE_COMPONENT_STORAGE

    Storage()
Sets id=0, name="Storage", and componentType=SYS_SAGE_COMPONENT_STORAGE to the component (of class Storage)

### Class Memory
Function: Representation of a main memory or a part of it regardless of the technology.

Attribute componentType set to SYS_SAGE_COMPONENT_MEMORY

    Memory()
Sets id=0, name="Memory", and componentType=SYS_SAGE_COMPONENT_MEMORY to the component (of class Memory)

### Class Chip
Function: Representation of a building block of a node. It may represent a CPU socket, a GPU, a NIC or any other chip.

Attribute componentType set to SYS_SAGE_COMPONENT_CHIP

    Chip()
Sets id=0, name="Chip", and componentType=SYS_SAGE_COMPONENT_CHIP to the component (of class Chip)

    Chip(int _id);
Sets id=_id, name="Chip", and componentType=SYS_SAGE_COMPONENT_CHIP to the component (of class Chip)

### Class Cache
Function: Representation of caches (of different levels)

Attribute componentType set to SYS_SAGE_COMPONENT_CACHE

    Cache()
Sets id=0, name="Cache", and componentType=SYS_SAGE_COMPONENT_CACHE to the component (of class Cache)

    Cache(int _id);
Sets id=_id, name="Cache", and componentType=SYS_SAGE_COMPONENT_CACHE to the component (of class Cache)

    int GetCacheLevel()
Returns cache level

    long long GetCacheSize()
Returns Cache size (by default in Bytes but may be overwritten by the user)

    int GetCacheAssociativityWays()
Returns number of cache associativity ways

### Class Subdivision
Function: Represents any (physical or logical) division/grouping of the topology structure

Attribute componentType set to SYS_SAGE_COMPONENT_SUBDIVISION

    Subdivision();
Sets id=0, name="Subdivision", and componentType=SYS_SAGE_COMPONENT_SUBDIVISION to the component (of class Subdivision)

    Subdivision(int _id);
Sets id=_id, name="Subdivision", and componentType=SYS_SAGE_COMPONENT_SUBDIVISION to the component (of class Subdivision)

    Subdivision(int _id, string _name, int _componentType);

:warning:  !Should not be used unless there is a reason to do so.

Sets id=_id, name=_name, and componentType=_componentType to the component (of class Subdivision)

### Class Numa
Function: Represents a NUMA region.

ℹ️ : Inherits all functionality and attributes of Class Subdivision


Attribute componentType set to SYS_SAGE_COMPONENT_NUMA

    Numa();
Sets id=0, name="Numa", and componentType=SYS_SAGE_COMPONENT_NUMA to the component (of class Numa)

    Numa(int _id);
Sets id=0, name="Numa", and componentType=SYS_SAGE_COMPONENT_NUMA to the component (of class Numa)

    Numa(int _id, int _size);
Sets id=_id, name="Numa", size=_size, and componentType=SYS_SAGE_COMPONENT_NUMA to the component (of class Numa)

    int GetSize()
Returns the size of the numa region of the main memory

### Class Core
Function: Represents a physical processing core or a block of compute units.

Attribute componentType set to SYS_SAGE_COMPONENT_CORE

    Core()
Sets id=0, name="Core", and componentType=SYS_SAGE_COMPONENT_CORE to the component (of class Core)

    Core(int _id);
Sets id=_id, name="Core", and componentType=SYS_SAGE_COMPONENT_CORE to the component (of class Core)

### Class Thread
Function: Represents a hardware thread, i.e., what a Linux OS considers a ‘CPU’. Moreover, it is used to represent a compute unit on other chips.

Attribute componentType set to SYS_SAGE_COMPONENT_THREAD

    Thread()
Sets id=0, name="Thread", and componentType=SYS_SAGE_COMPONENT_THREAD to the component (of class Thread)

    Thread(int _id);
Sets id=_id, name="Thread", and componentType=SYS_SAGE_COMPONENT_THREAD to the component (of class Thread)

    long long GetCATAwareL3Size()

:warning: (Only if compiled with CAT_AWARE functionality, only for Intel CPUs)

Returns size of L3 cache that is available to given HW thread. The necessary data must be first obtained by UpdateL3CATCoreCOS() method of class Node.

## Data Paths

### Class DataPath 

#### Constructors
:warning: Usually, it is easier/safer to use respective `NewDataPath` functions (see next section) rather than using the constructors directly. 

    DataPath(Component* _source, Component* _target, int _oriented, int _type = SYS_SAGE_DATAPATH_TYPE_NONE);
New DataPath with source pointing to _source, target to _target. 

'_oriented' marks whether DataPath differentiates between the source and the target -- possible values `SYS_SAGE_DATAPATH_BIDIRECTIONAL` or `SYS_SAGE_DATAPATH_ORIENTED`. 

'_type' denotes type of information the DataPath carries (for later differentiation between different data stored in form of DataPaths). Default value is `SYS_SAGE_DATAPATH_TYPE_NONE`. 

    DataPath(Component* _source, Component* _target, int _oriented, double _bw, double _latency); //TODO is not obsolete? -- 
Same as previous one but automatically setting `SYS_SAGE_DATAPATH_TYPE_NONE`

    DataPath(Component* _source, Component* _target, int _oriented, int _type, double _bw, double _latency);
New DataPath with source pointing to _source, target to _target. 

'_oriented' marks whether DataPath differentiates between the source and the target -- possible values `SYS_SAGE_DATAPATH_BIDIRECTIONAL` or `SYS_SAGE_DATAPATH_ORIENTED`. 

'_type' denotes type of information the DataPath carries (for later differentiation between different data stored in form of DataPaths). Default value is `SYS_SAGE_DATAPATH_TYPE_NONE`. 

'_bw' stores bandwidth (may be theoretical, measured by a general benchmark, measured by a benchmark with specific access pattern,...)

'_latency' stores the access latency (may be theoretical, measured by a general benchmark, measured by a benchmark with specific access pattern,...)

#### Retrieving basic properties

    Component* GetSource();
Returns a pointer to the source Component of the DataPath.
    Component* GetTarget();
Returns a pointer to the target Component of the DataPath.
    double GetBw();
Returns the available (stored) bandwidth.
    double GetLatency();
Returns the available (stored) latency.

#### Printing (mainly for debugging purposes)

    void Print();
Prints the DataPath to cout in the following format: "DataPath src: (\<ComponentType\>) id \<Id\> , target: (\<ComponentType\>) id \<Id\> - bw: \<bw\>, latency: \<latency\>

//TODO printing metadata?

#### Other attributes
    map<string,void*> metadata;//TODO rename to 'attributes'
std::map with additional attributes -- the key should contain the name of the attribute, and the value a pointer to whatever piece of data is stored there (retyped to 'void*')

'map<string,void*> metadata' is a public class member, therefore can be directly accessed


### Functions (no class methods) for creating DataPaths
The main purpose is an easy addition of new DataPaths -- these functions create the new object, and insert appropriate pointers to in into the source and target Components.

    DataPath* NewDataPath(Component* _source, Component* _target, int _oriented, int _type = SYS_SAGE_DATAPATH_TYPE_NONE);
Creates new DataPath connecting _source and _target Components.

'_oriented' marks whether DataPath differentiates between the source and the target -- possible values `SYS_SAGE_DATAPATH_BIDIRECTIONAL` or `SYS_SAGE_DATAPATH_ORIENTED`. 

'_type' denotes type of information the DataPath carries (for later differentiation between different data stored in form of DataPaths). Default value is `SYS_SAGE_DATAPATH_TYPE_NONE`. 

    DataPath* NewDataPath(Component* _source, Component* _target, int _oriented, double _bw, double _latency);

    DataPath* NewDataPath(Component* _source, Component* _target, int _oriented, int _type, double _bw, double _latency);


