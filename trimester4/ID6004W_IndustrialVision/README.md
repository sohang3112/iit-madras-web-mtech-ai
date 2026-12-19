# ID6004W Industrial Vision

Faculty: Prof Vinkle Srivastav &lt;vinkle@dsai.iitm.ac.in&gt;

Course Syllabus is 50-60% classical Computer Vision, and rest is modern Vision using Deep Learning.

**All Demos shared by Professor**: https://id6004w-demos.pages.dev/

**IMPORTANT**: Need to go through lecture videos esp at end after segmentation -- the content which is NOT present in lecture slides.

## Lecture 0: Intro

Computer Vision:
* Classical : 
    1. Low-Level Filtering - edges
    2. Geometry - single & two view, SfM
    3. Mid-Level - Optical Flow, Segmentation
* Using Deep Learning
    1. Object detection & segmentation
    2. 3D Mesh Reconstruction
    3. 3D World Reconstruction - NeRF
    4. 3D Human Pose Reconstruction

Interpret light as meaning: objects, locations, actions

Meaning levels:
* Geometric: shape, depth, pose, motion
* Semantic: objects, materials, actions

3 Rs : 
* Recognition (semantic)
* Reconstruction (2d projection -> back to 3d; ill-posed as it requires assumptions about 3d)
* Reorganization (eg. semantic segmentation)

4 fields are related to Computer Vision:
* Biological Vision: > 50% of human brain is devoted to vision processing only!
* Computer Graphics (maps 3d to 2d; in Computer Vision opposite, we map 2d projection to 3d meaning)
* Image Processing: maps image -> image (eg. de-noising, sharpening); Vision seeks to understand meaning behind the image
* Machine Learning: applied, constrained by geometry and physics of Visions

Challenges due to which Computer Vision is an *ill-posed inverse problem*:
* Ames Room Illusion: 4 people (standing at different distances from camera) appear to be different sizes, because human vision is rectangular.
* Perspective Illusion: one view may not be enough to examine the scene
* View Point Variation: same object can look completely different from different views
* Deformation: single object corresponds to large number of shapes, due to bending, folding and articulation.
* Occlusion: we must reason also about hidden parts of a scene at an instant
* Illumination: eg. in a black & white pic, same object can look black or white depending on lighting
* Motion: world & camera are both in motion
* Perception compared with measurement: eg. we correct object sizes for shadows. 
  * Illusory contours: we can perceive surfaces, edges even when image doesn't have one explicitly due to prior assumptions!
* Local ambiguities: small image patch cannot be interpreted taken out of context
* Variation within a class: eg. a "chair" can have many many types of images

All vision methods are a way of imposing constraints: of image formation, geometry, smoothness, statistics learned from data.

Perspectograph : seeing an object behind a sheet of glass

## Lecture 1

On sample image:

![Sample Image](images/sample_image.png)

Various filters are applied (using `cv2` in *lectures/lec1/lec01_filtering.py*) resulting in:

![Filter Output Images](images/filters_applied_to_sample_image.png)

Outline: 2d filter, blur, edge finder, etc.

Gaussian blur filter is *isotropic* (applies equally in all directions / orientations) and *separable* (i.e. 2D filter that can be expressed as product of 2 1D filters).

Creating Gaussian kernel:
- At $3 \sigma$ from centre, 99% of the image patch is covered. So if we choose $\sigma = 1$, we need $7 \times 7$ kernel.
- Now sum won't be equal to 1, so re-normalize.

Sobel filter

TODO

## Lecture 2 (prev First Derivative filters, now Second Derivatives)

Laplacian is Second Derivative, it is continous and isotropic, i.e. it has no preferred direction. We discretize it using Taylor series approximation.

Laplacian also detects edges, but unlike earlier simpler edge finder matrix, it takes care of the fact that edges are a **ramp** up, not an abrupt jump. So we need to decide which value in the ramp up to designate as the edge -  in Laplacian this is the point where sign of Laplacian is changing - this is called **Zero-Crossing**.

TODO: practice exercise: derive $t$ formula in below image:

