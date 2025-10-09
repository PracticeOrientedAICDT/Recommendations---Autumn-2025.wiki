## Code Flow ([source](https://dev.to/couchcamote/git-branching-name-convention-cch)):

| Branch | Description | Merges into |
| --- | --- | --- |
| temp | Temporary branches for experimentation or features (see below) | dev or master |
| dev | Development branch, this is our working branch | test |
| test | Code ready for testing | master |
| master | Main branch, this is our final solution and should only contain working and tested code! | N/A |

The main flow of our code will be:

```mermaid
flowchart LR
    dev --> test --> master
```

## Temporary branches naming conventions ([source](https://dev.to/couchcamote/git-branching-name-convention-cch))

There are various types of temporary branches we may make, the naming follows this format:

`<branch-type>/<description-of-purpose>`.

The description should be reasonably short, using lower case letters and hyphens.

Type options:
* `feature` - new modules, functionality, etc.
* `bugfix` - fix bugs in existing functionality in dev
* `hotfix` - like bugfix but on master branch (only in time critical situations)
* `release` - branch for tagging a specific release version
* `experimental` - new features or ideas, playing around, not specifically to use but may be
* `merging` - optional branch for resolving merge conflicts

```mermaid
flowchart LR
    dev --> id1([feature]) --> id6([merging]) --> dev --> id2([bugfix]) --> dev --> id3([experimental]) --> dev --> test --> master --> id4([hotfix]) --> id7([merging]) --> master --> id5([release]) --> master
```