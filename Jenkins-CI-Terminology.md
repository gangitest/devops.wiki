

As you continue on and read more about the Jenkins Continuous Integration Server, you will see certain terms used over and over. Below are the more common Jenkins terms you should know:

    server – The Server is what serves the Jenkins UI  to your favorite web browser and manages all the configuration settings and jobs.

    client/agent/slave – The “client” (aka agent or slave) is the build machine that can be use for your software builds.

    executor – An executor is the number of processes an “agent” machine can run concurrently. If an agent has 4 executors, it can run 4 separate builds (jobs) at the same time.

    master – This refers to the Jenkins server host. If you are using your Jenkins server as an agent, you may not see this because you only have one system being used for both. Once you configure additional agents, your agents will have hostnames assigned to them and the “master” will be your server. You typically don’t run jobs on your master when you have dedicated build machines (agents). I will run small quick jobs that don’t require a lot of processing power on my master and other jobs that I may need access to files/dirs/resources on the Jenkins server machine. Other than that, you should run all builds on your dedicated build machines (agents).

    job – A job is something you create in Jenkins that performs some action or set of actions. For example a job could check out source code from a source code repository (i.e GIT), then compile source files into binary files, run tests, package these up, maybe deploy to some environment etc. Jobs can be simple and small or large and complex. It all depends on what the job needs to do.

    plugins – Almost everything Jenkins does, from connecting to source code repositories, compiling code, generating reports to deploying artifacts, get processed by plugins. There’s a Subversion plugin that knows how to operate with Subversion servers and repositories, a Git plugin for Git servers, Artifactory, Maven, Ant, Junit and the list goes on. There are hundreds of Jenkins plugins to choose from. As you get to know Jenkins and create jobs, you’ll start realizing you’re doing the same steps for multiple jobs and realize there must be a plugin for this and chances are, you’re correct. Any pain points or processes people do over and over, chances are there are plugins available to make these much easier and idiot proof. I like idiot proof!

Things to think about

Do not put too many executors on each build agent. There is a point where too many processes running on one agent at the same time, will impact build performance and your builds will take too much time to complete. This is a balancing act so start out with 2 or 4 per agent and adjust per your environment. I basically like to use 1-2 executors on a Windows agent and 4 executors on Linux and MacOS/OSX agents. Sometimes I may just allocate 1 executor for a Windows machine depending on how resource heavy the software builds are.
