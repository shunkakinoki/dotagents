# Remote Offload

- Before fanning out heavy parallel subagents, builds, test suites, or worktree tasks on a pressured or overloaded machine (high CPU load, low free memory, or high disk usage), inspect `t3_environment_links` and offload heavy `delegate_task` runs to the linked VM Pool environment (`environmentId: "vm-pool"`) or another idle `full-access` linked remote environment.
- Keep existing `ci:ship` and remote CI validation routing unchanged.
