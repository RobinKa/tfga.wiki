# tfga package

## Submodules

## tfga.cayley module


### tfga.cayley.blades_from_bases(vector_bases)

### tfga.cayley.get_cayley_tensor(metric, bases, blades)
## tfga.mv_ops module


### tfga.mv_ops.mv_add(a_blade_indices, a_blade_values, b_blade_indices, b_blade_values)

### tfga.mv_ops.mv_equal(a_blade_indices, a_blade_values, b_blade_indices, b_blade_values)

### tfga.mv_ops.mv_grade_automorphism(a_blade_indices, a_blade_values, algebra_blade_degrees)

### tfga.mv_ops.mv_multiply(a_blade_indices, a_blade_values, b_blade_indices, b_blade_values, cayley)

### tfga.mv_ops.mv_reversion(a_blade_indices, a_blade_values, algebra_blade_degrees)
## tfga.tfga module


### class tfga.tfga.GeometricAlgebra(metric)
Bases: `object`


#### as_mv(x)

#### property basis_mvs()

#### property blade_degrees()

#### property blades()

#### property cayley()

#### fill(batch_shape, fill_value, kind='mv', name=None)

#### get_kind_blade_indices(kind)

#### property max_degree()

#### property metric()

#### property num_blades()

#### ones(batch_shape, kind='mv', dtype=tf.float32, name=None)

#### zeros(batch_shape, kind='mv', dtype=tf.float32, name=None)

### class tfga.tfga.MultiVector(blade_values, blade_indices, algebra)
Bases: `object`


#### property algebra()

#### approx_exp(order)
Returns an approximation of the exponential using a centered taylor series.


#### approx_log(order)
Returns an approximation of the natural logarithm using a centered taylor series.


#### approx_pow(x, order)
Returns an approximation of the multi-vector to the power of x using a centered taylor series.


#### approx_sqrt(order)
Returns an approximation of the multi-vector to the power of 0.5 using a centered taylor series.


#### property batch_shape()

#### property blade_indices()

#### property blade_values()

#### conjugation()
Combines reversion and grade automorphism.
See [https://en.wikipedia.org/wiki/Paravector#Clifford_conjugation](https://en.wikipedia.org/wiki/Paravector#Clifford_conjugation).


#### get_kind_indices(kind, invert=False)

#### get_part(kind)

#### get_part_mv(kind)

#### grade_automorphism()
Negates odd grades. See [https://en.wikipedia.org/wiki/Paravector#Grade_automorphism](https://en.wikipedia.org/wiki/Paravector#Grade_automorphism).


#### int_pow(n)

#### inverse()
X^-1 such that X \* X^-1 = 1


#### is_pure_kind(kind)

#### property is_pure_scalar()

#### reversion()
Grade-reversion. See [https://en.wikipedia.org/wiki/Paravector#Reversion_conjugation](https://en.wikipedia.org/wiki/Paravector#Reversion_conjugation).


#### property scalar()

#### property scalar_mv()

#### tile(multiples)

#### property values_shape()

#### with_changes(blade_values=None, blade_indices=None)

### tfga.tfga.get_blade_of_kind_indices(blade_degrees, kind, max_degree, invert=False)

### tfga.tfga.get_blade_repr(blade_name)

### tfga.tfga.is_blade_kind(blade_degrees, kind, max_degree)
## Module contents
