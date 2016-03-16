(Placeholder) Overview of hecate annotations, how they are used

To start with: @PartitionKey and @ClusteringKey - 
direct correlation to CQL concepts for keys. 
order attribute to specify order similar to CQL command for primary key creation

@Index key - creates a secondary simple index table on the annotated field
optional name parameter for index table naming

@Id (just the same as PartitionKey?)

@Embedded - allows nesting of Pojos within the Pojo DAO, creates relationship between the two tables?

@Column - allows explicit naming of the column, rather than using pojo field name