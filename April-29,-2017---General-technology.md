TL;DR - 

Per @spaceninja - "@bradchoate saved us a ton of money with some clever cache layers, and he’s expecting the new workflow to be up for testing on the beta site in the next week. Meanwhile, the design team is working on making the site responsive and getting retina assets in place."

Action items

* Brad will ask Andre about promoting mltshp or redirecting from mlkshk
* Scott will work with the docs team on an update to mltshp placeholder in prep for 5/1 mlkshk shutdown

General notes

* Progress from last couple weeks
    - State of development
        + Getting templates and subscription handling checked in, not merged
        + Needs design/ux love
        + Tweaks throughout the site regarding money-like words
        + Branch called `migration-workflow`. Please check it out
        + You'll need to create a new member to see the new experience
    - State of infrastructure
        + Work on caching layer
        + Need to talk about AWS credits/costs
            * Dropping KeyCDN, $0.04/GB bandwidth, ~200-250/mo for mlkshk
                - $650/mo for AWS generally for mlkshk
                - Reduced to $115/mo fixed
            * Switching to CloudFlare <- Linode cache server <- S3
            * CloudFlare is pretty much free, $20/month fixed
            * Linode bandwidth is cheaper than S3; 11TB free, then $0.02/GB after that
            * Do we need to worry about hotlinking now? 
                - Still have DMCA worries, but not a launch blocker anymore.
    - Business side
        + Incorporated by Stripe Atlas (biz starter kit)
            * $5k credits to be applied towards AWS costs
            * $5k AWS business premium support
            * AWS credits expire in 2 years
* Time for relaunch
    - 5/1: Date of mlkshk shutdown
        + Monday...
        + We think domain is still going to exist
        + Probably switch to a static 404 page
        + *action item* Brad will ask about promoting mltshp or redirecting
        + Need to update the mltshp page with new info (or ship mltshp)
            * What should we update on that page?
            * Make a little TL;DR newsfeed on mltshp.com
            * *action item* Scott will work with the docs team to get a statement on the placeholder page and the blog
* Initiative updates
    - Technology
        + Hotlinking
            * No longer a launch blocker
        + New user workflow / Subscriptions
            * Testing this week with beta users
            * Supports single/double scoop subscriptions
    - Design group
        + Responsive layout
            * Likely to get in before launch
            * Dramatically more work than expected
            * 98% done, Huge PR forthcoming but may not be reviewable
        + Image fixing
            * Most images are updated, in touch with illustrators for others
            * Replacing as many images with svg + retina pngs
                - Replace with pngs for the first phase
                - SVG will come later
* Questions and other topics