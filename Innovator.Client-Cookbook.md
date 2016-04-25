# Connecting to Innovator

Connections are created from a factory which determine the best connection object to create for a given URL.  Once the connection is established, you can login using one of the credential patterns of `AnonymousCredentials`, `ExplicitCredentials`, `TokenCredentials`, or `WindowsCredentials`.  `ExplicitCredentials` is universally supported while the other types currently have limited support.

**C#**

```cs
using Innovator.Client;

var conn = Factory.GetConnection("URL", "USER_AGENT");
conn.Login(new ExplicitCredentials("DATABASE", "USER_NAME", "PASSWORD"));
```

# Create an Item Object

All Aras objects (items, results, exception, etc.) are created through an `ElementFactory`.  This class handles the serialization of base data types relative to a particular connection (e.g. handling timezone conversions for `DateTime` values).  An `ElementFactory` can be obtained for a connection via the `AmlContext` property of the `IConnection` interface.  Alternatively, if you want to manipulate AML outside of the context of a server connection, you can assume the local timezone and use the local factory by calling `ElementFactory.Local`.

**C#**

```cs
var aml = conn.AmlContext;
// --- OR ---
var aml = ElementFactory.Local;

IItem myItem = aml.Item(aml.Type(myType), aml.Action(myAction));
IResult myResult = aml.Result(resultText);
ServerException = aml.ServerException(errorMessage); 
```

# Query for an Item

There are a few ways to get an `IReadOnlyItem` when you know its id and type, the simplest being the `IConnection.ItemById()` extension method. However, overuse of this method can lead to poor performance as it select more data than you likely need.  Therefore, If you need to be granular about your request then building the AML is required. This provides the ability to include controls to limit the results and define the structure to be returned for the Items found.

**C#**

```cs
var results = conn.Apply(@"<Item type='@0' action='@1' id='@2' />", myType, myAction, myId);
// --- OR ---
var aml = conn.AmlContext;
IItem qryItem = aml.Item(aml.Type(myType), aml.Action(myAction), aml.Id(myId));
var results = qryItem.Apply(conn);

var item = conn.ItemById(myType, myId); 
// NOTE: An exception will be thrown if there is not a single item in the result
```

# Query and iterate over a set of items

There is no difference in setting up a query for a single Item or for many. Only the criteria define the set size returned. In this recipe you apply an AML statement and iterate over the Items returned producing a HTML `<TABLE>` fragment.

**C#**

```cs
// Configure and execute the query using one of the two methods below:
var results = conn.Apply(@"<Item type='Part' action='get' select='item_number,description,cost'>
                              <cost condition='gt'>100</cost>
                           </Item>");
// --- OR ---
var aml = conn.AmlContext;
IItem qryItem = aml.Item(aml.Type("Part"), aml.Action("get"), aml.Select("item_number,description,cost"),
                  aml.Property("cost", aml.Condition(Condition.GreaterThan), 100)
                );
var results = qryItem.Apply(conn);

// Build the table
var content = new System.Text.StringBuilder("<table>");
foreach (var item in results.Items())
{
  content.Append("<tr>");
  content.Append("<td>").Append(item.Property("item_number").Value).Append("</td>");
  content.Append("<td>").Append(item.Property("description").Value).Append("</td>");
  content.Append("<td>").Append(item.Property("cost").Value).Append("</td>");
  content.Append("</tr>");
}
content.Append("</table>");

return aml.Result(content.ToString());
```

# Query for an Item and return its configuration

To query for an Item and retrieve its structure you build the query as the structure you want returned. Use the methods to add the relationships you want and build the structure in the Item. The server returns the structure that follows the request structure. 

This recipe illustrates several related concepts together, which are how to get a set of Items from an Item and how to iterate over the set, plus how to get the related Item from the relationship Item.

**C#**

