My secret developers journal, where I scribble down all my deepest, darkest
Strata secrets.

### Tue Apr 19 12:14:38 CDT 2011

The tiers are going to be arrays. To create a special sort of tier, you augment
it. Strata will read arrays using index. Ah, no.

Better still to have an array like interface, but use a `get` method. Then, if
we ever do want to do memory mapped b-trees, with binary records, that must
remain sorted in memory, we have a way to get there, but we can use arrays while
developing the tree using the im memory I/O strategy..

Also, when writing memory mapped, you are writing in place. You're going to need
a write ahead log somewhere. I believe there's a way to preserve the index. It
is a matter of making the final writes change state, but keeping the pointers
somewhere, say when draining the root tier, you overwrite the first two
branches, but leave the rest of the tier in place. If you fail you can see if
the tree is copacetic. Can't we also keep counts in the tiers?

Oh, or you could keep back pointers to parents in children, so that, so long as
you can get to the left most tier you can iterate through all of the tiers,
perhaps quickly becasue you're only reading a little header of each leaf.

Anyway, syncing two records ought to be atomic enough. If not, then we must be
able to detect a bad tree and rebuild it.

### Sun Apr 17 02:33:50 CDT 2011

I really need to get this away from the Java code. Looking at it, my mind keeps
boggling at the complexity. All those many lines of code to preserve the type
information. It really hurts to think of that complexity because it consumed so
much of my time and effort.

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
