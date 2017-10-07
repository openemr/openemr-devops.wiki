```
AWS Appliance notes:

Current appliance ami-7a8e4d00
Do all testing in us-east-1 (N. Virginia)

Create:

Generate Ubuntu 16.04 instance, 50 gigs SSD
login: ubuntu
run Lightsail install sequence (launch.sh -s 0)
manually lock DB (should make script-fragment for that)
hit OpenEMR:80, confirm lock
clear authorized keys file
shutdown
export AMI
force image public

Test:

EC2
Launch Instance
Community AMIs
Public images: ami-7a8e4d00
Smallest recommended instance size: t2.small
(normal EC2 launch sequence follows, don't forget security group)
shell into instance
sudo /root/appliance-unlock.sh <new-password>
hit OpenEMR:80, confirm new password
```