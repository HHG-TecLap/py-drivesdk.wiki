# API Reference
## Controller
+ timeout
+ vehicles
+ map

+ map_types

### Attributes
#### Controller.timeout
_read-write `float` attribute_

Controls the timeout for connection attempts using [`Controller.connectOne`](#Controller.connectOne), [`Controller.connectSpecific`](#Controller.connectSpecific), and [`Controller.connectMany`](#Controller.connectMany)
#### Controller.vehicles
_read-write `set` of [`Vehicle`](#Vehicle) attribute_

A set of the vehicles currently connected to the controller.
#### Controller.map
_Optional read-write `list` of [`TrackPiece`](#TrackPiece) attribute_

Ordered list of all track pieces as it is returned by [`Controller.scan`](#Controller.scan). Is `None` if 
### Properties
#### Controller.map_types
_read-only `tuple` of [`TrackPieceType`](#TrackPieceType) property_

Ordered tuple containing the types of the pieces in [`Controller.map`](#Controller.map) **in-order**.

### Methods
#### Controller.connectOne
Connect to one **undetermined** non-charging Supercar and return the Vehicle instance
##### Parameters
+ Optional `vehicle_id`: The id given to the [`Vehicle`](#Vehicle) instance on connection

##### Returns
A [`Vehicle`](#Vehicle) object representing the connected supercar

##### Raises
+ [`VehicleNotFound`](#VehicleNotFound): No supercar was found in the set timeout\n
+ [`ConnectionTimedoutException`](#ConnectionTimedoutException): The connection attempt to the supercar did not succeed within the set timeout
+ [`ConnectionDatabusException`](#ConnectionDatabusException): A databus error occured whilst connecting to the supercar
+ [`ConnectionFailedException`](#ConnectionFailedException): A generic error occured whilst connection to the supercar

#### Controller.connectSpecific
Connect to a supercar with a specified MAC address
        
##### Parameters
+ `address`: A string representing the MAC-address of the vehicle to connect to. This needs to be uppercase seperated by colons
+ Optional `vehicle_id`: An integer id given to the vehicle on connection.

##### Returns
A [`Vehicle`](#Vehicle) object representing the connected supercar

##### Raises
+ [`VehicleNotFound`](#VehicleNotFound): No supercar was found in the set timeout
+ [`ConnectionTimedoutException`](#ConnectionTimedoutException): The connection attempt to the supercar did not succeed within the set timeout
+ [`ConnectionDatabusException`](#ConnectionDatabusException): A databus error occured whilst connecting to the supercar
+ [`ConnectionFailedException`](#ConnectionFailedException): A generic error occured whilst connection to the supercar

#### Controller.connectMany
Connect to <amount> non-charging Supercars

##### Parameters
+ `amount`: An integer amount representing the number of vehicles to connect to
+ Optional `vehicled_ids`: An iterable with the ids the vehicles will get on connection. Any number of these entries may be None

##### Returns
A tuple of connected [`Vehicle`](#Vehicle) instances.

##### Raises
+ `ValueError`: The amount of requested supercars does not match the length of `vehicle_ids`.
+ [`VehicleNotFound`](#VehicleNotFound): No supercar was found in the set timeout
+ [`ConnectionTimedoutException`](#ConnectionTimedoutException): The connection attempt to the supercar did not succeed within the set timeout
+ [`ConnectionDatabusException`](#ConnectionDatabusException): A databus error occured whilst connecting to the supercar
+ [`ConnectionFailedException`](#ConnectionFailedException): A generic error occured whilst connection to the supercar

#### Controller.scan
Assembles a digital copy of the map and adds it to every connected vehicle.

##### Parameters
+ Optional `scan_vehicle`: When passed a [Vehicle](#Vehicle) object, this vehicle will be used as a scanner. Otherwise a scanner will be selected automatically.
+ Optional `align_pre_scan`: When set to True, the supercars can start from any position on the map and align automatically before scanning. Disabling this means your supercars need to start between START and FINISH

##### Returns
A `list` of [`TrackPiece`](#TrackPiece) representing the scanned in map.

##### Raises
+ [`DuplicateScanWarning`](#DuplicateScanWarning): The map was already scanned in. This scan will be skipped.

### Controller.disconnectAll
Disconnects from all the connected supercars

#### Raises
+ [`DisconnectTimedoutException`](#DisconnectTimedoutException): A disconnection attempt timed out
+ [`DisconnectFailedException`](#DisconnectFailedException): A disconnection attempt failed for unspecific reasons

### Controller.handleShutdown
Handles a shutdown neatly and disconnects the vehicles

#### Raises
+ [`DisconnectTimedoutException`](#DisconnectTimedoutException): A disconnection attempt timed out
+ [`DisconnectFailedException`](#DisconnectFailedException): A disconnection attempt failed for unspecific reasons

## Vehicle
+ on_track_piece_change

+ wait_for_track_change
+ connect
+ disconnect
+ setSpeed
+ stop
+ changeLane
+ changePosition
+ turn
+ getLane
+ align
+ trackPieceChange
+ removeTrackPieceWatcher
+ ping
+ pong

+ is_connected
+ current_track_piece
+ map
+ map_position
+ road_offset
+ speed
+ current_lane3
+ current_lane4
+ id