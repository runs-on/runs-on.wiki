## Important

This feature costs $0.75/hour, i.e. ~$540/month, so please only enable if the speedup is enough to justify the cost. It is only useful for the FULL ubuntu22 images, since the base images are small enough to quickly boot (especially ARM64 variant is very fast).

Since v1.5.0, full images have been greatly improved, and as such this feature should not longer be useful (gain is only 20-30s of boot time).

## Context

EBS volumes are created from a snapshot. When the instance boots, only the required blocks are pulled from the underlying storage (S3) on-demand. Which means the first few minutes of running stuff on EC2 instances is slower, due to the need to pull all the blocks from the snapshot, whenever a specific section of the disk is accessed.

This is especially true with larger AMIs, since the number of non-zero blocks will be higher. This is why the ubuntu-full image provided by RunsOn is slower to boot and operate than the base images.

To alleviate this issue, AWS provides a way to get prewarmed volumes using a feature called [EBS Fast Snapshot Restore](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-fast-snapshot-restore.html) (FSR). Enabling FSR will make the runners that boot ubuntu22 full images be up and ready for workflow consumption in ~40s instead of ~100s.

The way this works is that you must enable FSR for the image snapshot, in the AZs where you will use it. In the case of RunsOn, all your runners launch from a single AZ (specified in the CloudFormation template), so you only need to enable FSR in a single AZ.

## Steps to enable FSR

Below are the steps to enable FSR on one of the full ubuntu22 images provided by RunsOn:

1. Find the latest RunsOn full AMI

<img width="1649" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/8d3f3e06-ee9c-40d5-9625-24d58bdb7a6b">

2. Find and open the snapshot

<img width="425" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/492be775-df85-4983-b76a-6080ac421cf5">

3. Go to the Manage fast snapshot restore page

<img width="1260" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/53ebcd6e-8488-48b3-b78b-f3e10e251b3d">

4. Enable FSR in the AZ where RunsOn is running

<img width="1704" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/0f0b3b8b-5b0d-4392-8759-5e3d6abce3cc">

To disable FSR, perform the same procedure, but choose `Disable` instead of `Enable`.

Note that FSR works with a credit system, and you can have at most 8 warm volumes at once. Then, you will gain one new prewarmed volume every ~8 minutes. So if you are launching 10s of runners at once, it might not necessarily be worth it, since some of your runners will end up with volumes that were not restored using FSR.

Also note that you might want to pin the image used in your workflows instead of defaulting to the most recent once, since FSR will not automatically be applied to the most recent image that RunsOn releases. If we add official FSR support to RunsOn, then this will be taken care of for you.