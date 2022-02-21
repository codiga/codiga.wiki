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

Codiga currently works for VS Code and JeteBrains. We would like to support more editors such as Neovim or Sublime Text and support the following ideas

 - Snippet search and insert: search and insert snippets within another code editor
 - Create and share snippets: create and share snippets with the Codiga community from a new IDE


### Add support for inserting snippets in online code editors with our Chrome PlugIn

Our current Google extension only supports snippets creation. We would like to support snippet insertion in online code editors such as GitHub, GitLab, Bitbucket, or replit. Adding support for snippet insertion helps developers find reusable code from their online IDE and be more efficient by searching and re-using great code snippets in their projects.

### Online Code Analysis using snippets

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