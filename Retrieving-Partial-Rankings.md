## Retrieving Partial Rankings
Originally, the backend of the Explore tool was only accessible through a POST request. This led to a major problem where, upon refreshing a page, users lost their desired ranking. Ultimately, users should be able to re-access their computed scores even after some time. Therefore, the backend was refactored to manipulate the url to access the rankings using a GET request. Such that, by accessing the specific URL the user can go back to their previous ranking in the Explore tool at anytime.

The Explore tool URL is in the form of “<number_of_pair> = <high_pair> > <low_pair> &”

An example URL is /explore/states/0=Arizona>Colorado&1=Florida>Arizona&

In such an example, Arizona was ranked higher than Colorado, with another pair where Florida is greater than Arizona. Parsing the url is a regular expression: 
\d+=([\w\s'-:!\.,()]*[\>]{1}[\w\s'-:!\.,()]*)&

The regular expression matches and extracts pairs within a “number= … &” formulation. Because of such a parsing, an item name within a dataset cannot have the following symbols: = & >. However symbols such as - : ! . , ( ) are allowed.

