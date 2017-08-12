### How to Represent Events in SimpleFeed

From the library perspective, the only thing you can store as a `Value` is a string, which is necessarily associated with a double `Score` when its stored. Most common application for the `Score` field is a timestamp (it's also the default, if you do not pass the score yourself). But there is no such as thing as the most common `Value`. This is because how you store your events is up to you, the developer, to decide.

Having said that, here are some considerations:

 * the less you store the more a single-instance Redis backend can scale up without having to be sharded
 * the less you store the faster network interactions will be with the feed, and less likely it will become a point of contention
 * the less you store in SimpleFeed, the more you probably will have to fetch in addition to what SimpleFeed returns, to show the user their activity.

With that in mind, imagine that we are building an application where most objects in the system have a database identifier field, specifically — the table of events. We created this polymorphic `EVENTS` table to records all interesting events that happened, associated only with their producer and not with the consumers (i.e. followers). This is easy and relatively cheap (up to a point) implement, and ensures you have an authoritative list of events in your system, and you can always re-generate user activity in SimpleFeed, should you need to.

Now, all you have to store in the `Value` is the database ID of the event. You can even store it as a base64-encoded number, for additional compactness.

Then, to render a given user's feed, you'd first call `#paginate` to get a page-worth of event IDs, and then fetch the actual data from the database, using primary-key lookup against an array of IDs. This will scale very well, and is easily cached, because all lookups are always by the primary key. Caching libraries like [`cache-object`](https://github.com/wanelo/cache-object) might offer a drop-in write-through caching solution. 
 