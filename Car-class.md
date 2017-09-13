### `Car(name, m, drivetrain, mu, width, a_brake, df, drag)`
When instantiating a Car object, you must pass in a string name, float mass, a drivetrain object, coefficient of friction, and braking acceleration; and a list for the downforce constants and another list for the drag constants. 
Mass should be in kilograms, power in Watts, and coefficient of friction is dimensionless, and braking acceleration in m/s2. These attributes are named the way they are written here, i.e. to get the mass of the car use `self.mass`.

Because downforce and drag are related to speed by its square, downforce and drag are modeled using a quadratic, and a linear function to correct for errors at low speeds. The lists passed in for df and drag should be of the form [A, B, C, y, x] where A, B, and C come from Ax2 + Bx + C, and x and y are the coordinates of the vertex of the parabola. The linear portion is useful when the vertex of the parabola is not at zero speed. These constants can be easily found in Excel with wind tunnel data. 
 
### `Car.getDownforce(velocity)`
Returns positive downforce in Newtons using the quadratic model of downforce if velocity >= vertex of the parabola, and linear otherwise.

### `Car.getDrag(velocity)`
Returns positive drag in Newtons using the quadratic model of drag if velocity >= vertex of the parabola, and linear otherwise.

### `Car.findCorneringSpeed(radius)`
Returns maximum cornering speed in meters per second for a car object around a corner of given radius. 

### `Car.findCorneringTime(radius, theta)`
Returns time in seconds for Car object to go around a corner of given radius and angle.

### `Car.findStraightTime(v_i, v_f, length)`
Returns time in seconds for Car object to go down a straight (including brake zone) given initial velocity, velocity the car needs to be going at the end of the straight, and the length of the straight.

### `Car.findBrakingDistance(v, v_f)`
Returns distance in meters that the Car object needs to slow down from v to v_f. If v_f is -1, returns 0. 

### `Car.findLapTime(track, ax_bool=None)`
Returns time in seconds for Car object to go around a track. If ax_bool=True then the lap time is calculated as if it is an autocross track, i.e. you accelerate through the finish line. 

### `Car.findDynamicTimes(p_bool, autox_track, endurance_track)`
Returns a length 4 list of times to complete the four dynamic events in seconds. The list is ordered [acceleration, skidpad, autocross, endurance]. The variables autox_track and endurance_track must be set to their respective track lists. If p_bool=True, the times are printed like this: 
Other Methods: