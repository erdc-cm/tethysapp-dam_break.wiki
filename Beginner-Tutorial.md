In this section, we will go through the steps to set up your app and some simple elements provided by Tethys Platform.

####1. Creating Your App
*See http://docs.tethysplatform.org/en/latest/tutorials/getting_started/scaffold.html#create-a-new-tethys-app-project for more information.*

a. Create an alias for your python virtual environment:
```
vim ~/.bashrc
```
Then, at the end of the file paste:
```
alias t='. /usr/lib/tethys/bin/activate'
```

b. Create a new app using the following command:
```
        $ t
(tethys)$ cd ~/tethysdev
(tethys)$ tethys scaffold dam_break
```
b. Copy data into "data" directory

c. Install the app for development:
```
(tethys)$ cd tethysapp-dam_break
(tethys)$ python setup.py develop
```
d. Start the development server again and browse to the new app:
```
(tethys)$ tethys manage start
```
e. Open the new app project in Sublime using File > Open Folder..., select the "tethysapp-dam_break", and press "Open".

2. Create a New Directory in the app project directory (i.e.: dam_break) called "data" and copy the CSV files into it.

##### CREATE A FORM ON HOME PAGE ######

### home.html
```
{% extends "dam_break/base.html" %}
{% load tethys_gizmos %}

{% block app_content %}
  <h1>Generate Flood Hydrograph</h1>
  <p>Use the controls below to adjust the flood hydrograph parameters.</p>
  <form id='hydrograph-form' action="" method="post">
    {% csrf_token %}
    {% gizmo range_slider peak_flow_slider %}
    {% gizmo range_slider time_peak_slider %}
    {% gizmo range_slider peak_duration_slider %}
    {% gizmo range_slider falling_limb_duration %}
  </form>
{% endblock %}

{% block app_actions %}
  {% gizmo button submit_button %}
{% endblock %}
```
### controllers.py
```python
from tethys_apps.sdk.gizmos import *

def home(request):
    """
    Controller for the app home page.
    """
    peak_flow_slider = RangeSlider(
                display_text='Peak Flow (cms)',
                name='peak_flow',
                min=500,
                max=2400,
                initial=800,
                step=50
    )

    time_peak_slider = RangeSlider(
                display_text='Time to Peak (hrs.)',
                name='time_to_peak',
                min=1,
                max=12,
                initial=6,
                step=1
    )

    peak_duration_slider = RangeSlider(
                display_text='Peak Duration (hrs.)',
                name='peak_duration',
                min=1,
                max=12,
                initial=6,
                step=1
    )

    falling_limb_duration = RangeSlider(
                display_text='Falling Limb Duration (hrs.)',
                name='falling_limb_duration',
                min=48,
                max=96,
                initial=72,
                step=1
    )

    submit_button = Button(
                display_text='Generate Hydrograph',
                name='submit',
                attributes='form=hydrograph-form',
                submit=True
    )

    context = {'peak_flow_slider': peak_flow_slider,
               'time_peak_slider': time_peak_slider,
               'peak_duration_slider': peak_duration_slider,
               'falling_limb_duration': falling_limb_duration,
               'submit_button': submit_button
    }

    return render(request, 'dam_break/home.html', context)
```