```cs
// Configure and execute the query using one of the two methods below:
var results = conn.Apply(@"<Item type='Part' action='get' select='item_number,description,cost' id='@0'>
  <Relationships>
    <Item type='Part BOM' action='get' select='quantity,related_id(item_number,description,cost)' />
  </Relationships>
</Item>", myId);
// --- OR ---
var aml = conn.AmlContext;
IItem qryItem = aml.Item(aml.Type("Part"), aml.Action("get"), aml.Select("item_number,description,cost"), aml.Id(myId),
        aml.Relationships(
          aml.Item(aml.Type("Part BOM"), aml.Action("get"), aml.Select("quantity,related_id(item_number,description,cost)"))
        )
      );
var results = qryItem.Apply(conn);

// NOTE: No need to check for an error.  If there is not a single item in the result, an useful 
// exception will be thrown which will tell you the error returned by the server (if there was 
// one). However, if you are exception-adverse, you can always check to see if the
// results.Exception property is null
var bomItems = results.AssertItem().Relationships();

// Create the results content
var content = new System.Text.StringBuilder(@"<table border='1'> 
  <tr>
    <td>Part Number</td>
    <td>Description</td>
    <td>Cost</td>
    <td>Quantity</td>
  </tr>");

// Iterate over the BOM Items
foreach (var bom in bomItems)
{
  var bomPart = bom.RelatedItem();
  content.Append("<tr>");
  content.Append("<td>").Append(bomPart.Property("item_number").Value).Append("</td>");
  content.Append("<td>").Append(bomPart.Property("description").Value).Append("</td>");
  content.Append("<td>").Append(bomPart.Property("cost").Value).Append("</td>");
  content.Append("<td>").Append(bom.Property("quantity").Value).Append("</td>");
  content.Append("</tr>");
}
content.Append("</table>");

return aml.Result(content.ToString());
```

# Apply a Generic Method

Generic methods can be applied by observing that all you need to do is set the `action` attribute to the name of your method.  In this example, assume a server-side method named "Reverse String" exists, and that it returns a result item containing the reversed contents of the `<string>` tag.

**C#**

```cs
var results = conn.Apply(@"<Item type='Method' action='Reverse String'>
                             <string>abc</string>
                           </Item>");
return aml.Result(results.Value);
```

# Need for Speed: ApplySQL

Use the `IConnection.ApplySql()` extension method to submit SQL direct to the database. The format of the XML returned by the `IConnection.ApplySql()` method when the SQL statement is a `select` statement is:

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV=...>
  <SOAP-ENV:Body>
    <ApplySQLResponse>
      <Item>
        <A>aval</A>
        <B>bval</B>
        …
      </Item>
      <Item>
      …
      </Item>
      …
    </ApplySQLResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

In case executed SQL statement doesn’t return a record set (e.g. update [table] …), the returned AML either contains a `<Fault>` if SQL statement failed or looks like:

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV=...>
<SOAP-ENV:Body>
 <ApplySQLResponse>
 OK
 </ApplySQLResponse>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

This recipe returns the XML from the `ApplySQL()` method and forms HTML for a table to display the data.

**C#**

```cs
var results = conn.ApplySQL(@"select login_name,first_name,last_name,email 
  from [user] 
  order by last_name,first_name");
var content = new System.Text.StringBuilder(@"<style type='text/css'>
  table {background:#000000;}
  th {font:bold 10pt Verdana; background:#0000FF; color:#FFFFFF;}
  td {font:normal 10pt Verdana; background:#FFFFFF;}
  caption {font:bold 14pt Verdana; text-align:left;}
  </style>
  <table id='tbl' border='0' cellspacing='1' cellpadding='2' datasrc='#itemData'>
  <caption>User Directory</caption>
  <thead>
  <tr>
  <th>Login Name</th>
  <th>First Name</th>
  <th>Last Name</th>
  <th>EMail</th>
  </tr>
  </thead>
  <tbody>");

foreach (var user in results.Items())
{
  content.Append("<tr>");
  content.Append("<td>").Append(user.Property("login_name").Value).Append("</td>");
  content.Append("<td>").Append(user.Property("first_name").Value).Append("</td>");
  content.Append("<td>").Append(user.Property("last_name").Value).Append("</td>");
  content.Append("<td>").Append(user.Property("email").Value).Append("</td>");
  content.Append("</tr>");
}
content.Append("</tbody>");
content.Append("</table>");

return conn.AmlContext.Result(content.ToString());
```

# Want to Vault a File


**C#**

```cs
var upload = conn.CreateUploadCommand();
var fileAml = upload.AddFile(@"C:\My Document.doc");
// Note, the ! after the @0! tells the library to inject the raw XML without encoding it.
upload.WithAml(@"<Item type='Document' action='add'>
                   <item_number>123</item_number>
                   <Relationships>
                     <Item type='Document File' action='add'>
                       <related_id>@0!</related_id>
                     </Item>
                   </Relationships>
                </Item>", fileAml);
conn.Apply(upload).AssertNoError();

// You can also upload a file from a stream if it does not exist on disk:
var memStream = new System.IO.MemoryStream(Encoding.UTF8.GetBytes("FILE_CONTENT"));
var upload = conn.CreateUploadCommand();
var fileAml = upload.AddFile(@"C:\My Document.doc", memStream);
upload.WithAml(@"<Item type='Document' action='add'>
                   <item_number>123</item_number>
                   <Relationships>
                     <Item type='Document File' action='add'>
                       <related_id>@0!</related_id>
                     </Item>
                   </Relationships>
                </Item>", fileAml);
conn.Apply(upload).AssertNoError();
```