Welcome to the Q.R.M wiki!

# Main QRM components

![](https://github.com/final-israel/qrm/blob/docs/docs/main_qrm_diagram.png)

## Clients-side
1. QRM client - get in resource queue, check resource queue status, leave resource queue, or release the resource. 
2. QRM Management client - add a new resource, remove a resource from the server. 

## Server-side
1. Management - talks with the "QRM Management client".
2. Communication (qrm-server) - talks with the "QRM client"
3. Redis DB - A shared database between the Communication and Management servers
