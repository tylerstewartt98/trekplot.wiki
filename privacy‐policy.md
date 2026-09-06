# TrekPlot Privacy Policy

**Last updated: September 6, 2026**

TrekPlot is a route and trip planning application published by **STWA NexT**. This Privacy Policy explains what information TrekPlot stores, what information may be transmitted when online features are used, and the choices available to users.

## 1. Information Stored by TrekPlot

TrekPlot allows users to create and manage trip-planning information, including:

* Projects and folders
* Routes, segments, alternatives, rest stops, and map points
* Names, tags, notes, coordinates, and elevation information
* Trip dates, timing, estimated speeds, and daylight calculations
* Locally cached weather forecasts and weather-change comparisons
* Export revision information
* Application preferences and display settings

This information is primarily stored locally within the application storage on the user's device.

TrekPlot 1.0.2 does not provide user accounts or cloud synchronization. STWA NexT does not operate a server that stores users' TrekPlot projects in this version.

Users may import or export workspace files, printable PDF trip plans, GPX files, PNG images, and text directions. Exported files remain under the user's control and the control of any application, device, or service the user chooses for saving or sharing them.

## 2. Device Location and Planned Coordinates

TrekPlot 1.0.2 does not use GPS tracking and does not use the device's location services to determine or record the user's current physical location.

Users manually create, move, import, or edit points on a map. These coordinates represent planned locations and do not necessarily represent the user's current location.

Planned coordinates or map areas may be transmitted to third-party services when needed for a feature selected by the user, as described below. STWA NexT does not receive or store these coordinates on its own server in TrekPlot 1.0.2.

If GPS tracking, cloud synchronization, user accounts, or a TrekPlot-hosted routing service is enabled in a future release, this Privacy Policy will be updated before or when that functionality is released.

## 3. Automatic Water Routing and Passive Water-Layer Loading

TrekPlot can use OpenStreetMap water-boundary data to calculate an automatic route between two user-selected points. When a user explicitly enables automatic routing and requests a route, TrekPlot may send a geographic bounding area derived from the selected start and destination to one or more public Overpass API services. Those services return mapped water features used by TrekPlot's on-device routing engine.

If the user separately enables passive water-layer preloading in Settings, TrekPlot may request water-boundary data for small areas near maps the user views or clicks. This can increase network usage. The downloaded water data is cached locally for a limited period to improve routing performance.

Depending on availability, TrekPlot may contact Overpass services operated at domains including:

* overpass.private.coffee
* overpass-api.de
* maps.mail.ru

These services may receive the requested map area, the device's IP address, request timing, and standard browser or network request information. They operate independently under their own terms and privacy practices.

The automatic routes produced by TrekPlot depend on third-party map data and must be reviewed by the user. They are not a substitute for official navigation information, local knowledge, or safe travel judgment.

## 4. Weather Forecasts

Weather forecasts are optional and are disabled by default until enabled by the user in Settings.

When forecasts are enabled for an open project with trip timing, TrekPlot sends sampled planned-route coordinates and relevant forecast date or time parameters to **Open-Meteo**. Open-Meteo returns forecast conditions used for segment weather, wind-versus-travel indicators, and the trip weather window.

TrekPlot requests forecasts only for the project currently being viewed. Returned forecast information and weather comparison data may be cached locally with that project. STWA NexT does not receive or store these forecast requests on its own server.

Open-Meteo may receive the requested coordinates, forecast parameters, the device's IP address, and standard request information. Open-Meteo operates independently under its own terms and privacy policy: [https://open-meteo.com/](https://open-meteo.com/).

Weather forecasts are estimates and may change. They should not be treated as emergency, marine, aviation, or official safety forecasts.

## 5. Maps, Map Tiles, Elevation, and PDF Map Exports

TrekPlot uses third-party geographic-data services to display maps, retrieve elevation information, obtain water-boundary data, and create map pages in printable exports.

Depending on the map layer or feature selected, TrekPlot may communicate with services including:

* OpenStreetMap
* OpenTopoMap
* Esri / ArcGIS Online
* Open-Elevation
* Public Overpass API operators

Map providers receive requests identifying the map tiles or geographic areas being viewed. Open-Elevation receives user-selected route coordinates when TrekPlot retrieves or refreshes elevation values. Printable PDF map generation may request OpenStreetMap tiles covering the planned segment areas included in the export.

