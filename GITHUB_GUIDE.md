# GitHub Upload Guide

Since Git is not currently recognized on your system, you will need to install it first. Follow these steps to put your project on GitHub.

## Step 1: Install Git
1.  Download Git from [git-scm.com](https://git-scm.com/downloads).
2.  Run the installer. **Important:** During installation, ensure you select the option to **"Add to PATH"** so you can run git commands from your terminal.
3.  After installation, restart your terminal (VS Code users may need to restart VS Code).
4.  Verify installation by running:
    ```bash
    git --version
    ```

## Step 2: Configure Git (First Time Only)
If this is your first time using Git, set your username and email:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Step 3: Initialize the Repository
Run the following commands in the root folder of your project (`e:\web technologies`):

1.  **Initialize Git:**
    ```bash
    git init
    ```

2.  **Add Files:**
    (We have already created a `.gitignore` file for you to exclude unnecessary files like `node_modules` and `.env`)
    ```bash
    git add .
    ```

3.  **Commit Files:**
    ```bash
    git commit -m "Initial commit of CDS Event Management System"
    ```

## Step 4: Create a Repository on GitHub
1.  Go to [github.com](https://github.com/) and log in.
2.  Click the **+** icon in the top-right corner and select **New repository**.
3.  Enter a name (e.g., `cds-event-management`).
4.  Choose **Public** or **Private**.
5.  **Do not** check "Initialize this repository with a README" (since you already have code locally).
6.  Click **Create repository**.

## Step 5: Connect and Push
Once the repository is created, GitHub will show you a page with commands. Look for the section **"…or push an existing repository from the command line"**.

Copy and run those commands. They will look something like this:

```bash
git remote add origin https://github.com/YOUR_USERNAME/cds-event-management.git
git branch -M main
git push -u origin main
```

## Step 6: Get the Link
After the push completes successfully:
1.  Refresh your browser page on GitHub.
2.  You will see your code listed.
3.  The URL in your browser's address bar is your project link!
    (e.g., `https://github.com/YOUR_USERNAME/cds-event-management`)
