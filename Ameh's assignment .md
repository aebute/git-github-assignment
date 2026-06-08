 Git & GitHub
#### 1. What is version control, and why is it essential in modern software development?
Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. It acts as a safety net and a historical record for a project's codebase.
In modern software development, version control is essential because it allows multiple developers to work on the same codebase simultaneously without overwriting each other's work. It provides accountability by tracking who made what changes and why, simplifies the process of fixing bugs by allowing teams to pinpoint exactly when an error was introduced, and makes it easy to revert to a stable previous state if a new deployment breaks.
### 2. Explain the difference between centralised version control systems (e.g. SVN) and distributed systems like Git. What advantages does Git's distributed model provide?
Centralised version control systems (CVCS) use a single central server that stores all the versioned files, and clients check out a single snapshot of the files from that central hub. If the server goes down, no one can collaborate or save versioned changes.
Distributed version control systems (DVCS) like Git give every user a full clone of the repository, including its entire history, on their local machine.
The advantages of Git's distributed model include:
 * Speed: Because most operations happen locally on your hard drive, you don't need to communicate with a remote server, making actions like committing, branching, and viewing history incredibly fast.
 * Offline capability: You can commit, branch, and view history without an internet connection.
 * Redundancy: Every developer's local clone acts as a full backup of the project. If the central server fails, any local repository can be used to restore it.
#### 3. What problem does GitHub solve that Git alone does not? Describe the relationship between Git (the tool) and GitHub (the platform).
Git is a local command-line tool designed to track changes and manage version control on a machine. It does not inherently provide a centralized, accessible way to share code with a team or manage project workflows. GitHub solves this by providing a cloud-based hosting service for Git repositories, adding a graphical user interface, and layering on collaboration tools.
The relationship can be understood as Git being the core engine and GitHub being the body, dashboard, and social infrastructure built around it. Git manages the code history, while GitHub hosts that history in the cloud and adds features like Pull Requests, issue tracking, user access management, and automation pipelines.
#### 4. A junior developer says, 'We only have one developer on this project, why bother with version control?' Write a convincing argument explaining why version control still matters for solo projects.
Version control is not just a tool for team collaboration; it is an insurance policy and an organizational framework for your code. Even on a solo project, you will inevitably want to experiment with a new feature that might break your existing application. Without version control, you have to manually copy folders or risk ruining working code. With Git, you can create a separate branch, experiment safely, and discard it if it fails, or merge it if it works.
Furthermore, Git serves as your project's memory. Months from now, you might look at a complex line of code and wonder why you wrote it that way. Git log allows you to see the exact context and reasoning behind that decision. It also allows you to easily jump back to a working version if you introduce a subtle bug that you don't notice for days, and it ensures your work is backed up remotely if your computer crashes.
#### 5. Create a simple analogy document (one page) that explains Git commits, branches, and merges to a non-technical stakeholder using everyday concepts.
Imagine you are writing a complex Choose-Your-Own-Adventure novel.
A Git Commit is like hitting "Save" on your word processor, but with a descriptive sticky note attached. Every time you finish a solid paragraph or chapter, you take a permanent snapshot of your book. If you make a mistake later, you can always flip back to exactly how the book looked at that specific save point.
A Git Branch is like making a photocopy of your current manuscript so you can try out a wild new plot twist without messing up your main story. Your "Main Branch" is the safe, readable version of the book. If you want to see what happens if the main character goes to space, you create a "Space Feature Branch." You write freely on this copy. If the twist turns out to be terrible, you can simply throw those pages away, and your main manuscript remains completely untouched and safe.
A Git Merge is what happens when your space plot twist turns out to be brilliant, and you want to put it into the final version of the book. Merging takes the new chapters from your "Space Branch" and cleanly weaves them back into your "Main Branch," creating a updated master copy of your novel.
#### 6. What is a 'snapshot' in the context of Git? How does Git's snapshot model differ from delta-based version control systems?
In Git, a snapshot is a picture of what all your files look like at a specific moment in time. Every time you commit, Git takes a picture of all your files and stores a reference to that snapshot. To be efficient, if a file has not changed, Git doesn't store the file again—it just links to the previous identical file it has already stored.
This differs fundamentally from delta-based systems (like SVN), which store information as a base file and a list of file-based changes (deltas) over time for each file. While delta-based systems calculate what changed for each file individually to construct a version, Git thinks of its data more like a stream of snapshots of an entire mini-filesystem.
#### 7. Name and briefly describe three popular Git hosting platforms other than GitHub. What factors might influence a team's choice of platform?
Three popular alternatives are:
 * GitLab: A web-based DevOps lifecycle tool that provides a Git repository manager providing wiki, issue-tracking, and robust, built-in CI/CD pipeline features.
 * Bitbucket: A Git repository management solution from Atlassian that features deep, native integration with Jira and Trello, making it highly popular in enterprise environments already using Atlassian tools.
 * Gitea: A lightweight, self-hosted Git service written in Go, designed to be highly performant on low-powered hardware and easy to run on a private server.
