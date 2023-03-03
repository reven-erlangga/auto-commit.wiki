# Install and configuration
## Prepare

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

# Other
## FAQ