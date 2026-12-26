# Guide

## A shared list in five minutes

Add the package as the README says, create a tenant, show a query.

> **Five words you need**
>
> - A **tenant** is what a group of people shares: a family, a team, a company. It has its own keys, and nobody outside can read it.
> - A **database** is a part of a tenant, such as `team["shopping"]`. It is there as soon as you write to it.
> - A **document** is a JSON object with an id, a history and files. Fields that two people change at the same time are merged.
> - The **administrator** founded the tenant and lets others in. The app that calls `Tenant.create` is the first one.
> - A **sync** exchanges what is new with a server. Until then everything stays on the device, and nothing waits for it.

### Jetpack Compose

```kotlin
@Serializable data class Item(val title: String, val done: Boolean = false)

val directory = File(filesDir, "team")
val team = if (Tenant.exists(directory)) Tenant.open(directory, password)
    else Tenant.create(directory, "Our shopping", "Anna Smith/Acme", password)
val list = team["shopping"]

@Composable fun Shopping(list: Database) {
    val scope = rememberCoroutineScope()
    val items by remember {
        list.observe<Item>(sortBy = listOf(Sort.ascending("title")))
    }.collectAsState(emptyList())
    LazyColumn {
        items(items, { it.docId }) { item ->
            Text(item.fields.title, Modifier.clickable {
                scope.launch { list.update(item.docId, fieldsOf("done" to true)) }
            })
        }
    }
}
```

The *label* is what people read; only members can. The *id* of the tenant, `team.id`, is made by the SDK and is unique, so two teams may
have the same label. The *name* is the person with their organization, short as here or as `cn=Anna Smith/o=Acme`. It cannot be left out,
because rules can apply to a whole organization, `*/o=Acme`. An app for families can put its own word there.

> **Which password?** Make a random one at the first start and keep it in the keychain or keystore. Nobody has to type it. The example
> app does it this way.

## Now with a second person