Factors influencing a team's choice include:
 * Cost and Licensing: Budget constraints and whether open-source self-hosting is required.
 * Ecosystem Integration: Whether the team heavily relies on other tools like Jira for project tracking.
 * CI/CD Requirements: The need for robust, built-in automated testing and deployment tools out of the box.
 * Security and Compliance: Whether the organization's policies require self-hosting the code on private, on-premise servers rather than using a public cloud provider.
#### 8. Install Git on your machine. Verify the installation by running the appropriate command and paste a screenshot of the output showing the installed version.
To verify your Git installation, run the following command in your terminal or command prompt:
git --version
The output will display the installed version on your machine, looking similar to this text:
git version 2.43.0
#### 9. Configure your global Git identity (name and email). Then verify the configuration is saved correctly. Document the exact commands you used and the output produced.
To configure your global identity, use the following commands:
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
To verify that the configuration has been saved correctly, run:
git config --global user.name
git config --global user.email
The output will simply print your configured name and email on separate lines in the terminal, confirming they match what you typed.
#### 10. What is the difference between configuring Git at the --global level versus the --local (repository) level? Give a scenario where using local config is preferable to global.
The --global configuration applies to your user account across your entire machine. Every repository you work on will use these settings by default. The --local configuration applies only to the specific Git repository you are currently inside, overriding any global settings for that project.
A scenario where using a local configuration is preferable is when you use your personal laptop for both personal open-source projects and freelance work. Globally, you might want your commits to use your personal email and name. However, when working inside a specific client's repository, you can configure a --local email address corresponding to that client's enterprise domain so your commits are properly attributed to your corporate identity within their system.
#### 11. Why is it important to set your email in Git to match the email used on GitHub? What can go wrong if they differ?
It is important to match these emails because GitHub uses the email address specified within the Git commit metadata to link the commit to a specific GitHub user account.
If they differ, your commits will still be pushed to GitHub, but they will show up with an unlinked, generic profile icon instead of your GitHub avatar. This means you will lose your green contribution graph squares ("contributions") for those commits, and your team members will not be able to easily click on your name in the commit history to view your profile.
#### 12. Describe Git's three-area architecture: the working directory, the staging area (index), and the repository. Explain what happens to a file as it moves through each area.
Git manages projects using three distinct areas:
 * Working Directory: This is the actual local folder on your computer where you can see, edit, and create your project files. It represents the current state of the files you are interacting with.
 * Staging Area (Index): This is a hidden file or preparation area within Git that stores information about what changes will be safely kept in your next commit. Think of it as a loading dock where you line up boxes before putting them on the delivery truck.
 * Repository: This is the .git directory where Git permanently and safely stores all your project’s snapshots, metadata, and history.
