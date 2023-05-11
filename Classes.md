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
- `Matrix + Matrix`
- `Matrix * Matrix|int|float`
- `Matrix - Matrix`
- `Matrix / Matrix|int|float`

## Class methods:
- `get_minor(row_list, col_list) -> Matrix` - return minor created from rows and cols which doesn't exists in row_list and col_list
- `determinant() -> int|float` - return determinant of the matrix
- `transpose() -> Matrix` - return transposed matrix
- `inverse() -> Matrix` - return inversed matrix 
- `identity(N) -> Matrix` - return identity matrix NxN size
- `euclid_norm() -> float` - return euclid norm of the matrix
- `norm() -> float` - return norm of the matrix
- `gram(vector_list) -> Matrix` - return Gramm matrix created from vectors in vector_list
- `rotate(axes_list, angle) -> Matrix' - return rotated Matrix
- `teit_bryan_rotate(angles) -> Matrix` - return rotated by teit bryan angles Matrix
