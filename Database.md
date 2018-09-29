# The Database

This doc covers the technical decisions made surrounding how we manage, migrate, and query our database. 

## Slugs 

We think it's beneficial for us to use slugs as a unique identifier for some tables. A slug is be generated from some table attribute, typically the name in most cases.

So for example, a podcast titled "#444: New Jersey Wine" might become "new-jeresy-wine" or maybe "444-new-jersey-wine". Libraries like [gosimple/slug](https://github.com/gosimple/slug) make it easy for us to convert international characters into easy ascii urls:

```go
someText := slug.Make("影師")
fmt.Println(someText) // Will print: "ying-shi"
```

In the case of re-releases, we could just add on a +1 to the slug:

```
444-new-jersey-wine-1
```

Unique slugs often lead to a clean, debuggable, and user-friendly api. For example, which of the following is easier to reason about?

```
/activity/organization/1230412/podcast/00123023
/activity/organization/this-american-life/podcast/new-jeresy-wine
```

Slugs aren't required to make urls like these, but they give us something to index on and encourage good practices.

On the other hand, slugs can also lead to several sources of truth. Without good discipline, it's often the case that different developers will use ids in some places and slugs in others which can lead to a less clean API. 

## Models

Every main object should have a `struct` representation. That struct has two different types of functions that are associated with it:
* Standard queries
* Relations 

A standard query is like `select` or `insert`, though at the moment I'm calling these `put` and `get` since the point of these models is to abstract the db for the purposes of the HTTP layer (which uses HTTP verbs). 

For example, the table `Group` has a `GetGroup` function that looks like this:

```golang
func GetGroup(db *sql.DB, slug string) (*Group, error) {
	// do stuff
}
```

Note that the db is passed in. This is following the same sort of pattern that golang testing does, where we pass around a referenced object. 

A relational query is a function that represents a table's foreign key relationship with another table.

For example, the table `Organization` might have a `Group` function. We make this a query so we don't actually have to load the extra table's data unless asked.

```golang
func Group(db *sql.DB, org Organization) (*Group, error) {
    // ... do stuff
} 
```

A more example API for a model might look something like this:

```golang
// Standard Queries
GetGroup
GetManyGroups(string[] slugs)
PutGroup
PutManyGroups
ListManyGroups(int offset, int count) // paginated query

// Relational Queries
Organizations(db *sql.DB, group Group)
```

### Access is via slugs 
If we're gonna use slugs, let's use slugs. This makes it easier for queries like:

```
GET /organizations/foo-blah-bang
```

Without something like this, we may have programmers try to execute two queries, one to look up the slug from the id and one to grab something by the slug. (I've seen people do this before in slug-worlds; it's not pretty.)

#### That means there's no id 
Id's should be hidden. They're our data and we should be relatively protective of it. If we give out ids, it encourages front-end developers to use ids instead of slugs, which is no-fun. 

### We add JSON to all our structs
This is an API! We add json tags to our tables so they're easily marshabled into shippable data. 

#### For ease of use, we have our own Time type
Time doesn't unmarshal into structs very well in Golang. So instead, we use our own extension to `time.Time` that supports marshaling [RFC3339](https://tools.ietf.org/html/rfc3339#section-5.8) (`1985-04-12T23:20:50.52Z`) time format into structs. 

## Tests

To run tests, just run `make test`. We use a transactional approach instead of mocking.

## What's mocking?

Mocking is where we create dummy functions that we pass into our tests to mimic what a database does. 

People do this because in crappy languages querying a database is really slow. Go is _hopefully_ not a crappy language. 

In general, mocking should only be used to mock something that you _really_ don't have control over, such as an external API that you can't control. Doing mocking for databases is just a cop-out. 

## What's a transactional approach?

This means we actually hit the database in our tests. [No compromises.](https://media.giphy.com/media/ZikyVyLF7aEaQ/giphy.gif) Instead, if you want to run the tests, you have to have a test database running.

We make this super easy with our makefile. Simply run `make database` and we'll automagically create a `metapods` _and_ `metapods_test` database. 

It also means that we run all of the tests inside a transaction that's rolled back at the end so the changes don't last. That leads to nice, friendly, heart-warming repeatable tests. ❤️

## So how do we do this?

Our friends at data dog make this cool transaction based sql driver that's pretty plug-and-play: https://github.com/DATA-DOG/go-txdb 