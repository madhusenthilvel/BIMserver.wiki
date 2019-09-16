Creating your first project and uploading a sample IFC.

1. After the server is up and running, open http://localhost:8082 on your browser. You should see a screen like this. ![bimserver_startup scree](https://user-images.githubusercontent.com/19365813/64963575-c6e4f380-d899-11e9-9e19-19a882145471.PNG)

1. In the Web Modules, select **bimviews**, which takes you to the web GUI of BIMview.ws
1. In the Project Menu, Select _New Project_. Fill in the details and change IFC versions as required. Finish up the process by clicking _Add_.
![bimserver_new project](https://user-images.githubusercontent.com/19365813/64964893-4b387600-d89c-11e9-80df-ec9349b74adb.PNG)

1. The project will be created and loaded in BIMvie.ws GUI now. 
1. In the left panel, click on the drop down box, and click on _Checkin_ option.
![bimserver_checkin](https://user-images.githubusercontent.com/19365813/64965458-550ea900-d89d-11e9-8b3f-6022cc266574.PNG)

1. A new box opens, where IFC files can be selected. Use the _Choose File_ option for loading your IFC file, and the appropriate "Deserializer" will be automatically selected. Use the _Checkin new revision_ button to load this file.
![bimserver_selectifc](https://user-images.githubusercontent.com/19365813/64965786-e8e07500-d89d-11e9-8660-fa5804d364a1.PNG)

1. If no errors, then you should be able to see the model being loaded.![bimserver_loading](https://user-images.githubusercontent.com/19365813/64966413-0530e180-d89f-11e9-900c-e49bb41653ba.PNG)

1. After the model is loaded, in the BIMvie.ws left panel, click on the IFC viewer->[ProjectName]->.....->[View name].
You should be able to see specific views in your IFC file. Click on the "eye" symbol for any view, and the model will be displayed. ![bimserver_viewifc](https://user-images.githubusercontent.com/19365813/64966705-9011dc00-d89f-11e9-94c8-d108646974e0.PNG)