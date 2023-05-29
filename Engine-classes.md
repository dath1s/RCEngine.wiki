# class Ray

## Initialization variants
```Python
v1 = Vector(elements=[1, 0, 0])
v2 = Vector(elements=[0, 1, 0])
v3 = Vector(elements=[0, 0, 1])
vs = VectorSpace([v1, v2, v3])
point = Point(3)

cs = CoordinateSystem(point, vs)
pt = Point(elements=[0, 0, 0])
dir = Vector(elements=[1, 1, 1])

ray = Ray(cs, pt, dir)
```

## Class fields:
- `cs` - ray coordinate system
- `initial_pt` - ray start point
- `direction` - ray direction

## Class methods:
- `normalize() -> None` - normalize Ray() direction vector

# class Identifier

## Initialization variants
```Python
id = Identifier()
```

## Class fields:
- `identifiers` - set of all ids
- `value` - value of current identifier

## Class methods:
- `get_value() -> any: int | float | str` - return value of current identifier
- `__generate__() -> uuid.UUID` - private static method that create id for identifier

# class Entity

## Initialization variants
```Python
v1 = Vector(elements=[1, 0, 0])
v2 = Vector(elements=[0, 1, 0])
v3 = Vector(elements=[0, 0, 1])
vs = VectorSpace([v1, v2, v3])
point = Point(3)

cs = CoordinateSystem(point, vs)

entity = Entity(cs)
```

## Class fields:
- `cs` - entity coordinate system
- `identifier` - entity id
- `properties` - dictionary of entity settings

## Class methods:
- `set_property(prop: str, value: any) -> None` - create new setting in properties
- ` get_property(prop: str) -> any` - return property in dictionary with key prop
- `remove_property(prop: str) -> None` - remove property with kay prop

