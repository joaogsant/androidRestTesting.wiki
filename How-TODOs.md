#<a name="configure_android_manifest"></a> Configuring `AndroidManifest.xml`
```python
//TODO
```
#<a name="adding_graddle_dependency"></a> Adding dependencies on android gradle
So, you your awesome project in need of an awesome library.
```python
//TODO
```

## Refer to a remote repository
Most libraries you'll used are probably on a remote repository
```python
//TODO
```

## Configure `build.gradle` file
Open the Module: app `build.gradle`:

![build_gradle](http://i.imgur.com/xmGOBgz.png)

```python
//TODO analyse maven-metadata.xml
```

Insert the dependency inside the `dependencies` section:
Example:
```javascript
  compile group: 'com.loopj.android', name:'android-async-http', version: '1.4.9'
```