## !!!It is possible to break Orba2 by bad artipreset.!!!


quotes:

-----------------

_It's possible to break the Orba 2 beyond the help of Artiphon tech support by hacking presets. I finally got round to sending mine back for replacement yesterday and look forward to catching up with some of the latest discoveries._

_At the time I was messing around with entries like:_

_<SeekerEntry inputLength="Default" inMin="0" inMax="1" outMin="0" outMax="127"_
 _seekerType="Note" eventSource="Modifier 0 0" noteOffset="0"/>_

_and made arandom change to "Modifier 5 5" directly on the device. The result was a boot loop that neither me, Artiphon or @Subskybox could fix._
-------------------

 
**************************************************************************************

I was just looking at this. The first SeekerEntry for lead sounds, eg 1981, is:

<SeekerEntry inputLength="Default" inMin="0" inMax="1" outMin="0" outMax="127"

seekerType="Note" eventSource="Default Note Source" noteOffset="0"/>

For chord sounds, it's:

<SeekerEntry inputLength="Default" inMin="0" inMax="1" outMin="0" outMax="127"
 seekerType="Note" eventSource="Modifier 0 0" noteOffset="0"/>

This seeker seems to define aspects of the basic "play note when you tap" event. They're identical except for the eventSource value in the second line. I just tried editing the "Default Note Source" value from a lead preset into the Berimbau chord preset, on both the PC and the Orba. The result is a regular scale which can be played polyphonically under the "Chord" section on the Orba, but it's only single notes. Dunno whether this has any use but I thought I'd mention it. It might be worth looking into the effect of "Modifier 0 0" and see what other values do.


**************************************************************************************
...oops...tried another random change with "Modifier 5 5" and now I can't start it up; just coloured lights and a reboot loop.
