# AML Query

```xml
<Item action='update' where='criteria'>
  <property>new_value</property>
</Item>
```

# Pipeline
<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeUpdate</td><td><pre>&lt;Item action='update' id='1234'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td><pre>OnBeforeUpdateEventArgs{
  IdList = {"1234", "5678"}, 
  Id = "1234" 
}</pre> Called once per Item ID impacted</td></tr>
  <tr><td>GetKeyedName</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data** --&gt;
&lt;/Item&gt;</pre></td><td>Called once per Item ID impacted</td></tr>
  <tr><td>[[onGet|Server Methods: action='get']]</td><td></td><td>Only called if there are one or more onAfterUpdate v1 methods</td></tr>
  <tr><td>onAfterUpdate (v1)</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data --&gt;
&lt;/Item&gt;</pre></td><td>Version 1 methods are called once per Item ID</td></tr>
  <tr><td>onAfterUpdate (v2)</td><td><pre>&lt;Item/&gt;</pre></td><td>Version 2 methods are only called once per request.</td></tr>
  <tr><td>[[onGet|Server Methods: action='get']]</td><td></td><td>Can be suppressed by adding the attribute doGetItem='0' to the AML request</td></tr>
</tbody>
</table>