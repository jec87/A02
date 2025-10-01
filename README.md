# Git and GitHub Tutorial (A02) 

This document demonstrates the use of **GIT** for version control and **Github** as a **Remote Repository** host.

## PART 1: Directions on Using Webstorm

### Step 1: Software Setup
1.  **Install GIT:** Download the **GIT** software to manage version control locally.
    * **URL:** https://git-scm.com/downloads
2.  **Install WebStorm:** Download the editor (IDE) for coding.
    * **URL:** https://www.jetbrains.com/webstorm/download/

### Step 2: Getting the Code
1.  Create the **Repository** named `A02` on **Github**.
2.  In WebStorm, use the **"Get from VCS"** feature (File > New > Project from Version Control).
3.  **Clone** the **Remote Repository** URL to create a local copy of the **Repository**.

### Step 3: Saving and Sharing Changes (Commit & Push)
1.  After editing files, use the WebStorm menu to **Commit** the changes (a snapshot) to your local **Repository** history.
    * *Commit Message Example: Feature: added workflow for using github*
2.  **Push** your local **Commit**s up to the **Remote Repository** on **Github** to share your work.

### Step 4: Working with Collaboration (Pull & Branch)
1.  Use **Pull** to **Fetch** and automatically **Merge** changes from the **Remote Repository** into your local code.
2.  If you have major new work, create a separate **Branch**. Once finished, you **Merge** that **Branch** back into the main line.
3.  Be aware that competing changes will result in a **Merge Conflict**, which must be resolved manually.

***

## PART 2: Glossary of Terms

* **Branch**: A separate line of development within a **Repository**.
* **Clone**: To download a **Remote Repository** from **Github** to your local computer.
* **Commit**: A snapshot of code saved to the local **GIT** history.
* **Fetch**: Downloads changes from the **Remote** without immediately performing a **Merge**.
* **GIT**: The software that handles version control on your local machine.
* **Github**: The web service that hosts **GIT Repository**ies (the **Remote** location).
* **Merge**: Combining two lines of development (two **Branch**es) into one.
* **Merge Conflict**: A conflict that happens when two separate changes cannot be automatically combined during a **Merge**.
* **Push**: Uploading your local **Commit**s to the **Remote Repository** on **Github**.
* **Pull**: Downloading and automatically **Merge**ing changes from the **

## References

1.  Git SCM. (n.d.). *About Version Control*. Retrieved from https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control
2.  GitHub Docs. (n.d.). *Hello World*. Retrieved from https://docs.github.com/en/get-started/quickstart/hello-world
3.  JetBrains. (n.d.). *WebStorm Documentation: Git*. Retrieved from https://www.jetbrains.com/help/webstorm/using-git-integration.html

Choi, Jiyeon. (2025). *Git and GitHub Workflow*. IS117, Introduction to Web Development. JEC87 NJIT.