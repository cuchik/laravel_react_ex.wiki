This is a Front-end Guide, For project setup, we are follow React Boilerplate: 
https://github.com/react-boilerplate/react-boilerplate

### ### # There is Front-end Style Guide with our technical React + Laravel
**Current technicals:** React, redux, redux-saga, formik, yup, lodash, react-s-alert, react-bootstrap-table, immutable, jest, enzym, eslint, prettier, ... View package.json to have more detail

**Folder structure**: Now we are using **feature structure**, it means we will create 1 container folder with all of related files: container, component, reducer, actions, scss, sub folder (Base on React Boilerplate)

**We are using redux flow to control store and access to store from all components in our system.**

**FE rules:**

***
**Follow eslint and make code more and more clean**
1. Install eslint, prettier plugin (extension) in your Code Editor
    1. There are 3 extensions for VSCode:
        * https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig
        * https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint
        * https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode
    1. There are 2 packages for Sublime Text:
        * https://packagecontrol.io/packages/ESLint
        * https://packagecontrol.io/packages/JsPrettier
    1. If we use these plugin (extension), we should have setting to auto format base on eslint after save changed
1. Always **resolve eslint error or warning** before push code into Git Repo
***
**Unit Test**
1. We have example in some folders:
    1. utils/example.js -> test file is utils/tests/example.test.js
    2. containers/App/index.js -> test file is containers/App/tests/index.test.js
    3. containers/AdminPage/index.js -> test file is containers/AdminPage/tests/index.test.js
    4. containers/AdminUserPage/[actions, reducer, selsectors].js -> test files are containers/AdminUserPage/tests/[actions, reducer, selsectors].test.js
***
**We are using alias to import with absolute url.**

* We should use import **components/LoadingIndicator** instead of import ../../../components/LoadingIndicator
* Root folder is app. So we can use [Folder name] with [Folder name] is child level 1 of app folder.

***

**Tip for coding**
1. Try to **reuse existing component** instead of create new one. Keep in mind **do not break or make reused component change** that will effect to other page or component
1. If you must to create **new component**, you should create **new folder or new file** instead of add more and more HTMl line in parent component
1. You must to understand **stateless and stateful component**. It will help you create react component **quickly** and help your source code more clean and simple.
1. We will have utils folder to contain all util functions which we are using for our system.
1. If you must to use scss or **override** current scss in our system, **please consider to add new class** for your changed unless you want to change all related current styles.
1. We are using **scss**, so we should define **variables** to **reuse** on other scss files.
***
**Javascript**
1. Javascript coding convention, must to follow this coding styleguide: https://github.com/airbnb/javascript
1. Naming convention: use camelCase for variable, parameter, ...
    1. example: use variableTest instead of variable-test
***
**CSS**
1. CSS priority: we should follow css priority rule instead of using !important, follow this link to have more detail https://www.w3.org//TR/CSS21/cascade.html#important-rules
1. CSS naming conversion: Now we did not using styled classes for react, so we can not scope css for component, please consider to add 1 particular class wrapper your component to avoid effect to other component with conflict css.
1. CSS naming style: Use Hyphen Delimited Strings
    1. example: use .new-class{} instead of .newClass {}
***