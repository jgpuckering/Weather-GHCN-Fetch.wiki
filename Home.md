# Welcome to the Weather-GHCN-Fetch wiki!

Note that this module depends on Object::Pad 0.66, which demands perl 5.26 or higher.  Hence, it demands perl 5.26 or higher and the CPAN testing matrix will show test results for perl versions below 5.26 as NA.

## Current status:
* v0.0.009 uploaded to PAUSE
* fixed Options::get_getopt_list so it handles aliases properly
* required version 1.32 of Time::Piece so truncate is supported (and tests should all complete in perl 5.26 and above)
* fixed the logic in get_getopt_list that unwinds Tk_opt_table
### Test status
* testing successful (so far) on all perl 5.26 platforms and higher
* results for darwin 5.26.2 not available yet, but it should be ok since it was the Time::Piece problem that stopped it before
* results for openbsd and solaris not available yet, but v0.0.008 was successful on those platforms so v0.0.009 should be ok


## Previous status:
* v0.0.008 tested very clean on almost all platforms
* one minor problem prevented tests from completing on perl versions 5.26.2 and 5.26.1
* that problem was a call to Time::Piece->truncate, which was added in version 1.32 of Time::Piece
* the fix is to require version 1.32 of Time::Piece

## Getting Started
Once you've installed the module, have a look at the help by running `ghcn_fetch -h`.

Also, have a look at the POD documentation in `Weather\GHCN\Fetch.pm`.  It has a section titled EXAMPLES that provides some good examples of how the various scripts of this module can be used.

Since `ghch_fetch` pulls various files from the NOAA repository every time it is run, it is recommended you set up a caching location.  Do that by creating a `.ghcn_fetch.yaml` text file in your home directory (`~` on Unix, `%HOME%` on Windows) with the following lines:

`  ---`
`                       `  
`  cachedir: <directory>`

Make sure the directory exists.  As `ghcn_fetch` retrieves station and weather data, it will cache the data in this directory so that subsequent queries for the same data will avoid the cost of a network transfer.  This is also the file where you can define aliases, for stations that you might access frequently.  See the documentation.

If you install `Tk` and `Tk::Getopt` you'll be able to use the `-gui` option to make it easier to enter (and save) options.
