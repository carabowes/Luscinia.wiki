# Coaching Review 1

| Grade | Descriptor                                                   |
| ----- | ------------------------------------------------------------ |
|     1  | Excellent, example of software practice, anticipated to be observed in mature software projects in industry or open source repositories where strong cultures and processes have been developed.  Opportunities for experimenting with advanced or alternative practices are possible. |
|      2 | Competent examples of software practice are demonstrated throughout the project and for a strong majority of the team.  There are occasional examples of omissions. |
|      3 | There is evidence that the team understands the importance of the practice through partial adoption, but it is not yet pervasive in the team and application can be inconsistent.  There are frequent examples of omissions and significant variation in practice amongst the team. |
|      4 | Adoption of the practice is patchy to non-existent.          |
|      5 | There is no evidence that the team has adopted the practice. |
| N/A   | It isn't possible to make a determination at this stage.     |


---

## Quality Assurance

| Question|Grade|
|:--|--|
|Was every commit tested in a continuous integration environment by executing an automated build process? |1|
|Does the team use automated static analysis to prevent regressions? |4|
|Does the team make use of automated linting to enforce team/language style conventions? |2|
|Do the team immediately fix any broken builds report by the CI environment, or are new features added despite broken builds?|3|
|Do the team perform create merge requests for the purpose of code reviews?|2|
|Do merge requests receive meaningful reviews before being approved?|2|
|Are merge requests closed in a timely fashion?|1|
|Has the team tried mob-programming?|4|
|Has the team tried pair programming?|4|
|Is the test suite effective (look for evidence from code coverage and/or mutation testing metrics)?	|N/A|
|Is the test suite efficient (look for evidence of pointless tests)?	|4|
| Does the build/test cycle execute quickly (less than 10 minutes). |1|
|                                                              ||

### Comments

Sometimes build problems are fixed, sometimes they are not. 

Unit tests exist and are integrated into the CI/CD environment, but they are minimal and include "test tests" (i.e. assert that true==true) - presumably holdovers from setting up the pipeline. 

Merge requests are good; the team has a checklist for reviews, and requests are closed within a day. 

Team has only just covered code coverage and mutation testing, so it is not reasonable to expect them to have this set up yet. 

Build process usually takes less than two minutes.

---


