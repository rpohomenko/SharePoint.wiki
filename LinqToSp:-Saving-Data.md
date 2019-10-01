# Saving Data
Use the `IQueryable<TEntity>.AddOrUpdate` method to add or update instances of your entity classes. The data will be saved when you call SaveChanges.
## Example
          spContext.List<Employee>().AddOrUpdate(new Employee()
            {
                FirstName = "Will",
                LastName = "Smith",
            });

            spContext.SaveChanges();