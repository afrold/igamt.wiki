Retrospectives 

What went well ? 
Great features implemented


What went wrong ? 
* Wrong branch base for merging causes big issues. Using Gitflow to ensure no more mistake on the branches merge
* Lack of QA testing. We need more description about the validation criteria. The different steps must be outlined. 
* Write release notes before moving to release 
* Move data from production to dev at each deployment to dev site. 
* Documentation section will contain the release notes and know issues

New Process
* Deploy to prod every 3 weeks, one week after the deployment to dev. The deployment to dev is in the release branch with the right future version in the name of the branch. 
* We create the new release branch on Monday on the start of the next iteration. We deploy the new release branch to the dev site along with the release notes and known issues collected. 
* We merge the release branch back to the develop branch
* We give one week for QA and at the end of the week we deploy to prod.




