Table of contents:

* [Basics](#basics)
* [Knowledge manager](#knowledge-manager)
    * [Create Notebook](#create-notebook)
        * [Create Note](#create-note)
        * [Edit Note](#edit-note)
    * [Open Notebook](#open-notebook)
    * [Outliner](#outliner)
        * [Promote note](#promote-note)
        * [Demote note](#demote-note)
        * [Move to first](#move-to-first)
        * [Up](#up)
        * [Down](#down)
        * [Move to last](#move-to-last)
    * [Live Preview](#live-preview)
        * [View and Edit mode](#view-and-edit-mode)
* [Wingman](#wingman)
    * [LLM provider configuration](#llm-provider-configuration)
    * [Fix grammar](#fix-grammar)
    * [Translate](#translate)
    * [Rewrite](#rewrite)
    * [Complete text](#complete-text)
    * [ELI5: Explain like I'm 5](#eli5--explain-like-i-m-5)
* [Markdown editor](#markdown-editor)
    * [Open Markdown file](#open-markdown-file)
    * [Markdown markup](#markdown-markup)
    * [Markdown mapping](#markdown-mapping)
        * [Document ~ Notebook](#document---notebook)
        * [Section ~ Note](#section---note)
    * [Markdown format](#markdown-format)
        * [Text](#text)
        * [Keyboard keys](#keyboard-keys)
        * [Images](#images)
        * [Links](#links)
        * [Smarty pants](#smarty-pants)
        * [HR](#hr)
        * [List](#list)
        * [Tasks](#tasks)
        * [Blockquote](#blockquote)
        * [Tables](#tables)
        * [Source code with syntax highlighting](#source-code-with-syntax-highlighting)
        * [Math](#math)
            * [MathJax](#mathjax)
        * [Diagrams](#diagrams)
        * [Comments](#comments)
    * [Drag & Drop Images and Files](#drag---drop-images-and-files)
    * [Table of contents generator](#table-of-contents-generator)
    * [Link completion](#link-completion)
* [Markdown IDE](#markdown-ide)
    * [Open Markdown directory](#open-markdown-directory)
        * [Multiple documents](#multiple-documents)
    * [Stencils](#stencils)
    * [Refactoring](#refactoring)
        * [Note refactoring](#note-refactoring)
    * [Home notebook](#home-notebook)
* [Search](#search)
    * [Fulltext](#fulltext)
    * [Name](#name)
    * [Tag](#tag)
* [Thinking Notebook](#thinking-notebook)
    * [Learning](#learning)
        * [MindForger repository](#mindforger-repository)
    * [Metadata](#metadata)
        * [Tags](#tags)
        * [Read/write statistics](#read-write-statistics)
        * [Progress](#progress)
        * [Deadlines](#deadlines)
        * [Things and types](#things-and-types)
        * [Relationships](#relationships)
    * [Auto-linking](#auto-linking)
    * [TaYR: Think as you Read](#tayr--think-as-you-read)
    * [TaYW: Think as you Write](#tayw--think-as-you-write)
    * [TaYB: Think as you Browse](#tayb--think-as-you-browse)
    * [TaYS: Think as you Search](#tays--think-as-you-search)
    * [Knowledge graph navigator](#knowledge-graph-navigator)
    * [Scopes](#scopes)
        * [Time Scope](#time-scope)
        * [Tag Scope](#tag-scope)
    * [Recognize what matters](#recognize-what-matters)
        * [Named-entity recognition](#named-entity-recognition)
        * [Semantic search and domains](#semantic-search-and-domains)
    * [Forgetting](#forgetting)
        * [Limbo](#limbo)
* [Productivity](#productivity)
    * [Urgency and Importance](#urgency-and-importance)
        * [Eisenhower matrix](#eisenhower-matrix)
    * [Organizers: tag-based aspects](#organizers--tag-based-aspects)
        * [Eisenhower matrix on tags](#eisenhower-matrix-on-tags)
        * [Kanban on Tags](#kanban-on-tags)
* [Machine learning: NLP](#machine-learning--nlp)
    * [CSV export](#csv-export)
* [Coaching](#coaching)
    * [GROW model](#grow-model)
    * [SMARTER goals](#smarter-goals)
* [Tools](#tools)
    * [CLI](#cli)
* [Cheatsheets](#cheatsheets)
    * [Markdown cheatsheet](#markdown-cheatsheet)
    * [MathJax cheatsheet](#mathjax-cheatsheet)
* [Keyboard shortcuts](#keyboard-shortcuts)
    * [Linux keyboard shortcuts](#linux-keyboard-shortcuts)
    * [macOS keyboard shortcuts](#macos-keyboard-shortcuts)
    * [Windows keyboard shortcuts](#windows-keyboard-shortcuts)
* [Command line and man](#command-line-and-man)
* [Library](#library)
  
This document _briefly_ describes key MindForger features.


# Basics
![desktop](GETTING_STARTED.basic-concepts-overview.png)

MindForger uses the following terminology:

* [Workspace](GETTING_STARTED#workspace)
* [Notebook](GETTING_STARTED#notebook)
* [Note](GETTING_STARTED#note)

In short:

* The MindForger [workspace](GETTING_STARTED#workspace) is analogous **the desktop** of an office desk.
    * The MindForger [notebook](GETTING_STARTED#notebook) analogous to **a notepad** on the desktop.
        * A MindForger [note](GETTING_STARTED#note) is analogous to **a page with the note** from a **notepad**.

For more details see [Basics](GETTING_STARTED.md#basics) section in the [Getting Started](GETTING_STARTED) guide.


# Knowledge manager
MindForger is **knowledge management tool** which means it is a software that helps you to organize, store, and access their knowledge effectively. With MindForger, you can create and maintain a [workspace](GETTING_STARTED#workspace) of your thoughts, ideas, notes, and any other kind of information they want to store.

MindForger provides a range of **features** to assist in knowledge management. Youa can create [hierarchical outlines](#outliner), [mind maps](#knowledge-graph-navigator), and [tags](#tags) to categorize and structure your knowledge. You can also create [links](#auto-linking) between different pieces of information ([notes](GETTING_STARTED#note)), allowing for easy navigation and connections between related concepts.

In addition to organizing information, MindForger also includes powerful [search functionality](GETTING_STARTED#find-note). This allows you to quickly locate specific pieces of information within your knowledge workspace. Whether you are searching for a keyword, a specific note, or a particular tag, MindForger helps you to find what you need efficiently.

Overall, MindForger assists you in **organizing**, **accessing**, and **maximizing** the value of your **knowledge**, ultimately promoting **productivity** and **innovation**.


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


## Open Notebook
**Open** [notebook](#notebook) as follows:

1. open list of notebooks (menu `View` / `Notebooks`)
   or notebooks tree (menu `View` / `Notebook Shelves`)
1. choose the notebook you want to open
1. open the notebook using one of the following options:
    * hit <kbd>Enter</kbd> key
    * double-click the notebook row in the list/tree
    

## Outliner
[![v](https://img.youtube.com/vi/LUqavHfKhnc/0.jpg)](https://www.youtube.com/watch?v=LUqavHfKhnc)

<!-- add section on outliners history - emphasize that that historical text is not mandatory -->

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


### Promote note
**Promote** note as follows:

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Promote`
        - to move note one level **up** in hierarchy (depth)


### Demote note
**Promote** note as follows:

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Demote`
        - to move note one level **down** in hierarchy (depth)


### Move to first
**Promote** note as follows:

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Move to first`
        - move note to **the first** from the top on its level (depth)


### Up
**Promote** note as follows:

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Move up`
        - move note one position **up** on its level (depth)


### Down
**Promote** note as follows:

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Move down`
        - move note one position **down** on its level (depth)


### Move to last
**Promote** note as follows:

1. open a [notebook](#notebook)
1. choose and view a [note](#note) in the note tree
1. open menu `Note`
1. choose one of the **outlining actions**
    - `Move to last`
        - move note to **the last** from the top on its level (depth)


## Live Preview
[![v](https://img.youtube.com/vi/vRDZSAHkk9Y/0.jpg)](https://www.youtube.com/watch?v=vRDZSAHkk9Y)

Easily toggle live HTML preview of edited Markdown with shortcut or edit panel buttons.


### View and Edit mode
<!-- new screnshot w/ overlay comments -->

![Image](USER_DOCUMENTATION.click-to-edit.png)

If you want to **edit** a section either **double-click** anywhere in the 
rendered preview on the right (MindForger window) or choose:

*  menu `Notebook/Edit` for title section
*  menu `Note/Edit` for any sub-section
# Wingman
[![v](https://img.youtube.com/vi/eyLV5P_Bujs/0.jpg)](https://www.youtube.com/watch?v=eyLV5P_Bujs)

Wingman is MindForger's **private AI assistant**. It brings the power of
[large language models](https://en.wikipedia.org/wiki/Large_language_model) (LLM)
to your notes and it **runs on your computer** - open-weight models like
gpt-oss, Llama, GLM or Qwen hosted by [ollama](https://ollama.com) never send a
single word of your notes anywhere.

Why **local AI**:

* **Privacy** - your notes, ideas and plans stay on your machine.
* **Offline** - Wingman works without internet connection.
* **Free** - no account, API key, subscription or per-token bill.
* **Your choice** - pick the model which fits your hardware and your language.

Whether you need to write an **in-depth analysis**, draft a **blog post**, prepare
a **plan**, or simply **generate ideas**, Wingman can also:

* summarize
* [explain](#eli5--explain-like-i-m-5)
* [translate](#translate)
* [rewrite / reformulate](#rewrite)
* [fix grammar](#fix-grammar)
* [complete text](#complete-text)
* find tasks in a Notebook or Note
* suggest synonyms and antonyms

... and much more - ask it anything using your own prompt.

**Wingman in MindForger**:

* menu `Knowledge/Wingman LLM` (<kbd>Ctrl-/</kbd> on Linux and Windows) opens the Wingman chat
  window where you run predefined or your own prompts, e.g. on the text selected in the
  Note editor
* submenus `Wingman LLM` of the `Notebook`, `Note` and `Edit` menus run the most common prompts
  directly - `Summarize`, `Explain`, `Find Tasks`, `Find Grammar Errors`, `Translate to English`,
  `Fix Grammar`, `Finish Text` or `Rewrite Text` - and `More prompts...` offers the rest
* Wingman also powers the semantic search of similar Notes (associations) using text embeddings

**SOTA models**: MindForger can talk to remote state-of-the-art (SOTA) large language
models of the LLM cloud providers as well. Such models are **out of scope** of this
documentation - your text is sent to a 3rd party when you use them. The `Your data privacy`
indicator in the Wingman preferences tells you whether the selected LLM keeps your data on your
machine or shares them. Local AI is the recommended way to use Wingman.


## LLM provider configuration
Wingman uses a local LLM (for privacy) or remote LLM (for SOTA performance) provider. **Local** LLM provider as prerequisite: 

1. **install ollama** from https://ollama.com for macOS and Windows
    - run `curl -fsSL https://ollama.com/install.sh | sh` on Linux
1. **download a model** e.g. `ollama pull llama3.2` - browse the
   [model library](https://ollama.com/library) for more (gpt-oss, Qwen, GLM, ...).
   Bigger models give better answers, but need more memory (RAM/GPU) and are slower - start with
   a small one and upgrade if your hardware allows
1. **check** that ollama is running and the model is installed: `ollama list`
   (ollama serves its API at `http://localhost:11434`)

**Local** (or remote) LLM configuration:

1. **add** LLM provider to MindForger:
    1. open menu `Knowledge`
    1. choose `Preferences` menu item
    1. select `Wingman` tab in the configuration dialog
    1. click <kbd>Add LLM</kbd> and choose `ollama`
    1. keep the default `ollama Server URL` (`http://localhost:11434`) - change it only if ollama runs on
       another machine
    1. choose the `LLM Model` from the list (<kbd>Refresh</kbd> loads the models installed in ollama)
       or type its name
    1. click <kbd>Probe</kbd> to check the configuration and <kbd>Add</kbd> to save it
1. select the ollama model in the `Use LLM` drop down of the `Wingman` tab and click <kbd>Test Connection</kbd>
   to make sure that MindForger can talk to it - `Your data privacy` of the selected LLM
   confirms that your data are **not** shared with any 3rd party
1. click <kbd>OK</kbd> to save the preferences

If something goes wrong:

* `Could not connect to the ollama server` - check that ollama is running (`ollama serve`)
  and that the URL is correct
* `No models found on ollama server` - install a model using `ollama pull`

Now open Wingman using <kbd>Ctrl-/</kbd> and enjoy your **private AI**.


## Fix grammar
[![v](https://img.youtube.com/vi/QLX9CWzzEa8/0.jpg)](https://www.youtube.com/watch?v=QLX9CWzzEa8)


## Translate
[![v](https://img.youtube.com/vi/akesdLhWZ-I/0.jpg)](https://www.youtube.com/watch?v=akesdLhWZ-I)

Otto Wichterle byl světově proslulý český vědec a vynálezce, pracující zejména v oblasti makromolekulární organické chemie, mezi jejíž zakladatele patřil. Proslulý je především svými objevy a vynálezy, které vedly k zásadnímu zdokonalení a celosvětovému rozšíření měkkých kontaktních čoček. Tyto výsledky vycházely z jeho původní vědecké práce v oblasti hydrogelů. Wichterle se proslavil též objevem umělého polyamidového vlákna – silonu.


## Rewrite
[![v](https://img.youtube.com/vi/eyLV5P_Bujs/0.jpg)](https://www.youtube.com/watch?v=eyLV5P_Bujs)


## Complete text
[![v](https://img.youtube.com/vi/eyLV5P_Bujs/0.jpg)](https://www.youtube.com/watch?v=eyLV5P_Bujs)


## ELI5: Explain like I'm 5
[![v](https://img.youtube.com/vi/fln4XdnlR0A/0.jpg)](https://www.youtube.com/watch?v=fln4XdnlR0A)


# Markdown editor
MindForger can be used as a Markdown **editor**.

It allows you to easily write [Markdown](#markdown) 
documents in a WYSIWYG text editor with
Markdow **syntax** hints and an HTML rendered **preview**.

MindForger terminology:

* A Markdown file is a **Notebook**.
* A Markdown document section (line with leading `#`) is a **Note**.


MindForger represents any Markdown as [follows](#markdown-outline)...
## Open Markdown file
MindForger can be used to edit a **single** Markdown file:

```
$ mindforger analysis.md
```

If the given file exists, then it's opened for editing, otherwise a
new Markdown file with this name is **created** and opened.
## Markdown markup
<!-- ... Ink example with simplistic MD: title, 2 sections, funny -->

> **Markdown** is a lightweight markup language for creating formatted text using a plain-text editor. John Gruber and Aaron Swartz created Markdown in 2004 as a markup language that is appealing to human readers in its source code form.[9] Markdown is widely used in blogging, instant messaging, online forums, collaborative software, documentation pages, and readme 
files. -- [Wikipedia](https://en.wikipedia.org/wiki/Markdown)

You can write your remarks as **plain text** without any formatting in MindForger.

However, you **may** use [Markdown markup](https://daringfireball.net/projects/markdown/) to emphasize important parts of the text, make links, create lists, etc. MindForger will also use Markdown to store your remarks which enables you to use any Markdown editor or tool.

You don't have to learn [Markdown specification](https://spec.commonmark.org/) as MindForger editor and `Format` menu will help and guide you.
## Markdown mapping
In order to enable quick **navigation** and **refactoring** 
of Markdown documents, MindForger shows Markdown documents (**Notebooks**) 
as an **outline** of Markdown sections (**Notes**) allowing
you to efficiently choose/read/edit/refactor a particular section.

![Image](FAQS.outliner-rules.png)

Check side-by-side Markdown document **text view**
and **MindForger view** in the image above:

* The `INSTALLATION` Markdown document is opened in a text editor (Emacs) on the **left**.
* The same Markdown document is opened in MindForger on the **right**.

As you can see, MindForger represents the hierarchy of sections 
(prefixed/underlined in Markdown syntax with/by `#`, `-` or `=`) 
as a **tree** - called an **outline**:

* The tree of sections (in the left MindForger window) reflects 
  the **depth/level** of individual sections e.g. section `UBUNTU` 
  on the second level is prefixed with `##` and shown on the second 
  level in the tree.

![Image](FAQS.title-section-edit.png)

* You can **open** Markdown document **title section** (`INSTALLATION`) by
  clicking its name `INSTALLATION` above **outline**.
* Any **sub-section** can be opened by clicking its name in the tree.

For switching between section (pre)view and edit mode refer to the [next section](#view-vs-edit-mode).


### Document ~ Notebook
**Markdown document** (file) is represented as [notebook](GETTING_STARTED#notebook) in MindForger.


### Section ~ Note
Markdown document **section** is represented as [note](GETTING_STARTED#note) in MindForger.


## Markdown format
[Markdown](https://daringfireball.net/projects/markdown/) is  a plain text formatting syntax introduced by John Gruber.
Markdown allows you to write using an easy-to-read, easy-to-write plain text 
format, easily rendered as HTML.

MindForger uses Markdown-based DSL.
There are many flavors of Markdown - for
Markdown syntax documentation please refer to:

* [John Gruber Markdown syntax](https://daringfireball.net/projects/markdown/syntax) documentation
* [GitHub Markdown](https://help.github.com/articles/basic-writing-and-formatting-syntax/) documentation
* [GitHub flavored Markdown](https://github.github.com/gfm/) specification
* [Mermaid diagrams](https://mermaidjs.github.io/) documentation

Sub-sections of this section provide Markdown syntax
overview and rendering demonstration. As you read
particular Markdown syntax features, be sure to
open each section for **edit** (to check syntax) and
experiment with **menu** `Format/*`.
### Text
`Monospace` text, *emph* text, **bold** text, 
_italic_ text, __bold__ text, ~~deleted~~ text.

---

💡 edit this Note to see the syntax
### Keyboard keys
You can use <kbd>Alt+f b</kbd> to make marked text bold.

---

💡 edit this Note to see the syntax
### Images
See Markdown source of this Note to learn **image** syntax.

Image from web:

![MindForger logo](http://www.mindforger.com/images/mind-forger.png)

Image from current MindForger repository:

![MF screenshot](./HISTORY.mindforger.png)

---

💡 edit this Note to see the syntax <br/>
💡 click menu `Format/Image` or press <kbd>Alt+f g</kbd> to insert image.
### Links
See Markdown source of this Note to learn **link** syntax.

Link to web:

* [MindForger home page](http://www.mindforger.com)

Automatic web link:

* https://github.com/dvorka/mindforger

Link to a Notebook in active MindForger repository:

* [MF history](./HISTORY)

Link to a Note in active MindForger repository:

* [MF motivation](ABOUT#why-mindforger)

Link to a file on the filesystem:

* [.bashrc](/etc/bash.bashrc)

Link to a directory on the filesystem:

* [/tmp](/tmp)

---

💡 edit this Note to see the syntax <br/>
💡 click menu `Format/Link` or press <kbd>Alt+f l</kbd> to insert link.
### Smarty pants

[Smarty pants like](https://daringfireball.net/projects/smartypants/) like:

* curly " and '
* ``backsticks''
* dashes a--ha and a---ha
* (tm) and (r) and (c)
* consecutive dots ...
* 1/4 1/2
* A^B and a^(b+2)

---

💡 edit this Note to see the syntax
### HR
Horizontal...

---
... rulers ...

***
... split screen horizontally.
___

### List
Bullet list:

* why
    * ?
- how
    * !
+ what
    * .

Numbered list:

1. why
    1. ?
2. how
    1. ?
3. what
    1. ?

---

💡 edit this Note to see the syntax
### Tasks
Task list:

* [x] skip-gram
    * [ ] bag of words
* [X] GloWe vs. word2vec
    * [ ] word embedding
* [x] stemmer

---

💡 edit this Note to see the syntax
### Blockquote
Riddle:

> frodo and
> glum,
>> riddles
>>> in the dark

---

💡 edit this Note to see the syntax
### Tables
Pets:

Snake | Turtle
 ----- | ------
Karkulka | Ema

Frontend | Backend
:----- | :------
Qt | C++

---

Columns can be **aligned** to left/right or centered:

Left | Center | Right
:----- | :------: | ------:
This is frontend | This is middle-ware | This is backend
Js | ESB | C++

---

💡 edit this Note to see the syntax
### Source code with syntax highlighting
There are multiple options how a block of source code can be written in Markdown.

**IMPORTANT**: note leading empty lines before code blocks.

---

1) Tab indentation w/o language spec and w/o syntax highlighting:

	public static void main(string[] args) {
    	return 0;
	}

---

2) Code block w/ language spec:

```
    ```java
    ```
```

```java
public static void main(string[] args) {
    return 0;
}
```

or w/o language spec:

```
public static void main(string[] args) {
    return 0;
}
```

---

3) Fenced block w/ language spec:

~~~java
public static void main(string[] args) {
    return 0;
}
~~~

or w/o language spec:

~~~
public static void main(string[] args) {
    return 0;
}
~~~

---

💡 edit this Note to see the syntax
### Math
![i](USER_DOCUMENTATION.math.png)

[MathJax](https://www.mathjax.org/) handles **inline** expressions like: x^2 + y^2 = z^2 or **block** expressions like: $$\frac{D\rho}{Dt} = 0.$$


Check MathJax documentation and/or [cheatsheet](https://math.meta.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference) for more examples.

Quadratic equation root: When \(a \ne 0\), there are two solutions to \(ax^2 + bx + c = 0\) and they are
$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}.$$

Sum:
$$\sum_{i=0}^n i^2 = \frac{(n^2+n)(2n+1)}{6}$$

Limit:
$$\lim_{x\to 0}$$

Sqrt:
$$\left(\frac{\sqrt x}{y^3}\right)$$

---

Alternatively you can use https://www.codecogs.com to render
expression to image and include it in Markdown.

---

💡 edit this Note to see the syntax <br/>
💡 if math expressions are **not** rendered, then you must **enable** MathJax using menu menu `Knowledge/Preferences/Viewer/Math support`


#### MathJax
![i](USER_DOCUMENTATION.mathjax.png)

MathJax [cheetsheet](https://math.meta.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference):

* use `$` to inline expressions, and `$$` for blocks
* superscript: $x^2$
* subscript: $x_i$
* superscript and subscript: $x^2_i$
* Greek letters:
  $\alpha, \beta, \delta ... \omega, \Delta, ... \Omega$
* groups: for `10^10` you get $10^10$, but `10^{10}` gives $10^{10}$. 
* parenthesis: [, ( and use `\{` for curly braces
* fraction: $\frac{2}{3}$ $\frac{a+b}{c-d}$
* square: $\sqrt{10}$ $\sqrt[3]{\frac xy}$
* exponential: $2^8$
* absolute: $\vert{x}\vert$
* metric: $\Vert{x}\Vert$
* interval: $\langle x, y \rangle$
* sum: $\sum x_i$
* integral: $\int x_i$ $\iint x_i$ $\iiint x_i$
* union: $x \cup y$, $\bigcup x$
* intersection: $x \cap y$, $\bigcap x$
* limit: $\lim_{x\to 0}$
* goniometrical: $\sin x$
* bigger/smaller: $\lt \gt \le \leq \leqq \leqslant \ge \geq \geqq \geqslant$
* not using `n`: $\neq$
* sets: $\cup \cap \setminus \subset \subseteq \subsetneq \supset \in \notin \emptyset \varnothing$
* combinatorics: $\binom{n+1}{2k}$
* arrows: $\to \rightarrow \leftarrow \Rightarrow \Leftarrow \mapsto$
* statements and proofs: $\land \lor \lnot \forall \exists \top \bot \vdash \vDash$
* long dots: $\ldots$
* infinity: $\infty \aleph_0 \nabla \partial$
* limits: $\epsilon \varepsilon$
* vectors and hats: $\hat x, \bar y, \overline{abc}, \vec x$

Limit block:

$$\lim_{x\to 0}$$
### Diagrams
MindForger supports [Mermaid](https://github.com/mermaid-js/mermaid) ([cheatsheet](https://github.com/JakeSteam/Mermaid)) to render **diagrams**.


Flowchart diagram:

``` mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

Sequence diagram - note different Mermaid diagram markup encapsulation element which has different background rendering that code block:

<div class="mermaid">
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
</div>

GANTT diagram:

``` mermaid
gantt
        dateFormat  YYYY-MM-DD
        title GANTT diagrams in MindForger
        section A section
        Completed task            :done,    des1, 2014-01-06,2014-01-08
        Active task               :active,  des2, 2014-01-09, 3d
        Future task               :         des3, after des2, 5d
        Future task2              :         des4, after des3, 5d
        section Critical tasks
        Completed task in the critical line :crit, done, 2014-01-06,24h
        Implement parser and jison          :crit, done, after des1, 2d
        Create tests for parser             :crit, active, 3d
        Future task in critical line        :crit, 5d
        Create tests for renderer           :2d
        Add to mermaid                      :1d
```

---

💡 edit this Note to see the syntax <br/>
💡 if diagram expressions are **not** rendered, then you must **enable** them using menu `Knowledge/Preferences/Viewer/Diagram support`.
### Comments
If you want **line** or **multi-line** comment that 
is strictly for yourself (readers of the converted 
document should not be able 
to see it, even with "view source") you could (ab)use 
the link labels (for use with reference style links) 
that are available in the core Markdown specification.

**Single line comment**:

[comment]: # (This is a comment, you cannot see it)

**Multi-line comment**:

[comment]: # (This is a comment)
[comment]: # (that spans multiple lines)
[comment]: # (and you cannot see it)

Note that two conditions are **important**:

* Using `#` (and not other delimiter allowed by Markdown specification)
* An empty line before the comment. Empty line after the comment has no impact on the result.

---

If you need **inline** comment, then use HTML comments:

* There is <!-- secret --> you cannot see.

---

💡 edit this Note to see the syntax
## Drag & Drop Images and Files
Drag:

* **file**
    * ... for example `.pdf`, presentation or `.zip` archive
* **image**
    * ... `.png`, `.gif`, ... or any other image
* **image data**
    * ... screenshot or image selection from Gimp, Krita or any other graphics editor

... and **drop** to Note/Notebook editor.

DnD allows easy import of attachments/images to MindForger
repository - either by value (choose `Copy` in attachment/image
dialog) or by reference (path to the file on local file system
is used).


## Table of contents generator
[![v](https://img.youtube.com/vi/UVVF22xG4hY/0.jpg)](https://www.youtube.com/watch?v=UVVF22xG4hY)


## Link completion
[![v](https://img.youtube.com/vi/YCn0ZJfe4nU/0.jpg)](https://www.youtube.com/watch?v=YCn0ZJfe4nU)

While editing a Note or Notebook write prefix of
a Notebook/Note name and use <kbd>Ctrl-/</kbd> to 
get link completion. When you choose a link from completer,
Markdown link to target Notebook/Note is automatically created.


# Markdown IDE
MindForger is more than just Markdown editor - it is integrated development environment (**IDE**) 
for the development of Markdown document collections (repositories, documentation, books, etc.):

* **multiple** Markdown documents can be opened in order to perform search, refactoring
  and analytics
* user defined **stencils** can be used to quickly create new notebooks and notes
* notebook **structure** can be easily refactored with outliner-style operations
  defined on notes
* both notebooks and notes can be **refactored** withing or across different notebooks and notes


## Open Markdown directory
You can open **any** directory and MindForger will find
all Markdown files within the directory and its sub-directories
and open them for search, navigation and editing:

```
$ mindforger a-git-repository-with-interesting-content
```

For example, you can find an [interesting Git repository](#markdown-content-and-examples)
on GitHub or BitBucket, clone it to your machine and open it 
with MindForger to easily navigate it.
### Multiple documents
![Image](USER_DOCUMENTATION.multiple-documents.png)

You can open **any** directory and MindForger will find
all Markdown files within that directory and all its 
sub-directories and make them available for search, navigation 
and editation:

```
$ mindforger a-github-repository-with-interesting-content
```

Where `a-github-repository-with-interesting-content` is a directory
containing Markdown documents.

---

💡 if you openeded more than one MindForger document, you can see all documents indexed by MindForger by clicking menu `View/Notebooks`
## Stencils
![Image](USER_DOCUMENTATION.stencils.png)

Stencil represents a common pattern that can be used in
various situations e.g. to solve a task. It might be a how to 
(like how to change a car wheel) that **once created**, you 
may want to use **repeatedly** w/ possibility of customization.

Notebook stencil corresponds to application of 
a problem/semantic domain to another problem. 
Once you have a _modus operandi_ or you know how to 
do that, than this is the case.

You can use a stencil when creating a **new** notebook
or note - check `Stencils` drop-down in the dialog
opened using menu `Notebook/New` or `Note/New`.

[MindForger repositories](#mindforger-repository) (including 
the default one) contain stencils for both notebooks and notes:

```
<mindforger repository>/
├── ...
└── stencils
    ├── notebooks
    └── notes
```

MindForger is shipped with an initial set of stencils for meeting
notes, software analysis/design, [GROW model](https://en.wikipedia.org/wiki/GROW_model)
etc. 

You can easily **extend** outlines just by copying Markdown file
to `stencils/notes` or `stencils/notebooks` directory.
## Refactoring
![Image](USER_DOCUMENTATION.note-refactoring.png)

Hierarchy of **Notes** (Markdown document sections) can be easily
changed using operations introduced by [outliners](https://en.wikipedia.org/wiki/Outliner).
**Note** can be...

* moved up
* moved down
* demoted ~ moved deeper in Notes hierarchy
* promoted ~ moved lower in depth
* ... and more

To manipulate a note, choose it in the **outline view** (tree of notes/Markdown sections 
on the left) and either use shortcuts (<kbd>ctrl+up</kbd>, <kbd>ctrl+down</kbd>, 
<kbd>ctrl+left</kbd>, <kbd>ctrl+right</kbd>) or menu `Note/Promote`, ...
### Note refactoring
Note (Markdown section) can be refactoring (along with its child notes)
between different Notebooks (Markdown documents):

* choose **source** note to be refactored in the outliner tree of notes
* use menu `Note/Move to Notebook` to specify **target** notebook

Note and its child notes will be moved to the target notebook.
## Home notebook
You can mark any notebook as **home** and it will be opened:

* on MindForger start
* using <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>h</kbd> keyboard shortcut

Home notebook can be **set**/unset using menu `Notebook/Make Home`.
# Search
Ability to find a specific Notebook or Note is one of the 
most important MindForger features. Notebooks and Notes
can be found by:

* full-text search (content)
* name
* tag(s)

---

💡 see menu `Find` for search options
## Fulltext
Use menu `Find/Full-text Search` to search for **notes**
using full-text search. Result shows notes Markdown source
with **highlighted** matches.

Search **scope**:

* If you run full-text search from notebooks
  view (menu `View/Notebooks`), then **all** notebooks and their
  notes are searched.
* If you run full-text search when a notebook is opened
  (notes outline on the left, note view/editor on the right),
  then **only** notes of that particular notebook are searched.
## Name
Use menu `Find/Find Notebook by Name` / `Find/Find Note by Name`
to search for **notebooks** / **notes** by name. Result shows as you
write the name in the dialog.

Search **scope**:

* If you run note search **by name** from notebooks
  view (menu `View/Notebooks`), then **all** notebooks notes
  are searched.
* If you run note search **by name** when a notebook is opened
  (notes outline on the left, note view/editor on the right),
  then **only** notes of that particular notebook are searched.
## Tag
Use menu `Find/Find Notebook by Tags` / `Find/Find Note by Tags`
to search for **notebooks** / **notes** by tag(s). Result shows as you
add/remove tags in the dialog.

Search **scope**:

* If you run note search **by tag** from notebooks
  view (menu `View/Notebooks`), then **all** notebooks notes
  are searched.
* If you run note search **by tag** when a notebook is opened
  (notes outline on the left, note view/editor on the right),
  then **only** notes of that particular notebook are searched.
# Thinking Notebook
MindForger aims to mimic human mind - **learning**, **recalling**, 
**recognition**, **associations**, **forgetting** - in order to achieve 
synergy with your mind to make your searching, reading and writing more 
productive:

* **learning**: MindForger loads Markdown document(s), parses them and construct [knowledge graph](#knowledge-graph-navigator) 
* **recalling**: you can recall notebooks/notes by content, name, tags, semantic domain, ...
* **recognition**: MindForger is able to recognize people, organization, places, ... in your remarks
* **associations**: MindForger suggests relevant notes as you browse, read and edit notebooks and notes
* **forgetting**: MindForger handles the process of scoping and forgetting analogous to human mind
## Learning
_...learning data, relationships, similarity (granularity N and O), relevancy in time (timestamps and R/W count), ..._

MindForger can be used to learn:

* manage knowledge in a [MindForger repository](#mindforger-repository)
* edit single [Markdown file](#markdown-file)
* edit [multiple Markdown files](#markdown-directory) in given (sub)directories
### MindForger repository
MindForger repository is a directory with specific 
[structure](DEVELOPER_DOCUMENTATION#repository-layout) 
where MindForger stores your **knowledge**. It contains Markdown 
files ([Markdown hosted DSL](DEVELOPER_DOCUMENTATION#markdown-hosted-dsl)) 
allowing you to get most of MindForger capabilities.

If you run MindForger without parameters, then it opens the
default MindForger repository:

```
$ mindforger
```

If MindForger default repository doesn't exist, then it is created
on MindForger first start in:

```
~/mindforger-repository
```

Repository structure looks like this:

```
$ tree mindforger-repository/

mindforger-repository/
├── limbo
├── memory
├── mind
└── stencils
    ├── notebooks
    └── notes
```
## Metadata

### Tags

### Read/write statistics

### Progress

### Deadlines

### Things and types

### Relationships

## Auto-linking
![Autolinking](USER_DOCUMENTATION.autolinking.png)

Autolinking discovers relevant notes in your MindForger repository and/or Markdown document
and automatically injects links to the text. In the screenshot above all links were injected
i.e. source text (Markdown) is just plain text without links.

Autolinking helps in immediately finding remarks related to the notebooks and notes you 
are browsing.

Autolinking also saves the time - you don't have to create/change/maintain links in your
remarks.

Tips and tricks:

* If note name contains `:`, then **only** text preceding `:` is used for matching.
    * Example: if "GPS: General positioning system" is note name, then text is searched for "GPS" only
      as it brings more matcheds.
* Autolinking can be configured so that it performs **case insensitive search** for the first letters
  in note names.
    * Example: if "Stencils" is note name, then text is searched **also** for "stencils"
      as it brings more matcheds.
* Autolinking can be quickly toggled using menu `Knowledge/Autolink`.
     
## TaYR: Think as you Read
![TAYR](USER_DOCUMENTATION.tayr.png)

MindForger is able to **suggest relevant notes** as you browse and
read:

* relevant notes are computed for the note being currently **selected**
* relevant notes are shown in the **lower left corner** by `Associations` table
* similarity score in the `Associations` table indicates **relative relevancy** in %


In the screenshot above you can see relevant notes (lower left corner) for the selected
note `My 3D Printer MK2S by Prusa RESEARCH`.

See also: [think vs. sleep mode](#think-vs--sleep-mode)
## TaYW: Think as you Write
![TAYW](USER_DOCUMENTATION.tayw.png)

MindForger is able to **suggest relevant notes** as you write note
content in the editor:


* relevant notes are computed for the **word under the cursor**
* relevant notes are shown in the **lower left corner** by `Associations` table
* similarity score in the `Associations` table indicates **relative relevancy** in %


In the screenshot above you can see relevant notes (lower left corner) for the selected
word `graph` (notice cursor between letter `g` and `r` on the current line with light-gray background).
## TaYB: Think as you Browse
![Navigator](USER_DOCUMENTATION.knowledge-graph-navigator.png)

**Knowledge graph navigator** allows you to browse notebooks, notes, tags and other resources
in **visually**.

Navigator can be either activated using toolbar or using <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>k</kbd> keyboard
shortcut. It is **scope sensitive** e.g. if you activate navigator while viewing note, then this note
becomes central node of the visualization.

Knowledge graph can be **zoomed**, **shuffled** and its edgest can be (globally) stretched/shrinked.

_... how exactly it thinks and why it's useful_
## TaYS: Think as you Search
_...[semantic search - this feature is being implemented - RAG]..._


## Knowledge graph navigator
> _"I hear, and I forget; I see, and I remember." -- Chinese proverb_


## Scopes
MindForger works with two types of scopes:

* [Time Scope](#time-scope)
* [Tag Scope](#tag-scope)


### Time Scope
Use menu `Knowledge/Scope` or <kbd>Alt+k c</kbd> to configure **time** scope.

---

Consider the following situations:

* Over the years your employer company internal systems change and/or
  you work for a number of different employers. Each time there is 
  a different/better/stronger 
  Wifi authentication configuration (video conference
  setup, payslips system, etc.). Therefore in you memory (or in MindForger
  remarks) there are **multiple** how-tos, but you want to use
  only the **recent** want. At the same time you do not want to
  (explicitly) remove/purge the previous how-tos as they can be useful in different
  situations.

* You learn how to manually divide two long numbers as a child.
  Then you do **not** need this skill **for years** as you use calculator/computer.
  When you want to learn your child how to manually divide numbers,
  you have to find it (deep) in your memory.

This is where MindForger **time scope** functionality comes in - you can 
restrict the scope (notes working set) by **time**. For example:

* you work on a project and want to see only notes you modified **today**
* whenever you use MindForger you want to work with notes not older
  than **18 months**
* when reading/working with your employer internal systems how-to **notebook** you want to
  see only notes younger than **1 year**

In particular you can set **global** time scope:

* Notebooks listing: 
    * Only **noteboks** within given time scope (younger) will be shown.
* Add/forget notebook:
    * Notebooks can be added/forgotten.
* Notebook's note tree view: 
    * Only notes within given time scope will be shown.
      If note **is** within timescope and note's parent notes are **not**, then note **is**
      shown along with its parents (parents would be normally hidden). In other words, fresh note
      ensures its parents are shown.
* Add/remove note: 
    * Notes can be added/forgotten.
    * **IMPORTANT**: remember that note can be forgotten **along with its child notes** that can be
      hidden (if they didn't match time scope) i.e. you may delete notes you don't see.
* Promote/demote/up/down note:
    * Notes can be added/forgotten.
    * **IMPORTANT**: remember that these operations work on the **non-filtered* model i.e.
      you perform operation (e.g. up), nothing seems to happen, but the note was just moved above
      a hiddin note that is not in scope i.e. you refactor notes you don't see.
* Note refactoring:
    * Notes can be refactoring (to other notebook) and extracted.
    * **IMPORTANT**: remember that note can be refactored **along with its child notes** that can be
      hidden (if they didn't match time scope) i.e. you may move notes you don't see.
     
In particular you can set **note** specific time scope that overrides global time scope:

* ... behaviour is the same as above except that this setting has no effect on notebooks listing ...
### Tag Scope
Use menu `Knowledge/Scope` or <kbd>Alt+k c</kbd> to configure **tag(s)** scope.

---

Scoping using **tag(s)** allows you to limit notebook **working set** only
to notebooks having specified set of tags. It's useful when you work with
bigger MindForger repositoriers and you don't want to be distracted by
unrelated notebooks.

Scoping using tags can be combined (`AND`) with [scoping using time](#time-scope).
## Recognize what matters


### Named-entity recognition
![Image](USER_DOCUMENTATION.ner.png)

_This feature is being implemented._
### Semantic search and domains
_...[semantic search - this feature is being implemented - RAG]..._

Word embeddings based search, associations and navigation.


## Forgetting
> Motto: "Computers need to forget". -- [Viktor Mayer-Schönberger](http://blog.mindforger.com/2007/11/computers-need-to-forget.html)

Before I deep dive to MindForger features let me formulate
a few questions to explain the motivation behind 
forgetting/scoping related functionality:

* Do we forget or we simply don’t remember?
* When we forget?
* How and where exactly forgetting in our minds happens?
* If we remember something, can it be forgotten?
* Do we need to forget and why?

I believe that if a concept makes it to long term memory
(LTM), then it can be never forgotten. It’s in LTM and 
it always be there. The only question is how many 
association/links it has. In the worst case it may happen 
that there is no association path it it - it ends as an
island or orphan better said. If it’s not reminded or not 
used for long time, association can get weaker and weaker 
and such concepts is diving deeper and deeper to LTM. However,
it is always there. Thus it’s just about the lookup. 
According to my experience a strong emotional experience or 
return to the deeper paths of LTM (talking about your friends 
or family about your early childhood) helps to remind such
concepts and in the latter case even strongly bind them 
to upper level LTM (move them up in the memory) and 
refresh such memories so that you can remind them later 
much more easier.

If there would be no possibility of the selection of sensed
informations and all the sensing will be fixed in our 
memory, its capacity would be fully used very soon.

MindForger, as computer program, needs to forget. But
forgetting does **NOT** mean deleting of information.

MindForger maintains **all** the remarks you ever written
(see [limbo](#limbo)), but works with/shows only with 
a [scope](#time-scope) **configurable** by you.
### Limbo
[![v](https://img.youtube.com/vi/gtGbCdb_7c8/0.jpg)](https://www.youtube.com/watch?v=gtGbCdb_7c8)

MindForger does **not** **delete** notebooks - it moves them to a location called Limbo that
can be found in `${ACTIVE_MF_REPOSITORY}/limbo`. This is where you can delete Markdown
documents permanently.

MindForger, in its current implementation, **does** delete notes. They are not moved to a note Limbo.
If you use menu `Note/Delete`, then the note is deleted. 

Side note: I personally use CMS (Git) - I have full history of notebooks and notes. Tracking of
all notes would be useful, however HW resource consumption intensive. This is also
why I don't want to duplicate this (already sophisticated) functionality within MindForger.


# Productivity
MindForger aims to help you when you study, write a document/paper/article/book or
want to achieve a goal.

Therefore it enables you to...

* prioritize work on notebooks using **urgency** and **importance**
* helps you to decide what you do first and next using **Eisenhower matrix**
* track **progress** in %
* specify **deadlines** (for notes)
## Urgency and Importance
![Image](USER_DOCUMENTATION.importance-urgency-edit.png)

When creating (menu `Notebook/New`) or editing **notebook** (edit mode `More...` button) you
can specify:

* **importance** property ~ how important is the notebook
* **urgency** property ~ how important is (study/challenge/...) task related to notebook (or notebook content itself)

![Image](USER_DOCUMENTATION.importance-urgency-view.png)

These properties are in turn shown in **notebooks view** (menu `View/Notebooks`) and [Eisenhower matrix](#eisenhower-matrix).
### Eisenhower matrix
![Image](USER_DOCUMENTATION.eisenhower-matrix.png)


**Wikipedia**: [Eisenhower matrix](https://en.wikipedia.org/wiki/Time_management#The_Eisenhower_Method) stems from a quote attributed to Dwight D. Eisenhower: "I have two kinds of problems, the urgent and the important. The urgent are not important, and the important are never urgent."

Using the Eisenhower Decision Principle, tasks are evaluated using the criteria [important/unimportant](#urgency-and-importance) and [urgent/not urgent](#urgency-and-importance), and then placed in according quadrants in an **Eisenhower Matrix** (also known as an "Eisenhower Box" or "Eisenhower Decision Matrix"). Tasks are then handled as follows:

Tasks in

1. **Important/Urgent quadrant** are done immediately and personally e.g. crises, deadlines, problems.
1. **Important/Not Urgent quadrant** get an end date and are done personally e.g. relationships, planning, recreation.
1. **Unimportant/Urgent quadrant** are delegated e.g. interruptions, meetings, activities.
1. **Unimportant/Not Urgent quadrant** are dropped e.g. time wasters, pleasant activities, trivia.

This method is said to have been used by U.S. President Dwight D. Eisenhower.
## Organizers: tag-based aspects
[![v](https://img.youtube.com/vi/Tje2mso7jNY/0.jpg)](https://www.youtube.com/watch?v=Tje2mso7jNY)


### Eisenhower matrix on tags
![i](USER_DOCUMENTATION.eisenhower-matrix.png)

The **Eisenhower Matrix**, also known as the **Eisenhower Decision Matrix** or simply the **Eisenhower Box**, is a time management tool that helps prioritize tasks based on their urgency and importance. It is named after Dwight D. Eisenhower, the 34th President of the United States, who was known for his effective time management skills.

The matrix categorizes tasks into four quadrants:

1. **Urgent and Important** (Do First): These are the tasks that require immediate attention and have high priority. They should be done as soon as possible to avoid negative consequences or missed opportunities.

2. **Important**, but Not Urgent (Schedule): These tasks are important for long-term goals but do not require immediate action. They should be scheduled and given appropriate time and attention.

3. **Urgent**, but Not Important (Delegate): These tasks are time-sensitive but do not contribute significantly to your goals. They should be delegated to others if possible, to free up your time for more important tasks.

4. **Not Urgent and Not Important** (Eliminate): These tasks are low priority and do not contribute to your goals. They should be eliminated or minimized to make room for more important activities.

Using the Eisenhower Matrix helps in prioritizing tasks effectively, reducing procrastination, and ensuring that important goals are not overlooked. It encourages a focus on important tasks, enables better time allocation, and maximizes productivity.


### Kanban on Tags
[![v](https://img.youtube.com/vi/Tje2mso7jNY/0.jpg)](https://www.youtube.com/watch?v=Tje2mso7jNY)

**Kanban** is a project management methodology that originated from the Toyota Production System in the late 1940s. It is a visual system that helps teams track and manage their work. The word "Kanban" **translates** to "visual signal" or "card" in Japanese.

In Kanban, the work is represented as cards or sticky notes, which are placed on a board with different **columns** that represent the various **stages** of the workflow, such as **"To Do"**, **"In Progress"**, and **"Done"**. This provides a clear visual representation of the work in progress and allows team members to see what tasks are in each stage of development.

The key principles of Kanban include visualizing workflow, limiting work in progress, and focusing on continuous improvement. By visualizing the work, you can identify **bottlenecks** and areas for **improvement**.

MindForger allows you to create **Kanban boards** and organize [notes](GETTING_STARTED#note) to **columns** using [tags](#tags).


# Machine learning: NLP
> _"Artificial intelligence will overcome natural intelligence soon. However, natural stupidity can never be replaced by the artificial one." -- Jára da Cimrman_
## CSV export
![i](USER_DOCUMENTATION.export-workspace-to-csv.png)

You can export [workspace](GETTING_STARTED#workspace) to comma separated file (CSV):

1. open menu `Knowledge`
1. choose `Export` menu item
1. choose `CSV` sub-menu item
1. `Export Workspace to CSV` dialog is opened:
   - type in file name
   - choose whether you want to encode notebook [tags](#tags) using
     **one hot encoding** (OHE)
1. click <kbd>Export</kbd> to export the workspace


# Coaching
<!-- reuse any help / text that I have in GAE MindForger -->

(Auto) **coaching** is a self-improvement process where individuals provide themselves with guidance, support, and feedback to achieve personal or professional goals. It involves self-reflection, setting goals, creating action plans, and monitoring progress. 

Auto coaching usually incorporates various techniques like journaling, visualization, affirmations, and self-assessment tools to foster self-awareness, self-motivation, and personal growth. It is a proactive approach to personal development and can be done through books, online resources, or through the use of specific self-coaching methodologies.

MindForger can be used as an **auto coaching tool**.


## GROW model
![Image](USER_DOCUMENTATION.screenshot-grow-model.png)

The **GROW model** is a popular (auto) **coaching** framework that is used to structure a conversation or coaching session. GROW stands for **Goal**, **Reality**, **Options**, and **Way Forward**. The model helps individuals or teams set clear goals, explore the current reality, generate options for actions, and establish a plan to move forward. It is widely used in areas such as personal development, career coaching, and leadership coaching.

Use MindForger GROW model [stencil](#stencils) to create G.R.O.W. [notebook](GETTING_STARTED#notebook) with **questions** allowing you to efficiently use the G.R.O.W method.


## SMARTER goals
SMARTER goals is a framework used to set effective and measurable **goals**. It stands for:

1. **Specific**: Goals should be clear and well-defined. Avoid vague or general statements. Specify what exactly you want to achieve.

2. **Measurable**: Goals should be quantifiable so that progress can be easily tracked. Include specific criteria or indicators to measure success.

3. **Attainable**: Goals should be realistic and within reach. Consider the resources, skills, and time available to achieve the goal.

4. **Relevant**: Goals should be aligned with your overall objectives and have significance to your life or work. Ensure they are worthwhile and meaningful.

5. **Time-bound**: Goals should have a clear deadline or timeline. Set specific dates to create a sense of urgency and to keep yourself accountable.

6. **Evaluate**: Continuously monitor and evaluate progress towards your goals. Assess whether adjustments or improvements are needed.

7. **Readjust**: Adapt or readjust your goals as necessary, based on new information or changing circumstances. Remain flexible and open to revisions.


# Tools
MindForger tools:

* [CLI](#cli) 


## CLI
In certain situations, it is faster to use commands to navigate around the MindForger UI instead of using a mouse. In these cases, you can use the **command line interface** (CLI):

* activate CLI using one of the following options:
    - <kbd>Alt-x</kbd>
    - choose `View` menu, `CLI` sub-menu
* type `?` to get help
* type `/` to find [notebooks](GETTING_STARTED#notebooks) and [notes](GETTING_STARTED#note)
* type `@` to search internet sites like arXiv or Wikipedia for knowledge
* type `>` to run a command


# Cheatsheets
See MindForger cheetsheet(s):

* [Keyboard Shortcuts](#keyboard-shortcuts)
## Markdown cheatsheet
See [Markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


## MathJax cheatsheet
See [MathJax cheat sheet](#mathjax).


# Keyboard shortcuts
<!-- ... per-platform + explain how to navigate using ALT, suggest tooltips to determine shortcuts, list THE MOST IMPORTANT only here -->

Prefer menu based keyboard shortcuts which are self-documented e.g.

* <kbd>Alt+b n</kbd>
    * create new notebook
* <kbd>Alt+b e</kbd>
    * edit currently viewed notebook
* <kbd>Alt+n n</kbd>
    * create new note
* <kbd>Alt+n e</kbd>
    * edit currently viewed note
* ... and many others...


Editor:

* <kbd>Alt+Left</kbd>
    * ... save Note, leave editor and show rendered HTML.
* <kbd>Ctrl+g</kbd>
    * ... cancel editation and leave editor without saving

Views:

* <kbd>Ctrl+Shift+b</kbd>
    * ... find note**b**ook by name.
* <kbd>Ctrl+Shift+n</kbd> 
    * ... find **n**ote by name.
* <kbd>Ctrl+Shift+o</kbd>
    * ... show list of n**o**tebooks.
## Linux keyboard shortcuts
...


## macOS keyboard shortcuts
...


## Windows keyboard shortcuts
...


# Command line and man
For information on MindForger command line options read the manual page:

```shell
man mindforger
```
For command options see the help file:

```shell
$ mindforger --help

Usage: mindforger [options] [<directory>|<file>]
Thinking notebook.

Options:
  -t, --theme <theme>            Use 'dark', 'light' or other GUI <theme>.
  -c, --config-file-path <file>  Load configuration from given <file>.
  -v, --version                  Displays version information.
  -h, --help                     Displays this help.

Arguments:
  [<directory>|<file>]           MindForger repository or directory/file with
                                 Markdown file(s) to open
```
# Library
![i](USER_DOCUMENTATION.library-add.png)

<!--- example content, how to open it, link it from MD sections at the beginning of doc - list it here, awesome-markdown-repositories/ update and copy paste here, link and encourage to suggest -->

Library bring ability to index external PDF files and generate Notebooks which represent them in MindForger. Synchronization and removal of the library (directory with files) is supported as well.
