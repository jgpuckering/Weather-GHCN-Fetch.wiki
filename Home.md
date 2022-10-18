Welcome to the Weather-GHCN-Fetch wiki!

Current status:
- Gabor Szabo's CI config now merged into main
- v0.0.007 uploaded to PAUSE
- Bug fix:  Failed test '-help' at t/91_ghcn_fetch.t line 317.
- replaced -kml <file> with -report kml and user-directed stdout
- renamed -color to -kmlcolor
- removed -label
- added report types kml, id (just station id's), stn (station tsv only), url, curl
- added #!/usr/bin/perl to ghcn_fetch.pl so it will execute under perl on Unix
- removed the file extension in the bin scripts for proper Windows and *nix deployment
- print the cache folder in tests that BAIL_OUT if it doesn't exist

Previous status:
- v0.0.006 passed CPAN tests on 62 platforms; failed on 5
- the 5 failures were identical, on specific Unix platforms (but not all) and arose from test script logic
- the module scripts should work on those platforms if the installation is forced
- I have a fix in the queue for the next release.
- Gabor Szabo reported a problem with the tests in his new CI environment
- The problem appears to be within the test itself, not in the module or scripts
- I'm awaiting some info for him before I can devise a proper fix
- in the meantime, I've amended the error message so it will report the cachedir path

More to come on the Wiki page in future.