![Laplacian Zero Crossing](images/laplacian_zero_crossing.png)

Laplacian in image, is, for central pixel, average of all 4 neighbours (up, down, left, right) - current value --> basically is central pixel more or less than the average of its neighbours?

**NOTE**: even if intensities are changing in a constant flow, Laplacian will still be 0! A "dark" pixel wrt its 4 neighbours will have positive Laplacian, "bright" will have negative Laplacian.

Differentiation (whether in Laplacian or another filter) increases noise in the image, by a calculable amount. We can use: assuming X, Y have independent noise (Cov(X,Y) = 0), then $Var(X - Y) = Var(X) + Var(Y) = 2 \sigma_n^2$ . So total noise of Laplacian convolution is::

$$Var[w *  n] = \sigma_n^2 \sum_k w_k^2$$

So solution is, to avoid increasing noise, we blur then differentiate:

![Blur then Differentiate](images/blur_then_differentiate.png)

Smoothening before Differentiate: *LoG* (Laplacian of Gaussian)

TODO

## Lecture 3: Edge and Line Detection: Gradient, Canny and Hough Transform

Edge is a pixel at which intensity changes sharply. Later these pixels are grouped to form full edge line.

Edge gradient: detect both magnitude and orientation - i.e. 2D vector (x,y) of $\nabla G$

Derivative of Gaussian, vs Difference of Gaussian

Thresholding gradient magnitude fails at 3 criteria of a good edge detector

Canny Edge Detector:

![Canny Edge Detector](images/canny_edge_detector.png)

Hysteresis Thresholding gives a weak edge threshold T1 and a strong threshold T2, instead of a single edge threshold.

Now after detecting edge pixels, we need to group into edge lines. $y = m x + c$ does NOT work (for vertical line slope is infinite!), so instead we fit $p = x \cos
 \theta + y \sin \theta$

**Hough Transform** (voting in $(p, \theta)$ space): If a point $(x,y)$ is fixed and $\theta$ is varied, it traces a sinusoid for the fixed
 $p$ in $(p, \theta)$ space. Then we vote -- how many pixels contribute to a single $(p, \theta)$ and the peaks are chosen as our grouped edge lines.

Canny Edge Detector applied to a sample image (steps shown):

![canny_edge_example](images/canny_edge_detector_applied_to_sample_image.png)


## Lecture 4
TODO

![Structure Matrix](images/structure_matrix_sample_image.png)

## Lecture 5
TODO

## Lecture 6 - SIFT

