Generally I design my software by listing my concerns and then making decisions. These usually form a journal, but lately, I've simply taken to creating a concerns and decisions document such as this one. Feel free email me at [alan@blogometer.com](mailto:alan@blogometer.com) to discuss your concerns and decisions regarding Strata.

## Bit Packing

I'd like to create a bit packing and unpacking library, so that that bit packing can be expressed with a pattern along the lines of Perl pack and unpack.

## Caching

It seems as though the queries would go faster if there was some caching. `mmap` is a natural choice for this sort of thing, except that `mmap` is synchronous and Node.js is not. Instead, building a cache of page Buffer objects using a weak key or weak map makes more sense.

## Building

Creating a build environment for a pure Javascript Node.js package. I've settled on the following properties.

 * Debugging with the Eclipse V8 Debugging Plugin.
 * Persuasive testing using [Vows](http://vowsjs.org/).
 * Coverage using [Expresso](http://github.com/visionmedia/expresso).
 * Create a `Makefile` to capture the incantations used to invoke Vows and Expresso.