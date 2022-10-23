Welcome to the Weather-GHCN-Fetch wiki!

Current status:
- v0.0.009 uploaded to PAUSE
- fix Options::get_getopt_list so it handles aliases properly
- require version 1.32 of Time::Piece so truncate is supported (and test should complete in perl 5.26)
- fix the logic in get_getopt_list that unwinds Tk_opt_table

Previous status:
- v0.0.008 tested very clean on almost all platforms
- one minor problem prevented tests from completing on perl versions 5.26.2 and 5.26.1
- that problem was a call to Time::Piece->truncate, which was added in version 1.32 of Time::Piece
- the fix is to require version 1.32 of Time::Piece

More to come on the Wiki page in future.
