# 1-1 Relationships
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

