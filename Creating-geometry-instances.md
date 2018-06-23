Generally for each geometry type there is an ```__init__()``` method which you can use to create a geometry instance (e.g. Plane, Sphere, 2D Circle) along with the desired geometry parameters.

Some of the geometry types (currently only one :wink: -> Plane) also have class methods which you can use to create a geometry instance. Those class methods are used in cases where there is more than one geometry definition that shall be supported. For example you could define a plane by a normal vector and a reference point and you could also define it by a normal vector and its smallest distance to the origin.

## Sphere

You can create a sphere instance using the ```__init__()``` method of the Sphere class.

```python
def __init__(self, center_x, center_y, center_z, radius):
```

| parameter  | description |
| ------------- | ------------- |
| center_x (float)  | The x coordinate of the sphere center point |
| center_y (float)  | The y coordinate of the sphere center point |
| center_z (float)  | The z coordinate of the sphere center point |
| radius (float)  | The radius of the sphere |

## 2D Circle

## Plane