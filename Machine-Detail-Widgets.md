Machine detail plugins are little different from [[Widget]] style plugins. The only differences are:

* ``def plugin_type()`` should return ``machine_detail``
* You will likely want to return different HTML in your templates to make your widget fit in with the rest of the page. An example taken from the built in security widget is below.
* ``def filter_machines()`` isn't used.
* Only one template is needed.
* The ``machines`` input will be a single Machine object.

The ``.yapsyplugin`` file, template, width and [[Scripts in Plugins]] remains unchanged.

## Example template

```
<div class="panel panel-default">
  <div class="panel-body">
    <dl class="dl-horizontal">
      <legend><h5 class"text-uppercase">Security</h5></legend>
      <dt>FileVault</dt>
      <dd>{{fv_status}}</dd>
      <dt>Gatekeeper</dt>
      <dd>{{gatekeeper_status}}</dd>
      <dt>SIP</dt>
      <dd>{{sip_status}}</dd>
    </dl>
  </div>
</div>
```