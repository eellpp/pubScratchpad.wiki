Welcome to the pubScratchpad wiki!

go to [Apache Calcite](Apache-Calcite)


https://scribehow.com/library/github-wiki


## Step 9: Organize pages
To organize your Wiki, you can create nested folders and subpages. To create a folder, simply add a forward slash ("/") in the page title.

For example, if you want to create a folder named "Tutorials" with a subpage named "Getting Started," you can title the page "Tutorials/Getting Started".

You can also create a table of contents page or use a sidebar for navigation.

## Step 10: Customize the Wiki
GitHub Wiki provides customization options to enhance the appearance and functionality of your documentation. You can add a custom sidebar, create templates and even enable a Table of Contents for easy navigation.

To add a table of contents:

1. Go to the Wiki page where you want to add the table of contents.

2. In the Markdown editor, type the following code:

This will tell GitHub to insert a table of contents at this point in the page.

3. Under the "Table of Contents" section, manually create links to the headings or sections within your Wiki page. You can use Markdown anchor tags to link to specific sections within the same page. Here's an example:

- [Section 1](#section-1)
- [Section 2](#section-2)
- [Section 3](#section-3)

4. Within the content of your Wiki page, add anchors to the headings or sections you want to link to in the table of contents. To create an anchor, use the following format:

>> ## Section 1

Repeat this process for each section you want to include in the table of contents.

5. Save the page. GitHub will automatically generate a table of contents based on the headings in the page.

6. Scroll back up to the "Table of Contents" section and test the links to ensure they navigate to the correct sections within your Wiki page.

You can also customize the table of contents by adding additional options to the tag. For example, you can specify the depth of headings to include in the table of contents, or you can style the table of contents using CSS.

Here's an example of a tag with additional options:

This tag will generate a table of contents that includes all headings up to level 3, and the table of contents will be indented by 20 pixels.