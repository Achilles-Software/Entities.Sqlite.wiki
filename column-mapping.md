# Column Mapping
To map an entity property or field to a database table column, you use the .Column method:
```
modelBuilder.Entity<TodoItem>( entity =>
{
    entity.Column( p => p.Id )
        .IsKey();
}
```
