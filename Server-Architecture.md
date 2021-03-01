# Server Architecture 

This is an overview of the goals of the Cosmic Verge server deployment model. The architecture is designed for a single PostgreSQL database cluster to handle reliable, ACID-compliant transactional storage for certain types of data that is deemed mission-critical. The design of the architecture is aimed around taking advantage of PostgreSQL for what it excels at and using alternative mechanisms for synchronizing data that changes very frequently -- namely the navigational information for pilots in space.

## Container Roles

All deployed containers will be based on the same Docker image. The `cosmicverge-server` executable will be able to launch itself into any of these modes.

### API Container

The API Container exposes the public API for the game. Currently, this means exposing a WebSocket API, but eventually, it will be replaced with WebRTC. This layer will act as a proxy layer for System containers, meaning that game clients will never need to reconnect to other endpoints while navigating around the universe. Instead, when a client needs to do a System-related task, such as navigating to a planet, the API layer will look up the correct System server and issue the API call to that server directly.

The API containers will also receive SpaceUpdate messages as each System container finishes its ticks. For each notification it receives, it will forward messages to the appropriate connected clients.

### System Container

The System Container is in charge of keeping track of data that is necessary to process update ticks. This information includes:

* The location/physics information of a Pilot within a System.
* What pilots are connected to the system (the API layer needs to inform the backend about connections and disconnections)

The System Container will interface with the Cluster Control to determine its peers and whether it is a leader or a replica. If it is told it is a leader but doesn't have any data, it will slow-load data from "safe storage".

As system updates are processed, a background task will load from "safe storage" to ensure we can recover in a disaster recovery scenario.

Safe Storage can be anything that is considered reliable and backed up offsite. E.g., our Postgres cluster should be backed up that way, but an S3-like object storage layer would also be acceptable.

### Cluster Control Container

The Cluster Control Container is in charge of keeping track of all online System Containers, launching and shutting down containers as needed, and determining leadership for each Container. This service will be in charge of ensuring that System Containers are placed on unique hardware.

The Cluster Control will also provide an internal API (not exposed over the public internet) that can be connected to for remote administration including:

* Viewing cluster status
* Updating scaling configurations
* Deploying new software versions
* Controlling maintenance mode

The Cluster Control containers will use a leader election mechanism to ensure only one of the containers is updating the cluster at any given time.

## Virtual Machine Images

This architecture will manage Docker directly, and as such the images that are launched for this cluster can be very lightweight. The only software needed to be bundled is Docker and any other required utilities such as ntpd to ensure proper server functionality.

The VMs should on-startup launch a Cluster Control container. Once it joins the cluster, Cluster Control will begin launching whatever containers it decides should live on that VM.