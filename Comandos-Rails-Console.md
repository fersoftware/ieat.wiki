**3.0.0 :003 > r = Restaurant.new(name: "Habbis", address: 'Indianopolis, 3456')**<br/>
=> #<Restaurant id: nil, name: "Habbis", address: "Indianopolis, 3456", created_at: nil, updated_at: nil>
***

**3.0.0 :004 > r.save**<br/>
  TRANSACTION (0.4ms)  BEGIN
  Restaurant Create (2.8ms)  INSERT INTO "restaurants" ("name", "address", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "id"  [["name", "Habbis"],
 ["address", "Indianopolis, 3456"], ["created_at", "2021-04-27 15:49:44.148067"], ["updated_at", "2021-04-27 15:49:44.148067"]]
  TRANSACTION (2.2ms)  COMMIT
 => true
***
**3.0.0 :005 > r**<br/>
 => #<Restaurant id: 2, name: "Habbis", address: "Indianopolis, 3456", created_at: "2021-04-27 15:49:44.148067000 +0000", updated_at: "2021-04-27 15:49:44.14806700
0 +0000">
***
**3.0.0 :007 > p1 = Product.new(name: 'Pizza', value: 50.0, restaurant: r)**<br/>
 => #<Product id: nil, name: "Pizza", value: 50.0, restaurant_id: "2", created_at: nil, updated_at: nil>
***
**3.0.0 :008 > p1.save**<br>
  TRANSACTION (0.4ms)  BEGIN
  Product Create (2.6ms)  INSERT INTO "products" ("name", "value", "restaurant_id", "created_at", "updated_at") VALUES ($1, $2, $3, $4, $5) RETURNING "id"  [["name
", "Pizza"], ["value", 50.0], ["restaurant_id", "2"], ["created_at", "2021-04-27 15:55:47.467518"], ["updated_at", "2021-04-27 15:55:47.467518"]]
  TRANSACTION (2.3ms)  COMMIT
 => true
***
**3.0.0 :009 > r.products**<br>
  Product Load (0.5ms)  SELECT "products".* FROM "products" WHERE "products"."restaurant_id" = $1 /* loading for inspect */ LIMIT $2  [["restaurant_id", "2"], ["LI
MIT", 11]]
 => #<ActiveRecord::Associations::CollectionProxy [#<Product id: 1, name: "Pizza", value: 50.0, restaurant_id: "2", created_at: "2021-04-27 15:55:47.467518000 +000
0", updated_at: "2021-04-27 15:55:47.467518000 +0000">]>
***
**3.0.0 :010 > p1.restaurant**<br>
 => #<Restaurant id: 2, name: "Habbis", address: "Indianopolis, 3456", created_at: "2021-04-27 15:49:44.148067000 +0000", updated_at: "2021-04-27 15:49:44.14806700
0 +0000">
***
**3.0.0 :001 > Product.last**<br>
  Product Load (0.8ms)  SELECT "products".* FROM "products" ORDER BY "products"."id" DESC LIMIT $1  [["LIMIT", 1]]
 => #<Product id: 2, name: "Baconzitos", value: 10.0, restaurant_id: "2", created_at: "2021-04-27 22:43:45.252995000 +0000", updated_at: "2021-04-27 22:43:45.25299
5000 +0000">
***
**3.0.0 :002 > Product.last.destroy**<br>
  Product Load (0.6ms)  SELECT "products".* FROM "products" ORDER BY "products"."id" DESC LIMIT $1  [["LIMIT", 1]]
  TRANSACTION (0.4ms)  BEGIN
  Product Destroy (0.7ms)  DELETE FROM "products" WHERE "products"."id" = $1  [["id", 2]]
  TRANSACTION (1.9ms)  COMMIT
 => #<Product id: 2, name: "Baconzitos", value: 10.0, restaurant_id: "2", created_at: "2021-04-27 22:43:45.252995000 +0000", updated_at: "2021-04-27 22:43:45.25299
5000 +0000">
***
**3.0.0 :005 > user = User.last**<br>
  User Load (3.6ms)  SELECT "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT $1  [["LIMIT", 1]]<br>
 => #<User id: 1, created_at: "2021-04-27 03:18:11.903939000 +0000", updated_at: "2021-04-27 03:18:11.903939000 +0000", email: "fersoftware@gmail.com", role:...
3.0.0 :006 >
***
**3.0.0 :006 > user.admin!**<br>
  TRANSACTION (0.4ms)  BEGIN<br>
  User Update (0.7ms)  UPDATE "users" SET "updated_at" = $1, "role" = $2 WHERE "users"."id" = $3  [["updated_at", "2021-04-28 01:30:13.088801"], ["role", 0], ["id"
, 1]]
  TRANSACTION (2.7ms)  COMMIT
 => true
***
3**.0.0 :008 > User.last.restaurant!**<br>
  User Load (0.7ms)  SELECT "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT $1  [["LIMIT", 1]]<br>
  TRANSACTION (0.4ms)  BEGIN<br>
  User Update (0.7ms)  UPDATE "users" SET "updated_at" = $1, "role" = $2 WHERE "users"."id" = $3  [["updated_at", "2021-04-28 01:34:49.186428"], ["role", 1], ["id"
, 1]]
  TRANSACTION (2.4ms)  COMMIT
 => true
***
**3.0.0 :009 > user.restaurant = Restaurant.find(2)**<br>
  Restaurant Load (0.5ms)  SELECT "restaurants".* FROM "restaurants" WHERE "restaurants"."id" = $1 LIMIT $2  [["id", 2], ["LIMIT", 1]]<br>
  Restaurant Load (0.5ms)  SELECT "restaurants".* FROM "restaurants" WHERE "restaurants"."user_id" = $1 LIMIT $2  [["user_id", 1], ["LIMIT", 1]]<br>
  TRANSACTION (0.4ms)  BEGIN<br>
  Restaurant Update (0.8ms)  UPDATE "restaurants" SET "updated_at" = $1, "user_id" = $2 WHERE "restaurants"."id" = $3  [["updated_at", "2021-04-28 01:37:19.538442"
], ["user_id", 1], ["id", 2]]
  TRANSACTION (2.2ms)  COMMIT<br>
 => #<Restaurant id: 2, name: "Habbis", address: "Indianopolis, 3456", created_at: "2021-04-27 15:49:44.148067000 +0000", updated_at: "2021-04-28 01:37:19.53...<br>
**3.0.0 :010 > user.save**<br>
 => true

3.0.0 :010 >
***












