Welcome to the top-show wiki!

# What is it
top-show.py is script that will show you the top running tasks on a Windows machine.
I created it so that when I am at work, I can monitor what my kids are doing when they should be working on homework on their computers.

# How to use it

## On Local Windows Machine
1. Open a command prompt
2. This command shows the processes but all on one line (run it to see) \
`typeperf "\Process(*)\% Processor Time" -sc 1`
3. Pipe that into the top-show script to see the top cpu using processes (right now it is hardwired to show the top 30) \
`typeperf "\Process(*)\% Processor Time" -sc 1 | python.exe "C:\mybin\top.py"`

## Using ssh
1. ssh must be configured to be able to log into REMOTE_MACHINE without a password for this example.
2. Make a `tasks.sh` file on the target machine containing this: \
`typeperf "\Process(*)\% Processor Time" -sc 1`
3. Make tasks.sh executable.
4. Run it on your local machine to see the top processes on REMOTE_MACHINE, like this: \
`ssh myUsername@REMOTE_MACHINE ./tasks.sh | python.exe "C:\mybin\top.py"`

## Via a Double Hop
1. This lets you ssh into a machine that ssh's into another.  For a scenario where you are at work, but have a gateway ssh machine at home, and want to monitor a kids machine in the same home, where the kids machine's ssh cannot be accessed from the Internet.
2. Make it so you can passwordless ssh to the gateway, and passwordless from the gateway to the kids machine.
3. Put the tasks.sh command on the kids machine.
4. Run it like this from your work machine \
`ssh myHomeUserName@MyHomeGatewayMachine ssh myUsernameOnKidsMachine@MyKidsMachineAsSeenFromHome ./tasks.sh | python.exe "C:\mybin\top.py"`

## Continuous Monitoring
1. I am using cygwin, but I bet this works with Linux on Windows.
2. I put the ssh command that runs python as shown above into a bat file, called something like `kid1.sh`.
3. Then I do this to run it once every 1 minute (60 seconds) - I run this in a bash shell: \
`while true ; do cls ; date ; ./kid1.sh ; sleep 60 ; done`