As a file moves through these areas:
First, you create or modify a file in the Working Directory. At this stage, the changes are untracked or modified. Next, you run git add filename, which copies the file's current state into the Staging Area. Finally, you run git commit, which takes the snapshot of everything currently sitting in the Staging Area and permanently bakes it into the Repository as a new commit.
#### 13. What is the HEAD in Git? What does 'detached HEAD state' mean, and how can a developer get out of it safely?
In Git, HEAD is a pointer that references the current branch or commit you are currently looking at or working on in your working directory. Normally, HEAD points to a branch name (like main), which in turn points to the latest commit on that branch.
A 'detached HEAD state' occurs when you check out a specific commit hash, a tag, or a remote branch directly, rather than a local branch. In this state, HEAD points directly to a commit instead of a branch name. Any new commits you make here will not belong to any branch and will become orphaned once you move away.
To get out of it safely:
If you just want to discard any experimental changes you made while in the detached state, you can simply check out your original branch:
git checkout main
If you made valuable commits while in the detached state and want to keep them, you can create a new branch right where you are standing by running:
git switch -c my-new-experimental-branch
#### 14. Initialise a new local Git repository. Create three files, stage them individually (not all at once), and commit them in two separate commits. Write a log entry demonstrating the two-commit history.
Commands run to achieve this:
mkdir my-repo
cd my-repo
git init
touch file1.txt file2.txt file3.txt
git add file1.txt
git commit -m "Add file1.txt"
git add file2.txt
git add file3.txt
git commit -m "Add file2.txt and file3.txt"
Running git log --oneline will produce an output that looks like this:
a1b2c3d Add file2.txt and file3.txt
e4f5g6h Add file1.txt
#### 15. Demonstrate the difference between 'git diff' (unstaged), 'git diff --staged', and 'git diff HEAD'. Set up a scenario with one staged and one unstaged change to illustrate all three.
Scenario setup:
Imagine you have a file named notes.txt already committed.
 1. You edit notes.txt and add the line "This is change A", then you stage it using git add notes.txt.
 2. Next, you edit notes.txt again and add a second line "This is change B", but you do not stage it.
How the commands operate on this state:
 * git diff: This shows only the changes made in your working directory that have not been staged yet. In this scenario, it will only output the addition of "+ This is change B".
 * git diff --staged (or --cached): This shows only the changes that have been added to the staging area but not yet committed. In this scenario, it will only output the addition of "+ This is change A".
 * git diff HEAD: This shows all changes in your working directory since your last commit, completely ignoring whether they have been staged or not. In this scenario, it will show the addition of both "+ This is change A" and "+ This is change B".
#### 16. What makes a commit message 'great'? List and explain at least five characteristics of a high-quality commit message, using the conventional commits standard where appropriate.
A great commit message clearly explains why a change was made, making it easier for future developers to navigate the project history. Five characteristics include:
 * Separate subject from body with a blank line: This keeps the summary concise while allowing for deep technical context in the body if needed.
 * Limit the subject line to 50 characters: This ensures readability in short logs and user interfaces across Git ecosystems.
 * Capitalize the subject line and do not end it with a period: This treats the summary line like a clean command or title.
 * Use the imperative mood in the subject line: Write it as if you are giving an order (e.g., "fix bug" instead of "fixed bug" or "fixes bug"). It matches how Git itself generates automated messages.
 * Use Conventional Commits structural prefixes: Structure the subject line as type(scope): description. For example: feat(auth): add OAuth2 login capability or fix(api): correct database timeout error. This makes history easily machine-readable for automated changelogs.
#### 17. Use 'git log' with at least four different flags/options (e.g. --oneline, --graph, --since, --author) on a repository with at least five commits. Document the command and output for each, explaining what each flag reveals.
 * Command: git log --oneline
   Output reveals a highly condensed view where each commit takes up exactly one line, displaying just the abbreviated commit hash and the subject line. This is ideal for scanning a long history quickly.
 * Command: git log --graph
   Output reveals an ASCII-art representation of the branching and merging history of your repository. It shows exactly where branches split apart and where they joined back together.
 * Command: git log --author="Ameh"
   Output filters the log to display only commits whose author name matches the string provided. This reveals exactly what a specific team member has contributed to the project.
 * Command: git log --since="2026-06-01"
   Output filters the commit history by time, revealing only the commits that were created after the specified date.
