# v1.0.1
## Front End
* Fix h2 to stay on a single line. 
  * The font size should be smaller for mobile device size. It looks bad. 
* Fix link to walkthrough on root page to point to walkthrough direct link. 
* Fix caching of "active row" in table.

## Testing
* Add test coverage for entire application.

# v1.2.0
## Features
* Auto select user's timezone for display.
* Create form to select timezone display
* Show all visits from the visiting IP address.

## Other
* Create an automatic deployment with CI/CD.
* Make ansible deployment more automatic for future runs.
  * Without needing to tear down infrastructure and rebuild with terraform.
* Secure redis and postgres backends with TLS.
  * These have security group rules protecting them, but should still have additional security with certificates. 