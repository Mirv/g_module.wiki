Welcome to the greeting_module wiki!

Setup ...

1. clone repo
1. grab bundler
1. (possibly grab a copy of ruby `'2.3.4'` if `bundler` indicates you need it & fails)
1. call `bundle install` from project directory (greeting_module) where Gemfile is located

Notes ... decided to follow "you ain't going to need that" philosophy on play back of future or stale messages ... would normally get project owner's opinion on if necessary feature.

* There is no guidance or consideration for if time is in the correct country aka timezone adjustments etc yet - stubbing a method call for that for now inside greeting object.
* To implement a stale message check & prevent playback - had to set the default look back to several months

Data loading strategy ...

* Loading via assembler object as if anything fails you can abort that part of the operation before going any farther (this might make batching a very heavy lifting exercise versus each object calling to its own dataset) 
* Passing file handle in the loading classes instead of a string - would be nice to side load this & pluck or select only certain chunks but not worth it if using a db in some implementations.
* Slurping entire json files currently - an issue if file becomes too large
* LoadData is the decoupler
* FileLoader module - ensures no ruby system error - this will morph to custom raiseerror class inherited check later
* JSON module - ensures json file / string properly obtained, errors if not, returns value if so
* Loadxxx (list of json files given as data) are children of LoadData - setup to check a key by calling to method which we can change as hook later to adapt to db requests when not using files.
* Since we are constantizing class names based on files need to fail if not found

Test strategy ...

* Traditionally each class has it's own top level guards in place to ensure input is clean
* System level guards provided by the LoadFile class, LoadJSON classes inheriting (anything 'Load...') already have that behavior tested

Error handling strategy ...

* Developer usable errors are automatically provided/saved by the ruby stack trace, but leave a hook for custom logs to deal with possible data integrity
* system (file in this case) level errors will rescue/capture, inject a logfile and then re-raise the error
* mid level methods will accept returns of nil/false/falsey and themselves & return nil
  * LoadFiles - traps system file error
  * LoadJSON - traps json errors
  * Loaders should check for data hash values of their respective purposes all having something in them before passing up the chain
  * Assembly #ProcessLoaders calls single test which translates errors 
* top level method will abort with pretty human messages 
* Raised error will log to file in directory script is called from on two line format, first being human readable, second line being the location of file off the stacktrace
* Logging can take optional location if desired