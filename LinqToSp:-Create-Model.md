# Create the model
Define a context class and entity classes that make up the model.
Context class must be inherited from [ISpEntryDataContext](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/ISpEntryDataContext.cs) interface or [SpDataContext](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/SpDataContext.cs) class.
Entity class must be inherited from [IListItemEntity](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/IListItemEntity.cs) interface or [ListItemEntity](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/ListItemEntity.cs) class.

## Attributes
Used as metadata to map CSOM objects to Entities, Data Querying and List Provisioning.
### List
[List](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/ListAttribute.cs) attribute contains SharePoint list metadata such as Title, site-relative Url and Template Type.
### ContentType
[ContentType](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/ContentTypeAttribute.cs) attribute contains SharePoint content type metadata such as Id, Name and Parent Id (used for provisioning).
### Field
[Field](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/FieldAttribute.cs) attribute defines Internal Name and Type of SharePoint field. Inherited attributes depending on the type of field: [LookupField](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/LookupFieldAttribute.cs), [DependentLookupField](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/DependentLookupFieldAttribute.cs),  [CalculatedField](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/CalculatedFieldAttribute.cs).
### Choice
[Choice](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/Attributes/ChoiceAttribute.cs) attribute provides to convert a Choice field's value to Enum object.
## Classes
###  `SpEntitySet<TEntity>`
[`SpEntitySet<TEntity>`](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/SpEntitySet.cs) class provides querying over the list; adding, editing, or deleting list items.
###  `SpEntityLookup<TEntity>`
[`SpEntityLookup<TEntity>`](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/SpEntityLookup.cs) class provides to map Lookup field's value to Entity object.
***
### Examples    
    [ContentType(Name = "Department", Id = "0x01004BF822E9207E43869D826290F33C909C",
                 Group = "Custom Content Types")]
    [List(Title = "Departments", Url = "Lists/Departments")]
    public class Department : ListItemEntity
    {
        private readonly SpEntitySet<Employee> _employees;

        public Department()
        {
            _employees = new SpEntitySet<Employee>();
        }

        public override string ContentTypeId
        {
            get
            {
                if (string.IsNullOrEmpty(base.ContentTypeId))
                {
                    base.ContentTypeId = "0x01004BF822E9207E43869D826290F33C909C";
                }
                return base.ContentTypeId;
            }
            set => base.ContentTypeId = value;
        }

        public ISpEntitySet<Employee> Employees
        {
            get
            {
                if (_employees.SpQueryArgs != null && _employees.SpQueryArgs.Query == null)
                {
                    _employees.SpQueryArgs.Query = new SpEntitySet<Employee>()
                       .Where(employee => employee.DepartmentId == this.Id).Caml(true, true);
                }
                return _employees;
            }
        }
    }

    [ContentType(Id = "0x0100E565C775F9444F2A854437781B8D2749", Name = "Employee", 
                               ParentId = "0x01", Group = "Custom Content Types")]
    [List(Title = "Employees", Url = "Lists/Employees")]   
    public class Employee : ListItemEntity
    {
        public Employee()
        {
            Manager = new SpEntityLookup<Employee>();
            Department = new SpEntityLookup<Department>();
            string query = new SpEntitySet<Employee>()
              .Where(employee => employee.Position == EmployeePosition.Manager).Caml(true, true);
            Managers = new SpEntitySet<Employee>(query);
        }

        public override string ContentTypeId
        {
            get
            {
                if (string.IsNullOrEmpty(base.ContentTypeId))
                {
                    base.ContentTypeId = "0x0100E565C775F9444F2A854437781B8D2749";
                }
                return base.ContentTypeId;
            }
            set => base.ContentTypeId = value;
        }

        public override string Title
        {
          get
          {
            if (string.IsNullOrWhiteSpace(base.Title))
            {
              base.Title = string.IsNullOrWhiteSpace(FirstName) ? LastName : 
                           string.Join(" ", new[] { FirstName, LastName }).Trim();
            }
            return base.Title;
          }
          set
          {
            base.Title = value;
          }
        }

        [CalculatedField(Name = "Emp_FullName", Title = "Full Name", Order = 0,
                         Group = "Custom Columns",
                         Formula = "=CONCATENATE([Emp_FirstName], \" \", [Emp_LastName])", 
                         FieldRefs = new[] { "Emp_FirstName", "Emp_LastName" })]
        public string FullName
        {
          get;
          internal set;
        }

        [Field(Name = "Emp_FirstName", Title = "First Name", Order = 1, Group = "Custom Columns",
               DataType = FieldType.Text)]
        public string FirstName
        {
          get;
          set;
        }

        [Field(Name = "Emp_LastName", Title = "Last Name", Order = 2, Group = "Custom Columns",
               DataType = FieldType.Text)]
        public string LastName
        {
          get;
          set;
        }

        [Field(Name = "Emp_Position", Title = "Position", Order = 3, Group = "Custom Columns",
               DataType = FieldType.Choice)]
        public EmployeePosition Position
        {
          get;
          set;
        }

        [Field(Name = "Emp_Phone", Title = "Phone", DataType = FieldType.Text, Order = 4,
               Group = "Custom Columns")]
        public string Phone
        {
          get;
          set;
        }

        [Field(Name = "Emp_Email", Title = "Email", DataType = FieldType.Text, Order = 5,
               Group = "Custom Columns")]
        public string Email
        {
          get;
          set;
        }

        [Field(Name = "Emp_Manager", Title = "Manager", DataType = FieldType.Lookup,
               Order = 6, Overwrite = true)]
        public ISpEntityLookup<Employee> Manager
        {
          get;

        }

        public ISpEntitySet<Employee> Managers
        {
          get;
        }

        [Field(Name = "Emp_Department", Title = "Department", DataType = FieldType.Lookup,
               Order = 7, Overwrite = true)]
        public ISpEntityLookup<Department> Department
        {
          get;
        }

        [LookupField(Name = "Emp_Department", Result = LookupItemResult.Id)]
        public int DepartmentId
        {
          get { return Department.EntityId; }
          set { Department.EntityId = value; }
        }
    }

    public enum EmployeePosition
    {
        [Choice(Value = "Specialist", Index = 0)]
        Specialist = 0,
        [Choice(Value = "Manager", Index = 1)]
        Manager = 1
    }