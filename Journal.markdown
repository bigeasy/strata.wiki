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

<br>

It occurs to me that things could be simplier if instead of splitting on the way
down, one notes the path one took on the way down and splits only if leaf tier
is ready to split on a second pass. There will come a time when the root tier is
populated. At that time, the data structure is no longer concurrent. Every time
we go down the tree for insertion, we look the root, even if we find out we have
to unlock it before we're through.

This also means that all inserts and deletes could be done under shared locks,
since the updates themsleves are going to happen in the single thread, and do
not dependend on the state above.

Thus, we can keep the sizes of the tiers above us and create a split plan. The
most common split plan will be, no split needed. When a split is needed, we
descend the tree locking tiers according to our split plan. When we reach a tier
that has a different number of records than when we created the split plan, we
know our split plan is junk, and we ignore. But, all along we were building a
new split plan, just in case, so we hold our locks (rather than unwinding them)
and continue down the tree. We check to see if we have a new split plan that
requires splits. If so, we undo all our locks and go down the tree again. We
repeat until we actually perform a split plan or no split plan is necessary.

This is going to be simplier because it will not require unwinding locks. We're
already doing the retried descent trick to reap lonely tiers, so at some point I
already decided that this was okay. And it is okay, since that path needing a
split is going to be hot, in memory

Funny, but the trolls in my head are screaming, "DRY, DRY, DRY!" Except that I'm
not repeating myself, the algorithm is. The trolls in my head, the inner troll.
That is like the animal, Resistance, in the War of Art. They've been able to
guide my development when deveoping in Java.

<br>

Methodologies devolve [into superstition](https://twitter.com/bigeasy/status/60522190784827392).

<br>

When I look at what Strata was, everytime to I have to dip into the Java to
remind myself of something, I cringe. All those artifacts. All those many little
classes that exist solely to preserve type safety. How are you to read a program
written in this way? You can't print it. It's a hundred pages, most of which is
interface definition and re-definition. Dozens of little classes that serve as
type shims and type transforms. Patterns, patterns, patterns. The algorithm is
impossible to see.

<br>

Now it makes a lot of sense, the secondary descent or the split plan, since I
can now see how a primary index can act as its own write-ahead log, with our
punt to the file system strategy. The records get appended to the last leaf,
which means that it is essentially appeneding to a file. We can sync this
frequesntly to get our log.

We don't have any locks, really, until the last page is full, and then its time
to split, but at that point, we can really stop the show, since splits are
infrequent compared to inserts, and merges in this use case are almost never.

When we lock to stop the show, out leaves are already flushed. We only need to
sort out the inner tiers, then flush those.

We can keep a reference to the first leaf, which is never changed. In the
current algorithm, it will always exist, being the default if the child is
empty, so our tree is a built on top of a linked list that is our write ahead
log.

It is not going to cost anything to keep a reference to the parent in storage,
so we can use that find our way back up the tree during a recovery. We could
even keep a log of tree operations prior to manipulating the tree. In fact,
that's what we do, write out our operations to a temporary file. Rename the
file. Perform the operations. Unlink the file. Expensive, but infrequnet and
very easy to comprehend.

Makes it difficult to continue with this current implementation which is so
complicated.

If we are storing in file sorted, using memory mapped files, writes are going to
be much more fragile. Levels of indirection, the tail of the tier is the
positions of the ordered records, while the records themselves are appended, at
times stomping on the ordered part, causing it to be rewritten. A bad page will
only mean sorting out that page.

I can't imagine a world in which you wouldn't hand over the minutae to the file
system. Attempting to manage blocks yourself within a larger file is a losing
proposition, or an area of study for someone who was bitten by the problem.

Memory mapped files, then, would have two files for each page, records and
order. Order is getting shuffled around constantly, while the records are not.
The records can be non-binary, actually, or the could be binary.

Oh, my. With an order table, we can use JSON for record storage and use memory
mapped files to get to our records and punt memory management to the kernel.

Write the record first to the file. Sync it so we know its there. Insert the
position into the order table. Now, when we create a new Strata, and it opens up
the page, it works it's way back from the end of the page, checking that the
reocrds are in the correct spot in the order table, maybe checking a dozen or so
to sure.

If locality of reference is important, then we can copy over the contents of the
pgae into a new page in the order in the order table.

In fact, when the tiers are logs, we can always find the last operation on the
tier, and from there we can check that the operation completed.

For example, an inner tier split will first create the right side tier, which is
unlinked, so no one sees it. Fail now and it is a garbage file. At startup, we
can walk back through the tier files. How do we collect it? We can write the
initial size in the header and if it is that size, then we know it is very
young, but it might also be an archive. We can write an id in the header, but we
don't know that this is going to be incremental. We can write a success record
at the very end when the operation is over? That is easier to find.

Memory mapping only really makes sense, though when we have really big files, so
there may be some desire to put everything in one crazy big file. We add to the
end of the file and remove from the front for garbage collection. This is a
strategy for files that tend to only grow. We can make the leaves one big
indexed log and memory map it, for appending trees. When the primary key is auto
incremented or a timestamp, this is possible.

But, by managing inner tiers in some fashion, we're getting into creating our
own cleanup, when we could rely on the filesystem.

<br>

Okay. I don't know where I'm getting the notion that memory mapping is only good
for big files. Probably some Javadoc somewhere.

<br>

The bugs I'm finding are telling me that the Java code never worked. I don't
believe I ever got it working again after my last "refactoring".

<br>

Write locking in the way down during an operation is the wrong way to go. We
don't know if we need those locks until we complete our operation. The retry
method is going to be just as fast. The retry, if it is moot is as fast as a
read. It will probably fail fast, especially if we read lock, check the size,
then upgrade at the first level we need to check for split or merge. There
after we can be exclusive, but if that first one has changed, we leave it read
and create our subseusent plan, which is probably a do-nothing plan.

Locking for mutation on the way down is the wrong thing. You know it, I know it,
and the American people know it. Don't preserve it when you move in a new
direction, since it will be convoluted.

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
