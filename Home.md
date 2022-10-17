Welcome to the Weather-GHCN-Fetch wiki!

Current status:
- v0.0.006 passed CPAN tests on 62 platforms; failed on 5
- the 5 failures were identical, on specific Unix platforms (but not all) and arose from test script logic
- the module scripts should work on those platforms if the installation is forced
- I have a fix in the queue for the next release.
- Gabor Szabo reported a problem with the tests in his new CI environment
- The problem appears to be within the test itself, not in the module or scripts
- I'm awaiting some info for him before I can devise a fix

Previous status:
- v0.0.006 uploaded
- includes a fix for #144693: Can't open ghcn_fetch.pl
- includes a fix for test failures on platforms without internet

More to come on the Wiki page in future.
