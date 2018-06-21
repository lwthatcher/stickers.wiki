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
- [**workspace**](https://github.com/lwthatcher/stickers/wiki/Workspace-Pattern/#workspace) -- (list of strings)
-

#### `workspace`

#### `labels`

#### `video`

#### `data`