Difference of Gaussians (this slide doesn't have formulae in Prof slides - so have added formulae with Gemini):

![Difference of Gaussians](images/difference_of_gaussian.png)

## Lecture 10 - Camera Model

image = 3d projection of world into plane
forward: 3d world point -> 2d pixel
inverse: 2d pixel -> ray
params: intrinsic (camera internals eg. focal length), extrinsic (pos of camerain world)

Pinhole camera (TODO: what?): by triangle similarity, scene point (Xc,Yc,Zc) is imaged to (x,y) with focal length f (in pixels - distance of image plane from optical centre):
(x,y) / f =(Xc,Yc) / Zc
Div by Zc is nonlinear, causes parallel lines to meet

In homogeneous coords, assuming optical axis passes through centre of image:
<x,y,z> = K [ I | 0 ] <Xc,Yc,Zc,1> = <fXc,fYc,Zc>
K = diag(f,f,1)

Corrected Intrinsic Matrix (5 unknowns - upper triangular + non zero diagonal => invertible; fixed for camera, det by calibration)
K = [[f s px] [0 a*f py] [0 0 1]]
Principal point= meeting pt of image and optical axis
f sets zoom
px,py = Offset of principal point from centre
a (alpha) = pixel density , stretch in y
s = skew/sheer (camera axes not exactly orthogonal) - near 0 for real cameras

f = w / 2 tan(theta) 
w = sensor width
theta = angle of camera

Eg. (translate then rotate, equiv to rotate then translate): Xc = R(Xw - C) ; matrix eq (homogeneous form, 4x4 matrix): 
Xc_hat = [[R -RC] [0 1]] Xw_hat
[R -RC] dof: R (3) + C (3) = 6 extrinsic params dof

<x,y,z> = K [ I | 0 ] [[R -RC] [0 1]] Xw_hat = K [R -RC] Xw_hat
Projection matrix P = K [R | t]  (3x4 matrix)
t = -RC
P dof: intrinsic K (5) + extrinsic (6) = 11
(P has 12 entries but only defined upto scale, ie P and lambda P have same effect. So 12-1 dof)

In forward model, only last step nonlinear: (x/z, y/z)
P (3d pt -> image) vs homography (image -> image)

rotation conditions: 
R^T R = I -- 9 vars - 6 eqs = 3 dof
det R = 1 -- filters out reflection: det R = -1 (also allowed by R^T R = I)
So pose [R | t] has 12 entries but 6 dof

### 4 Ways to write rotation

1. Rotation matrix $R$ already covered above - 9 entries, 3 constraints, composes with matrix product, no singularities

2. Euler angles $\alpha, \beta, \gamma$ - 3 entries, 0 constraints, awkward composition, singularity is **gimbal product** (eg. when $\beta$ is 90 degree, $\gamma$ axis swings onto $\alpha$ axis so both are acting on same axis!)

3. Axis and angle $\mathbf{\omega} = \theta \mathbf{\hat{\eta}}$ - 3 entries, 0 constraints, awkward composition, singularities at $\theta = 0$ and $\theta = \pi$
   * *Euler's Rotation Theorem*: Rotation about a fixed origin = Rotation about an axis $\hat{\eta}$ by an angle $\theta$
   * **Rodrigue's Formula**: Converts to Rotation Matrix $R$ using skew symmetrix matrix of vector (ie matrix that has same effect as cross product with original vector):
 
$$
[\hat{\eta}]_x v = \hat{\eta} \times v \\
[\hat{\eta}]_x = \begin{pmatrix}
0 & -n_3 & n_2 \\
n_3 & 0 & -n_1 \\
-n_2 & n_1 & 0
\end{pmatrix} \\
R = I + \sin(\theta) [\hat{\eta}]_x + (1 - \cos(\theta)) [\hat{\eta}]_x^2 \\
\theta = \arccos(\frac{\mathrm{tr}{R - 1}}{2}) , \quad [\hat{\eta}]_x = \frac{R - R^T}{2 \sin(\theta)}
$$

4. Unit Quaternions: 4 entries, 1 constraint, composes with quaternion product, no singularities but **double cover** ($q$ and $-q$ have same effect)
$$ q = (\cos(\frac{\theta}{2}), \sin(\frac{\theta}{2}) \hat{\eta}), \quad |q| = 1 $$
    * After every rotation, we must re-normalize it to ensure norm remains 1.

None of the rotation methods is at once minimal, unconstrained and free of singularities.


## Lecture 11 - Estimating homography

Forward x' = P X, P = K [R | t] -- result depends on depth, leading to parallax (near things shift more than far things)
Parallax avoided in 2 situations:
• camera rotated about its own centre, so t=0 => H = K R K^-1 matrix relates 2 views of same point (any)
• scene is a plane n^T X = d, camera can translate => H = K (R + 1/d t n^T) K^-1

For correspondance (xs,ys) - (xt,yt), Exists \ != 0 such that \ [xs,ys,1] = H [xt,yt,1]
h = flattened H (3x3) (9 elems, 8 dof so 4 correspondances suffice):

Solve (this also gives \ from org eq ; NOTE: actual matrix has many more eq rows - 2 each for each correspondence)
[-xs -ys -1 0 0 0 xs*xt xs*yt xt
0 0 0 -xs -ys -1 xs*yt ys*yt yt] h = 0
=> A h = 0 (A is full matrix: 8x9 - 2 rows each from 4 correspondences)

DIRECT LINEAR TRANSFORM = above: cross-multiplying, stacking and extracting null space

These correspondences come from running SIFT on 2 images and taking matched points

Problem: matches are noisy (eg. differ by one pixel), have outliers. Least squares solves noisy but not outliers.
Solution: RANSAC (m correspondences)
• Min sample of 4 random correspondences - solve A h = 0
• Transform rest pts: H (x,y,1) , then normalize new pt by 3rd coord 

TODO

--------------

## Lecture (latest) - 16.12.2026 -- Self-Supervised AI and Surgical Applications

Surgical Black-Box Paradox -- Surgical OR is high-stakes, data-rich yet siloed socio-technical environment.
Surgical Death is a leading cause of death.

Applications:
- Hand Hygeine Classification (make sure doctors & nursing entering OR have washed hands) [Haque 2017]:
![Hand Hygeine Classification](images/hand_hygeine_classification.png)
- Patient Monitoring in ICU (labelling - eg. patient sitting in chair, caregiver; and in-bed activity) [Reiter 2016]:
![Patient Monitoring in ICU](images/patient_monitoring_icu.png)
- Cognitive Load Assessment [Dias 2019, Soenes 2021]:
![Cognitive Load Assessment](images/cognitive_load_assessment.png)
- Surgical Workflow Recognition (what stage of surgery is going on right now & its details) [Sharghi 2020] :
![Surgical Workflow Recognition](images/surgical_workflow_recognition.png)
- Radiation Risk Monitoring (eg. during X Ray) [Loy 2016]:
![Radiation Risk Monitoring](images/radiation_risk_monitoring.png)
- Holistic OR Modelling [Orsoy 2022, 2023, 2024]:
![Holistic OR Modelling](images/holistic_or_modelling.png)

Human-Centric Vision (Localization, Pose Estimation, Visual-Attention / Gaze-Following):
![Human-Centric Vision](images/human_centric_vision.png)

Human Pose Estimation (eg. $N \times 17 \times 3$ shaped model output, where N is no. of people, 17 is no. of body points tracked, 3 is coordinate (x, y, c)):
![Human Pose Estimation](images/human_pose_estimation.png)

Heatmaps detection for Human Pose Estimation (Top-Down vs Bottom-Up):
![Heatmaps detection for Human Pose Estimation](images/heatmap_human_pose_estimation.png)

![alt text](images/surgical_pose_estimations.png)

![OR Challenges](images/or_challenges.png)

OR Challenges for accurate human pose estimation:
- Visual Domain Shift - eg. Lighting (variety of conditions we have to detect in) ; one way to deal is to use Transformers.
- Manual Supervision
- Privacy

![Internal vs External Datasets](images/internal_vs_external_datasets.png)

MVOR data - 2D/3D human pose estimation - first public dataset capture of real clinical interactions:
![MVOR](images/mvor_dataset.png)

Visual Domain Adaptation - model adapt itself to another unlabeled target domain, using self-supervised predictions on target domain (OR)
![Visual Domain Adaptation](visual_domain_adaptation.png)

Teacher-Student Self-Supervision (multi-stage teacher model is HRNet) (in 3rd image we are able to directly adapt from color image to depth image):
![Teacher-Student Self-Supervision](images/teacher_student_self_supervision.png)

![alt text](images/output_teacher_student_self_supervision.png)

![alt text](images/adapted_teacher_student_self_supervision.png)

**Depth Image** above is simply instead of color it stores (x,y,c) coords where c is distance/depth

Teacher-Student Drawbacks:
- Needs 2-stage process and a strong teacher model
- Pseudo-labels are fixed after stage one, so student can't improve on them.

So instead a model can become its own teacher for training:
![alt text](images/self_teaching_model.png)

AdaptOR: iterative online self-supervision (needed to constrain model, as in previous there's nothing preventing model from generating wrong pseudo-label and then training on it):
![AdaptiveOR](images/adaptive_or.png)

We need to re-normalize coordinates (correct image angles):
![alt text](images/renormalize_coords.png)
  
Joint Person Pose Estimation and Instance Segmentation:
![alt text](images/joint_person_pose_estimatino_instance_segmentation.png)

Although great progress has been made in 2D estimation, **3D human pose estimation is still a hard problem** .
Obtaining accurate 3D pose ground truth requires specialized setup.

TODO