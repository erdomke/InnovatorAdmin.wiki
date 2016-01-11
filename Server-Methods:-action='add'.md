# AML Query

```xml
<Item action='add'>
  <property>value</property>
</Item>
```

# Pipeline
<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Event Data</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeAdd</td><td><pre>&lt;Item action='add' id='1234'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td></td><td></td></tr>
  <tr><td>GetKeyedName</td><td><pre>&lt;Item id='1234'&gt;
  &lt;created_on&gt;1/8/2016 2:17:15 PM&lt;/created_on&gt;
  &lt;created_by_id&gt;6789&lt;/created_by_id&gt;
  &lt;property&gt;value&lt;/property&gt;
  &lt;!-- Other data. Note that property values 
          are not rendered normally as shown above --&gt;
&lt;/Item&gt;</pre></td><td></td><td></td></tr>
  <tr><td>Life Cycle</td><td></td><td></td><td>No methods are called, but this is when the state is associated with the item.</td></tr>
  <tr><td>[[onGet|Server Methods: action='get']]</td><td></td><td>Only called if there are one or more onAfterAdd v1 methods</td></tr>
  <tr><td>onAfterAdd (v1)</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data --&gt;
&lt;/Item&gt;</pre></td><td>OnAfterAddEventArgs { IdList = {"1234"}, TypeId = "A1B2", Id = "1234" }</td><td>Version 1 methods are called once per Item ID</td></tr>
  <tr><td>onAfterAdd (v2)</td><td><pre>&lt;Item/&gt;</pre></td><td>OnAfterAddEventArgs { IdList = {"1234"}, TypeId = "A1B2", Id = "1234" }</td><td>Version 2 methods are only called once per request.</td></tr>
  <tr><td>Workflow Set Up</td><td></td><td></td><td>Same methods called as with voting except that OnActivate is called for the start state</td></tr>.
  <tr><td>[[onGet|Server Methods: action='get']]</td><td></td><td>Can be suppressed by adding the attribute doGetItem='0' to the AML request</td></tr>
</tbody>
</table>