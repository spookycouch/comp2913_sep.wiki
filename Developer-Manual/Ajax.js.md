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
|GET|**/data/activity/all**|get all activities
|GET|**/data/facility/all**|get all facilities
|GET|**/report/overall/facility/:id**|get overall facility stats given id
|POST|**/report/weekly/facility/:id**|get weekly facility stats given a date interval






