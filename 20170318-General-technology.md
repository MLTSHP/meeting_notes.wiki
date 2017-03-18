# Mltshp notes

## Goal for the week

* By 3/25 - sketch out a timeline of events/communication for the next 6 weeks (until mlkshk officially goes offline)

## TL;DR

* Legal matters
    - Steering is working with legal to understand which data we can import from mlkshk
    - Steering is working to get an umbrella org to own accounts
* State of the migration
    - We have the code in Gitlab, we can get started!!!!!
    - Assume that we need all new infra, but code can stay the same
    - Assume that we have enough up-front money, keep #money informed
    - New AWS account after Weds meeting with lawyer friends
    - Mlkshk.com will not be transferred or redirected; will expire 4/13
* Schedule for next 6 weeks
    - Join a working group, polls in #technology
        + https://mlkshk-v2.slack.com/archives/technology/p1489861462360724
        + https://mlkshk-v2.slack.com/archives/technology/p1489861684373692
    - Each group will make a timeline of next 6 weeks
    - Each group will list minimum features needed to launch

## Critical dates

03/25 - [mltshp] Reconvene working groups, at least one per group
03/23 - [mltshp] Need to get hosting accounts registered under umbrella org
04/01 - [mlkshk] Disable uploads
04/15 - [mltshp] Last date we can get accounts/imports and still stay online
05/01 - [mlkshk] Site is officially goes offline

## Decisions

* mlkshk.com / ssl will not be renewed
* Current AWS will not be used, need all new infra
* Current Mlkshk logo/name will not be used on mltshp

## Action items

* Assignment: 3/25 - Working groups - build a timeline for the next 6 weeks
* Assignment: 3/25 - Working groups - come back with list of tickets required for launch
* Assignment: Steering - talk to Server WG after Weds about making accounts for things (AWS, other?)
* Assignment: Docs group - Policy for 2FA for anyone touching PII
* Assignment: Docs group - Privacy policy for mltshp
* Assignment: Docs group - CoC by Tweedlydo
* Assignment: Steering - What is allowed to be imported from mlkshk?
    - Users/accounts/emails?
    - Images? Comments? SHKs? Likes/Shares?
    - Could we get the whole database and filter?
* Assignment: Steering - Prominent link on mlkshk directing to mltshp
* Assignment: Backend - Build the site locally and help others do the same
* Assignment: Server - Decide whether to continue with AWS
* Assignment: Admin - Make meeting invite for next week

## Raw notes

* Attendees
    - Patrick (@importantshock)
    - Taylor (@ilama)
    - Shane (@shaniber)
    - Jessamyn (@jessamyn)
    - Dan (@dphiffer)
    - Chuck (@vosechu)
    - Christopher (@cb)
    - Angela/Bill (@tweedlydo/@wjcstp)
    - Nicolas (@nikkuneko)
    - Brad (@bradchoate)
    - Matthew (@vai)
    - Scott (@spaceninja)
    - Bjorn (@bjrn)
* State of the migration
    - Tonyb is helping with fundraising
        + Plan is in #money, looking into this more tomorrow
        + We can raise enough; worry about subscriptions later
    - State of the platform
        + Brad is current maintainer w/ commit rights / deploy access
        + Dependencies listed here (https://mlkshk-v2.slack.com/files/bradchoate/F4L0A4CUA/requirements_txt.txt)
            * Python2/Tornado/MySQL. Stripe for payments
        + References to mlkshk have been changed to mltshp
            * Imported to Gitlab (https://gitlab.com/mltshp/mlkshk)
            * Please check it out, read the README, get the tests running
        + Approved by Andre        
    - Working groups, reconvene in 1 week
        + Goal: Moved over to mltshp.com, usable for this group first
        + Poll posted in #technology
        + *Assignment: Individual groups come back with MVP recommendations*
    - MVP for launch
        + Legal discussion around importing from mlkshk and opting-in?
            * *Assignment: Jessamyn to discuss this with legal shortly*
        + Current MVP listed here: https://github.com/orgs/MLTSHP/projects/1
        + Can we have a link on mlkshk pointing them to mltshp?
            * *Assignment: Jessamyn will talk to Andre about that*
    - 2FA for anyone with PII
        + *Assignment: Docs group will work on that*
        + *Assignment: Privacy policy for mltshp*
        + *Assignment: CoC by Tweedlydo*

Schedule
    

    Done
    03/20 - √ [mltshp] Go/no-go date
    03/25 - X [mlkshk] need to start domain name transfer (can take 2 weeks) [No redirect, will 404]
    03/25 - [mltshp] Reconvene working groups, at least one per group
    04/01 - [mlkshk] disables uploads and starts the shutdown process
    04/15 - [mltshp] last date we can get keys/passwords and still stay online
    05/01 - [mlkshk] site is officially shut down.
    04/13 - X [mlkshk] domain name scheduled to expire
    05/29 - X [mlkshk] current Let’s Encrypt SSL Certificate expires [No need, use mltshp]
    ??/?? - X [mltshp] Last day we can take over AWS account (if we're doing that)


* Free-discussion
    - 6 weeks until mlkshk is gone
    - *Goal: 3/25 - sketch out a timeline of events/communication*
    - *Assignment: 3/25 - Working groups to build a timeline*
    - Need to know whether we can take over current AWS
        + Probably not, Andre wants a clean break
        + Don't worry overly much about up-front costs
        + Probably 2TB of data
    - *Assignment: Legal talk to hosting after Weds about making an accounts for things (AWS specifically)*