# Cogmit Data Repository

This repository is Cogmit's persistent data repository. It is automatically managed by Cogmit.

---

# ⚠️ IMPORTANT — DO NOT DELETE THIS REPOSITORY MANUALLY

This repository is Cogmit's persistent data repository.

Cogmit depends on this repository to store and retrieve the user's Cogmit data.

Do NOT delete this repository manually from GitHub.

If the repository is manually deleted from GitHub, Cogmit can no longer access the repository or the data stored in it.

Deleting the repository is not the same as deleting one Cog or one Project.

Deleting the repository affects the entire Cogmit data repository.

---

# What This Repository Is

This repository (\`<username>/YVSApps_Cogmit_Data\`) is the Cogmit persistence boundary.
Cogmit uses the repository for persistent storage and Git history.
It contains the user's RootCogs, ChildCogs, Projects, navigation index, metadata, and deleted-Cog state where applicable.

---

# How Cogmit Uses It

The intended conceptual model is:

    User
      ↓
    GitHub account
      ↓
    YVSApps_Cogmit_Data
      ↓
    Projects
      ↓
    RootCogs
      ↓
    ChildCogs

The repository is the Cogmit product/data boundary.
GitHub provides persistent storage, Git history, commits, diffs, prior states, and filesystem organization.
Cogmit uses GitHub through its application/backend integration.

---

# Repository Details

Repository name:
YVSApps_Cogmit_Data

Repository location:
<GitHub username>/YVSApps_Cogmit_Data

This is the canonical Cogmit data repository name. The repository is created as a private GitHub repository under the user's personal GitHub account because it contains the user's Cogmit data.

---

# Repository Structure

    YVSApps_Cogmit_Data/
    ├── README.md
    ├── cogsIndex.json
    ├── projects/
    ├── NPPCogs/
    └── deletedCogs/

---

# cogsIndex.json

\`cogsIndex.json\` is the global Cog navigation/discovery index.
It is NOT the primary source of truth for RootCog content. It helps Cogmit discover and navigate RootCogs.
Current active RootCog navigation records contain:
- RootCog ID
- RootCog title
- immediate Project name
- RootCog path

---

# Projects

\`projects/\` contains Project directories. Projects are represented by directories.
A Project directly contains:
- \`projectData.json\`
- RootCog directories
- nested Project directories

There is NO \`projects/<Project>/cogs/\` layer.
Project directory names represent Project names (maximum 57 characters).

---

# RootCogs

A RootCog is represented by its own directory containing:
- \`rootCog.md\`: Canonical human-readable RootCog content/cognition.
- \`rootCogInfo.json\`: RootCog-specific metadata.

RootCog title maximum: 197 characters.

---

# NPPCogs

\`NPPCogs/\` means RootCogs with No Parent Project.
These are RootCogs that do not belong to a Project.
They are stored under \`NPPCogs/<RootCogId>/\` with:
- \`rootCog.md\`
- \`rootCogInfo.json\`

---

# deletedCogs

\`deletedCogs\` contains deleted Cog state which has a defined lifecycle concept.
The current design records \`deletedAt\` and defines a 57-day deletion lifecycle.
Deferred / future implementation: The full login-time deletion checking, notification, logout behavior, and permanent deletion functionality are deferred.

---

# Git History

Git itself provides repository history.
Git provides commits, diffs, previous states, change history, and timestamps associated with commits.
Therefore Cogmit does not need to duplicate Git history in its JSON metadata.

---

# Repository Safety Rules

1. Do not delete the repository manually.
2. Do not rename the repository manually.
3. Do not move Cogmit's required folders manually.
4. Do not delete cogsIndex.json.
5. Do not rename rootCog.md.
6. Do not rename rootCogInfo.json.
8. Do not introduce a cogs/ directory under Projects.
9. Do not manually restructure Project/RootCog hierarchy unless Cogmit explicitly supports that operation.
10. Prefer Cogmit's UI for Cogmit data operations.

---

# Why You Should Not Delete This Repository

Delete a Cog = remove/manage one Cognition object through Cogmit
Delete the GitHub repository = remove the persistence boundary containing the Cogmit dataset

Deleting the repository is a repository-level destructive operation.

---

# If You Want to Stop Using Cogmit

If you want to stop using Cogmit, do not delete this repository manually. Leave the repository intact until Cogmit provides or documents an appropriate repository-management operation.

---

# Technical Principle

Filesystem → structure
Markdown → cognition
JSON → domain metadata
cogsIndex.json → navigation
Git → history
