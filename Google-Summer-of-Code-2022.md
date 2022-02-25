# How to write a good Proposal

## About Codiga

Codiga helps developers write better code faster. The company develops a coding assistant that lets developers create and share code snippets with other developers for 15+ languages. All editor's plugins are open-source and available publicly on GitHub.

## Projects

We encourage you to participate in the following projects

 - [VS Code plugin](https://github.com/codiga/vscode-plugin)
 - [JetBrains plugin](https://github.com/codiga/jetbrains-plugin)
 - [Chrome Extension](https://github.com/codiga/chrome-extension)

## Project ideas suggestion

### Support new editors: support of the Coding Assistant for neovim, Sublime Text, etc.

#### Description

Codiga currently works for VS Code and JetBrains. We would like to support more editors such as Neovim or Sublime Text and support the following ideas

 - Snippet search and insert: search and insert snippets within another code editor
 - Create and share snippets: create and share snippets with the Codiga community from a new IDE

#### Expected Outcomes

Have a working plugin for either Sublime Text or NeoVim. The plugin should be able to support at least three features

 - quick insert of snippet in the IDE using shortcuts
 - search of recipes in the IDE
 - list of all recipe with all shortcuts

#### Skills required/preferred

 - Sublime Text plugin: Python
 - Neovim Plugin: Lua and Rust

#### Possible Mentors

[Julien Delange](https://www.linkedin.com/in/juli1/)

#### Project Size

350 hours

#### Difficulty

Hard

### Reusable code libraries/snippets for frontend developers

#### Description

Codiga is a platform that helps developers share reusable code snippets. The platform has thousands of code snippets today but is lacking great reusable code blocks for frontend developers. The goal of this project is to write libraries of reusable code snippets for frontend developers and target at least 2 major frontend frameworks.

#### Expected Outcomes

Deliver a set of 200 open-source reusable code blocks that can be imported by any developers working with JavaScript/TypeScript and using major frontend frameworks.

#### Skills required/preferred

 - JavaScript and TypeScript experience
 - Experience with at least two of these frameworks: Angular, React, NextJs, Remix

#### Possible Mentors

[Jose Romero](https://www.linkedin.com/in/%F0%9F%92%BB-jose-romero-02003011a/)

#### Project Size

175 hours

#### Difficulty

Easy


### Add support for inserting snippets in online code editors with our Chrome extension

#### Description

Our current Google extension only supports snippets creation. We would like to support snippet insertion in online code editors such as GitHub, GitLab, Bitbucket, or replit. Adding support for snippet insertion helps developers find reusable code from their online IDE and be more efficient by searching and re-using great code snippets in their projects.


#### Expected Outcomes

Be able to insert a snippet in any textarea and also [CodeMirror instances](https://codemirror.net/) using Chrome. The user can input text in a textarea and the plugin suggests snippets based on the user inputs.

#### Skills required

 - Required: TypeScript, a good understanding of the DOM
 - Bonus point if you have experience working on Chrome extensions.

#### Possible Mentors

[Jose Romero](https://www.linkedin.com/in/%F0%9F%92%BB-jose-romero-02003011a/)

#### Project Size

175 hours

#### Difficulty

Medium

### Online Code Analysis using snippets

#### Description

Users can define their own snippets (either public or private) with their teams. We can use these snippets to define the "good coding practices" and what team should be using in their codebase. We can develop an algorithm to detect if a developer is correctly using a snippet or missing any critical information.

For example, if a Python snippet is defined as us

```
with open("myfile.txt", "r"):
  ...
```

And a user is using the following code

```
with open("myfile.txt"):
  ...
```

we can then detect the second argument is missing and warn the user they may have missed one argument.


#### Expected Outcomes

Have a working version of the analyzer for either TypeScript or Python. The program should be written in such a way that it produces a list of errors based on the input code and the reference code.

The result should only support one language.

#### Skills required

 - Good understanding of program analysis: what is static analysis, what is an AST, etc.
 - Knowledge in parser, lexer, syntax analysis
 - Prior experience with parser such as ANTLR.

#### Possible Mentors

[Julien Delange](https://www.linkedin.com/in/juli1/)

#### Project Size

350 hours

#### Difficulty

Hard

## How to write a good proposal

 - **Mandatory sections**: have the following sections
   - *Project Title*: What is the title of the proposal
   - *Project Description*: Few paragraphs (between 150 to 250 words) of what the project consists of
   - *Technology*: tech stack (languages, libraries) you will be used to implement the project
   - *Relevant Experience*: your relevant experience about the proposal you are doing (e.g. familiarity with the technology, libraries, languages, etc.).
 - **Clear description**: explain clearly the scope of your project: what are the features being delivered and what are the features out of the GSOC scope.
 - **Milestones**: write weekly project milestones so that you have a good idea of when each feature will be delivered. Do not under-estimate the efforts as each feature needs to be tested
 - **Tech Stack**: describe the languages, libraries you will be using to complete this project. Explain why you are using these technologies and if you have experience with it.
 - **Experience**: tell us why you are the best person to complete this project and why you will be successful. We want to know your experience on the project you propose, select candidates that are excited about our mission 


## Participation

We want you to be part of our community and work with us. You will work with the Codiga team through your project. We will invite you to our Slack channel and even write about your project on our blog.