
```
//todo handler 사용 방법 확인하기
        //핸들러에 Looper.getMainLooper 를 사용하면 MainThread 로 보낼 수 있다.
        val handler = object : Handler(Looper.getMainLooper()) {
            override fun handleMessage(msg: Message?) {
                val bundle = msg?.data
                photosLiveData.value = bundle?.getStringArrayList("PHOTOS_KEY")
            }
        }
        
        val r = Runnable { 
            val msg = Message()
            val bdl = Bundle()
            bdl.putString("","")
            msg.data = bdl
            handler.sendMessage(msg)
        }
        val th = Thread(r)
        th.start()
   /**
     * thread.start() : 새로운 thread 에서 작업
     * thread.run() : 기존 thread 에서 작업
     */
```

 * AsysncTask    
Runs code on background thread in doInBackground()    
Returns a result on the main thread in onPostExecute()    
Meant for shor-lived background tasks    

 * AsyncTask Thread    
App process only has one thread for use by all AsyncTasks    
Multiple AsyncTasks will run sequentially on the single thread    
Using manual threads allows true multithreading, but can lead to race conditions    


```
class FetchPhotosAsyncTask(var callback: (List<String>) -> Unit) : AsyncTask<Void, Void, List<String>>() {
        override fun doInBackground(vararg params: Void?): List<String>? {
            val photoString = PhotosUtils.photoJsonString()
            Log.i("PhotosRepository", photoString)
            return PhotosUtils.photoUrlsFromJsonString(photoString ?: "")
        }

        override fun onPostExecute(result: List<String>) {
            super.onPostExecute(result)
            callback(result)
        }
    }
```

   * AsyncTask 에 들어가는 Void 는 대문자    
첫 번째 param : doInBackground    
두 번째 param : onProgressUpdate    
세 번째 param : onPostExecute    