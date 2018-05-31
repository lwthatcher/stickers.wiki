This page is intended to provide the specifications for the new _Nested Workspace Pattern_ for storing and accessing data, replacing the old [Project/Workspace Pattern](https://github.com/byuhci/vat/wiki/Project-Workspace-pattern) used in the [VAT](https://github.com/byuhci/vat) project.

# New Workspace Pattern
The basic idea now is to allow _sub-workspaces_ within individual workspaces. This allows us flexibility to get around confusing directory interactions such as the `.../data/user_studies/` and `.../data/metrics/` used in our old pattern.

## Key Concepts
Here are some of the main concepts that differentiate this pattern from the old one and the general basic usage:

- a **workspace** is defined by the presence of a `.workspace.json` definition file.

- workspaces (and their corresponding workspace definition file) must have _the same name as their containing directory_. 
(ex: the _pills-blue_ workspace file path is: `/pills/pills-blue/pills-blue.json`)

- each workspace can contain _multiple data, video, or labels_ files or references.

### Terminology

#### Project
A top-level directory usually used to group similar workspaces.
A _Project_ does not have to be workspace.
These are not required in this pattern, but may be used for convenience.

#### Workspace

#### Sub-Workspace