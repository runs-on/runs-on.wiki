RunsOn _can_ read configuration from a specific file in the repository where the workflow resides. This file lives in the `.github` repository, at the following place: `.github/runs-on.yml`.

It is YAML formatted, and can have the following top-level attributes:

- `runners`
- `images`
- `admins`

**Important:** RunsOn only reads this configuration file from the repository default branch. If you update the configuration file in a branch, the new settings will not be applied until the branch is merged into the default branch.

## Runners

By default, you can specify every aspect of your RunsOn runners using `runs-on` labels (`cpu`, `ram`, `hdd`, `iops`, `family`). But sometimes this can get verbose, so that's why RunsOn supports runner configurations with the `runner` label.

RunsOn ships with a few default runner configurations, but you can add to them (or override) depending on your specific needs:

```yaml
# .github/runs-on.yml
runners:
  cheap:
    cpu: 1
    family: ["t3"]
  fast:
    cpu: 32
    hdd: 200
    family: ["c7a", "m7a"]
```

You can then reference them in your workflows:

```yaml
runs-on: runs-on,runner=fast
# or
runs-on: runs-on,runner=cheap
```

Note: `spot` and `ssh` labels cannot be redefined within a runner definition.

## Images

RunsOn ships with a few default image configurations, but you can add to them (or override) depending on your specific needs. The user-data script that is used by RunsOn should handle all Linux/UNIX based distributions. If not, please raise an issue.

```yaml
# .github/runs-on.yml
images:
  mycustomimage:
    platform: "linux"
    arch: "x64"
    owner: "099720109477"
    name: "ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*",
    preinstall: |
      #!/bin/bash
      curl -fsSL https://get.docker.com | sh
      usermod -aG docker $RUNS_ON_AGENT_USER
  
  otherimage:
    platform: linux
    arch: x64
    ami: ami-abcdef1234
```

You can then reference them in your workflows:

```yaml
runs-on: runs-on,image=mycustomimage
# or
runs-on: runs-on,image=otherimage
```

As you can see, you can either reference a specific image `ami` identifier, or one based on a `name` (including wildcards). If a wildcard name is used, the most recent image matching the name will be selected. Make sure the image is present in the region where you have installed RunsOn.

Architecture must be specified, and can be one of `x64` or `arm64`.

You can also define a `preinstall` script, that will be executed before the runner starts processing a workflow job. Please keep this short, or reference a file hosted on e.g. S3, because AWS restricts the whole user-data size to 16KB.

## Admins

RunsOn provides SSH access to the runners (unless you added the `ssh=false` label).

By default, the first 10 collaborators on the repository with push permission will have their public SSH keys added to the runner.

For repositories with a higher number of collaborators, or to avoid having too many SSH keys populated on the runner, you might want to specify the list of admins yourself.

```yaml
# .github/runs-on.yml
admins:
  - crohr
  - qbonnard
```
