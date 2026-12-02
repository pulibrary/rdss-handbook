# Runner Role

RDSS employs the time of a Runner in each sprint, to ensure that errors encountered in any of our applications are ticketed and appropriately prioritized, so that bugs and other issues are routinely addressed.  The runner checks Honeybadger and DataDog regularly for errors.

## Note about Patch Tuesday and Patch Wednesday

Every Tuesday and Wednesday from 5:30 - 8:30AM EST is a planned maintenance window with patches and other maintenance work done by the PUL IT Operations team.  Patch Tuesday applies to staging servers.  Patch Wednesday applies to production and QA servers.  Alerts caused by planned maintenance work may appear in our tools during these windows.  Questions about work being done in this window can best be directed to the #infrastructure channel on Slack.  

## Norms and Duties

There is one runner per sprint.  The new runner is selected during the [Sprint Planning meeting](meetings.md), which occurs once every two weeks at the beginning of a new sprint.

The runner's duties are as follows:

### Each workday check:

* [Look at CheckMK alerts page](https://pulmonitor.princeton.edu/production/check_mk/index.py?start_url=%2Fproduction%2Fcheck_mk%2Fdashboard.py%3Ffilled_in%3Dfilter%26name%3Dproblems%26wato_folder%3Dlinux%252Frdss) for critical issues.
*  [Honeybadger](https://app.honeybadger.io/projects) for *errors* in the following RDSS applications:
   * [globus uptime](https://app.honeybadger.io/projects/103564/sites)
   * [orcid errors](https://app.honeybadger.io/projects/114910/faults?q=-is%3Aresolved+-is%3Aignored) and [orcid uptime](https://pulmonitor.princeton.edu/production/check_mk/index.py?start_url=%2Fproduction%2Fcheck_mk%2Fview.py%3Fhost%3Dorcid-prod1%26site%3Dproduction%26view_name%3Dhoststatus)
   * [openpublishing uptime](https://app.honeybadger.io/projects/93417/sites/0f636d4c-7961-4c35-aece-0e58925491bd)
   * [theses_dissertations uptime](https://app.honeybadger.io/projects/131146/sites/80a11491-c1c1-408e-8701-dbd4ead68e08)
   * [pdc_describe errors](https://app.honeybadger.io/projects/99214/faults?q=-is%3Aresolved+-is%3Aignored&sort=last_seen_asc) and [pdc_describe uptime](https://app.honeybadger.io/projects/99214/sites)
   * [pdc_discovery errors](https://app.honeybadger.io/projects/95072/faults?q=-is%3Aresolved+-is%3Aignored) and [pdc_discovery uptime](https://app.honeybadger.io/projects/95072/sites)
   * [tigerdata errors](https://app.honeybadger.io/projects/113559/faults?q=-is%3Aresolved+-is%3Aignored) and [tigerdata uptime](https://app.honeybadger.io/projects/113559/sites)
* [Honeybadger](https://app.honeybadger.io/projects) for *uptime errors* in PDC Globus. We should be getting emails when an application goes down, but it does not hurt to check as part of the runner dutties.
* Create a ticket for each error encountered, if one does not already exist.
* Bring error tickets to the RDSS team's attention at check-in for prioritization.
* If a ticket is a work-stopping issue/considered high priority and is therefore assigned to the current sprint, it receives the "unplanned work" [label](sprints.md) in GitHub.
* In the ticket, include a checkbox to mark the issue resolved in Honeybadger as part of the acceptance criteria if appropriate ([example here](https://github.com/pulibrary/pdc_describe/issues/1513)).
* Sidekiq Queues send emails and run jobs in the background.  If there are jobs in the Dead queue or old retries we need to understand what went wrong and try to fix it.
  * Check the retries and dead jobs queue for [PDC Describe in production](https://datacommons.princeton.edu/describe/sidekiq). See [details](https://github.com/pulibrary/pdc_describe/blob/main/docs/sidekiq_jobs.md)
  * Check the retries and dead jobs queue for [Tigerdata in production](https://tigerdata-prod.princeton.edu/sidekiq).

* Review and merge [dependabot PRs in our repositories](https://github.com/pulls/search?q=is%3Aopen+is%3Apr+draft%3Afalse+repo%3Apulibrary%2Fpdc_describe+repo%3Apulibrary%2Fpdc_discovery+repo%3Apulibrary%2Forcid_princeton_hanami+repo%3Apulibrary%2Fdataspace_embargo_lifter+repo%3Apulibrary%2Fdataspace_preservation+repo%3Apulibrary%2Frdss-handbook+repo%3Apulibrary%2Ftigerdata-app+repo%3APrincetonUniversityLibrary%2Ftigerdata-config+repo%3APrincetonUniversityLibrary%2Fetd_transformer+sort%3Acreated-asc+). Make sure they pass CI and deploy them to staging before merging them.

### Slack Channel Alerts

There are two slack channels for RDSS that CheckMK notifies when a service problem occurs.  Alerts in the Incident channel are considered time sensitive.
  - [Alerts](https://pulibrary.slack.com/archives/C081YK91P8A)
    - Staging systems send information here
    - Github also sends information here
  - [Incidents](https://pulibrary.slack.com/archives/C092NAQB01Z)
    - Production systems send information here
    - This channel should be considered high priority
