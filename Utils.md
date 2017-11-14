### Motion detection

A snapshot is taken when a motion is detected using the Motion software package.
https://github.com/Motion-Project/motion

In order to install and configure Motion, follow the instructions from my other project here:
https://github.com/salekd/rpizero_smart_camera/wiki/Motion

The only modification that is needed is to change the command that gets executed when a new image is saved to `/home/pi/rpizero_smart_camera2/process_last_photo.py`



***
### Uploading images to Amazon S3

The images taken by the security camera will be archived in Amazon S3.
Create an S3 bucket called `rpizero-smart-camera-archive` in https://s3.console.aws.amazon.com/s3/home
containing directories `human` and `false_positive`.

Create new role (I call it rpizero-smart-camera-role) in Identity and Access Management (IAM) https://console.aws.amazon.com/iam/home

Make sure the AmazonS3FullAccess managed policy is attached to this role.

To enable access to AWS from Raspberry Pi Zero follow the instructions here:
https://github.com/salekd/rpizero_smart_camera/wiki/AWS-on-Raspberry-Pi



***
### E-mail notifications

I followed the instructions described in https://pybit.es/python-smtplib.html to enable sending e-mail notifications.

You will need to generate new App password for 2-Step Verification in your Google account through https://security.google.com/settings/security/apppasswords and specify both your e-mail address and the code in the `process_last_photo.cfg` configuration file.