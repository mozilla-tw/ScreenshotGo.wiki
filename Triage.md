## Definition of Severity (same as Rocket's)

### S1 
* Key features (or 1st + 2nd level menu features) not working as intended
* Regression from theuser point of view (Definition of “Regression” is as below)
* Crashes (repro. rate/impacted user # will be considered during Priority discussion)
* 5% key performance drop (per current metrics: Cold App Launch time + Web Page Loading) <-- we may want to update this for Scryer

### S2
* 3rd and beyond level menu features not working as intended
* Major visual impact

### S3
* Minor visual impact

### Release blocker
* P1 (not necessary S1) will be blockers by default, as a general guideline

## Labels (draft)

All lower cases except the S and P system. 

* The S-system (_**S1, S2**_): following the severity definition above
* The "need triage" label: use it (best with a with short comment) when you feel it's hard to judge the severity or have a different view of the given one (no need to un-label the original severity)
* The P-system (_**P1, P2**_): reflecting overall project priority (not necessarily aligns with the bug severity)

* The "need" family (_**need investigation, need triage**_): action needed but not necessarily for a specific person/team
* The "wanted" family (_**qa wanted, ux/vd wanted**_): used to ping a specific person/team.

* The categories by function: we'll start with these 5 and adjust when needed
  * _**home-view**_
  * _**collection-view**_
  * _**detail-view**_
  * _**fab**_
  * _**others**_

* The categories by design comliance, for issues not comlying the Interaction or Visual spec
  * _**spec-flow**_
  * _**spec-string**_
  * _**spec-color**_
  * _**spec-others**_