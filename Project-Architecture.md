A web-application project used to visualize and build rankings. 

# RANKit

RANKit has a Python3 backend, following the Model-View-Controller (MVC) pattern.

![](https://preview.ibb.co/dtK4wG/Screen_Shot_2017_10_10_at_2_19_42_PM.png)

_A high level UML diagram for RANKit._

The View portion of our tool consists of the Java Scrip frontend, responsible for visualizing rankings and incorporating user given data (such as pairwise comparisons for the Explore Tool). 

The Control, written in Python3, enables communication between our frontend and our backend. It is responsible for allowing user access to all tool (Explore and Build), as well as informing Build of new pairwise rankings computed by the user. 

RankToolFactory establishes a level of abstraction between our tools and user preferences, such that, further expansion of tool (such as the Explain Tool), can be added without much change to the existing code. Therefore, the job of the RankToolFactory is to return the appropriate tool that the user requests, giving responsibility of the RankTool interface to call the same functions that vary in behavior.

## Build Tool

The machine learning component of RANKit. Learns from object comparison results provided by the user. In the future, work can be expanded to ranking by attribute, and ranking by multiple attributes. 

![](https://preview.ibb.co/n5WbbG/Screen_Shot_2017_10_10_at_2_17_53_PM.png)

_A high level UML diagram of the Build Tool_

The Listener class is an abstraction provided by the RankToolFactory. It establishes communication between the Controller portion and the specific tool itself. There are two main functions of this abstraction tool: listening to incoming calls from the controller, and sending processed rankings up to the controller.

There are three main components of a RankingAlgorithm tool: datasets, parsing of user given seeds, and the algorithm itself. The seed data received from the user, as is explained in [Data Format](https://github.com/RankerToolWebsite/myRanker/wiki/Data-Format), might not always be complete to compute analysis on. Therefore, there exists a connection with the Data portion, which is responsible for holding all information on objects (and the values of each attribute). The Ranker class would be responsible for merging the seed received from the user, and connecting it to the more vast information Data class possesses. 

The algorithm itself is responsible for establishing a ranking from the available data (both the Data class and user seed). 