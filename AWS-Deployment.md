Previous local deployments are not useful for the cloud deployment. To achieve the goal of measure the power consumption of different servers for the monolythic and the edge architecture, a service which starts the measurment with an http request is developed. 

The service must be launched using cargo to launch the project in push_to_edges>powertop_manager folder. 

It's very easy to use it via powershell scripts as lauch_cloud_edge_edge.ps1. Just changes both ip's from central server and edge server and a csv with the data of power consumption will be saved in each one.
