List of possible manual tests for the plugin - until someone automates this!

# Test cases - Push event
* no filters : should trigger
* filter, branch in whitelist : should trigger
* filter, branch not in whitelist : should not trigger 
* with second repository added: should trigger

# Test cases - Merge Request event
* Merge Request from same repo : should trigger
* Merge Request from forked repo : should trigger

# Test cases - status requests
* Build status image - project page : should show correct build status (passed|failed|unknown|incomplete)
* Build status json - Merge Request page : should show correct build status (success|fail|pending)
* Build page - project page: should redirect to latest push build of default branch
* Build page - Merge Request page: should redirect to latest merge request build where `sha` is last commit