### `Drivetrain(power_curve, gear_ratios, crank_sprocket_ratio, tire_radius)`
Creates a Drivetrain object. `power_curve` should be a list of length 2 lists where each list is a point on the power curve. `gear_ratios` should be a list of all of the gear ratios. `crank_sprocket_ratio` should be a float, and `tire_radius` should be a float distance in meters.

- `Drivetrain.overrev()`
    
    Returns `True` if `self.rpm` is higher than `self.max_rpm` and `False` otherwise.

-`Drivetrain.underrev()`

    Returns `True` if `self.rpm` is lower than `self.min_rpm` and `False` otherwise.