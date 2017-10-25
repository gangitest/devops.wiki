http://build-release-engineering.com/create-new-jenkins-build-job/

Since we’re going over the basics of Jenkins in this section, we will create a “Hello World” Jenkins build job. As mentioned before, some jobs can be very simple while others can be very complex. As with learning a new tool or language, you know the standard Hello World example is very simple to understand.

Start by going to your Jenkins Homepage:

jenkins-splash-screen

If this is your first Jenkins job, then you can simply click the “create new jobs” link or the “New Item” link on the upper right hand side. At this point, they both go to the same page:

jenkins-create-new-job-screen1

On the “Item name” line, type in the name of your Jenkins build job. For this example, we’ll name it “Hello World”. We are going to make this a “Freestyle” job which means this job will be able to perform many different types of builds. This is the most common build type so toggle on the button next to the “Freestyle project” line. You will notice, once you start typing in a job name, the OK button will light up. You page should look something like this:

jenkins-create-new-job-screen2

Once you finish typing in your Jenkins job name, click the OK button to continue in to the configuration page for your new job.

If you’re familiar with Operating Systems and commands, you should know there is an “echo” command that simply prints words or phrases to the screen. For example if you open a command prompt on Windows and type “echo Hello There” (without the quotes, you will see “Hello There” printed to the screen:

command-prompt-hello-there

We will do the same in our Jenkins job. Since we’re using a Windows system as the master and build agent, we will go to the Build section towards the bottom of the page. Click the “Add build step” pulldown and choose “Execute Windows batch command” and you will see a Command window appear. This is where you put command line commands you want to run. Since this is a Windows system, we will simply type “echo Hello World” (without the quotes).

add-build-step-windows-batch-command

Click the Save button and you have just created your first Jenkins job. Now, lets Run Your Jenkins Build Job.