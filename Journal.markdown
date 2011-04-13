My secret developers journal, where I scribble down all my deepest, darkest
Strata secrets.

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
