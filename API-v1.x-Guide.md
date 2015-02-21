This guide is for versions 1.x of the MetaWear Android API.  We will cover how to:

1. Setup the AndroidManifest.xml file  
2. Setup the BroadcastReceiver  
3. Interact with the board 

# App Manifest XML File
To use the library with your project, you will need to add the MetaWear service and Bluetooth permission to the AndroidManifest.xml file, and use at minimum SDK 18 (Android 4.3).

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.metawear"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk android:minSdkVersion="18" android:targetSdkVersion="19" />

    <uses-permission android:name="android.permission.BLUETOOTH" />

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        
        <service android:name="com.mbientlab.metawear.api.MetaWearBleService" />
        
        <activity
            android:name="com.example.metawear.ExampleActivity"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

# MetaWear Service
The MetaWearBleService class is the central component for the MetaWear library.  It handles all of the Bluetooth LE functionality behind the scenes and communicates with the app via callback functions.  While the class itself does not have many public functions, it is the starting point for using the MetaWear library, thus the main activity should hold onto a reference of service object.  To retrieve a reference to the MetaWearBleService, have your main activity:  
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

Adding callbacks is done with the [addModuleCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L138) and [addDeviceCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L144) methods.  You can remove them with the [removeModuleCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L153) and [removeDeviceCallback](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L158) methods.  As the callback references must match, users will need to store the references in their app or have the callbacks remove themselves.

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

## Reading Device Information
The MetaWearController can also retrieve general information about the device with three read methods: [readDeviceInformation](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L118), [readBatteryLevel](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L125), and [readRemoteRSSI](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L131).  Device information and battery level are standard BLE characteristics and are passed back to the user via the [receivedGATTCharacteristic](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L89) method.  RSSI values are passed back through the [receivedRemoteRSSI](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L94) callback method.

```java
import com.mbientlab.metawear.api.characteristic;

mwCtrllr.addDeviceCallback(new DeviceCallbacks() {
    @Override
    public void receivedGATTCharacteristic(GATTCharacteristic characteristic, 
            byte[] data) {
        String characteristicName;

        switch(characteristic) {
        case DeviceInformation.MANUFACTURER_NAME:
            characteristicName= "Manufacturer";
            break;
        case DeviceInformation.SERIAL_NUMBER:
            characteristicName= "Serial Number";
            break;
        case DeviceInformation.FIRMWARE_VERSION:
            characteristicName= "Firmware Version";
            break;
        case DeviceInformation.HARDWARE_VERSION:
            characteristicName= "Hardware Version";
            break;
        case Battery.BATTERY_LEVEL:
            characteristicName= "Battery Level";
            break;
        }

        Log.i("ExampleActivity", String.format("%s= %s", new String(data), 
                characteristicValue);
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