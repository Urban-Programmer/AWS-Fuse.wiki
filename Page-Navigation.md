## Questions

### What is SALT?

Salt is adding random data to your password before it's hashed & stored. Its main purpose to add security to account and defend against pre-hashed attacks.



-> https://www.youtube.com/watch?v=OAJjcVLp5Fs
This video shows how to do it w/o the GitHub repo

### What is a FUSE filesystem?

It's a superspace file system framework, which uses the kernel module (fuse.ko), and library (lib fuse), and mount (fuse mount).
Its purpose is to allow secure, non-privileged mounts. 

### How do I grant access to /etc directory to my user?


## Mounting a S3fs to your local linux system
In AWS, you'll need to create a Bucket  & User, take note of the Bucket name because you'll need it later for the mount.
Create a user, then after creation note the access id & secret access id. Then on your local system create a separate directory
to hold this information. In this directory, you'll want to create a file to store the keys, you will add it in this format & order.
[access id : secret access key]. 

You'll also need to change the permission on the file so it's accessible, too chmod 006 [file]

After completing this step you'll save the file, and create a new empty directory that will serve as your mount point. In this directory  you'll run this command.

parallels@debian-gnu-linux-11:~/OperatingSystems/Project$ s3fs os-proj ~/OperatingSystems/Project/AWS-Mount -o passwd_file=~/OperatingSystems/Project/s3fs-credentials -o umask=022


This command mounts the s3fx to your local system. 


