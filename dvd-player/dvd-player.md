### DVD Player

As is the case with many DVD players sold commercially, the one sitting in our living room was region locked. For the most part this is not a problem, as these days so
much of our consumption of films was centred around streaming services. But when we wanted to watch an old series only released on DVD, we needed another option.

For a few months this option came in the form of a region unlocked DVD player that we found in a local department store for about as cheep as they come in my area,
which worked well enough. Recently however, the DVD player stopped working completely, and so we need another option yet again. Throughout this time, we had an old
Lenovo Windows 7 professional desktop machine that remained mostly unused, which included an internal DVD drive. So I decided that I would turn this machine into our
new multi-region DVD player.

The first step I took was to ensure that all the data on the internal hard-drive was preserved, particularly photos of important family events that were not stored
anywhere else. I had set up a basic local network share using a 2TB USB stick plugged directly into my router months ago, and I had thought that this would be a good
location to store the files on the internal hard-drive before wiping it. However due to our home internet connection, the files took all afternoon and all night to copy
not even half of the 138GB worth of files from the hard-drive to the network share. When I came back to the machine this morning, it appeared as though the copying had
stalled since there was no progress made after 30 minutes of first looking at the progress, and waiting and monitoring, for anything further.

So I decided I would try a different approach (one which I should have gone with from the start), which was to remove the internal hard-drive and replace it with
one that I had acquired through a former school device destined for land-fill. This way, the data from the original drive would remain, and I would be able to install
LibreElec, a minimal linux based operating system that only runs Kodi (with some additional settings), the media centre application so the system acts as a DVD player.

Now that I had a plan for the operating system and storage of the device, I needed to work out how I would transmit audio and video from the machine to our TV and sound
system. This machine was originally set up with a VGA display for video and a 3.5mm cable connected to two external speakers. However, the TV and audio system was much
newer, meaning I needed to convert the VGA into a HDMI connection into the TV, where I also hoped to transmit audio through that.

I had found a HDMI to VGA converter (the order matters as I found out later), and planned to plug the VGA cable into the desktop, and the HDMI converter into the TV.
This however, resulted in no video output, so I had to go back to the drawing board for how I would display video. After doing some research I realised that what I
needed was a more expensive and technically complicated VGA to HDMI converter, which could actually transmit video from a VGA source to a HDMI target, unlike my current
setup. However, I wanted to get this up and running as soon as I could so I needed to think of another option.

My next idea was to make use of an Nvidia Gt-210 graphics card that I had installed into my Dell Inspiron (Minecraft server) machine, as I knew this card had a HDMI output, and was also currently used in a machine of a similar time period. Once I had installed the card into the new DVD player, I realised that the case slightly covered
the HDMI port on the back, and therefore could not get a cable into the port without modifying the case, which I wanted to avoid desperately. But in the process of
installing the card I realised that there was an internal display port on the board of the machine which I could attempt to use.

So after retrieving my Display Port to HDMI cable from my gaming PC and swapping it to a pure HDMI cable, I plugged the cable into the DVD player and into the TV. And
to my surprise the machine did correctly display video to the TV. I booted into my live NixOS test environment and saw the picture displayed clearly on my Sony TV.

However, my next problem was audio, and despite having a Display Port to HDMI connection, I still did not have any audio output through the system. I searched
throughout my home and found no sign of any 3.5mm audio cables that could run from the DVD player into the TV itself. But, after only a few minutes of searching I came
across a 3.5mm to AUX cable. I was unsure at first if I could make use of it, as my TV had no dedicated AUX ports. But as it turns out, my surround sound system did.

So after routing the cable between the PC and the sound system I turned the machine back on and changed the source of the sound system, before opening a YouTube
video and testing the sound. Which came through the sound system perfectly, much to my surprise which spurred hope that this system might just work.

Throughout this process I had been using a wired keyboard and mouse to control and test this setup, which I knew was not ideal to control a DVD player, and set about
changing that. I installed LibreElec onto the system and figured I could make use of an old wireless keyboard and mouse system that came with a previous TV setup
in order to control the machine. So I found a USB, dual WIFI and Bluetooth transmitter, plugged it into the back of the machine, and went into the Bluetooth settings,
in hope that somehow it would pick up this 10 year old device. As it turns out it did, and after a few failed attempts the keyboard connected and was able to control
the system just the same as the wired peripherals had. 

Now the final test was playing a DVD, which, after placing it into the DVD drive of the machine, and selecting the disk on Kodi, played with audio and video with no
problems with either one, surpassing my expectations.

Now the machine sits in the TV cabinet, and I write this, content in the fact that I was able to both preserve this piece of computing hardware, and solve a
problem for my family.

26.12.26 - 03:35 PM AEST
