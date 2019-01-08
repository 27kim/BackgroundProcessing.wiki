*thread 를 만들어서 작업할 때
```
    val runnable = Runnable {
      val photoString = PhotosUtils.photoJsonString()
    }
    var thread = Thread(runnable)

    /**
     * thread.start() : 새로운 thread 에서 작업
     * thread.run() : 기존 thread 에서 작업
     */
    thread.start()
```