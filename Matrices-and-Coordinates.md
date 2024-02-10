# Matrices and Coordinates
Computing transformations with matrices can be confusing. Here I outline a distinction between transformation matrices and change-of-basis matrices, in order to simplify and capture the idea fully.
## 1) Transformation-Matrix
A Transformation-matrix answers the question:
> By what matrix should I multiply so my point will undergo some transformation?

This is intuitive. When we apply a transformation-matrix to a point, we will get the point coordinates after the transformation. I'll give definitions in Homogeneous3D (which is 3x3 matrix).  

 1. **Translation**:
 If we want to move a point $ c_x $ units to the right, our matrix will be:
$$ \begin{pmatrix} 1 & 0 & 0 & c_x \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix} $$
 3. **Rotation**: by $\phi$ (radians) counterclockwise along the z-axis:
$$ \begin{pmatrix} \cos(\phi) & -\sin(\phi) & 0 & 0 \\ \sin(\phi) & \cos(\phi) & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1\end{pmatrix} $$
3. **Scaling**: 
$$ \begin{pmatrix} s_x & 0 & 0 & 0 \\ 0 & s_y & 0 & 0 \\ 0 & 0 & s_z & 0 \\ 0 & 0 & 0 & 1\end{pmatrix} $$
Transformation-matrices precedes all the "basis / POV" stuff. 
## 2) Change-of-Basis Matrix
Another question we might be intersted in is:

> What transformation do I need to apply, so that I'll see things from another point-of-view?

Let's call such a transformation "change-of-basis", to distinguish it from a transformation-matrix. For example, I'm standing at the origin, with my pose (the orientation of my basis vectors) following the usual right-hand rule. 
![From learnopengl.com](https://learnopengl.com/img/getting-started/coordinate_systems_right_handed.png)
(source: learnopengl.com).  

Another person is standing $c_x$ units to the right along the x-axis, with the same orientation (with needed translation). How would he label my points? That is - what matrix do I need to apply to my points, so I would get his labelling? That is - if we highlight a point, and ask him what coordinates he gives it - what would be his answer?
The math is: from my point of view, I compute the transformation-matrix needed to apply to my pose (origin + orientation) so it would transform to his pose. Then, the change-of-basis matrix is the **inverse(!!!)** of that transformation-matrix.  In the example given above, the change-of-basis, from my pose to his, would be:
$$\begin{pmatrix} 1 & 0 & 0 & -c_x \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix} $$
Let's test this: When I take my origin at $(0,0,0,0)$ and apply the matrix, I would get $(-c_x, 0,0,0)$, which is indeed how **he** would label this point.  

## (Extra) Relation between the two 
Another question we might be intersted in is: given a transformation-matrix :
$$\left( \begin{array}{ccc|c} a_{11} &  a_{12} & a_{13} & c_{1} \\ a_{21} &  a_{22} & a_{23} & c_{2} \\ a_{31} &  a_{32} & a_{33} & c_{3} \\ \hline 0&  0 & 0 & 1 \\  \end{array}  \right) = \left( \begin{array}{ccc|c} & & & \\  & \bm{M} &  & \vec{c} & \\ & & & \\ \hline 0 &  0 & 0  & 1  \end{array} \right)$$
 Can we view it as a change-of-basis matrix? In other words - after we apply our transformation, our coordinates will change. Therefore, we can view this relabeling as similar to asking someone from a different pose - how would he label some point (without any transformation).
The answer is yes, and here's the math: Let $\bm{M}$ be the **columns** of the $3 \times 3$ version of $\bm{A}$, and vector $\vec{c}= (c_1,c_2,c_3)^T$  . Then, apply the transformation-matrix $\bm{M}^{-1}$ to our pose, and then apply the translation $- \vec{c}$ to the result. The resulting final pose, will be the pose of that person. 
