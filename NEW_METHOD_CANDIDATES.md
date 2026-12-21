# New method candidates (scan: 2026-12-21)

Scan window: repos created or pushed, and papers published, since **2026-11-30**.
Sources: GitHub search, arXiv, Crossref. Each candidate is reported once
(tracked in `scripts/scan-state.json`); repos in `scripts/ignored-repos.txt` are skipped.

**Everything here is unverified.** The draft entries in `src/lib/methods.ts` are a
starting point, not catalog data. Before merging:
- Confirm the repo is real, maintained, and matches the stated description.
- Check the license in the repo itself (search-result metadata can be wrong or missing).
- Paper links were only filled from DOIs/arXiv ids that resolved and look on-topic. Ones
  marked unsure / TODO may be a related paper rather than this method's. Never guess a DOI.
- Verify author names against the paper or package metadata — never invent one.
- Delete drafts that don't belong and add their repo to `scripts/ignored-repos.txt`.

## Drafted into methods.ts (20)

### [junpei-kariyazono/mist](https://github.com/junpei-kariyazono/mist)

- **Stars:** 6 · **Language:** Python · **License:** GPL-3.0 · **Created:** 2026-06-10 · **Last push:** 2026-12-18
- **Found via:** queued from an earlier scan; GitHub "individual tree segmentation" (pushed)
- **Description:** Manual Individual tree Segmentation Tool. A 3D tool dedicated to manual correction of individual-tree segmentation results. Lightweight and intuitive, it provides the essential tools for the task.

### [Chocolate-37/RTreeNet](https://github.com/Chocolate-37/RTreeNet)

- **Stars:** 3 · **Language:** Python · **License:** none · **Created:** 2025-06-07 · **Last push:** 2026-12-07
- **Found via:** queued from an earlier scan; GitHub "point cloud tree segmentation" (pushed); GitHub "individual tree segmentation" (pushed)
- **Description:** A Fine-Scale Segmentation Method for Individual Rubber Trees Based on UAV LiDAR Point Cloud

### [Qua-Drant/2025_LiDAR_PCTools](https://github.com/Qua-Drant/2025_LiDAR_PCTools)

- **Stars:** 3 · **Language:** C++ · **License:** NOASSERTION · **Created:** 2025-07-13 · **Last push:** 2026-12-20
- **Found via:** queued from an earlier scan; GitHub "point cloud tree segmentation" (pushed); GitHub "individual tree segmentation" (pushed)
- **Description:** 🌲 C++/PCL LiDAR point cloud processing & individual tree segmentation toolkit

### [SUDARSHANCHAUDHARI/PythonDottedPointCloudWalkTerminal](https://github.com/SUDARSHANCHAUDHARI/PythonDottedPointCloudWalkTerminal)

- **Stars:** 2 · **Language:** Python · **License:** MIT · **Created:** 2026-12-03 · **Last push:** 2026-12-20
- **Found via:** queued from an earlier scan; GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** A walk down a forest path that looks 3D-scanned, drawn as grey-white and green dots in your terminal, where the far end of the path twists into a vortex and lets go.

### [SUDARSHANCHAUDHARI/ThreeJSDottedPointCloudWalk](https://github.com/SUDARSHANCHAUDHARI/ThreeJSDottedPointCloudWalk)

- **Stars:** 2 · **Language:** HTML · **License:** MIT · **Created:** 2026-12-03 · **Last push:** 2026-12-20
- **Found via:** queued from an earlier scan; GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** A walk down a forest path that looks 3D-scanned, three million points of grey-white and green on black, where the far end of the path twists into a vortex and lets go, rendered live with three.js.

### [ChiGuadecha/Terrestrial-Laser-Scanning-TreePartSeg](https://github.com/ChiGuadecha/Terrestrial-Laser-Scanning-TreePartSeg)

- **Stars:** 1 · **Language:** Python · **License:** NOASSERTION · **Created:** 2026-11-20 · **Last push:** 2026-11-20
- **Found via:** queued from an earlier scan
- **Description:** TreePartSeg segments single-tree TLS point clouds into trunk, branch and leaf with Point Transformer V3, geometry-driven pseudo-labels and structure-aware post-processing. It keeps the trunk continuous and recovers fine twigs: mIoU 0.920, OA 0.968, macro-F1 0.957; recalls 0.981 leaf / 0.887 branch / 0.991 trunk / 0.967 twigs.

### [SebEyes/Azorean_forests_height](https://github.com/SebEyes/Azorean_forests_height)

- **Stars:** 1 · **Language:** HTML · **License:** none · **Created:** 2026-11-17 · **Last push:** 2026-11-22
- **Found via:** queued from an earlier scan
- **Description:** Julia workflows for deriving and filtering 1 m Azorean forest vegetation-height rasters from classified aerial LiDAR point clouds.

### [wiesehahn/diversa_mls_preprocessing](https://github.com/wiesehahn/diversa_mls_preprocessing)

