# Co libraries

  Libraries that support Co via thunk or promise style return values:

  - [co-prompt](https://github.com/visionmedia/co-prompt) - terminal user input utilities
  - [raw-body](https://github.com/stream-utils/raw-body) - get and validate the raw body of a readable stream
  - [save-to](https://github.com/stream-utils/save-to) - save a stream to a file
  - [hash-stream](https://github.com/stream-utils/hash-stream) - yield the hash of a stream or file
  - [check-sum](https://github.com/stream-utils/check-sum) - assert multiple checksums on a stream in parallel
  - [cogent](https://github.com/cojs/cogent) - simpler HTTP requests using co
  - [pswd](https://github.com/cojs/pswd) - hash and compare passwords with pbkdf2
  - [unglob](https://github.com/cojs/unglob) - unglob a list of files/globs based on a directory or another list of files
  - [co-child-process](https://github.com/cojs/child-process) - spawn a child process with `stdin` support
  - [co-walk](https://github.com/queckezz/co-walk) - walk a file tree and return a list of files

## HTTP Servers

  Libraries specifically for use with HTTP servers.

  - [body](https://github.com/Raynos/body) - Parse HTTP requests bodies with thunks
  - [co-body](https://github.com/visionmedia/co-body) - parse request bodies
  - [co-busboy](https://github.com/cojs/busboy) - parse multipart bodies
  - [co-multipart](https://github.com/cojs/multipart) - parse multipart bodies and save to disk
  - [co-render](https://github.com/visionmedia/co-render) - template rendering built on consolidate.js
  - [co-views](https://github.com/visionmedia/co-views) - higher level template rendering based on co-render
  - [koa](https://github.com/koajs/koa) - Expressive middleware for node.js using generators

## Flow Control

  - [co-thread](https://github.com/visionmedia/co-thread) - execute N light-weight threads (generator functions) in parallel
  - [co-parallel](https://github.com/visionmedia/co-parallel) - parallel execution with concurrency support
  - [co-gather](https://github.com/dead-horse/co-gather) - similar with co-parallel, but will gather all the results even error happened
  - [chanel](https://github.com/cojs/chanel) - parallel execution with concurrency and "streaming" support
  - [co-each](https://github.com/juliangruber/co-each) - parallel foreach
  - [co-read](https://github.com/juliangruber/co-read) - consume readable streams
  - [co-write](https://github.com/juliangruber/co-write) - write to streams, respecting backpressure
  - [co-assert-timeout](https://github.com/cojs/assert-timeout) - Assert a timeout on a thunk or generator function
  - [chan](https://github.com/brentburgoyne/chan) - A go style channel implementation for JavaScript that works nicely with co.
  - [defer](https://github.com/cojs/defer) - `setImmediate`, `setTimeout`, etc. with generators
  - [comm](https://github.com/logicalparadox/comm) - Rust-inspired communication primitives for asynchronous message passing.
  - [co-process](https://github.com/juliangruber/co-process) - Concurrent producer/consumer processing
  - [co-queue](https://github.com/segmentio/co-queue) - A FIFO queue

## API Wrappers

  Libraries that more-or-less just wrap other libraries.

  - [co-fs](https://github.com/visionmedia/co-fs) - core `fs` function wrappers
  - [co-fs-plus](https://github.com/fundon/co-fs-plus) - supports `fs.walk` `fs.mkdirp` etc for co-fs
  - [co-exec](https://github.com/visionmedia/co-exec) - core `exec` function wrapper
  - [co-level](https://github.com/juliangruber/co-level) - levelup wrapper
  - [mysql-co](https://github.com/sidorares/mysql-co) - mysql wrapper
  - [co-wait](https://github.com/juliangruber/co-wait) - setTimeout wrapper
  - [co-monk](https://github.com/visionmedia/co-monk) - monk mongodb wrapper
  - [co-request](https://github.com/leukhin/co-request) - request library wrapper
  - [co-redis](https://github.com/mciparelli/co-redis) - node-redis wrapper
  - [co-ssh](https://github.com/visionmedia/co-ssh) - ssh client
  - [co-aws2](https://github.com/visionmedia/co-aws) - aws client
  - [thunker] (https://github.com/leukhin/thunker) - thunker module wrapper. Returns thunked API
  - [thunkify] (https://github.com/visionmedia/node-thunkify) - turn a regular node function into one which returns a thunk
  - [gap](https://github.com/juliangruber/gap) - Generator friendly version of `tap`
  - [co-express](https://github.com/mciparelli/co-express) - [express](https://github.com/visionmedia/express) wrapper that enables generators to be used as middle wares
  - [kongo](https://github.com/rschmukler/kongo) - Mongo-collection wrapper.
  - [co-pg](https://github.com/basicdays/co-pg) - PostgreSQL wrapper
  - [co-mongodb](https://github.com/ArnaudCourbiere/co-mongodb) - native mongodb driver wrapper
  - [co-rethinkdb](https://github.com/rkusa/co-rethinkdb) - RethinkDB wrapper
  - [co-mongo](https://github.com/thomseddon/co-mongo) - Complete mongodb wrapper
  - [co-nano](https://github.com/OlavHN/co-nano) - CouchDB nano wrapper

## Streams

  - [co-stream](https://github.com/juliangruber/co-stream) - The stream spec
  - [co-sse](https://github.com/juliangruber/co-sse) - Server-Sent Events stream
  - [co-map](https://github.com/juliangruber/co-map) - Map a stream over a function
  - [co-stream-map](https://github.com/juliangruber/co-stream-map) - Map a stream over a stream
  - [co-from-stream](https://github.com/juliangruber/co-from-stream) - Convert a node stream
  - [co-cat](https://github.com/juliangruber/co-cat) - Concatenate streams
  - [co-respond](https://github.com/juliangruber/co-respond) - Respond to HTTP requests
