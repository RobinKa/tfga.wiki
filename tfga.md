# tfga package

## Submodules

## tfga.blades module

Blade-related definitions and functions used across the library.


### class tfga.blades.BladeKind()
Bases: `enum.Enum`

Kind of blade depending on its degree.


#### EVEN( = 'even')

#### MV( = 'mv')

#### ODD( = 'odd')

#### PSEUDOSCALAR( = 'pseudoscalar')

#### PSEUDOVECTOR( = 'pseudovector')

#### SCALAR( = 'scalar')

#### VECTOR( = 'vector')

### tfga.blades.get_blade_indices_from_names(blade_names: List[str], all_blade_names: List[str])
Finds blade signs and indices for given blade names in a list of blade
names. Blade names can be unnormalized and their correct sign will be
returned.

Args:

    blade_names: Blade names to return indices for. May be unnormalized.
    all_blade_names: Blade names to use as index

Returns:

    blade_signs: signs for the passed blades in same order as passed
    blade_indices: blade indices in the same order as passed


### tfga.blades.get_blade_of_kind_indices(blade_degrees: tensorflow.python.framework.ops.Tensor, kind: tfga.blades.BladeKind, max_degree: int, invert: bool = False)
Finds a boolean mask for whether blades are of a given kind.

Args:

    blade_degrees: List of blade degrees
    kind: kind of blade for which the mask will be true
    max_degree: maximum blade degree in the algebra
    invert: whether to invert the result

Returns:

    boolean mask for whether blades are of a given kind


### tfga.blades.get_blade_repr(blade_name: str)
Returns the representation to use
for a given blade.

Examples:
- “12” -> “e_12”
- “” -> “1”

Args:

    blade_name: name of the blade in the algebra (eg. “12”)

Returns:

    Representation to use for a given blade


### tfga.blades.get_normal_ordered(blade_name: str)
Returns the normal ordered blade name and its sign.
Example: 21 => -1, 12

Args:

    blade_name: Blade name for which to return normal ordered
    name and sign

Returns:

    sign: sign of the blade
    blade_name: normalized name of the blade


### tfga.blades.is_blade_kind(blade_degrees: tensorflow.python.framework.ops.Tensor, kind: [<enum 'BladeKind'>, <class 'str'>], max_degree: int)
Finds a boolean mask for whether blade degrees are of a given kind.

Args:

    blade_degrees: list of blade degrees
    kind: kind of blade to check for
    max_degree: maximum blade degree in the algebra

Returns:

    boolean mask for whether blade degrees are of a given kind

## tfga.cayley module

Operations for constructing the cayley 3-tensor needed
for the geometric product. Used internally.


### tfga.cayley.blades_from_bases(vector_bases)

### tfga.cayley.get_cayley_tensor(metric, bases, blades)
## tfga.mv module

Provides the MultiVector class used
as elements of the GeometricAlgebra for
computation.


### class tfga.mv.MultiVector(blade_values: tf.Tensor, blade_indices: tf.Tensor, algebra: GeometricAlgebra)
Bases: `object`

Elements of a geometric algebra used for computation.


#### property algebra()
GeometricAlgebra instance this multivector
belongs to.


#### approx_exp(order: int)
Returns an approximation of the exponential using a centered taylor series.

Args:

    order: order of the approximation

Returns:

    Approximation of exp(self)


#### approx_log(order: int)
Returns an approximation of the natural logarithm using a centered
taylor series. Only converges for multivectors where ||mv - 1|| < 1.

Args:

    order: order of the approximation

Returns:

    Approximation of log(self)


#### property batch_shape()
Batch shape of this multivector
(ie. how many multivectors this one contains).


#### property blade_indices()
Indices of the blades of this multivector in the algebra.
Values at the indices are given by blade_values.


#### property blade_values()
Values for the blades. Indices for the values are given
by blade_indices.


