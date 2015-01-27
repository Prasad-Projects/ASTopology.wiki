## What does this project aim to do?
The objective is to create timelapse of AS-level topology graphs using the BGP data archived by Route Views Project of University of Oregon. Such timelapses can be used as a visualization aid to understand the dynamic nature of the
Internet topology over a period of time.
An AS-level topology estimate can be derived from BGP routing tables. Each entry in a BGP routing table shows AS connectivity information. ASPATH attribute implicitly lists AS connectivity information between adjacent ASes mentioned in ASPATH.

## Graph generation
We generate the AS-level topology graph by using the following BGP path transformations.  
1. Each AS number is treated as a node.  
2. Any two adjacent nodes are connected by an undirected edge.  
A polar plot of AS-topology layout has been made by arranging all the AS nodes in concentric circles. The size of a node is a function of its out-degree. The thickness of an edge is a function of degree of two nodes connected by that edge. The small ISPs are connected in a tree-like topology with the large ISPs. Edges connecting to the access ISP nodes are thin as an indication of their relatively small node degree.

##Milestones achieved
Generation of CAIDA IPv4 AS core plot using only Route Views and Maxmind geoIP database.
Dynamism in CAIDA IPv4 AS plot demonstrated using time lapse of AS plot for the year 2013.
Created a database of ASN to geolocation mapping using WHOIS database.
Proved densification of Ipv4 core.

##Future Work
* Reduce the time lapse generation time. 
* Reduce the granularity of time lapse from 2 hours to 15 minutes.
* Create AS-level path trace for the Internet.
* Interactive visualizations and reports in the form of a web application.  
