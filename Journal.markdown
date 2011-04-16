My secret developers journal, where I scribble down all my deepest, darkest
Strata secrets.

### Sat Apr 16 15:19:40 CDT 2011

Plan to punt to the filesystem on stroage, under the assumption that the
filesystem is going to do all things I/O better than I can do in Node.js.

That is, no attempt to split a file into partitions. I will create a file for
each tier of the tree.

With this, it gets much easier to think about safely writing data. If I have a
dozen dirty pages, I can write them out to temp files, then unlink the existing
file and rename the temp file.

Or, I could descide that each tier is really a log, and the contents are not
sorted in file. Then I can can append records to each file, and delete records
by appending a delete operation. The contents are sorted as the tier is read
into memory.

That strategy presumes that a failed append will not corrupt the entire file.

That strategy also requires an occasional cleanup, but it also permits tiers
with keys and contents of arbitrary length, making for clustered indexes and the
like.

The implementation comes close to being a write ahead log in itself. Each append
can have a nanosecond timestmap and the last record can have a flag saying it is
the last record for the batch. Then we only have to write the tiers from the
bottom up, so that this okay flag is actually in top most record written. To
determine if a record wrote correctly, we keep a lookup of the okay timestamps
at each level. We need to then keep a path to give to the I/O strategy on the
way down. That I/O strategy would have to keep track of a next mutation number,
and why not just log it when you log everything else?

There was no way for me to think this way when I was implementing in Java.

To vacuum a tier, write out the compressed contents into a new tier with the
name tier.tmp. If there is a hard shutdown at this point, on startup discard the
temporary tier. When the temp file is witten unlink the original. If there is a
hard shutdown now, the missing original tells us that the temp is ready to be
put in place. Rename the temp file to the primary file.

### Wed Apr 13 03:22:04 CDT 2011

Dear diary,

The threaded version used a read write lock and locked on the way down. Readers
can pass through other readers locks, but wait in writers. Writers wait on any
lock. The evented version can do the same thing, really, but you'd have to be
clever about callbacks. A reader would find a tier that has something going on
and would hang a callback in a queue associated with that their and give up the
main thread.

All this callbackery is going to be fragile. If there is some problem, the
callbacks will all get flushed with an error.
