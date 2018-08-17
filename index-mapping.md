# Index Mapping
```
entity.HasIndex( p => p.Name )
    .Name( "IX_TodoItem_Name" )
    .IsUnique();
```