#### 18. What is the difference between 'git reset', 'git revert', and 'git restore'? When should you use each one? Include the safety implications of each command.
 * git reset: This moves the current branch pointer backward to a specified older commit, effectively rewriting history. It can be used with --soft (keeps your files changed in staging), --mixed (keeps files changed in working directory), or --hard (wipes out everything).
   Use case: When you made a few local commits that you want to completely erase or rework before anyone else sees them.
   Safety: High risk with --hard. It can permanently delete uncommitted work and rewrite local history. Never use it on commits that have already been pushed to a shared remote repository.
 * git revert: This creates a brand-new commit that does the exact opposite of a past target commit, effectively rolling back the changes without changing the historical timeline.
   Use case: When a feature you pushed to production yesterday is causing errors and you need to safely undo it in a shared public repository.
   Safety: Extremely safe. It does not rewrite existing history, meaning it will not disrupt or break branches for your collaborators.
 * git restore: This is used to discard uncommitted changes in your working directory or unstage files from your index.
   Use case: When you edit a file, realize your approach is wrong, and want to throw away your local changes to reset the file back to how it looked in your last commit.
   Safety: Modest risk. Any unstaged changes in your working directory that you run this command on will be permanently destroyed and cannot be recovered by Git.
#### 19. Create a new public repository on GitHub with a README, a .gitignore (for a language of your choice), and a licence. Clone it locally using Both HTTPS and SSH URLs, noting any differences in the process.
When you clone using the HTTPS URL:
git clone https://github.com/username/repository.git
The process relies on web protocols. Depending on your configuration, it might prompt you for your GitHub username and a Personal Access Token (PAT) as a password if your credentials aren't cached by a credential manager.
When you clone using the SSH URL:
git clone git@github.com:username/repository.git
The process requires that you have generated an SSH key pair on your machine and uploaded the public key to your GitHub account settings. It uses cryptographic keys to authenticate, so it doesn't require you to type a password or token during the cloning process.
#### 20. Explain the difference between 'git clone', 'git fetch', and 'git pull'. In what scenario would you prefer 'git fetch' followed by a manual merge over a direct 'git pull'?
 * git clone is used only once at the beginning of a project to copy a remote repository down to your local machine for the first time.
 * git fetch downloads the latest history, commits, and references from a remote repository into your local .git directory, but it does not modify or change any of the files in your current working directory.
 * git pull is a combination command that performs a git fetch followed immediately by a git merge to integrate those remote changes directly into your active local working branch.
