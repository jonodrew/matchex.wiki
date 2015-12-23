Welcome to the matchex wiki!
This programme will match candidates to jobs according to a number of criteria. As it stands, the algorithm generates an _n_ by _m_ array to which the Munkres (or Hungarian) algorithm is applied.

This code is written in Python 2.7, to avoid having to rewrite the munkres module written by Brian Clapper (https://github.com/bmc/munkres) and edited by Ben Eysenbach for Numpy (https://github.com/bmc/munkres/pull/6).