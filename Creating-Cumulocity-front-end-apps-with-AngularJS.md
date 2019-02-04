For more complete walkthrough, see:
[https://cumulocity.com/guides/web/web-sdk-for-plugins/#hello-world](https://cumulocity.com/guides/web/web-sdk-for-plugins/#hello-world)  

### Create the application project by:  

Creating a new folder with an arbitrary name.  
Creating a "cumulocity.json" file inside this folder, representing our application manifest.  
Running the command "npm init" to create a new "package.json" file.  
Running the command "c8y install latest" to get the latest core plugins.  

### Fill out the application manifest  

 (the "cumulocity.json" file inside our root folder) with information about our Cumulocity application, such as its name, key, URL and dependencies. For this 

### Create the application in your tenant  

`c8y deploy:app <appContextPath>`  
You will be asked for the name and base url of your tenant, as well as your username and password. After deploying your application, it appears in the "Own applications" menu of the "Administration" application.  

### Test your application