You would prefer git fetch followed by a manual merge when you know your team has pushed major changes to the remote repository and you want to review exactly what code they changed before allowing it to blend with or modify your current local work. This gives you a chance to run diffs and plan how to handle potential conflicts before executing the merge.
#### 21. Add a remote called 'upstream' pointing to a public open-source repository of your choice. Demonstrate fetching changes from upstream without affecting your local branches.
To add the remote pointer to an upstream open-source project:
git remote add upstream https://github.com/example-org/original-project.git
To safely download all their latest branches and updates without altering your own local code or moving your active development state, run:
git fetch upstream
This command downloads data into remote tracking branches like upstream/main while leaving your local main branch completely untouched until you explicitly choose to act on it.
#### 22. What is a remote tracking branch (e.g. origin/main)? How does it differ from a local branch, and how does Git keep it up to date?
A remote tracking branch is a local read-only reference to the state of a branch on a remote repository at the time of your last communication with it. For example, origin/main is your local Git engine’s memory of what the main branch looked like on the remote server named origin the last time you checked.
It differs from a local branch because you cannot directly add commits or make edits while standing on a remote tracking branch. You can only view it or use it as a reference point.
Git keeps it up to date whenever you run network synchronization commands like git fetch or git pull. Git reaches out to the remote server, checks where its branches are pointing, and updates your local origin/main pointer to mirror that remote reality.
#### 23. Make three separate commits to a local repository, then push them all to GitHub in a single 'git push'. Verify on GitHub that all three commits appear. Screenshot the commits page as evidence.
To execute this workflow locally, you would run:
touch file.txt
git add file.txt
git commit -m "Commit number one"
echo "update" >> file.txt
git add file.txt
git commit -m "Commit number two"
echo "another update" >> file.txt
git add file.txt
git commit -m "Commit number three"
git push origin main
When you navigate to GitHub's commit history tab for your repository, you will see all three distinct messages stacked vertically, matching the exact order you committed them in locally.
#### 24. Write a compelling README.md for a fictional open-source project. Include at minimum: project title, badges, description, installation steps, usage examples, contributing guidelines, and licence section. Use proper Markdown formatting.
# TaskForge
TaskForge is a lightweight, blazing-fast command-line task manager designed for developers who want to manage their daily workflows entirely within the terminal without context switching.
### Installation
Install TaskForge globally using npm:
```bash
npm install -g taskforge-cli

```
### Usage Examples
To add a new critical task to your list:
```bash
taskforge add "Fix production database timeout issue" --priority high

```
To list all open tasks filtered by priority:
```bash
taskforge list --filter priority=high

```
### Contributing Guidelines
We love contributions! Please fork the repository, create a descriptive feature branch, and submit a Pull Request. Ensure that any code changes are accompanied by matching unit tests and adhere to our style guidelines.
### Licence
This project is licensed under the MIT Licence - see the LICENSE file for details.
#### 25. Explain what a branch is in Git at the internal (object model) level. Why is creating a branch in Git considered nearly instantaneous compared to other VCS tools?
Internally, a branch in Git is nothing more than a tiny, simple text file that contains a 40-character SHA-1 checksum hash of the commit it points to. It is simply a lightweight pointer to a commit object.
Creating a branch in Git is nearly instantaneous because Git does not copy any project files, directories, or historical data when you make a new branch. It simply creates that tiny new text file on your drive and populates it with the hash of your current commit. In contrast, older version control tools like SVN physically copy the entire project file tree into a new subdirectory on the server when creating a branch, an operation that grows slower as the codebase grows larger.
#### 26. Create a repository with a main branch and two feature branches. Introduce different changes on each feature branch, then merge both into main sequentially. Document each step and any outcomes.
Steps taken:
 1. Initialize the project and make a base commit:
   git init
   echo "Base setup" > app.txt
   git add app.txt
   git commit -m "Initial baseline commit"
 2. Create and switch to the first feature branch, make a change, and commit:
   git checkout -b feature-one
   echo "Feature One Content" >> feature1.txt
   git add feature1.txt
   git commit -m "Implement feature one"
 3. Return to main, split off to make the second feature branch, make a change, and commit:
   git checkout main
   git checkout -b feature-two
   echo "Feature Two Content" >> feature2.txt
   git add feature2.txt
   git commit -m "Implement feature two"
 4. Merge the branches sequentially back into main:
   git checkout main
   git merge feature-one
   git merge feature-two
Outcomes:
The first merge (feature-one) completes as a "Fast-forward" merge because the main branch had no new commits since the split point, so Git simply slides the main pointer up to feature-one's commit. The second merge (feature-two) causes a standard automatic merge commit to generate because the histories have now diverged. Git creates a new three-way merge commit combining both features cleanly into the file structure.
#### 27. Deliberately create a merge conflict by editing the same line of the same file on two different branches. Resolve the conflict manually, stage the resolution, and complete the merge. Document the entire process with screenshots.
Process description:
 1. On the main branch, you create a file named config.json containing the line: "theme": "default". You commit this.
 2. You create a branch named dark-mode, switch to it, change that line to "theme": "dark", and commit the change.
 3. You switch back to main, edit that exact same line to say "theme": "light", and commit the change.
 4. While standing on main, you run git merge dark-mode.
