In order to build API clients which will communicate with the backend REST endpoints, we will follow a simple _event bus approach_ with the help of [Otto](http://square.github.io/otto/). The boilerplate to call API's has been pushed on commit [0876e80](https://github.com/iem-devs/apna-library/commit/0876e800d740773569e7a950777e9c69fd04fdc2), which contains the file [/apis/ApiClient.java](https://github.com/iem-devs/apna-library/blob/master/app/src/main/java/io/iemdevs/apnalibrary/apis/ApiClient.java) as the boilerplate and [/apis/MainApiClient.java](https://github.com/iem-devs/apna-library/blob/master/app/src/main/java/io/iemdevs/apnalibrary/apis/MainApiClient.java) as the interface to define the URL endpoints. We will use the latter file to define all new endpoints.

As you can see we have already defined a dummy api [`getAllBooks()`](https://github.com/iem-devs/apna-library/blob/master/app/src/main/java/io/iemdevs/apnalibrary/apis/MainApiClient.java#L14-L15). Defining an API is easy, provide the suitable annotation (`@GET`, `@POST` etc). Then in application, whenever you need to call the api, follow the following steps : 

1. Instantiate otto bus from [BusProvider](https://github.com/iem-devs/apna-library/blob/master/app/src/main/java/io/iemdevs/apnalibrary/utils/BusProvider.java)

   ```java
   Bus bus = BusProvider.getInstance().getBus();
   ```

2. Register bus in the class to subscribe for callbacks

   ```java
   bus.register(this);
   ```

3. Define proper callback identifier key in [Config.java](https://github.com/iem-devs/apna-library/blob/master/app/src/main/java/io/iemdevs/apnalibrary/utils/Config.java)

   ```java
   public static final String GET_BOOKS = "getBooks";
   ```

4. Start a callback request for a particular model

   ```java
   Callback<List<BookModel>> callback = AppClient.getOttoCallback(Config.GET_BOOKS);
   AppClient.getApiService(bus).getApi().getAllBooks(callback);
   ```

5. Subscribe via model in signature to get results

   ```java
   @Subscribe
   public void onBooksRetreived(ArrayList<BookModel> books) {
     // do stuff with books
   }
   ```

6. Subscribe error handler

   ```java
   @Subscribe
   public void onErrorEvent(RetrofitErrorEvent errorEvent) {
    switch(errorEvent.accessType) {
     case Config.GET_BOOKS:
       // handle error
     }
   }
   ```

7. Unregister otto bus listener when work is finished. This is very important step in order to properly release subscribers or else other activity subscriber may be fired

   ```java
   bus.unregister(this);
   ```