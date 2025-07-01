# RMNOCASE Collation

RootsMagic uses a proprietary collation called RMNOCASE. There is an available sqlite3 extension called `unifuzz.dll` (32 bit) and
`unifuzz64.dll` (64 bit).
I have been experimenting with the 64-bit version which matches my python implementation.

The program `TestRMNOCASE.py` creates and sorts a test database using this collation only. It looks like it works okay in terms of collation
order with accented characters (accents ignored) and ignore the case of the words. It also works with an UPDATE command.

I was getting errors when trying to update a RootsMagic database with RMNOCASE collation in the places. I tried creating RootsMagic database
to check for collation and update errors and see if the collation might be the problem. The program is called `TestRootsMagicUpdate.py`. That
program worked without error as well.

## Conclusion
The problems I am having with the `ChangePlaces.py` program don't seem to be caused by trouble with the RMNOCASE collation replacement.