Generally for each geometry type there is an `__init__()` method which you can use to create a geometry instance (e.g. Plane, Sphere, 2D Circle) along with the desired geometry parameters.

Some of the geometry types (currently only one :wink: -> Plane) also have class methods which you can use to create a geometry instance. Those class methods are used in cases where there is more than one geometry definition that shall be supported. For example you could define a plane by a normal vector and a reference point and you could also define it by a normal vector and its smallest distance to the origin.

## Sphere

#### `__init__(self, center_x, center_y, center_z, radius)`

You can create a sphere instance by using the ```__init__()``` method of the Sphere class.

```python
def __init__(self, center_x, center_y, center_z, radius):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| center_x (`float`) | The x coordinate of the sphere center point. | |
| center_y (`float`) | The y coordinate of the sphere center point. | |
| center_z (`float`) | The z coordinate of the sphere center point. | |
| radius (`float`) | The radius of the sphere. | > 0 |

## 2D Circle

#### `__init__(self, center_x, center_y, radius)`

You can create a circle instance by using the `__init__` method of the Circle2D class.

```python
def __init__(self, center_x, center_y, radius):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| center_x (`float`) | The x coordinate of the circle center point. | |
| center_y (`float`) | The y coordinate of the circle center point. | |
| radius (`float`) | The radius of the circle. | > 0 |

## Plane

#### `__init__(self, normal_vec, d_origin, ref_point, radius)`

You can create a plane instance by using the `__init__` method of the Plane class. You may use the `__init__` method if you know the parameters of the plane's hessian normal form as well as the coordinates of a point lying on the plane.

```python
def __init__(self, normal_vec, d_origin, ref_point, radius):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| normal_vec (`tuple (float, float, float)`)  | The unit normal vector of the plane. If you pass an unnormalized vector, then that vector will be normalized for you. The vector's magnitude must be greater or equal 0.9, otherwise an exception will be thrown (see [error handling](https://github.com/brauls/random-geometry-points/wiki/Error-handling)). | magnitude >= 0.9 |
| d_origin (`float`) | The smallest distance of the plane from the origin. You can also pass a negative value (e.g. as an alternative to changing the normal vector's orientation to point from the origin to the plane). | |
| ref_point (`tuple (float, float, float)`) | An arbitrary point on the plane, which is used to define the "area" in which the randomly generated points should lie. | must lie on the plane |
| radius (`float`) | The radius around the ref_point in which all randomly generated plane points should lie. | > 0 |

#### `from_normal_form(cls, normal_vec, position_vec, radius)`

You can create a plane instance by using the class method `from_normal_form` of the Plane class. You may use the `from_normal_form` method if you know the parameters of the plane's normal form.

```python
def from_normal_form(cls, normal_vec, position_vec, radius):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| normal_vec (`tuple (float, float, float)`)  | The unit normal vector of the plane. If you pass an unnormalized vector, then that vector will be normalized for you. The vector's magnitude must be greater or equal 0.9, otherwise an exception will be thrown (see [error handling](https://github.com/brauls/random-geometry-points/wiki/Error-handling)). | magnitude >= 0.9 |
| position_vec (`tuple (float, float, float)`) | An arbitrary point on the plane, which is also used to define the "area" in which the randomly generated points should lie. | |
| radius (`float`) | The radius around the position_vec in which all randomly generated plane points should lie. | > 0 |

#### `from_hessian_normal_form(cls, normal_vec, d_origin, radius)`

You can create a plane instance by using the class method `from_hessian_normal_form` of the Plane class. You may use the `from_hessian_normal_form` method if you know the parameters of the plane's hessian normal form.

```python
def from_hessian_normal_form(cls, normal_vec, d_origin, radius):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| normal_vec (`tuple (float, float, float)`)  | The normal vector of the plane. The vector's magnitude must be greater or equal 0.9, otherwise an exception will be thrown (see [error handling](https://github.com/brauls/random-geometry-points/wiki/Error-handling)). | magnitude >= 0.9 |
| d_origin (`float`) | The smallest distance of the plane from the origin. You can also pass a negative value (e.g. as an alternative to changing the normal vector's orientation to point from the origin to the plane). | |
| radius (`float`) | The radius around the ref_point in which all randomly generated plane points should lie. The ref_point is calculated as the orthogonal projection of the origin on the plane. | > 0 |

<br></br>
Proceed with [creating random points](https://github.com/brauls/random-geometry-points/wiki/Creating-random-points).