Widgets are the type of plugins that run on the dashboard views (main, business unit and machine group). The primary components of a plugin are:

* A ``.yapsy-plugin`` file
* Some python code
* One or more templates

We will be using the included Disk Space widget as a worked example. Plugins are written in python - you need a basic understanding of python, and knowledge of Django is helpful (but not required).

## The .yapsy-plugin

The ``.yapsy-plugin`` is how Sal knows about your plugin. The filename should match the name of your plugin.

``` diskspace.yapsy-plugin
[Core]
Name = DiskSpace
Module = diskspace

[Documentation]
Author = Graham Gilbert
Version = 0.1
Website = http://grahamgilbert.com
```

## The python

(This section is a work in progress - community contributions are welcomed!)

Please see the inline comments to see what bits you need for a plugin.

``` diskspace.py
from yapsy.IPlugin import IPlugin
from yapsy.PluginManager import PluginManager
from django.template import loader, Context
from django.db.models import Count
from server.models import *
from django.shortcuts import get_object_or_404
import server.utils as utils

# This class name MUST match what you put in your .yapsy-plugin
class DiskSpace(IPlugin):
    # This is the width of the widget - the content section is split into columns of
    # 12, so a width of 4 would allow three widgets to be on the row. You MUST return an integer
    def widget_width(self):
        return 4

    # The type for a widget style plugin should be 'builtin' (yes, this should change)
    def plugin_type(self):
        return 'builtin'

    # This is the string that displays in the plugin selection screen
    def get_description(self):
        return 'Available disk space'

    def widget_content(self, page, machines=None, theid=None):
        # machines will be a group of machines that is correctly filtered for the view your plugin will be shown on - either all the machines, a Business Unit or a Machine Group.

        # There are three possible views we're going to be rendering to - front, bu_dashbaord and group_dashboard. If page is set to bu_dashboard, or group_dashboard, you will be passed a business_unit or machine_group id to use (mainly for linking to the right search).

        # Templates will usually be found in yourusername/templates/

        # We're showing on the main page
        if page == 'front':
            t = loader.get_template('plugins/traffic_lights_front.html')

        # We're on a business unit's page
        if page == 'bu_dashboard':
            t = loader.get_template('plugins/traffic_lights_id.html')

        # We're on a machine group's page
        if page == 'group_dashboard':
            t = loader.get_template('plugins/traffic_lights_id.html')

        # We can operate on the set of machines we were given.
        # Here we filter those with less than 80% hd space used and then count them.
        try:
            disk_ok = machines.filter(hd_percent__lt=80).count()
        except:
            disk_ok = 0

        try:
            disk_warning = machines.filter(hd_percent__range=["80", "89"]).count()
        except:
            disk_warning = 0

        try:
            disk_alert = machines.filter(hd_percent__gte=90).count()
        except:
            disk_alert = 0

        # All of these things are going to be sent to the template (chosen above)
        c = Context({
            'title': 'Disk Space',
            'ok_label': '< 80%',
            'ok_count': disk_ok,
            'warning_label': '80% +',
            'warning_count': disk_warning,
            'alert_label': '90% +',
            'alert_count': disk_alert,
            'plugin': 'DiskSpace',
            'theid': theid,
            'page': page
        })
        return t.render(c)

    # This is what is called when you choose the machine listing - it is optional if your widget isn't "clickable".
    def filter_machines(self, machines, data):
        if data == 'ok':
            machines = machines.filter(hd_percent__lt=80)
            title = 'Machines with less than 80% disk utilization'

        elif data == 'warning':
            machines = machines.filter(hd_percent__range=["80", "89"])
            title = 'Machines with 80%-90% disk utilization'

        elif data == 'alert':
            machines = machines.filter(hd_percent__gte=90)
            title = 'Machines with more than 90% disk utilization'

        else:
            machines = None

        # Return the filtered machines and the title that is shown above the listing
        return machines, title

```

## The templates

It is easiest to use two templates: one for the front page and another for the 'id' pages - the business unit and machine group pages. They are HTML (using [bootstrap](http://getbootstrap.com) for the layout).

Apart from displaying your desired data, you should note the URLs that are called for showing the machine list. For the front page you are calling ``machine_list_front`` and passing it the name of your plugin (or simply ``plugin`` if you passed in the name from your plugin), and any data you want ``filter_machines`` to use.

``` plugins/traffic_lights_front.html
<div class="panel panel-default panel-traffic-light">
    <div class="panel-heading">
        {{ title }}
    </div>
    <!-- /.panel-heading -->
    <div class="panel-body">
        <a href="{% url 'machine_list_front' plugin 'ok' %}" class="btn btn-success">
            <span class="bigger"> {{ ok_count }} </span>
            <br /> {{ ok_label }}
        </a>

        <a href="{% url 'machine_list_front' plugin 'warning' %}" class="btn btn-warning">
            <span class="bigger"> {{ warning_count }} </span>
            <br /> {{ warning_label }}
        </a>

        <a href="{% url 'machine_list_front' plugin 'alert' %}" class="btn btn-danger">
            <span class="bigger"> {{ alert_count }} </span>
            <br /> {{ alert_label }}
        </a>
    </div>
</div>
```

For any other page you are passing the same information to ``machine_list_id``, along with what type of page we're displaying (``business_unit`` or ``machine_group``) and that item's unique ID.

``` plugins/traffic_lights_id.html
<div class="panel panel-default">
    <div class="panel-heading">
        {{ title }}
    </div>
    <!-- /.panel-heading -->
    <div class="panel-body">
        <a href="{% url 'machine_list_id' plugin 'ok' page theid %}" class="btn btn-success">
            <span class="bigger"> {{ ok_count }} </span>
            <br /> {{ ok_label }}
        </a>

        <a href="{% url 'machine_list_id' plugin 'warning' page theid %}" class="btn btn-warning">
            <span class="bigger"> {{ warning_count }} </span>
            <br /> {{ warning_label }}
        </a>

        <a href="{% url 'machine_list_id' plugin 'alert' page theid %}" class="btn btn-danger">
            <span class="bigger"> {{ alert_count }} </span>
            <br /> {{ alert_label }}
        </a>
    </div>
</div>
```
