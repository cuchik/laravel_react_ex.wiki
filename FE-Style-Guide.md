# There is Front-end Style Guide with our technical React + Laravel
**Current technicals:** React, redux, redux-thunk, formik, yup, axios, bootstrap, lodash, toastify, sass, react-select, react-input-mask, react-tabs, react-paginate.

**Folder structure**: Now we are using feature structure, it means we will create 1 container folder with all of related files: container, component, reducer, actions, scss, sub folder (for sub component)

**We are using redux flow to control store and access to store from all components in our system.**

**This is a Laravel project. Here are the steps for project setup**
1. git clone
2. make .env and set database configurations
3. composer install
4. php artisan migrate
5. php artisan key:generate
6. php artisan jwt:secret
7. php artisan storage:link

**Repo rules:**
1. You must branch off from the develop branch or any of the feature branch your working on.
2. Update develop branch before branch off.
3. Always create a separate branch for each task.
4. Try to avoid partial PR for a task and submit full PR for a task. Also post your PR in Ventive task.
5. Git push your daily work to remote branch to avoid any work lost.
6. Do not install any libraries or packages without confirmation
7. You must follow standards already in place in the Repository

**FE rules:**
1. Try to reuse existing component instead of create new one. Keep in mind do not break or make reused component change that will effect to other page or component
2. If you must to create new component, you should create new folder or new file instead of add more and more HTMl line in parent component
3. Use redux, action, reducer and store everywhen you must to call api to backend.
4. In your component, if you want to call api to get data from backend, you should take a look at 'componentDidMount' of 'App.js' file to check your api is called or not. Because now, we will call some basic and reusable apis at 'App.js' to reduce http request. It means all of response data from this file will be store on reducer, and you can get it back at your component easier.
5. In your component, if api which you are going to call is not called at 'App.js', please consider that we should call it at 'App.js' or not. Now we have some apis will be call at 'App.js', however we should think about it 1 more time to have best performance, because if you call a lot of apis on 'App.js', our app will be slow at the first time we access into this app.
6. Now we have Shared folder, Shared folder will contain share action, reducer and component. Shared action and reducer are which we will use at more components or pages (it means it is reusable). Share component is some component which we will use at more components and pages.
7. Now we have Base folder, Base folder will contain unit component, we should have more unit component to reuse at more places. Unit component is smallest and stateless component. For now, Base folder had form fields component, we should add more into this folder to reuse for our system.
8. You must to understand stateless and stateful component. It will help you create react component quickly and help your source code more clean and simple.
9. We will have utils folder to contain all util functions which we are using for our system.
10. If you must to use scss or override current scss in our system, please consider to add new class for your changed unless you want to change all related current styles.
11. CSS naming conversion: Now we did not using styled classes for react, so we can not scope css for component, please consider to add 1 particular class wrapper your component to avoid effect to other component with conflict css.
12. CSS naming style: Use Hyphen Delimited Strings
    1. example: instead of .newClass {}, we should you .new-class{}
12. The example which you can take a look and follow our current logic:
    1. New Order Form page (components/Order/NewOrderForm.js)
    2. My Account page (components/Account/MyAccount.js)
    3. Buyer Information page (components/Account/BuyerInformation.js)