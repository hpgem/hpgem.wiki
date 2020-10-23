# Refactoring & adding VEM to hpGEM

## Initial refactoring

The goal of this part is to separate the mixed concerns in the current
mesh classes. Reducing the mesh to a purely topologic (connectivity) & geometric
concept.

The following steps would be needed
 1. Split off the matrices and vectors stored in Element and Face.
 2. Move Quadrature rule from Element/Face to the Element/FaceIntegral classes.
 3. Split off basis functions & numberOfUnknowns from Element/Face/etc.

Notes:
 1. The first step removes all element/face matrices and vectors from the mesh,
    this includes all time integration/step vectors. These are used in basically
    all implementation codes. As a result this will require a significant amount
    of work in almost all the codes.
 2. While the quadrature is used in all the codes, it should be relatively easy
    to fix the using codes as one only needs to pass around the order of the 
    elements in use.
 3. Splitting off the FiniteElement definition will impact all codes. However,
    by doing this we become far more flexible. Moreover, this forces us to 
    properly design what a finite element is and how it is used. Both things are
    not quite clear from the current code.

Time estimates:
 1. 3 Weeks, a bit of design. Probably needs to replace some MPI code.
 2. 1 Week, it feels like just moving data.
 3. 4 Weeks, a harder bit of design, but also a lot of refactoring

## Polytopic mesh

The goal of this part is to modify the current mesh to add the support for
abitrary polygonal and polyhedra as elements.

Mesh pipeline:
 1. Preprocessor mesh reader (depends on format)
 2. Preprocessor mesh (internal storage)
 3. Preprocessor hpGEM mesh format writer
 4. kernel mesh format design (used as intermediate storage before the algorithm)
 5. kernel mesh reader
 6. kernel internal storage
 7. kernel output writer (for plotting the results)

Note:
 - The mesh storage on the preprocessor is different from that in hpGEM.
 - The topology changes significantly when introducing polygons and polyhedra.
   With the fixed shapes (and most practical mesh sizes in case of periodic
   boundaries) we can make several assumptions:
   1. For each pair of elements, they either overlap at a single face, edge, 
      node or at all. But there are no cases where they share two faces.
   2. We can define the shape of the element (i.e. which nodes are connected by
      edges, which edges form a face and in what order), by a predefined element
      type (e.g. Tetrahedron). Hence, an element needs only to store its type
      and what global nodes are the first, second, etc. local nodes to
      completely define the mesh.
   
   When introducing polygons the first condition will be violated, while the 
   second can remain partially in tact (the number of nodes to an element 
   becomes variable).
   For an arbitrary polyhedron we do not have a natural ordering of the 
   vertices. The second assumption will no longer be valid.
   
   I think both conditions are used in several places. The most troubling to me
   is that I think that the data transfer between the preprocessor and hpgem 
   kernel is done by saving for each element only the local ids of the nodes. 
   The predefined element shapes are then sufficient to reconstruct the edges
   and faces. This is sufficient for polygons but not for polyhedra.

 - This disregards any mesh refinement. I have not looked into the 
   implementation of that in much depth. But it seems to me to be quite 
   complicated in how this is stored. (And probably not correctly functioning 
   with MPI).
 - It can be considered to store the polygons and polyhedra as a union of 
   triangles and tetrahedra. This is a complicated design descission.

Time estimates:
 - Hard to estimte

## Using polytopic mesh

The goal of this part is to actually use the polytopic mesh for a computation,
for example of a Laplace or advection problem in 2D and 3D.

Steps:
 1. Introduce simple finite elements on the mesh (e.g. piecewise constants, low
    order polynomials)
 2. Revise the integration to be able to work with these elements
 3. Compute local matrices and vectors
 4. Assembly of the global system
 5. Plotting of the result
 
Notes:
 - Step 1 is not very hard if the previous design of finite elements is done 
   right. However, it may be complicated by that the basis functions are defined
   for each element separately instead of for a few reference shapes. Thus they
   become dynamic.
 - Step 2 has two options. Either via triangulating the elements and integrating
   on each subelement. This will require a lot of computational effort. 
   Otherwise one can use the divergence theorem to build integration rules, but
   this requires knowledge of the basis functions.
 - Step 3 should be straight forward, for exampel taking the example SIPG
   implementation.
 - Step 4 should not be too hard if the finite elements are designed well
 - Step 5 is more complicated, see also the output step of the previous part.
 
Time estimates:
 1. 1-2 weeks, really depends on how well finite element was designed and how
    hard it is to work with the local information
 2. 2-3 weeks, the basic theory may not be hard but the implementation is
    defintely not straight forward.
 3. 1 week (combine with 4)
 4. 1 week? May already be done in the previous part
 
## Introducing VEM

The goal of this part is to introduce VEM for a Laplace problem in 2D and 3D.

The main challenge here is that the basis function that is associated with each
degree of freedom is no longer available. This has impact on the whole FEM 
process.

Key steps:
 1. Introduce VEM-Finite elements
 2. Introduce VEM-interpolants
 3. Local computation of matrices and vectors
 4. Global assembly
 5. Plotting

Notes:
 - Step 1 is complicated because this means that we need to split the Finite 
   element class as there are no longer any computable basis functions that are
   associated with the degrees of freedom.
 - Step 2 and 3 are linked and replace the standard quadrature step of FEM.
   Computing the interpolants requires intimate knowledge of the degree of
   freedom definitions.
 - Step 4 and 5 should be similar to that of the previous part.

Time estimates:
 1. (combined with 2) 4-6 weeks This is definitely a hard design question
 3. 1 week, when step 2 is done this should follow straight forwardly. May 
    require some extra time in debugging.
 4. (combined with 5) 1 week assuming the design of finite element was done
    right.
 

## Maxwell VEM

The goal of this part is to build a VEM code that can do Maxwell computation.

Key steps:
 1. Find the right VEM-Element for Maxwell
 2. Find the right VEM-stabilization term
 3. Implement these
 4. Run computations.

Notes:
 - After the previous step parts 3 and 4 should not be overly complicated. The 
   main concern is here in the more theoretical steps 1 and 2.
 - I do not remember seeing any 3D VEM Maxwell code. Though there are some
   related codes (magnetostatics comes to mind).
