Welcome to the databasemanagementsystem wiki!

# Chapter 1
A **data model** is a collection of high-level data description constructs that hide low-level storage details. 

**relation** : a set of **records**

A description of data in terms of a data model is called a **schema**

The schema for a relation specifies its name, the name of each **field** (or **attribute** or **column**), and the type of each field.

# Chapter 2
The _entity-relationship(ER) data model_ allows us to describe the data involved in a real-world enterprise in terms of objects and their relationships and is widely used to develop an initial database design.

The database design process can be divided into six steps:
*Requirements Analysis
*Conceptual Database Design
*Logical Database Design
*Schema Refinement
*Physical Database Design
*Application and Security Design

A **entity** is an object in the real world that is distinguishable from other objects.
**entity set** a collection of similar entities
Entity sets need not be disjoint.

An entity is described using a set of **attributes**. All entities in a given entity set have the same attributes; this is what we mean by _similar_ 

For each attribute associated with an entity set, we must identify a **domain** of possible values. 

A **key** is a miniman set of attributes whose values uniquely identify an entity in the set. **candidate** key.
**primary** key

A **relationship** is an association among two or more entities.
**relationship set** a set of similar relationships

A relationship can also have **descriptive attributes**. Descriptive attributes are used to record information about the relationship, rather than about any one of the participating entities.

An **instance** of a relationship set is a set of relationships.

**key constraint**

**one-to-many**

**many-to-many**

**one-to-one**

### Participation Constraints
**total**

**partial**

A **weak entity set** can be identified uniquely only by considering some of its attributes in conjunction with
the primary key of another entity, which is called the **identifying owner**

The set of attributes of a weak entity set that uniquely identify a weak entity for a given owner entity is called 
a **partial key** of the weak entity set.

### Class Hierarchies

Generalization consists of identifying some common characteristics of a collection of entity sets and creating a
new entity set that contains entities possessing these common chracteristics.

**overlap constraints** determine whether two subclasses are allowed to contain the same entity.
**Covering constraints** determine whether the entities in the subclasses collectively include all entities in the 
superclass.

### Aggregation
**Aggregation** allows us to indicate that a relationship set (identified through a dashed box) participates in 
another relationship set.

## Conceptual Design With the ER Model
### Entity versus Attribute
### Entity versus Relationship
### Binary versus Ternary Relationships
### Aggregation versus Ternary Relationships

## CONCEPTUAL DESIGN FOR LARGE ENTERPRISES

## THE UNIFIED MODELING LANGUAGE

