# Android Studio and Gradle
The MetaWear library is published via Apache Ivy and is hosted on our website.  Users will need to add our Ivy repository to the project's "repositories" definitions.

```gradle
ivy {
    url "http://releases.mbientlab.com/ivy"
    layout "gradle"
}
```
After adding our Ivy repo, add the MetaWear API compile dependency to your module's build.gradle file:

```gradle
compile('com.mbientlab:metawear:1.4.0') {
    artifact {
        name= 'metawearapi'
        type= 'aar'
        extension= 'aar'
    }
}
```

For a list of available versions, you can view the project's [releases](https://github.com/mbientlab/Metawear-AndroidAPI/releases) page for a list of releases and release notes.

# Eclipse
For users still using Eclipse, a jar version of the library is available for download on the [releases](https://github.com/mbientlab/Metawear-AndroidAPI/releases) page.  Once you have the jar, copy it to the _libs_ folder of your project.  You can check the "Java Build Path" in the project's settings page to double check if the library is seen in the classpath.  

![eclipse_ext_jar](https://cloud.githubusercontent.com/assets/652420/6316911/1ec49de8-b9ec-11e4-86df-6978dc63cde1.png)