## Issue Verification

Issues need to be verified.

Verification is a service that you request from others either implicitly with the `TypeBug` label or explicitly with the `VerificationNeeded` label. 

[Find issue that are to be verified here](https://github.com/liquibase/liquibase/issues?q=is%3Aissue+label%3ATyepBug+-label%3Averified+is%3Aopen)

Follow the these rules:

1. Query for issues that are to be verified
1. Start with issues you created (filter by `Author`) but didn't close
1. Pick an item
    - Verify the issue
    - If you cannot verify the issue due to missing or hard-to-understand repro steps, comment on the issue with what you found.
    - If the issue still shows, add the `Verified` label and remove the `VerificationNeeded` label
    - Go back to #3

### Author Verification

In some cases, such as when a bug is particularly hard or time-consuming to reproduce, it can be desirable to allow the initial, community member, author of the bug report to verify an issue. This can be achieved by adding the `AuthorVerificationRequested` label and commenting on the issue describing what you need from the author.
