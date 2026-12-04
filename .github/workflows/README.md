## Automated Updates
- **Daily**: Checks for Kind releases and Docker base image updates at 6 AM UTC; the check can also be started manually.
- **Kind Updates**: Updates `VERSION` and pushes a commit directly to the checked-out branch. The subsequent PR step normally has no changes left to propose, even when `create_pr` is enabled.
- **Docker Updates**: If DinD is newer, the check validates `VERSION` and builds a test image, then attempts to dispatch integration tests and a build after a 30-second delay. These dispatches are not gated on integration test results: the target workflows do not declare `workflow_dispatch`, and HTTP errors do not fail the `curl` steps.
- **Main Branch**: Eligible pushes to main trigger integration tests; a successful push-triggered test run triggers a build and push. The update check's `GITHUB_TOKEN` push does not trigger these workflows.
- **PR Testing**: Pull requests targeting main run integration tests without building and pushing images.
- **Keepalive**: If neither update is detected, the check creates an empty commit when the last commit is more than 50 days old.

```mermaid
flowchart TD
    A["Daily or manual check"] --> B{"Updates found?"}
    
    B -->|"Kind version"| C["Push VERSION update to checked-out branch"]
    C --> P["PR step normally has no changes"]
    B -->|"Docker DinD"| D["Validate VERSION and build test image"]
    B -->|"None"| E["Keepalive if last commit is over 50 days old"]
    
    D --> F["Attempt integration test dispatch"]
    F --> G["After 30 seconds, attempt build dispatch"]
    
    I["PR Activity"] --> J["Integration Tests"]
    K["Eligible push to main"] --> L["Integration Tests"]
    L -->|"Pass"| M["Build & Push"]
    L -->|"Fail"| N["Stop"]
```