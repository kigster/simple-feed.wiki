
### Persisting Events in the Database

In another approach, we could have created a polymorphic table `Events` — to records all interesting events that have happened, _associated only with their producer_, and not with the event consumers (i.e. followers). This is because it would require only a single row in the `Events` table, while also storing each follower _per event_ would get extremely expensive fast. 

This approach provides a nice balance:

  * You get a version of true event persistence by persisting the actual event stream with it's producers only. 
  * At the same time, you are keeping a pre-computed stream for each user in SimpleFeed (with its Redis backend). This is a fast, cheap, memory-only storage. 
  * If you loose SimpleFeed's data in Redis, you can always re-load it by running the event stream through the list of event followers, one for each recent event, and calling a `#store` on each event to re-publish it to its followers.  

In other words, you get an authoritative list of events in your system recorded in a reliable transactional database, while keeping the pre-computed cache of individual activity streams in Redis. 

#### What to Store as an Event?

In this scheme, what you have to store in the `Value` is the database ID of each event. You can even store it as a base64-encoded number, for additional compactness. See [Serializing Events](https://github.com/kigster/simple-feed/wiki/How-to-Store-Events-in-SimpleFeed) section for more details.

### Rendering Social Stream / Feed for a given User

Then, to render a given user's feed, you'd first call `#paginate` to get a page-worth of event IDs, and then fetch the actual data from the database, using primary-key lookup against an array of IDs. This will scale very well, and is easily cached, because all lookups are always by the primary key. Caching libraries like [`cache-object`](https://github.com/wanelo/cache-object) might offer a drop-in write-through caching solution. 
 