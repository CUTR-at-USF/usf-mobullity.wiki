# MoBullity

## Setting up the Server:
1) OTP Standalone Server using usf-mobullity branch mobullityrebase:<br>
-> Note: Need to build graph in eclipse and make sure graph.obj file and graph.properties file in appropriate place<br>
	-> Open command prompt<br>
	-> Navigate to usf-mobullity folder<br>
	-> Use command "mvn clean package"<br>
		-> This creates an otp.jar file in a test folder that is used to run the server<br>
	-> Run server with command "java -jar target/otp.jar -p port --server"<br>
		-> Use port 8080 or 8181 depending on what is open<br>
<br>
2) Geocoder Server using usf-mobullity branch usf-GTFSrt<br>
	-> Start server with Apache Tomcat 7.0 on port 80<br>
	-> Use eclipse to export otp-geocoder.war file <br>
		-> Also use otp-leaflet-client.war and otp-rest-servlet.war but not necessary<br>
	-> Upload war file(s) into Tomcat manager<br>

## Modified Files from original OTP in mobullityrebase branch:
1) Config.js<br>
	-> src/client/js/otp/config.js<br>
	-> contains many settings for the leaflet client of the server<br>
2) Style.css<br>
	-> src/client/style.css<br>
	-> used for styling the looks of the leaflet client<br>
3) Map.js<br>
	-> src/client/js/otp/core/Map.js<br>
	-> added current location capabilities<br>
4) MultimodalPlannerModule.js<br>
	-> src/client/js/otp/modules/multimodal/MultimodalPlannerModule.js<br>
	-> editing of different modules such as the Trip options module<br>
	-> initializes BusPositionsLayer and StopsLayer<br>
5) PlannerModule.js<br>
	-> src/client/js/otp/modules/planner/PlannerModule.js<br>
	-> add welcome pop up and different color path legs for HART and Bull Runner<br>
6) TripOptionsWidget.js<br>
	-> src/client/js/otp/widgets/tripoptions/TripOptionsWidget.js<br>
	->changes to the looks of the trip options widget<br>
7) StopsLayer.js<br>
	-> src/client/js/otp/layers/StopsLayer.js<br>
	-> modified to work with both HART bus stops and Bull Runner bus stops<br>
	-> modified to work with rebase and new api call stopsinradias<br>
8) TransitIndex.js<br>
	-> src/client/js/otp/core/TransitIndex.js<br>
	-> added functions for making api calls and edited existing functions that were messed 	up in the rebase<br>
9) Webapp.js<br>
	-> src/client/js/otp/core/Webapp.js<br>
	-> used to edit the looks of all the modules and how they act<br>
<br>
## Added Files into mobullityrebase branch:
1) GtfsRealtimeHttpVehiclePositionSource.java<br>
	-> src/main/java/org/opentripplanner/updater/vehiclepositions/<br>
	GtfsRealtimeHttpVehiclePositionSource.java<br>
	-> parses the vehicle positions at http site<br>
2) PollingVehiclePositionsUpdater.java<br>
 	-> src/main/java/org/opentripplanner/updater/vehiclepositions/
	PollingVehiclePositionsUpdater.java<br>
	-> constantly calls the parser and sorts the vehicle position data<br>
3) Vehicle.java<br>
	-> src/main/java/org/opentripplanner/updater/vehiclepositions/Vehicle.java<br>
	-> defines a vehicle<br>
4) VehiclePositionSource.java<br>
	-> src/main/java/org/opentripplanner/updater/vehiclepositions/
	VehiclePositionSource.java<br>
	-> decodes the http site and returns a list of vehicles<br>
5) VehiclePositions.java<br>
	-> src/main/java/org/opentripplanner/api/resource/VehiclePosition.java<br>
	-> turns the list of vehicles from the polling into an api that can be called from the client<br>
6) VehiclePositionsList.java<br>
	-> src/main/java/org/opentripplanner/api/resource/
	VehiclePositiosnList.java<br>
	-> defines a vehicle position list as an xml element<br>
7) BusPositionsLayer.js<br>
	-> src/main/java/org/otp/layers/BusPositionsLayer.js<br>
	-> calls the Vehicle Position api to display vehicle positions on the map<br>
	-> displays the Bull Runner Routes on the map<br>
8) HartStopsLayer.js<br>
	-> src/main/java/org/otp/layers/HartStopsLayer.js<br>
	-> should display only HART stops on the map<br>
	-> currently interferes with StopsLayer because they make the same api call...<br>
9) Images<br>
	-> Added images for vehicle positions and current positions and bus stops<br>
	-> src/cliet/images<br>

## Modified Files from original OTP in usf-GTFSrt branch:
1) application-context.xml<br>
	-> otp-geocoder/src/main/resources/org/opentripplanner/geocoder/
	application-context.xml<br>
	-> contains the list of buildings at USF and other popular buildings in the area<br>

## Added Files into usf-GTFSrt branch: 
1) AlternatingGeocoderModified.java<br>
	->otp-geocoder/src/main/java/org/opentripplanner/geocoder


# Steps to Install/Provision Servers w/ Chef:

Install the following software manually:
1) Java 1.8 64bit
2) Tomcat 64bit service installer
3) http://nssm.cc (the non-sucking service manager) (OTP, GTFS)
4) Chef-client 

Install NSSM for OTP,GTFS:
* Download package from website, extract win64\nssm.exe to desktop and in command prompt run:

```
nssm install mobullityotp java -jar c:\otpfiles\otp.jar -g c:\otpfiles -s --port 80
nssm set mobullityotp AppDirectory c:\otpfiles # for startup dir

nssm install mobullitygtfs java -jar c:\bullrunner-gtfs-realtime-generator\target\cutr-gtfs-realtime-generator-0.9.0-SNAPSHOT.jar --tripUpdatesUrl=http://localhost:8088/trip-updates --vehiclePositionsUrl=http://localhost:8088/vehicle-positions
```
"Service "mobullitygtfs" installed successfully!"

Individual settings can be set via commandline:
```
nssm set mobullitygtfs AppDirectory c:\bullrunner-gtfs-realtime-generator
```
"Set parameter "AppDirectory" for service "mobullitygtfs"."
                     

Setup Chef client and node:
1) knife client create
2) knife node create

Add chef permission for client:
(on manage.chef.io or knife download/upload /acls/nodes)

* chef-client -c c:\chef-repo\.chef\knife.rb -N mobullity2
* copy new .rb config to c:\chef\client.rb for chef-windows-service to find

NOTE: Chef stores cookbook files @ Amazon S3 (knife cookbook show otp 1.0.4)
Also, you may need to install the knife 'spork' plugin (used by development build hooks)
