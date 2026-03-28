## An XML parser will appear in the system, and here's how to use it ##

1. Default:

```c#
string xml = "<user><name>admin</name><password>1234</password></user>";

var doc = new NanoXMLDocument(xml); 
var root = doc.RootNode; 

Console.WriteLine("Root: " + root.Name); //<user>

Console.WriteLine("Name: " + root["name"].Value);
Console.WriteLine("Password: " + root["password"].Value);

while (true);
```
2. With attributes:

```c#
string xml = "<user id='1' role='admin'></user>

var doc = new NanoXMLDocument(xml); 
var root = doc.RootNode; 

var idAttr = root.GetAttribute("id"); 
var roleAttr = root.GetAttribute("role");

Console.WriteLine("Root: " + root.Name); //<user>

Console.WriteLine("ID: " + idAttr.Value);
Console.WriteLine("Role: " + roleAttr.Value);
```
3. Tree Search (Find):
```c#
string xml = "<user><name>admin</name><password>1234</password></user>";

var doc = new NanoXMLDocument(xml); 
var root = doc.RootNode;
var found = root.Find("password");

Console.WriteLine("Found password: " + found.Value);
```