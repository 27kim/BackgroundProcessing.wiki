  * Service Lifecycle    
Services have lifecycle methods like onCreate() and onDestroy()    
Services have no UI, so are not susceptivle to configuration changes like device rotation    

  * Types of services    
AsyncTask is meant to be used for short tasks, but services are meant for longer services    

  ** Foreground, Background -> Started Services   
  ** Bound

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

```
//intent service 시작
        fun startActionDownload(context: Context, param: String) {
            val intent = Intent(context, DownloadIntentService::class.java).apply {
                action = ACTION_DOWNLOAD
                putExtra(EXTRA_URL, param)
            }
            context.startService(intent)
        }

//intent service 처리
    override fun onHandleIntent(intent: Intent?) {

        when (intent?.action) {
            ACTION_DOWNLOAD -> {
                handleActionDownload(intent.getStringExtra(EXTRA_URL))
            }
        }
    }

//broadcast send
    private fun broadcastDownloadComplete(param: String) {
        val intent = Intent(DOWNLOAD_COMPLETE)
        intent.putExtra(DOWNLOAD_COMPLETE_KEY, param)
        LocalBroadcastManager.getInstance(applicationContext).sendBroadcast(intent)
    }

//broadcast receive
    private val receiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context?, intent: Intent?) {
            val param = intent?.getStringExtra(DownloadIntentService.DOWNLOAD_COMPLETE_KEY)
            Log.i("SongFragment", "Received broadcast for $param")
            if (SongUtils.songFile().exists()) {
                playButton.isEnabled = true
            }
        }
    }

//broadcast 등록,해지
    override fun onStart() {
        super.onStart()
        LocalBroadcastManager.getInstance(RWDC2018Application.getAppContext())
                .registerReceiver(receiver, IntentFilter(DownloadIntentService.DOWNLOAD_COMPLETE))
    }

    override fun onStop() {
        super.onStop()
        LocalBroadcastManager.getInstance(RWDC2018Application.getAppContext())
                .unregisterReceiver(receiver)
    }
```


  * Foreground Service    
Runs in foreground even if all app Activities are in background    
OS is unlikely to kill to regain device resources    
Defaults to running on main thread    

  * Notifications    
Apps targeting API level 26 or later must show a notification when running a foreground service