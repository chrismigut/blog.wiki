# AWS CLI Commands 
### Configure CLI:
Profile:
> * **(Create)** $ aws configure --profile <name>
> * **(Verify)** $ aws sts get-caller-identity
> * To use a named profile, add the --profile profile-name option to your command.  
>   * **Example**: $ aws ec2 describe-instances --profile user1

> * To use a named profile for multiple commands, you can avoid specifying the profile in every command by setting the AWS_PROFILE environment variable at the command line.
>    * **Linux / MacOS**: export AWS_PROFILE=user1
>    * **Windows**: setx AWS_PROFILE user1

https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html


### Services