You need a [MindooDB server](https://github.com/klehmann/MindooDB). It passes on encrypted entries and cannot read them. Setting one up
makes an identity file for its administrator, with a password.

**1. Anna, who founded the tenant, puts it on the server and makes a link.** She sends it as she likes, or shows it as a QR code.

```kotlin
team.publish("https://db.example.com", identityFile, identityPassword)
val link = team.invite()
```

**2. Ben asks to join.** His app makes his keys, which never leave his phone, and shows a short code.

```kotlin
val code = Tenant.askToJoin(directory, link, "Ben Miller/Acme", password, "Ben's phone")
```

**3. Anna compares the code with Ben, by phone or across the table, and lets him in.** Then she knows that it is really him, and not
somebody who found the link.

```kotlin
for (request in team.joinRequests()) {
    println("${request.name} ${request.device} ${request.code}")
    team.decide(request, accept = true)
}
```

**4. Ben gets in.** `enter` returns nothing until Anna has decided, so ask again every five seconds while he waits, and when he opens the app.

```kotlin
Tenant.enter(directory, password)?.sync("shopping")
```

### A second device of your own

Anna's tablet joins with a link as well, under **the same name**. The administrator's yes is not enough here: her phone, which has her
keys, must approve the tablet. So nobody else, not even an administrator, can add a device in her name.

```kotlin
// On the tablet, after `enter`: what was encrypted for Anna cannot be read yet.
if (!tablet.isApproved()) show(tablet.deviceCode)

// On the phone:
phone.sync()
for (device in phone.waitingDevices()) if (userConfirmed(device.label, device.code)) phone.decide(device, approve = true)
phone.sync()   // and then on the tablet
```

### Sync, and how far it is

Call `sync` when the app starts, when it comes to the front, and when the server says that there is something new. The first sync of
a new device can take a while, so show it. Documents come before files, and what has arrived is on the screen at once, because `observe`
sees it.

```kotlin
val result = team.sync("shopping") { progress -> bar = progress.fraction.toFloat() }
team.serverChanges.collect { team.sync() }
```

To stop it, cancel the coroutine.
If the connection breaks or the app is closed, nothing is lost: the next sync goes on from there.

### Without a server, from device to device

Devices of a tenant can also sync with each other: in the same Wi-Fi without any internet, and over the internet by a direct
connection. Nobody has to type an address. The devices have to know each other from one earlier sync with the server; after that they
do not need it any more.

```kotlin
team.startDirect("Anna's phone")
for (device in team.devices().filter { it.isNearby }) team.sync("shopping", device = device)
```

The rules of the tenant hold here too: a device only hands out what the other person may read, and only takes what they may write.
By default, name servers and relays of n0 help devices to find each other over the internet; they see which ones, but no content.
With the reach `network` nothing leaves the network. The other device must have the app open: phones stop apps in the background.

- **Android** needs nothing up to API level 36. An app for level 37 has to
  [ask for `ACCESS_LOCAL_NETWORK`](https://developer.android.com/privacy-and-security/local-network-permission).

## What else is in it

|  |  |
| --- | --- |
| read one document | `document<Item>(id)` |
| delete one, and get it back | `delete(id)`, `undelete(id)` |
| count, add up, find the smallest | `aggregate(query)` |

And in the sections below: [find words](#words), [find what means the same](#near-in-meaning), [find places](#near-on-the-map),
[categories with totals](#categories-and-totals), [join documents](#documents-that-belong-together),
[the history of a document](#history), [try out changes](#drafts), [attach files](#files-that-travel-with-your-documents).

### Which documents

```kotlin
val films = db.query<Film>((field("likes") gt 10) and (field("title") contains "sea"), listOf(Sort.descending("likes")), limit = 20)
```

`observe` takes the same and goes on after every change.

Fields inside of others, such as `address.city`, are named once at each start, and so are indexes, which make queries fast in databases with
very many documents:

```kotlin
db.enableQueries("address.city", indexes = listOf(listOf("state", "date")))
```

Whatever else [the queries of MindooDB](https://github.com/klehmann/MindooDB/blob/main/docs/adhoc-queries.md) can do, `query` takes as JSON.

### Words

A search index stays on the device and follows every change. Name the fields at each start. Beginnings of words are found too.

```kotlin
db.enableSearch("title", "text")
val hits = db.search("invoice")                                             // ids, the best first
val open = db.query<Item>(field("open") eq true, listOf(Sort.relevance), text = "invoice")
```

### Categories and totals

A view sorts documents below categories and adds up. It shows a page at a time, also of a million documents. `toggled` has the categories
somebody opened.

```kotlin
val byCountry = Json.decodeFromString<JsonObject>("""{ "columns": [
    { "name": "country", "isCategory": true, "sorting": "ascending" },
    { "name": "name", "sorting": "ascending" },
    { "name": "age", "totalMode": "sum" }
] }""")
val closed = people.view(byCountry)                                         // France, Spain, with totals["age"]
val open = people.view(byCountry, ViewPage(toggled = setOf(closed.rows[1].entry)))
```

### Lists that follow

`observe` tells about changes in every database that the query shows, also through `include` and `related`. `observeView` does the same
for a page of a view. The index of a view stays on the device, encrypted: MindooDB finds it by the design, only reads what changed
since, and removes those that no one uses any more. It does not matter whether the user, a sync or another device made the change.

```kotlin
people.observeView(byCountry).collect { rows = it.rows }
```

### Near in meaning

A model turns a text or a picture into a list of numbers, and similar ones into similar lists. Your app brings the model; MindooDB keeps
the numbers as a field of the document, encrypted and synced like the others, and finds the nearest. Filters and words count at the same
time.

```kotlin
db.create(fieldsOf("title" to "Sea", "year" to 2024, "meaning" to numbers))   // a FloatArray
db.enableSearch(vectors = listOf("meaning"))
val found = db.query<Film>(field("year") gt 2020, near = Near("meaning", question, limit = 10))
```

`nearness` of a result is 1 for the same direction and 0 for nothing in common. On a Mac, 60,000 sentences with 512 numbers each take
14 ms. All documents need vectors of the same model; after a change of the model, write them again.

### Near on the map

A place is two numbers in degrees, in the fields `lat` and `lng`. A query finds what is around a point or on a part of the map, tells the
`distance` in meters, and has the closest first. Filters, words and vectors count at the same time, and it works offline.

```kotlin
val near = db.query<Site>(field("open") eq true, geo = Geo.around(52.52, 13.405, radius = 5000.0), limit = 20)
val onMap = db.query<Site>(geo = Geo.within(south = 52.4, west = 13.2, north = 52.6, east = 13.6))
```

For tens of thousands of places, name an index of `lat` and `lng` at each start, as [above](#which-documents). Then this stays fast.

### Documents that belong together

An invoice has the id of its customer, and its lines have the id of the invoice. One query brings all of it, also from other databases
of the tenant, and `observe` follows changes in all of them.

```kotlin
val found = team["invoices"].query<Invoice>(field("type") eq "invoice", more = fieldsOf("include" to mapOf(
    "customer" to mapOf("db" to "customers", "cardinality" to "one", "localKey" to "customer"),
    "lines" to mapOf("cardinality" to "many", "filter" to "v.eq(v.field('invoice'), v.parentDocId())"),
)))
println(found[0].includes!!["customer"])   // with docId and fields
```

`related` counts and adds up such documents without bringing them, and can ask for those that have none; see
[the queries of MindooDB](https://github.com/klehmann/MindooDB/blob/main/docs/adhoc-queries.md#questions-about-relations-the-related-clause).

### History

Every change is kept, with who made it and when. Going back is a new change, so nothing is lost by it.

```kotlin
val changes = db.history(id).changes                                        // the newest first
val before = db.documentAfter<Item>(id, changes[1])
db.restore(id, changes[1])
```

### What changed since

For a search index of the system, statistics, or a program that is a member of the tenant and passes the data on to a server of yours.
Each changed document comes once and as it is now, also deleted ones.

```kotlin
var place = settings.getString("place", null)                               // null the first time: all documents
do {
    val changed = db.changedDocuments<Film>(place)
    for (film in changed.docs) if (film.deleted) remove(film.docId) else save(film.docId, film.fields!!)
    place = changed.next
    settings.edit().putString("place", place).apply()
} while (changed.more)
```

A place is only good for the database on this device. And there is a call that tells when it is
time to look again: `changes`, in TypeScript `onChange`.

### Drafts

Changes that stay on this device until somebody has looked at them: a form with several steps, what an assistant suggests, a large
clean-up. The databases of a draft show the live documents with these changes, also what arrives meanwhile, and take the same calls.

```kotlin
val draft = team.createDraft("New prices")
draft["products"].update(id, fieldsOf("price" to 12))
draft.changes().forEach { println("${it.name}: ${it.changed} changed") }
draft.commit()
```

`drafts()` has those that are still open, also after the app was closed.

## Values that merge

Anna and Ben change the same document without a connection. What happens afterwards depends on the kind of value.

| | What several people do to it | For |
|---|---|---|
| Text, which is every string | comes together, letter by letter | titles, notes |
| Formatted text | the same, with its formatting | articles, messages |
| Atomic string | one of them wins as a whole | a status, an id, a color |
| Counter | adds up | likes, stock |
| Date, bytes, number, yes/no | one of them wins | |
| List, object | each entry for itself | |

The type of the property says it:

```kotlin
@Serializable data class Film(val title: String, val state: Atomic = "planned", val likes: Counter = 0, val released: Timestamp)
```

`edit` changes several things at once, also inside of lists and texts. Either all of it is saved or nothing:

```kotlin
films.edit(id) {
    add("likes")
    append("tags", "blue")
    set(at("cast", "lead"), "Eva")
}
```

An editor reads a text, and gives back what it read along with the new text. So what others wrote in the meantime stays:

```kotlin
val seen = films.text(id, "notes")!!                         // .text, or .spans with formatting
films.edit(id, since = seen) { write("notes", newText) }
```

## Files that travel with your documents

A photo, a recording or a PDF belongs to a document. It is encrypted like the document, works offline, and `sync()` brings it to the
other devices, too. There is no second storage to run, and no links that expire. A file can have any size: it is written and read in
pieces, and only a few MB of it are in memory.

|  |  |
| --- | --- |
| Add a file from disk | `addFile(doc, file, mimeType)` |
| Add what comes piece by piece | `addFile(doc, pieces, …)` |
| Add more at the end | `appendToFile(doc, id, pieces)` |
| Read all of it | `readFile(doc, id)` |
| Read here and there | `openFile(doc, id).read(start, count)` |
| Read piece by piece | `openFile(doc, id).pieces()` |

Bytes in the middle of a file cannot be replaced. Add the new version and remove the old one; the history of the document still has both.

### A photo

```kotlin
val id = trips.addFile(trip, piecesOf { contentResolver.openInputStream(uri)!! }, "image/jpeg", "tram.jpg")
val bytes = trips.readFile(trip, id)
val image = BitmapFactory.decodeByteArray(bytes, 0, bytes.size)
```

### A download, straight into the database

It never lies unencrypted on the disk. If the connection breaks, nothing of the file stays.

```kotlin
trips.addFile(trip, piecesOf { URL(address).openStream() }, "application/pdf", "map.pdf")
```

### A video that can be wound forward

The player asks for the bytes it needs, and only their pieces are decrypted. Nothing is unpacked to a temporary file.

```kotlin
class Film(private val file: ReadableFile) : MediaDataSource() {
    override fun getSize() = file.size
    // The player calls this on a thread of its own.
    override fun readAt(position: Long, buffer: ByteArray, offset: Int, size: Int): Int {
        val bytes = file.core.read(position.toULong(), size.toULong())
        bytes.copyInto(buffer, offset)
        return if (bytes.isEmpty() && size > 0) -1 else bytes.size
    }
    override fun close() = file.close()
}

val player = MediaPlayer().apply { setDataSource(Film(trips.openFile(trip, id))); setOnPreparedListener { it.start() }; prepareAsync() }
```

### A recording that grows

```kotlin
val id = trips.addFile(trip, ByteArray(0), "application/gpx+xml", "track.gpx")
trips.appendToFile(trip, id, flowOf(points.encodeToByteArray()))
```

Each `append` is a change of the document, so collect a few seconds of it and not every line.
