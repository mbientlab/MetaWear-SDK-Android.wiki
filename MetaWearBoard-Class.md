The MetaWearBoard class is the central class for communicating with your MetaWear board.  It is similar to the old MetaWear class from previous APIs but has some key differences that we will highlight on this page.

To retrieve a MetaWearBoard object, you will need a reference to the MetaWearManagerService.LocalBinder class and the BluetoothDevice object that corresponds to the MetaWear board you are using.  You can create a BluetoothDevice object with [BluetoothAdapter.getRemoteDevice](http://developer.android.com/reference/android/bluetooth/BluetoothAdapter.html#getRemoteDevice%28java.lang.String%29) if you know the MAC address or initiate a [Bluetooth LE scan](http://developer.android.com/guide/topics/connectivity/bluetooth-le.html#find) to find your board.  

```java
import android.bluetooth.BluetoothDevice;
import android.bluetooth.BluetoothManager;
///< Other required imports

public class ExampleActivity extends Activity implements ServiceConnection {
    private final String MW_MAC_ADDRESS= "EC:2C:09:81:22:AC";
    private MetaWearBoard mwBoard;

    public void retrieveBoard() {
        final BluetoothManager btManager= 
                (BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE);
        final BluetoothDevice remoteDevice= 
                btManager.getAdapter().getRemoteDevice(MW_MAC_ADDRESS);

        ///< Create a MetaWear board object for the Bluetooth Device
        mwBoard= binder.getMetaWearBoard(remoteDevice);
    }
}
```

# Connection State #
The device's connection state is controlled with the connect and disconnect functions.  You can also receive notifications about the connection state, by registering a ConnectionStateHandler via a call to setConnectionStateHandler.

```java
import android.util.Log;
import static com.mbientlab.metawear.MetaWearBoard.ConnectionStateHandler;

public class ExampleActivity extends Activity implements ServiceConnection {
    public void connectBoard() {
        mwBoard.setConnectionStateHandler(new ConnectionStateHandler() {
            @Override
            public void connected() {
                ExampleActivity.this.runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Toast.makeText(ExampleActivity.this, "Connected", 
                                Toast.LENGTH_LONG).show();
                    }
                });
            }

            @Override
            public void disconnected() {
                ExampleActivity.this.runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Toast.makeText(ExampleActivity.this, "Connection Lost", 
                                Toast.LENGTH_LONG).show();
                    }
                });
            }

            @Override
            public void failure(int status, Throwable error) {
                ExampleActivity.this.runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Toast.makeText(ExampleActivity.this, "Error Connecting", 
                                Toast.LENGTH_LONG).show();
                    }
                });
                Log.e("ExampleActivity", "Error connecting", error);
            }
        });
        mwBoard.connect();
    }
}
```

# Asynchronous Responses #
One of the changes made in v2.0.0 is how asynchronous responses are passed back to the user.  Instead of registering callback functions to asynchronously receive responses from MetaWear or Bluetooth LE requests, asynchronous responses are now encapsulated in the AsyncResult object.  This object also contains the state of the request; if a request fails, an exception will be returned in place of the response.  

To see this class in action, lets call MetaWearBoard.readRssi.  This returns an AsyncResult which holds an integer result.

```java
AsyncResult<Integer> result= mwBoard.readRssi();
```

With our AsyncResult object in hand, we now register a handler to listen for the result of this request.  If the request has already been completed when the handler is registered, it will immediately be executed and discarded.  Otherwise, it will be queued and executed later, when the request has finished.

The CompletionHandler class has two methods: success and failure.  These methods are mutually exclusive, the former is called if the request was successful and passes the result to the caller.  The latter is called if the request failed and passes the error to the user instead.

```java
import com.mbientlab.metawear.AsyncResult;
import com.mbientlab.metawear.MetaWearBoard.DeviceInformation;

public class ExampleActivity extends Activity implements ServiceConnection {
    public void updateRssi() {
        AsyncResult<Integer> result= mwBoard.readRssi();
        result.onComplete(new AsyncResult.CompletionHandler<Integer>() {
            @Override
            public void success(final Integer result) {
                ExampleActivity.this.runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Toast.makeText(ExampleActivity.this, 
                                String.format("Rssi (%d dBm)", result), 
                                Toast.LENGTH_LONG).show();
                    }
                });
            }

            @Override
            public void failure(Throwable error) {
                Log.e("AsyncResult Example", "Error reading RSSI value", 
                        error);
            }
        });
    }
}
```

# Interacting with Modules #
As with API v1.x.y, MetaWear commands are handled in by the Module subclasses.  Retrieving module controllers has been slightly simplified in v2.0.0, no longer requiring an explicit type cast on the return object.  When you call getModule, you also pass in the module class you will be communicating with.  

```java
import com.mbientlab.metawear.module.Led;

public class ExampleActivity extends Activity implements ServiceConnection {
    public void turnOnLed() {
        ///< Do not need to type cast result to Led class
        Led ledCtrllr= mwBoard.getModuleController(Led.class);
        ledCtrllr.writeChannelAttributes(Led.ColorChannel.BLUE)
                .withRiseTime((short) 0).withPulseDuration((short) 1000)
                .withRepeatCount((byte) -1).withHighTime((short) 500)
                .withHighIntensity((byte) 16).withLowIntensity((byte) 16)
                .commit();
        ledCtrllr.playLed(false);
    }
}
```

# Routing Sensor Data #
The other big change between API v1.x.y and 2.0.0 is how you interact with sensor data.  In the older APIs, users registered callbacks for specific modules to receive their data and constructed data processing chains.  API v2.0.0 replaces the callback scheme with a Java DSL for building data routes that control where data goes and how it is manipulated.  The below example subscribes to notifications from the switch and prints whether or not the switch was pressed or released.

```java
public class ExampleActivity extends Activity implements ServiceConnection {
    public void setupSwitchNotify() {
        mwBoard.routeData().fromSwitch()
            .subscribe(new new DataSignal.MessageProcessor() {
                @Override
                public void process(final Message msg) {
                    Log.i("ExampleActivity", String.format("Switch %s" , 
                        msg.getData(Boolean.class) ? "Pressed" : "Released"));
                }
            })
        .commit();
    }
}
```

The ins and outs of the new data route feature are further elaborated on the date route [wiki page](Data Route Basics)