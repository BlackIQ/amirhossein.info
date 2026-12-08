---
date:
  created: 2026-12-08
authors:
  - amirhossein
categories:
  - Go
  - Backend
  - GORM
tags:
  - Go
  - GORM
comments: true
---

# GORM Object Relational Mapping Cheat Sheet

A fast and usefull cheat sheet for how to use **GORM**.

First, what is **GORM**?

> The fantastic ORM library for Golang aims to be developer friendly.
>
> Source: [Official GORM website](https://gorm.io)

Let's start. I'll write things about how to use **GORM**, what are important things about it.

Are you ready?

<!-- more -->

## Connecting to Database

To connect to a database you need a dialector. Like PostgreSQL, SQLite, MySQL or any other supported database. For now I'll tell you about SQLite and PostgreSQL.

### PostgreSQL

To use PostgreSQL, install it's own driver:

```shell
go get gorm.io/driver/postgres
```

Now let's make our dialector and connect to it!

```go
import (
    "gorm.io/driver/postgres"
    "gorm.io/gorm"
)

func InitDatabase() {
  dsn := "host=localhost user=postgres password=123 database=mydb port=5432 sslmode=disable"

  db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})

  if err != nil {
      log.Fatal(err)
  }
}
```

### SQLite

Like PostgreSQL, install the SQLite driver too:

```shell
go get gorm.io/driver/sqlite
```

Now let's make our dialector and connect to it!

```go
import (
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
)

func InitDatabase() {
  db, err := gorm.Open(sqlite.Open("go.db"), &gorm.Config{})

  if err != nil {
      log.Fatal(err)
  }
}
```

## Defining Models

A model the structure of a table. This is how we define a model:

```go
type Todo struct {
    ID        uuid.UUID      `gorm:"type:uuid;primaryKey" json:"id"`
    Title     string         `json:"title"`
    Details   string         `json:"details"`
    CreatedAt time.Time      `json:"created_at"`
    UpdatedAt time.Time      `json:"updated_at"`
    DeletedAt gorm.DeletedAt `gorm:"index" json:"-"` // Soft Delete
}
```

You should know tags too:

| Tag           | Meaning                             |
| ------------- | ----------------------------------- |
| `primaryKey`  | Primary Key                         |
| `type:uuid`   | Type of a column                    |
| `index`       | Add index to a column               |
| `unique`      | This field on table is unique       |
| `uniqueIndex` | Combination of `unique` and `index` |
| `not null`    | Should not be empty                 |
| `default:0`   | The default value                   |
| `column:name` | Your custome column name            |
| `size:255`    | Len of the data                     |
| `-`           | Ignoring the field                  |

## Migration

To handle the migration, import your models and use `AutoMigrate()` and pass your models.

```go
db.AutoMigrate(&Todo{}, &Note{}, &User{})
```

What does `AutoMigrate` do?

- Create the table if not exists.
- Add new columns.
- Create indexes.

What doesn't `AutoMigrate` do?

- Doesn't delete columns.
- Doesn't change column data type.

## CRUD

Let's cover the basics of most important operations.

### Create (Insert)

```go
todo := Todo{
    ID:      uuid.New(),
    Title:   "Learning GORM",
    Details: "Creating the documentation of using GORM",
}

result := db.Create(&todo)

if result.Error != nil {
  // Here you should handle the error
}

// Done! The ID of the record.
fmt.Println(todo.ID)
```

### Read (Query)

Let's separate the read operation in 2 parts. Read one and read all.

#### First

Here you will learn how to query to get one row.

```go
var todo Todo

// Simple, with ID
db.First(&todo, "id = ?", id)

// With condition (Explained at next sections)
db.Where("title = ?", "Backend").First(&todo)
```

#### Find

Want to find many rows!?

```go
var todos []Todo

db.Find(&todos)

// With condition (Explained at next section)
db.Where("title = ?", "Test").Find(&todos)
db.Where("title LIKE ?", "%GORM%").Find(&todos)
```

#### Where

Query database with conditions:

```go
var todo Todo


db.Where("title = ?", "test").Find(&todos) // Many rows
db.Where("title LIKE ?", "%go%").Find(&todos) // Many rows
```

#### Not Found Error

If you queried and want to check is that row exists or not, compare the `result.Error`:

```go
if errors.Is(result.Error, gorm.ErrRecordNotFound) {
    // Not found reqord
}
```

### Update

Update is important. Read this part more than one time please.

We have 2 ways to update. One is using structs and other is using maps. I prefer and recommend using maps.

#### Using Struct

```go
// Using structs
db.Model(&todo).Updates(Todo{Title: "New title"})
```

#### Using Map (Recommended)

```go
// Using maps
db.Model(&Todo{}).Where("id = ?", id).Updates(map[string]any{
    "title":   "New title",
    "details": "New details",
})
```

### Delete

First thing first let's talk about one important thing. What is Soft delete and what is Hard delete?

Soft delete means the record is still in your table but not able to find, update or anything. Unless you recover it. Most of the times we use datetime as the data type of that column. In this case we know when this row is deleted. So, let's dive in deleting a row.

#### Soft Delete

At soft delete, you only set the field of deleted_at to a datetime. It's still at your table.

```go
// Soft delete
db.Delete(&Todo{}, "id = ?", id)
```

#### Hard Delete

With `Unscoped` you delete the row. I mean you really delete the row!

```go
// Hard delete
db.Unscoped().Delete(&Todo{}, "id = ?", id)
```

## Useful Query Methods

Let's talk about query methods. How to order, pagination, count and select selected columns.

### Order

To order a data just use `Order`:

```go
db.Order("created_at desc").Find(&todos)
```

It means order the data based on `created_at` and `desc`. You can also use `asc` too.

### Limit & Offset

Talking about limiting. Very usefull for a backend that needs pagination. 2 Usefull functions. `Limit` and `Offset`.

```go
db.Limit(10).Offset(20).Find(&todos)
```

It means: leave first 20 rows away and give me first 10 remain rows.

### Select

If you want to select columns that you need, you should use `Select`.

```go
db.Select("id", "title").Find(&todos)
```

Now we only select the `id` and `title`.

### Count

How many rows? `Count` is here!

```go
var count int64 // Define the variable

db.Model(&Todo{}).Where("title LIKE ?", "%go%").Count(&count)
```

## Soft Delete in Detail

If you have a field like this:

```go
DeletedAt gorm.DeletedAt `gorm:"index"`
```

- `Delete` only fill the `deleted_at`.
- `Find` and `First` ignore that row.

If you want to see deleted row:

```go
db.Unscoped().Find(&todos)
```

## Transactions

Transactions are important too. Consider this:

```go
err := db.Transaction(func(tx *gorm.DB) error {
    if err := tx.Create(&todo1).Error; err != nil {
        return err // Auto rollback
    }

    if err := tx.Create(&todo2).Error; err != nil {
        return err
    }

    return nil // Commit
})
```

## Hooks

Hooks are things that we define to do something after or before a transaction.

```go
// Before a create
// It created the ID auto
func (t *Todo) BeforeCreate(tx *gorm.DB) error {
    t.ID = uuid.New()

    return nil
}

// After a find
// For example you want to do after query
func (t *Todo) AfterFind(tx *gorm.DB) error {
    return nil
}
```

Remember usefull hooks:

| Hook           | When executes   |
| -------------- | --------------- |
| `BeforeCreate` | Before insert   |
| `AfterCreate`  | After insert    |
| `BeforeUpdate` | Before updating |
| `AfterUpdate`  | After updating  |
| `BeforeDelete` | Before removing |
| `AfterDelete`  | After removing  |
| `AfterFind`    | After finding   |

## Associations (Relations)

I'll talk about Associations in a separated post, but now let's just look at how relation means.

Alright, consider we have 2 models (tables). User has Notes. Here is how we define them:

```go
type User struct {
    ID    uuid.UUID
    Name  string
    Notes []Note `gorm:"foreignKey:UserID"`
}

type Note struct {
    ID     uuid.UUID
    Title  string
    UserID uuid.UUID
}
```

Now let's create a user with notes:

```go
db.Create(&User{
    Name: "Amir",
    Notes: []Note{
        {Title: "Note 1"},
        {Title: "Note 2"},
    },
})
```

With `Preload` we load data with relations:

```go
db.Preload("Notes").First(&user, "id = ?", id)
```

Types of relations:

- `Has Many`
- `Has One`
- `Belongs To`
- `Many To Many`

## Repositories

I recommend you to handler database part at repositories. In this case you may have a clean code base. Here is an example:

```go
func (r *TodoRepository) FindByID(id uuid.UUID) (*models.Todo, error) {
    var todo models.Todo

    err := r.db.First(&todo, "id = ?", id).Error

    if err != nil {
        return nil, err
    }

    return &todo, nil
}

func (r *TodoRepository) Update(id uuid.UUID, updates map[string]any) error {
    result := r.db.Model(&models.Todo{}).Where("id = ?", id).Updates(updates)

    if result.Error != nil {
        return result.Error
    }

    if result.RowsAffected == 0 {
        return gorm.ErrRecordNotFound
    }

    return nil
}
```

Now the only service part communicates with repositories.

## Common Mistakes & Tips

Some tips:

| Title               | Details                                                         |
| ------------------- | --------------------------------------------------------------- |
| `First` vs `Find`   | `Find` returns an array but `First` returns one object or error |
| Update with Struct  | It's better to use maps for update                              |
| `RowsAffected`      | Checking affected rows after delete or update                   |
| Error Handling      | Always check errors at `result.Error`                           |
| `ErrRecordNotFound` | Check errors with `errors.Is`                                   |
| Global DB           | It's better to inject the database instead of global database   |

Remember these methods and usages:

| Method             | Usage                |
| ------------------ | -------------------- |
| `Create`           | Inser                |
| `First`            | Find one             |
| `Find`             | Find Many            |
| `Where`            | Condition            |
| `Updates`          | Update               |
| `Delete`           | Delete a row         |
| `Order`            | Order                |
| `Limit` / `Offset` | Pagination           |
| `Transaction`      | Handle transactions  |
| `AutoMigrate`      | Migration            |
| `Unscoped`         | Ignoring soft delete |

## Conclusion

**GORM** is fantastic!
