  * Service Lifecycle    
Services have lifecycle methods like onCreate() and onDestroy()    
Services have no UI, so are not susceptivle to configuration changes like device rotation    

  * Types of services
AsyncTask is meant to be used for short tasks, but services are meant for longer services    

  * Foreground, Background -> Started Services 
Bound

  * Foreground service
Used when the service running must be made know to the user, (in a notification)    
Name can be confusing since they run while app is in the "background"    

  * Background service    
Used when user does not need to be notified, e.g. optimizing app storage usage    
Have restrictions, so often better to use JobScheduler or WorkManager    

  * Bound Service    
Bound to another component like an Activity or other Service    
Forms a client-server relationshop with the other component    

  * Broadcast Receiver (service 는 앱 UI 와 connection 이 없어서 사용)    
Used with LocalBroadcastManager to pass broadcasts from service    
Similar to using Handler to send messages from background threads    

  * IntentService    
Started with an Android Intent    
Responds via onHandleIntetn() method    
Runs on a background thread, unlike base Service class    
Destoryed when task is complete    