Following the Sim-Diasca programming model, SCSimulator implements a set of actors to simulate Smart Cities complex scenarios. An actor is Erlang class (using Erlang WOOPER extension) with attributes that store its state and methods that implement its actions. Figure 1 presents the class diagram of the current version of SCSimulator. The yellow classes are from the Version 1.0 of the simulator, and the blue classes are included in Version 1.1.

![UML Class DIagram](http://oabcoach.esy.es/uml.png)
Figura 1 - Current version of SCSimulator.

The list bellow describes the actors included in each version of the simulator.

###Version 1.1

The classes of version 1.1 are:

####BusStop

Bus Stops are used to simulate many Bus related simulations such as the arrival and departure of a bus, the number of passengers that enter in a bus and the time that a bus take in a stop. It has the attributes name, position, and a number of passengers. Position is the lat/long of the stop and number of passengers are the number of people that are waiting for a bus.

####BusTerminal

The Bus Terminal is a subtype of Building, and it can generate buses and also have passengers waiting for the buses. It has the attributes name, position, and number of passengers. Position is the lat/long of the stop and number of passengers are the number of people that are waiting for a bus.

It also has a method to generate buses from time to time.

####Bus

The Bus class has the objective of simulate the behavior of a bus moving in its line to simulate many public transportation scenarios. It has the attributes name, route, position, and speed. Route is the id of the path between two bus terminals, position is the current lat/long position of the bus, and speed is it current speed.

A Bus always starts in a BusTerminal with a pre-defined route. When a bus reaches a BusStop, it stops for a while to passengers get the bus. The bus finishes its travel when it arrives at another Bus Terminal.

###Version 1.0

The classes of version 1.0 are:

####Car

The class Car has the aim to simulate the behavior of a car moving in the city. It has the attributes name, route, position, and speed. Route is the id of the path between two points, the origin and the destination of the car, position is the current lat/long position of the car, and speed is it current speed.

The main methods of this class are: move, to change the position of the vehicle, going to a forward position in the route, calculated by its speed; wait_traffic_light, to send a signal to the car wait the traffic light become green to start moving again; and is_to_move to verify if the car is allowed to move.

####Route

The class Route represents a path between two points in the city, a vehicle can start moving in the path and have to follow its parameters such as maximum speed, speed based on the density of vehicles and traffic lights.

It is possible to extract many information of this actor, such as the number of vehicles in the route, the density and the average speed of vehicles and the number of accidents in the route.

####Building

The class Building represents points in the city that has two main functions: generate vehicles and use city resources such as water, electricity, and gas. Its attributes are a name, the type of the building (house, company, hospital) and its position.

The main methods of this class are getConsumption, that generates a random resources consumption to the building, generateVehicle, that generates vehicles based on a distribution and based on the type of the building.