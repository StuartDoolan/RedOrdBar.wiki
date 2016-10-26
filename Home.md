26/10/2016
Across last week have spent shocking amount of time on translating these m files. Received code off matt to import data which i struggled with. Have since managed to get files mostly to work, some numbers are a little suspect and definitely need to update the comments which are currently mostly copy pasted. Will also change some scripts to functions, or possibly just have them all in one giant file. Should discuss with matt today hopefully!

14/10/2016
have tried numpy.genfromtxt, numpy.loadtxt, numpy.fromregex, open(file, r) then various for/while loops stripping comments, header and reading in data. Cannot manage to separate the useful date into something i can actually play with. think the file opened in python collapses the 10 main variable into 3 layered columns for some reason, causing all sorts of havoc. May be easier to change data type in matlab before sending over (except i don't have matlab on my computer...). 
have sketch program which i'm fairly confident would work if i could get the file in a form i can handle

13/10/2016
spent about 4hours trying a million different ways of importing the efile to my script, failed completely and utterly... 
 
08/10/2016
This is infuriating. Need to run matlab on desktop and python on mac as can't install anything on the desktop. Since i cant install either git desktop or git bash i cant update fork to sync with matt's master so will try to sync on mac and hopefully that will work, great start. 
That was a fun way to spend an hour! did work so should remain synced with matt's master copy from now on

[[First issue with the actual code: had trouble running barycentre_earth. Inputting tGPS was a pain, seems to take a singe value and then shift units with .s and .ns which are then used in the function, however my base matlab doesn't do anything by putting .ns. Ugly work around by replacing each instance of tgps(1)=tGPS.s with just tGPS
and every tips(2)= tGPS.ns with tGPS*10^-19. I might be inputting tGPS wrong but can't find a way of checking what an input to a function should 'look' like, so workaround for now

Issues with get_barycentre. Have main variable 'source' and others 'source.alpha' & 'source. delta'. Causes mismatches in size as source is 2x1, so when equating baryinput stuff with source.alpha etc later things got messy. Fix by capitalising the input Source, or other way around.]]

Just found what struct dot notation is. cool. all above is my mess up.

Actually worth mentioning!!!!: tGPS from barycentre_earth and get_barycentre are not interchangeable, earth one is a structure, other is vector (normally with tonne of entries) which causes issues with script. to run all in one script need to be wary of name. (No it isn't, i'm an idiot... but at least i got it running! literally none of the things i said mattered..)

I didn't realise that get_barycentre ran each of the m files so spent far too long writing a script to run each function. Good way of learning whats happening accidentally! 

So today i effectively worked through each line of each of the matlab functions and now have a decent idea of whats going on. made half a start on translating init_barycentre to python but not enough to add to the file, will do so tomorrow 


05/10/2016
Signed up to github. downloaded and installed desktop version thing and ran through tutorial on each. forked RedOrdBar and played around with the files in python (Enthought- Canopy). Can't get Matlab on mac as poor and not free for student... so left matlab things until i can have both set up


29th and 30/9/2016
Read through each of the papers linked to by matt
- To get an overview of the kind of gravitational wave search that 
this project will be working towards you can read this paper 
http://journals.aps.org/prd/abstract/10.1103/PhysRevD.79.022001.
- For some background on the cause of the Doppler modulation of signals 
(caused via a time-varying time delay in the calculation of the signal 
phase) you can look at Section 2.5 of http://arxiv.org/abs/astro-ph/0607664.
- For the reduced order modelling stuff that I mentioned you can look 
at this paper 
http://journals.aps.org/prx/abstract/10.1103/PhysRevX.4.031006
-related to this you can also have a look at the wikipedia entry for the 
Gram-Schmidt algorithm 
https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process, which is one 
of the main parts of the algorithm that we use
Downloaded Enthought Canopy, comes with numpy etc so capable of running everything i need, ran through a couple of simple tutorials to get a feel for it.