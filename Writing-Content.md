You have a two basic options for writing and submitting content to MerchDocs:

- [Write in Github](#write-in-github): Fast and easy edits through the GitHub website. Write, commit, and branch all through a single page!
- [Write like a Developer](#write-like-a-developer): Clone and write using an editor on your local computer.

We also provide guides to help you write:

- [Writing guidelines](#writing-guidelines): Tips and guides to writing for merchant docs.
- [Writing styles and markdown](#writing-styles-and-markdown): Quick and easy guide for using markdown code.

## User Guide versions

Our merchdocs repository currently supports two user guide versions: 2.4 (current) and 2.3

Our default (master) branch is used to publish the most current guide (2.4). If you need to make changes to our 2.3 guide, you must branch from the 2.3-production branch and submit your PR there.

## Write in GitHub

If you are new to contribution and not used to working in a text editor, you can contribute directly in GitHub!

[[/images/fork-github.png]]

1. In your GitHub MerchDocs fork, locate a documentation file you want to edit. 

   You can search in **Find file**, or browse to a file in the `src` folder. All content is located here.

    [[/images/fork-src.png]]

1. Click the edit icon.

    [[/images/fork-edit.png]]

1. Add, edit, and update content in the file.

1. When the changes are complete, scroll down and enter a [meaningful commit message](https://github.com/magento/merchdocs/wiki/Branches-to-PRs#commit-messages).

1. Select **Create a new branch...** and enter a name for the branch.

1. Click **Commit file change**.

    [[/images/fork-branch.png]]

[[/images/info.png]] When ready to submit a pull request (PR), see [Submit a pull request](https://github.com/magento/merchdocs/wiki/Branches-to-PRs#Submit-a-pull-request).

## Write like a Developer

If you have experience with text editors or have a local developer environment, you can branch and write using Git. For detailed information, see [Branches to PRs](https://github.com/magento/merchdocs/wiki/Branches-to-PRs).

[[/images/merchdoc-pr.png]]

1. Clone the forked repo to your local computer.

1. Create a new branch.

   For changes to our 2.4 guide, branch from master. For change to our 2.3 guide, branch from 2.3-production.

   Use a name that best describes the work, or references a GitHub issue number.

1. Write content in the .md source files.

1. Commit updates to the branch with meaningful commit messages.

1. Push your branch to your fork to save work.

1. When ready, create a PR to contribute your code to Magento!

For your very first PR, you will be asked to sign the [Adobe Contributor Agreement](https://opensource.adobe.com/cla.html).

### Text editors and IDEs

If looking for a text editor, we recommend:

- [Visual Studio Code](https://code.visualstudio.com/)
- [PHPStorm](https://www.jetbrains.com/phpstorm/)
- [Atom](https://atom.io/)
- [Sublime](https://www.sublimetext.com/)

Add markdown extensions and plugins to help with formatting and previews as you type. For Visual Studio Code, we recommend the following extensions for real-time previews and more:

- Markdown
- Markdown All in One
- Markdownlinter 
- GitLens
- GitHub Pull Requests
- Git Project Manager

[Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown) documents markdown extensions, edits, and previews.

## Writing guidelines

- Write content using Markdown, a simple way to format content.
- Focus your efforts on providing useful information for your fellow Magento developers and community members. For example, consider providing or revising code samples, important notes, and clarifying vague or ambiguous content.
- Define the goal of your topic. What exactly do you want to teach the reader?
- For new topics, add a title that reflects the content.
- Keep your sentences concise. Separate conceptual information from procedural steps.
- Remember to write in present tense, use the second person, and use active voice (not passive). For example, _"The log captures commands, output..."_.
- Do not make global find-and-replace changes without first creating an issue and discussing it with us. Global changes can have unintended consequences.
- Combine multiple small changes (such as minor editorial and technical changes) into a single pull request. This helps us efficiently and effectively facilitate your contribution.

## Writing styles and markdown

The following sections provide simple formats for content. For additional formats, see markdown guides like [Markdown Guide](https://www.markdownguide.org/). 

For an example of documentation using multiple Markdown formats, see the following: Managing Sources in [HTML](https://docs.magento.com/user-guide/catalog/inventory-sources.html) and [source code](https://github.com/magento/merchdocs/master/src/catalog/inventory-sources.md).

[[/images/markdown-example.png]]

### Create a new page

There are two basic things to do when you want to add a new page. The first is to create the markdown file that contains the content for your page. The second is to add the page to the site navigation so that users will find it alongside related information.

Our content files are organized within a series of folders (directories) that group them by subject area. Before you create a new content file, you should figure out where in belongs in the file structure. The easiest way to do that is to review the User Guide site and decide where it best fits within the existing content organization. When you find that spot, you can look at a neighboring page to determine where that source file is located and create your new markdown file in the same directory.

Each major section of the guide is defined by a .yml file located in the src/_data directory. These files are used to define the structure and navigation, where each one maps to a section of the guide as you see it displayed in the left navigation. If you would rather not work with these files to add your page to the structure, just request assistance in your PR and one of our Doc Team members will help you out and add the correct navigation link for your page.

### Front matter

Every file begins with front matter or metadata for your content. This information includes:

```
---
title: Title of the page
---
```

The title displays as the title of the page.

[[/images/markdown-title.png]]

### Paragraphs 

As you start writing content, it automatically generates along the left side (or margin). To create a paragraph, leave an empty line between sentences.

If you need to indent content, use the tab key. Each tab moves content to the right, indenting the page content. 

### Text effects
To format for bolding and italics, see the following:

| Example           | Output       |
| ----------------- | ------------ |
|`_emphasis_`       |_emphasis_    |
|`**bold**`         | **bold**     |

### Bulleted lists
We recommend using a dash (`-`) for each line in a bulleted list. Lists also support `*`.

```markdown
- List Item 1
- List Item 2
- List Item 3
```

### Numbered steps

Numbered lists add numbers to a set of instructions or steps. Start every line with `1.`. When building the documentation, the instructions automatically number for you.

For procedures that require supporting information for steps, such as screens or descriptions of the available option, make sure that you nest the supplemental information under the numbered item. As a general rule, the numbered item should be a single-sentence, simple directive. Then you can nest the information that is required for the reader to successfully complete that directive. Use three spaces to indent the supporting elements. 

For example:

```
1. In the _Scheduled Changes_ box at the top of the page, click **Preview**.

   The Preview opens a new browser tab and shows how the product will appear during the scheduled campaign.

   ![]({% link images/images-ee/content-staging-product-scheduled-update-preview.png %}){: .zoom}
   _Promotion - preview scheduled Cchange_

1. In the upper-left corner of the Preview window, click **Calendar**.

   The calendar detail shows other campaigns that are scheduled for the same day. Each record in the list is a separate campaign.

   ![]({% link images/images-ee/content-staging-product-preview-calendar.png %}){: .zoom}
   _List of Campaigns Scheduled for a Specific Date_
```

### Tables

Simple tables can help format content. For example, lists of attributes with descriptions. Adding the style below the table helps with formatting column widths.

```
| Attribute | Description |
|--|--|
|name|Description of name|
|id|Description of ID|
```

### Links

Adding links to content outside of documentation such as an external website: 

```
[text](web-address)
```

For example:

```
[GitHub](http://github.com)
```

Adding links to other pages or topics within the user guide: 

```
[Topic Name]({% link <folder>/<filename>.md -%})
```

For example:

```
[Managing Inventory]({% link catalog/inventory-management.md -%})
```

### Images

We recommend saving all images in PNG format. Images are typically saved in the src/images location in one of the following folders:

- `images` holds Open Source/all editions images
- `images-b2b` holds B2B images
- `images-ee` holds Commerce images

The code for displaying images is:

```
![Alt Text]({{ site.baseurl }}{% link images/<folder>/<filename> %}){: .zoom}
_Caption_
```

The `{: .zoom}` option is used for large images to display a scaled down image. Readers can click the image to open the full size. The caption displays under the image with emphasis.

For example: 

```
![Import Sections]({{ site.baseurl }}{% link images/images/dotdigital-dash-import.png %}){: .zoom}
_Import Settings_
```

### Notes

To highlight content in an information or "note" box, use a standard info note. It adds a blue box and an info icon. Change `info` to `tip` or `warning` for those formats.

```
{:.bs-callout-info}
Note content
```

### Template

For additional formats and options, you can reference this basic template: [**General topic template**](https://github.com/magento/merchdocs/blob/master/.github/TOPIC_TEMPLATE)