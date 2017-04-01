# Mltshp notes

## Goal for the week

* Get the user signup process done this week, smash some bugs, import old data

## TL;DR

* New site is technically online, but we're planning to wipe it once we import
* Working through user import process, need UI help
* Many people still setting up the dev copy locally, need people to try PR#4
* Brad needs two devops volunteers to take over the linode work

## Critical dates

* 03/23 - √ [mltshp] Need to get hosting accounts registered under umbrella org
* 04/01 - √ [mlkshk] Disable uploads
* 04/13 - √ (Andre says he'll renew) [mlkshk] Domain expires
* 04/15 - [mltshp] Last date we can get accounts/imports and still stay online
* 05/01 - [mlkshk] Site officially goes offline

## Decisions

* Import the entire mlkshk db, hide not-opted-in content behind a flag until the user signs in and does a thing

## Action items

* Jessamyn - Privacy policy for mltshp
* Chuck - Touch base with UX/UI group for ideas*
* Patrick - Work with Jessamyn to hook Stripe up to a bank account*
* Chuck - Find 2 volunteers to help with Devops and send them to Brad*
* Chuck - Investigate whether we can rename the slack*
* Patrick - Make an RFC about licensing, send to Jessamyn/Andre*

## Topics to discuss

* What's been done this week
    - CoC has been finished
    - AWS accounts / Linode accounts
    - New site technically online
    - Logos completed
* Where are we at
    - Site is not up yet, working on user import
* Who's doing what
    - Brad - Working on final extract from the mlkshk DB
    - Brad - Working on a flag to make it easy to turn accounts on
        + Will purge at some point
    - Brad - Moving whole backup of source images from S3 -> S3
        + Will purge at some point
    - Chuck - New logos, switching images
    - Chuck - Trying to get the site working locally
    - Chuck/Scott - Working on binfiles and the README
    - Scott - CSS refresh
    - Patrick - Trying to get the site working locally
    - Patrick - CI running (Circle or Travis), unclear where yet
    - *Action item: What license should we use for this?*
* What are we targeting to finish by next week
    - Data migration done this weekend and on the new server
        + Need to get S3 permissions from Andre
    - Issues with profile editing and avatar upload
    - Some UI for "Migrate me"
    - *Action item: Chuck - Touch base with UX/UI group for ideas*
    - Housekeeping around issues, moving to correct repos
    - *Action item: Patrick - Work with Jessamyn to hook Stripe up to a bank account*
    - *Action item: Chuck - Find 2 volunteers to help with Devops and send them to Brad*
        + Shaniber has offered. Jason?
    - *Action item: Chuck - Investigate whether we can rename the slack*
* Other?
    - Do we want to rename this slack?
        + https://mlkshk-v2.slack.com/admin/name
        + Needs to be an owner
    - Licensing issues 
        + Which license
        + Officially assigning copyright from Andre/Amber to umbrella org
        + Officially assigning copyright from contributors?
        + *Action item: Patrick - Make an RFC about licensing, send to Jessamyn/Andre*
    - Steven - Look into hotspots of the app, possibly memcached/redis, code reviews

## Raw notes

+ *Action item: Patrick - Make an RFC about licensing, send to Jessamyn/Andre*