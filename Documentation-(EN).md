# Install and configuration
## Prepare
- [Github Action](https://github.com/features/actions)

## Installation
- Create your own repository.
- Copy some file to your repo :
    - __github/workflows/autocommit.yml__ : Script to auto commit 
    - __LAST_UPDATED__ : File to update commit
- Change email and name
- Change the scheduling time on file [autocommit.yml, line 10](https://github.com/reven-erlangga/auto-commit/blob/master/.github/workflows/autocommit.yml#L9). You can use [Crontab Guru](https://crontab.guru/) if you are not familiar with the cron schedule.
- Generate your [Personal Access Token](https://github.com/settings/tokens) and copy your token.
- In your repository, go to __Settings > Secrets and variables > Actions__ and click New repository secret.
- Insert your name secret (required) and paste your personal token in secret (required) then hit Add secret to add your secret.
- Consider to support me, at least hit the 🌟 button
>Just for your information, the shortest interval you can [trigger event](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule) workflows is once every 5 minutes and there is no guarantee that the workflow will run exactly at that time [(Check this out)](https://github.com/orgs/community/discussions/27130). Iam recommend to your create crontab to running at different times to make sure your script is running.

# Configuration
## Crontab
Cron is the most useful utility in a Linux or UNIX-like operating system that allows running commands or scripts on a given schedule without any user intervention. It is mostly used for automating many jobs like running scheduled backups, system maintenance, and other.

### Basics Cron Job
This code is basic crontab to running schedule every minutes.
`* * * * *`

From the left:
| Command | Description |
| --- | --- |
First * | Minutes (0-59)
Second * | Hours (0-23)
Third * | Day of the month (1-31)
Fourth * | Month of year (1-12)
Fifth * | Day of the week (0-6, Sunday to Saturday)

To specify multiple values in a field, use the following operator symbols:
| Command | Description |
| --- | --- |
Asterisk (*) | To specify all possible values for a field
Dash (-) | To specify a range of values
The comma (,) | To specify a list of values
Separator (/) | To specify a step value

You can make crontan easily using [Crontab Guru](https://crontab.guru/)

# Other
## FAQ
Q: Is it always working ?
A: Nope, cronjob not always working, your job schedule event can be delayed during periods of high loads of GitHub Actions workflow runs.