Database models are built using a fluent API for mapping POCO objects to database tables. Within your DataContext, override the OnModelBuilding() method. 

# By Convention
Entities.Sqlite provides entity auto mapping by conventions for table naming and setting a primary key.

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
To configure a 1-1 relationship on an entity property use the HasOne() method.
```
entity.HasOne( p => p.Supplier )
    .WithForeignKey( p => p.SupplierId )
    .References<Supplier>( p => p.Id );

```
In the above example:
* The .HasOne() lambda expression specifies the entity relationship property.
* The .WithForeignKey() lambda expression specifies the entity foreign key property.
* The .References<<TRefEntity>>() lambda expression specifies the foreign key reference entity and (usually) primary key.

## 1-many Relationships
```
entity.HasMany( p => p.Orders )
    .WithForeignKey<Order>( o => o.CustomerId );
```
