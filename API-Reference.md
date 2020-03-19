<a name="AppManager"></a>

## AppManager ⇐ <code>AbstractService</code>
**Kind**: global class  
**Extends**: <code>AbstractService</code>  

* [AppManager](#AppManager) ⇐ <code>AbstractService</code>
    * [new AppManager(options)](#new_AppManager_new)
    * [.createApp(request)](#AppManager+createApp) ⇒ <code>Promise.&lt;App&gt;</code>
    * [.getApp(name)](#AppManager+getApp) ⇒ <code>Promise.&lt;App&gt;</code>

<a name="new_AppManager_new"></a>

### new AppManager(options)
Constructs a service object.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Options</code> | Overwrite for the service's defaults configuration Use the Options object to overwrite the service default configuration. |
| options.endpoint | <code>string</code> | The endpoint URI to send requests to. The endpoint should be a string like '{serviceHost}:{servicePort}'. |
| options.accessKeyId | <code>string</code> | your YAPS access key ID. |
| options.accessKeySecret | <code>string</code> | your YAPS secret access key. |
| options.bucket | <code>string</code> | The bucket to upload apps and media files. |

**Example**  
```js
const YAPS = require('@yaps/sdk')
const appmanager = new YAPS.AppManager()

appmanager.listApps()
.then(result => {
   console.log(result)            // successful response
}).catch(e => console.error(e))   // an error occurred
```
<a name="AppManager+createApp"></a>

### appmanager
Use YAPS AppMAnager, a capability of YAPS Systems Manager,
to create, manage, and deploy an application. The AppManager requires of a
running YAPS platform..createApp(request) ⇒ <code>Promise.&lt;App&gt;</code>
Creates a new application.

**Kind**: instance method of [<code>AppManager</code>](#AppManager)  
**Returns**: <code>Promise.&lt;App&gt;</code> - - The application just created.  
**Todo**

- [ ] if the file uploading fails the state of the application should
change to UNKNOWN


| Param | Type | Description |
| --- | --- | --- |
| request | <code>Object</code> | Request for object creation. |

**Example**  
```js
const request = {
   dirPath: '/path/to/project',
   app: {
       name: 'hello-world',
       description: 'Simple Voice App'
   }
}

appmanager.createApp(request)
.then(result => {
   console.log(result)            // returns the app object
}).catch(e => console.error(e))   // an error occurred
```
<a name="AppManager+getApp"></a>

### appmanager
Use YAPS AppMAnager, a capability of YAPS Systems Manager,
to create, manage, and deploy an application. The AppManager requires of a
running YAPS platform..getApp(name) ⇒ <code>Promise.&lt;App&gt;</code>
Retrives a single application by its reference.

**Kind**: instance method of [<code>AppManager</code>](#AppManager)  
**Returns**: <code>Promise.&lt;App&gt;</code> - [application]  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The app identifier |

**Example**  
```js
appmanager.getApp(name)
.then(result => {
   console.log(result)            // returns the app object
}).catch(e => console.error(e))   // an error occurred
```
