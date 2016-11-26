# co libraries

Libraries that support Co via thunk or promise style return values:

- [co-child-process](https://github.com/cojs/child-process) - spawn a child process with `stdin` support
- [prompt-promise](https://github.com/tunnckoCore/prompt-promise) - Sane command prompt, confirm, multiline, password as promises
- [co-prompt](https://github.com/visionmedia/co-prompt) - terminal user input utilities
- [co-walk](https://github.com/queckezz/co-walk) - walk a file tree and return a list of files
- [check-sum](https://github.com/stream-utils/check-sum) - assert multiple checksums on a stream in parallel
- [cogent](https://github.com/cojs/cogent) - simpler HTTP requests using co
- [hash-stream](https://github.com/stream-utils/hash-stream) - yield the hash of a stream or file
- [moko](https://github.com/mokojs/moko) - generator powered models
- [octokat.js](https://github.com/philschatz/octokat.js) - a GitHub API client using promises
- [pswd](https://github.com/cojs/pswd) - hash and compare passwords with pbkdf2
- [raw-body](https://github.com/stream-utils/raw-body) - get and validate the raw body of a readable stream
- [unglob](https://github.com/cojs/unglob) - unglob a list of files/globs based on a directory or another 
list of files
- [fly](https://github.com/flyjs/fly) - New generation build system and task automation tool for node using generators.
- [eventemitter-co](https://github.com/131/eventemitter-co) - EventEmitter where you can yield stuff (with co support)
- [co-lambda-runner](https://github.com/rotemtam/co-lambda-runner) - An interface between generators and AWS Lambda functions

## HTTP Servers

Libraries specifically for use with HTTP servers.

- [body](https://github.com/Raynos/body) - Parse HTTP requests bodies with thunks
- [co-body](https://github.com/visionmedia/co-body) - parse request bodies
- [co-busboy](https://github.com/cojs/busboy) - parse multipart bodies
- [co-multipart](https://github.com/cojs/multipart) - parse multipart bodies and save to disk
- [co-render](https://github.com/visionmedia/co-render) - template rendering built on consolidate.js
- [co-views](https://github.com/visionmedia/co-views) - higher level template rendering based on co-render
- [koa](https://github.com/koajs/koa) - Expressive middleware for node.js using generators
- [co-next](https://github.com/moll/js-co-next) — Simple wrapper to use generators for request handlers and middleware. General purpose. Useful for Express routes.

## Flow Control
- [async-co](https://github.com/131/async-co) - [async](https://github.com/caolan/async) flows backed up by generators & co
- [co-assert-timeout](https://github.com/cojs/assert-timeout) - Assert a timeout on a thunk or generator function
- [co-blackhole](https://github.com/nickpoorman/co-blackhole) - Filter and ignore errors.
- [co-control](https://github.com/mcwhittemore/co-control) - Kick off async processes but don't pause code execution until you need the result.
- [co-defer](https://github.com/cojs/defer) – setImmediate and stuff with generators
- [co-each](https://github.com/juliangruber/co-each) - parallel foreach
- [co-first](https://github.com/eugeneware/co-first) – Yield the first async value returned for the co generator library
- [co-flow](https://github.com/fluidsonic/co-flow) – Flexible execution flow addons (all, any, wait) for co
- [co-gate](https://github.com/nashibao/co-gate) – Gate module to guard asynchronous API with a callback
- [co-gather](https://github.com/dead-horse/co-gather) - similar with co-parallel, but will gather all the results even error happened
- [co-limiter](https://github.com/mvila/co-limiter) - Limits how many generators can be ran at the same time
- [co-parallel](https://github.com/visionmedia/co-parallel) - parallel execution with concurrency support
- [co-priority-queue](https://github.com/mvila/co-priority-queue) - A simple priority queue
- [co-process](https://github.com/juliangruber/co-process) - Concurrent producer/consumer processing
- [co-queue](https://github.com/segmentio/co-queue) - A FIFO queue
- [co-read](https://github.com/juliangruber/co-read) - consume readable streams
- [co-retry](https://github.com/mvila/co-retry) - Automatically retry generators that fail
- [co-jitter-retry](https://github.com/rotemtam/co-jitter-retry) - Retry generators, with full-jitter
- [co-select](https://github.com/eugeneware/co-select) – Yield the first async value returned for the co generator library
- [co-sleep](https://github.com/eugeneware/co-sleep) – setTimeout that works with the co generator framework
- [co-spawn](https://github.com/eugeneware/co-spawn) – setImmediate for the co generator framework
- [co-sqlite3](https://github.com/chenqing/co-sqlite3) - A promise version for node-sqlite3
- [co-thread](https://github.com/visionmedia/co-thread) - execute N light-weight threads (generator functions) in parallel
- [co-wait](https://github.com/juliangruber/co-wait) – setTimeout generator style
- [co-write](https://github.com/juliangruber/co-write) - write to streams, respecting backpressure
- [chan](https://github.com/brentburgoyne/chan) - A go style channel implementation for JavaScript that works nicely with co.
- [chanel](https://github.com/cojs/chanel) - parallel execution with concurrency and "streaming" support
- [comm](https://github.com/logicalparadox/comm) - Rust-inspired communication primitives for asynchronous message passing.
- [coo](https://github.com/Pana/coo) – Flow control library based on co
- [defer](https://github.com/cojs/defer) - `setImmediate`, `setTimeout`, etc. with generators
- [co-filter](https://github.com/matthewmueller/co-filter) - Parallel filter generator function
- [co-reject](https://github.com/matthewmueller/co-reject) - Parallel reject generator function
- [co-ware](https://github.com/fundon/co-ware) - Easily create your own middleware layer using generators
- [composedly](https://github.com/fundon/composedly) - Create compositions of middleware and named it
- [congestion](https://github.com/farhadi/congestion) - Generator-based congestion control
- [co-functional](https://github.com/N0ps32/co-functional) - Functional helpers (map, filter, reduce, compose, ...)
- [co-compose](https://github.com/poppinss/co-compose) - Koa and AdonisJs style middleware for your own apps.
## API Wrappers

Libraries that more-or-less just wrap other libraries.

- [mongodb-next](https://github.com/mongodb-utils/mongodb-next) - promised and streams2 wrapper around mongodb with a fluent API
- [mz](https://github.com/normalize/mdz) - promisify most of node's async methods
- [co-foreach](https://github.com/ivpusic/co-foreach) - Run generator function as forEach loop callback
- [co-aliyun-oss](https://github.com/coderhaoxin/co-aliyun-oss) – aliyun oss client for co or koa
- [co-aws2](https://github.com/visionmedia/co-aws) – AWS wrapper for generators
- [co-aws-sdk](https://github.com/booxood/co-aws-sdk) – AWS wrapper for generators
- [co-baidu-push](https://github.com/coderhaoxin/co-baidu-push) – a wrapper of baidu-push for co or koa
- [co-baidu-bcs](https://github.com/coderhaoxin/co-baidu-bcs) – a wrapper of baidu-bcs for koa or co
- [co-cache](https://github.com/nswbmw/co-cache) - Cache result in redis for GeneratorFunction or function that return a Promise.
- [co-couchbase](https://github.com/yaru22/co-couchbase) - a [`couchbase`](https://github.com/couchbase/couchnode) wrapper
- [co-emitter](https://github.com/rschmukler/co-emitter) - emitter mixin/object that allows a middleware pattern using generators.
- [co-event](https://github.com/segmentio/co-event) - return emitter events in sequence 
- [co-easymongo](https://github.com/yamb/co-easymongo) – Co-based easymongo
- [co-express](https://github.com/mciparelli/co-express) - [express](https://github.com/visionmedia/express)  wrapper that enables generators to be used as middle wares
- [co-fbgraph](https://github.com/fluidsonic/co-fbgraph) – co wrapper for fbgraph package
- [co-feedparser](https://github.com/fluidsonic/co-feedparser) – co wrapper for feedparser package
- [co-fs-plus](https://github.com/fundon/co-fs-plus) - supports `fs.walk` `fs.mkdirp` etc for co-fs
- [co-github](https://github.com/dead-horse/co-github) – co wrapper for node github api
- [co-jugglingdb](https://github.com/sutro/co-jugglingdb) – Wrap jugglingdb methods for use with co
- [co-level](https://github.com/juliangruber/co-level) - levelup wrapper
- [co-limits](https://github.com/xat/co-limits) - co support for [limits.js](https://github.com/xat/limits.js)
- [co-mkdirp](https://github.com/chenqing/co-mkdirp) - A promise version for mkdirp
- [co-mongo](https://github.com/thomseddon/co-mongo) - Complete mongodb wrapper
- [co-mongodb](https://github.com/ArnaudCourbiere/co-mongodb) - native mongodb driver wrapper
- [co-mongomq](https://github.com/fluidsonic/co-mongomq) – co wrapper for mongomq package
- [co-monk](https://github.com/visionmedia/co-monk) - monk mongodb wrapper
- [co-mysql](https://github.com/coderhaoxin/co-mysql) – a mysql wrapper for co or koa
- [co-nano](https://github.com/OlavHN/co-nano) - CouchDB nano wrapper
- [co-node-trello](https://github.com/netpoetica/co-node-trello) - A wrapper for [node-trello](https://github.com/adunkman/node-trello)
- [co-pg](https://github.com/basicdays/co-pg) - PostgreSQL wrapper
- [co-redis](https://github.com/mciparelli/co-redis) - node-redis wrapper
- [co-repl](https://github.com/littlehaker/co-repl) – Write non-blocking code in a nice-ish way in a node.js repl
- [co-request](https://github.com/leukhin/co-request) - request library wrapper
- [co-rethinkdb](https://github.com/rkusa/co-rethinkdb) - RethinkDB wrapper
- [co-seven](https://github.com/cobaimelan/co-seven) – seven module in co harmony yield
- [co-slug](https://github.com/marcusandre/co-slug) – create a slug with co and generators
- [co-sqlite3](https://github.com/chenqing/co-sqlite3) - A promise version for node-sqlite3
- [co-ssh](https://github.com/visionmedia/co-ssh) - ssh client
- [co-temp](https://github.com/claudetech/co-temp) - co wraper for temp, to create temporary files and directories
- [co-urllib](https://github.com/dead-horse/co-urllib) – co wraper for urllib
- [co-wait](https://github.com/juliangruber/co-wait) - setTimeout wrapper
- [co-wd](https://github.com/micnews/co-wd) - wd (webdriver) wrapper
- [co-yongoose](https://github.com/littlehaker/co-yongoose) – A mongoose REPL with yield
- [gap](https://github.com/juliangruber/gap) - Generator friendly version of `tap`
- [kongo](https://github.com/rschmukler/kongo) - Mongo-collection wrapper.
- [mysql-co](https://github.com/sidorares/mysql-co) - mysql wrapper
- [promisifier.js](https://github.com/Deathspike/promisifier.js) - Converts callback-based APIs to ES6 promises with convenient chainable promises.
- [remodel](https://github.com/thoughtindustries/remodel) – Generator-based query interface for rethinkdb
- [repl-co](https://github.com/sidorares/repl-co) – node repl with yield support
- [rethinkdb-co](https://github.com/hden/rethinkdb-co) – Harness RethinkDB Callbacks with ECMAScript 6 Generators
- [genify](https://github.com/ivpusic/genify) – Bringing power of javascript generators into normal javascript environment

## Streams

- [co-cat](https://github.com/juliangruber/co-cat) - Concatenate streams
- [co-from-stream](https://github.com/juliangruber/co-from-stream) - Convert a node stream
- [co-map](https://github.com/juliangruber/co-map) - Map a stream over a function
- [co-read](https://github.com/juliangruber/co-read) – Consume a readable stream generator-style
- [co-respond](https://github.com/juliangruber/co-respond) - Respond to HTTP requests
- [co-sse](https://github.com/juliangruber/co-sse) - Server-Sent Events stream
- [co-sse-events](https://github.com/queckezz/co-sse-events) - Stream Server-Sent Events from an emitter
- [co-stream](https://github.com/juliangruber/co-stream) - The stream spec
- [co-stream-map](https://github.com/juliangruber/co-stream-map) - Map a stream over a stream

## Template

- [co-ejs](https://github.com/nswbmw/co-ejs) - Embedded JavaScript Templates for koa

## Logging

- [co-slowlog](https://github.com/nswbmw/co-slowlog) - slowlog for GeneratorFunction or function that return a Promise.

## Others

- [cassandra-co](https://github.com/kunalgolani/cassandra-co) - ORM for Cassandra's nodejs client
