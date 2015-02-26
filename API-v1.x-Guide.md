This guide is for versions 1.x of the MetaWear Android API.  We will cover how to:

1. Setup the AndroidManifest.xml file  
2. Setup the BroadcastReceiver  
3. Interact with the board 

# MetaWear Service
The MetaWearBleService class is the central component for the MetaWear library.  It handles all of the Bluetooth LE functionality behind the scenes and communicates with the app via callback functions.  To have the service running in your app, add the MetaWearBleService to your AndroidManifest.xml file.

```xml
<application
    android:allowBackup="true"
    android:icon="@drawable/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/AppTheme" >
        
    <service android:name="com.mbientlab.metawear.api.MetaWearBleService" />
    <!-- Other application info -->
</application>
```

While the class itself does not have many public functions, it is the starting point for using the MetaWear library, thus the main activity should hold onto a reference of service object.  To retrieve a reference to the MetaWearBleService, have your main activity:  
* Implement the ServiceConnection interface  
* Bind the application context to the MetaWearBleService  
* Retrieve a reference in the [onServiceConnected](http://developer.android.com/reference/android/content/ServiceConnection.html#onServiceConnected(android.content.ComponentName, android.os.IBinder)) callback function  

```java
package com.example.metawear;

import com.mbientlab.metawear.api.MetaWearBleService;
import android.app.Activity;
import android.content.ServiceConnection;

public class ExampleActivity extends Activity implements ServiceConnection {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        getApplicationContext().bindService(
                new Intent(this, MetaWearBleService.class), 
                this, Context.BIND_AUTO_CREATE);
    }

    @Override
    public void onDestroy() {
        super.onDestroy();
        
        getApplicationContext().unbindService(this);
    }

    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        mwService= ((MetaWearBleService.LocalBinder) service).getService();
    }

    @Override
    public void onServiceDisconnected(ComponentName name) { }
}
```

With a MetaWearBleService reference in hand, you can now begin communicating with the board.

# Receiving Notifications
Before we dive further into the library, we first need to decide how we want to register the MetaWear BroadcastReceiver.  The callback functions are driven by the BroadcastReceiver so how the receiver is registered will determine when callback functions can be called.  There are three main ways for registering the broadcast receiver:

1. In the main activity's onResume and onPause methods  
2. With the MetaWearBleService object  
3. Through the LocalBroadcastManager  

## Registering with the Activity
The most straightforward way to use a BroadcastReceiver is to register it in the [onResume](http://developer.android.com/reference/android/app/Activity.html#onResume()) and [onPause](http://developer.android.com/reference/android/app/Activity.html#onPause()) functions of an activity.  The app will receive MetaWear notifications when active, and will ignore them when in the background.

```java
public class ExampleActivity extends Activity implements ServiceConnection {
    @Override
    protected void onResume() {
        super.onResume();
        registerReceiver(MetaWearBleService.getMetaWearBroadcastReceiver(), 
                MetaWearBleService.getMetaWearIntentFilter());
    }

    @Override
    protected void onPause() {
        super.onPause();
        unregisterReceiver(MetaWearBleService.getMetaWearBroadcastReceiver());
    }
}
```

## Registering with the Service
If you need persistent notifications throughout the lifetime of your app, you can instead register the receiver to the MetaWearBleService object.  This does have the unfortunate side effect of having the register receive notifications from other MetaWear apps.

```java
public class ExampleActivity extends Activity implements ServiceConnection {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        mwService= ((MetaWearBleService.LocalBinder) service).getService();
        mwService.registerReceiver(MetaWearBleService.getMetaWearBroadcastReceiver(), 
                    MetaWearBleService.getMetaWearIntentFilter());
    }
}
```

## Registering with the LocalBroadcastManager
To prevent other MetaWear apps from polluting each other's receivers, you can use the LocalBroadcastManager to keep your app isolated from other apps on your phone.  The MetaWearBleService class has a method, [useLocalBroadcastManager](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearBleService.java#L2044), 

```java
public class ExampleActivity extends Activity implements ServiceConnection {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        mwService= ((MetaWearBleService.LocalBinder) service).getService();
        LocalBroadcastManager localBM= LocalBroadcastManager.getInstance(mwService);
        localBM.registerReceiver(MetaWearBleService.getMetaWearBroadcastReceiver(), 
                    MetaWearBleService.getMetaWearIntentFilter());
        mwService.useLocalBroadcastManager(localBM);
    }
}
```

# MetaWear Controller
Now that we have decided when the callback functions should be received, we can now focus on the [MetaWearController](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java) class.  This class' sole purpose is to provide an easy way to interact with a MetaWear board.  To get a MetaWearController object, you can call the [getMetaWearController](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearBleService.java#L1959) method from the MetaWearBleService class.  If you already know the MAC address of your MetaWear board, you can immediately grab a MetaWearController for it by instantiating a BluetoothDevice object via the BluetoothAdapater class.

```java
private final string MW_MAC_ADDRESS= "EC:2C:09:81:22:AC";
private MetaWearController mwCtrllr;

public void onServiceConnected(ComponentName name, IBinder service) {
    mwService= ((MetaWearBleService.LocalBinder) service).getService();

    final BluetoothManager btManager= 
            (BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE);
    final mwBoard= btManager.getAdapter().getRemoteDevice(MW_MAC_ADDRESS)
    mwCtrllr= mwService.getMetaWearController(mwBoard);
}
```

Alternatively, you can use a Bluetooth scan to find your MetaWear board.  The Android Bluetooth page has sample code for initiating a Bluetooth scan (http://developer.android.com/guide/topics/connectivity/bluetooth.html#DiscoveringDevices).

## Callbacks
As mentioned earlier, the library communicates with the user via callback functions.  The callback functions are split into two categories: device callbacks and module callbacks.  Device callbacks are for the methods in the MetaWearController class whereas module callbacks are for the methods under the ModuleController classes.  Device callbacks will be covered here, meanwhile, we will go more in depth about module callbacks on the Module page.

Adding callbacks is done with the [addModuleCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L138) and [addDeviceCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L144) methods.  You can remove them with the [removeModuleCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L153) and [removeDeviceCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L158) methods.  There is also a remove all callbacks method, [clearCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L148) that can be used to quickly remove all registered callback functions.  

As the callback references must match when removing individual callbacks, users will need to store the references in their app or have the callbacks remove themselves.

```java
private DeviceCallbacks dCallbacks= new DeviceCallbacks() {
    @Override
    public void connected() { }
};

///< Register the callback
mwController.addDeviceCallback(dCallbacks);

///< Remove the callback
mwController.removeDeviceCallback(dCallbacks);
```

```java
///< Callback removes itself
mwController.addDeviceCallback(new DeviceCallbacks() {
    @Override
    public void connected() {
        mwController.removeDeviceCallback(this);
    }
});
```

## Connect and Disconnect
To connect to a MetaWear board, call the [connect](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L172) method from your MetaWearController object.  If an error occurred during the connection attempt, you can register a device callback for the receivedGattError method to be alerted of the connection error.  Upon a successful connection, the [connected](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L79) callback method will be executed.

```java
mwCtrllr.addDeviceCallback(new DeviceCallbacks() {
    @Override
    public void connected() {
        Log.i("ExampleActivity", "Connection established to the board");
    }

    @Override
    public void receivedGattError(GattOperation gattOp, int status) {
        if (gattOp == GattOperation.CONNECTION_STATE_CHANGE) {
            Log.i("ExampleActivity", String.format("Connection Error (%d)", status));
        }
    }
});
mwCtrllr.connect();
```

There are two close functions to choose from for disconnecting from the board: [close](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L178) and [waitToClose](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L195).  The former will immediately close the BLE connection and free any GATT resources whereas the latter will wait until all MetaWear commands have been sent before closing the connection.  If you wish to be notified of the disconnect, override the [disconnect](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L83) method and set the notify parameter to true.

```java
mwCtrllr.addDeviceCallback(new DeviceCallbacks() {
    @Override
    public void disconnected() {
        Log.i("Example Activity", "Connection lost");
    }
});
mwCtrllr.close(true);
///< mwCtrllr.waitToClose(true);
```


## State Saving
By default, a controller's internal state is preserved upon disconnect.  If you wish to have the state discarded when the BLE connection is lost, call the [setRetainState](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L167) method with false.

```java
mwController.setRetainState(false);
```

## Reading Device Information
The MetaWearController can also retrieve general information about the device with three read methods: [readDeviceInformation](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L118), [readBatteryLevel](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L125), and [readRemoteRSSI](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L131).  Device information and battery level are standard BLE characteristics and are passed back to the user via the [receivedGATTCharacteristic](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L89) method.  RSSI values are passed back through the [receivedRemoteRSSI](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L94) callback method.

```java
import com.mbientlab.metawear.api.characteristic;

mwCtrllr.addDeviceCallback(new DeviceCallbacks() {
    @Override
    public void receivedGATTCharacteristic(GATTCharacteristic characteristic, 
            byte[] data) {
        Log.i("ExampleActivity", String.format("%s= %s", characteristic.toString(),
                new String(data));
    }

    @Override
    public void receivedRemoteRSSI(int rssi) {
        log.i("ExampleActivity", String.format("RSSI= %d dBm", rssi));
    }
});

///< Read characteristics from the device information service
mwCtrllr.readDeviceInfo();
///< Read battery level from the battery service
mwCtrllr.readBatteryLevel();
///< Read RSSI value
mwCtrllr.readRemoteRSSI();
```

## Sending MetaWear Commands
MetaWear specific commands are sent through the module controllers.  You can get with a module controller with [getModuleController](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L109) method.  The return type is the generic ModuleController type, therefore you will need to typecast the returned object into the appropriate class depending on which module controller you want.

```java
import com.mbientlab.metawear.api.controller.*;

///< Typecast to Accelerometer type
Accelerometer accelCtrllr= 
        (Accelerometer) mwCtrllr.getModuleController(Module.ACCELEROMETER);
```

The below table outlines which class a Module enum entry pairs with:  

Module | Controller Class
-------|-----------
Module.ACCELEROMETER | [Accelerometer](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Accelerometer.java)
Module.DATA_PROCESSOR | [DataProcessor](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/DataProcessor.java)
Module.DEBUG | [Debug](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Debug.java)
Module.EVENT | [Event](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Event.java)
Module.GPIO | [GPIO](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/GPIO.java)
Module.HAPTIC | [Haptic](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Haptic.java)
Module.I2C | [I2C](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/I2C.java)
Module.IBEACON | [IBeacon](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/IBeacon.java)
Module.LED | [LED](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/LED.java)
Module.MACRO | [Macro](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Macro.java)
Module.MECHANICAL_SWITCH | [MechanicalSwitch ](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/MechanicalSwitch.java)
Module.NEO_PIXEL | [NeoPixel](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/NeoPixel.java)
Module.TEMPERATURE | [Temperature](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Temperature.java)
Module.LOGGING | [Logging](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Logging.java)
Module.TIMER | [Timer](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Timer.java)
Module.SETTINGS | [Settings](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Settings.java)

# Modules
In this section, we will go over the modules outline in the above table.  Each module can be thought of as a service provided by the board.

## Accelerometer
The accelerometer module interacts with the MMA8452Q chip on the board.  It supports orientation, tap, motion, and shake detection, and you can retrieve XYZ axis data from the chip.

```java
final Accelerometer accelCtrllr= 
        (Accelerometer) mwController.getModuleController(Module.ACCELEROMETER);

///< Added detection and sampling configuration 

accelCtrllr.startComponents();
```
### Data Sampling
This object is for configuring the XYZ axis sampling.

```java
mwController.addModuleCallback(new Accelerometer.Callbacks() {
    @Override
    public void receivedDataValue(short x, short y, short z) {
        Log.i("ExampleActivity", String.format(Locale.US, "(%.3f, %.3f, %.3f)", 
                x / 1000.0, y / 1000.0, z / 1000.0));
    }
});
```

```java
accelCtrllr.enableXYZSampling().withFullScaleRange(FullScaleRange.FSR_8G)
        .withOutputDataRate(OutputDataRate.ODR_50_HZ)
accelCtrllr.startComponents();
```

### Tap Detection

```java
mwController.addModuleCallback(new Accelerometer.Callbacks() {
    @Override
    public void singleTapDetected(MovementData moveData) { }

    @Override
    public void doubleTapDetected(MovementData moveData) { }
});
```

```java
accelCtrllr.enableTapDetection(TapType.SINGLE_TAP, Axis.X);
accelCtrllr.startComponents();
```

### Orientation Detection
```java
mwController.addModuleCallback(new Accelerometer.Callbacks() {
    @Override
    public void orientationChanged(Orientation accelOrientation) {
        Log.i("ExampleActivity", String.format(Locale.US, "Orientation= %s", 
                accelOrientation));
    }
});
```

```java
accelCtrllr.enableOrientationDetection();
accelCtrllr.startComponents();
```

### Shake Detection
```java
mwController.addModuleCallback(new Accelerometer.Callbacks() {
    @Override
    public void shakeDetected(MovementData moveData) {
        Log.i("ExampleActivity", "Shake Detected");
    }
});
```

```java
accelCtrllr.enableShakeDetection(Axis.X);
accelCtrllr.startComponents();
```

### Motion Detection
```java
mwController.addModuleCallback(new Accelerometer.Callbacks() {
    @Override 
    public void movementDetected(MovementData moveData) {
        if (accelConfig.movementPos() == 0) {
            shakeText.setText("Falling Skies");
        } else {
            shakeText.setText("Move your body");
        }
        shakeText.startAnimation(fadeOut);
    }
});
```

```java
accelCtrllr.enableFreeFallDetection();
accelCtrllr.enableMotionDetection();
```

## Data Processor
This module manipulates sensor data on the board.  You can use any trigger defined in the [LoggingTrigger](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/util/LoggingTrigger.java) enum or build triggers with the [TriggerBuilder](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/util/TriggerBuilder.java) class.  

```java
import com.mbientlab.metawear.api.util.FilterConfigBuilder.*;

DataProcessor dpCtrllr= (DataProcessor) mwController.getModuleController(Module.DATA_PROCESSOR);
```

The primary callback methods you will use are [receivedFilterOutput](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/DataProcessor.java#L187) and [receivedFilterId](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/DataProcessor.java#L176)

```java
mwController.addModuleCallback(new DataProcessor.Callbacks() {
    @Override
    public void receivedFilterOutput(byte filterId, byte[] output) {
        Log.i("ExampleActivity", String.format("Data [%d]= %s", filterId, 
                Arrays.toString(output));
    }

    @Override
    public void receivedFilterId(byte filterId) {
        Log.i("ExampleActivity", String.format("ID Received: %d", filterId));
    }
});
```

### Accumulator
The accumulator filter takes data from a sensor and adds it to a running sum.  Here, we are taking advantage of the fact that the push button state is either a 1 or 0 to count how many times the button has been pushed.

```java
import static com.mbientlab.metawear.api.util.LoggingTrigger.SWITCH;

FilterConfig accum= new AccumulatorBuilder().withInputSize(SWITCH.length())
        .withOutputSize(SWITCH.length()).build();
dpCtrllr.addFilter(SWITCH, accum);
```

### Comparator
The comparator filter only lets data through if the comparison is true.  In this example, we are reading the ADC value as a supply ratio, but we only care if the reading is greater than 512.

```java
FilterConfig comp= new ComparatorBuilder()
        .withOperation(ComparatorBuilder.Operation.GT);
        .withReference((short) 512).build();

dpCtrllr.addReadFilter(TriggerBuilder.buildGPIOAnalogTrigger(true, (byte) 0),
        comp);
```
### Low Pass
The low pass filter computes a running average of the data.  You can set how many samples are used in the average computation.  For the quickest results, that value should be a power of 2.

```java
import static com.mbientlab.metawear.api.util.LoggingTrigger.TEMPERATURE;

FilterConfig lowPass= new LowPassBuilder().withSampleSize((byte) 16)
        .withInputSize(TEMPERATURE.length())
        .withOutputSize(TEMPERATURE.length())
        .build();

dpCtrllr.addTrigger(TEMPERATURE, lowPass);
```
### Math
You can also transform the data by performing arithmetic operations on the data.  We have 8 operations that can be performed.  Here, we are taking the temperature reading and converting it from Celsius to Kelvin.

```java
import static com.mbientlab.metawear.api.util.LoggingTrigger.TEMPERATURE;

FilterConfig math= new MathBuilder().withOperation(MathBuilder.Operation.ADD)
        .withOperand(274).withInputSize(TEMPERATURE.length())
        .withOutputSize(TEMPERATURE.length()).build();

dpCtrllr.addTrigger(TEMPERATURE, math);
```

### Passthrough
The passthrough filter functions like a gate, only letting data through at the user's discretion.

```java
FilterConfig passthrough= new PassthroughBuilder()
        .withMode(PassthroughBuilder.Mode.CONDITIONAL)
        .withReference((short) 0).build();

dpCtrllr.addTrigger(TriggerBuilder.buildGPIODigitalTrigger((byte) 0), 
        passthrough);
```

### Pulse Detector
```java
Filter pulse= new PulseDetectorBuilder()
        .withDataSize(LoggerTrigger.ACCELEROMETER_Z_AXIS.length())
        .withThreshold(1).withWidth((short) 16)
        .build();

dpCtrllr.addTrigger(LoggerTrigger.ACCELEROMETER_Z_AXIS, pulse);
```

### RMS
The RMS filter computes the root mean square value of a set of data.  A typical use case of this filter is to combine the accelerometer axis data into one value.

```java
///< Accelerometer has 3 data points: X, Y, and Z.  Each one is 2 bytes long
FilterConfig rms= new RMSBuilder().withInputCount((byte) 3)
        .withSignedInput().withOutputSize(ACCELEROMETER_X_AXIS.length());
        .withInputSize(ACCELEROMETER_X_AXIS.length())
        .build();

dpCtrllr.addTrigger(TriggerBuilder.buildAccelerometerTrigger(), rms);
```
### Sample Delay
The sample delay filter only lets data through once a certain number of samples have been collected.

```java
Trigger accelTrigger= TriggerBuilder.buildAccelerometerTrigger();
FilterConfig sampleDelay= new SampleDelayBuilder()
        .withDataSize(accelTrigger.length())
        .withCollectionSize((byte) 16);

dpCtrllr.addTrigger(accelTrigger, sampleDelay);

```
### Time Delay
Time delay filter only lets data through at specific intervals.  At each interval, you can either send the data through or send the offset between the current and previous values.  

```java
Filter timeDelay= new TimeDelayBuilder().withDataSize(GPIO.ANALOG_DATA_SIZE)
        .withPeriod(60000).withFilterMode(FilterMode.ABSOLUTE);

/*
///< Set filter mode to differential 
Filter timeDelay= new TimeDelayBuilder().withDataSize(GPIO.ANALOG_DATA_SIZE)
        .withPeriod(60000).withFilterMode(FilterMode.DIFFERENTIAL);
*/

dpCtrllr.addReadFilter(TriggerBuilder.buildGPIOAnalogTrigger(false, (byte) 0), 
        timeDelay);
```

## Debug
In most cases you will not need to use this module unless you are erasing data from the board's flash memory.  You will most commonly use this feature with the Macro module.

### Reset on Disconnect
The macro module store data onto the board's flash memory.  Erasing the flash memory requires disconnecting from the board.  In the case of the macro module, you may want to reset the advertisement parameters, which would in itself require disconnecting and resetting the board.

```java
Macro macroCtrllr= (Macro) mwController.getModuleController(Module.MACRO);
Debug debugCtrllr= (Debug) mwController.getModuleController(Module.DEBUG);

macroCtrllr.eraseMacros();
debugCtrllr.resetAfterGarbageCollect();
```

## Event
Event module is used to chain a series of actions together and is started by sensor activity.  We have a [blog post](http://projects.mbientlab.com/?p=285) going in more depth about the event module.

```java
Accelerometer accelCtrllr= (Accelerometer) mwController.getModuleController(Module.ACCELEROMETER);
Event eventCtrllr= (Event) mwController.getModuleController(Module.EVENT);

///< If there is activity on the mechanical switch (push button), 
///< start the accelerometer
eventCtrllr.recordMacro(MechanicalSwitch.Register.SWITCH_STATE);
accelCtrllr.startComponents();
eventCtrllr.stopRecord();
```
## GPIO
GPIO module provides you methods for interacting with the GPIO pins on the board.  You can read analog data or write/read digital data through the pins.

```java
mwController.addModuleCallback(new GPIO.Callbacks() {
    @Override
    public void receivedAnalogInputAsAbsValue(byte pin, short value) {
        Log.i("ExampleActivity", String.format(Locale.US, "pin= %d, value= %d", 
                pin, value));
    }
});
```

```java
GPIO gpioCtrllr= (GPIO) mwController.getModuleController(Module.GPIO);

gpioCtrllr.readAnalogInput((byte) 0, AnalogMode.ABSOLUTE_VALUE);
```

## Haptic
The Haptic provides an interface to the haptic driver pin, which provides pulse width modulation.
For circuit diagrams of how to connect a motor or buzzer to your board, check out the [hardware specification] (https://mbientlab.com/docs/MetaWearPPSv0.7.pdf) document on our documents page.

```java
Haptic hapticCtrllr= (Haptic) mwController.getModuleController(Module.HAPTIC);

///< Run the motor at 100% duty cycle for 10 seconds (10000 ms)
hapticCtrllr.startMotor(100.f, (short) 10000);

///< Run a buzzer for 15 seconds (15000 ms)
hapticCtrllr.startBuzzer((short) 15000);
```
## I2C
I2C module allows you to communicate directly with the on board sensors via the I2C bus.

```java
mwController.addModuleCallback(new I2C.Callbacks() {
    @Override
    public void receivedI2CData(byte index, byte[] data) {
        Log.i("ExampleActivity", String.format("index (%d)= %s", Arrays.toString(data)));
    }
});

```

Here, we are reading register 0xd (Who Am I register) on the MMA8452q chip.  The I2C address of the chip is 0x1c and the data passed back to the receivedI2CData callback function will be 0x2a.

```java
I2C i2cCtrllr= (I2C) mwController.getModuleController(Module.I2C);

i2cCtrllr.readData(0x1c, 0xd, 1);
```
## IBeacon
A cool feature of the MetaWear is that it can also function as an IBeacon.  All you need to do is call the [enableIBeacon](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/IBeacon.java#L191) method.  You will need to disconnect from the board in order for it to advertise as an IBeacon.  

```java
IBeacon ibeaconCtrllr= (IBeacon) mwController.getModuleController(Module.IBEACON);
ibeaconCtrllr.enableIBeacon();
```

All advertisement parameters can be modified with the setter functions in the IBeacon class

## LED
The LED module allows you to control the RGB LED on board.  We have a [post](http://projects.mbientlab.com/?p=656) on our blog providing more examples on how to use the LED functions.  

```java
LED ledCtrllr= (LED) mwController.getModuleController(Module.LED);

setFlashlightPattern(ledCtrllr.setColorChannel(ColorChannel.GREEN));
///< Start playing the pattern
ledCtrllr.play(false);

///< Stop the pattern and clear the color patterns
ledCtrllr.stop(true);
```

### ChannelDataWriter 
The [ChannelDataWriter](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/LED.java#L201) interface provides methods for configuring a color channel.  

```java
/**
 * Program a color channel with a simple pattern
 * @param writer Writer object to write patterns with
 */
public static void setFlashlightPattern(ChannelDataWriter writer) {
    writer.withHighIntensity((byte) 31).withRiseTime((short) 500)
        .withHighTime((short) 500).withFallTime((short) 500)
        .withRepeatCount((byte) 10).commit();
}
```
## Macro
Macro programs commands into the board's flash memory, which can be executed anytime, even at boot time.  The Macro controller functions similar to the Event controller.  You first put the controller into record mode, call the commands you want to execute, then return the controller back to normal operation.

```java
Macro macroCtrllr= (Macro) mwController.getModuleController(Module.MACRO);
LED ledCtrllr= (LED) mwController.getModuleController(Module.LED);

///< Pass true to have this macro always run on startup
macroCtrllr.recordMacro(true);
ledCtrllr.setColorChannel(ColorChannel.GREEN).withHighIntensity((byte) 31)
            .withHighTime((short) 1000).withPulseDuration((short) 1000)
            .withRepeatCount((byte) 1).commit();
ledCtrllr.play(false);
macroCtrllr.stopRecord();
```

## Mechanical Switch
This module lets to setup notifications from the on board push botton.

```java
final MechanicalSwitch switchCtrllr= 
        (MechanicalSwitch) mwController.getModuleController(Module.MECHANICAL_SWITCH);

///< Receive notifications when the button state changes
switchCtrllr.enableNotification();

///< Stop receiving notifications
switchCtrllr.disableNotification();
```
## NeoPixel
NeoPixel module is specifically for driving a NeoPixel strand.  We have a [blog post](http://projects.mbientlab.com/?p=82) covering how to connect a NeoPixel strand to a MetaWear board and use the methods in the NeoPixel class.

```java
npController.initializeStrand(strandId, ColorOrdering.MW_WS2811_RGB,
        StrandSpeed.SLOW, gpioPin, nLEDs);
npController.holdStrand(currStrand, (byte) 1);
for(byte i= 0; i < nLEDs; i++) {
    npController.setPixel(currStrand, i, (byte)0, (byte)-1, (byte)0);
}
npController.holdStrand(currStrand, (byte) 0);

npController.rotateStrand(strand, RotationDirection.TOWARDS, 
        nRotations, rotationPeriod);

```
## Temperature
The temperature module provides the user with readings from the on board temperature sensor.  All values are passed back in Celsius.

```java
mwController.addModuleCallback(new Temperature.Callbacks() {
    @Override
    public void receivedTemperature(float degrees) {
        Log.i("ExampleActivity", String.format("%1$.2f C", degrees));
    }
});
```

```java
final Temperature tempCtrllr= 
        (Temperature) mwController.getModuleController(Module.TEMPERATURE);

tempCtrllr.readTemperature();

```

### Thermistor Mode
Alternatively we can use a thermistor to measure the temperature in place of the on board sensor.  You can enable thermistor mode with the [enableThermistorMode](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/controller/Temperature.java#L241) method.  

```java
///< Thermistor is attached to GPIO pin 0, and a pull down resistor
///< is attached to GPIO pin 1
tempCtrllr.enableThermistorMode((byte) 0, (byte) 1);

///< Disable thermistor mode
tempCtrllr.disableThermistorMode();
```

### SamplingConfigBuilder
You can also program the controller to periodically sample the temperature and notify the user if certain criteria are met.  The criteria are:  
* Temperature fluctuations exceed an offset  
* crosses a temperature boundary  

```java
mwController.addModuleCallback(new Temperature.Callbacks() {
    @Override
    public void temperatureDeltaExceeded(float reference, float current) {
        Log.i("ExampleActivity", String.format(Locale.US, "Reference= %.2f, Current= %.2f", 
                    reference, current));
    }

    @Override
    public void boundaryCrossed(float threshold, float current) {
        Log.i("ExampleActivity", String.format(Locale.US, "Threshold= %.2f, Current= %.2f", 
                        threshold, current));
    }
});
```

```java
/**
 * Sets up temperature sampling to sample every second (1000 ms), 
 * alerting the user if the temperature fluctuates more than 5C or 
 * if the temperature crosses 20C or 22C
 * @param config Sampling config to build
 */
public static void setupTempSampling(SamplingConfigBuilder builder) {
    builder.withSampingPeriod(1000).withTemperatureDelta(5.f)
            .withTemperatureBoundary(20.f, 22.f)
            .commit();
}
```
## Logging
Logging module stores sensor data on the flash memory, to be downloaded later.  Only triggers defined in the [LoggingTrigger](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/util/LoggingTrigger.java) enum should be used with this module.
We have a [blog post](http://projects.mbientlab.com/?p=619) going more in depth about this module.

```java
mwController.addModuleCallback(new Logging.Callbacks() {
    @Override
    public void receivedTotalEntryCount(int totalEntries) {
        Log.i("ExampleActivity", String.format(Locale.US, "There are %d entries", 
                totalEntries);
    }

    @Override
    public void receivedLogEntry(LogEntry entry) {
        Log.i("ExampleActivity", String.format("Log received: id= %d, data= %s",
                entry.triggerId(), Arrays.toString(entry.data()));
    }

    @Override
    public void receivedDownloadProgress(int nEntriesLeft) {
        Log.i("ExampleActivity", String.format("Entries left: %d", nEntriesLeft));
    }

    @Override
    public void downloadCompleted() {
        Log.i("ExampleActivity", "Download completed!");
    }
});
```

```java
Logging logCtrllr= (Logging) mwController.getModuleController(Module.LOGGING);

logCtrllr.addTrigger(LoggingTrigger.TEMPERATURE);
///< Start the logger
logCtrllr.startLogging();

///< Other code

///< Stop logging
logCtrllr.stopLogging();
///< Download log
logCtrllr.downloadLog();
```
## Timer
Timer module is used to periodically execute commands.  It will most often be used in conjunction with the event module.  

```java
Event eventCtrllr= (Event) mwController.getModuleController(Module.EVENT);
Temperature tempCtrllr= (Temperature) mwController.getModuleController(Module.TEMPERATURE);

mwController.addModuleCallback(new Timer.Callbacks() {
    @Override
    public void receivedTimerId(byte timerId) {
        eventCtrllr.recordMacro(Timer.Register.TIMER_NOTIFY, timerId);
        tempCtrllr.readTemperature();
        eventCtrllr.stopMacro();
    }
});
```

```java
Timer timerCtrllr= (Timer) mwController.getModuleController(Module.TIMER);
timerCtllr.addTimer(1000, (short) 10, false);
```
## Settings
Settings module allows you to configure the Bluetooth advertisement parameters.  You can combine the macro module with settings module to make these changes permanent.

```java
final Settings settingsCtrllr= 
        (Settings) mwController.getModuleController(Module.SETTINGS);

///< Change the advertisement name
settingsCtrllr.setDeviceName("AntiWare");
```