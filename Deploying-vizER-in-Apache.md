## Introduction

vizER is an interactive web application developed using [Shiny R package](https://shiny.rstudio.com/). In order to make it available on the Internet, Shiny developments need to be deployed on a web server.

On the other hand, as all Shiny apps contain R code, they also need to be deployed on a specific web server able to understand R language such as [Shiny Server](https://rstudio.com/products/shiny/shiny-server/) and [RStudio Server](https://rstudio.com/products/rstudio/#rstudio-server).

In this particular case, as we were interested in publishing vizER on a pre-defined URL, we chose the RStudio Server as the most suitable option for that purpose. However, the Open Source Edition of RStudio Server revealed a potential drawback: the usage of vizER was only possible for one single user at a time. For that reason, because we need enterprise features but stay open source, we decided to use [ShinyProxy](https://www.shinyproxy.io/).

In this tutorial, we will, therefore, show how to deploy vizER on an Apache Server by making use of ShinyProxy.

## Operating System

All configurations detailed in this tutorial have been tested on a CentOS 7 machine.

## Dependencies

* Java 8 or higher
* Docker. We need to install Docker because ShinyProxy requires it.
  * To install Docker on [Linux](https://docs.docker.com/engine/install/ubuntu/).
  * To install Docker on [Mac OS](https://docs.docker.com/docker-for-mac/install/).
  * To install Docker on [Windows](https://docs.docker.com/docker-for-windows/install/).
* ShinyProxy
  * ShinyProxy can be downloaded [here](https://www.shinyproxy.io/downloads/).
  * Once it has been downloaded, ShinyProxy can be installed on a CentOS7 machine as follows:

```s
sudo yum install shinyproxy_2.3.0_x86_64.rpm
```

## Configuration

ShinyProxy needs to connect to the Docker daemon to spin up the containers for the Shiny apps. By default, ShinyProxy will do so on port 2375 of the docker host. In order to allow for connections on port 2375, the docker startup options need to be edited.

So, first, we have to edit the Docker configuration file:

```s
sudo systemctl edit docker
```

Secondly, we add the following lines at the end of the file:

```s
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H unix:// -D -H tcp://127.0.0.1:2375
```

Finally, we restart the Docker service:

```s
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## Generating a Dockerfile

Docker images are built from instructions detailed within a Dockerfile. In this case, our [Dockerfile](https://github.com/SoniaRuiz/vizER/blob/master/Dockerfile) will contain a collection of instructions representing the following elements:
* A pre-existing Docker image that contains the installation of R within a particular operating system.
* The installation of all R packages that are dependencies of Shiny R package.
* The folder that contains all files of our Shiny app vizER.
