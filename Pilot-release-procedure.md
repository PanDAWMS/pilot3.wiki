Pilot development usually starts in personal GitHub repositories. When a pilot version is deemed stable, a pull request to the official PanDA Pilot GitHub area, specifically to the 'next' branch. When it is time for release, the 'next' branch is merged with the 'master' branch. For ATLAS, an independent cron job checks for updates in the 'master' branch (once per hour) and pulls down the source code when needed. The cron job script creates a new source area in cvmfs and also creates a corresponding tarball.

Whenever a build of the development version of the pilot ('the dev pilot') is stable, the RC pilot is updated. The RC pilot is used for automated testing using HammerCloud on all active PanDA queues. No dev pilot is ever released until it has been running RC test jobs to minimise problems on the grid.

A pilot release consists of the following steps
1. Master branch update, which triggers the automatic release
2. Tag creation ([see GitHub master branch code area](https://github.com/PanDAWMS/pilot3/tags))
3. [Pypi update](https://pypi.org/project/panda-pilot/)
4. When jobs are running with the new pilot version, send an update to the atlas-project-adc-operations@cern.ch and atlas-adc-adcos-automatic-notifications@cern.ch lists with all relevant code changes (explanations, motivations, related JIRA tickets, etc)