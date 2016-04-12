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
To learn more about using databases in tethys platform, click [here](http://docs.tethysplatform.org/en/latest/tutorials/getting_started/model.html).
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
```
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
        dam1 = Dam(latitude=40.23812952992122,
                   longitude=-111.69585227966309,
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