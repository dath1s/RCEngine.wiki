# class Matrix

## Initialization variants
```python
m1 = Matrix(elements=[[1,2],[3,4]])
m2 = Matrix(2)
m3 = Matrix(2, 3)

print(m1, m2, m3)
```
```
Matrix_2x2[[1, 2], [3, 4]]
Matrix_2x2[[0, 0], [0, 0]]
Matrix_2x3[[0, 0, 0], [0, 0, 0]]
```

## Class fields:
- `n` - number of rows
- `m` - number of columns
- `elements` - matrix array

## Arithmetic operations:
- `Matrix + Matrix -> Matrix`
- `Matrix * Matrix|int|float -> Matrix`
- `Matrix - Matrix -> Matrix`
- `Matrix / Matrix|int|float -> Matrix`
- `Matrix == Matrix -> bool`
- `~Matrix -> Matrix` - return reversed matrix

## Class methods:
- `get_minor(row_list, col_list) -> Matrix` - return minor created from rows and cols which doesn't exists in row_list and col_list
- `determinant() -> int|float` - return determinant of the matrix
- `transpose() -> Matrix` - return transposed matrix
- `inverse() -> Matrix` - return inversed matrix 
- `identity(N) -> Matrix` - return identity matrix NxN size
- `euclid_norm() -> float` - return euclid norm of the matrix
- `norm() -> float` - return norm of the matrix
- `gram(vector_list) -> Matrix` - return Gramm matrix created from vectors in vector_list
- `rotate(axes_list, angle) -> Matrix' - return rotated matrix
- `teit_bryan_rotate(angles) -> Matrix` - return rotated by teit bryan angles matrix

# class Vector

## Initialization variants
```python
v1 = Vector(elements=[1, 2, 3])
v2 = Vector(elements=[[1], [2], [3]])
v3 = Vector(3)

print(v1)
print(v2)
print(v3)
```
```
strint Vector[1, 2, 3]
column Vector[[1], [2], [3]]
strint Vector[0, 0, 0]
```

## Class fields:
- `n` - number of rows
- `elements` - matrix array

## Arithmetic operations:
- `Vector + Vector -> Vector`
- `Vector * Vector|int|float -> Vector`
- `Vector - Vector`
- `Vector / int|float`
- `Vector % Vector -> int|float` - scalar product of vectors
- `Vector ** Vector -> Vector` - vector product of vectors

## Class methods:
- `vector2matrix() -> Matrix` - create matrix from vector
- `scalar_product(v2, basis=None) -> int|float` - return scalar product of self vector and v2 in basis
- `vector_product(v2, basis=None) -> Vector` - return vector product of self vector and v2 in basis
- `length() -> float` - return length of the vector
- `normalize() -> Vector` - return normalized vector
- `dim() -> int` - return vector dimention
- `transpose() -> Vector` - return transposed vector
- `rotate(axes_list, angle) -> Vector' - return rotated vector
- `teit_bryan_rotate(angles) -> Vector` - return rotated by teit bryan angles vector