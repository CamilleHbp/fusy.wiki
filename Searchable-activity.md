
# SearchableActivity
Android search has some configuration you need to know about.

Steps
 1. [Create a search interface](#search-interface)
 2. [Create a searchable configuration](#searchable-configuration)
 3. [Create a searchable activity](#searchable-activity)
 4. [Edit the app's manifest](#edit-the-manifest)

## Search interface
Create a custom menu for the action bar in *res/menu/menu_main.xml*
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu
	xmlns:android="http://schemas.android.com/apk/res/android"
	xmlns:app="http://schemas.android.com/apk/res-auto">
	<item
		android:id="@+id/menu_search"
		android:icon="@drawable/ic_search_white_24dp"
		android:title="@string/search_title"
		app:showAsAction="ifRoom"
		app:actionViewClass="androidx.appcompat.widget.SearchView">
	</item>
</menu>
```

Now we need to edit the activity that will **initiate the search** so that it inflates the menu_main.xml and get the [SearchView] and set the searchable configuration.

In **MyActivity.kt** add the following function:
```kotlin
override fun onCreateOptionsMenu(menu: Menu?): Boolean {
	menuInflater.inflate(R.menu.menu_main, menu)
	
        // Get the SearchView and set the searchable configuration
        val searchManager = getSystemService(Context.SEARCH_SERVICE) as SearchManager
        (menu!!.findItem(R.id.menu_search).actionView as SearchView).apply {
            // Assumes the configuration of searchable activity is correct
            setSearchableInfo(searchManager.getSearchableInfo(componentName))
        }
        return super.onCreateOptionsMenu(menu)
    }
```
## Searchable configuration
Create the following configuration in *res/xml/searchable.xml*
```xml
<?xml version="1.0" encoding="utf-8"?>  
<searchable
	xmlns:android="http://schemas.android.com/apk/res/android"
	android:label="@string/app_label"
	android:hint="@string/search_hint">
</searchable>
```

## Searchable activity
The search query is sent to the searchable activity through an **Intent**.
You need to extract the query string from the **Intent** bundle to use it in the activity.

Add the following code to the **SearchableActivity.kt** *onCreate()* method:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
	super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_searchable)

        // Verify the action and get the query
        if (Intent.ACTION_SEARCH == intent.action) {
            intent.getStringExtra(SearchManager.QUERY)?.also { query ->
	            search(query)
	        }
	}
}
```
## Edit the manifest
Edit *AndroidManifest.xml*.
There are two steps here:

 1. Declare the activity that will initiate the search:
 ```xml
<activity android:name=".MyActivity">
	<meta-data
		android:name="android.app.default_searchable"
		android:value=".SearchableActivity"/>
</activity>
```

 2. Declare the activity that will perform the search
```xml
<activity android:name=".SearchableActivity">
	<intent-filter>  
		<action android:name="android.intent.action.SEARCH"/>
	</intent-filter>
	<meta-data
		android:name="android.app.searchable"
		android:resource="@xml/searchable"/>  
</activity>
```