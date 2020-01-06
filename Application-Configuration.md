The configuration comes from two sources.

## Run-time code in the custom modules
In the application startup code you can set the values of any settings values programatically. This is done before any custom code is executed.

To do this add some code to the constructor in your custom module file.

```  
constructor(appSettingsService: AppSettingsService) {
    appSettingsService.setValue(AppSettings.errorLogConsole , true);  
    appSettingsService.setValue(AppSettings.errorLogServer , true);  
    appSettingsService.setValue(AppSettings.errorShowUser , true);  

    appSettingsService.setValue(AppSettings.showProfileSetting , true);
    appSettingsService.setValue(AppSettings.showProfilePicture , true);
}
```
## Configuration coming from nodeAPI calls
A call is made to the defined nodeAPI back end which will respond with any values defined in the database. These values overwrite the values defined in the run-time code above.


