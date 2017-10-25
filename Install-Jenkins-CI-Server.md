Install Jenkins CI Server



Jenkins Continuous Integration server is the leading open source CI server. It’s built with Java, is very easy to install and deploy and it provides hundreds of plugins to support building and testing virtually any build project. It can build anything reguardless of the programming language. I’ve used Jenkins to build on Linux, Windows and MacOS/OSX operating systems and projects using Java, C, C++, Assembly, Fortran, Python and more. Jenkins can be comfigured to build anything.

Jenkins consists of a server and multiple build agents. The server is what presents the UI through your favorite web browser; Chrome, Firefox, Internet Explorer etc.  The agents are also known as “build machines”, so if you’re going to build on CentOS for example, you would setup a CentOS linux system, or virtual machine and run the Jenkins java process on that system. If you’re going to run some Microsoft Windows 7 builds, you would install a Jenkins agent process on the Windows 7 machine. The same goes for other Operating Systems. Any system that you can install a Java JDK/JRE on, can be a Jenkins server and agent machine. A Jenkins server can also perform both roles. It can be a server and a build agent to perform builds. I would not recommend this, but in certain small environments, it could be an option. If you’re setting up a small Jenkins test environment to Proof of Concept (POC) Jenkins, this would be a good testing configuration.

Installing Jenkins is very easy:

    Install the Java JDK/JRE on the operating system you want to use as your server. I like Linux servers better than others, but you can install on any OS you feel most comfortable with. Find and download the JDK from the Oracle Java Downloads page and install.
    Next, go to the Jenkins website and download the latest Jenkins download for your Operation System. If you’re upgrading an existing Jenkins server, you can simply download the WAR file, copy to the proper directory and restart your Jenkins server.

Let’s assume you installed your Jenkins server on Windows 7 and we will also use this system as a “build agent”. The Jenkins UI will use the server name “master” to refer to itself.

One a Windows 7 machine, open a command prompt:

command-prompt

I suggest creating  “C:\Java” and “C:\Jenkins” directories on your Windows system for this setup. When you decide to create a Production environment, remember to have enough CPUs, memory, disk space etc. configured to support the environment you’re building.

At this point, under your “Downloads” folder, you should have the Java SE/JDK download for your operation system and also the Jenkins installation ZIP archive.

Execute the Java installation executable (i.e jdk-7u79-windows-x64.exe) and choose your C:\Java directory as your installation directory. You could use the default installation directory, but I prefer to keep all my installed JDKs under my C:\Java folder. If you installed the “jdk-7u79-windows-x64.exe” for example, the “C:\Java\jdk1.7.0_79” would exist. This will be your JAVA_HOME for Jenkins. More about this below.

Next, unzip/extract your Jenkins zip file (i.e jenkins-1.635.zip) in your Downloads folder to your C:\Jenkins folder. You will now have a “jenkins.msi” and “setup.exe” file. Execute “setup.exe” and you will see a popup window similar to this:

jenkins-prompt1

Click Next and the following window will appear:

jenkins-prompt2

In this window, Change the directory to “C:\Jenkins” and click Next:

jenkins-prompt3

Click “Install” to complete the installation. You may see a few more windows popup as the installation continues. Just answer the popup windows to follow thru the rest of the installation. Once you see the following screen, clock “Finish” to complete the installation:

jenkins-prompt4

After you click “Finish”, you will see the Jenkins UI open in your browser. Congratulations! You just installed the Jenkins server on your computer.

There’s a whole lot of things you can do with Jenkins. The website you downloaded the Jenkins installation has plenty of documentation and that’s a great reference to use when you need more information. If you continue on to our next section, “Jenkins Terminology” we will explain what you need to know and how to create your very first job. You will love Jenkins!