These requests may include the device's IP address, requested coordinates or map area, request timing, and standard browser or network information. These third-party providers operate independently according to their own terms, privacy policies, and retention practices.

## 6. Advertising

TrekPlot uses **Google AdMob** to display advertisements.

Google's advertising services and associated software may automatically collect or process information such as:

* IP address
* Device and advertising identifiers
* App interactions, including app launches and advertisement interactions
* Diagnostic and performance information
* General location estimated from an IP address

Google and its advertising partners may use this information for advertising, ad delivery, measurement, security, fraud prevention, and related purposes. Their handling of information is governed by their own policies, including the [Google Privacy Policy](https://policies.google.com/privacy).

STWA NexT does not provide users' TrekPlot projects, routes, planned coordinates, weather data, or exported trip files to AdMob for advertising.

## 7. Application Libraries and Content Delivery Networks

TrekPlot uses open-source software libraries for mapping, charts, gestures, and interface functionality. Some application resources may be retrieved from third-party content delivery networks, including **jsDelivr** and **unpkg**.

When a resource is requested, the provider may receive standard internet request information such as an IP address, device or browser information, request timing, and the requested resource. These providers operate independently under their own terms and privacy policies.

## 8. Sharing and Disclosure of Information

STWA NexT does not sell users' TrekPlot projects, planned routes, map points, trip files, or other user-created trip-planning information.

Information may be transmitted to third parties only as needed for features such as:

* Displaying advertisements
* Displaying or exporting maps
* Retrieving elevation information
* Retrieving weather forecasts
* Retrieving OpenStreetMap water-boundary data for automatic routing
* Loading application libraries or resources

When the user chooses to export or share a file, TrekPlot hands that file to the device's storage or sharing features. The selected application or service may then receive the contents of the file under its own privacy practices. This is a user-directed transfer.

STWA NexT may disclose information if required by applicable law or a valid legal process. Because TrekPlot 1.0.2 stores projects locally and does not provide cloud accounts, STWA NexT ordinarily does not possess users' project data to disclose.

## 9. Data Retention and Deletion

Projects, settings, cached forecasts, export history, and other application data stored locally remain on the device until they are deleted by the user, the application's stored data is cleared, or the application is uninstalled, subject to Android behavior and any device backup settings controlled by the user.

Users can delete TrekPlot projects from within the application. Clearing TrekPlot's application storage or uninstalling TrekPlot removes locally stored application data from the device, subject to normal Android and backup behavior.

Files exported from TrekPlot are separate from the application's internal storage and must be deleted by the user from each location, application, or service where they were saved or shared.

Temporary files created to support an export or Android sharing operation may be stored in the application's cache and may remain until removed by the application or operating system.

Information processed independently by Google AdMob, map providers, elevation providers, Open-Meteo, Overpass API operators, content delivery networks, or user-selected sharing services is subject to those providers' own retention and deletion practices.

## 10. Security

TrekPlot is designed so that user-created projects are primarily stored locally rather than uploaded to a TrekPlot or STWA NexT server.

Connections to supported online services use HTTPS where supported and configured by those services. TrekPlot limits online requests to information needed for the selected feature. However, no electronic storage or internet transmission method can be guaranteed to be completely secure.

## 11. User Choices

Users can:

* Keep weather forecasts disabled
* Use manual point placement instead of automatic routing
* Keep passive water-layer preloading disabled
* Choose which available map layer to view
* Delete individual projects
* Clear the application's stored data or uninstall the application
* Choose whether, where, and with which application to save or share exported files
* Manage advertising preferences through applicable Android and Google settings

Some online features will not work without transmitting the necessary map area, coordinates, or request information to the applicable provider.

## 12. User Accounts

TrekPlot 1.0.2 does not require or provide user accounts. Therefore, there is no TrekPlot server-side account or associated cloud project data for STWA NexT to delete.

## 13. International Processing

Third-party service providers may process requests on servers located outside the user's province, territory, or country. Their processing is governed by their own privacy policies and applicable laws.

## 14. Changes to This Privacy Policy

This Privacy Policy may be updated when TrekPlot's functionality, third-party services, data practices, or legal and platform requirements change. The "Last updated" date will be changed when the policy is revised.

## 15. Contact

TrekPlot is published by:

**STWA NexT**

For questions, concerns, or privacy requests, contact:

**tylerstewartt98@gmail.com**

Application: **TrekPlot**  
Android Application ID: **com.stwanext.trekplot**
