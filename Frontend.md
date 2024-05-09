## Home
![image](https://github.com/Obarrie/CSC305Project/assets/98477991/0f396b2d-b343-4dc0-addd-5581dc1703f8)

The following function loads the GeoJSON data for all maps on the home screen. It utilizes the Thunkable block 'addGeoJSON' to fetch data from a cloud variable stored in Firebase Realtime Database.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/c1e3a694-95d2-4e08-acb5-2e424873938f)

## Map View
![image](https://github.com/Obarrie/CSC305Project/assets/98477991/5b3b9709-a314-4ae2-94ae-59d399051483)

This code snippet contains a simple algorithm to calculate parking lot capacities during testing. The function calculateCapacity updates the capacity cloud variable of each lot using the 'hotMeterBar_mapV' for user input, employing a scoring system where:

'Low' updates capacity by -1.
'Medium' by +1.
'Full' by +2.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/73f321b0-b23f-4c70-8bbb-c7c2a068552e)

The function changeColorJSON compares the current lot capacity cloud variable to the max capacity of the lot and updates the GeoJSON color accordingly:

Green if capacity is less than 70% of the max capacity.
Yellow/orange if it's greater than 70%.
Red if it's equal to or greater than the max capacity.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/b28da18e-1791-4456-ac86-a1182b27be9d)

## Park / Leave Feature

### Park

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/d2ca594f-82e5-445c-bd0c-ef8ec627285b)

This code adds a marker on the map to indicate successful parking with a popup alert. It uses Thunkable's 'Location Sensor' block to retrieve the user's coordinates and stores them in a local variable. The function addParkedMarker then utilizes Google Maps API to add a marker with the given coordinates with Thunkable's 'addMarker' block.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/e9eaf67c-cc10-4935-90b7-9f4f49db1923)

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/b15c907c-ee88-49b4-a297-7e55387bea8a)

### Leave

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/8f8ecec3-0308-4906-8453-efe52c3470ec)

The 'LeaveBTN_mapV' triggers functions leavingMarkerCoordinates and updateLeavingMarkers.
leavingMarkerCoordinates saves the coordinates of the user leaving in a cloud function, while updateLeavingMarkers displays the location of the last 5 users leaving by adding markers on the map.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/e3d6416b-b7fe-43a8-88ab-d5488b66a81a)

'leavingMarkerCoordinates' simply saves the coordinates of the user leaving in a cloud function, under the 'leavingMarkers' object. This will be used to display the markers in the map of user's that are looking for parking.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/00beff42-9861-49b0-a67a-87dcb0ed9f2f)

'updateLeavingMarkers' displays the location of the last 5 users that indicated that are leaving. It uses a loop to call the 'addIconMarker' function, and it retrieves the coordinates for the markers from the cloud.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/0e1608a6-7a41-4376-bf64-1ac07c4edc8b)

## Parking History

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/53b95260-3635-4d3c-869d-12c6374b8cfc)
![image](https://github.com/Obarrie/CSC305Project/assets/98477991/a0af838a-0c7e-4b3a-9cbe-ce87c6209294)

The following snippet of code updates the parking history list in the screenshot above. It uses a loop to retrieve the 'display' variable from the cloud and stores it in a list.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/afec9382-735c-415b-b945-d237238cd798)

The following chuck of code updates the list in the cloud. This function creates an object under Users/'userID/history/'count' with the following fields:

'display': this is the title displayed in the history list.
'parked': the time the user parked at.
'left': the time the user left.
'date': the date the user parked.
'lot': the lot the user parked at.
'coordinates': the coordinates used to add the marker on the history map.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/fa7ec828-7437-4531-a930-4acb01ffcce5)

When a history list item is clicked, the function updateHistoryMap shows a map with a marker indicating where the user parked. It retrieves the necessary variables and uses Thunkable's 'addMarker' block to add the marker.

![image](https://github.com/Obarrie/CSC305Project/assets/98477991/3cd46bb1-2b31-4f48-89f9-674de7e74b34)









