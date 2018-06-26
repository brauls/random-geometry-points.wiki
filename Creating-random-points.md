After you have successfully created a [geometry instance](https://github.com/brauls/random-geometry-points/wiki/Creating-geometry-instances) you can use that instance to obtain an arbitrary number of random points that lie on that geometry. Therefor you can call one of its two instance methods `create_random_points` or `create_random_point_generator`.

## create_random_points(self, num_points)

You can obtain a list of ```num_points```random points by calling the instance method ```create_random_points```. Depending on the geometry type you get a list of 2D or 3D points.

```python
def create_random_points(self, num_points):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| num_points (`int`) | The number of random points to be created. | > 0 && < 100000 |

**Returns** `list (tuple (float, float, float))` or `list (tuple (float, float))` depending on the geometry type

## create_random_point_generator(self, num_points)

Instead of computing the whole `num_points` random points at once and obtain them as a list of points, you can also call the instance method ```create_random_point_generator``` to obtain a generator.

```python
def create_random_point_generator(self, num_points):
```

| parameter  | description | constraints |
| ------------- | ------------- | ------------- |
| num_points (`int`) | The number of random points to be created. | > 0 && < 100000 |

**Yields** `tuple (float, float, float)` or `tuple (float, float)` depending on the geometry type

<br></br>
Proceed with [error handling](https://github.com/brauls/random-geometry-points/wiki/Error-handling)