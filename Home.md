Welcome to the greeting_module wiki!

Setup ...

1. clone repo
1. grab bundler
1. call `bundle install` from project directory (greeting_module) where Gemfile is located
1. possibly grab a copy of ruby `'2.3.4'` if `bundler` indicates you need it & fails

Notes ...

* TODO:  Passing file handle in the loading classes instead of a string - would be nice to side load this & pluck or select only certain chunks but not worth it if using a db in some implementations.
* TODO:  Time is just a stub using local machine time against time zone listed for company
* LoadData is the decoupler
* LoadFile ensures no ruby system error - this will morph to custom raiseerror class inherited check later
* Loadxxx (list of json files) are children of loadfile & setup to check a key by calling to method which we can change as hook later to adapt to db requests when not using files.