### Mass testing
1. Make a Google spreadsheet, paste newline-separated input in column A.
2. In B1, use [REGEXEXTRACT](https://support.google.com/docs/answer/3098244) with your regex of choice: `=ARRAYFORMULA(REGEXEXTRACT(A1:A, "(Rd|Road|Ln|Ave)"))`
3. BOOM.

### Links
- [regexpal](http://regexpal.com/)
- [rick.measham.id.au/paste/explain.pl](http://rick.measham.id.au/paste/explain.pl)