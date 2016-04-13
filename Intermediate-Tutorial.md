In this section, we will demonstrate intermediate elements provided by Tethys Platform.
###1. Start from Beginner Tutorial
If you have not completed the beginner tutorial, you can do so [here](https://github.com/erdc-cm/tethysapp-dam_break/wiki/Beginner-Tutorial).

If you want to skip to the beginner section or use the solution to continue:
```
$ cd tethysdev
$ git clone https://github.com/erdc-cm/tethysapp-dam_break.git
$ cd tethysapp-dam_break
$ git checkout beginner
$ t
(tethys)$ python setup.py develop
```
Note: 't' is an alias. To learn how to create one, click [here](https://github.com/erdc-cm/tethysapp-dam_break/wiki/Beginner-Tutorial#a-create-an-alias-for-your-python-virtual-environment)

###2. Start development server
If you have not done so already, start the development server:
```
(tethys)$ tethys manage start
```

###3. Create form to submit to hydrograph page

#####a. Open *home.html*. Then set form action to submit to hydrograph page as shown:
```html
...
{% block app_content %}
  <h1>Generate Flood Hydrograph</h1>
  <p>Use the controls below to adjust the flood hydrograph parameters.</p>
  <form id='hydrograph-form' action="{% url 'dam_break:hydrograph' %}" method="post">
    ...
  </form>
{% endblock %}
...
```
#####b. Open *controllers.py*. Then change the hydrograph function code to:
```python
@login_required()
def hydrograph(request):
    """
    Controller for the hydrograph page.
    """
    # Default Values
    peak_flow = 800.0
    time_to_peak = 6
    peak_duration = 6
    falling_limb_duration = 24

    if request.POST  and 'submit' in request.POST:
        peak_flow = float(request.POST['peak_flow'])
        time_to_peak = int(request.POST['time_to_peak'])
        peak_duration = int(request.POST['peak_duration'])
        falling_limb_duration = int(request.POST['falling_limb_duration'])

    context = {}

    return render(request, 'dam_break/hydrograph.html', context)
```
###4. Create custom functions to generate the hydrograph and file

#####a. Create *utilities.py* in the dam_break folder and add the code:
```python
from datetime import datetime, timedelta
import os

def generate_flood_hydrograph(peak_flow, time_to_peak, peak_duration, falling_limb_duration):
    """
    Returns a flood hydrograph as a list of time value pairs.
    """
    # Magic numbers
    TIMESTEPS_PER_HOUR = 6 # for 10 minute timesteps (i.e.: 6 * 10 = 60)
    BUFFER_TIMESTEPS = 5
    INITIAL_FLOW = 0.0
    TIME_STEP = timedelta(minutes=10)
    FIRST_STAGE_FACTOR = 1.0 / 3.0
    DECIMALS = 2

    # Initial conditions
    hydrograph = []
    date = datetime(year=2010, month=6, day=7, hour=11, minute=50)

    # Initial Buffer
    for i in range(BUFFER_TIMESTEPS):
        date += TIME_STEP
        hydrograph.append([date, INITIAL_FLOW])

    # Calculate Rising Limb
    steps = int(time_to_peak * TIMESTEPS_PER_HOUR)
    rise_rate = peak_flow / steps

    for i in range(steps):
        date += TIME_STEP
        flow = INITIAL_FLOW + (rise_rate * (i + 1))
        hydrograph.append([date, round(flow, DECIMALS)])

    # Calculate Peak Duration
    steps = int(peak_duration * TIMESTEPS_PER_HOUR)

    for i in range(steps):
        date += TIME_STEP
        hydrograph.append([date, peak_flow])

    # Calculate Falling Limb
    ## First Stage
    first_stage_flow = peak_flow * FIRST_STAGE_FACTOR
    first_stage_duration = falling_limb_duration * FIRST_STAGE_FACTOR
    steps = int(first_stage_duration * TIMESTEPS_PER_HOUR)
    rate = (peak_flow - first_stage_flow) / steps
    
    for i in range(steps):
        date += TIME_STEP
        flow = peak_flow - (rate * (i + 1))
        hydrograph.append([date, round(flow, DECIMALS)])

    ## Second Stage
    second_stage_duration = falling_limb_duration - first_stage_duration
    steps = int(second_stage_duration * TIMESTEPS_PER_HOUR)
    rate = first_stage_flow / steps

    for i in range(steps):
        date += TIME_STEP
        flow = first_stage_flow - (rate * (i + 1))
        hydrograph.append([date, round(flow, DECIMALS)])

    # Trailing Buffer
    for i in range(BUFFER_TIMESTEPS):
        date += TIME_STEP
        hydrograph.append([date, INITIAL_FLOW])

    return hydrograph


def write_hydrograph_input_file(username, hydrograph):
    """
    Create the GSSHA input file needed to run the model.
    """
    project_directory = os.path.dirname(__file__)
    user_workspace = os.path.join(project_directory, 'workspaces', 'user_workspaces')

    if not os.path.exists(user_workspace):
        os.makedirs(user_workspace)

    input_file = os.path.join(user_workspace, 'ProvoStochastic.ihg')
    
    with open(input_file, 'w') as f:
        f.write('NUMPT 1\r\n')
        f.write('POINT 1 1 0.0\r\n')
        f.write('NRPDS {0}\r\n'.format(len(hydrograph)))

        for step in hydrograph:
            date = step[0]
            flow = step[1]

            # INPUT 2010 06 07 12 00 0.000000
            line = 'INPUT {0} {1:02d} {2:02d} {3:02d} {4:02d} {5}\r\n'.format(
                date.year,
                date.month,
                date.day,
                date.hour,
                date.minute,
                round(flow, 6)
            )

            f.write(line)
```
###5. Add Plot Gizmo to hydrograph page
#####a. Edit *controllers.py*
First add this to your import statements at the top:
```python
from .utilities import generate_flood_hydrograph, write_hydrograph_input_file
```
Then add this code to the end of the hydrograph function:
```python
@login_required()
def hydrograph(request):
    """
    Controller for the hydrograph page.
    """
    ...
    # Generate hydrograph
    hydrograph = generate_flood_hydrograph(
        peak_flow=peak_flow, 
        time_to_peak=time_to_peak, 
        peak_duration=peak_duration, 
        falling_limb_duration=falling_limb_duration
    )

    # Write GSSHA file
    write_hydrograph_input_file(
        username=request.user.username, 
        hydrograph=hydrograph                  
    )

    # Configure the Hydrograph Plot View
    flood_hydrograph_plot = HighChartsTimeSeries(
            title='Flood Hydrograph',
            y_axis_title='Flow',
            y_axis_units='cms',
            series=[
               {
                   'name': 'Flood Hydrograph',
                   'color': '#0066ff',
                   'data': hydrograph
               },
            ]
    )

    flood_plot = PlotView(
        highcharts_object=flood_hydrograph_plot,
        width='100%',
        height='500px'
    )

    context = {'flood_plot': flood_plot}

    return render(request, 'dam_break/hydrograph.html', context)
```
#####a. Open *hydrograph.html* and change the code to add the plot gizmo as shown:
```html
{% extends "dam_break/base.html" %}
{% load tethys_gizmos %}

{% block app_content %}
  {% gizmo highcharts_plot_view flood_plot %}
{% endblock %}
```
###6. Add Map
#####a. Create *map.html* in the templates folder and add:
```html
{% extends "dam_break/base.html" %}
{% load tethys_gizmos %}

{% block app_content %}
  <h1>Dam Locations</h1>
  {% gizmo map_view map_options %}
{% endblock %}
```
#####b. Add a map function to *controllers.py* and add:
```python
@login_required()
def map(request):
    """
    Controller to handle map page.
    """

    # Define the map view
    initial_view = MVView(
        projection='EPSG:4326',
        center=[-111.6390, 40.25715],
        zoom=12
    )

    map_options = MapView(height='475px',
                          width='100%',
                          layers=[],
                          legend=True,
                          view=initial_view
    )

    context = {'map_options': map_options}
    
    return render(request, 'dam_break/map.html', context)
```
#####c. Add a map url to *app.py*:
```python
                    UrlMap(name='map',
                           url='dam-break/map',
                           controller='dam_break.controllers.map'),
```

###7. Check your work
The solution to this tutorial is located here: https://github.com/erdc-cm/tethysapp-dam_break/tree/intermediate