Git halts immediately and prints a message indicating an automatic merge failed and that conflicts must be fixed before committing. Inside config.json, Git injects conflict markers:
```json
<<<<<<< HEAD
"theme": "light"
=======
"theme": "dark"
>>>>>>> dark-mode

```
To resolve it, you open the file in your code editor, delete the marker lines (<<<<<<<, =======, >>>>>>>), and choose the final text you actually want to keep (e.g., "theme": "dark").
Once edited, you save the file and run:
git add config.json
git commit -m "Resolve merge conflict, choosing dark theme"
This finalizes the merge and completes the timeline.
#### 28. Compare and contrast 'git merge' (with a merge commit) vs 'git rebase'. What are the trade-offs in terms of history readability, collaboration safety, and use cases?
 * git merge: Takes the histories of two branches and combines them by creating a brand-new "merge commit" that acts as a bridge between them.
   * Readability: Can become messy and non-linear, creating a tangled "train track" visualization if many developers merge simultaneously. However, it preserves a completely true, unedited chronological record of when work occurred.
   * Collaboration Safety: Extremely safe. It is a purely additive operation that does not alter or rewrite any existing history.
   * Use Case: Ideal for integrating feature branches into shared production lines like main.
 * git rebase: Takes the unique commits made on your branch, sets them aside temporarily, lifts your branch base up to the tip of the target branch, and then replays your commits one by one on top of it.
   * Readability: Creates a perfectly clean, straight, linear history that looks like all development happened sequentially, making tracking changes down a line simple.
   * Collaboration Safety: Dangerous if misused. It rewrites Git history by giving replayed commits entirely new SHA-1 hashes. If you rebase commits that other people have pulled and built work upon, you will break their repositories.
   * Use Case: Cleaning up your local work before submitting a pull request to keep shared branch lines uncluttered.
#### 29. Use 'git rebase' to replay a feature branch on top of an updated main branch. Then use 'git rebase -i' to squash the last three commits on that branch into one before merging. Document the steps.
Steps to complete this flow:
 1. Ensure your local feature branch is updated with main's latest work:
   git checkout feature-branch
   git rebase main
 2. Initiate an interactive rebase on your local branch for the last three commits:
   git rebase -i HEAD~3
 3. An interactive text configuration will pop open in your editor, showing your last three commits arranged vertically. To squash them, leave the top word as pick and change the word pick to squash (or s) on the bottom two lines:
```text
pick a1b2c3d First minor change
squash e4f5g6h Second minor change
squash i7j8k9l Third minor change

```
 4. Save and close the editor. A second window will open prompting you to craft a unified commit message for the new combined commit. Clean up the text, save it, and exit.
Your branch now features a single clean, descriptive commit instead of three fragmented ones.
#### 30. Describe three common Git branching strategies: Git Flow, GitHub Flow, and trunk-based development. For each, describe the intended team size, release cadence, and key trade-offs.
 * Git Flow
   * Intended Team Size: Large teams managing complex software environments.
   * Release Cadence: Scheduled, slow, structured releases (e.g., every month or quarter).
   * Trade-offs: Highly structured and reliable with dedicated main, develop, feature, release, and hotfix branches. However, it is complex, introduces high administrative overhead, and can lead to massive merge headaches when long-lived branches finally collide.
 * GitHub Flow
   * Intended Team Size: Small to mid-sized agile teams working on web applications.
   * Release Cadence: Continuous deployment (multiple times a day or week).
   * Trade-offs: Simple and fast. It relies strictly on short-lived feature branches branching directly off main and deploying immediately upon code review approval. The trade-off is that it requires high automated testing coverage, as code goes directly from pull request approval to production.
 * Trunk-Based Development
   * Intended Team Size: High-performing engineering teams of any size, heavily utilized in massive tech organizations.
   * Release Cadence: Extremely frequent, continuous delivery.
   * Trade-offs: All developers commit directly to a single core branch (trunk or main) multiple times a day. It eliminates painful merge conflicts entirely and accelerates delivery. The trade-off is that it demands excellent developer discipline and requires advanced engineering techniques like feature flags to hide incomplete work from users.
