Let's say you have a Carbyne database set up, and you have a Buffer you'd like to store, like a file upload or encrypted data. Well, Carbyne makes this easy, just use a [`CarbyneBlob`](https://allotropelabs.github.io/carbyne/classes/_lib_blob_.carbyneblob.html):

```typescript
// TypeScript

/* ... */

import { CarbyneBlob } from 'carbyne-db/blob'

const blob = new CarbyneBlob ( Buffer.from ( 'Hello, World!' ) )

await db.setKey (
	'root',
	'blob',
	blob
)
```
```javascript
// JavaScript

/* ... */

const { CarbyneBlob } = require ( 'carbyne-db/blob' )

const blob = new CarbyneBlob ( Buffer.from ( 'Hello, World!' ) )

await db.setKey (
	'root',
	'blob',
	blob
)
```

Now, you have a [`CarbyneBlob`](https://allotropelabs.github.io/carbyne/classes/_lib_blob_.carbyneblob.html) stored in your database. To retrieve the data, simply do:

```typescript
// JavaScript and TypeScript

/* ... */

const buffer = await db.getData (
	await db.getKey (
		'root',
		'blob'
	)
) // <Buffer 48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21>

const string = buffer.toString () // 'Hello, World!'

/* ... */
```

To set the data:

```typescript
// JavaScript and TypeScript

/* ... */

await db.setData (
	await db.getKey (
		'root',
		'blob'
	),
	Buffer.from ( 'Hello, World! 2' )
)

/* ... */
```