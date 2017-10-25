

If you’re simply setting up Jenkins as a testing ground, or Proof of Concept server, you don’t have to configure much. You can certainly create a “Hello World” Jenkins job to see how it works.

Below are some settings in the Jenkins Configuration section you should know so when you want to tweak some settings, you know where to go and what to look for. For this section, we’ll assume you are working with a Jenkins Continuous Integration Server on your local computer and the URL to your server should now be http://localhost:8080 and you should see a page similar to this:

jenkins-splash-screen

Access the Jenkins Configuration settings:

Click on the “Manage Jenkins” link shown above and you will be directed to the following page:

jenkins-configuration-screen

If you’re setting up a test Jenkins server, you can “Dismiss” the Unsecured Jenkins message if you don’t want to keep seeing it. If you want to secure your Jenkins server, we’ll show you more in our Advanced Jenkins Configuration section.

To see and change your global Jenkins configuration section, click the “Configure System” link. You are now taken to the configuration section. BE VERY CAREFUL – If you change anything here and save your changes, you could break your Jenkins server. Just keep notes for any change you make, so if you break something, you can simply go back into the Jenkins configuration and change it back to the original value.

Since Jenkins itself uses Java and you installed a Java JDK/SDK, I suggest adding it in the Global configuration. You don’t have to but when you run your Jenkins build jobs, you will see something like this in your job output:

No JDK named ‘null’ found

To configure your default Java JDK, in the “Configure System” section, fill out the following appropriate to the Operating System you installed Jenkins on:

jenkins-configure-jdk

When you’re done, click the Save button at the bottom. Now you’re ready to create your first Jenkins build job!