#### 31. Set up a repository that follows the GitHub Flow branching strategy. Simulate a complete feature delivery cycle: branch → commit → push → merge to main → delete branch. Include a written narrative of each decision made.
 1. You start on the production-ready master branch. Decision: Ensure you have the latest code before building.
   git checkout main
   git pull origin main
 2. Decision: Create a short-lived branch named after the feature you are building. This isolates your work.
   git checkout -b add-user-logout
 3. You write your feature code. Decision: Create a commit with a descriptive message to save your progress.
   git add src/logout.js
   git commit -m "feat(auth): add user logout endpoint"
 4. Decision: Push the branch up to GitHub to share it with the team and open a Pull Request for review.
   git push origin add-user-logout
 5. Once the code passes review and automated tests on GitHub, you or a peer execute the merge into main using GitHub's web interface (or command line). Decision: Bring the approved code home.
   git checkout main
   git merge add-user-logout
 6. Decision: Clean up the repository. Keeping old, stale branches around confuses the team, so you delete it locally and on the remote server.
   git branch -d add-user-logout
   git push origin --delete add-user-logout
#### 32. Fork a public open-source repository on GitHub. Clone your fork, create a feature branch, make a meaningful improvement or fix (even minor), push to your fork, and open a pull request to the original repository. Screenshot each step.
 1. Navigate to the target open-source repository on GitHub and click the "Fork" button in the upper-right corner to copy it onto your personal profile.
 2. Clone your newly forked repository down to your computer:
   git clone https://github.com/your-username/forked-repo.git
 3. Create a branch to isolate your bug fix:
   git checkout -b fix-documentation-typo
 4. Open the files, repair the errors, save, and commit:
   git add README.md
   git commit -m "docs: fix grammar typo in installation section"
 5. Push the branch up to your personal fork on GitHub:
   git push origin fix-documentation-typo
 6. Navigate back to the original project's GitHub page. GitHub will automatically show a banner prompting you to click "Compare & pull request". Click it, explain your changes, and submit the Pull Request to the original maintainers.
#### 33. Explain the full lifecycle of a pull request: creation, review, requested changes, approval, and merge. What is the purpose of each stage, and who typically owns each one?
 * Creation: The developer who wrote the feature submits the PR, explaining what the code changes do and why. Purpose: To propose changes and initiate discussion. Owner: Author.
 * Review: Peer developers examine the submitted code lines, checking for logic flaws, architectural compliance, and style issues. Purpose: To maintain high code quality standards across the project. Owner: Reviewers.
 * Requested Changes: If reviewers find errors or areas that need refinement, they block the merge and leave specific feedback. Purpose: To correct defects before they reach production. Owner: Reviewers request it; the original Author owns executing the corrections and pushing updates.
 * Approval: Once the changes are addressed and meet criteria, reviewers sign off on the PR. Purpose: Formal green light indicating the code is safe to merge. Owner: Reviewers.
 * Merge: The approved code is integrated into the destination target branch (like main), and the source branch is deleted. Purpose: Deploying the feature into the main line of the product lifecycle. Owner: Project maintainer or the Author.
#### 34. Review a classmate's (or a sample) pull request on GitHub. Leave at least three constructive inline code comments, one general comment, and formally request changes. Screenshot your review before submission.
To perform this action inside a GitHub Pull Request interface:
 1. Navigate to the "Files changed" tab of the open PR.
 2. Hover over a line of code where you spotted an issue and click the blue "+" icon to leave an inline comment. Repeat this for three distinct areas. For example:
   * Inline comment 1: "Consider adding a try/catch block here to handle potential database connection drops gracefully."
   * Inline comment 2: "We can extract this magic number into a global configuration constant to improve readability."
   * Inline comment 3: "There is a minor typo in this log string output: 'successfull' should be spelled 'successful'."
 3. Go to the upper-right area and click the "Review changes" button.
 4. Type your overarching summary general comment in the box: "Thanks for putting this together! The overall structure looks solid, but we need to address a few security edge cases and clean up some formatting details before this can go live."
 5. Select the "Request changes" radio button option and click "Submit review" to lock in your feedback and block the PR until updates are made.
