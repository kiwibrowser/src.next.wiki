This repository is managed using GitHub Actions workflows.

Workflows can be accessed in the `Actions` tab on top of the page.

In "kiwi" branch you can find the source-code, assets and tools that are used to build Kiwi Browser.

In "chromium" branch you can find a replica of the Chromium repository.

* Workflows starting with `"Any branch:"` can be used on any branch of your choice.
* Workflows starting with `"Kiwi:"` are meant to be used on the branch "kiwi".
* Workflows starting with `"Chromium:"` are meant to be used on the branch "chromium".

To keep the size of the repository small, we replicate only the files that are changed in Kiwi Browser.

* Use workflow `"Chromium: Import"` to add a new file to be replicated.
* Use workflow `"Chromium: Update files from upstream"` to update the replica.
Except with the "Any branch" workflows, you don't need to pick the correct branch, the workflow does it for you.

