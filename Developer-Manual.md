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
- *ajax.js*
- *api.js*
- *auth.js*
- *delete.js*
- *index.js*
- *managerRoutes.js*
- *pay.js*
- *paymentRoutes.js*
- *userRoutes.js*

### Ajax.js
This router contains data endpoints to support frontend (forms, dropdowns etc).

| Method | Route | Description |
|:----------|:------|:-------|
|POST|**/register/response-1**|register form check for fields in tab 1
|POST|**/register/response-2**|register form check for fields in tab 2
|POST|**/register/response-3**|register form check for fields in tab 3
|POST|**/facility/timetable**|get timetable json from Date and Facility Id
|POST|**/facility/timetable**|get timetable json from Date and Facility Id
|POST|**/activities/timetable**|get a activities for a specific date given Date Obj
|GET|**/report/overall/activity/:id**|get overall activity stats
|POST|**/report/weekly/activity**|get weekly activity stats given a date interval



