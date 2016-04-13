In this section, we will demonstrate master javascript elements provided by Tethys Platform.
###1. Start from Advanced Tutorial
If you have not completed the advanced tutorial, you can do so [here](https://github.com/erdc-cm/tethysapp-dam_break/wiki/Advanced-Tutorial).

If you want to skip to the master javascript section or use the solution to continue:
```
$ cd tethysdev
$ git clone https://github.com/erdc-cm/tethysapp-dam_break.git
$ cd tethysapp-dam_break
$ git checkout advanced
$ t
(tethys)$ python setup.py develop
(tethys)$ tethys syncstores dam_break
```
Note: 't' is an alias. To learn how to create one, click [here](https://github.com/erdc-cm/tethysapp-dam_break/wiki/Beginner-Tutorial#a-create-an-alias-for-your-python-virtual-environment).

###2. Start development server
If you have not done so already, start the development server:
```
(tethys)$ tethys manage start
```
You will also need to start the postgis docker container:
```
(tethys)$ tethys docker init -c postgis
```
###3. Web browser developer tools
Most browsers now have web developer consoles where you can see your code and interact with it.
Here are examples you can look at:

1. Firefox - https://developer.mozilla.org/en-US/Learn/Common_questions/What_are_browser_developer_tools
2. Chrome - https://developer.chrome.com/devtools

There are many other browsers and modern versions usually have developer tools.

###4. Selecting Layers On Map:
#####a. Modify map function in *controllers.py* to make the layer selectable:
```
...
    geojson_layer = MVLayer(source='GeoJSON',
                            options=geojson_gages,
                            legend_title='Dam Locations',
                            legend_extent=[min(lon_list)-delta, min(lat_list)-delta, max(lon_list)+delta, max(lat_list)+delta],
                            feature_selection=True)
... 
```
#####b. Create *map.js* in public/js
Add this to your script:
```javascript
$(function() {
    m_select_interaction = TETHYS_MAP_VIEW.getSelectInteraction();
    //when selected, call function to make hydrograph
    m_select_interaction.getFeatures().on('change:length', function(e) {
      if (e.target.getArray().length > 0) {
        // this means there is at least 1 feature selected
        var selected_feature = e.target.item(0); // 1st feature in Collection
        console.log(selected_feature.get('peak_flow'));
        console.log(selected_feature.get('time_peak'));
        console.log(selected_feature.get('peak_duration'));
        console.log(selected_feature.get('falling_limb_duration'));
      }
    });
});
```
Note: This uses OpenLayers 3. Check [here](http://docs.tethysplatform.org/en/latest/tethys_sdk/gizmos/map_view.html#javascript-api) to find out the current version. It should have a link to the Openlayers API.

#####c. Load script into *map.html*
First, you need to load staticfiles at the top:
```html
{% extends "dam_break/base.html" %}
{% load tethys_gizmos %}
{% load staticfiles %}
...
```
Then at the end, load in your script:
```html
...
{% block scripts %}
  {{ block.super }}
  <script src="{% static 'dam_break/js/map.js' %}" type="text/javascript"></script>
{% endblock %}
```
#####d. Check your browser console.
Go to http://localhost:8000/apps/dam_break/map and then open your console. 
Click on a dam and you should see data pop up.