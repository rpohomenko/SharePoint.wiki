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

`var items = spContext.List<Email>("Emails").Where(i => (i.Title.Contains("Test") || i.Title.StartsWith("Test")) &&
                        (i.Includes(x => x.Account, 1, 2)) &&
                        (i.LookupIdIncludes(x => x.Contact, 1)) &&
                        (i.Created > DateTime.Today || (i.Id > 1 && i.Id < 100)) ||                           
                        (i.Account == null && i.Contact != null) &&
                         i.IsMembership(x => x.AssignedTo, MembershipType.AllUsers)).Include(i => i.Id, i=> i.Title).GroupBy<Email>(i => i.Title).OrderBy(i => i.Id)`

`var events = spContext.List<Event>("Calendar")
                        .Where(e => e.StartTime < DateTime.Today.AddMonths(-1) &&
                                    e.DateRangesOverlap(x => x.StartTime, x => x.EndTime, x => x.RecurrenceId, CamlValue.Month));`