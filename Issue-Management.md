In order to help us make the best use of development time, here on a few guidelines on managing issues:

## Milestones

We should typically have three milestones:

* the next immediate point release: for issues that are critical or easy to impliment.  Use this milestone when its very likely the work will actually get done in 1-3 months.
* the next minor release: for issues that have backwards compatability problems or seem likely to get in done in 3-12 months.
* unknown: issues that don't have enough info, are waiting on FreeTDS, or just seem like they will take a long time and aren't likely to be gotten to anytime soon.

## Labels

Labels are really only helpful as a way to easily indicate a status or to filter issues.  Therefore, labels should be kept to a minimum.  Before creating an issue, ask the question, "will someone ever want to filter on this?"

* Work Type (dark green label)
   * Bug
   * Enhancement
   * Docs
* Blocking Reasons (red label)
   * FreeTDS: need a change upstream before work can continue
   * Feedback Needed: need feedback from the OP before work can continue
   * Discussion Needed: internal developer discussion & decision needed before work can continue

## What issues should get worked on?

I see three different considerations when trying to figure out what issues to work on:

* Priority: based on milestone, try to get issues knocked out for closer milestones before working on later milestones.
* Status: can the issue be worked immediately or are we waiting on something (more info from OP, FreeTDS, etc.)?
* Work type: coding or docs?