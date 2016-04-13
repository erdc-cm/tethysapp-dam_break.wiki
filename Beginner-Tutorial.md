In this section, we will go through the steps to set up your app and some simple elements provided by Tethys Platform.

###1. Creating Your App
*See http://docs.tethysplatform.org/en/latest/tutorials/getting_started/scaffold.html#create-a-new-tethys-app-project for more information.*

#####a. Create an alias for your python virtual environment:
To do this, first open the ~/.bashrc file.
```
$ vim ~/.bashrc
```
Then, at the end of the file paste this and save it:
```
alias t='. /usr/lib/tethys/bin/activate'
```
Next, close and reopen your terminal to activate it.

#####b. Create a new app using the following command:
```
        $ t
(tethys)$ cd ~/tethysdev
(tethys)$ tethys scaffold dam_break
```
#####d. Install the app for development:
```
(tethys)$ cd tethysapp-dam_break
(tethys)$ python setup.py develop
```
#####e. Start the development server again and browse to the new app:
```
(tethys)$ tethys manage start
```
Then, open the app in your browser: 
http://localhost:8000/apps/dam_break.

###2. Open in Editor
There are many very good editors out there and if you have your own preferred version you can feel free to skip this part. In this tutorial we will use Spyder.

#####a. Install Syder:
```
$ sudo apt-get install spyder
```
#####b. Start Syder:
```
$ spyder &
```
#####c. Select working directory
Select your working directory by selecting the grey folder in the top right:

![Select working directory in Spyder](https://github.com/erdc-cm/tethysapp-dam_break/blob/master/img/spyder_select_folder.png)

#####d. View App Scaffold
You can expand the folders to see the app scaffold created:

![App scaffold](https://github.com/erdc-cm/tethysapp-dam_break/blob/master/img/app_scaffold.png)
###3. Add app description
Open *app.py* in the main folder (tethysapp/dam_break) and change your app description.
```python
...
    description = 'This app is for demonstrating how to use Tethys Platform.'
...
```
###4. Create a Form on Your Home Page

#####a. In your templates folder, open *home.html*. Then add this code:
To learn more about templates, click [here](http://docs.tethysplatform.org/en/latest/tutorials/getting_started/view.html).
```html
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
#####b. Back two directories in the dam_break folder, open *controllers.py*. Then add this code:
To learn more about controllers, click [here](http://docs.tethysplatform.org/en/latest/tutorials/getting_started/controller.html).
```python
from django.shortcuts import render
from django.contrib.auth.decorators import login_required
from tethys_sdk.gizmos import *

@login_required()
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
Notice that there are Gizmos. To learn more about Gizmos, click [here](http://docs.tethysplatform.org/en/latest/tethys_sdk/gizmos.html). 
Also, on your local instance there are examples of Gizmos at http://localhost:8000/developer/gizmos.

###5. Create a new page for the hydrograph plot

#####a. In your templates folder, create *hydrograph.html*. Then add this code:
```html
{% extends "dam_break/base.html" %}

{% block app_content %}
  <h1>Flood Hydrograph</h1>
{% endblock %}
```

#####b. Back two directories in the dam_break folder, open *controllers.py*. Then add this code under the *home* function:
```python
@login_required()
def hydrograph(request):
    """
    Controller for the hydrograph page.
    """
    context = {}

    return render(request, 'dam_break/hydrograph.html', context)
```
#####c. In the same dam_break folder, open *app.py*. Then add this code:
To learn more about URL mapping, click [here](http://docs.tethysplatform.org/en/latest/tutorials/getting_started/url_mapping.html).
```python
                    UrlMap(name='hydrograph',
                           url='dam-break/hydrograph',
                           controller='dam_break.controllers.hydrograph'),
```
###6. Check your work
The solution to this tutorial is located here: https://github.com/erdc-cm/tethysapp-dam_break/tree/beginner