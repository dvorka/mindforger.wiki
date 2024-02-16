# Table of Contents
<!-- Hint: links must NOT have .md extension as with .md is shown source of the page -->

<!-- wiki file -->
**Getting started**:

* [Basics](#basics)
    * [Workspace](Getting-started#workspace)
    * [Notebook](Getting-started#notebook)
    * [Note](Getting-started#note)
* [Create Workspace](Getting-started#create-workspace)
    * [Create Notebook](Getting-started#create-notebook)
        * [Create Note](Getting-started#create-note)
        * [Edit Note](Getting-started#edit-note)
        * [Fix Grammar with Wingman](Getting-started#fix-grammar-with-wingman)
* [Notes Outliner](Getting-started#notes-outliner)
* [Find Note](Getting-started#find-note)
* [Delete Notebook](Getting-started#delete-notebook)
* [Video tutorials](Getting-started#video-tutorials)
    * Video: [Getting started](https://www.youtube.com/watch?v=PlW2e1X3O-I)
    * Video: [First steps](https://www.youtube.com/watch?v=UR49y3uNurs)

<!-- wiki file -->
**About**:

* [Why MindForger?](About#why-mindforger)
    - [Unique](About#unique)
    - [Inspired by human mind](About#inspired-by-human-mind)
    - [Open, free and fast](About#open--free-and-fast)
* Presentations: 
    - Prezi: [Thinking notebook](https://prezi.com/view/pMJ7bmdpTYDBi7nMKFdU/)
* [History](History)
    - [RDF Spiders](History#rdf-spiders)
	- [MindRaider](History#mindraider)
	- [Coaching Notebook](History#coaching-notebook)
	- [MindForger](History#mindforger)
* [In the news](About#in-the-news)
* [Bugs and feature requests](About#bugs-and-feature-requests)
* [Community](About#community)

<!-- wiki file -->
**Installation**:

* [Install](Installation)
    - [macOS](Installation#macos)
    - [Windows](Installation#windows)
    - [Ubuntu](Installation#ubuntu)
    - [Debian](Installation#debian)
    - [Fedora](Installation#fedora)
    - [FreeBSD](Installation#freebsd)
    - [Arch Linux](Installation#arch-linux)
    - [NixOS](Installation#nixos)
    - [openSUSE](Installation#opensuse)
    - [WSL](Installation#wsl)
* [Configure](Installation#configure)
    - [Appearance and themes](Installation#appearance-and-themes)
    - [Custom HTML Preview CSS](Installation#custom-html-preview-css)
    - [Spell check](Installation#spell-check)
    - [Think vs. Sleep mode](Installation#think-vs--sleep-mode)
* [Releases](Installation#releases)
* [Changelog](Installation#changelog)
* [Nightly builds](Installation#nightly-builds)

<!-- wiki file -->
**User documentation**:

* [Basics](Getting-started#basics)
    - [Workspace](Getting-started#workspace)
    - [Notebook](Getting-started#notebook)
    - [Note](Getting-started#note)
* [Knowledge manager](User-documentation#knowledge-manager)
    - New Notebook
    - Open existing Notebook
    - Edit Notebook and it's description
    - Deprecate Notebook and Limbo
* [Wingman](User-documentation#wingman) @ LLM
    * [Wingman LLM provider configuration](User-documentation#wingman-llm-provider-configuration)
* [Markdown editor](User-documentation#markdown-editor)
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
        - [Math](User-documentation#math)
        - Diagrams
        - Interesting documents and examples
    - [Live preview](User-documentation#live-preview)
    - [Outlineing](User-documentation#outliner)
    - Spellcheck
* Markdown IDE
    - Templates
    - Refactoring
    - Cloning
    - Link completion
* [Search](Getting-started#find-note)
    - Find . by .
    - Full text search (scope)
    - Recent
* Thinking notebook
    - [Workspace](Getting-started#workspace)
    - Metadata
        - Tags
        - Statistics (RW)
        - Deadlines
        - Progress
        - Types (thing)
    - [Auto-linking](User-documentation#auto-linking)
    - [Think as you Browse](User-documentation#tayb--think-as-you-browse)
    - [Think as you Read](User-documentation#tayr--think-as-you-read)
    - [Think as you Write](User-documentation#tayw--think-as-you-write)
    - Associations
    - [Scopes](User-documentation#scopes)
        - Time-based scopes
        - Tag-based scopes
    - [Knowledge graph navigator](User-documentation#knowledge-graph-navigator)
    - [Limbo](User-documentation#limbo)
* Study tools
    - [Kanban on Tags](User-documentation#kanban-on-tags)
    - [Eisenhower matrix](User-documentation#eisenhower-matrix)
* [Coaching](User-documentation#coaching)
    - [GROW model](User-documentation#grow-model)
* Integrations
    - Mobile phone (Git)
* [Machine learning: NLP](User-documentation#machine-learning--nlp)
    - [CSV export](User-documentation#csv-export)
        - [Tags OHE](User-documentation#csv-export)
* Tooling
    - [CLI](User-documentation#cli)
* Configuration
    - Appearance themes
    - Fonts
    - Spellcheck
    - AA poller
* [Credits](User-documentation#credits)

<!-- wiki file -->
**Developer documentation**: 

* [Contribute](Developer-documentation#contribute)
* [Build](Installation#build-from-source-code)
    - [Build on macOS](Installation#build-on-macos)
    - [Build on Windows](Installation#build-on-windows)
    - [Build on Ubuntu](Installation#build-on-ubuntu)
    - [Build on Debian](Installation#build-on-debian)
    - [Build on Fedora](Installation#build-on-fedora)
    - [Build on Gentoo](Installation#build-on-gentoo)
    - [Build on NixOS](Installation#build-on-nixos)
    - [Build on WSL](Installation#build-on-wsl)
    - [Build and run Docker](Installation#docker)
* Development environment
    - [Linux development environment](Developer-documentation#linux-development-environment)
    - [Windows development environment](Developer-documentation#windows-development-environment)
    - macOS development environment
* Automation
    - Makefile and build/ directory
* [Continuous Integration (CI)](Developer-documentation#continuous-integration--ci)
    - [GitHub Actions](Developer-documentation#github-actions)
    - [AppVeyor](Developer-documentation#appveyor)
    - nightly builds: [.dmg](https://github.com/dvorka/mindforger/actions/workflows/build_macos.yml) | [Win installer](https://ci.appveyor.com/project/dvorka/mindforger) 
* Implementation
    - Incremental Markdown recursive descent parser
    - Magnets and rubbers: Force-directed Graph
    - [Model View Presenter front-end pattern](Developer-documentation#model-view-presenter)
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
* [FAQs](FAQs)
