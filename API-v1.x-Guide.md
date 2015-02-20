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
The MetaWearBleService class is the central component for the MetaWear library.  It handles all of the Bluetooth LE functionality behind the scenes, communicating with the app via callback functions.  While the class itself does not have many public functions, it is the starting point for using the MetaWear library thus the main activity should hold onto a reference of service object.  To retrieve a reference to the MetaWearBleService, have your main activity:
* Implement the ServiceConnection interface  
* Bind the application context to the MetaWearBleService  
* Retrieve a reference in the onServiceConnected callback function  

```java
package com.example.metawear;

import com.mbientlab.metawear.api.MetaWearBleService;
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

# MetaWear Controller
The [MetaWearController](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java) is the primary object for interacting with a MetaWear board.  You can retrieve a controller from the MetaWearBleService with the [getMetaWearController](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearBleService.java#L1959) method.  The method requires a BluetoothDevice object that represents the MetaWear board you wish to communicate with.  

To obtain a BluetoothDevice object, you can initiate a scan to look for nearby Bluetooth devices and display the results in a ListView.
```java
private MetaWearController mwCtrllr;
private ArrayAdapter<BluetoothDevice> scannedDevices;

private final BluetoothAdapter.LeScanCallback leScanCallback= 
        new BluetoothAdapter.LeScanCallback() {
    @Override
    public void onLeScan(final BluetoothDevice device, final int rssi, 
            byte[] scanRecord) {
        scannedDevices.add(device);
    }
}

@Override
public void onServiceConnected(ComponentName name, IBinder service) {
    mwService= ((MetaWearBleService.LocalBinder) service).getService();
}

@Override
public void onViewCreated(View view, Bundle savedInstanceState) {
    ListView deviceList= (ListView) view.findViewById(R.id.ble_device_list);

    deviceList.setAdapter(scannedDevices);
    deviceList.setOnItemClickListener(new OnItemClickListener() {
        @Override
        public void onItemClick(AdapterView<?> parent, View view, int position, 
                long id) {
            final BluetoothDevice mwBoard= scannedDevices.getItem(position)
            mwCtrllr= mwService.getMetaWearController(mwBoard);
        }
    });
}
```

Alternatively, if you already know the MAC address of your board, you can directly instantiate a BluetoothDevice object via the BluetoothAdapater class.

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
## Sending Commands
A majority of the commands will be send through the module controllers, which you can get with the [getModuleController](https://github.com/mbientlab/Metawear-AndroidAPI/blob/1.4/src/com/mbientlab/metawear/api/MetaWearController.java#L109) method.  You will need to typecast the returned object into the appropriate class depending on which module controller you want.  All module controllers are in the "com.mbientlab.metawear.api.controller" package.

```java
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

# Receiving Notifications
To receive notifications from the board, you will need to register the MetaWear BroadcastReceiver.  There are three main ways for registering the broadcast receiver:

1. In the main activity's onResume and onPause methods  
2. With the MetaWearBleService object  
3. Through the LocalBroadcastManager  

The standard way to use a BroadcastReceiver is to register it in the onResume and onPause functions of an activity.  The app will receive MetaWear notifications when active, and will ignore them when in the background.
```java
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
```

To have persistent notifications throughout the lifetime of your app, you can instead register the receiver to the MetaWearBleService.
```java
@Override
public void onServiceConnected(ComponentName name, IBinder service) {
    mwService= ((MetaWearBleService.LocalBinder) service).getService();
    mwService.registerReceiver(MetaWearBleService.getMetaWearBroadcastReceiver(), 
                MetaWearBleService.getMetaWearIntentFilter());
}
```

To prevent other MetaWear apps from polluting each other's receivers, you can use the LocalBroadcastManager to keep your app isolated from other apps on your phone.

```java
@Override
public void onServiceConnected(ComponentName name, IBinder service) {
    mwService= ((MetaWearBleService.LocalBinder) service).getService();
    LocalBroadcastManager localBM= LocalBroadcastManager.getInstance(mwService);
    localBM.registerReceiver(MetaWearBleService.getMetaWearBroadcastReceiver(), 
                MetaWearBleService.getMetaWearIntentFilter());
    mwService.useLocalBroadcastManager(localBM);
}
```