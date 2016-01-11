# AML Query

```xml
<Item action='get'>
  <!-- Criteria -->
</Item>
```

# Pipeline
<table>
<thead>
  <tr><th>Event</th><th>Context</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeGet</td><td><pre>&lt;Item action='get'&gt;
  &lt;!-- Criteria --&gt;
&lt;/Item&gt;</pre></td></tr>
  <tr><td>onAfterGet</td><td><pre>&lt;Result&gt;
  &lt;Item id='1234'&gt;
    &lt;!-- Properties --&gt;
  &lt;/Item&gt;
  &lt;Item id='4567'&gt;
    &lt;!-- Properties --&gt;
  &lt;/Item&gt;
&lt;/Result&gt;</pre></td></tr>
</tbody>
</table>