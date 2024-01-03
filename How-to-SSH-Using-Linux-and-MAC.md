<img width="834" alt="Screenshot 2024-01-03 at 8 24 40 PM" src="https://github.com/Eproject000111/AWS/assets/122521983/8f250e79-5b7a-4f75-a087-90ddb5127fb4">

<img width="793" alt="Screenshot 2024-01-03 at 8 26 25 PM" src="https://github.com/Eproject000111/AWS/assets/122521983/4c053caa-e5b5-4d32-94f6-47f84408ea74">

Previously Downloable .pem file, is space available in it's name remove that space first and place to that file a specific folder.
In my case i have made a folder aws-course and place the .pem file in to that.

And then open command line on a where your .pem file is available. 43.204.108.253 is IP address of already created ec2 instance

* ssh ec2-user@43.204.108.253
if this give us error of to many authentication failure, then use this one
* ssh -i ec2Example.pem ec2-user@43.204.108.253
if this give us error unprotected Private key file, then use this one
* chmod 0400 ec2tutorial.pem, and then use previous one ssh -i ec2Example.pem ec2-user@43.204.108.253 commond
* aws iam list-users
