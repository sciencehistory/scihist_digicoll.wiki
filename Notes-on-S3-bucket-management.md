At the moment just discussion notes from Nov 2018

Different classes of objects we want in S3. Dividing into different categories depending on access control; lifecycle management; and/or CORS setting differences. I may be missing some, hopefully not, but others categories may come up as we develop! 

1. "Originals", ingested files
* Do not need to have public ACL, we will use signed URLs
* May have special backup and/or lifecycle needs, as the most valuable assets we have, that can't be replaced/derived
  * Here I think the question is if we want to take a smaller number of more reliable backups or a larger number of backups with a slightly lower degree of reliability.

2. "Ordinary" derivatives
* Also do not need to have public ACL, we will use signed URLs
* Can be re-generated at any time, loss would at most be temporary, so backup needs are minimal
  * Their lack does mean we'd have a site issue while we regenerate them, so the time to regeneration needs to be considered to the cost of backup.

3. DZI files
* **DO** Need to have public S3 acls, as we still haven't figured out any good access controls that work with out setup
* Are otherwise derivatives where backups not important
  * See the note about regeneration time in derivatives 

4. on-demand multi-page derivatives (PDF, zip)
* Don't need public acl
* Can be re-generated at any time, in fact our front-end code will _automatically_ re-generate on demand
* We treat these as 'cache', don't actually want to hold onto them forever, so _also_ need lifecycle rules to delete files that haven't been accessed in X days

5. "Uploads"
* Uploaded **from a browser _directly_ to an S3 bucket**. Correspond to the "uploaded files" location in sufia, but in new app this doesn't need to be mounted block storage, it can be all S3. 
* Don't need to be backed up at all. 
* Not public acl
* DO need life cycle rules to purge files older than X days. That app can't manage to clean up after itself in all cases no matter what, as files can be abandoned by a browser mid-process with no way for app to know next ingest step won't be taken.
* Does need special CORS settings 

6. "Mounted Ingest Bucket"
* The one that gets an icon on Windows desktops, used for ingest process
* This one _probably_ should be it's own bucket, because of the weirdness of the desktop mount, to make sure it can't mess up anything else? Unless just a certain prefix can be mounted?
* Not totally sure if it needs special CORS settings
* not public acl

7. Generated google sitemap
* Currently on S3 just cause, why not, avoids the need for other persistent file system (that can be served by web)
* Does't need to be backed up at all, doesn't need any lifecycle management
* public ACL
  * Since this is a single file, we can look at this on the file level rather than a bucket/prefix level if we want.

Any other categories/types of S3 files?  Not that I'm thinking of now!

## How many buckets?

The "mounted ingest bucket" _maybe_ ought to be it's own bucket, because of it's weird treatment. 

Other than that, as far as the _rails app_ is concerned, it doesn't matter how these are split between buckets. The app could handle them all on one bucket with different prefixes. If any ACL's need to be specific, the app could set them on upload to S3. 

How to split is more a matter of ops/management,and what makes things easier. To keep track of if backups and/or lifecycle management are appropriate for the type of file?  To keep track of if ACLs are set properly? (Note Amazon has new tool which lets you set an S3 bucket to "no public ACL allowed", to prevent you from accidentally making things public you might not want to. Might make sense to separate public ACL and not... or might not!)

We should figure this out for _production_ first. Staging should probably be the same as production, to generally keep staging as similar to prod as possible. _Dev_ does not need to be -- for simplicity we could combine things into fewer (or even only one) bucket in dev. We could even have all developers sharing _one_ dev bucket, using different prefixes per developer. The app can handle that. 
Since buckets don't incur any costs besides what we put in them, the only benefit to sharing a dev bucket is to have fewer buckets in our S3 list. There's a default limit of 100 buckets but we're nowhere near hitting that limit right now even if we make different buckets for each use case.


Lots of buckets are hard to keep track of. Currently I'm confused about what bucket is what in our S3 account. I think we have several we may not be using, but am not sure which they are. (It may be we should delete all/most dev buckets and start over).  So that's one reason we might want fewer buckets -- and try to name them better (Hardest thing in CS ha) and keep better notes. 

## How to set CORS or other bucket-level configuration?

* Ruby scripts? 
  * automatically run by cap on every deploy?
  * which would require AWS keys with ability to set bucket properties, so maybe not the best way
* ansible?
* manual? (ideally not)
* other?

Ideally bucket configuration will be a one and done sort of thing, there shouldn't be a regular need to adjust the bucket policies. 

## Permissions and access keys

We're probably at the minimum going to need to separate an "IAM user" from an "AWS account user" (we may be already?)
We already do this part.

* Prod and staging machines need AWS keys with access to exactly what they need and no more -- and probably shouldn't be associated with "AWS account users" at all
  * They currently have this via a set of keys which have access to different buckets (upload, derivatives, so on) divided between production and staging. 
* A dev user like "jrochkind" needs an "AWS account" with access to nearly everything, for debugging (including in prod). But I want to set actual AWS keys that my dev app is using that _only_ have access to dev things, so a bug in dev code can't _possibly_ effect non-dev things. 
  * Currently for deployment into a single AWS environment we have a development key with the same setup as the staging and production keys. If we're only using dev on local machines, we can set user specific keys. If we want a shared dev box for demos, it might be easier to keep a single key there.