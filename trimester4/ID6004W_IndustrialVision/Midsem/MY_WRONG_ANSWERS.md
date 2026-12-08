NOTE: Correct answer + reasons are in midsem_solutions_industrial_vision_2026.pdf . 
But numbering differs by -1 - eg. Q2 here is Q1 in the pdf.

7. The Laplacian operator is applied to an image whose intensity is f(x,y)=x2+3y2+2x−5f(x,y)=x2+3y2+2x−5. The response is

MY WRONG ANSWER: 2x + 6y + 2, so it varies
EXPECTED ANSWER: 8
LIKELY REASON: You may have computed the gradient (first derivatives) instead of the Laplacian, which sums the second derivatives with respect to x and y.

9. A linear filter ww applied to i.i.d. noise of variance $\sigma_n^2$ gives output variance $\sigma_n^2 \sum_k w_k^2$​. Which filter amplifies noise the most?

MY WRONG ANSWER: identity (do nothing)
EXPECTED ANSWER: 5-point laplacian [0 1 0; 1 -4 1; 0 1 0]
LIKELY REASON: You may have focused on the identity preserving the noise unchanged. Noise variance after filtering depends on the sum of the squared filter weights; the Laplacian's large coefficients make that sum largest.

10.  see screenshot:

![Q10 and answer](images/Q10.png)

LIKELY REASON: You may have read the angle as pointing mostly left. At 100° from +x it points mostly upward and slightly left, so the forward direction falls between (x, y+1) and (x-1, y+1).

16. see screenshot:

![Q16 and answer](images/Q16.png)

LIKELY REASON: You may have assumed that a non-zero gradient is enough to indicate a corner. With a one-pixel window, the structure tensor has rank one, so it cannot provide corner evidence.

21. see screenshot:

![Q21 and answer](images/Q21.png)

LIKELY REASON: You may have read the peak scale directly as the blob radius. The graph gives σ; the radius is approximately √2σ, giving about 6 px and 18 px.

23. Four candidate keypoints have the 2×22×2 spatial Hessians of the DoG shown below. Which one survives the SIFT edge test with r=10r=10?

MY WRONG ANSWER: [[12, 0] [0, 1]]
EXPECTED ANSWER: [[5, 4] [4, 5]]
LIKELY REASON: You may have checked that the determinant is positive but missed the edge-test ratio threshold: this matrix's Tr(H)²/det(H) is about 14.1, above the limit of 12.1.

25. Three descriptors P, Q and S in image 1 have these (nearest, second-nearest) distances to descriptors in image 2: P (0.30, 0.33)(0.30,0.33), Q (0.20, 0.50)(0.20,0.50), S (0.45, 0.50)(0.45,0.50). With Lowe's ratio test at 0.80.8, which matches are kept?

MY WRONG ANSWER: None
EXPECTED ANSWER: Q only
LIKELY REASON: You may have treated 0.8 as an absolute distance cutoff. Lowe's test compares the nearest distance to the second-nearest: Q's ratio is 0.20/0.50 = 0.40, so it passes.

26. Which line passes through the point (2,1)(2,1) and is parallel to the direction (1,1)(1,1)?

MY WRONG ANSWER: (1,1,-3)
EXPECTED ANSWER: (-1,1,1)
LIKELY REASON: You may have checked that the line passes through (2,1) but not that it has the right direction. In line coordinates, (1,1,-3) has normal (1,1), making its line perpendicular to the requested direction.

28. The lines x=1x=1 and x=2x=2 are parallel. In homogeneous coordinates, where do they meet?

MY WRONG ANSWER: They do not meet even in homogenous coordinates.
EXPECTED ANSWER: (0,1,0)
LIKELY REASON: You may have applied the Euclidean idea that parallel lines never intersect. In homogeneous coordinates, they meet at a point at infinity.

29. The image is transformed by H=[[2 1 3] [0 1 -1] [0 0 1]]​. Which property is guaranteed to be the same before and after?

MY WRONG ANSWER: ratio of lengths of two line segments that are not parallel
EXPECTED ANSWER: two parallel lines stay parallel
LIKELY REASON: You may have assumed affine transforms preserve length ratios in general. This shear-and-stretch transform preserves parallelism, but not lengths or ratios of non-parallel segments.

31. Four lamp posts stand equally spaced along a straight road. In a photograph, measured along the image of the road from the first post, the first three posts appear at 0, 400 and 600 pixels. At what distance does the fourth post appear?

MY WRONG ANSWER: 700
EXPECTED ANSWER: 720
LIKELY REASON: You may have extrapolated using the shrinking image gaps as though they continued linearly. Perspective maps equal world intervals non-uniformly; the projective cross-ratio gives 720 px.

32. A camera has f=800f=800, principal point (320,240)(320,240), no skew and square pixels. Its pose is R=IR=I, t=(0,0,10)⊤t=(0,0,10)⊤. At which pixel does the world pointX=(2,−1,10)⊤X=(2,−1,10)⊤ appear?

MY WRONG ANSWER: (480, 160)
EXPECTED ANSWER: (400, 200)
LIKELY REASON: You may have projected using the world's Z=10 directly and omitted the camera translation. The camera-frame point has Z=20, which halves both offsets from the principal point.

33. An image is 12001200 pixels wide and the horizontal field of view is 60∘60∘. What is the focal length in pixels? 

MY WRONG ANSWER: 600
EXPECTED ANSWER: 1039
LIKELY REASON: You may have used half the image width as the focal length. The half-width is 600 px, but f = 600/tan(60°/2), approximately 1039 px.

34. A camera has R=[[0 -1 0] [1 0 0] [0 0 1]] (a 90∘90∘ turn about zz) and t=(3,0,0). Where is the camera centre C in world coordinates?

MY WRONG ANSWER: (0,-3,0)
EXPECTED ANSWER: (0,3,0)
LIKELY REASON: You may have used Rᵀt without the required negative sign. The camera centre satisfies t = -RC, so C = -Rᵀt.

36. What is the smallest number of point correspondences from which the DLT can estimate a homography H, and why?

MY WRONG ANSWER: 3, because H is a 3x3 matrix
EXPECTED ANSWER: 4, because H has 8 degrees of freedom and each match gives 2 equations
LIKELY REASON: You may have counted the three matrix rows rather than the independent constraints. H is defined up to scale (8 degrees of freedom), and each point match supplies two equations.

37. In which case are the two images not related by a single homography?

MY WRONG ANSWER: A camera translates while photographing a flat posterior of a wall.
EXPECTED ANSWER: A camera translates sideways while photographing a room with furniture at different depths.
LIKELY REASON: You may have thought any camera translation breaks the homography relation. Translation is compatible with a single homography for a planar scene; different scene depths create parallax and break it.

38. see screenshot:

![Q38 and answer](images/Q38.png)

LIKELY REASON: You may have measured the distance from the observed point (7,7) to the original source point (2,2), giving about 7.07 px. Transfer error uses the point projected by H, (4,3), giving 5 px.

40. In Zhang’s method, what is the smallest number of views of the planar target needed to estimate a general K (five unknowns)?

MY WRONG ANSWER: 5, one for each parameter of K
EXPECTED ANSWER: 3
LIKELY REASON: You may have assumed each view determines just one intrinsic parameter. Each view supplies two independent constraints, so three suitably different views provide at least five constraints.

41. see screenshot:

![Q41 and answer](images/Q41.png)

LIKELY REASON: You may have used the third column of K⁻¹H directly as translation. The columns share a scale factor; normalizing the rotation columns gives a factor of 1/5, so t is (0,0,2), not (0,0,10).


