If you are interested in contributing, welcome! This app is still very new, there's lots of places need to be worked on, lots of refactor opportunities and lots of new feature can be added. To get started, take a look at the Issues page and feel free to tackle any of the open issues. For first timers, we use the label `good first issue` to identify small, easy issues to help you get started.

## Code of Conduct
Before you begin, please read the [code of conduct](https://github.com/Yamazaki93/MetroGit/blob/master/CODE_OF_CONDUCT.md) to help promote a welcome, inclusive and fun environment.

## Submitting Issues
Before submitting an issue, please search for existing ones and utilize them as much as possible. 
Also, consider using the issue templates to help format your issues. The templates are just recommendations, as long as the issue is descriptive, clear and concise, it's acceptable.

Please kindly contribute, submit issues in English.

Any duplicated issues will be closed with link to possible duplication and any non-descriptive, confusing issues will be closed.

## Always an Improvement
The following tasks are always welcomed and you don't need to open a separate issue. 

 - Add tests (provided that the test are testing meaningful areas)
 - Documentation (either to the wiki page, or in the code base)

## Architecture
Before you code anything, it is good to know how this app is laid out. This help you put the right code in the right place and accelerate your PR's approval.

From a high level, the app is separated into frontend and backend.
 - Frontend (located in `app/frontend`, it's a standalone angular app that deals with UI related logics, presentation and issuing command to the backend)
 - Backend (located in different folders under `app`, each folder is intended to be a separated module that have contained functionalities, e.g. jira-integration folder deals with integration with JIRA, such as updading JIRA issue, adding JIRA comments etc)

### Communication
Communication between front and back are done with Electron Interprocess Communication (IPC) (read more about electron IPC [here](https://electronjs.org/docs/tutorial/application-architecture). Specifically, it uses sync and async message sending mechanism.

Message format generally follows this: `Module-Operation`

### Frontend
The main frontend code is located in `/app/frontend/src/app`
The angular frontend separates into different modules that deal with separate areas of functionalities. 
 - `Core` module contains central functionality of the app, basically what the user sees when the app opens up is in core module
 - `Settings` module deals with settings pages (that's the cog icon in the bottom left)
 - `JIRA` module deals with JIRA operations, all JIRA related components, services lives here
 - `Infrastructure` module provides services and components to other modules. An example would be the `electron-service` where electron's IPC capability is wrapped in angular service

### Backend
The backend code handles all the operations relating to repository and sends requests to various integration services, they are just straight JS module that are all hooked up in `main.js`
