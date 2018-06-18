# Getting Started with Carbyne

Hey! So, let's say you've just downloaded Carbyne. That's great, but that's not very helpful if you don't know how to use it and all you have are some auto-generated docs!

This tutorial's going to get you started with using Carbyne as an object database.

## Choosing a Store

Alright! First of all, you'll want to figure out whether you want an in-memory database or a directory database. An in-memory database is stored in-memory using regular JavaScript objects, while a directory database occupies a directory and stores objects in files, keeping them out of memory. We decided storing everything in *one* file would be a waste of memory. Directory stores use [`msgpack-lite`](https://github.com/kawanet/msgpack-lite) to save space.

Let's say you want the directory store:

```ts
// TypeScript

/* ... */

import { CarbyneDirectoryStore } from 'carbyne-db/stores/directory'

const store = new CarbyneDirectoryStore ( 'path/to/directory' )

/* ... */
```
```js
// JavaScript

/* ... */

const { CarbyneDirectoryStore } = require ( 'carbyne-db/stores/directory' )

const store = new CarbyneDirectoryStore ( 'path/to/directory' )

/* ... */
```

This just loads the store. The cool thing about Carbyne's directory store is that you can start using it right away, because there's nothing special that needs to be loaded into memory for it to work, everything's stored in the filesystem. However, we won't be doing that in this tutorial.

## Creating a database from the Store

Okay, cool, we have a store, but what about the database? Stores only have a low-level version of the regular Carbyne APIs, and we'll want the better versions. Well, to do that, just create a new `Carbyne` object.

```ts
// TypeScript

/* ... */

import { Carbyne } from 'carbyne-db/stores/directory'

const db = new Carbyne ( store )

/* ... */
```
```js
// JavaScript

/* ... */

const { Carbyne } = require ( 'carbyne-db' )

const db = new Carbyne ( store )

/* ... */
```

It's as simple as that! If you don't specify a `store` argument, Carbyne will automatically set up a [`CarbyneMemoryStore`](https://github.com/allotropelabs/carbyne/blob/master/doc/classes/_lib_stores_memory_.carbynememorystore.md) for you. Anybody can specify a store - it's easy. You just have to implement [`ICarbyneStore`](https://github.com/allotropelabs/carbyne/blob/master/doc/interfaces/_lib_types_.icarbynestore.md) and you'll be good to go.

## Using your Carbyne database

We have a database now, but how do we use it? Well, we have all the methods defined in [`Carbyne`](https://github.com/allotropelabs/carbyne/blob/master/doc/classes/_lib_index_.carbyne.md). Please note that all of these are asynchronous and will return Promises - `async` functions are recommended.

For example, to set and retrieve a boolean value:

```ts
// JavaScript and TypeScript

/* ... */

await db.setKey (
	'root',
	'bool',
	true
)

/* ... */

const bool = await db.toObject (
	await db.getKey (
		'root',
		'bool'
	)
) /* true */

/* ... */
```

"Woah," you may be wondering, "what's with the `toObject`?" Well, I'm glad you asked. `toObject` converts a [Carbyne value](https://github.com/allotropelabs/carbyne/blob/master/doc/modules/_lib_types_.md#tcarbynevalue) to a JavaScript one. You'll need it when you want entire objects, as getKey will only return something like `{ type : 'reference', data : '6d7d4431-129d-41c6-b225-6cd56721d7a2' }`. Be aware though that, for example, converting `root` (the top-most object of any database) to an object can be very expensive based on the size of your database. It's recommended to use the [`getKey`](https://github.com/allotropelabs/carbyne/blob/master/doc/classes/_lib_index_.carbyne.md#getkey) and [`setKey`](https://github.com/allotropelabs/carbyne/blob/master/doc/classes/_lib_index_.carbyne.md#setkey) methods when possible. You can pass IDs, Carbyne values, or even `toObject` objects to the `obj` parameter.

# But wait, don't go yet!

There's one important thing you have to do whenever you initialize your database that I haven't covered yet.

`CarbyneMemoryStore`s always need to be initialized, and `CarbyneDirectoryStores` only need to be initialized once (ever). If you forget to initialize, Carbyne might throw all kinds of confusing errors! Here's how you do it:

```ts
// JavaScript and TypeScript

/* ... */

const db = await Carbyne.fromObject (
	{},
	store
)

/* ... */
```

This replaces your `db` declaration from earlier. Beware, if you do this with a directory database that's not empty, it will be completely wiped without warning. The best way to check if a directory database is empty is simply to check if there are any files inside the directory.