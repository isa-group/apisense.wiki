To make changes to the APISense frontend, the code must be edited in the frontend folder.

To update the changes the following command must be executed from frontend folder:

`ng build`

In order to work with APISense middleware and test it at the same time in an external service, the middleware can be loaded directly from the APISense project folder, for example:

`app.use(require('C:/Users/Ale/Desktop/Desk/ISA/APISENSE/middleware')())`