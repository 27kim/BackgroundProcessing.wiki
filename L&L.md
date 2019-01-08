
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