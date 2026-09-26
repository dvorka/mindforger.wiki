Getting started with **MindForger**.

Table of contents:

* [Basics](#basics)
    * [Workspace](#workspace)
    * [Notebook](#notebook)
    * [Note](#note)
* [Create Workspace](#create-workspace)
    * [Create Notebook](#create-notebook)
        * [Create Note](#create-note)
        * [Edit Note](#edit-note)
        * [Fix Grammar with Wingman](#fix-grammar-with-wingman)
* [Notes Outliner](#notes-outliner)
* [Find Note](#find-note)
* [Delete Notebook](#delete-notebook)
* [Video tutorials](#video-tutorials)
    * [🎞 MindForger: From Markdown editor to thinking notebook](#mindforger--from-markdown-editor-to-thinking-notebook)
    * [🎞 MindForger: First steps](#mindforger--first-steps)


# Basics
[![desktop](GETTING_STARTED.basic-animated.png)](https://www.mindforger.com/#basics)

This section aims to explain MindForger basics:

* [from Note to Notebook shelf](https://www.mindforger.com/#basics) (animation)

MindForger terminology:

* [Notebook shelf](#notebook-shelf) 
* [Workspace](#workspace)
* [Notebook](#document---notebook)
* [Note](#section---note)

In short:

* The MindForger [workspace](#workspace) is like **the desktop** of an office desk.
    * The MindForger [notebook](#notebook) is like **a notepad** on the desktop.
        * A MindForger [note](#note) is like **a page with the note** from a **notepad**.
* The MindForger [notebook shelf](#notebook-shelf) is like **a bookshelf** where you put and organize your (note)books.

Let's describe basic terms in more detail.


## Notebook shelf
MindForger **notebook shelf**:

* is where you organize notebooks - for instance work, hobbies, research.
* imagine taking the notebook from notebook shelf to read it and write to it 
* stored in a file on the filesystem
## Workspace
![desktop](GETTING_STARTED.basic-concepts-workspace.png)

MindForger **workspace**:

* contains [notebooks](#notebook)
* stored in a directory on the filesystem
* has its own configuration
* might be empty


## Notebook
![desktop](GETTING_STARTED.basic-concepts-notebook.png)

MindForger **notebook**:

* contains [notes](#note)
* organizes notes in hierarchy - [outline](USER_DOCUMENTATION#outliner)
* can be marked with [tags](USER_DOCUMENTATION#tag)
* is typically devoted to a specific topic such as a project plan, family gifts or lessons learned
## Note
![desktop](GETTING_STARTED.basic-concepts-overview.png)

MindForger **note**:

* contains text, images and links
* can link notebooks and notes (within the [Workspace](#workspace)) and/or files and URLs
* can be marked with [tags](USER_DOCUMENTATION#tag)


# Create Workspace
[![v](https://img.youtube.com/vi/ahThnkU9d90/0.jpg)](https://www.youtube.com/watch?v=ahThnkU9d90)

Create **new** [workspace](#workspace) as follows:

1. open menu `Knowledge`
1. choose `New` menu item
1. choose `Workspace` sub-menu item
1. `New Workspace` dialog is opened:
   - type in workspace name 
   - feel free to modify where to store the workspace on the filesystem
1. click <kbd>New</kbd> to create the workspace


## Create Notebook
Create **new** [notebook](#notebook) as follows:

1. open menu `Notebook`
    - 💡 if `Notebook` menu is disabled, 
      then open list of notebooks (menu `View` / `Notebooks`) or notebooks tree
      (menu `View` / `Notebook Shelves`)
1. choose `New` menu item
1. `New Notebook` dialog is opened:
   - type in notebook name 
   - feel free modify notebook creation options and tags
1. click <kbd>OK</kbd> to create the notebook


### Create Note
Create **new** [note](#note) as follows:

1. open menu `Note`
    - 💡 if `Note` menu might is disabled, 
      then open the [notebook](#notebook) in which you want to add the note
1. choose `New` menu item
1. `New Note` dialog is opened:
   - type in note name 
   - feel free modify note creation options and tags
1. click <kbd>OK</kbd> to create the note


### Edit Note
When you are viewing a [note](#note), you can edit it using one of the options below:

* **Double click** the mouse preview.
* Use <kbd>Ctrl-e</kbd> keyboard shortcut (Linux/Win).
* Use <kbd>Alt-n e</kbd> keyboard shortcut (Linux/Win).

Once you finish editing the [note](#note) you can save it and preview using one of the options below:

* Use <kbd>Alt-⬅</kbd> keyboard shortcut.
* Click <kbd>Save & Leave</kbd> button at the bottom of the editor.


### Fix Grammar with Wingman
[![v](https://img.youtube.com/vi/QLX9CWzzEa8/0.jpg)](https://www.youtube.com/watch?v=QLX9CWzzEa8)

Wingman is MindForger's private AI assistant which runs a large language model on your computer - to set it up
see [LLM provider configuration](USER_DOCUMENTATION#llm-provider-configuration).
While you are editing a [note](#note), you can **fix grammar** of the text as follows:

1. select a text withing the note editor
1. open Wingman chat window using <kbd>Ctrl-/</kbd> (Linux/Win)
1. specify prompt:
    - custom prompt: type in `Fix grammar: #TEXT` (`#TEXT` is replaced by the text you selected in the note editor)
    - predefined prompt: choose `Fix grammar: #TEXT` from the drop down
1. click `Run`
1. check LLM model answer
1. if you are satisfied, then click `Replace` and the fixed text from the Wingman chat window
   will replace the text in the note

... Wingman can do **much more**:

* complete sentences, paragraphs or portions of the text
* reformulate / rewrite the text - formally, informally, in a slang, like a person (Kafka), etc.
* provide synonyms and antonyms
* explain 

... and much more - for more details see [Wingman](USER_DOCUMENTATION#wingman).


# Notes Outliner
[![v](https://img.youtube.com/vi/LUqavHfKhnc/0.jpg)](https://www.youtube.com/watch?v=LUqavHfKhnc)

An **outliner** is a feature used in word processing, **note-taking**, and organizational software to help users outline and structure their ideas. Outlining actions in MindForger allow users to create **hierarchies** or levels of information by, making it easier to organize and navigate through a [Notebook](#notebook):

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Promote`
        - to move note one level **up** in hierarchy (depth)
    - `Demote`
        - to move note one level **down** in hierarchy (depth)
    - `Move to first`
        - move note to **the first** from the top on its level (depth)
    - `Move up`
        - move note one position **up** on its level (depth)
    - `Move down`
        - move note one position **down** on its level (depth)
    - `Move to last`
        - move note to **the last** from the top on its level (depth)

Outlining is a powerful tool that allows you to organize your thoughts and make your remarks structured, comprehensible, and scalable.


# Find Note
[![v](https://img.youtube.com/vi/a-i7EU58H7Y/0.jpg)](https://www.youtube.com/watch?v=a-i7EU58H7Y)

You can **find** [notebooks](#notebook) and [notes](#note) using the following attributes:

* name
* text phrase
* tag

For instance, to find [notes](#note) by text phrase:

1. open menu `Find`
1. choose `Full-text Search` menu item
1. `Search` dialog is opened:
   - type in **search phrase**
1. click <kbd>Search</kbd> to search for notes containing the phrase
1. preview and select a note to open in the search results

Similarly, for other search options.


# Delete Notebook
[![v](https://img.youtube.com/vi/gtGbCdb_7c8/0.jpg)](https://www.youtube.com/watch?v=gtGbCdb_7c8)

[Notebook](#notebook) can be ~~deleted~~ **deprecated** as follows:

1. open the [notebook](#notebook) you want to delete (be sure that you are not editing a note)
1. open menu `Notebook`
1. choose `Deprecate` menu item
1. `Deprecate Notebook` dialog is opened
1. click <kbd>Yes</kbd> to deprecate the notebook

As you can see, [notebooks](#notebook) in MindForger are not deleted,
but **deprecated** - they are moved to a **limbo** directory. To
purge or resurrect deprecated notebook:

1. open menu `View`
1. choose `Limbo`menu item
1. use you file manager to manipulate the notebook


# Video tutorials
MindForger **video** tutorials:

* 🎞 [playlist](https://www.youtube.com/playlist?list=PLkTlgXXVRbUDdvysdslnAt_mU15oNPWNS) on YouTube


## 🎞 MindForger: From Markdown editor to thinking notebook
[![v](https://img.youtube.com/vi/PlW2e1X3O-I/0.jpg)](https://www.youtube.com/watch?v=PlW2e1X3O-I)


## 🎞 MindForger: First steps
[![v](https://img.youtube.com/vi/UR49y3uNurs/0.jpg)](https://www.youtube.com/watch?v=UR49y3uNurs)


