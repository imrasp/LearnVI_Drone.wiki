** Note that we use Extrinsic rotation

# Intrinsic rotation
Intrinsic rotations are elemental rotations that occur about the axes of a coordinate system XYZ attached to a moving body. Therefore, they change their orientation after each elemental rotation. The XYZ system rotates, while xyz is fixed. Starting with XYZ overlapping xyz, a composition of three intrinsic rotations can be used to reach any target orientation for XYZ.

Euler angles can be defined by intrinsic rotations. The rotated frame XYZ may be imagined to be initially aligned with xyz, before undergoing the three elemental rotations represented by Euler angles. Its successive orientations may be denoted as follows:

    x-y-z, or x0-y0-z0 (initial)
    x’-y’-z’, or x1-y1-z1 (after first rotation)
    x″-y″-z″, or x2-y2-z2 (after second rotation)
    X-Y-Z, or x3-y3-z3 (final)

For the above-listed sequence of rotations, the line of nodes N can be simply defined as the orientation of X after the first elemental rotation. Hence, N can be simply denoted x’. Moreover, since the third elemental rotation occurs about Z, it does not change the orientation of Z. Hence Z coincides with z″. This allows us to simplify the definition of the Euler angles as follows:

    α (or φ {\displaystyle \varphi } \varphi ) represents a rotation around the z axis,
    β (or θ {\displaystyle \theta } \theta ) represents a rotation around the x’ axis,
    γ (or ψ {\displaystyle \psi } \psi ) represents a rotation around the z″ axis.

# Extrinsic rotation
Extrinsic rotations are elemental rotations that occur about the axes of the fixed coordinate system xyz. The XYZ system rotates, while xyz is fixed. Starting with XYZ overlapping xyz, a composition of three extrinsic rotations can be used to reach any target orientation for XYZ. The Euler or Tait-Bryan angles (α, β, γ) are the amplitudes of these elemental rotations. For instance, the target orientation can be reached as follows:

    The XYZ system rotates about the z axis by α. The X axis is now at angle α with respect to the x axis.
    The XYZ system rotates again about the x axis by β. The Z axis is now at angle β with respect to the z axis.
    The XYZ system rotates a third time about the z axis by γ.

In sum, the three elemental rotations occur about z, x and z. Indeed, this sequence is often denoted z-x-z (or 3-1-3). Sets of rotation axes associated with both proper Euler angles and Tait–Bryan angles are commonly named using this notation (see above for details).