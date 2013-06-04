What is the purpose of the status and statusdetail fields.

First the downside - if you don't use status properly it degrades the performance of a Tendenci web site. How? Some, but not all Tendenci sites need global search. Global search is just that - global - and should integrate with the security model. For sites without global search they can simply embed Google domain specific search code at the top of the template.

StatusDetail - I made a specific decision to NOT compete with SiteServer / Commerce Server / Sharepoint / Whatever they call it this week and determined that Tendenci would NOT have workflow. By that I mean a flow similar to this:

1) Bob-the-User (or Bob-the-Member) with userid 55 (random userid as an example) posts an article. Unless they have permissions to the articles module as staff, it is entered as:
pk = 5, status = 1, statusdetail = pending, owneruserid = 55, creatoruserid = 55

2) Either the webmaster or the module moderator are typically informed by email. This varies by module. The person moderating can then change the "statusdetail" value from "pending" to "active" and the article appears on the site.

3) Because the creator is the owner they can still edit.

4) Because NO ONE can see status=0 except by querying the DB directly this allows asynchronous queueing to remove items from the search index and removes ALL time constraint.


