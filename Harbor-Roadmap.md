For the latest information on what's coming next in Harbor, please visit our project board. https://github.com/orgs/goharbor/projects/1
## V2.12.0

Feature Freeze: 15 Jul 2024 

FC: 25/Sep 2024  ← Check the E2E test on the old Jenkins nightly.

RC1: 09/Sep/2024→ depends on Jenkins migration.

RC2: 23/Sep/2024 

GA: 08/Oct/2024 

## V1.8.0 
**Target date: 20th of May**

**"P0" items:**
* [Robot account](https://github.com/goharbor/harbor/issues/6565)
* [Health check API](https://github.com/goharbor/harbor/issues/6554)
* [New master role](https://github.com/goharbor/harbor/issues/6636)
* [Build Swagger into UI Portal](https://github.com/goharbor/harbor/issues/6163)
* [Harbor chart enhancement](https://github.com/goharbor/harbor-helm/issues?q=is%3Aissue+is%3Aopen+label%3Atarget%2F1.8.0)
* [UI support for CRON schedule task](https://github.com/goharbor/community/blob/master/proposals/cron_scheduler_proposal.md)
* [Rework Admin sever and config management](https://github.com/goharbor/harbor/issues/5808)
* [Rework "prepare" script](https://github.com/goharbor/harbor/issues/5860)

**Opportunistic items:**
* [OIDC support](https://github.com/goharbor/harbor/issues/6616)
* [Content trust for chart repo](https://github.com/goharbor/harbor/issues/6593)
* [Replication enhancement](https://github.com/goharbor/community/blob/master/proposals/Content-Replication-ng.md):
  * Replicate to/from non-Harbor registries.
  * Helm Chart replication
* Regular upgrades: Registry to 2.7.0, golang to 1.11/1.12

## V1.7.0 
**"P0" items:**
* [Helm chart HA deployment](https://github.com/goharbor/harbor/issues/5813)
* [Chart repo UE enhancement](https://github.com/goharbor/harbor/issues/5790)
* [Garbage collection](https://github.com/goharbor/harbor/issues/4949)
* [CI work post CNCF donation](https://github.com/goharbor/harbor/issues/5855)
* [Support Markdown in repo description](https://github.com/goharbor/harbor/issues/778)
* [Bump up clarity in UI code](https://github.com/goharbor/harbor/issues/5696)
* [Host UI code in "harbor-portal" container](https://github.com/goharbor/harbor/issues/5732)
* [Rework Admin sever and config management](https://github.com/goharbor/harbor/issues/5808)
* [Display build history](https://github.com/goharbor/harbor/pull/5371)
* [Support image retag](https://github.com/goharbor/harbor/issues/5778)

**Opportunistic items:**
* [Refactor go code according to convention](https://github.com/goharbor/harbor/issues/5819)
* [Build Swagger into Harbor UI](https://github.com/goharbor/harbor/issues/3656)
* ["Content trust" for Chart repo](https://github.com/goharbor/harbor/issues/5800)
* Chart replication
* [Add Project description](https://github.com/goharbor/harbor/issues/5037)
* [Support Data migration when DB is host on remote host](https://github.com/goharbor/harbor/issues/4878)
* [Combine tags of same image on UI](https://github.com/goharbor/harbor/issues/4868)
* [Avoid confusion in image vuln summary page.](https://github.com/goharbor/harbor/issues/4567)
* Rework prepare process of docker-compose deployment
* [Data Access Layer rework](https://github.com/goharbor/harbor/issues/5810)
* [Assign role to UAA group](https://github.com/goharbor/harbor/issues/5809)
* Event framework to record audit logs	