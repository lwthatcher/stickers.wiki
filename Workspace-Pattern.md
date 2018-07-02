This page is intended to provide the specifications for the new _Nested Workspace Pattern_ for storing and accessing data, replacing the old [Project/Workspace Pattern](https://github.com/byuhci/vat/wiki/Project-Workspace-pattern) used in the [VAT](https://github.com/byuhci/vat) project.

# New Workspace Pattern
The basic idea now is to allow _sub-workspaces_ within individual workspaces. This allows us flexibility to get around confusing directory interactions such as the `.../data/user_studies/` and `.../data/metrics/` used in our old pattern.

## Key Concepts
Here are some of the main concepts that differentiate this pattern from the old one:

- a **workspace** is defined by the presence of a `.workspace.json` definition file.

- workspaces (and their corresponding workspace definition file) must have _the same name as their containing directory_. 
(ex: the _pills-blue_ workspace file path is: `/pills/pills-blue/pills-blue.json`)

- each workspace can contain _multiple data, video, or labels_ files or references.

### Terminology

**project** - A directory with _no workspace definition file_ used to group similar workspaces.
These are usually top-level directories, but are not explicitly required.

**workspace** - A folder containing a _definition file_ representing a unique set of data, labels, 
and/or video used for annotation and event-recognition.
Workspaces are the core component of this model, 
where each workspace should contain sufficient information for accessing the relevant files (data, video, etc..)
associated with its intended grouping.

**sub-workspace** - A workspace nested as a sub-directory within another workspace.

**workspace definition file** - The `<name>.workspace.json` file that contains the defining information of a workspace, where `<name>` is the name of the workspace.

**data** - In this context "data" specifically refers to the raw signal sensor streams taken from a data-logger.


## Specification
This section gives the precise specifications and syntax that must be used in this pattern.

### Workspace Definition Files
All definition files are stored in JSON format, always ending with the extension `.workspace.json`.
The name of the definition file must match the name of the containing directory.

Each definition file **_must_** have the following attributes:
> - **workspace** -> string[]
> - **labels** -> [labels-info](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#labels-info)
> - **video** -> [video-info](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#video-info)
> - **data** -> [data-info](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#data-info)

**Notes:**
The _workspace_ attribute is a list of strings representing the path of folders from the root directory to the workspace directory.

#### labels-info
> - labels-key  ->  [labels-info-object](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#labels-info-object)

ex:
``` json
"labels": {
	 "gold": {"path": "pills/pills-blue/gold.labels.json", "event-map": {"1": "pill", "2": "move"}},
	 "9090": {"path": "pills/pills-blue/9090.labels.json", "event-map": {"1": "pill", "2": "move"}}
}
```

**Notes:** The _labels-key_, _video-key_, and _data-key_ attributes are all strings used to reference other
info objects when needed. 

##### labels-info-object
> - event-map  ->  {key -> event-name},
> - [path]  ->  path-to-file
> - [video]  ->  video-key
> - [null-label]  ->  string

**Notes**:
The _video_ attribute is used when the specified labels file in the _path_ attribute has been saved relative to video time, so that the parser know to make the appropriate conversion.
The optional _null-label_ value over-writes the default null-label value, which is "0".
The _event-map_ keys are integers, but must be stored as strings when in JSON format.

#### video-info
> - video-key  ->  [video-info-object](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#video-info-object)

ex:
``` json
"video": {
    "pills-blue": {"path": "pills/pills-blue/BlueDataVideo-sm.mp4", "flashes": [4.288888]},
    "second-flash": {"path": "pills/pills-blue/BlueDataVideo-sm.mp4", "flashes":[null, 673.758888]} 
    }
```

##### video-info-object
> - path  ->  path-to-video
> - [flashes]  ->  (number | null)[]


**Notes**:
The _flashes_ attribute is used to synchronize with the corresponding flash in a list of data flashes.
The value `null` is used when the time of a particular flash is unknown.

#### data-info
> - data-key  ->  [data-info-object](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#data-info-object)

ex:
``` json
"data": {
	"BDL": {"path": "pills/pills-blue/pillsBlueData.csv", "format": "bdl", "labelled": false, "Hz": 1000, "channels": "AGCLB", "flashes": [0, 669470], "hide": true},
	"tensor": {"path": "pills/pills-blue/pills-blue.npy","format": "tensor", "labelled": false, "Hz": 100, "channels": "AGCLB", "flashes": [0, 669470]},
	"pills-blue": {"path": "pills/pills-blue/pills-blue.csv","format": "csv", "labelled": false, "Hz": 100, "channels": "AGCLB", "flashes": [0, 669470]},
	"gold": {"path": "pills/pills-blue/labeled.npy","format": "tensor", "labelled": "gold", "Hz": 100, "channels": "AGCLB", "flashes": [0, 669470], "crop": [15, 610]}
}
```

##### data-info-object
> - path      -> path-to-data-file
> - format    -> (bdl | csv | tensor)
> - labelled  -> (false | labels-key)
> - Hz        -> number
> - channels  -> string
> - [flashes] -> number[]
> - [crop]    -> [start,end]
> - [visible] -> boolean
