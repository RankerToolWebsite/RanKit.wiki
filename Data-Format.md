## Build Tool

Two CSV description files are used: one for loading data to the Explore Tool and another for sending user preferences from the web client to the Build Tool. 

It is important not to expose more information than is necessary for analysis. In the context of ranking by object, it is assumed that the user has some previous knowledge or intuitions about whole objects, not attributes that come to define them. Therefore, the file that is sent from the server to the web page consists only of object identifications (such as their name).  

However, when looking at data gathered from the user, it is important to know three things: the two objects being compared, and the preferences of one over the other. A ranking of **1** indicates a preference of OBJECT_ONE over OBJECT_TWO, and a ranking of **-1** indicates a preference of OBJECT_TWO over OBJECT_ONE. 

![](https://preview.ibb.co/bShrbG/Screen_Shot_2017_10_11_at_9_23_40_PM.png)
