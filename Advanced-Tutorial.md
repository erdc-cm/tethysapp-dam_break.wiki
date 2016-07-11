In this section we will demonstrate advanced elements provided by Tethys Platform.
###1. Start from Intermediate Tutorial
If you have not completed the intermediate tutorial, you can do so [here](https://github.com/erdc-cm/tethysapp-dam_break/wiki/Intermediate-Tutorial).

If you want to skip to the intermediate section or use the solution to continue:
```
$ cd tethysdev
$ git clone https://github.com/erdc-cm/tethysapp-dam_break.git
$ cd tethysapp-dam_break
$ git checkout intermediate
$ t
(tethys)$ python setup.py develop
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

###3. Initialize database
To learn more about using databases in Tethys Platform, click [here](http://docs.tethysplatform.org/en/latest/tutorials/getting_started/model.html).
#####a. Add persistent store to *app.py*:
First import the persistent store at the top:
```python
from tethys_sdk.stores import PersistentStore
```
Next, add the persistent store function to the bottom to store information about dams:
```python
    def persistent_stores(self):
        """
        Add one or more persistent stores
        """
        stores = (PersistentStore(name='dam_info_db',
                                  initializer='dam_break.init_stores.init_dam_info_db',
                                  spatial=True
                ),
        )

        return stores
```
#####b. Create an SQLAlchemy data model in *model.py*:
Import the required libraries:
```python
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy import Column, Integer, Float
from sqlalchemy.orm import sessionmaker

from .app import DamBreak
```
Then add information about your database created in step a.
```
# DB Engine, sessionmaker and base
engine = DamBreak.get_persistent_store_engine('dam_info_db')
SessionMaker = sessionmaker(bind=engine)
Base = declarative_base()
```
Create a class that represents the data to be stored in your database:
```python
# SQLAlchemy ORM definition for the dam_info table
class Dam(Base):
    '''
    SQLAlchemy Dam DB Model
    '''
    __tablename__ = 'dam'

    # Columns
    id = Column(Integer, primary_key=True)
    latitude = Column(Float)
    longitude = Column(Float)
    peak_flow = Column(Float)
    time_peak = Column(Float)
    peak_duration = Column(Float)
    falling_limb_duration = Column(Float)

    def __init__(self, latitude, 
                 longitude, 
                 peak_flow,
                 time_peak,
                 peak_duration,
                 falling_limb_duration):
        """
        Constructor for a dam model
        """
        self.latitude = latitude
        self.longitude = longitude
        self.peak_flow = peak_flow
        self.time_peak = time_peak
        self.peak_duration = peak_duration
        self.falling_limb_duration = falling_limb_duration
```
#####c. Create an initialization script for your database in *init_stores.py*:
```python
# Put your persistent store initializer functions in here
from .model import engine, SessionMaker, Base, Dam

def init_dam_info_db(first_time):
    """
    Initialize dam info database
    """
    # Create tables
    Base.metadata.create_all(engine)
    
    # Initial data
    if first_time:
        # Make session
        session = SessionMaker()

        # Dam 1
        dam1 = Dam(latitude=40.406624,
                   longitude=-111.529133,
                   peak_flow=1000,
                   time_peak=3,
                   peak_duration=1,
                   falling_limb_duration=96)


        session.add(dam1)

        session.commit()
        session.close()
```
#####d. Sync your changes with the database
```
(tethys)$ tethys syncstores dam_break
```
###4. Load Dams into Map
#####a. Modify code in *controller.py* to load in dams into map

More information about the Map View can be found [here](http://docs.tethysplatform.org/en/latest/tethys_sdk/gizmos/map_view.html).

```python
from .model import engine, SessionMaker, Base, Dam

@login_required()
def map(request):
    """
    Controller to handle map page.
    """
    # Create a session
    session = SessionMaker()

    # Query DB for gage objects
    dams = session.query(Dam).all()

    # Transform into GeoJSON format
    features = []
    lat_list = []
    lon_list = []
    for dam in dams:
        lon_list.append(dam.longitude)
        lat_list.append(dam.latitude)
        dam_feature = {
          'type': 'Feature',
          'geometry': {
            'type': 'Point',
            'coordinates': [dam.longitude, dam.latitude]
          },
          'properties': {
              'peak_flow' : dam.peak_flow,
              'time_peak' : dam.time_peak,
              'peak_duration' : dam.peak_duration,
              'falling_limb_duration' : dam.falling_limb_duration,
          }
        }

        features.append(dam_feature)

    #make sure you close the session
    session.close()

    geojson_gages = {
      'type': 'FeatureCollection',
      'crs': {
        'type': 'name',
        'properties': {
          'name': 'EPSG:4326'
        }
      },
      'features': features
    }

    # Define layer for Map View
    delta = 0.01
    geojson_layer = MVLayer(source='GeoJSON',
                            options=geojson_gages,
                            legend_title='Dam Locations',
                            legend_extent=[min(lon_list)-delta, min(lat_list)-delta, max(lon_list)+delta, max(lat_list)+delta])

    # Define initial view for Map View
    view_options = MVView(
        projection='EPSG:4326',
        center=[sum(lon_list)/float(len(lon_list)), sum(lat_list)/float(len(lat_list))],
        zoom=10,
        maxZoom=18,
        minZoom=2
    )

    # Configure the map
    map_options = MapView(height='500px',
                          width='100%',
                          layers=[geojson_layer],
                          view=view_options,
                          basemap='OpenStreetMap',
                          legend=True)

    # Pass variables to the template via the context dictionary
    context = {'map_options': map_options}

    return render(request, 'dam_break/map.html', context)
```
###5. Modify the base template *base.html* to add link to home and map:
```html
...
{% block app_navigation_items %}
  <li class="title">App Navigation</li>
  <li class="active"><a href="{% url 'dam_break:home' %}">Home</a></li>
  <li><a href="{% url 'dam_break:map' %}">Map</a></li>
{% endblock %}
...
```
###6. Add another dam:
#####a. Modify *init_stores.py* and add this:
```python
...
        session.add(dam1)

        dam2 = Dam(latitude=40.598168,
                   longitude=-111.424055,
                   peak_flow=500,
                   time_peak=6,
                   peak_duration=6,
                   falling_limb_duration=40)

        session.add(dam2)
        
        session.commit()
...
```
#####b. Reload database
```
(tethys)$ tethys manage stop
(tethys)$ tethys syncstores dam_break -r
(tethys)$ tethys manage start
``` 
###7. Load Information Into Table
#####a. Add table function to *controllers.py*
```python
@login_required()
def table(request):
    """
    Controller to handle table page.
    """
    # Create a session
    session = SessionMaker()

    # Query DB for dam objects
    dams = session.query(Dam).all()

    # Pass variables to the template via the context dictionary
    context = {'dams': dams}
    
    rendered_page = render(request, 'dam_break/table.html', context)
    
    #make sure you close the session before exiting
    session.close()
    
    return rendered_page
```
#####b. Create *table.html* in the templates folder
More information about the advanced templates can be found [here](http://docs.tethysplatform.org/en/latest/tutorials/getting_started/url_variables.html#modify-the-template).
```html
{% extends "dam_break/base.html" %}

{% block app_content %}
  <h1>Table of Dams</h1>
  <table class='table table-striped'>
  <tr>
    <th>ID</th>
    <th>Peak Flow</th>
    <th>Time to Peak</th>
    <th>Peak Duration</th>
    <th>Falling Limb Duration</th>
  </tr>

  {% for dam in dams %}
  <tr id='{{ dam.id }}'>
      <td style="vertical-align: middle;">{{ dam.id }}</td>
      <td style="vertical-align: middle;">{{ dam.peak_flow }}</td>
      <td style="vertical-align: middle;">{{ dam.time_peak }}</td>
      <td style="vertical-align: middle;">{{ dam.peak_duration }}</td>
      <td style="vertical-align: middle;">{{ dam.falling_limb_duration }}</td>
  </tr>
  {% endfor %}
  </table>
{% endblock %}
```
#####c. Add url in *app.py*
```python
...
                    UrlMap(name='table',
                           url='dam-break/table',
                           controller='dam_break.controllers.table'),
...
```
#####d. Add link to page in *base.html*
```html
...
  <li><a href="{% url 'dam_break:map' %}">Map</a></li>
  <li><a href="{% url 'dam_break:table' %}">Table</a></li>
{% endblock %}
...
```
#####e. Click on the link in your navigation page and see if it worked.

###8. Make active link change based on page
Modify *base.html*:
```html
...
{% block app_navigation_items %}
  <li class="title">App Navigation</li>
  <li {% if request.path == "/apps/dam-break/" %} class="active" {% endif %}><a href="{% url 'dam_break:home' %}">Home</a></li>
  <li {% if 'map' in request.path %} class="active" {% endif %}><a href="{% url 'dam_break:map' %}">Map</a></li>
  <li {% if 'table' in request.path %} class="active" {% endif %}><a href="{% url 'dam_break:table' %}">Table</a></li>
{% endblock %}
...
```
###9. Check your work
The solution to this tutorial is located here: https://github.com/erdc-cm/tethysapp-dam_break/tree/advanced
