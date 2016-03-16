# Getting Started

### Maven
    <dependency>
        <groupId>com.savoirtech.hecate</groupId>
        <artifactId>hecate-core</artifactId>
        <version>2.0.10</version>
    </dependency>

    <dependency>
        <groupId>com.savoirtech.hecate</groupId>
        <artifactId>hecate-pojo</artifactId>
        <version>2.0.10</version>
    </dependency>

    <dependency>
        <groupId>com.savoirtech.hecate</groupId>
        <artifactId>hecate-annotation</artifactId>
        <version>2.0.10</version>
    </dependency>

    <dependency>
        <groupId>com.savoirtech.hecate</groupId>
        <artifactId>hecate-test</artifactId>
        <version>2.0.10</version>
        <scope>test</scope>
    </dependency>

### Pojo Annotations
Pojo annotations make it dead simple to store data using your pojos. The default values make it so that the quite often, then only field that needs to be annotated is the Primary Key. While this simplicity is nice, the annotations do offer overrides such as Column names, Table names, and Composite Keys with Partition Keys and Clustering Keys.

Simple Pojo using defaults:

    Public class User {  
        @Id
        String id;
        String firstName;

        public String getFirstName() {
            return firstName;
        }

        public void setFirstName(String firstName) {
            this.firstName = firstName;
        }
    }
