# Table of Content
* [Database architecture](#database-architecture)
  * [Description](#description)
* [Composite index](#composite-index)
* [Many-to-many relationship](#many-to-many-relationship)
  * [FictionTagJoin table](#fictiontagjoin-table)
  * [FictionTagJoin dao](#fictiontagjoin-dao)
***

# Database architecture
The database has been set up following the [Room](https://developer.android.com/training/data-storage/room/) architecture.
## Description
![DatabaseArchitecture](images/DatabaseArchitecture.png)
[Edit the diagram](https://www.draw.io/#HCamilleBC%2Ffusy%2Fmaster%2Fdocs%2Fimages%2FDatabaseArchitecture.xml)
## Composite index
To prevent a problem if the fiction ID is similar on a different host, I have created a new unique composite index on the Fiction table. This index ensure a unique constraint on two columns: *id* and *host*.
```
@Entity(
    tableName = "fiction",
    indices = [Index(value = ["id", "host"], unique = true)]
)
data class Fiction(
    @PrimaryKey(autoGenerate = false)
    val id: Long,
    val host: String,
    // all columns...
)
```
## Many-to-many relationship
In order to symbolise the fact that a fiction can have many tags, and that a tag can be related to many fiction, I had to implement a *many-to-many* relationship between the two tables.

I achieved that using :
* a [FictionTagJoin table](#fictiontagjoin-table)
* a [FictionTagJoin dao](#fictiontagjoin-dao)
### FictionTagJoin table
On the table's declaration, I have created:
* a **composite primary key**:  used for declaring that every row in the join table should be unique for every pair of *fictionId* and *tagId*.
* a **unique composite index**: as in the [Fiction] table class, but here to allow for faster queries
* an array of **foreign keys** to the other tables:  this declares that **parent** *fictionId* from our join table is the child *id* for [Fiction] table class and similarly, *tagId* is the **child** *id* for the [Tag] table class.
```kotlin
@Entity(
    tableName = "fiction_tag_join",
    primaryKeys = ["fictionId", "tagId"],
    indices = [Index(value = ["fictionId", "tagId"], unique = true)],
    foreignKeys = [
        ForeignKey(entity = Fiction::class,
            parentColumns = ["id"],
            childColumns = ["fictionId"],
            onDelete = ForeignKey.CASCADE),
        ForeignKey(entity = Tag::class,
            parentColumns = ["id"],
            childColumns = ["tagId"],
            onDelete = ForeignKey.NO_ACTION)
    ])
class FictionTagJoin(
    val fictionId: Long,
    val tagId: Long
)
```
### FictionTagJoin DAO
The Data-Access-Object will main have the standard SQL requests and two specific requests: 
* one that gets all tags for a fiction
```kotlin
@Query("select * from tag  
        inner join fiction_tag_join 
        on tag.id=fiction_tag_join.tagId 
        where fiction_tag_join.fictionId=:fictionId
")
fun getTagsForFiction(fictionId: Long): List<Tag>
```
* one that gets all fictions for a tag
```kotlin
@Query("select * from fiction
       inner join fiction_tag_join
       on fiction.id=fiction_tag_join.fictionId 
       where fiction_tag_join.tagId=:tagId
")
fun getFictionsForTag(tagId: Long): List<Fiction>
```