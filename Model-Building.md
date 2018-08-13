Database models are built using a fluent API for mapping POCO objects to database tables. Within your DataContext, override the OnModelBuilding() method. 

# Conventions
Entities.Sqlite provides conventions for table naming and setting a primary key.

# Entity Mapping
For each entity within your data context specify your mapping with the following code.
```
protected override void OnModelBuilding( RelationalModelBuilder modelBuilder )
{
    modelBuilder.Entity<TodoItem>( entity =>
    {
        // Additional entity mapping goes here
    } );
}
```
Use .ToTable( string tableName ) to set your table name.
# Column Mapping
To map an entity property or field to a database table column, you use the .Column method:
```
modelBuilder.Entity<TodoItem>( entity =>
{
    entity.ToTable( "Todos" );

    entity.Column( p => p.Id )
        .IsKey();
}
```
# Index Mapping
```
entity.HasIndex( p => p.Name ).Name( "IX_TodoItem_Name" ).IsUnique();
```
# Relationship Mapping
Entities.Sqlite supports 1-1 and 1-many relationships.

## 1-1 Relationships
```
entity.HasOne( p => p.Customer )
    .WithForeignKey( p => p.CustomerId )
    .Name( "CustomerFK" )
    .IsRequired();
```
## 1-many Relationships
```
entity.HasMany( p => p.Orders )
    .WithForeignKey<Order>( o => o.CustomerId );
```
