# Getting started

## Prerequisites
* .NET Core SDK v3.1+
* Visual Studio or Visual Studio Code

## Automated tests
The MLOps.NET solution is automatically tested with unit and integration tests. The integration tests may require specific setup as they will hit the native implementation. Further instructions on how to run them in particular is described below.

To run the automated test suite, build the solution, open the Test explorer and select to run all tests.

### Azure Integration Tests
To run the Azure integration tests you'll need a Docker container running an instance of Azurite.
* [Install Docker Desktop](https://www.docker.com/products/docker-desktop)
* Open up a command prompt and pull down and start the latest Azureite image

`docker run -p 10000:10000 -p 10001:10001 mcr.microsoft.com/azure-storage/azurite`

* Run the integration tests

### SQL Server Integration Tests
To run the SQL Server integration tests you'll need either a local installation of SQL Server or a Docker container running an instance.
The recommended approach is to spin up an SQL Server Docker using the following steps:
* [Install Docker Desktop](https://www.docker.com/products/docker-desktop)
* Open up a command prompt and pull down the latest SQL Server 2019 image

`docker pull mcr.microsoft.com/mssql/server:2019-CU4-ubuntu-16.04`

* Start a container

`docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=MLOps4TheWin!' -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-CU4-ubuntu-16.04`

* Run the integration tests

### AWS Integration Tests
To run the AWS (S3 bucket integration test) you'll need to pull down an start a container image of an S3 bucket emulator.

* [Install Docker Desktop](https://www.docker.com/products/docker-desktop)
* Open a command prompt and run
`docker run -p 9090:9090 -p 9191:9191 -t adobe/s3mock`

* Run the integration tests