# Overview


Hecate provides a set of annotations to facilitate easy mapping of POJOs to Cassandra tables. Using these annotations, it is possible to create your schema without writing any CQL statements.

## Explanation of Hecate Annotations

**@PartitionKey** 
* * This will mark a field as part of the Primary Key in the schema. You can have multiple PartitionKey annotations , so long as they are ordered. The ordering is accomplished using the "order" parameter on the annotation

    public class MyPojo {
        @PartitionKey(order=0)
        private String key1;
        @PartitionKey(order=1)
        private String key2;
    }

* * Note that the order values can be any value, so long as they can be ordered.

    public class MyPojo {
        @PartitionKey(order=42)
        private String key1;
        @PartitionKey(order=43)
        private String key2;
    }

* * Both of these will result in the same CQL DDL:

    CREATE TABLE mypojo (
        key1 text,
        key2 text,  
        PRIMARY KEY (key1, key2)
    )

**@ClusteringKey**  
* * direct correlation to CQL concepts for keys. 
* *order attribute to specify order similar to CQL command for primary key creation

* @Index key - creates a secondary simple index table on the annotated field
optional name parameter for index table naming
* @Id (just the same as PartitionKey?)
* @Embedded - allows nesting of Pojos within the Pojo DAO, creates relationship between the two tables?
* @Column - allows explicit naming of the column, rather than using pojo field name