## Gathering LinkedIn data via the developer console

`data.json`

1. Go to [https://developer.linkedin.com/rest-console](https://developer.linkedin.com/rest-console) in a web browser 
(redirects to [https://apigee.com/console/linkedin](https://apigee.com/console/linkedin)). 
2. Under the `Authentication` section, select *OAuth2* from the dropdown. 
3. When the modal pops up, select `Sign in with LinkedIn`. 
4. Grant access to the developer console if prompted, by using your credentials to login. 
5. Under `Request URL` make sure a *GET* request is selected and paste the output of running `jsonresume-linkedin url`. 
6. Under the `Response` pane, expand the `{}` if collapsed and copy the JSON object. 
7. Open `data.json` and paste the JSON object copied from step 6. 
