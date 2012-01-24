Generally I design my software by listing my concerns and then making decisions.
These usually form a journal, but lately, I've simply taken to creating a
concerns and decisions document such as this one. Feel free email me at
[alan@prettyrobots.com](mailto:alan@prettyrobots.com) to discuss your concerns
and decisions regarding Strata.

## SHA1 Checksums

Considered adding SHA1 checkums on each line. Skipped it for now. Would like to
find a checksum that can loaded and resumed. If there is a hard shutdown, we can
checksum a few lines to detect corruption.

## Caching

Reading about [1 GB limits in
V8](http://groups.google.com/group/v8-users/browse_thread/thread/735fa1f78e419a7b)
where performance degrades greatly as the stop-the-world garbage collector runs
constantly.
