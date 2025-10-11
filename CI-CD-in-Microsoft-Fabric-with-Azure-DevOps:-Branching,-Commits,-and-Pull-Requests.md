# Introduction

Implementing Continuous Integration and Continuous Deployment (CI/CD) in Microsoft Fabric ensures consistent, secure, and controlled development across multiple environments. By integrating Azure DevOps Git repositories with Fabric workspaces, teams can version-control all Fabric artifacts and collaborate effectively through pull requests (PRs).

A Fabric workspace is a shared environment that provides live access to datasets, reports, notebooks, and other items. Because changes made directly in a shared workspace are immediately visible to all users, they can inadvertently overwrite others’ work. To avoid conflicts and maintain code integrity, Git best practices recommend developing in isolation rather than directly in a shared workspace.

For this demonstration, we’ll focus on the approach of creating a separate Fabric workspace for development. This method allows us to showcase the full CI/CD process end-to-end within a workspace.

<img width="865" height="422" alt="image" src="https://github.com/user-attachments/assets/10a99fcd-2d0e-48b6-89df-f1abf51e0398" />

Source: https://learn.microsoft.com/en-us/fabric/cicd/git-integration/manage-branches?tabs=azure-devops


## This guide demonstrates how to:

* Connect Microsoft Fabric workspaces to an Azure DevOps Git repository
* Branch out from the main workspace for isolated development
* Commit and sync changes between Fabric and Azure DevOps
* Create and review pull requests (PRs)
* Sync merged changes back into Fabric workspace for continuous integration

# Step-by-Step Setup and Workflow

## Connect Fabric Workspace to Azure DevOps
* In your Fabric workspace, go to Workspace settings → Git integration.
* Select Connect to Azure DevOps repository.
* Choose the repository and branch (typically main for the primary workspace).
* Confirm the connection: Fabric will now sync artifacts with the Git repo.

<img width="940" height="943" alt="image" src="https://github.com/user-attachments/assets/b6d3dc8e-d371-4d8d-9af7-4247c1f0c60c" />

## Branch Out from the Main Workspace
* From the main Fabric workspace, select "Source Control" > Branch out to workspace.
* Choose an existing branch or create a new feature branch in Azure DevOps.
* Use a consistent naming convention, for example, a JIRA ticket ID like feature/JIRA-1234-update-report.
* The workspace syncs with your feature branch and becomes an isolated environment (separated workspace) to work in.

<img width="618" height="321" alt="image" src="https://github.com/user-attachments/assets/69fae717-b096-4ec8-86df-c0eb4039f623" />

<img width="566" height="770" alt="image" src="https://github.com/user-attachments/assets/7ff3413d-808d-431e-b51e-4e210a396a90" />

## Make and Sync Changes
* Create or modify Fabric items within your branched workspace.
* Uncommitted items will appear under Source Control → Uncommitted.
* Review the changes and commit them to your branch in Azure DevOps directly from Fabric.

<img width="940" height="214" alt="image" src="https://github.com/user-attachments/assets/380331ce-2cc6-45ed-a017-9c9e408fb51e" />

<img width="416" height="845" alt="image" src="https://github.com/user-attachments/assets/d1f56744-aa95-420c-844e-7f1737374f6a" />

* In Azure DevOps, verify that the commit appears in your feature branch.
<img width="940" height="279" alt="image" src="https://github.com/user-attachments/assets/4a554aa7-8842-4882-ac63-178a91611f65" />

## Create a Pull Request (PR)
* In Azure DevOps, create a Pull Request from your feature branch to main.
* Add reviewers to ensure peer validation.
* Reviewers can comment, request changes, or approve the PR.

<img width="940" height="1025" alt="image" src="https://github.com/user-attachments/assets/1ae08578-0905-42bf-b258-daf3872b5e00" />

<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/78fca0e0-cae0-4ee3-b397-b83d4da968e6" />

* Once approved, merge the PR into the main branch.

<img width="499" height="998" alt="image" src="https://github.com/user-attachments/assets/f1d984a7-552b-4eae-a91c-c72784500f6b" />

## Sync Merged Changes Back to Fabric

After the PR is merged into main:
* Open the main workspace in Fabric.
* A banner will appear: `You have pending updates from Git. We recommend you update the incoming changes and then continue working.`

<img width="940" height="244" alt="image" src="https://github.com/user-attachments/assets/6f08c160-0998-4d39-9d83-517ef86605fe" />

* Go to Source Control → Update All. This will sync the latest merged changes from Azure DevOps into the main branch/workspace, ensuring all artifacts are up to date.

<img width="480" height="904" alt="image" src="https://github.com/user-attachments/assets/ce8a7825-b818-4aa0-a58b-c834af26fba6" />

<img width="940" height="491" alt="image" src="https://github.com/user-attachments/assets/250ca200-c4f1-44f8-93f2-6fd85211354d" />

# Final Notes
* After syncing, it is recommended to delete your feature branch from Azure DevOps to keep the repository tidy and reduce clutter.
* Keep branch names clear and tied to work items for traceability (e.g., JIRA or Azure Boards tickets).
* Always sync changes in Fabric before continuing work to prevent conflicts.
* This guide focuses on committing changes back to the main workspace for version control and peer review. Deployments between workspaces can occur via Fabric Deployment Pipelines (typically when promoting changes between Bronze, Silver, and Gold workspaces).

# See Video Demo

[![Watch the video](https://img.youtube.com/vi/D2pwL5toagY/0.jpg)](https://www.youtube.com/watch?v=D2pwL5toagY)

_Click the image to watch the video on YouTube._  

## See Video Demo

<a href="https://www.youtube.com/watch?v=D2pwL5toagY" target="_blank" rel="noopener noreferrer">
  <img src="https://img.youtube.com/vi/D2pwL5toagY/0.jpg" alt="Watch the video" width="560" />
</a>

<br>
<em>Click the image to watch the video on YouTube (opens in a new tab).</em>



# Source
* https://learn.microsoft.com/en-us/fabric/cicd/git-integration/manage-branches?tabs=azure-devops


