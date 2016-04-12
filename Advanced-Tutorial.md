In this section, we will demonstrate advanced elements provided by Tethys Platform.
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

###2. Initialize database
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
###3. Load Dams into Map
a. Modify code in *controller.py* to load in dams into map:
```python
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
          }
          'properties': {
              'peak_flow' : dam.peak_flow,
              'time_peak' : dam.time_peak,
              'peak_duration' : dam.peak_duration,
              'falling_limb_duration' : dam.falling_limb_duration,
          }
        }

        features.append(dam_feature)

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
###4. Modify the base template *base.html* to add link to home and map:
```
...
{% block app_navigation_items %}
  <li class="title">App Navigation</li>
  <li class="active"><a href="{% url 'dam_break:home' %}">Home</a></li>
  <li><a href="{% url 'dam_break:map' %}">Map</a></li>
{% endblock %}
...
```
###4. Add another dam & make layer selectable:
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
#####c. Modify map function in *controllers.py* to make layer selectable:
```
...
    geojson_layer = MVLayer(source='GeoJSON',
                            options=geojson_gages,
                            legend_title='Dam Locations',
                            legend_extent=[min(lon_list)-delta, min(lat_list)-delta, max(lon_list)+delta, max(lat_list)+delta],
                            feature_selection=True)
... 
```
#####d. Create *map.js* in public/js and add:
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
#####e. You should see the data logged in your browsers console.
