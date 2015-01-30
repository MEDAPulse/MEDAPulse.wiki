Thanks for offering your skills to MEDAPulse. Here are the instructions you will need to get started with working on MEDAPulse locally on your machine.

MEDAPulse is a Rails 4.1 web app with an Angular/Pure CSS frontend and a Postgres 9.2 database. It's powered by Twilio (text messaging) and Sendgrid (email). It is hosted on Ninefold. 

Staging URL: [http://staging.medapulse.org/](http://staging.medapulse.org/)

Master URL: [http://medapulse.org/](http://medapulse.org/)

1. Email developers[at]medapulse.org to request access to the private environment variables for Twilio, Sendgrid and New Relic. You will also be granted access to the [MEDAPulse Trello board](https://trello.com/b/yFTcBkO5/medapulsev2) with requested features and bugs. 

2. Choose a feature to work on and move the Trello card to __In Progress__ and assign the task to yourself. 

	***
	Note: you are welcome to create cards for new features or a bug you spot. Don't 	feel obligated to assign them to yourself but please include plenty of details 	of why MEDAPulse would benefit from the feature.   
	***             

3. Clone the repo locally 

		https://github.com/MEDAPulse/MEDAPulse.git

4. Check out the staging branch and make sure it up to date. 

    	$ git checkout -b staging
    	$ git pull origin staging
    	$ bundle install 
        $ rake db:create
        $ rake db:migrate

5. Checkout a new feature branch 

    	$ git checkout -b my-new-feature

6. Make your code changes (commit early and often)

		$ git status
		$ git add <your files>
		$ git commit -m 'helpful commit explanation' 
		$ git push 
		
		
7. When the feature is complete, submit a pull request to the Staging branch of the repo. MEDAPulse deploys new features in releases from Staging --> Master. The current contributors always include a GIF ([see example](https://github.com/MEDAPulse/MEDAPulse/pull/56)). Always let another contributor accept your pull request instead of accepting it yourself. 

8. Add the pull request URL to the feature card in Trello and move the card to __Complete - In Staging__. Keep an eye on whether your pull request is accepted. Reviewers will leave comments on the PR if additional changes need to be made before it is accepted. 	

    When it is accepted, checkout of your branch and update staging locally.
    
    	$ git checkout staging
    	$ git pull origin staging
    	$ git branch -D my-new-feature
    	
    You can now get to work on the next feature. 

9. Since MEDAPulse is deployed on [Ninefold](https://ninefold.com/), when your pull request is accepted into the staging branch, it will automatically redeploy the app on Ninefold. You can view your new feature at [http://staging.medapulse.org/](http://staging.medapulse.org/). Thanks for your help!