Q: May I use my own images?

A: Yes, from design, you are able to upload your own image to k8s, either by your own k8s or use `load_image` feature to upload your own image to kind. So far the limitation is you should use same tag as overwrite of existing images.

Q: May I use my own k8s?

A: Yes, you are able to use your own k8s as infrastructure. 
- From design, we allow you bring your own k8s.
- in project, we use `kubectl` as base command to interact with any k8s based infrastructure.
- however, as we are using operator technologic as prometheus operator and jaeger operator. You'd better to have those operator pre configured at your k8s.
- when you bring your own k8s, you will need to adopt this project with your own k8s information as above.

Q: May I use my own network?

A: Yes, you are able to use your own SUT as fabric network pre deployed.
- From design, we allow you bring your own fabric network.
- in project we use `tape` or `caliper`(in progress) to generate traffic to SUT.
- in general, any traffic generator will need "wallet" and "network routing table"(as peer host name) to send and generate network traffic.
- when you bring your own SUT, you will need to adopt this project with your own SUT information as above.

Q: Why dash board but not some default report by tool as caliper?

A: there are some parts of considering with a dashboard with prometheus.
- Considering performance it's complex and related with many parts. A dashboard or serval dashboards may need to work together to help with performance analysis. A single dashboard or single table of analysis may not show us with full picture.
- Considering blockchain network in most case is distributed , which means we need to check across different physical nodes. In that case, it's hard for single tool/report to show status of all nodes.