#### conjugation()
Combines reversion and grade automorphism.
See [https://en.wikipedia.org/wiki/Paravector#Clifford_conjugation](https://en.wikipedia.org/wiki/Paravector#Clifford_conjugation).

Returns:

    MultiVector after reversion() and grade_automorphism()


#### dual()
Returns the dual of the MultiVector.

Returns:

    Dual of the MultiVector


#### get_kind_indices(kind: tfga.blades.BladeKind, invert: bool = False)
Finds a boolean mask for whether this multivector’s blade
indices are of a given kind.

Args:

    kind: kind of blade indices to set to True
    invert: whether to invert the result

Returns:

    boolean mask for whether this multivector’s
    blade_indices are of kind


#### grade_automorphism()
Returns the multivector with odd grades negated.
See [https://en.wikipedia.org/wiki/Paravector#Grade_automorphism](https://en.wikipedia.org/wiki/Paravector#Grade_automorphism).

Returns:

    MultiVector with odd grades negated


#### int_pow(n: int)
Returns the multivector to the power of an integer
using repeated multiplication.

Args:

    n: integer power to raise the multivector to

Returns:

    MultiVector to the power of n


#### inverse()
Returns the inverted multivector
X^-1 such that X \* X^-1 = 1 if
it exists.

Returns:

    inverted MultiVector


#### is_pure_kind(kind: tfga.blades.BladeKind)
Returns whether this multivector is purely of a given kind
and has no non-zero values for blades not of the kind.

Args:

    kind: kind of blade to check purity for

Returns:

    Whether this multivector is purely of a given kind
    and has no non-zero values for blades not of the kind


#### property is_pure_scalar()
Whether the multivector is a pure scalar and has no
other non-zero blade values.


#### mv_of_kind(kind: tfga.blades.BladeKind)
Returns a new multivector based on this one which
has only blades of a given kind.

Args:

    kind: kind of blades to keep

Returns:

    MultiVector based on this one which
    has only blades of kind


#### reg_prod(other: tfga.mv.MultiVector)
Returns the regressive product of the multivector and
another multivector.

Args:

    other: object to take regressive product with

Returns:

    regressive product of multivector and other


#### reversion()
Returns the grade-reversed multivector.
See [https://en.wikipedia.org/wiki/Paravector#Reversion_conjugation](https://en.wikipedia.org/wiki/Paravector#Reversion_conjugation).

Returns:

    Grade-reversed MultiVector


#### property scalar()
Scalar part of this multivector as tf.Tensor.


#### property scalar_mv()
New multivector with only the scalar part of this multivector.


#### tensor(blade_names: Union[str, List[str]])
Returns a tf.Tensor with the given blades on the last axis
in the same order. Blade names can be unnormalized and will have
correct sign on the output.

Args:

    blade_names: Blade name or list of blade names to build a
    tensor for. Can be unnormalized and will return correct sign.
    Can contain duplicate blade names.

Returns:

    tf.Tensor with the given blades on the last axis
    in the same order


#### tensor_of_kind(kind: tfga.blades.BladeKind)
Returns a tf.Tensor based on this multivector
with blade values of a given kind.

Args:

    kind: kind of blades to keep

Returns:

    tf.Tensor based on this multivector which
    has blade values of kind


#### tile(multiples: List[int])
Replicates the multivector across batch shape.

Example: mv with batch_shape[]
- mv.tile([3, 4]) -> mv with batch shape [3, 4]

Args:

    Tiled MultiVector according to multiples


#### property values_shape()
Shape of the individual multivector storage.
Typically a list of size 1 with as many elements
as this multivector has non-zero blade values.


#### with_changes(blade_values: Optional[tf.Tensor] = None, blade_indices: Optional[tf.Tensor] = None)
Returns a copy of this multivector with optional changes made to its
blade values or indices.

Args:

    blade_values: optional new values for the returned multivector
    blade_indices: optional new indices for the returned multivector

Returns:

    Copy of this multivector with optional changes made to its
    blade values or indices if blade_values or blade_indices
    were set respectively

## tfga.mv_ops module

Operations on multivectors used internally.


### tfga.mv_ops.mv_add(a_blade_indices: tensorflow.python.framework.ops.Tensor, a_blade_values: tensorflow.python.framework.ops.Tensor, b_blade_indices: tensorflow.python.framework.ops.Tensor, b_blade_values: tensorflow.python.framework.ops.Tensor)

### tfga.mv_ops.mv_equal(a_blade_indices: tensorflow.python.framework.ops.Tensor, a_blade_values: tensorflow.python.framework.ops.Tensor, b_blade_indices: tensorflow.python.framework.ops.Tensor, b_blade_values: tensorflow.python.framework.ops.Tensor)

### tfga.mv_ops.mv_grade_automorphism(a_blade_indices, a_blade_values, algebra_blade_degrees)

### tfga.mv_ops.mv_multiply(a_blade_indices: tensorflow.python.framework.ops.Tensor, a_blade_values: tensorflow.python.framework.ops.Tensor, b_blade_indices: tensorflow.python.framework.ops.Tensor, b_blade_values: tensorflow.python.framework.ops.Tensor, cayley: tensorflow.python.framework.ops.Tensor)

### tfga.mv_ops.mv_reversion(a_blade_indices, a_blade_values, algebra_blade_degrees)
## tfga.tfga module

Provides classes and operations for performing MultiVector algebra
with TensorFlow.

The GeometricAlgebra class is used to construct the algebra given a metric.
After that new multivectors of type MultiVector can be created from it
that can be multiplied and added together among other operations.


### class tfga.tfga.GeometricAlgebra(metric: List[float])
Bases: `object`

Class used as the basis for creating multi-vectors.
Holds the metric and other quantities derived from it.


#### as_mv(x: Any)
Converts any input to a MultiVector if possible.

Args:

    x: input to convert to a MultiVector

Returns:

    x converted to a MultiVector


#### property basis_mvs()
List of basis vectors as multivectors.


#### property blade_degrees()
List of blade-degree for each blade in the algebra.


#### property blade_mvs()
List of all blade multivectors in the algebra.


#### property blades()
List of all blade names.

Blades are all possible independent combinations of
basis vectors. Basis vectors are named starting
from “0” and counting up. The scalar blade is the
empty string “”.

Example
- Bases: [“0”, “1”, “2”]
- Blades: [“”, “0”, “1”, “2”, “01”, “02”, “12”, “012”]


#### property cayley()
MxMxM tensor where M is the number of basis
vectors in the algebra. Used for calculating the
geometric product:

a \* b = a @ (b @ cayley)


#### property cayley_inner()
Analagous to cayley but for inner product.


#### property cayley_outer()
Analagous to cayley but for outer product.


#### property dual_blade_indices()
Indices of the dual blades for each blade.


#### property dual_blade_signs()
Signs of the dual blades for each blade.


#### e(\*blades: List[str])
Returns a multivector with the given blades set to 1.

Args:

    blades: list of blade names, can be unnormalized

Returns:

    MultiVector with blades set to 1


#### fill(batch_shape: List[int], fill_value: numbers.Number, kind=<BladeKind.MV: 'mv'>)
Returns a multivector of the algebra of a given kind with all its
blades set to the fill value. The dtype of the fill value will be used
as the dtype for the multivector.

Args:

    batch_shape: shape for how many multivectors to return
    fill_value: value to use for all blades of kind
    kind: kind of multivector to create

Returns:

    MultiVector of the algebra of kind with all its
    blades set to fill_value


#### from_tensor(tensor: tensorflow.python.framework.ops.Tensor, blade_indices: tensorflow.python.framework.ops.Tensor)
Creates a multivector from a tf.Tensor and blade indices.
The blade indices have to align with the last axis of the tensor.

Args:

    tensor: tf.Tensor to take as values for a multivector
    blade_indices: Blade indices corresponding to the tensor. Can
    be obtained from blade names eg. using get_kind_blade_indices()
    or as indices from the blades list property.

Returns:

    MultiVector from tensor and blade indices


#### get_kind_blade_indices(kind: tfga.blades.BladeKind)
Find all indices of blades of a given kind in the algebra.

Args:

    kind: kind of blade to give indices for

Returns:

    indices of blades of a given kind in the algebra


#### property max_degree()
Highest blade degree in the algebra.


#### property metric()
Metric list which contains the number that each
basis vector in the algebra squares to.


#### property num_blades()
Total number of blades in the algebra.


#### ones(batch_shape: List[int], kind: tfga.blades.BladeKind = <BladeKind.MV: 'mv'>, dtype: tensorflow.python.framework.dtypes.DType = tf.float32)
Returns a multivector of the algebra of a given kind with all its
blades set to one

Args:

    batch_shape: shape for how many multivectors to return
    kind: kind of multivector to create
    dtype: data type of the underlying multivector data

Returns:

    MultiVector of the algebra of kind with all its
    blades set to one


#### zeros(batch_shape: List[int], kind: tfga.blades.BladeKind = <BladeKind.MV: 'mv'>, dtype: tensorflow.python.framework.dtypes.DType = tf.float32)
Returns a multivector of the algebra of a given kind with all its
blades set to zero.

Args:

    batch_shape: shape for how many multivectors to return
    kind: kind of multivector to create
    dtype: data type of the underlying multivector data

Returns:

    MultiVector of the algebra of kind with all its
    blades set to zero

## Module contents
