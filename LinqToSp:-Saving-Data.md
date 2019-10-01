# Saving Data
Use the `IQueryable<TEntity>.AddOrUpdate()` method to add or update instances of your entity classes.
Use the `IQueryable<TEntity>.Delete()` method to delete instances of your entity classes.
The data will be saved when you call SaveChanges().
###  Examples
            spContext.List<Employee>().AddOrUpdate(new Employee()
            {
                FirstName = "Will",
                LastName = "Smith",
            });

            spContext.SaveChanges();

Use the `SpEntityEntry<TEntity, TContext>.Update()` method to add or update instances of your entity classes. The data will be saved when you call SaveChanges().
### Examples
            var entry = spContext.List<Employee>().NewEntry();
            entry.Entity.FirstName = "Will";
            entry.Entity.LastName = "Smith";
            entry.Update();

            spContext.SaveChanges();

            entry.Entity.Title = null;
            entry.Entity.FirstName = "John";
            entry.Entity.LastName = "Wick";
            entry.Update();

            spContext.SaveChanges();

            entry = spContext.List<Employee>().Where(item => item.FirstName == "John")
                    .GetEntries().First();     
            entry.Delete();

            spContext.SaveChanges();
