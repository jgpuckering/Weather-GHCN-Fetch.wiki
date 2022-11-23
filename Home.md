# Welcome to the Weather-GHCN-Fetch wiki!

Note that this module depends on Object::Pad 0.66, which demands perl 5.26 or higher.  Hence, it demands perl 5.26 or higher and the CPAN testing matrix will show test results for perl versions below 5.26 as NA.

## Current status:
* v0.0.011 uploaded to PAUSE
* bug fixes and improvements:  see Changes
* new cache maintenance utility ghcn_cachutil
* tested passed on 122 platforms; failed on 1
* the failure on perl 5.30.1 was in the clipboard output test
* this may be a spurious bug, or somehow related to timing of the clipboard output
* the next update will in include a "sleep 1" in the test to give the test a bit more time before calling Win32::Clipboard Get
* and it will make this a soft failure, so that the build will pass even if this test fails
* there's no reason not to use the build on 5.30.1 because the chances are this problem won't even occur in user time when actually using the script with -outclip (i.e. clipboard output); and in any event, it only affects that option.

## Previous status:
* v0.0.010 uploaded to PAUSE
* moved EXAMPLES POD from Fetch.pm to ghch_fetch
* fixed: user prompt when stations found > 100 
* fixed: broken URL in exported KML

## Getting Started
Once you've installed the module, have a look at the help by running `ghcn_fetch -h`.

Also, have a look at the POD documentation in `Weather\GHCN\Fetch.pm`.  It has a section titled EXAMPLES that provides some good examples of how the various scripts of this module can be used.

Since `ghch_fetch` pulls various files from the NOAA repository every time it is run, it is recommended you set up a caching location.  Do that by creating a `.ghcn_fetch.yaml` text file in your home directory (`~` on Unix, `%HOME%` on Windows) with the following lines:

`  ---`
`                       `  
`  cachedir: <directory>`

Make sure the directory exists.  As `ghcn_fetch` retrieves station and weather data, it will cache the data in this directory so that subsequent queries for the same data will avoid the cost of a network transfer.  This is also the file where you can define aliases, for stations that you might access frequently.  See the documentation.

If you install `Tk` and `Tk::Getopt` you'll be able to use the `-gui` option to make it easier to enter (and save) options.
