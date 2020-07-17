## Building and running the distro for the first time:

> Make sure you have the prerequisites listed in the [README.md](https://github.com/Open-GP/opengp-distro/blob/master/README.md#developer-setup) then:

<br/>

#### 1. Build the distro

> Clone opengp-distro

``` shell script
git clone git@github.com:Open-GP/opengp-distro.git
```
<br/>

> Extract the Apache Maven archive from your installation of maven, and add the bin directory to the PATH (in the ```.zshrc``` or ```.bash_profile```)

<br/>

> Check to see if the openMRS SDK works

``` shell script
mvn openmrs-sdk:help
```
<br/>

> Update the Maven global settings file located in `````~/.m2/settings.xml````` by adding the server tag below. Replace ```#{github_username}``` with your github username and ```#{PersonalAccessToken}``` with your access token (access tokens can be generated [here](https://github.com/settings/tokens)).

``` shell script
<server> 
    <id>github</id> 
    <username>#{github_username}</username> 
    <password>#{PersonalAccessToken}</password> 
</server>
```

<br/>

> Download the modules required by the distro from inside the opengp-distro dir:
``` shell script
mvn openmrs-sdk:build-distro -Ddir=docker
```
<br/>

> Build the docker image from inside opengp-distro/docker:
``` shell script
docker build web -t opengp:local
```
<br/>

#### 2. Run the distro

> Run the docker instances containing the image for the distro:
``` shell script
docker-compose up -d
```
<br/>

> Check the logs to see the database setup and migrations
``` shell script
docker-compose logs -f
```
<br/>

> Visit ```localhost:8080/openmrs```

<br/>

> Log in with the required credentials and choose Outpatient Clinic as your location.

<br/>

#### 3. Deploy the distro

> Increase the `version` number in openmrs-distro.properties file

> Commit the changes with a description of the new functionality being added

> Push the changes

> Visit the new deployed page at `http://demo.opengp.org/openmrs/login.htm` - it may take time for the new instance to be available (~10 mins).

## Postman URL examples

#### GET requests

> Get a patient using a 10 digit NHS ID
``` shell script
http://localhost:8080/openmrs/ms/gpconnect/gpconnectServlet/Patient?identifier=https://fhir.nhs.uk/Id/nhs-number|${NHSID} 
```
<br/>

> Get a patient using a patient ID
``` shell script
http://localhost:8080/openmrs/ms/gpconnect/gpconnectServlet/Patient/${ID} 
```
<br/>

#### POST requests

> Register a new patient
``` shell script
http://localhost:8080/openmrs/ms/gpconnect/gpconnectServlet/Patient/$gpc.registerpatient
```
