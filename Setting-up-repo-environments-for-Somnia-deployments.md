As part of , we added automatic test and prod deployments for Somnia, our Discord bot. This requires some setup of environments on the repo that can be a bit hard to replicate without all the knowledge.

## Creating Environments
1. Please create 2 environments: `somnia-prod` and `somnia-test` using [these instructions, steps 1-4](https://docs.github.com/en/actions/administering-github-actions/managing-environments-for-deployment#creating-an-environment)
![image](https://github.com/user-attachments/assets/8f39feda-8de5-4f3e-b03c-3667bd5c53ae)
1. Optionally, set `somnia-prod` to be restricted to `master` branch to avoid incidental deployments from a bad workflow file
1. In each environment, create 2 secrets:
    1. `AZURE_CREDENTIALS`: These are the credentials we will use to deploy to our Azure Web App
