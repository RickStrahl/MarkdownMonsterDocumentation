You can use the Document Outline panel to navigate your open Markdown documents and generate a Table of contents for longer documents at the cursor position.

Here's what the Document Outline looks like:

![](https://github.com/RickStrahl/ImageDrop/raw/master/MarkdownMonster/DocumentOutline.gif)

you can also drag and drop Document Outline links directly into the open editor:

![](https://github.com/RickStrahl/ImageDrop/raw/master/MarkdownMonster/DocumentOutlineDragAndDrop.gif)

### Toggling the Document Outline
To toggle the Document Outline availability you can use **View -> Document Outline** toggle to turn the outline panel on or off.

![](/images/DocumentOutlineMenuCheck.png)

### Navigation and the Document Outline
The primary use for the Document outline is to provide quick document navigation. You can click on any entry to navigate to that part of the document quickly. In reverse, navigating the Markdown document in the editor keeps the Document Outline in sync to the nearest header above.

> The Document Outline sidebar is available only on Markdown documents and disappears on non-Markdown docs.

### Embedding a Table of Contents

Use the Document Outline to insert a static list of links or a marker for an automatically generated table of contents (TOC).

#### Static Snapshot Table of Contents

The @icon-edit button inserts a snapshot of the document headings as a list of Markdown links.

#### First-time TOC Creation at the Cursor

If the document has no static TOC, Markdown Monster inserts one at the cursor using the headings below it. Place the cursor after the title or introduction to leave those headings out.

The TOC is embedded into the Markdown document at the current cursor position, as a list of markdown tags delimited by HTML comments that identify the table of content and allow the TOC to be replaced on subsequent re-generation.

> The generated TOC picks up header tags that **follow the current content** only. In other words the TOC only shows links of the content below the cursor position. This is meant to remove the document header, or introductions which often are not meant to be in an explicit outline.

Here's an example of a generated TOC:

```markdown
<!-- Start Document Outline -->
* [Weblog Publishing](#weblog-publishing)
* [Installation](#installation)
* [Links](#links)
* [Show your Support](#show-your-support)
* [Features](#features)
	* [Markdown Editor](#markdown-editor)
		* [Image Features](#image-features)
		* [Editing Features](#editing-features)
		* [Output and Selections](#output-and-selections)
		* [Theme Support](#theme-support)
		* [File Operations](#file-operations)
		* [Weblog Publisher](#weblog-publisher)
		* [Non Markdown Features](#non-markdown-features)
	* [Command Line features](#command-line-features)
	* [Why another Markdown Editor?](#why-another-markdown-editor)
* [Acknowledgements](#acknowledgements)
* [Spread the Word about Markdown Monster](#spread-the-word-about-markdown-monster)
* [License](#license)
	* [Contribute - get a Free License](#contribute---get-a-free-license)
	* [Warranty Disclaimer: No Warranty!](#warranty-disclaimer-no-warranty)
<!-- End Document Outline -->
```

#### Updating an Existing Static TOC

If the document already has a static TOC, generating another one replaces it at its current location. To move it, delete the old TOC and generate a new one at the desired cursor position.

### Setting the Max Outline Level
The default max outline level is `H1` - `H4` meaning all headers up to **H4** are included in the outline and Table of Contents creation, but **H5** and **H6** are not.

You can customize the outline level via the `MaxDocumentOutlineLevel` configuration switch in `MarkdownMonster.json` or by using the Document Outline context menu:

![](/images/setmaxdocumentoutlinelevel.png)

The textbox lets you type in a number between 1 and 6 to specify the max outline level. 3 or 4 generally will be a good outlining level to use (4 is the default), but it depends on your writing style.

#### Auto-Generated Table of Contents

Use the automatic TOC button in the Document Outline to insert a marker at the cursor. You can also type `[TOC]` or `[[_TOC_]]` on a line by itself where you want the table of contents to appear.

In Markdown Monster 4.8 and later, setting `UseTableOfContents` to `true` enables rendering for both markers. A separate setting controls which marker the Document Outline inserts; it does not change which markers render.

These markers are renderer extensions. If you publish the Markdown elsewhere, use the marker that the target platform supports. [Azure DevOps Wiki](https://learn.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops#table-of-contents-for-wiki-pages) uses `[[_TOC_]]`, so existing Wiki pages can keep their markers.
