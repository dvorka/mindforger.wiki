# Table of Contents
<!-- Hint: links must NOT have .md extension as with .md is shown source of the page -->

<!-- wiki file -->
**Getting started**:

* [Basics](#basics)
    * [Workspace](GETTING_STARTED#workspace)
    * [Notebook](GETTING_STARTED#notebook)
    * [Note](GETTING_STARTED#note)
* [Create Workspace](GETTING_STARTED#create-workspace)
    * [Create Notebook](GETTING_STARTED#create-notebook)
        * [Create Note](GETTING_STARTED#create-note)
        * [Edit Note](GETTING_STARTED#edit-note)
        * [Fix Grammar with Wingman](GETTING_STARTED#fix-grammar-with-wingman)
* [Notes Outliner](GETTING_STARTED#notes-outliner)
* [Find Note](GETTING_STARTED#find-note)
* [Delete Notebook](GETTING_STARTED#delete-notebook)
* [Video tutorials](GETTING_STARTED#video-tutorials)
    * Video: [Getting started](https://www.youtube.com/watch?v=PlW2e1X3O-I)
    * Video: [First steps](https://www.youtube.com/watch?v=UR49y3uNurs)

<!-- wiki file -->
**About**:

* [Why MindForger?](ABOUT#why-mindforger)
    - [Unique](ABOUT#unique)
    - [Inspired by human mind](ABOUT#inspired-by-human-mind)
    - [Open, free and fast](ABOUT#open--free-and-fast)
* Presentations: 
    - Prezi: [Thinking notebook](https://prezi.com/view/pMJ7bmdpTYDBi7nMKFdU/)
* [History](HISTORY)
    - [RDF Spiders](HISTORY#rdf-spiders)
	- [MindRaider](HISTORY#mindraider)
	- [Coaching Notebook](HISTORY#coaching-notebook)
	- [MindForger](HISTORY#mindforger)
* [In the news](ABOUT#in-the-news)
* [Bugs and feature requests](ABOUT#bugs-and-feature-requests)
* [Community](ABOUT#community)

<!-- wiki file -->
**Installation**:

* [Install](INSTALLATION)
    - [macOS](INSTALLATION#macos)
    - [Windows](INSTALLATION#windows)
    - [Snap](INSTALLATION#snap)
    - [Ubuntu](INSTALLATION#ubuntu)
    - [Debian](INSTALLATION#debian)
    - [Fedora](INSTALLATION#fedora)
    - [FreeBSD](INSTALLATION#freebsd)
    - [Arch Linux](INSTALLATION#arch-linux)
    - [NixOS](INSTALLATION#nixos)
    - [openSUSE](INSTALLATION#opensuse)
    - [WSL](INSTALLATION#wsl)
* [Configure](INSTALLATION#configure)
    - [Appearance and themes](INSTALLATION#appearance-and-themes)
    - [Custom HTML Preview CSS](INSTALLATION#custom-html-preview-css)
    - [Spell check](INSTALLATION#spell-check)
    - [Think vs. Sleep mode](INSTALLATION#think-vs--sleep-mode)
* [Releases](RELEASES)
* [Changelog](INSTALLATION#changelog)
* [Nightly builds](INSTALLATION#nightly-builds)

<!-- wiki file -->
**User documentation**:

* [Basics](GETTING_STARTED#basics)
    - [Workspace](GETTING_STARTED#workspace)
    - [Notebook](GETTING_STARTED#notebook)
    - [Note](GETTING_STARTED#note)
* [Knowledge manager](USER_DOCUMENTATION#knowledge-manager)
    - New Notebook
    - Open existing Notebook
    - Edit Notebook and it's description
    - Deprecate Notebook and Limbo
* [Wingman](USER_DOCUMENTATION#wingman) @ LLM
    * [LLM provider configuration](USER_DOCUMENTATION#llm-provider-configuration)
* [Markdown editor](USER_DOCUMENTATION#markdown-editor)
    - From Markdown to MindForger
        - Markdown document
        - Document ~ Notebook
        - Section ~ Note
    - Open Markdown file
    - New Markdown file
    - Open directory with Markdowns
        - Example Markdown content
    - Markdown
        - Markdown cheat sheet and specification
        - `Format` menu
        - Images
        - Links
        - [Math](USER_DOCUMENTATION#math)
        - Diagrams
        - Interesting documents and examples
    - [Live preview](USER_DOCUMENTATION#live-preview)
    - [Outlineing](USER_DOCUMENTATION#outliner)
    - Spellcheck
* Markdown IDE
    - Templates
    - Refactoring
    - Cloning
    - Link completion
* [Search](GETTING_STARTED#find-note)
    - Find . by .
    - Full text search (scope)
    - Recent
* Thinking notebook
    - [Workspace](GETTING_STARTED#workspace)
    - Metadata
        - Tags
        - Statistics (RW)
        - Deadlines
        - Progress
        - Types (thing)
    - [Auto-linking](USER_DOCUMENTATION#auto-linking)
    - [Think as you Browse](USER_DOCUMENTATION#tayb--think-as-you-browse)
    - [Think as you Read](USER_DOCUMENTATION#tayr--think-as-you-read)
    - [Think as you Write](USER_DOCUMENTATION#tayw--think-as-you-write)
    - Associations
    - [Scopes](USER_DOCUMENTATION#scopes)
        - Time-based scopes
        - Tag-based scopes
    - [Knowledge graph navigator](USER_DOCUMENTATION#knowledge-graph-navigator)
    - [Limbo](USER_DOCUMENTATION#limbo)
* Study tools
    - [Kanban on Tags](USER_DOCUMENTATION#kanban-on-tags)
    - [Eisenhower matrix](USER_DOCUMENTATION#eisenhower-matrix)
* [Coaching](USER_DOCUMENTATION#coaching)
    - [GROW model](USER_DOCUMENTATION#grow-model)
* Integrations
    - Mobile phone (Git)
* [Machine learning: NLP](USER_DOCUMENTATION#machine-learning--nlp)
    - [CSV export](USER_DOCUMENTATION#csv-export)
        - [Tags OHE](USER_DOCUMENTATION#csv-export)
* Tooling
    - [CLI](USER_DOCUMENTATION#cli)
* Configuration
    - Appearance themes
    - Fonts
    - Spellcheck
    - AA poller
* [Credits](CREDITS)

<!-- wiki file -->
**Developer documentation**: 

* [Contribute](DEVELOPER_DOCUMENTATION#contribute)
* [Build](INSTALLATION#build-from-source-code)
    - [Build on macOS](INSTALLATION#build-on-macos)
    - [Build on Windows](INSTALLATION#build-on-windows)
    - [Build on Ubuntu](INSTALLATION#build-on-ubuntu)
    - [Build on Debian](INSTALLATION#build-on-debian)
    - [Build on Fedora](INSTALLATION#build-on-fedora)
    - [Build on Gentoo](INSTALLATION#build-on-gentoo)
    - [Build on NixOS](INSTALLATION#build-on-nixos)
    - [Build on WSL](INSTALLATION#build-on-wsl)
    - [Build and run Docker](INSTALLATION#docker)
* Development environment
    - [Linux development environment](DEVELOPER_DOCUMENTATION#linux-development-environment)
    - [Windows development environment](DEVELOPER_DOCUMENTATION#windows-development-environment)
    - macOS development environment
* Automation
    - Makefile and build/ directory
* [Continuous Integration (CI)](DEVELOPER_DOCUMENTATION#continuous-integration--ci)
    - [GitHub Actions](DEVELOPER_DOCUMENTATION#github-actions)
    - [AppVeyor](DEVELOPER_DOCUMENTATION#appveyor)
    - nightly builds: [.dmg](https://github.com/dvorka/mindforger/actions/workflows/build_macos.yml) | [Win installer](https://ci.appveyor.com/project/dvorka/mindforger) 
* Implementation
    - Incremental Markdown recursive descent parser
    - Magnets and rubbers: Force-directed Graph
    - [Model View Presenter front-end pattern](DEVELOPER_DOCUMENTATION#model-view-presenter)
    - NLP: stemmer, lexicon and bag of words
    - Repository layout specification
    - Outline document format specification (Markdown hosted DSL)
    - Localization
    - API reference (dOxygen generated documentation @ www.mindforger.com)
* Licensing
    - [MindForger license](https://github.com/dvorka/mindforger/blob/master/LICENSE)
    - [3rd party dependencies licenses](https://github.com/dvorka/mindforger/tree/master/licenses)
* Testing
    - Library unit tests
    - Frontend testing
* Packaging
    - Packaging flow and build environments (CI + VMs)
        - GitHub Actions (macOS Disk ImaGe, Linux tarball)
        - AppVeyor (Windows installer)
* Conventions and best practices
    - Branching conventions
    - Code format conventions
* [Security policy](https://github.com/dvorka/mindforger/blob/master/SECURITY)

<!-- wiki file -->
**Frequently Asked Questions**
* [FAQs](FAQS)