- **Stars:** 0 · **Language:** R · **License:** none · **Created:** 2026-10-15 · **Last push:** 2026-11-03
- **Found via:** queued from an earlier scan
- **Description:** MLS point cloud preprocessing for DIVERSA forest plots: cleaning, ALS alignment and tree segmentation in R.

### [GuilhermeFrAlmeida/agri3d-crop-phenotyping](https://github.com/GuilhermeFrAlmeida/agri3d-crop-phenotyping)

- **Stars:** 0 · **Language:** Python · **License:** Apache-2.0 · **Created:** 2026-09-19 · **Last push:** 2026-11-02
- **Found via:** queued from an earlier scan
- **Description:** An end-to-end 3D agricultural perception pipeline that processes LiDAR point clouds, performs deep-learning-based segmentation, reconstructs individual plants/trees, and converts 3D geometry into plant-level agricultural measurements.

### [maciekwielgosz/dualcrown3d](https://github.com/maciekwielgosz/dualcrown3d)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-09-25 · **Last push:** 2026-11-05
- **Found via:** queued from an earlier scan
- **Description:** DualCrown3D: Dual-Head Instance Segmentation of Individual Tree Crowns from ALS Point Clouds

### [DijoG/TreeSegPy](https://github.com/DijoG/TreeSegPy)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-09-24 · **Last push:** 2026-09-24
- **Found via:** queued from an earlier scan
- **Paper (unsure):** [A Central European tree species dataset of annotated terrestrial laser scanning point clouds - TreeScanPL10K](https://doi.org/10.1038/s41597-026-07269-1) (Scientific Data, 2026; first on-topic paper cited in README)
- **Description:** Tree/non-tree segmentation in TLS-scanned forest point cloud

### [tarulinn/point-cloud-segmentation](https://github.com/tarulinn/point-cloud-segmentation)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-09-08 · **Last push:** 2026-09-08
- **Found via:** queued from an earlier scan
- **Description:** This is the main algorithm for point cloud segmentation of fruit trees.

### [thx082700/urban-roadside-tree-segmentation](https://github.com/thx082700/urban-roadside-tree-segmentation)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-09-03 · **Last push:** 2026-09-03
- **Found via:** queued from an earlier scan
- **Description:** Individual-tree segmentation from mobile LiDAR point clouds for Track 3 of the 9th National LiDAR Conference Point Cloud Data Intelligent Analysis Competition.

### [patitostyle/forinstance-lidar-tree-detection](https://github.com/patitostyle/forinstance-lidar-tree-detection)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-08-20 · **Last push:** 2026-08-20
- **Found via:** queued from an earlier scan
- **Paper (unsure):** [FOR-instance: a UAV laser scanning benchmark dataset for semantic and instance segmentation of individual trees](https://arxiv.org/abs/2309.01279) (arXiv, 2023; first on-topic paper cited in README)
- **Description:** Individual-tree detection from UAV LiDAR point clouds (FOR-instance benchmark): CHM + local-maximum-filter + watershed segmentation, validated against real per-point tree labels. Precision 0.38 / recall 0.32 on a dense 25-tree natural stand reveals both detector and validation-matching limitations

### [slowiklukasz/canopy-segmentation-showcase](https://github.com/slowiklukasz/canopy-segmentation-showcase)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-08-06 · **Last push:** 2026-08-06
- **Found via:** queued from an earlier scan
- **Description:** A showcase of synthetic-to-real data generation and semantic segmentation for tree canopies using RGB and point cloud projections in forestry and urban settings.

### [fpirotti/lasRpipeline](https://github.com/fpirotti/lasRpipeline)

- **Stars:** 0 · **Language:** R · **License:** NOASSERTION · **Created:** 2025-08-06 · **Last push:** 2026-10-30
- **Found via:** queued from an earlier scan
- **Description:** provides wrapper functions for parallel processing of typical forestry lidar workflow, from raw point cloud to tree segmentation

### [cran/crownsegmentr](https://github.com/cran/crownsegmentr)

- **Stars:** 0 · **Language:** C++ · **License:** GPL-3.0 · **Created:** 2025-12-09 · **Last push:** 2026-10-20
- **Found via:** queued from an earlier scan
- **Paper (unsure):** [Lidar detection of individual tree size in tropical forests](https://doi.org/10.1016/j.rse.2016.05.028) (Remote Sensing of Environment, 2016; first on-topic paper cited in README)
- **Description:** :exclamation: This is a read-only mirror of the CRAN R package repository.  crownsegmentr — Tree Crown Segmentation in Airborne LiDAR Point Clouds. Homepage: https://github.com/Lenostatos/crownsegmentr

### [lovroruzman/Diplomski](https://github.com/lovroruzman/Diplomski)

- **Stars:** 0 · **Language:** Jupyter Notebook · **License:** none · **Created:** 2026-07-13 · **Last push:** 2026-09-07
- **Found via:** queued from an earlier scan
- **Description:** Point Cloud Segmentation and Filtering for Tree Isolation Using Machine Learning

### [kimyeonhom1-commits/tls-leaf-wood-active-learning](https://github.com/kimyeonhom1-commits/tls-leaf-wood-active-learning)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-10-15 · **Last push:** 2026-11-05
- **Found via:** queued from an earlier scan
- **Description:** Acquisition strategies for active learning in TLS leaf–wood separation.

### [flytoee/StemSure](https://github.com/flytoee/StemSure)

- **Stars:** 0 · **Language:** Python · **License:** NOASSERTION · **Created:** 2026-10-04 · **Last push:** 2026-10-04
- **Found via:** queued from an earlier scan
- **Description:** Forest LiDAR point-cloud DBH measurement software with candidate-level geometry and quality-control records; free paper reproduction, other uses by permission.

## Queued for a later scan (52)

Relevant, but over this scan's limit of 20 drafts. They're kept in
`scripts/scan-state.json` and drafted first next time; add one to
`scripts/ignored-repos.txt` to drop it.

### [cossil/LiDAR-Error-Simulator](https://github.com/cossil/LiDAR-Error-Simulator)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-07-24 · **Last push:** 2026-07-24
- **Found via:** queued from an earlier scan
- **Description:** LiDAR Simulator is an interactive web app for forest inventory analysis. It visualizes how LiDAR Range Precision (noise σ) and Range Accuracy (systematic bias) impact tree trunk cross-sectional area and DBH calculations. Adjust distance, trunk size, and sensor errors in real time with dynamic canvas point clouds and instant metrics.

### [Lavran/Deep-Learning-Tree-Detection-NAIP-LiDAR](https://github.com/Lavran/Deep-Learning-Tree-Detection-NAIP-LiDAR)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-11-16 · **Last push:** 2026-12-06
- **Found via:** queued from an earlier scan; GitHub "individual tree detection lidar" (pushed)
- **Description:** Improving DeepForest's prediction accuracy on NAIP imagery by using LiDAR to segment individual tree crowns.

### [jossuema/treelearn-density-transfer](https://github.com/jossuema/treelearn-density-transfer)

- **Stars:** 0 · **Language:** Python · **License:** NOASSERTION · **Created:** 2026-10-05 · **Last push:** 2026-12-15
- **Found via:** queued from an earlier scan; GitHub "individual tree detection lidar" (pushed)
- **Description:** Evaluation code and aggregated results: pretrained 3-D networks and classical methods for individual tree detection from airborne LiDAR

### [hassanatic/lidar-canopy-metrics](https://github.com/hassanatic/lidar-canopy-metrics)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-08-20 · **Last push:** 2026-08-20
- **Found via:** queued from an earlier scan
- **Description:** Canopy height models, individual tree detection and stand metrics from airborne LiDAR (LAS/LAZ), tested against synthetic ground truth

### [jossuema/treeseg-als](https://github.com/jossuema/treeseg-als)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-07-20 · **Last push:** 2026-07-20
- **Found via:** queued from an earlier scan
- **Description:** Inventory-anchored evaluation of deep-learning individual tree detection in airborne LiDAR (ALS) — reproducibility code for the Forests (MDPI) paper.

### [devakellc/lidar-tree-benchmark](https://github.com/devakellc/lidar-tree-benchmark)

- **Stars:** 0 · **Language:** R · **License:** MIT · **Created:** 2026-12-09 · **Last push:** 2026-12-09
- **Found via:** queued from an earlier scan; GitHub "individual tree detection lidar" (created); GitHub "individual tree detection lidar" (pushed)
- **Description:** Benchmarks for individual-tree detection and crown delineation from airborne LiDAR across classical, point-cloud, deep-learning, and RGB methods.

### [Harry33t/als-tree-inventory-trc](https://github.com/Harry33t/als-tree-inventory-trc)

- **Stars:** 0 · **Language:** Python · **License:** NOASSERTION · **Created:** 2026-09-16 · **Last push:** 2026-11-04
- **Found via:** queued from an earlier scan
- **Description:** Competition-aware ALS individual-tree segmentation and trait-specific selective delivery (IEEE TGRS submission): EPCO objective, training configurations, and the reliability-control and evaluation code.

### [Reza-pourali/lidar-individual-tree-segmentation](https://github.com/Reza-pourali/lidar-individual-tree-segmentation)

- **Stars:** 0 · **Language:** Python · **License:** NOASSERTION · **Created:** 2026-09-25 · **Last push:** 2026-09-25
- **Found via:** queued from an earlier scan
- **Description:** LiDAR individual-tree segmentation with Cut Pursuit, geometric filtering, robust DBH estimation, and structural tree metrics.

### [Harry33t/treelearn-adaptive-scaling](https://github.com/Harry33t/treelearn-adaptive-scaling)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-09-16 · **Last push:** 2026-09-16
- **Found via:** queued from an earlier scan
- **Description:** Stand-density-adaptive threshold scaling for TreeLearn-style individual tree segmentation of UAV laser scanning data

### [giserhaili/SylvaSeg3D](https://github.com/giserhaili/SylvaSeg3D)

- **Stars:** 0 · **Language:** Python · **License:** Apache-2.0 · **Created:** 2026-06-17 · **Last push:** 2026-09-08
- **Found via:** queued from an earlier scan
- **Description:** A 3D deep learning framework for individual tree segmentation across complex forest scenes.

### [HPourdelan/Synthetic-Forest](https://github.com/HPourdelan/Synthetic-Forest)

- **Stars:** 0 · **Language:** Jupyter Notebook · **License:** none · **Created:** 2025-11-10 · **Last push:** 2026-07-29
- **Found via:** queued from an earlier scan
- **Description:** (ISPRS 2026) Synthetic Forest: A UAV Laser Scanning Benchmark Dataset for Individual Tree Segmentation, Classification, and Wood Volume Estimation

### [eman0706/TreeQSM-R](https://github.com/eman0706/TreeQSM-R)

- **Stars:** 0 · **Language:** R · **License:** GPL-3.0 · **Created:** 2026-10-12 · **Last push:** 2026-10-12
- **Found via:** queued from an earlier scan
- **Description:** R port of TreeQSM 2.4.1 (Raumonen et al.) for quantitative structure models of trees from point clouds, validated against the original (GNU Octave) and field diameters on under-canopy UAV-SfM clouds of an Aleppo pine stand. Research code, not an official TreeQSM release.

### [wuhaobiao8/forestry-3d](https://github.com/wuhaobiao8/forestry-3d)

- **Stars:** 0 · **Language:** HTML · **License:** none · **Created:** 2026-11-13 · **Last push:** 2026-11-13
- **Found via:** queued from an earlier scan
- **Description:** Smart forestry 3D point cloud platform | 智慧林业三维可视化平台 (Sentinel/LiDAR demo)

### [supervisely-ecosystem/forest-lidar-tree-annotation](https://github.com/supervisely-ecosystem/forest-lidar-tree-annotation)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-11-10 · **Last push:** 2026-11-10
- **Found via:** queued from an earlier scan
- **Description:** A UAV LiDAR forest plot from FOR-instance, ready for labeling individual trees with 3D cuboids and point masks in the 3D point cloud editor.

### [gunduzosman/qgis-treecloud](https://github.com/gunduzosman/qgis-treecloud)

- **Stars:** 0 · **Language:** unknown · **License:** GPL-2.0 · **Created:** 2026-11-06 · **Last push:** 2026-11-06
- **Found via:** queued from an earlier scan
- **Description:** QGIS plugin for tree detection and forest inventory from TLS/ALS point clouds.

### [19991014/SODS-registration](https://github.com/19991014/SODS-registration)

- **Stars:** 0 · **Language:** C++ · **License:** none · **Created:** 2026-11-04 · **Last push:** 2026-11-05
- **Found via:** queued from an earlier scan
- **Description:** Multisource forest point cloud registration with semantic-guided keypoints and robust RANSAC mechanisms

### [Lakshya-Samraik/NZ-LiDAR-Forestry-Deep-Learning](https://github.com/Lakshya-Samraik/NZ-LiDAR-Forestry-Deep-Learning)

- **Stars:** 0 · **Language:** unknown · **License:** MIT · **Created:** 2026-11-02 · **Last push:** 2026-11-29
- **Found via:** queued from an earlier scan
- **Description:** Automated forestry analytics and canopy extraction pipeline utilizing high-resolution airborne LiDAR data and deep learning point cloud segmentation in ArcGIS Pro

### [msuarezrubio/forest_FHD_openness](https://github.com/msuarezrubio/forest_FHD_openness)

- **Stars:** 0 · **Language:** R · **License:** MIT · **Created:** 2026-10-30 · **Last push:** 2026-10-30
- **Found via:** queued from an earlier scan
- **Description:** Function to derive below-canopy openness and foliage height diversity (FHD) from mobile laser scanning point clouds.

### [EsiSeguwa/finnish-forest-lidar-analysis](https://github.com/EsiSeguwa/finnish-forest-lidar-analysis)

- **Stars:** 0 · **Language:** R · **License:** none · **Created:** 2026-10-18 · **Last push:** 2026-10-18
- **Found via:** queued from an earlier scan
- **Description:** Reproducible exploratory analysis of a Finnish forest point cloud using R and lidR.

### [EmilieVautier/LiS2Forest](https://github.com/EmilieVautier/LiS2Forest)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-10-14 · **Last push:** 2026-12-08
- **Found via:** queued from an earlier scan; GitHub "forest point cloud" (pushed)
- **Description:** FLORA and FLORA_S2: deep learning models for predicting forest structural attributes from airborne LiDAR HD point clouds and Sentinel-2 time series. Code for the LiS2Forest benchmark (REO @ NeurIPS 2026).

### [3dTrees-earth/3dtrees_foreststructure](https://github.com/3dTrees-earth/3dtrees_foreststructure)

- **Stars:** 0 · **Language:** R · **License:** GPL-3.0 · **Created:** 2026-07-20 · **Last push:** 2026-10-15
- **Found via:** queued from an earlier scan
- **Description:** Dockerized forest-structure indices for audited 3D point clouds

### [glaucojrcarvalho/multimodal-forest-explorer](https://github.com/glaucojrcarvalho/multimodal-forest-explorer)

- **Stars:** 0 · **Language:** TypeScript · **License:** MIT · **Created:** 2026-10-07 · **Last push:** 2026-10-08
- **Found via:** queued from an earlier scan
- **Description:** Interactive research prototype for real forest LiDAR point clouds, tree-level analysis, and reproducible forestry AI research.

### [georgewoolsey/cloud2trees_species_validation](https://github.com/georgewoolsey/cloud2trees_species_validation)

- **Stars:** 0 · **Language:** R · **License:** GPL-3.0 · **Created:** 2026-07-06 · **Last push:** 2026-11-03
- **Found via:** queued from an earlier scan
- **Description:** Validating a tree species classification workflow that integrates individual tree detections from aerial point clouds within the cloud2trees framework with the USFS TreeMap product to attach species attributes to single-tree forest inventories.

### [lfxu1/inverse3D](https://github.com/lfxu1/inverse3D)

- **Stars:** 0 · **Language:** HTML · **License:** none · **Created:** 2026-08-29 · **Last push:** 2026-08-30
- **Found via:** queued from an earlier scan
- **Description:** From static point clouds to time-varying L-systems: Skeleton-driven inverse modeling of tree growth dynamics

### [band72/lidar-historic-trees](https://github.com/band72/lidar-historic-trees)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-11-15 · **Last push:** 2026-12-21
- **Found via:** queued from an earlier scan; GitHub "forest inventory lidar" (pushed)
- **Description:** LiDAR tree inventory: find trees, fit stems, DBH with confidence intervals; CSV/DXF export; plugin system; web app. Based on PRBonn/forest_inventory_pipeline.

### [UBC-FRESH/fresh-urban-forest-lab](https://github.com/UBC-FRESH/fresh-urban-forest-lab)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-11-03 · **Last push:** 2026-12-15
- **Found via:** queued from an earlier scan; GitHub "forest inventory lidar" (pushed)
- **Description:** Open urban-forest LiDAR, tree-inventory, growth, and 2D/3D decision-support lab (UBC pilot)

### [7ao6688-hash/new-forest-lidar-inventory](https://github.com/7ao6688-hash/new-forest-lidar-inventory)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-09-08 · **Last push:** 2026-09-08
- **Found via:** queued from an earlier scan
- **Description:** Reproducible LiDAR forest-inventory workflow for canopy-height metrics, uncertainty-aware stand screening and decision-ready reporting.

### [lxx010609-prog/CrownTrace](https://github.com/lxx010609-prog/CrownTrace)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-11-28 · **Last push:** 2026-11-28
- **Found via:** queued from an earlier scan
- **Description:** Core code for individual tree segmentation using UAV LiDAR point clouds

### [ComputingKitty/abstention-aware-dbh](https://github.com/ComputingKitty/abstention-aware-dbh)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-12-03 · **Last push:** 2026-12-03
- **Found via:** queued from an earlier scan; GitHub "DBH point cloud" (created); GitHub "DBH point cloud" (pushed)
- **Description:** Code, data and manuscript materials for quality-gated DBH estimation from partially observed tree point clouds.

### [jehdawson24/QSM_branch_matching_V1.0.0](https://github.com/jehdawson24/QSM_branch_matching_V1.0.0)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-11-27 · **Last push:** 2026-11-27
- **Found via:** queued from an earlier scan
- **Description:** Code to match branch structures between corresponding Quantitative Structural Models. Particular use for QSMs of trees derived from terrestrial laser scanning data.

### [Hardik-7892/tree-shade-notebook](https://github.com/Hardik-7892/tree-shade-notebook)

- **Stars:** 0 · **Language:** Jupyter Notebook · **License:** none · **Created:** 2026-11-30 · **Last push:** 2026-11-30
- **Found via:** queued from an earlier scan; GitHub "terrestrial laser scanning tree" (created); GitHub "terrestrial laser scanning tree" (pushed)
- **Description:** A research notebook on terrestrial laser scanning and direct canopy light transmission.

### [georgewoolsey/case_studies_cloud2trees](https://github.com/georgewoolsey/case_studies_cloud2trees)

- **Stars:** 0 · **Language:** TeX · **License:** GPL-3.0 · **Created:** 2026-05-26 · **Last push:** 2026-11-20
- **Found via:** queued from an earlier scan
- **Description:** Demonstrating point cloud processing workflows with cloud2trees to generate forest inventory tree lists. Case studies for generating inputs for QUIC-fire prescribed burn planning and generating ICO silvicultural thinning treatments.

### [igorpawelec/cacumen](https://github.com/igorpawelec/cacumen)

- **Stars:** 0 · **Language:** Python · **License:** GPL-3.0 · **Created:** 2026-11-20 · **Last push:** 2026-11-23
- **Found via:** queued from an earlier scan
- **Description:** Individual tree crown delineation from canopy height models by Hierarchical Region Growing, in Python and R.

### [bosquo/modern-forest-inventory-remote-sensing](https://github.com/bosquo/modern-forest-inventory-remote-sensing)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-11-24 · **Last push:** 2026-11-24
- **Found via:** queued from an earlier scan
- **Description:** Bachelor's Thesis: Evaluation and comparison of modern remote sensing-based forest inventory methods (ALS LiDAR, DAP, TLS, UAVs, satellites).

### [sik2017/MVDesc-Net](https://github.com/sik2017/MVDesc-Net)

- **Stars:** 2 · **Language:** Python · **License:** MIT · **Created:** 2026-10-30 · **Last push:** 2026-12-16
- **Found via:** arXiv paper; arXiv: Learning LiDAR-Derived Tree Geometry From RGB-D Toward Leaf Area Estimation
- **Paper:** [Learning LiDAR-Derived Tree Geometry From RGB-D Toward Leaf Area Estimation](https://arxiv.org/abs/2612.08176) (arXiv, 2026; paper abstract links to this repo)
- **Description:** Learning LiDAR-Derived Tree Geometry from RGB-D Towards Leaf Area Estimation

### [SmartForest-no/ForestFormer3D](https://github.com/SmartForest-no/ForestFormer3D)

- **Stars:** 138 · **Language:** Python · **License:** NOASSERTION · **Created:** 2025-07-29 · **Last push:** 2026-12-19
- **Found via:** GitHub "forest point cloud" (pushed)
- **Description:** Official implementation of the ICCV 2025 paper:  "ForestFormer3D: A Unified Framework for End-to-End Segmentation of Forest LiDAR 3D Point Clouds"

### [umr-amap/aRchi](https://github.com/umr-amap/aRchi)

- **Stars:** 42 · **Language:** R · **License:** none · **Created:** 2021-03-04 · **Last push:** 2026-12-16
- **Found via:** GitHub "terrestrial laser scanning tree" (pushed)
- **Description:** R package aRchi. Tree architecture from terrestrial laser scanning (TLS) data

### [yiliutan/ForAlign](https://github.com/yiliutan/ForAlign)

- **Stars:** 14 · **Language:** Python · **License:** Apache-2.0 · **Created:** 2024-10-30 · **Last push:** 2026-12-19
- **Found via:** GitHub "forest point cloud" (pushed)
- **Description:** ForAlign is a two-step algorithm designed for TLS-DLS(ULS) forest point cloud registration.

### [seamusrobertmurphy/lidar-forestry](https://github.com/seamusrobertmurphy/lidar-forestry)

- **Stars:** 4 · **Language:** R · **License:** none · **Created:** 2025-09-01 · **Last push:** 2026-12-14
- **Found via:** GitHub "forest point cloud" (pushed)
- **Description:** Practical R guide for operational airborne LiDAR forestry: tiled point cloud processing, tree detection, CHMs, and biomass modeling.

### [Diffusion-Dynamics/lidar-clustering](https://github.com/Diffusion-Dynamics/lidar-clustering)

- **Stars:** 1 · **Language:** Python · **License:** NOASSERTION · **Created:** 2026-12-08 · **Last push:** 2026-12-18
- **Found via:** GitHub "individual tree segmentation" (created); GitHub "individual tree segmentation" (pushed); GitHub "tree crown segmentation lidar" (created); GitHub "tree crown segmentation lidar" (pushed)
- **Description:** Individual tree crown segmentation challenge on Portugal's national airborne LiDAR: Aldeia da Mata parish, 14.6 M canopy cells, baseline crowns, starter kit and official scorer.

### [hongkunbai8-lab/FSGC-Reg](https://github.com/hongkunbai8-lab/FSGC-Reg)

- **Stars:** 1 · **Language:** Python · **License:** none · **Created:** 2026-12-16 · **Last push:** 2026-12-16
- **Found via:** GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** FSGC-Reg: A framework for cross-platform registration of terrestrial and UAV laser scanning point clouds in forest environments.

### [pratyush-n/nisar-farm-canopy](https://github.com/pratyush-n/nisar-farm-canopy)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-12-18 · **Last push:** 2026-12-18
- **Found via:** GitHub "lidar tree structure" (created); GitHub "lidar tree structure" (pushed)
- **Description:** Tree height, biomass and wood structure of a farm in Karnataka from NISAR L-band radar, 1.7M GEDI laser shots and open satellite data, with a local map explorer

### [Behrouz-al/lidar-forest-structural-analysis](https://github.com/Behrouz-al/lidar-forest-structural-analysis)

- **Stars:** 0 · **Language:** Python · **License:** GPL-3.0 · **Created:** 2026-12-16 · **Last push:** 2026-12-16
- **Found via:** GitHub "lidar tree structure" (created); GitHub "lidar tree structure" (pushed)
- **Description:** Python workflows for LiDAR tree structure measurement and forest segmentation using Cut Pursuit, with voxel and regularization sensitivity experiments.

### [faris-zhifran01/ForestMetrics](https://github.com/faris-zhifran01/ForestMetrics)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-12-20 · **Last push:** 2026-12-20
- **Found via:** GitHub "point cloud tree segmentation" (created); GitHub "point cloud tree segmentation" (pushed); GitHub "individual tree segmentation" (created); GitHub "individual tree segmentation" (pushed); GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** Individual tree segmentation from LiDAR point clouds

### [de-vlaminck/lidar-class-n-segment](https://github.com/de-vlaminck/lidar-class-n-segment)

- **Stars:** 0 · **Language:** R · **License:** none · **Created:** 2026-12-07 · **Last push:** 2026-12-10
- **Found via:** GitHub "point cloud tree segmentation" (created); GitHub "point cloud tree segmentation" (pushed)
- **Description:** A collection of scripts to aid in lidar point classification and tree segmentation from lidar point clouds. Scripts and workflows have been sourced from open data sources and updated with the assistance of Google Gemini (Gemini 4 Hydrogen).

### [prakas0505/Scalable-lidar-processing-for-forest-monitoring-with-Python-and-Dask](https://github.com/prakas0505/Scalable-lidar-processing-for-forest-monitoring-with-Python-and-Dask)

- **Stars:** 0 · **Language:** Jupyter Notebook · **License:** none · **Created:** 2026-12-19 · **Last push:** 2026-12-19
- **Found via:** GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** Airborne laser scanning (ALS) gives 3D point clouds of whole forest landscapes. Using it for monitoring needs processing that is correct at the level of single points and also scales to state-wide data.

### [yanihaouchine/lidar-tree-counting](https://github.com/yanihaouchine/lidar-tree-counting)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-12-17 · **Last push:** 2026-12-17
- **Found via:** GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** Per-tree counting and height from forest LiDAR point clouds: CHM, watershed baseline vs small heatmap CNN, robustness to sparse and occluded scans.

### [jpc-engineer/LiDAR-Forestry-Processing-Pipeline](https://github.com/jpc-engineer/LiDAR-Forestry-Processing-Pipeline)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-12-14 · **Last push:** 2026-12-14
- **Found via:** GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed); GitHub "canopy height model individual tree" (created); GitHub "canopy height model individual tree" (pushed); GitHub "forest inventory lidar" (created); GitHub "forest inventory lidar" (pushed)
- **Description:** An end-to-end geospatial and forestry LiDAR processing pipeline built with C++17, pybind11, PCL, Eigen3 and Python. Designed to transform raw airborne laser scanning (ALS) point clouds into bare-earth terrain models, canopy height rasters, individual tree inventories, and 3D triangulated surface meshes.

### [Flamers/forestcloud](https://github.com/Flamers/forestcloud)

- **Stars:** 0 · **Language:** Python · **License:** Apache-2.0 · **Created:** 2026-12-11 · **Last push:** 2026-12-11
- **Found via:** GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** Parallel LAZ to COPC forestry point-cloud cleaning: noise, true-ground HAG, thinning, stem candidates (Python + Rust prototype)

### [faris-zhifran01/SL25_lidRtutorial](https://github.com/faris-zhifran01/SL25_lidRtutorial)

- **Stars:** 0 · **Language:** unknown · **License:** none · **Created:** 2026-12-20 · **Last push:** 2026-12-20
- **Found via:** GitHub "forest inventory lidar" (created); GitHub "forest inventory lidar" (pushed)
- **Description:** Forest inventory LiDAR processing tutorial from SilviLaser 2025

### [zachafif/lidar_forest_inventory](https://github.com/zachafif/lidar_forest_inventory)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-12-15 · **Last push:** 2026-12-15
- **Found via:** GitHub "forest inventory lidar" (created); GitHub "forest inventory lidar" (pushed)
- **Description:** Repo for LiDAR-based forest inventory scripts.

### [BoredAmi/forest-badger](https://github.com/BoredAmi/forest-badger)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-11-30 · **Last push:** 2026-12-09
- **Found via:** GitHub "forest inventory lidar" (created); GitHub "forest inventory lidar" (pushed)
- **Description:** Forest inventory from a simulated walking quadruped: Isaac Sim, RL locomotion, FAST-LIO2, DBH estimation, validated on real scans

## Low relevance, not drafted (5)

Matched a search but not the tree + LiDAR/point-cloud keyword check. Reported once.

### [ruoppa/scatr_its](https://github.com/ruoppa/scatr_its)

- **Stars:** 1 · **Language:** Python · **License:** MIT · **Created:** 2026-11-19 · **Last push:** 2026-11-23
- **Found via:** queued from an earlier scan

### [cran/itcSegment](https://github.com/cran/itcSegment)

- **Stars:** 2 · **Language:** R · **License:** none · **Created:** 2016-02-29 · **Last push:** 2026-12-12
- **Found via:** GitHub "individual tree segmentation" (pushed)
- **Description:** :exclamation: This is a read-only mirror of the CRAN R package repository.  itcSegment — Individual Tree Crowns Segmentation

### [Snir5/almond-uav-flowering](https://github.com/Snir5/almond-uav-flowering)

- **Stars:** 0 · **Language:** Python · **License:** MIT · **Created:** 2026-12-21 · **Last push:** 2026-12-21
- **Found via:** GitHub "individual tree segmentation" (created); GitHub "individual tree segmentation" (pushed)
- **Description:** UAV individual-tree segmentation and multiseason bloom phenotyping in almond orchards: code, model weights and derived data (COMPAG manuscript)

### [KianaAbbasabadi/LiDAR-Point-Cloud-Classification](https://github.com/KianaAbbasabadi/LiDAR-Point-Cloud-Classification)

- **Stars:** 0 · **Language:** Jupyter Notebook · **License:** none · **Created:** 2026-12-09 · **Last push:** 2026-12-09
- **Found via:** GitHub "forest point cloud" (created); GitHub "forest point cloud" (pushed)
- **Description:** GeoAI-powered 3D LiDAR point cloud classification using K-Means, GMM, Random Forest and XGBoost.

### [tanisha-k-i/3D-Particle-Shape-Classification](https://github.com/tanisha-k-i/3D-Particle-Shape-Classification)

- **Stars:** 0 · **Language:** Python · **License:** none · **Created:** 2026-11-29 · **Last push:** 2026-12-10
- **Found via:** GitHub "forest point cloud" (pushed)
- **Description:** 3D particle shape classification on 8,000 synthetic point clouds - geometric descriptors vs Random Forest, PointNet and PointNet++ (87.88% boundary-test accuracy), with a Streamlit demo.

## Recent papers without linked code (11)

The catalog needs a code repository, so these aren't drafted. Worth checking whether code
was released elsewhere (paper's data-availability section, author pages, Zenodo).

- [Robust Tree Species Classification from Point Clouds with Multi-View Density Projections and a Vision Foundation Model](https://arxiv.org/abs/2612.11923) — Kulicki et al., arXiv (2026-12-07)
- [Decision Revise: Non-destructive tree volume estimation using mobile laser scanning: Impact of the tree shape on measurement error. Round#2](https://doi.org/10.24072/pci.forestwoodsci.100324.d2) — ?, Peer Community in Forest, Tree and Wood Sciences (2026-12-10)
- [Recommendation of: Non-destructive tree volume estimation using mobile laser scanning: Impact of the tree shape on measurement error. Round#3](https://doi.org/10.24072/pci.forestwoodsci.100324) — ?, Peer Community in Forest, Tree and Wood Sciences (2026-12-17)
- [Author response of: Non-destructive tree volume estimation using mobile laser scanning: Impact of the tree shape on measurement error. Round#2](https://doi.org/10.24072/pci.forestwoodsci.100324.ar2) — Holvoet et al., Peer Community in Forest, Tree and Wood Sciences (2026-12-14)
- [A reproducible terrestrial laser scanning workflow for deriving whole-plant leaf area and leaf area index estimates in declining Mediterranean oaks](https://doi.org/10.3832/ifor5291-019) — Giuzio, iForest - Biogeosciences and Forestry (2026-12-31)
- [Manual Labelling Artificially Inflates Deep Learning‐Based Segmentation Performance on RGB Images of Closed Canopy: Validation Using Terrestrial Laser Scanning](https://doi.org/10.1002/rse2.70106) — Allen et al., Remote Sensing in Ecology and Conservation (2026-12-08)
- [A site-specific point-cloud-to-CFD workflow for assessing wind-thermal heterogeneity around an urban heritage tree](https://doi.org/10.1016/j.buildenv.2026.115706) — Yuan et al., Building and Environment (2027-02)
- [Correction: Individual tree segmentation from UAV LiDAR data based on PointNet++ network](https://doi.org/10.3389/fpls.2026.2081627) — Liu et al., Frontiers in Plant Science (2026-12-11)
- [Tree-Scale Topography Complements UAV LiDAR-Derived Structural Attributes for Individual-Tree Aboveground Carbon Stock Estimation on a Subtropical Karst Plateau](https://doi.org/10.3390/plants15243958) — Lan et al., Plants (2026-12-13)
- [PalmWSNet: Weak-probability-guided point-wise segmentation of oil-palm fruit bunches in tree-level point clouds](https://doi.org/10.1016/j.asej.2026.104551) — Zhao et al., Ain Shams Engineering Journal (2027-02)
- [High-Precision In-Situ Measurement Method for Corn Stem Diameter Based on CADeeplabV3+ and RGB-D Point Cloud Fitting](https://doi.org/10.1364/ao.616345) — Zhang et al., Applied Optics (2026-12-11)
