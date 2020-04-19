## Introduction

vizER is an interactive web application developed with [Shiny R package](https://shiny.rstudio.com/). In order to make it available on the Internet, any Shiny development needs to be deployed through a web server.

On the other hand, as all Shiny apps contain R code, they also need to be deployed in specific web servers able to understand R language such as [Shiny Server](https://rstudio.com/products/shiny/shiny-server/) or [RStudio Server](https://rstudio.com/products/rstudio/#rstudio-server).

In this particular case, as we were interested in publishing vizER on a pre-defined URL, we chose the RStudio Server as the most suitable option for that purpose. However, the Open Source Edition of RStudio Server revealed a potential drawback: the usage of vizER was only possible for one single user at a time. For that reason, because we need Enterprise features but stay open source, we decided to use [ShinyProxy](https://www.shinyproxy.io/).

In this tutorial, we will, therefore, show how to deploy vizER in Apache Server by making use of ShinyProxy.

## Dependencies

* Java 8 or higher
* Docker
* ShinyProxy

## Configuration
