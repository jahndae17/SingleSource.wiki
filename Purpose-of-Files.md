### Purpose of files in the main folder
|Page|Description|
|-|-|
|.DS_Store          | System file created by MacOS|
|.eslintrc.cjs      | Adds linting. ThatOpen has modified this linting to account for imported packages like Vite (Vite is a frontend build tool) which was used for the builder|
|.gitignore         | Details which files github should ignore for version control|
|.nojekyll          | Removes jekyll, a tool which transforms plain text content—typically written in Markdown, HTML, or Liquid templates—into fully functional static websites|
|.yarnrc.yml        | A javascript package manager originally developed by the collaboration of several large tech companies including Meta & Google|
|index.html         | Each index.html serves as the default landing page for its respective folder ([Why Multiple index.html pages in a repo?](https://github.com/jahndae17/SingleSource/wiki/Why-multiple-index.html-pages-throughout-the-repository%3F))|
|jest.config.ts     | TypeScript-based configuration file for https://jestjs.io/, a popular JavaScript testing framework|
|package-lock.json  | Dependency Tree Locking for the exact versions of packages installed with npm in [Node.js](https://github.com/jahndae17/SingleSource/wiki/What-is-Node.js%3F) projects|
|package.json       | central configuration file for any Node.js project. It serves as a manifest that defines the project's metadata, dependencies, scripts, and configuration settings |
|reviewpad.yml      | Configuration file for [Reviewpad](https://github.com/jahndae17/SingleSource/wiki/What-is-Reviewpad%3F)|
|tsconfig.jest.json | Typescript Compiler Configuration [How do tsconfig.jest.json and jest.config.ts differ?](https://github.com/jahndae17/SingleSource/wiki/What-is-the-difference-between-tsconfig.jest.json-and-jest.config.ts%3F)|
|vite.config-examples.ts | 
|yarn.lock          | File for yarn (mentioned above) which records the exact versions of every installed package and the dependency tree, including nested dependencies|