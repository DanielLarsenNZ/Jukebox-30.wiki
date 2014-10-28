Azure SDK teams merged the Table Storage APIs halfway through my project, I assume for good reason, but frustrating none the less. In the old "azure" NPM package you could just insert a simple entity like this:

```javascript
var jukebox = { id:"abc123", name:"My awesome Jukebox", whenCreated:new Date() };
tableService.insertEntity("jukeboxes", jukebox, function (error) {
    // ...
});
```

Now `insertEntity()` expects a more complex entity, like this. Note the type meta-data on the Date property:

```javascript
var jukebox = { id:{"_":"abc123"}, name:{"_":"My awesome Jukebox"}, whenCreated:{"_":new Date(), "$":"Edm.Date" };
```

The SDK provides a `azure.TableUtilities.entityGenerator` helper function but it requires you to specify the type when setting each property. See [How to use Table Storage](http://azure.microsoft.com/en-us/documentation/articles/storage-nodejs-how-to-use-table-storage/#add-entity) to see what I mean.

This was all made clear to me in [@Philoushka](https://twitter.com/Philoushka)'s excellent blog post [Azure Table Storage Library For Node.js Frustrations](http://www.devtxt.com/blog/azure-table-storage-library-for-nodejs-frustrations).

This is a pain and is obviously not as easy and simple as the old API. I think Node.js devs would like a simple entity story, even if it is not as flexible and reliable. Knowing Microsoft they will have an answer for this, but in the meantime I found a helper function in azure-common that helps to map entity properties to those that Table Storage is expecting.

So now you can find two helper functions in [tablestorage.js](https://github.com/DanielLarsenNZ/Hacking-on-Azure/blob/68d7e1b4a6f932b94ec7bfbc4ba18ba9656a21e2/Jukebox.Web/services/tablestorage.js#L83), `mapToEntity()` and `mapToEntry()` which extend @Philoushka's mapper idea with automatic typing.

```javascript
var mapToEntity = function(entry) {
	var entity = new Object();
	entity._entry = entry;
	for (var key in entry) {
		entity[key] = entry[key]["_"];
	}
	return entity;
}
```

```javascript
var mapToEntry = function (entity) {
	var edmType = _common.edmType;
	
	var entry = new Object();
	for (var key in entity) {
		entry[key] = { "_": entity[key], "$": edmType.propertyType(entity[key]) };
	}
	return entry;
}
```

As usual, comments are contributions to improve this code are welcomed.

My other lesson learned was to set NPM version numbers in package.json. If I had of done that I could have migrated my tableservice to the new API in a controlled way, not the car-crash that I came across when I cloned a clean copy of my project and ran `npm install` and then `build`.

### Some links
* http://www.devtxt.com/blog/azure-table-storage-library-for-nodejs-frustrations
* http://blogs.msdn.com/b/windowsazurestorage/archive/2014/06/26/microsoft-azure-storage-client-module-for-node-js-v-0-2-0.aspx
* http://azure.microsoft.com/en-us/documentation/articles/storage-nodejs-how-to-use-table-storage/
* https://github.com/DanielLarsenNZ/Hacking-on-Azure/issues/22
* https://github.com/DanielLarsenNZ/Hacking-on-Azure/issues/23

