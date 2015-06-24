# Usage

testing for presence in arma is done by running the following SQF line: 

    hint ("a32s" callExtension "version");

or

    hint ("a32s" callExtension "s:version");

to retrieve API version use

    hint ("a32s" callExtension "s:APIVersion");

Both these bits of information are displayed at the top of the screen when launching the debugconsole.

To create a new stream socket call the extension with the following parameter:

    s:tcp:new:socketName

To send data use: 

    s:tcp:send:socketName:hello world

To recieve data use:

    s:tcp:recv:socketName

each of the above calls should return a ticket number. use
 
    r:ticketNumber

to retrieve the result.

to attempt to gracefully shutdown a socket use:

    s:tcp:close:socketName

(this will close the socket forcefully if it fails to go quietly)