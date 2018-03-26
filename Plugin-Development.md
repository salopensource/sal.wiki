## Plugin development overview
The plugin development process begins with creating a properly structured plugin directory in a place where Sal can find it. This directory will contain several files. First, a Yapsy plugin file to specify some metadata about the plugin and allow the plugin system to find the plugin should be created. The plugin file itself is a python file with a single class definition, as specified in the Yapsy file. The plugin will need a Django template file to render its output for display. Finally, scripts may optionally include any number of scripts for clients to run, which can then submit custom data to the Sal database for the plugin to use in generating its output.

## Plugin folder structure
The plugin folder structure should be named for the plugin it contains and should be structured as below (using "encryption" as the example plugin's name).
- encryption (dir)
    - encryption.py (Plugin python module)
    - encryption.yapsy-plugin (Yapsy metadata file)
    - scripts (dir) (optional)
        - script.py (Any name, any number, executable script files)
        - ...
    - templates (dir)
        - encryption.html (Django template file)

## The .yapsy-plugin file

The `.yapsy-plugin` is how Sal knows about your plugin. The filename should match the name of your plugin. The file itself is in the Python INI format. There is one required section: `[Core]` and the two required key-value pairs: `Name` and `Module`. `Module` should match the filename of the plugin's python module. `Name` is the name of the class contained in the plugin file.

You can also include other data about the plugin, like in the example below.

``` encryption.yapsy-plugin
[Core]
Module = encryption
Name = Encryption

[Documentation]
Author = Graham Gilbert
Version = 0.1
Website = http://grahamgilbert.com
```

## The python module

### Setup
Most of the work in preprocessing data for plugins is handled by the `Widget`, `ReportPlugin`, and `DetailPlugin` classes, so creating a plugin is primarily about boilerplate class setup and customization for just those features which make the plugin unique.

Sal plugins should import `sal.plugin`. This module is what gives the plugin access to plugin base classes.

```
import sal.plugin
```

Each plugin module should specify *one* class; a subclass of one of Sal's plugin base classes. As discussed on the [[Plugin Overview]], there are three kinds of plugins: Widgets, Reports, and Machine Detail Plugins. These types are represented by three classes in the `sal.plugin` module:

| Type | Base Class |
| ---- | ----------: |
|Widget|`Widget`|
|Report|`ReportPlugin`|
|Machine Detail Plugin|`DetailPlugin`|


For example, the Encryption plugin is a `Widget`:

```
class Encryption(sal.plugin.Widget):
    
    # ...
```

One small gotcha here; you must import `sal.plugin` and specify it in full here due to the way Yapsy finds and loads plugins. If you copy the above, you will be fine. If you `from sal.plugin import Widget` and then just use `class Encryption(Widget):` you will be in a world of hurt.

#### Metadata
Sal `Plugin`s have several metadata attributes which you can either set, or accept the default values.

| Attribute Name | Python data type | Default Value | Description |
| -------------- | -----------------| ------------- | ----------- |
| `description` | `str` | `''` (empty string) | A short description, displayed on the plugin settings pages. |
| `only_use_deployed_machines` | `bool` | `True` | Whether to get only deployed machines (which is what most plugins use), or whether to get _all_ machines (example, the status plugin) in the queryset handed to the plugin. |
| `model` | `django.db.model` | `sal.server.models.Machine` | Determines which model the plugin should use for its `get_queryset` call. If used to set anything other than `Machine`, you will probably have to override `get_queryset` to handle the different model structure. |
| `supported_os_families` | `list` of `str` | `['Darwin']` | Which OS families this plugin's data should be filtered to, as well as which client machines should process this plugin's scripts. It is best to use `sal.plugin.OSFamilies.darwin`, `sal.plugin.OSFamilies.linux`, etc, rather than specifying the OS name directly. |
| `template` | `str` | `''` (empty string) | Relative path to the plugin's template file. If left blank, the plugin will try to use `<plugin_name>/templates/<plugin_name>.html`. |
| `widget_width` | `int` | `4` for `Widget` and `DetailPlugin`, `12` for `ReportPlugin` | Number of layout columns the plugin output should use |

### Override `Plugin` methods
All `Plugin` subclasses define a `get_context(queryset, **kwargs)` method. Additionally, `Widget` and `Report` may present links to a list of machines which match some subelement of the plugin's data. For example, the Encryption plugin links for seeing a list of all encrypted machines, all unencrypted machines, and all machines which have an unknown encryption status. This is accomplished by overriding the `filter(machines, data)` method.

#### The `get_context` method
The main work done by plugins is encapsulated in this method. The "context" is a python dictionary of data you want the plugin to use when rendering its template. You override it by copying the signature from the base class:

```
def get_context(self, queryset, **kwargs):
```

The queryset argument will be a Django `Queryset` of the Sal `Machine` table. Prior to this stage, the queryset will have been filtered to include only deployed computers from the viewing context's group, be it Business Unit, Machine Group, or "all". Also, all access permissions will have already been handled, so the plugin code itself does not have to worry about checking for authentication or access permissions.

The `**kwargs` argument is a bit of Python black magic that collects any keyword arguments used in calling this method into a dictionary, named kwargs. (This is the `**` operator). This is here for potential wizardry in the future, but at the moment will only contain the following data:

| Key | Value |
| --- | ----- |
| `group_type` | `'all', 'business_unit', 'machine_group', 'machine' |
| `group_id` | `int` ID for this group's database record, or `0` for `'all'`. |

To make your life easier, the first thing the `get_context` method should do is call the base class' `super_get_context` method. (Again, we do it this way due to how Yapsy finds and instantiates plugins; we cannot use the `super` function like you would think.

```
context = self.super_get_context(queryset, **kwargs)
```

The `context` in this case is a python dictionary that will be passed to the plugin's template. Django uses data from the context to populate any templatetags in the template file, to dynamically generate the output.

Finally, ensure your `get_context()` method ends by returning the `context` dict. It's in the name!

#### `filter`
If you are writing a `Widget` or a `ReportPlugin` and you expect to have different clickable regions in your output chart, or links, you will also need to override the `filter(machines, title)` method. This definition can be copied in as below too, to speed up plugin setup.

#### Next
After all of this boilerplate, you can begin writing the actual plugin code. Here is the encryption plugin, showing just the boilerplate elements.

```
# other imports...

import sal.plugin


class Encryption(sal.plugin.Widget):

    def get_context(self, queryset, **kwargs):
        context = self.super_get_context(queryset, **kwargs)

        # Plugin processing goes here...

        return context

    def filter(self, machines, data):

        # Plugin machine filtering code goes here...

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
