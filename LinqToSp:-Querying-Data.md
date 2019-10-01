# Querying Data
Linq To SharePoint Framework uses Language Integrated Query (LINQ) to query data from the database.
***
###  Examples
`var departments = spContext.List<Department>().Where(department => department.Title.StartsWith("W"));`

`Console.WriteLine(departments.Caml(false, true));`
#### Output
`<Query>
  <Where>
    <BeginsWith>
      <FieldRef Name="Title" />
      <Value Type="Text">W</Value>
    </BeginsWith>
  </Where>
  <OrderBy />
</Query>`