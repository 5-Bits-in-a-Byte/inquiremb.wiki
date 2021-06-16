# Markdown Editor
To make it easy for our users to format questions and announcements the way they want, we decided to integrate the react-draft-wysiwyg editor. This editor was built using ReactJS and DraftJS libraries. You can find it on GitHub [here](https://github.com/jpuri/react-draft-wysiwyg) and you can view the documentation using [this link](https://jpuri.github.io/react-draft-wysiwyg/#/docs?_k=jjqinp).

This editor allows for a multitude of options that a developer can choose to implement, such as different fonts, font sizes, text alignment, etc. For our site, we hand picked the options that we thought made the most sense. The current state of these options include:
* Bold text
* Italics
* Underlined text
* Strikethrough
* Monospace typing
* Superscript
* Subscript
* Unordered lists (bullet points)
* Ordered lists (numbered)
* Indent*
* Outdent*
* Links
* Unlink
* Emojis
* Undo
* Redo
* Header Sizes
  * default is Normal
  * the rest go in order of decreasing size; H1 being the largest and H6 being the smallest
* Block quotes
* Code blocks

<sub>\* Note: Indent and Outdent only work with lists. This is something the react-draft-wysiwyg creators are currently working to change according to [this blog post](https://github.com/jpuri/react-draft-wysiwyg/issues/451).</sub>

## Basic Text Editing
This section covers how to make basic edits to the text in your question/announcement using **bold**, *italic*, <u>underline</u>, ~~strikethrough~~, <sub>subscript</sub>, and <sup>superscript</sup>.
#### Bold, Italic, Underline, and Strikethrough

