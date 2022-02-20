List of items [classes][classes] with specific traits:
- `ARGF` doesn't have `instance_methods`, as [it is not a real class per se][ARGF]
- `ENV` doesn't have `instance_methods`, as [is a hash-like accessor for environment variables][ENV]
- `Fiber::SchedulerInterface` is not an existing class, but is listed to provide documentation of the interface that `Scheduler` object should comply in order to be used as `Fiber.scheduler` and handle non-blocking fibers.
- `Continuation`, needs `require 'continuation'` before any use and emits `warning: callcc is obsolete; use Fiber instead` in most recent versions
- `Pool` is somehow linked to [`rb_fiber_pool_initialize`][rb_fiber_pool_initialize], but the documentation doesn't state anything clear about why there is a dedicated page, and there seems to be no manipulable counterpart object. Ruby official issue handler as a thread named [
Introducing experimental features behind a flag, disabled by default][rb:15966] that talks about this C function. 
- `Ripper` needs `require 'ripper'` before any use 

[classes]: https://ruby-doc.org/core-3.0.0/index.html#classes
[ARGF]: https://stackoverflow.com/questions/12274652/what-is-argf-class-in-ruby-1-9
[ENV]: https://ruby-doc.org/core-3.0.0/ENV.html
[rb_fiber_pool_initialize]: https://github.com/ruby/ruby/search?q=rb_fiber_pool_initialize
[rb:15966]: https://bugs.ruby-lang.org/issues/15966