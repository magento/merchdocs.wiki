You have a few options for writing and submitting content to MerchDocs:

- [Write in Github](#write-in-github): Fast and easy edits through the GitHub website. Write, commit, and branch all through a single page!
- [Write like a Developer](#write-like-a-developer): Clone and write using an editor on your local computer.

We also provide guides to help you write:

- [Writing guidelines](#writing-guidelines): Tips and guides to writing for merchant docs.
- [Writing styles and markdown](#writing-styles-and-markdown): Quick and easy guide for using markdown code.

## Write in GitHub

If you are new to contribution and not used to working in a text editor, you can contribute directly in GitHub!

[[/images/fork-github.png]]

1. In your GitHub MerchDocs fork, locate a documentation file you want to edit. You can search in **Find file**, or browse to a file in the `src` folder. All content is located here.

    [[/images/fork-src.png]]

1. Click the edit icon.

    [[/images/fork-edit.png]]

1. Add, edit, and update content in the file. 
1. When done, scroll down and enter a [meaningful commit message](https://github.com/magento/merchdocs/wiki/Branches-to-PRs#commit-messages). Click **Create a new branch...** and enter a name for the branch.
1. Click **Propose file change**.

    [[/images/fork-branch.png]]

[[/images/info.png]] When ready to submit a pull request (PR), see [Submit a pull request](https://github.com/magento/merchdocs/wiki/Branches-to-PRs#Submit-a-pull-request).

## Write like a Developer

If you have experience with text editors or have a local developer environment, you can branch and write using Git. For detailed information, see [Branches to PRs](https://github.com/magento/merchdocs/wiki/Branches-to-PRs).

[[/images/merchdoc-pr.png]]

1. Clone the repo to your local computer.
1. Create a new branch on your fork. Use a name that best describes the work, or references a GitHub issue number.
1. Write content in the .md source files. 
1. Commit updates to the branch with meaningful commit messages.
1. Push your branch to your fork to save work.
1. When ready, create a PR to contribute your code to Magento!

[[/images/cla.png]] For your very first PR, you will be asked to sign the [Magento Contributor Agreement](https://magento.com/content/magento-contributor-agreement).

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

For an example of documentation using multiple Markdown formats, see the following: Managing Sources in [HTML](https://docs.magento.com/m2/ce/user_guide/catalog/inventory-sources.html) and [source code](https://github.com/magento/merchdocs/master/src/catalog/inventory-sources.md).

[[/images/markdown-example.png]]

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

```
1. Run composer update locally.
1. Add and commit these updated files to your Cloud Git repository.
1. Push the changes to your Cloud Integration environment.
```

### Tables

Simple tables can help format content. For example, lists of attributes with descriptions. Adding the style below the table helps with formatting.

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
[Topic Name]({%- link <folder>/<filename>.md -%})
```

For example:

```
[Managing Inventory]({%- link catalog/inventory-management.md -%})
```

### Images

We recommend saving all images in PNG format. Images are typically saved in the src/images location in one of the following folders:

- `images` holds Open Source images
- `images-b2b` holds B2B images
- `images-ee` holds Commerce images

The code for displaying images is:

```
![Alt Text]({{ site.baseurl }}{% link images/<folder>/<filename> %}){: .zoom}
_Caption_
```

The `{: .zoom}` option is used for large images. A scaled down image displays. Readers can click the image to open the full size. The caption displays under the image with emphasis.

For example: 

```
![Import Sections]({{ site.baseurl }}{% link images/images/dotdigital-dash-import.png %}){: .zoom}
_Import Settings_
```

### Notes

To highlight content in an info box, use an info note. It adds a blue box and an info icon. Change `info` to `tip` or `warning` for those formats.

```
{:.bs-callout .bs-callout-info}
Note content
```

### Templates

For additional formats and options, see these templates:

- **General topic template** - [Markdown](https://github.com/magento/devdocs/blob/master/guides/v2.1/contributor-guide/templates/basic_template.md) | [HTML](https://devdocs.magento.com/guides/v2.3/contributor-guide/templates/basic_template.html): This is a template for writing any topic with example formats and styles.
- **Tutorial templates**: These templates provide example formats and styles for step-by-step instructions (like how-tos). Each file adds navigation buttons when content is generated. Templates include:
  - First introduction topic - [Markdown](https://github.com/magento/devdocs/blob/master/guides/v2.1/contributor-guide/templates/tutorial-template-first.md) | [HTML](https://devdocs.magento.com/guides/v2.3/contributor-guide/templates/tutorial-template-first.html): Introduction to a tutorial for prerequisites and listing steps
  - Middle topic - [Markdown](https://github.com/magento/devdocs/blob/master/guides/v2.1/contributor-guide/templates/tutorial-template-middle.md) |  [HTML](https://devdocs.magento.com/guides/v2.3/contributor-guide/templates/tutorial-template-middle.html): Use for each step in a tutorial.
  - Final step topic - [Markdown](https://github.com/magento/devdocs/blob/master/guides/v2.1/contributor-guide/templates/tutorial-template-last.md) | [HTML](https://devdocs.magento.com/guides/v2.3/contributor-guide/templates/tutorial-template-last.html): Use for the last step of the tutorial.