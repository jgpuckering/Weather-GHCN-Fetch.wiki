Welcome to the Weather-GHCN-Fetch wiki!

Current status:
- bug fixes incorporated into v0.0.003 and uploaded to PAUSE

Last status:
- version v0.0.002 uploaded to cpan
- test 31_station_table_synthesis.t is failing on Unix because of some equality comparisons between floats
- test t/91_ghcn_fetch.t is failing on 32-bit Windows because the Windows tests use files cached on 64-bit Windows and the cache file format isn't portable
- test t/22_station_table_subs.t fails due to an unreadable configuration file

Future changes:
- make the caching mechanism platform independent

More to come on the Wiki page in future.
