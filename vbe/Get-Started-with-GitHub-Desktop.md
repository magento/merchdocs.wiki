## Contents

Step 1: [Start with the right tools](#step-1-start-with-the-right-tools)<br />
Step 2: [Create a fork](#step-2-create-a-fork)<br />
Step 3: [Clone the repository](#step-3-clone-the-repository)<br />
Step 4: [Create a branch](#step-4-create-a-branch)<br />
Step 5: [Explore the workspace](#step-5-explore-the-workspace)<br />
Step 6: [Find inline spaces](#step-6-find-inline-spaces)<br />
Step 7: [Install Ruby](#step-7-install-ruby)<br />
Step 8: [Generate a preview](#step-8-generate-a-preview)<br />

## Tutorial

### Step 1: Start with the right tools 

1. Read the [guidelines](https://github.com/magento/merchdocs/blob/master/.github/CONTRIBUTING.md#get-started) for Magento contributors.

1. Before you begin, download and install the following software:
 
   * [GitHub Desktop](https://desktop.github.com/)
   * [Visual Studio Code](https://code.visualstudio.com/download))
   * [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) (optional)

1. If necessary, open a [GitHub](https://github.com/) account.

1. The GitHub repository is public and read access is available to everyone. To request read/write access, do one of the following:

   * Create a ticket in the [Jira DOC project](https://jira.corp.magento.com/projects/DOC/issues/DOC-199?filter=allopenissues) and request read/write access to the `merchdocs` GitHub repository.

   * If you need help, contact one of our documentation managers on Slack or by email:

      @tilling	[Leslie Tilling](tilling@adobe.com) - Manager, Technical Writing

      @jmattew	[Jeff  Matthews](jmatthew@adobe.com) - Manager, Technical Writing

1. Sign in to your GitHub account and open the `merchdocs` repository.

### Step 2: Create a fork

As an external contributor, you need to fork the `merchdocs` repository under your GitHub account. A fork is a remote-to-remote copy of the repository that resides on GitHub. To learn more, see [Forking Projects](https://guides.github.com/activities/forking/).

1. In the upper-right corner, click **Fork**.

   [[/vbe/images/gh-fork.png]]
   _Fork GitHub repository_

1. When asked where to fork the `mechdocs` repository, click the name of your personal GitHub account or organization.

1. Wait a few moments for the fork to be created. 

   The upper-left corner of the page shows the path to your fork from your account and that it was forked from `magento/merchdocs`.
 
### Step 3: Clone the repository

From your fork, the `merchdocs` repository points to the `master` branch, which contains content that is currently in production. In this step, you will create an exact copy of the 'merchdocs' repository to your local computer.
 
1. To clone the `merchdocs` repository, click the green **Code** button. Then click **Open with GitHub Desktop**.

1. When prompted to confirm, click **Open GitHub Desktop app**. It might take a few minutes to clone the repository.

   [[/vbe/images/gh-clone-open-with-ghd.png]]
   _Clone merchdocs repository_

1. On the GitHub Desktop main menu, go to **Repository** > **Repository Settings**.

1. In the left panel, choose **Fork Behavior**.

1. Verify that your fork is set to **contribute to the parent repository**.

 [[/vbe/images/ghd-fork-behavior.png]]
   _Fork behavior_
 
1. Click **Save**.

### Step 4: Create a branch

Rather than risk working in the master branch, your routine work will always take place in a separate branch that is usually based on the master branch. However, if your updates are scheduled to go live as part of a specific release, your working branch will be based on the release development branch rather than master.  For example, the 2.4.x-develop branch contains updates to be merged with the master branch at the time of release.
 
As a best practice, your work should be associated with an issue in the Jira DOC or GitHub project. The issue might be a request to document a new feature, process or UI change, to clarify instructions or correct an error. Usually a separate branch is created for each issue.  When you create a working branch for an issue, include the issue number in the branch name for reference. After your updates pass review, they are merged into the master branch and published, and your temporary working branch deleted.

1. In the header of GitHub Desktop, click **Current Branch**. Then in the menu, click **New Branch**.

    [[/vbe/images/ghd-new-branch.png]]
   _New branch_ 

1. Name the branch `my-branch`.  Accept the default option to base the branch on master and click **Create Branch**.

1. When you return to GitHub Desktop, look for the fork and branch icons in the header just before the _Current Repository_ and _Current Branch_.

1. To open your branch in the editor, do one of the following:

   * Click **Open in Visual Studio Code**.
   * Go to **Repository** > **Open in Visual Studio Code**.

    [[/vbe/images/ghd-open-in-vsc.png]]
   _Open in Visual Studio Code_

### Step 5: Explore the workspace

Although GitHub Desktop and Visual Studio Code are separate applications, they are easy to use together. The Visual Studio Code workspace has three main panes:

* The Explorer pane on the left shows a directory listing of your local branch.
* The Editor pane is where most of your work takes place.
* The Terminal pane provides access to the command line.

For now, we’ll focus on the Explorer and Editor panes. To learn more about Visual Studio Code, see the VS Code [introductory videos](https://code.visualstudio.com/docs/getstarted/introvideos) and user guide.

 [[/vbe/images/vsc-workspace.png]]
_VS Code workspace_

1. If the Terminal pane isn’t visible, choose **Terminal** > **New Terminal** in the main menu at the top of the browser window. If you want to adjust the size of the pane, drag the top border into position.

1. To close the Terminal pane, click the **X** in the upper-left corner of the pane.

1. If there is a Welcome message, click the **X** in the tab at the top of the page. If there are any other open tabs, close them as well.
 
**Find your project files**

The `src` folder contains documentation source files written in the [Markdown](https://kramdown.gettalong.org/syntax.html) (.md) language, and data files (.yml) that control the navigation.

1. In the Explorer pane, scroll up to the top of the `MERCHDOCS` directory and find the `src` folder.

1. In the `src` folder, scroll down and open the `marketing/dotdigital` folder.

   The `dotdigital` folder contains the markdown (.md) and image (.png) files for the _dotdigital Engagement Cloud_ section of the user guide.

1. In the Explorer pane, click `engagement-cloud.md` to open the file in the editor. Then, find the following elements:

   * Title
   * Opening paragraph
   * Bulleted list
   * Heading
   * Links
   
   [[/vbe/images/vsc-eng-cloud.png]] 
   _engagement-cloud.md_

1. Open the published version of the [dotdigital Engagement Cloud](https://docs.magento.com/user-guide/marketing/dotdigital/engagement-cloud.html) topic in a browser, and find the same elements on the web page.

   [[/vbe/images/eng-cloud.png]]
    _dotdigital Engagement Cloud_

1. Notice the differences and similarities between the path to the Markdown file in the repository and the published web page:

   Path to Markdown file:
   `merchdocs/src/marketing/dotdigital/engagement-cloud.md`
   
   Path to published web page:
   `https://docs.magento.com/user-guide/marketing/dotdigital/engagement-cloud.html`
 
1. Return to **Visual Studio Code*** and find the following elements in the Markdown file:

   * Lines 1-5 - [Metadata](https://devdocs.magento.com/contributor-guide/templates/basic_template.html#metadata-parameters)
   * Line 7 - Opening paragraph
   * Lines 9-15 - Bulleted list with links
   * Line 17 - Level 2 heading
   * Lines 19-41 - Styled bulleted list
   * Lines 43-48 - Invisible reference links

**Using the Preview Pane**

1. Find the thumbnail in the upper-right corner that shows the current view of the file.

   [[/vbe/images/vsc-preview-icon.png]]
   _Preview thumbnail and icon_

1. In the header, click the **Preview** icon to split the editor into two different views.

   The Preview pane gives you a general idea how the page looks but supports only basic Markdown syntax. The preview is read only, so the text in that pane cannot be edited.  You will learn how to generate a full preview in Part 2 of this tutorial.

   [[/vbe/images/vsc-preview-pane.png]]
    _Split-screen preview_

1. To close the preview pane, click once in the pane and click the **X** in the tab.

### Step 6: Find inline spaces

One of the first things you will learn as you work with Markdown is that extra inline spaces are not allowed. Here’s an easy way to find all the spaces in the current document.

1. In the **Edit** menu, click **Find**.

   A Find box opens just below the tabs at the top of the edit pane.

1. Enter a blank space in the Find box to highlight all spaces in the file.

1. Make any corrections necessary.

You’ll find out soon enough if you have a tendency to type extra spaces. Common places to check are the end of a line after a period, and at the beginning of a blank line.

Although this published topic does not have any extra spaces, even one extra space would have thrown an error. Fortunately, most error messages describe the problem and include the line number where the error was encountered.

[[/vbe/images/vsc-inline-spaces.png]]
 _Find spaces_

### Step 7: Install Ruby

Our documentation project uses an open-source static site generator called [Jekyll](https://jekyllrb.com/), which is a Ruby application that can be managed from the command line. 

Many of our required documentation tasks are encapsulated into commands that make it easy to perform housekeeping functions, such as optimize images, verify coding standards, generate a preview, and more. To ensure that you always have an up-to-date version of Ruby, we recommend that you use a Ruby Version Manager such as [rvm](https://rvm.io/).
 
Do the following to see if Ruby is currently installed on your system:

1. In the main menu under Terminal, click New Terminal.

   A new terminal pane opens below the editor.

1. Before going any further, enter the following command in the terminal to verify that you have the correct version of Ruby installed:
   ```
   ruby --version 
   ```
### Step 8: Generate a preview

1. Enter the following command and press **Return**.
   ```
   rake preview
   ```
1. Wait a few minutes for the script to run and build the set of documentation from your local branch. If the process completes successfully, the Magento 2.4 User Guide appears in a new browser tab.

   You can use this preview to proofread your updates before submitting your work for review.

   [[/vbe/images/user-guide-landing.png]]
   _User Guide preview

**Congratulations!**<br /> 
**One down, three to go!**<br />
[[/vbe/images/award.png]]
