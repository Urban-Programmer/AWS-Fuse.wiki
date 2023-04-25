## Questions

### What is SALT?

Salt is adding random data to your password before it's hashed & stored. Its main purpose to add security to account and defend against pre-hashed attacks.



-> https://www.youtube.com/watch?v=OAJjcVLp5Fs
This video shows how to do it w/o the GitHub repo

### What is a FUSE filesystem?

It's a superspace file system framework, which uses the kernel module (fuse.ko), and library (lib fuse), and mount (fuse mount).
Its purpose is to allow secure, non-privileged mounts. 



## Mounting a S3fs to your local linux system
In AWS, you'll need to create a Bucket  & User, take note of the Bucket name because you'll need it later for the mount.
Create a user, then after creation note the access id & secret access id. Then on your local system create a separate directory
to hold this information. In this directory, you'll want to create a file to store the keys, you will add it in this format & order.
[access id : secret access key]. 

You'll also need to change the permission on the file so it's accessible, too chmod 006 [file]

After completing this step you'll save the file, and create a new empty directory that will serve as your mount point. In this directory  you'll run this command.

> s3fs os-proj ~ [Path-Directory].=/AWS-Mount -o passwd_file= [Path-Directory-Keys]/s3fs-credentials -o umask=022

This command mounts the s3fx to your local system. 

## Installing s3fs-fuse
There are instructions on the forked repo page ( https://github.com/Urban-Programmer/s3fs-fuse ).
However, here are the steps I used to clone, download dependencies, and compile the program.
 1. Create a new directory for the repo on your local device. Ensure that you grant the proper permissions for the directory. In this case I granted the directory with execution, read and write privileges.
 2. Fork the current repo into your personal github, after forking the repo go ahead and clone it to your current directory.
 3. After cloning the repo, you'll need to ensure the dependencies are installed, you'll need to run the ./compile execution file while in the new github repo. This will install all necessary components except dependencies, you'll receive an error message if it cannot locate them. From there you'll need to do individual troubleshooting to have them accessibly. Rather that be a simple installation or changing the configuration paths to find them. 







