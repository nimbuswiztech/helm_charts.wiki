

![helm3](https://user-images.githubusercontent.com/29688323/113850082-b8ca3100-97b7-11eb-98d6-f4afdb7ce7b8.JPG)

**Helm client**

The Helm Client is a command-line client for end users. The client is responsible for the following:

* Local chart development
*  Managing repositories
*  Managing releases
*  Interfacing with the Helm library
     1. Sending charts to be installed
     2. Requesting upgrading or uninstalling of existing releases

**Charts**

Helm uses a packaging format called charts. A chart is a collection of files that describe a related set of Kubernetes resources. A single chart might be used to deploy something simple, like a memcached pod, or something complex, like a full web app stack with HTTP servers, databases, caches, and so on.

**Helm Repositories**

This is the place where we will store all charts with some output format like tar, zip or etc. then we can distribute or share across multiple people or Teams.

**Helm Releases** 

In simple words releases are running instance of Helm charts which will have versions, by which we can update or rollback entire application easily 

## Work Flow

![helm4](https://user-images.githubusercontent.com/29688323/113850075-b7006d80-97b7-11eb-9a2d-59b1a888e198.JPG)


![helm5](https://user-images.githubusercontent.com/29688323/113855278-7c99cf00-97bd-11eb-9a76-c822e34d5138.JPG)

