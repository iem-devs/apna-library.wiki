We will use [Otto](http://square.github.io/otto/) event bus in our application. Event bus is a seamless, decoupled way of delivering data from one point of the app to the next, which is called a Publisher / Subscriber model (Pub/Sub). The bus instance should always be a singleton class, and thus we have defined a [Bus Provider](https://github.com/iem-devs/apna-library/blob/master/app/src/main/java/io/iemdevs/apnalibrary/utils/BusProvider.java), using which you can get the bus instance. To use the bus, we have the following methods : 

1. Register the bus

   To listen for bus events, first you have to register the bus in the class you want to listen for. Without registering, the class cannot get the data once it is _"posted"_ from any other part.

2. Post events

   Bus events are plain Java Objects (POJO). This event can contain useful data to transfer (model), or just be a dummy information event (example, a click event). Whenever you need to use the bus to transfer the data, use `post` api : 

   ```java
   bus.post(SomeEventOrModel);
   ```

   **N.B** : You do not need to register from the class you want to `post`. Registration is only required for the class you want to _"listen"_ for the event / model.

3. Listen for events

   Bus events can be listened on a registered class via `@Subscribe` annotation. The annotation will check for the method _"signature"_ and determine whether to consume the event or not. For example, the above post event will only work for the following listener : 

   ```java
   @Subscribe
   public void onSomeListener(SomeEventOrModel event) {
   }
   ```

   Since the signature has the same event as that is posted, it will consume the event. If multiple listeners are defined with the same signature, then **all** listeners will consume the event. So, what would you do if you want some event to be consumed only _once_ and not for all listeners? Two approaches : 

   1. Define a new event, i.e make the event unique
   2. Unregister one of the classes.

4. Unregister bus

   It is a good practice to always `unregister` the bus when its use is done. 

   ```java
   bus.unregister(this);
   ```

   This way you are safe that no other listeners would get fired unknowingly. You can use Android activity lifecycle method `onPause()` or `onDestroy()` to unregister the listeners.