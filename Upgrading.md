Whenever a new version of RunsOn is available, you will need to update your current stack with the latest version of the CloudFormation template.

Note: if you want to get alerted of new releases, please star and watch the repository, and/or subscribe to the [mailing list](http://runs-on.lemonsqueezy.com).

1. Go to `CloudFormation > Stacks`, then click on your RunsOn stack.

2. Now click on the `Update` button.

<img width="829" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/ad9f2375-dff7-4246-9570-0ea9b5e0877c">

3. Make sure to select `Replace current template`, and enter the following URL: https://runs-on.s3.eu-west-1.amazonaws.com/cloudformation/template.yaml. Then click `Next`.

<img width="956" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/622a82a6-1951-4ca7-be9e-5655a4bbc137">

4. On the next screen, ensure all required parameters are given, and modify the `App Version` parameter to match the new version (e.g. `v1.4.2`), then click `Next` until you get to the recap screen. At this point, click `Submit` after checking the permission boxes.

<img width="447" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/3d5ffa56-82df-4d01-87cd-c535a28a10ed">

<img width="1026" alt="image" src="https://github.com/runs-on/runs-on/assets/6114/15c96ffa-1c4f-453c-9706-7121cabd71eb">

You should then receive an email when your installation is up to date.

Upgrades for minor and patch releases do not incur downtimes (e.g. from v1.2.x to v1.3.x). Major version upgrades may incur downtime (e.g. from v1.2.x to v2.1.x).

