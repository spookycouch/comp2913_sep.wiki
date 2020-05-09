We examine the project structure:

| File/folder | Description |
|:----------|:------|
|**node_modules/**|Locally saved NodeJS libraries 	
|**models/**|Data models definition directory, including db interface
|**src/**|Assets directory: less, css, js, images
|**modules/**|Data models implementation directory
|**views/**|UI Templates directory
|**routes/**|Routing modules directory
|**app.js**|Project Init, defining routes, http ports, libraries
|**package-lock.json**|Support Node Project file
|**package.json**|Node project file with details, dependencies, scripts
|**Procfile**|Heroku config file
|**.gitignore**|git config file to avoid adding non relevant folders/files to the repo

We focus on the **routes/** folder containing the following routers:
- [Ajax.js](ajax.js)
- [Api.js](api.js)
- [Delete.js](delete.js)
- [Index.js](index.js)
- managerRoutes.js
- pay.js
- paymentRoutes.js
- userRoutes.js

