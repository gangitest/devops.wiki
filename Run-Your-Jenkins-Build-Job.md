

After you saved your job from the previous Create New Jenkins Build Job section, something like the following screen should appear:

jenkins-new-job-screen

Click on the “Build Now” link on the upper left hand side of your browser to run your job. The test job we created is very small an quick, so by the time you click any other links, the job is most likely complete. I ran this test job 3 times, so on the main project page for “Hello World” Jenkins build job would look something like this:

jenkins-hello-world-3-builds

If you click on that “trend” link, you will see something like this:

jenkins-hello-world-3-builds-trend

This is handy because now you can see at a glance how long each build took, its build number and whether it was successful or not.

To view the build output from the job that ran, you can click on the date/time link for the build you’re interested in. If I click on the #3 build, I’ll see the following screen:

jenkins-hello-world-build-3

To view the build output logfile, click on the “Console Output” link. The output from our simple Hello World build would look like this:

jenkins-hello-world-build-3-log

Jenkins created a temporary script from your jobs and runs that. Once the job has completed running, Jenkins will delete that temporary script.

That’s it. You created your first Jenkins build jobs and executed it!
