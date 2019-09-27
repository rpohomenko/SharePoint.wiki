# Create the model
Define a context class and entity classes that make up the model. Entity class is inherited from [IListItemEntity](https://github.com/rpohomenko/SharePoint/blob/master/LinqToSP/LinqToSP/IListItemEntity.cs) interface.

    [List(Title = "Departments", Url = "Lists/Departments")]
    public class Department : ListItemEntity
    {
        private readonly SpEntitySet<Employee> _employees;

        public Department()
        {
            _employees = new SpEntitySet<Employee>();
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