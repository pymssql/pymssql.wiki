In order to help us make the best use of development time, here on a few guidelines on managing issues:

## Milestones

We should typically have three milestones:

* the next immediate point release: for issues that are critical or easy to impliment.  Use this milestone when its very likely the work will actually get done in 1-3 months.
* the next minor release: for issues that have backwards compatability problems or seem likely to get in done in 3-12 months.
* unknown: issues that don't have enough info, are waiting on FreeTDS, or just seem like they will take a long time and aren't likely to be gotten to anytime soon.

## Labels

* we currently have lots of labels, we should consider getting rid of some/most
* labels are really only helpful as a way to filter issues.  So, it might make sense to label something as FreeBSD, but unless we have someone who is going to look at all the FreeBSD issues, the label doesn't help much.

## What issues should get worked on?

I see three different considerations when trying to figure out what issues to work on:

* Priority: based on milestone, try to get issues knocked out for closer milestones before working on later milestones.
* Status: can the issue be worked immediately or are we waiting on something (more info from OP, FreeTDS, etc.)?
* Work type: coding or docs?
* 