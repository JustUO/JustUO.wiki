Steps to producing a quality bug report.  Help save our time, and yours too!

1. Ensure you are using the latest stable version of JustUO.
2. Check to see if your bug has already been reported.
3. File each issue separately, using the template below.
4. Create a new issue using the GitHub interface.

## Suggested template for bug reports:

* `TITLE` - a title such as "spawns not working in trinsic" is much better than "fix trinsic fgts"
* `DESCRIPTION` - a thorough explanation of what exactly your problem is
* `OPERATING SYSTEM` - is your server running on Windows?  Mac OS X?  Linux?  Are you using MONO?  Which versions?
* `STEPS TO REPRODUCE` - the steps required to produce your bug.  if we can't duplicate or reproduce it on our systems, we can't fix it.  You need to be very explicit.
* `EXPECTED RESULT` - what should happen if everything was working correctly
* `ACTUAL RESULT` - what actually happens
* `ADDITIONAL INFO` - other info we might need that you think is relevant.  here is where you should tell us which custom systems you have installed (if any), what modifications you have made to the files you're having problems with (if any), etc.

## Example

> Trammel teleporters in Despise not working

> The teleporters in level 2/3 of Despise aren't working properly.  They send you to the wrong location.

> OS:  Debian GNU/Linux 3.16-amd64

> Steps to reproduce:  
> 1.  Go to Despise  
> 2.  Try to go through the teleporters

> Expected result:  end up at 5387, 757, 3

> Actual result:  end up at 5387,757,-3

> Additional info:  
> I haven't installed anything custom, my install is just a stock JustUO install

### Issues not submitted using this format (or something like it) are likely to be closed/ignored.